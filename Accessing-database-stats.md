# Accessing database stats

TODO more documentation

#### Get the player stats

######  Using Bukkit's metadata API
I prefer this method as this probably won't change because it's in the Bukkit API.
```Java
    private PlayerStats getStats(Player player) {
        for (MetadataValue metadata : player.getMetadata("player_stats")) {
            if (metadata instanceof PlayerStats) {
                return (PlayerStats) metadata;
            }
        }

        //not found - pvp stats disabled or not loaded yet
        return null;
    }
```

***

###### Using ScoreboardStats API
```Java
    private PlayerStats getStatsWithInstance(Player player) {
        //returns null if the player isn't loaded yet
        return scoreboardstats.getStatsDatabase().getCachedStats(player);
        //WARNING: getStatsDatabase() can return null if pvpstats tracking is disabled
    }
```


***


#### Do something with it

```Java
    private void doSomething(Player player) {
        PlayerStats stats = getStats(player);
        stats.getKdr();
        stats.getKills();
        stats.getKillstreak();
        stats.getLastOnline();

        //set it to this value
        stats.setKills(5);
        //just increments it (+ 1)
        stats.incrementKills();
    }
```

***

#### Complete class

```Java
package yourdomain.yourplugin;

import com.github.games647.scoreboardstats.ScoreboardStats;
import com.github.games647.scoreboardstats.pvpstats.PlayerStats;

import org.bukkit.entity.Player;
import org.bukkit.metadata.MetadataValue;

public class DatabaseHook {

    private final ScoreboardStats scoreboardstats;

    public DatabaseHook(ScoreboardStats scoreboardstats) {
        this.scoreboardstats = scoreboardstats;
    }

    private PlayerStats getStats(Player player) {
        for (MetadataValue metadata : player.getMetadata("player_stats")) {
            if (metadata instanceof PlayerStats) {
                return (PlayerStats) metadata;
            }
        }

        //not found - pvp stats disabled or not loaded yet
        return null;
    }
    
    private PlayerStats getStatsWithInstance(Player player) {
        //returns null if the player isn't loaded yet
        return scoreboardstats.getStatsDatabase().getCachedStats(player);
        //WARNING: getStatsDatabase() can return null if pvpstats tracking is disabled
    }

    private void doSomething(Player player) {
        PlayerStats stats = getStats(player);
        stats.getKdr();
        stats.getKills();
        stats.getKillstreak();
        stats.getLastOnline();

        //set it to this value
        stats.setKills(5);
        //just increments it (+ 1)
        stats.incrementKills();
    }
}
```