Scripts play a major role in how the game is implemented, and a lot of issues are tied directly to a particular script. For example, if a cutscene does not trigger, then most likely the corresponding script is broken. If enemy AI looses track of the player - the AI script is broken. Finding and understanding these scripts is crucial to being able to fix such problems.

Let's take [issue #15](https://github.com/modawan/reone/issues/15) as an example, and see how to find the root cause of it.

First we need to identify how it is supposed to work. The movie should to start after a dialog with the escape pod on Endar Spire second level. For a dialog to have any side-effects, there must be a script tied to that dialog. We have two ways to find this script:

1.  Examine dialog files.
2.  Log all script runs and check scripts that look suspicious.

Option (1) is good when a script is triggered by a dialog. Some scripts are tied to events on objects (e.g. onDeath, onUsed, onEnter). Examine the corresponding object to find these scripts.

Option (2) works only if a script is actually executed. If it does not trigger for some reason, it will not be logged.

# Dialog files

Dialog files are stored in the corresponding module file. In reone toolkit, open `modules/end_m01ab_s.rim` and find the right dialog.

Open `end_pod.dlg`. There we have a list of entries that help identify the dialog ("this is the last escape pod"), and a list of replies.  Both entries and replies can trigger scripts. We know that the last reply is supposed to trigger the movie and transition to Taris, and sure enough - reply 1 have a "Script" property set to `k_pend_pod01`.

# Logging

