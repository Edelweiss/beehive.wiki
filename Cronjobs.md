* idno lookup xml und register update (papyrillio.beehive.idno) daily
* database backup to git (papyrillio.beehive.dump) daily

**View folder**

    cd /Users/Admin/Library/LaunchAgents/

**List launch agents**

    launchctl list | grep papy
        0    papyrillio.xsugar.coverage
        0    papyrillio.hgv.ipddata
        0    papyrillio.hgv.ddbser
        0    papyrillio.beehive.dump
        0    papyrillio.beehive.idno

**Start and stop launch agents**

    launchctl unload /Users/Admin/Library/LaunchAgents/papyrillio.beehive.idno.plist
    launchctl load /Users/Admin/Library/LaunchAgents/papyrillio.beehive.idno.plist
