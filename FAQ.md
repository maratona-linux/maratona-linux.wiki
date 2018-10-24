## (to organisers) When should I execute the command `boca-auth-runs`?

`boca-auth-runs` must be run in the first time you boot the computer after installing it. In the most recent image, this will be done automatically and you only need to answer some questions.

## (to organisers) How many times should I execute the command `boca-auth-runs`?

Only once per computer or virtual computer. Note that you must not execute it once and then create mirrors of the image with the command already executed. This will create a major problem for your site. Each (virtual) computer must have had this configuration done once.

## (to organisers) When I execute the command `boca-auth-runs`, or when I boot for the first time, I get the answer "Could not connect to the server". What is wrong?

This message appears when you have a network problem, authentication problem, or when some other requirement for the team (virtual) computers is not fulfilled.

## (to organisers) After the warmup, should I execute `boca-auth-runs`?

No! After the warmup you should clean the computer by executing `clean-icpc-on-reboot`, as described in [[What to do after the warmup?]]

## Can more than one team use the same (virtual) computer at any time?

No! Each team may use only a single computer and this computer cannot be changed. If a team uses more than one computer, or if a computer is ever used by more than one team, this will fail and a warning of malicious attempt may be generated.

## Can a team change place after the warmup and before the contest?

(Virtual) Computers can be used by only one team. After a team has used a computer to submit a code (be it during the warmup or not), that computer can only be used by that same team forever.