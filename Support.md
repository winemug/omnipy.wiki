Join us in the [OmniCore](https://omnicore-pdm.slack.com/) slack space using this [invitation link](https://join.slack.com/t/omnicore-pdm/shared_invite/enQtNTk2MzYxOTAwNDUyLWNkZTBlYjk0ZWU1YTA1ZjA4OGVlOWQ3YWZkNmNkNzk0YjdhMWM0NmQ3ZTRiM2I3ZDVkNGYyYWJiYTM5Yjc2YjM)

Following channels are available:

* #general: Casual information exchange
* #omnipy: Feature and project status updates
* #omnipy-support: To get you going setting up AndroidAPS with omnipy
* #omnipy-dev: If you have ideas and/or feel like contributing

You can also contact me privately via [e-mail](mailto:barisk@gmail.com) or on [facebook](https://www.facebook.com/barisk). I respond to all queries, just give it some time.

### How to save and provide log files

In some cases it may be necessary to send or post log files (for example to the #omnipy-support slack channel). To do this, follow these steps:

1. On a Windows machine, install [WinSCP](https://winscp.net/eng/download.php) or equivalent. On a mac, [FileZilla](https://filezilla-project.org/download.php?platform=osx) is recommended. 

2. Use it to create a SFTP connection to your Raspberry Pi. The default login is pi, password omnipy.

3. Navigate to the /home/pi/omnipy/data directory, sort by latest date and copy the latest omnipy.log, packet.log, pod.json, and pod.db to your machine. Post these logs to the #omnipy-support slack channel. (Not all logs may necessarily be needed but it is sensible to post them all).
