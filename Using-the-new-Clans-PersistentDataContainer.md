Example of storing a location within a clans metaData:

```JAVA
		// Get and check if a clan has meta data through a present HUID.
		// An HUID is similar to a UUID but only contains 6 characters.
		// HUID was added to HempCore in version 2.0.6
        HUID id = clanUtil.getId(clanID);
		
		// Creating a clan instance to get the location.
		Clan clan = new Clan(clanID);	
		if (id != null) {
			clan.messageClan("Value already set retrieving..");
			
			// Attempting to load from a cached instance.
			ClanMeta meta = PersistentClan.loadTempInstance(id);
			
			// If the cached instance is null then well try to load a saved instance otherwise
			// loading from the cache.
			if (meta == null) {
				meta = PersistentClan.loadSavedInstance(id);
				clan.messageClan(meta.getId().toString() + "<- Current ID");
				for (String m : clan.getMembers()) {
					if (Bukkit.getPlayer(m) != null) {

						try {
							// Now using the HFEncoded class well deserialize the object and cast it to the object we need
							// which for us is a Location.
							// 
							// new HFEncoded(Object).serialized(); will convert any object into string format
							// but you wont have to use it with the meta data as that is handled automatically
							// just mentioning this for future notice.
							//
							// new HFEncoded(String).deserialized(); will convert any known object back into a usable
							// object maintaing the original objects values. Which is what we're using to get the location
							// back from the meta's string value. Then were simply teleporting our online clan members there.
							//
							Bukkit.getPlayer(m).teleport((Location) new HFEncoded(meta.value()).deserialized());
						} catch (IOException | ClassNotFoundException e) {
							e.printStackTrace();
						}
					}
				}
			} else {
				clan.messageClan(meta.getId().toString() + "<- Current ID (Cache)");
				for (String m : clan.getMembers()) {
					if (Bukkit.getPlayer(m) != null) {
						try {
							Bukkit.getPlayer(m).teleport((Location) new HFEncoded(meta.value()).deserialized());
						} catch (IOException | ClassNotFoundException e) {
							e.printStackTrace();
						}
					}
				}
			}
		} else {
			// If an HUID isnt present for the specified clan then they dont yet have any 
			// meta data stored so well make a new instance and save it.
			PersistentClan metaData = new PersistentClan(clanID);
			Location base = clan.getBase();
			
			// Well set an object here it can be any serializable object but in this example well
			// use a clans base location.
			metaData.setValue(base);
			
			// Save it to the cache
			metaData.storeTemp();
			
			// Save it directly to a data file.
			metaData.saveMeta();
			
		}


		// Other things can be accessed staticly aswell through the class PersistentClan
		// You can delete a stored Instance using PersistentClan.deleteInstance(HUID)

```