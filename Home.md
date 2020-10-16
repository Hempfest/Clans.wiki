# Welcome to the Clans wiki!

## If you're here as a plugin user
Im not fully familiar with setting up things like this but sit tight and listen close.
Ill explain everything ive done with the plugin and how it works.

Each section will be divided by clan actions and explanations.

_**Table of contents:**_
* [Clan creation](https://github.com/Hempfest/Clans/wiki/Creating-a-clan.)
* [Clan leaving/disbanding](https://github.com/Hempfest/Clans/wiki/Leaving-a-clan.)
* [Clan rank management](https://github.com/Hempfest/Clans/wiki/Clan-rank-management.)

## If you're here as a developer
Let's learn some quick things to get you started modifying things using clans API and events.

**Modifying** your first event. (Example, sends a message to the claim owner that a player is in their claim)
```JAVA
public class Utility implements Listener {

    List<Player> residents = new ArrayList<>();

    @EventHandler(priority = EventPriority.HIGH)
      public void onClaimUpdate(ClaimResidentEvent event) {
      event.setClaimTitle("&5Something cool", "%s owns this land");
      Player p = event.getResident();
      if (event.lastKnownExists()) {
          Claim claim = event.getClaim();
          if (!Arrays.asList(claim.getClan().getMembers()).contains(p.getName())) {
              if (!residents.contains(p)) {
                  residents.add(p);
                  claim.getClan().messageClan("&4&lBREACH &6> " + p.getName() + " is traversing clan land.");
              }
          }
      } else {
          if (residents.contains(p))
              residents.remove(p);
      }
     }

}
```