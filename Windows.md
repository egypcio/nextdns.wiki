## Official (GUI) App

1. Install our official app → https://nextdns.io/download/windows/stable.
2. After installing, right-click on NextDNS icon in the Systray then open the Settings.
3. Set your configuration ID as `Configuration ID`.
3. Right-click on NextDNS icon in the Systray, then click on `Enable`.

## Manual (CLI) Install

1. Click on the Start menu, and type "cmd" and select "Run as administrator"
2. Execute:
```
iwr https://nextdns.io/install -OutFile $env:TEMP\n.ps1;& $env:TEMP\n.ps1
```
3. Follow the instructions