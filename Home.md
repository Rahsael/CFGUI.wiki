# The Official Carrion Fields Client

This is a full-featured, easy-to-install Mudlet package specially tailored to the multiplayer game **[Carrion Fields](www.carrionfields.net)**.

![Screenshot](https://cdn.discordapp.com/attachments/523568680140013598/705441091205202011/unknown.png)

The Carrion Fields client comes included by default with Mudlet versions 4.8 and higher. Simply select "Carrion Fields" from the default MUDs list. Download Mudlet at [www.mudlet.org](www.mudlet.org) and visit Carrion Fields at [www.carrionfields.net](www.carrionfields.net) and connect to carrionfields.net:4449

**To install or re-install the Carrion Fields Mudlet Skin:**
Copy and paste the following line of code into the input bar and hit enter:

> lua function d(a,b)if not b:find("CFGUI",1,true)then return end installPackage(b)os.remove(b)cecho("Package installed!\n")end registerAnonymousEventHandler("sysDownloadDone","d")downloadFile(getMudletHomeDir().."/CFGUI.zip","https://github.com/Rahsael/CFGUI/releases/latest/download/CFGUI.zip")

Send questions, bugs, or feature requests to rahsael@carrionfields.com