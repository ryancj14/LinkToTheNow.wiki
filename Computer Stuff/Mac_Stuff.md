# Mac Stuff

## Finder

SHIFT+COMMAND+H – opens the Home directory in finder

When in the Home directory, click File > Add to Sidebar, to make it available from the sidebar

***

My mac seems to have a problem updating. If it doesn't work, make sure you have enought space for it first and then if it still doesn't work (restarts but doesn't install), you can try this:



...
***
## My Custom Commands
jarvis - starts up my Immerse 2020 work websites
```bash
#Opens my work websites
function jarvis() {
        echo "\"Time to work for a living...\""
        echo -e "\\t-Tony Stark"
        sleep 4
        open -a "Google Chrome" https://docs.google.com/spreadsheets/d/1W2j4s4HYu-WqoBLJrepEsBzCwmwIQCNI4_RISpuunew/edit#gid=0
        open -a "Google Chrome" https://discord.com/channels/706971946071359538/706972041982771252
        open -a "Google Chrome" https://mail.google.com/mail
        open -a "Google Chrome" https://drive.google.com/drive/folders/14V3GIiRtgyBFTuX7derpXNd3gUBocEbj
        open -a "Google Chrome" https://github.com/byuccl/GoogleDeviceRep/wiki
        open -a "Google Chrome" https://trello.com/b/K8DpQEEB/immerse-site
}
```

friday - starts up my fun spreadsheets
```bash
#Opens my fun spreadsheets
function friday() {
        echo "Running Calculations..."
        sleep 4
        open -a "Google Chrome" https://drive.google.com/drive/my-drive
        open -a "Google Chrome" https://docs.google.com/spreadsheets/d/1yFjMPB9voyqtemXVDYSSGXYY8WnZgGebN0PYxIze6Vo/edit#gid=376148457
        open -a "Google Chrome" https://docs.google.com/spreadsheets/d/1a4quHT92s3GZ2fR9GR3NW5iKw4NDSu_dh173KMg27hE/edit#gid=1789272768
        open -a "Google Chrome" https://docs.google.com/spreadsheets/d/1gJC1TUTwrdl0sio4Xv_PxA1HJQrEws_e1Eh0pvKP2I0/edit#gid=1423412127
        open -a "Google Chrome" https://docs.google.com/spreadsheets/d/1NHCSSYmzQ-2YdOrUZeMrsrvYriqPHwIYDU1YtddXoTg/edit#gid=967741890
        open -a "Google Chrome" https://docs.google.com/document/d/1PuKW3KiwIdnZGrN-kOY9ck0LoCEVov7Uc3LxnRSg7hE/edit
        open -a "Google Chrome" https://docs.google.com/document/d/1lNPmhxesOx6RwfOcwK-uuXIt8Oso06UAS7Jgk9St4tM/edit
        open -a "Google Chrome" https://docs.google.com/spreadsheets/d/11o16n8cR5XM_2Js3tjYJ_Sl-zGGTwa0G2vUi6roJiqY/edit#gid=852886442
}
```

