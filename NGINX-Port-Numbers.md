If the `nginx` server fails to start during installation, and you are certain it is due to conflicting port numbers, you can follow the steps below to change the port numbers the MMPM daemon services listen on.

<i>Note: all file locations are based at the root of the repository</i>

## MMPI API Port 7890

1) Change line 2 of `configs/mmpm.conf`, from port number `7890` to an unused port number > 1024
2) Change the variable on line 18 of `gui/src/app/services/rest-api.service.ts` to have same port number chosen in the previous step
3) Change the variable on line 26 of `gui/src/app/components/live-terminal-feed-dialog/live-terminal-feed-dialog.component.ts` to the same port number chosen in steps 1 and 2

## MMPM API Port 7891
Additionally, if port `7891` is also already in use, follow the steps below. 

1) Change lines 6 and 19 in `configs/mmpm.conf` to use an unused port number > 1024
2) Change line 9 of `configs/gunicon.conf.py` to use the same port number chosen in the previous step

## MMPM WebSSH Port 7892

1) Change line 34 of `configs/mmpm.conf` from port `7892` to an unused port number > 1024
2) Change line  10 of `gui/src/app/app.component.ts` to the same port number chosen in the previous step

## MMPM WebSSH Port 7893
Additionally, if port `7893` is also already in use, follow the steps below. 

1) Change line 37 of `configs/mmpm.conf` to use an unused port number > 1024
2) Change line 37 of `configs/gen-mmpm-service.sh` to use the same port number chosen in the previous step


# Final Step

Within the `mmpm` repository, run `make reinstall-gui`, to rebuild the web page, and reinstall the daemon services.