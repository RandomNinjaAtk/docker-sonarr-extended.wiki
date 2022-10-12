### Location:
/config/extended/scripts/PlexNotify.bash

### Schedule
Triggered when Sonarr imports a download, using the Sonarr connect "custom scripts" feature. The Extras.bash script will also trigger this script after it completes processing Extras for a TV Series.

### Log File Location
/config/logs/PlexNotify.txt (Viewable from within Sonarr Web Interface, under "System" -> "Log Files")

### Purpose:
To notify Plex to scan the the imported TV Series folder instead of the entire library, this greatly speeds up scanning by using a targeted scan.

