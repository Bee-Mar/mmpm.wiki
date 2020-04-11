Within the cloned repo, you can execute any of the mostly self-explanatory `make` targets to remove or
reinstall portions of the application

- `make uninstall` (uninstalls the CLI and GUI)
- `make uninstall-gui`
- `make uninstall-cli`
- `make reinstall` (reinstalls the CLI and GUI)
- `make reinstall-cli`
- `make reinstall-gui`

Additionally, targets exist to perform similar actions using the source code of the web application.

- `make reinstall-from-src` (reinstalls CLI and GUI from source)
- `make reinstall-gui-from-src`
- `make reinstall-cli-from-src`
- `make reinstall-daemons`