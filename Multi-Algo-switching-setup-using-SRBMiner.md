# Configuring for Multi-Algo switching using SRBMiner
***
Crypronote switching relay proxy, along with **same algo coin swithching** *on any miner and pool* allows **multi-algo switching** using existing and in development stratum protocols **on any pool**. So far, only SRBMiner and XMRig CPU support this type of switching.
 * SRBMiner can switch to all its supported algos, although with a miner-restart.
 * XMRig CPU can *instantly* switch to certain algos depending on the initial algo selected in its configuration. 
## Starting
1. See [Basic Configuration Guide for Switching Relay Proxy](https://github.com/hesido/cryptonote-switching-relay-proxy/wiki/Basic-Configuration) to get a general idea about configuration. 
1. [Download SRBMiner 1.6.7+](http://srbminer.com/download.html)
1. *Go to SRBMiner's directory*
1. Edit `pools-algoswitch.txt` in SRBMiner's directory to make it look like the following
![Pool Setup](https://images2.imgbox.com/ff/c1/Y1SbDJWP_o.png)
    * `127.0.0.1` ip is assuming proxy is running at the same machine as the miner, but this does not have to be the case, in case the proxy is running on another computer on your network, please provide the correct IP!
    * `"wallet":"multialgo"` is setting the miner to use coins defined in proxy's configuration, for the user named `multialgo`.
    * `"password":"mysuperrig"` is used to define your worker's name.
    * Since there's only one "pool" defined, be sure you don't have a comma (`,`) at the end of the pool setting.
1. *Go to Proxy's directory.*
1. If you do not already have a `config.json` file, rename `config.json_example` to `config.json`. 
![Rename](https://images2.imgbox.com/bc/98/LzDkIQTm_o.png)
1. We'll edit the config.json, by adding a user called `multialgo`:
![Add multialgo user](https://images2.imgbox.com/99/58/CZtqRZBv_o.png)
1. Now we'll add a coin, you can copy one of the coins we have created in the basic configuration tutorial:![Add Coin To multialgo user](https://images2.imgbox.com/67/df/2xP6fsw6_o.png)
    * You'll realise that we added two more properties, compared to the basic configuration:
        * `algo` tells the proxy what type of PoW algo the coin uses. The possible algo names are listed [here](#algo-names-table). `algo` is mandatory for different-algo coin switching.
        * `hashrate` tells the proxy the performance expected from this algo. `hashrate` is optional, but it's needed when you want to auto-switch between coins with the auto-profit switcher and also needed to correctly view the expected mining rate. If you do not provide a proper hashrate in config, it will try to get it from the miner. Hashrate in config has priority over miner declated hashrates, as multiple miners can connect to a single user with different hashrates.
1. Now add another coin with a different algo:
![adding second coin](https://images2.imgbox.com/da/63/OuQgJ8Jk_o.png)
    * You'll realize that the hashrate is slightly different. 
1. *Go **back** to SRBMiner's directory*
    * We'll edit the starting batch file to suit our proxy configuration.
1. Edit `start-algo-switching.bat` in SRB directory and make it look like:
![SRB Bat setup](https://images2.imgbox.com/d9/0b/aqS4lAJn_o.png)
    * This is so that miner starts with the first coin in list by default, so you do not lose time!
1. Run the proxy, and in a browser, type your proxy's IP and web port to see if the configuration was succesful-You should be seeing something similar to this after you select `multialgo` user:
![multialgoui](https://images2.imgbox.com/22/18/pprdg1ZO_o.png)
1. If you see your configuration working, you can start SRBMiner.

## Configuration Texts
Here are the resulting configuration texts for your copy/paste pleasure. **These are only the relevant parts, do not replace the whole file.**
### config.json (Cryptonote switching relay proxy)
```
   "multialgo": [
   {
       "symbol":"BitTubeOfficial",
       "algo":"cn-heavy/tube",
       "hashrate":8000,
       "name":"youraddress.customdifficulty",
       "host":"mining.bit.tube",
       "port":"17777",
       "url":"https://mining.bit.tube/",
       "api":"https://mining.bit.tube/api/",
       "ticker": {
           "marketname": "btc-tube"
          }
       },
       {
	"symbol":"Haven",
	"algo": "cn-heavy/xhv",
	"hashrate":8300,
	"name": "youraddress.customdifficulty",
	"host":"haven.ingest.cryptoknight.cc",
	"port":"5831",
	"url":"https://cryptoknight.cc/haven/",
        "api":"https://cryptoknight.cc/rpc/haven/",
	"ticker": {
	    "marketname":"btc-xhv"
	 }
   }
   ]
```
### pools-algoswitch.txt (SRBMiner)
```
{
"pools" :
[{"pool" : "127.0.0.1:2349", "wallet" : "multialgo", "password" : "mysuperrig"}]
}
```
### start-algo-switching.bat (SRBMiner)
```
SRBMiner-CN.exe --config Config\config-bittubev2.txt --pools pools-algoswitch.txt --logfile log-algo-switching.txt --usealgoswitching
```
## Algo names table
Cryptonote Switching Relay Proxy encourages use of XMRig standard names, but you can also use SRBMiners's own algo names in the confi
uration of the proxy. Your specific coin name may not be listed here, but if you know the correct algorhythm, everything should work OK.

|Algo Name      |  Example Coin(s)  | Notes |
|---------------|-------------------|-------|
|cryptonight/0	       | MoneroClassic| Original Cryptonight -ASIC friendly, Monero PoW|
|cryptonight/1         | Monero V7 | Also known as monero7 and CryptoNightV7 |
|cryptonight/2         | Monero V8 | Latest Monero Algo |
|cryptonight/xtl       | N/A | Stellite's old algo|
|cryptonight/msr       | N/A | Masari's old algo, also known as CN-fast |
|cryptonight/xao       | Alloy ||
|cryptonight/rto       | Arto ||
|cryptonight-lite/0    | N/A | Original/old CryptoNight-Lite |
|cryptonight-lite/1    | Aeon ||
|cryptonight-lite/ipbc | N/A | Old Bittube Algo, no longer in use |
|cryptonight-heavy     | Loki ||
|cryptonight-heavy/xhv | Haven / ItaloCoin ||
|cryptonight-heavy/tube| Bittube / IPBC||
|cryptonight/b2n       | B2N ||
|cryptonight/mkt       | MarketCash ||
|cryptonight/mox       | Red ||
|cryptonight/dark		|Dark|		|    
|cryptonight/fest		|Festival|	|   
|cryptonight/xwp		|Awap|		|
|cryptonight/upx		|Upx|		|           
|cryptonight/hyc		|Hycon|		|
|cryptonight/xtlv9		|Stellite| Latest Stellite Algo (stellitev8)	|   
|cryptonight/web		|Webchain|	|      
|cryptonight-pico/trtl		|Turtle|	|
|cryptonight/fast2		|Masari|		|          
|cryptonight/gpu		|Ryo| |      
