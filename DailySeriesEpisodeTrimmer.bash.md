### Location:
/config/extended/scripts/DailySeriesEpisodeTrimmer.bash

### Schedule
Triggered when Sonarr imports a download, using the Sonarr connect "custom scripts" feature. The DailySeriesEpisodeTrimmer.bash script will also trigger this script after it completes processing Extras for a Series.

### Log File Location
/config/logs/DailySeriesEpisodeTrimmer.txt (Viewable from within Sonarr Web Interface, under "System" -> "Log Files")

### Purpose:
When enabled as a post-processing script, this restricts daily episodic series to the most recent 14 episodes. As new episodes are imported, old episodes are deleted an unmonitored, allowing for a rolling storage of the latest 14 episodes. 

