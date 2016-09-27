## Troubleshooting:
### Setup.sh
- If nothing happens when you press a button during setup, your buttons may already be setup. Alternatively it could mean your buttons are not being picked up by the client.. this could be an issue with bluetooth on the device or the buttons themselves.
- To check whether your buttons are already setup, run `./start.sh -c` to run the client in config mode. If the button address comes up in the terminal when you click it, your button is already setup.
