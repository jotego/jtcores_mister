# JTCORES for MiSTer

This repository contains all of [Jotego's](https://twitter.com/topapate) cores and related files ready for usage on [MiSTer](https://github.com/MiSTer-devel/Main_MiSTer/wiki).

Jotego's arcade cores offer the most accurate arcade experience in modern hardware using FPGA technology.

Please support Jotego's work:
* Patreon: https://patreon.com/topapate
* Paypal: https://paypal.me/topapate
* Github: https://github.com/sponsors/jotego

Downloader development by theypsilon (support him on [Patreon](https://www.patreon.com/theypsilon))

## Download

You may download all of them at once as a zip through the [following link](https://github.com/jotego/jtcores_mister/archive/refs/heads/main.zip). Once you have them, place them as-is in your [properly initialised SD card](https://github.com/MiSTer-devel/mr-fusion), and everything should work out of the box.

The source code for these files is kept in independent repositories [here](https://github.com/jotego).

### Install all the files with Update All for MiSTer

[Update All](https://github.com/theypsilon/Update_All_MiSTer) will, by default, install all these files directly from your MiSTer. To also install the premium betas, open the Setting Screen that you can access by pressing up during Update All's countdown, and activate the premium option under JTCORES menu.

### Manual MiSTer Downloader Configuration

The [Downloader](https://github.com/MiSTer-devel/Downloader_MiSTer) tool can be configured for downloading all these files too. If you are not getting the files automatically, add manually this database to `/media/fat/downloader.ini`. Add these lines to the end of the file:

```ini
[jtcores]
db_url = https://raw.githubusercontent.com/jotego/jtcores_mister/main/jtbindb.json.zip

```

By default it won't include premium betas. To also include the premium betas, add the following filter to it:

```ini
[jtcores]
db_url = https://raw.githubusercontent.com/jotego/jtcores_mister/main/jtbindb.json.zip
filter = [mister]
```

#### List of Tags that you may use with the Downloader Filters:

`alternatives`, `arcade`, `arcade-cores`, `arcade-jt1942`, `arcade-jt1943`, `arcade-jt88game`, `arcade-jtajax`, `arcade-jtaliens`, `arcade-jtarblst`, `arcade-jtbiocom`, `arcade-jtblkout`, `arcade-jtbombjack`, `arcade-jtbtiger`, `arcade-jtbubl`, `arcade-jtcal50`, `arcade-jtcastle`, `arcade-jtcircus`, `arcade-jtcommnd`, `arcade-jtcomsc`, `arcade-jtcontra`, `arcade-jtcop`, `arcade-jtcps1`, `arcade-jtcps15`, `arcade-jtcps2`, `arcade-jtcps3`, `arcade-jtdd`, `arcade-jtdd2`, `arcade-jtddrbl`, `arcade-jtexed`, `arcade-jtflane`, `arcade-jtflstory`, `arcade-jtfround`, `arcade-jtgae1`, `arcade-jtgaiden`, `arcade-jtgals`, `arcade-jtgng`, `arcade-jtgrad3`, `arcade-jtgunsmk`, `arcade-jtharier`, `arcade-jtkarnov`, `arcade-jtkchamp`, `arcade-jtkicker`, `arcade-jtkiwi`, `arcade-jtktiger`, `arcade-jtkunio`, `arcade-jtlabrun`, `arcade-jtmeikyu`, `arcade-jtmidres`, `arcade-jtmikie`, `arcade-jtmx5k`, `arcade-jtmzone`, `arcade-jtnarc`, `arcade-jtnemsis`, `arcade-jtngp`, `arcade-jtngpc`, `arcade-jtninja`, `arcade-jtoutrun`, `arcade-jtpaclan`, `arcade-jtpang`, `arcade-jtparoda`, `arcade-jtpinpon`, `arcade-jtpktgal`, `arcade-jtpole`, `arcade-jtprmr`, `arcade-jtrastan`, `arcade-jtriders`, `arcade-jtroadf`, `arcade-jtroc`, `arcade-jtroller`, `arcade-jtrumble`, `arcade-jtrungun`, `arcade-jts16`, `arcade-jts16b`, `arcade-jts18`, `arcade-jtsarms`, `arcade-jtsbaskt`, `arcade-jtsectnz`, `arcade-jtsf`, `arcade-jtshanon`, `arcade-jtshouse`, `arcade-jtsimson`, `arcade-jtskykid`, `arcade-jtslap`, `arcade-jtslyspy`, `arcade-jtsys1`, `arcade-jttaitox`, `arcade-jtthundr`, `arcade-jttmnt`, `arcade-jttoki`, `arcade-jttora`, `arcade-jttrack`, `arcade-jttrojan`, `arcade-jttwin16`, `arcade-jtvigil`, `arcade-jtvlfied`, `arcade-jtwardnr`, `arcade-jtwc`, `arcade-jtwwfss`, `arcade-jtxmen`, `arcade-jtyiear`, `arcade-rbfs-only`, `controls_1_button`, `controls_2_buttons`, `controls_2_players`, `controls_3_buttons`, `controls_3_players`, `controls_4_buttons`, `controls_4_players`, `controls_6_buttons`, `controls_dial`, `controls_move_2-way`, `controls_move_4-way`, `controls_move_8-way`, `controls_spinner`, `controls_trackball`, `cores`, `mra`, `no-mad-entry-mra`, `screen_horizontal_scan_rate_15khz`, `screen_horizontal_scan_rate_31khz`, `screen_no_tate`, `screen_rotation_flip`, `screen_rotation_horizontal`, `screen_rotation_vertical_ccw`, `screen_rotation_vertical_ccw_no_flip`, `screen_rotation_vertical_cw`, `screen_rotation_vertical_cw_no_flip`, `screen_tate_ccw`, `screen_tate_ccw_no_flip`, `screen_tate_cw`, `screen_tate_cw_no_flip`, `screen_tate_flip`, `unlicensed_games`

### Other Platforms

These cores are also available for MiST, SiDi, NeptUNO, MultiCore and MultiCore 2+. For these platforms check the [JTBIN](https://github.com/jotego/jtbin) repository.
