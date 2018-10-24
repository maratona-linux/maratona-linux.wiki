## Submitting code

Execute in a command-line terminal:
```
boca-submit-run TEAMUSER TEAMPASSWORD PROBLEM LANGUAGE SOURCEFILE
```

TEAMUSER and TEAMPASSWORD are username and password of your team.
PROBLEM refers to the letter of the problem to which you want to submit a code (e.g. A, B, C, etc).
LANGUAGE is the programming language used (the list of available languages appears on the screen using the browser and navigating to the tab `Runs` inside BOCA).
SOURCEFILE is the actual file with the code. The name of the file must not contain special characters nor spaces.

If you execute that command above without any parameters, then you will get on the screen the list of parameters (pay attention that the script does not connect to the server, so the list of available languages and problems which are suggested there are just an indication, do check on the BOCA interface for the proper values).

As example, we will submit the source code `bonde.cpp`, for problem B, of team `teamtete01` with password `Fgi57`:
```Bash
boca-submit-run teamtete01 Fgi57 B C++14 bonde.cpp
```
  - make sure that the source file is in the same directory as you are, or pass the full appropriate path to it.
  - if internet is fine, the submission will be sent immediately to the global server and you will receive a confirmation. If internet is temporarily off, then the submission will be queued locally and will be sent to the server when internet becomes available again.