Open the launcher and enable Script channel with Debug severity.
![launcher-log-scripts](https://github.com/user-attachments/assets/7f832727-8f9e-41c7-9d37-81da5d9d606e)

Play the game until you trigger the bug, shutdown the game and examine `engine.log` file in the bin directory.

There you can find all script runs and instructions that were executed. It is quite verbose, so we need to filter for "[global] Run" to find all scripts runs:

```
    ...
    DEBUG [main][global] Run 'k_zon_catalog': Offset=000d, Caller:%1139285:440
    DEBUG [main][global] Run 'k_def_percept01': Offset=000d, Caller:%1139517:384, LastPerceived:%1139518:371, LastPerceptionHeard:%1139519:1, LastPerceptionInaudible:%1139520:0, LastPerceptionSeen:%1139521:0, LastPerceptionVanished:%1139522:1
    DEBUG [main][global] Run 'k_ai_master': Offset=000d, Caller:%1139583:384, ScriptVar:%1139584:1002, Caller:%1139517:384, LastPerceived:%1139518:371, LastPerceptionHeard:%1139519:1, LastPerceptionInaudible:%1139520:0, LastPerceptionSeen:%1139521:0, LastPerceptionVanished:%1139522:1
    DEBUG [main][global] Run 'k_def_percept01': Offset=000d, Caller:%1139966:384, LastPerceived:%1139967:380, LastPerceptionHeard:%1139968:1, LastPerceptionInaudible:%1139969:0, LastPerceptionSeen:%1139970:0, LastPerceptionVanished:%1139971:1
    DEBUG [main][global] Run 'k_ai_master': Offset=000d, Caller:%1140032:384, ScriptVar:%1140033:1002, Caller:%1139966:384, LastPerceived:%1139967:380, LastPerceptionHeard:%1139968:1, LastPerceptionInaudible:%1139969:0, LastPerceptionSeen:%1139970:0, LastPerceptionVanished:%1139971:1
    DEBUG [main][global] Run 'k_pend_pod01': Offset=000d, Caller:%1140415:407
    DEBUG [main][global] Run 'k_scene_start': Offset=000d, Caller:%1140424:474, EnteringObject:%1140425:18
    DEBUG [main][global] Run 'k_scene_start': Offset=006f, Caller:%1140424:475, EnteringObject:%1140425:18
    DEBUG [main][global] Run 'k_scene_start': Offset=004e, Caller:%1140424:18, EnteringObject:%1140425:18
    DEBUG [main][global] Run 'k_tall': Offset=000d, Caller:%1140451:475
    ...
```
Here we have some zone scripts (`k_zon_catalog`), generic scripts for perception checks (`k_def_percept01`), AI scripts (`k_ai_master`). However, `k_pend_pod01` script stands out, because we switch a scene via `k_scene_start` right after `k_pend_pod01` is done. We know that the movie is supposed to play after a dialog with the escape pod and before we switch to Taris, so `k_pend_pod01` must be the script that does this.

# Find script source

Clearly, `k_pend_pod01` script is supposed to play the movie and it does not. Let's find this script and see what it does.

There are two places to look for it:

-   `data/scripts.bif` for generic scripts and scripts that are used in multiple modules.
-   `modules/*.rim` for all scripts specific to a particular module.

There are two modules for Endar Spire: `end_m01aa` for the first level, and `end_m01ab` for the second level. The movie should play at the end of the second level, so we have to look into `modules/end_m01ab_s.rim/`. We can find `k_pend_pod01.ncs` script there.

Most of generic scripts also have an NSS file with the original source code, which is much easier to read. In case of modules, however, there is usually no NSS files there, so we have to use NCS files instead.

# NCS scripts

Open `modules/end_m01ab_s.rim/k_pend_pod01.ncs`:

```
    JSR loc_00000015
    RETN
    loc_00000015:
    CONSTS ""
    CONSTS ""
    CONSTS ""
    CONSTS ""
    CONSTS ""
    CONSTS "01c"
    CONSTS ""
    CONSTS "STUNT_00"
    ACTION StartNewModule, 8
    RETN
```

Let's analyze the script line by line:

-   `JSR loc_00000015` is a Jump to Sub Routine. Once the subroutine returns, execute the next instruction, which is a `RETN` (Return) instruction that terminates the script.

-   Subroutine starts at `loc_00000015` label.

-   `CONSTS` pushes a string value to the stack. We have 8 CONSTS instructions of them, so we should have 8 strings on the stack: `STUNT_00`, an empty string, `01c` and 5 more empty strings.

-   `ACTION StartNewModule, 8` is an instruction to call a built-in routine and use 8 values from the stack as arguments.

-   `RETN` returns from the subroutine.

So the script calls `StartNewModule("STUNT_00", "", "01c", "", "", "", "", "")` routine, and then returns.

# Built-in routines

All built-in routines are documented in nwscript.nss, which you can find via the reon toolkit in `data/scripts.bif/nwscript.nss`:

```
    // 509: Shut down the currently loaded module and start a new one (moving all
    // currently-connected players to the starting point.
    void StartNewModule(string sModuleName, string sWayPoint="", string sMovie1="", string sMovie2="", string sMovie3="", string sMovie4="", string sMovie5="", string sMovie6="");
```

`StartNewModule` has 8 parameters, but nwscript.nss does not explain what it is supposed to do with them. Here we have to guess:

-   `sModuleName` is the module to start.
-   `sWayPoint` is a name of a waypoint object there to use as a starting location.
-   `sMovie` seems to be a sequence of up to 6 movies to play.

`StartNewModule` is implemented in [script/routine/impl/main.cpp](https://github.com/modawan/reone/blob/8c96c60bc504c4e6f6bd367da50ca6988aca98a9/src/libs/game/script/routine/impl/main.cpp#L4139):
it starts a new module, but does not handle `sMovie` parameters as it should. In order to fix [issue #15](https://github.com/modawan/reone/issues/15), we have to add movie playback to `StartNewModule`.

This concludes the troubleshooting process: we started with a bug description, and now we know exactly what is broken in the game engine and how to fix the problem.

# Notes

- NWNLexicon is a great resource on how built-in routines are supposed to work. It describes Neverwinter Nights, so some routines in KOTOR may be different or unique. For example, [StartNewModule](https://nwnlexicon.com/index.php/StartNewModule) has only 1 argument there.

- [NWScript Basics](http://www.nynaeve.net/Skywing/nwn2/documentation/ncs.html) article describes the virtual machine and the instruction set for Neverwinter Nights II, but it matches KOTOR as well.
