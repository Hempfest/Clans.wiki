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

**Know your Util**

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
