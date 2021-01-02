# How does it work?
Let's start off by explaining how the claim titles are going to work as of v2.0.1+

## Claim messages
The newly designed claim notification system is extremely lightweight. If you wish to disable claim notification titles there is an option within the configuration. If you wish to customize the titles the only way is through development but there is a tutorial that can be found on Hempfest's youtube channel explaining how to modify the notification event. Once you walk into claimed land and remain traversing that same clans land the title will have only been sent once. Once you cross into another clans territory it will once more send one notification message alerting you of territory change. The same process applies when entering "Wilderness" or "Un-claimed" land if you will.

## What does the Raid Shield do?
You can set a custom time interval for the shields on and off period in the config.
It uses minecraft world time. Since there are 24000 ticks in a Minecraft day you have that much to work with from 0 till then. The default settings will start the raidshield at dawn and the raidshield will go down at dusk. Once the raidshield goes down this enables players in other clans with more clan power than yours to then overpower the land unclaiming and taking it as their own if they choose. Either way it enables raiding. 

### Every server has a limit
You can allot a specific amount of clan claims to each user using permission nodes.
With this even the weakest link of a clan can provide land for the group.

**v2.1.0**+ : ``` Added replacement system for claim.# permission nodes now allowing clan size and power to effect max claim count. (Banks addon: Every $100 deposited buys your claim 3-4 extra claims regardless of current max claim count) - [NOTE: When this option is enabled the same permission nodes that were used before for claim limits per player can now be used as claim hard caps for specified groups! So aim high i suggest giving default groups atleast 100 claims for a hard-cap. Doing that with this option will not give them that amount of claims but instead allow them to achieve it over time while growing the clan.] ```

