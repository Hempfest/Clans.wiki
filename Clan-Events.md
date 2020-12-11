## Event List
```
    // Modify the clan chat channel
    @EventHandler
    public void onClanChat(ClanChatEvent event) {
        
    }
    
    // Modify the ally chat channel
    @EventHandler
    public void onAllyChat(AllyChatEvent event) {
        
    }

    // (Ignored if Clans [Borders] addon is installed)
    // Modify what happens when users enter claimed land
    @EventHandler
    public void onPlayerMove(ClaimResidentEvent event) {
        
    }
    
    // Set custom raidshield titles / time intervals
    @EventHandler
    public void onRaidShieldChange(RaidShieldEvent event) {
            
    }
    
    // Modify what happens when a user interacts with claimed land
    @EventHandler
    public void onClaimInteract(ClaimBuildEvent event) {
            
    }
    
    // A helpful event that gets triggered when a player kills another player
    @EventHandler
    public void onPlayerKill(PlayerKillPlayerEvent event) {
            
    }

    // A helpful event that triggers when a player hits another player.
    @EventHandler
    public void onPlayerHit(PlayerPunchPlayerEvent event) {
            
    }

    // A helpful event that triggers when a player shoots another player.
    @EventHandler
    public void onPlayerShoot(PlayerShootPlayerEvent event) {
            
    }
    
    // Insert your own tab completion results for the /clan command
    @EventHandler
    public void onTabInsert(TabInsertEvent event) {

    }

    // Insert your added commands into the help menu for the /clan command
    @EventHandler
    public void onHelp(CommandHelpEvent event) {

    }

    // Insert your own /clan sub-commands
    // All successful code blocks must end with event.setReturn(value);
    @EventHandler
    public void onCommand(SubCommandEvent event) {

    }
```
