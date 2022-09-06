### Location
/config/extended/scripts/QueueCleaner.bash

### Schedule
Runs every 15 minutes

### Log File Location
/config/logs/QueueCleaner.txt (Viewable from within Sonarr Web Interface, under "System" -> "Log Files")

### Purpose
Downloads that fail to auto-import by Sonarr are considered to be stuck, the script will use Sonarr's built in function to remove the stuck download from the queue and add it to the blocklist. This allows Sonarr to perform a new search for the item.