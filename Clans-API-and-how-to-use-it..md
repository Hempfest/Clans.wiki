## Importing w/ pom
```
<repository>
    <id>jitpack.io</id>
    <url>https://jitpack.io</url>
</repository>

<dependency>
    <groupId>com.github.Hempfest</groupId>
    <artifactId>HempCore</artifactId>
    <version>1.0.6</version>
</dependency>
<dependency>
    <groupId>com.github.Hempfest</groupId>
    <artifactId>Clans</artifactId>
    <version>2.0.8-R4</version>
</dependency>
```

## Event List
```
    @EventHandler
    public void onClanChat(ClanChatEvent event) {
        
    }
    
    @EventHandler
    public void onAllyChat(AllyChatEvent event) {
        
    }

    @EventHandler
    public void onPlayerMove(ClaimResidentEvent event) {
        
    }

    @EventHandler
    public void onRaidShieldChange(RaidShieldEvent event) {
            
    }
    
    @EventHandler
    public void onClaimInteract(ClaimBuildEvent event) {
            
    }
    
    @EventHandler
    public void onPlayerKill(PlayerKillPlayerEvent event) {
            
    }

    @EventHandler
    public void onPlayerHit(PlayerPunchPlayerEvent event) {
            
    }

    @EventHandler
    public void onPlayerShoot(PlayerShootPlayerEvent event) {
            
    }

    @EventHandler
    public void onTabInsert(TabInsertEvent event) {

    }

    @EventHandler
    public void onCommand(SubCommandEvent event) {

    }
```

Let's learn some quick things to get you started modifying things using clans API and events.

## Modifying your first event. 

(Example, sends a message to the claim owner that a player is in their claim)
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

## Accessing cached clan objects

(Alternative to new instances)
```JAVA
// Grabbing a clan object using the player as the key
Clan clan = HempfestClans.clanManager(player);

// Grabbing a clan object using a clanId as the key
Clan clan = Clan.clanUtil.getClan(clanId);

// Using stream() to scramble for a result (not sure why but this be how)
Clan clan = Clan.clanUtil.getClans.stream().filter(c -> Objects.equals(c.getClanID, clanId)).findFirst().orElse(null);
```

## Retrieving a clan's ID or Tag

```JAVA
String id = Clan.clanUtil.getClanID(clanName);

String tag = Clan.clanUtil.getClanTag(clanId);
```

## Know your Util

```JAVA 
public Clan clan = new Clan(clanID); //- [A clan object class for getting clan information by clan id.]
```

```JAVA 
public Claim claim = new Claim(claimID); //- [A claim object class for getting stats regarding a claim by id.]
```

```JAVA 
public ClanUtil clanUtil = new ClanUtil(); //- [Utility class for setting clan information and getting player information]
```

```JAVA 
public ClaimUtil claimUtil = new ClaimUtil(); //- [Utility class for setting claim information]
```

```JAVA 
public StringLibrary lib = new StringLibrary(); //- [Utility class for handling player messaging and list pagination.]
```

***
