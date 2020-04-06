If the `nginx` server fails to start during installation, and you are certain it is due to conflicting port numbers, you can follow the steps below to change the port numbers the MMPM daemon services listen on.

<i>Note: all file locations are based at the root of the repository</i>

## MMPI API Port 7890
If port `7890` is already in use:

1) Change line 2 of `configs/mmpm.conf`, from port number `7890` to an unused port number > 1024
2) Change the variable on line 18 of `gui/src/app/services/rest-api.service.ts` to have same port number chosen in the previous step
3) Change the variable on line 26 of `gui/src/app/components/live-terminal-feed-dialog/live-terminal-feed-dialog.component.ts` to the same port number chosen in steps 1 and 2
4) Change the value of the variable named `MMPM_PROXY_PORT` in `scripts/make/daemons/ports` to the port number chosen in steps 1 and 2

## MMPM API Port 7891
If port `7891` is already in use: 

1) Change lines 6 and 19 in `configs/mmpm.conf` to use an unused port number > 1024
2) Change line 9 of `configs/gunicon.conf.py` to use the same port number chosen in the previous step
3) Change the value of the variable named `MMPM_LOCALHOST_PORT` in `scripts/make/daemons/ports` to the port number chosen in steps 1 and 2

## MMPM WebSSH Port 7892
If port `7892` is already in use: 

1) Change line 34 of `configs/mmpm.conf` from port `7892` to an unused port number > 1024
2) Change line  10 of `gui/src/app/app.component.ts` to the same port number chosen in the previous step
3) Change the value of the variable named `WEBSSH_PROXY_PORT` in `scripts/make/daemons/ports` to the port number chosen in steps 1 and 2

## MMPM WebSSH Port 7893
If port `7893` is already in use:

1) Change line 37 of `configs/mmpm.conf` to use an unused port number > 1024
2) Change line 28 of `scripts/gen-mmpm-service.sh` to use the same port number chosen in the previous step
3) Change the value of the variable named `WEBSSH_LOCALHOST_PORT` in `scripts/make/daemons/ports` to the port number chosen in steps 1 and 2


# Final Step

Within the `mmpm` repository, run `make reinstall-from-src`, to rebuild the web app from source, and reinstall the daemon services.