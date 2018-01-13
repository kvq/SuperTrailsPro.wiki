## Trail IDS:
        PARTICLE TRAILS
       1 - Heart
       2 - Angry
       3 - Magic
       4 - Fun
       5 - Cloud
       6 - Witch
       7 - Ender
       8 - Green
       9 - Spark
       10 - Flame
       11 - White
       12 - Note
       13 - Snow
       14 - Water
       15 - Lava
       16 - Crit
       17 - Smoke
       18 - Spell
       19 - Enchant
       20 - Splash
       21 - Slime
       22 - Snowball
       23 - Void
       24 - LavaPop
         1.9+
       25 - Breath
       26 - Damage
       27 - EndRod
         1.11+
       28 - Totem
      
        BLOCKS
       from 100 to 153 - In config order
       
        RAIN
       201 - (Command example /trailsid CUSTOM id=201;rain=APPLE;w3=1 , w3 - cloud color)
       
        WINGS
       from 300 to 353 - In config order 
       (Command example (Colors) /trailsid CUSTOM id=300;w1=1;w2=2;w3=4
       (Pattern, w=50 apply pattern) /trailsid CUSTOM id=300;w1=50;pattern=PatternName)
                
        EVENT TRAILS
       401-407 - Confetti
       411-417 - Color Spin
       421-427 - Wings\Rain Builder Color
       431-437 - Fairy
## Additional values
        COLOR IDS
       1 - WHITE
       2 - BLACK
       3 - RED
       4 - YELLOW
       5 - GREEN
       6 - BLUE
       7 - Purple
       11 - GRAY
       12 - AQUA
       13 - MARMOREAL
       14 - DARK CYAN
       15 - PINK
       16 - DARK RED
       17 - ORANGE
      
        MODES
       0 - DEFAULT
       1 - CIRCLE
       2 - MAGICIAN
       3 - SHOOTER
       4 - SLINKY
       5 - PULSE
### API Methods:
`SuperTrailsAPI.setTrail(Player, Id int)`
`SuperTrailsAPI.getTrail(Player) - return int`

### PlayerData
`PlayerData data = SuperTrailsAPI.getPlayerData(Player);` <br/>
Get\Set mode <br/>
`data.getMode(); data.setMode(0);` <br/>
Set wings <br/>
`data.setWings(int, int, int); data.setTrail(wings_id);` <br/>
Reset player <br/>
`data.clear();` <br/>
Save <br/>
`data.save();` <br/>