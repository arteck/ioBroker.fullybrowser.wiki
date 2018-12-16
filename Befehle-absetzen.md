mit einem `setState` kann man die einzelnen Commands steuern

als Beispiel:
* setState('fullyBrowser.0.xxx_xxx_xxx_xxx.Commands.screenOff', true);

hiermit wird das Display ausgeschaltet


eine Besonderheit hier bietet der `setStringSetting ` Parameter
hier kann man laut Fully Browser API unterschiedliche Befehle absetzten

als Beispiel im JacaScript:
* setState('fullyBrowser.0.xxx_xxx_xxx_xxx.Commands.setStringSetting', '&key=screenBrightness&value=20');

oder als String Parameter direkt

![keys](https://github.com/arteck/iobroker.fullybrowser/blob/master/doku/keys2.png)


hier wird die Displayhelligkeit auf 20% gesetzt


# 
die einzelnen Parameter (Keys) können im Fully Browser unter Settings dazugeschaltet werden 

![keys](https://github.com/arteck/iobroker.fullybrowser/blob/master/doku/keys.png)

