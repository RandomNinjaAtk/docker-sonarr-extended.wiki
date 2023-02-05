### Location
/config/extended/scripts/Youtube-Series-Downloader.bash

### Schedule
Runs shortly after startup, then every hour

### Log File Location
/config/logs/Youtube-Series-Downloader.bash (Viewable from within Sonarr Web Interface, under "System" -> "Log Files")

### Purpose
This script will automatically download episodes for Sonarr series that have their network set as "Youtube". The files will download to the following location `/config/temp` before import and are named properly to allow Sonarr to import them automatically. No user intervention is needed when this is enabled.

It only downloads episodes for episodes that are monitored and have no existing file, it does not perform upgrades...