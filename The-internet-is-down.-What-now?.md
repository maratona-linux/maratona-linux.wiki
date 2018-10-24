Keep calm, young padawan. The system was designed to properly take into account the time of the competition when you tried to submit your code.

Whenever you are ready to submit your code for a problem, you can do that using the command-line tool `boca-submit-run`, which in case you have no internet access can make your submission become pending until the internet is working again. You may check pending submissions with the command:
```Bash
boca-submit-list
```

When this command does not return any pending submissions, it means that they have already been sent to the global server. In case you see any error messages after executing such command, take note of the error messages and search for help with the local organisation of your site.

If you would like to check the list of previous submissions to the global server, you can use the command:
```Bash
boca-submit-oldlist
```

It is also possible to check in the web interface of BOCA the list of submissions that have arrived to the server, using the Tab `Runs` (obviously the internet must be working for you to be able to check that). In the event of a internet failure, it may take a couple of minutes for your submission to arrive at the server (this will not affect the time of your submission, do not worry).
