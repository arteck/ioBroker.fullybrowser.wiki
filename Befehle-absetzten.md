mit einem `setState` kann man die einzelnen Commands steuern

als Beispiel:
* setState('fullyBrowser.0.xxx_xxx_xxx_xxx.Commands.screenOff', true);

hiermit wird das Display ausgeschaltet


eine Besonderheit hier bietet der `setStringSetting `
hier kann man laut API unterschiedliche Befehle absetzten

als Beispiel :
* setState('fullyBrowser.0.xxx_xxx_xxx_xxx.Commands.setStringSetting', '&key=screenBrightness&value=20');

hiermit wird die Displayhelligkeit auf 20% gesetzt
# 
die einzelnen Keys können im Fully Browser unter Settings dazugeschaltet werden 

![keys](https://github.com/arteck/iobroker.fullyBrowser/blob/master/doku/keys.png)

