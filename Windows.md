## Official (GUI) App

1. Install our official app → https://nextdns.io/download/windows/stable.
2. After installing, right-click on NextDNS icon in the Systray then open the Settings.
3. Set your configuration ID as `Configuration ID`.
3. Right-click on NextDNS icon in the Systray, then click on `Enable`.

## Manual (CLI) Install

1. Download the windows binary for the [last revision](https://github.com/nextdns/nextdns/releases)
2. Extract all files in above zip in C:\Program Files\NextDNS (create folder if required)
3. Click on the Start menu, and type "cmd" and select "Run as administrator"
4. Execute:
```
C:\\Program Files\NextDNS\nextdns.exe install ^
  -config <your config_id> ^
  -report-client-info ^
  -auto-activate
```
_Note: replace `<your config_id>` by your configuration ID without the < and >_
