Welcome to the Raspberry-Internet-Radio wiki!

Raspberry-Internet-Radio




Installiert ein Raspbian - Image auf eine SD Karte

z.B. mit 	https://www.balena.io/etcher/
oder		https://www.raspberrypi.org/downloads/
		

- wenn möglich kann man danach schon die config.txt  auf das verwendete DAC ändern

	[pi4]
	dtoverlay=hifiberry-dacplus


Für die Einrichtung ohne Monitor ist SSH zu aktivierten und das Netzwerk zu verbinden bzw WLAN aktivieren.

Wenn Raspbian auf eine SD-Karte geladen ist, sind zwei Partitionen. Die erste, die kleinere, ist die Boot-Partition. Legt eine lehre Datei mit dem Namen ssh in diese.

WLAN aktivieren: 
Um den WLAN-Zugriff zu aktivieren, erstellt in der Boot-Partition der SD-Karte (/boot) eine Datei mit dem Namen "wpa_supplicant.conf" (die Dateierweiterung hier ist .conf – kein .txt dahinter stellen, sonst funktioniert es nicht) mit folgendem Inhalt: 

ctrl_interface=DIR=/var/run/wpa_supplicant GROUP=netdev
update_config=1

network={
ssid="<Ihr_SSID>"
psk="<Ihr_Passwort>"
}

Ersetzt die Einträge "<Ihr_SSID>" und "<Ihr_Passwort>" durch die für euer Netzwerk gültigen Werte und speichert die Datei. 


Starten den Raspi mit SD-Karte

Wartet ein wenig bis der Pi richtig hochgefahren ist und prüft, ob der Pi über SSH verfügbar ist. Pingt hierfür den Pi mit dem folgenden Befehl an: 

ping raspberrypi.localation

oder schaut in euren Router – Configuration welche IP Addresse euer PI zugewiesen ist.

Das Standard-Passwort für den SSH-Zugriff ist raspberry.

raspi-config

Das Raspberry Pi-Konfigurationstool wo man spezifischen Einstellungen wie das Tastaturlayout uvm. ändern kann.
Auch emfehlenswert ist die Einstellung für die Verwendung der gesamten Kapazität der MicroSD-Karte. Dies kann über den Eintrag "Advanced Options -> Expand Filesystem" erledigt werden.

Startet nun den Raspberry Pi neu, damit die gemachten Änderungen übernommen werden.


Update / Upgrade

Schließlich ist das System noch auf den aktuellen Stand zu bringen. 

Stellt wieder die SSH-Verbindung zum Raspberry Pi:

ssh pi@raspberrypi.local

Verwendt für die Aktualisierung des Systems die integrierte Paketverwaltung. Mit den folgenden Befehlen wird dies erledigt:

sudo apt-get update && sudo apt-get upgrade -y 


Software Installation ..


sudo apt-get install apache2

sudo apt-get install php
		
sudo apt-get install mpd mpc alsa-utils

und zum Abschluss … sudo reboot


So jetzt ist der Webserver auf dem Pi online..

Per Browser den Pi Aufrufen…
192.168. …. (eure IP des Pi)
da sollte die „Apache2 Debian Default Page“ erscheinen…

Wenn Ihr euch als root Benutzer mit SSH anmelden möchtet, müsst Ihr die Konfiguration von SSHD bearbeiten.

Mit dem Standard Benutzer auf dem Raspberry Pi über SSH Anmelden (Ich verwende Putty Client)
Root Passwort änderte ihr mit  sudo passwd root  (Verwendet ein sicheres Passwort am besten mit groß- und klein Buchstaben, Zahlen und Sonderzeichen)

sshd_config Datei bearbeiten  sudo nano /etc/ssh/sshd_config

Sucht folgenden Eintrag #PermitRootLogin without-password
Entfernt die  # 
und ändert den Eintrag wie folgt:  PermitRootLogin yes

Mit  STRG + O -> Enter  speichern und  STRG + X  beendet den Nano-Editor
Mit  sudo reboot wird ein Neustart vom Pi gemacht
Jetzt könnt Ihr euch als root Benutzer anmelden.


MDP Einstellen
Musikverzeichnis anpassen
Standardmäßig prüft MPD die beiden Verzeichnisse:

/var/lib/mpd/music/ auf Musik
/var/lib/mpd/playlists/ auf Playlisten

Man kann aber die beiden Verzeichnisse auch abändern, um die Musik im Home-Verzeichnis abzuspeichern. Dafür ist in der mpd.config der Eintrag entsprechend abzuändern.

Schritt 3: Die Playlist
Der Player läuft jetzt quasi, aber die Playlist mit den einzelnen Radiostreams fehlt noch. Diese kommt in das Verzeichnis /var/lib/mpd/playlists .

Dazu wird mit dem Editor eine Textdatei angelegt, die die Adressen zu den einzelnen Radiostationen enthält.
Der Dateiname muss mit .m3u enden.
Es gibt aber auch ne menge m3u listen im Internet….

pi@raspberrypi ~ $ sudo nano /var/lib/mpd/playlists/internetradio.m3u
Hier ein paar Beispielstreams:

https://swr-swr3-live.cast.addradio.de/swr/swr3/live/mp3/128/stream.mp3
http://stream.laut.fm/best_of_80s
http://stream.laut.fm/maximix
http://stream.laut.fm/eurosmoothjazz
http://stream.laut.fm/jahfari
http://stream.laut.fm/just80s
http://stream.laut.fm/rockin_c
https://stream.absolutradio.de/relax/mp3-160/stream.absolutradio.de/
https://stream.absolutradio.de/hot/mp3-160/stream.absolutradio.de/
https://stream.absolutradio.de/hq/mp3-160/stream.absolutradio.de/

Speichern nicht vergessen! Im Falle des hier benutzten Editors nano geht das mit der Tastenkombination Strg+o, ENTER und Strg+x.
Die eben erstellte Playlist wird mit folgendem Kommando geladen:

pi@raspberrypi ~ $ mpc load internetradio
loading: internetradio
Mit dem Kommando

pi@raspberrypi ~ $ mpc play 3
startet man z.B. den 3. Stream (Titel) der Playlist
Mit dem Kommando

pi@raspberrypi ~ $ mpc stop
stoppt man die Wiedergabe

Um den mpd und die Befehle, welcher mpc versteht, kennen zu lernen, kann man mittels mpc help. sich alle Befehle auflisten lassen.
MPC Befehle Liste:
Usage: mpc [options] <command> [<arguments>]
mpc version: 0.31

Options:
  -v, --verbose                   Give verbose output
  -q, --quiet                     Suppress status message
  -q, --no-status                 synonym for --quiet
  -h, --host=<host>               Connect to server on <host>
  -P, --password=<password>       Connect to server using password <password>
  -p, --port=<port>               Connect to server port <port>
  -f, --format=<format>           Print status with format <format>
  -w, --wait                      Wait for operation to finish (e.g. database update)
  -r, --range=[<start>]:[<end>]   Operate on a range (e.g. when loading a playlist)

Commands:
  mpc                                                   Display status
  mpc add <uri>                                         Add a song to the queue
  mpc crop                                              Remove all but the currently playing song
  mpc current                                           Show the currently playing song
  mpc del <position>                                    Remove a song from the queue
  mpc play [<position>]                                 Start playing at <position>
  mpc next                                              Play the next song in the queue
  mpc prev                                              Play the previous song in the queue
  mpc pause                                             Pauses the currently playing song
  mpc pause-if-playing                                  Pauses the currently playing song; exits with failure if not playing
  mpc toggle                                            Toggles Play/Pause, plays if stopped
  mpc cdprev                                            Compact disk player-like previous command
  mpc stop                                              Stop playback
  mpc seek [+-][HH:MM:SS]|<0-100>%                      Seeks to the specified position
  mpc seekthrough [+-][HH:MM:SS]                        Seeks by an amount of time within the song and playlist
  mpc clear                                             Clear the queue
  mpc outputs                                           Show the current outputs
  mpc enable [only] <output # or name> [...]            Enable output(s)
  mpc disable [only] <output # or name> [...]           Disable output(s)
  mpc toggleoutput <output # or name> [...]             Toggle output(s)
  mpc queued                                            Show the next queued song
  mpc shuffle                                           Shuffle the queue
  mpc move <from> <to>                                  Move song in queue
  mpc playlist [<playlist>]                             Print <playlist>
  mpc listall [<file>]                                  List all songs in the music dir
  mpc ls [<directory>]                                  List the contents of <directory>
  mpc lsplaylists                                       List currently available playlists
  mpc load <file>                                       Load <file> into the queue
  mpc insert <uri>                                      Insert a song to the queue after the current track
  mpc prio <prio> <position/range> ...                  Change song priorities in the queue
  mpc save <file>                                       Save a queue as <file>
  mpc rm <file>                                         Remove a playlist
  mpc volume [+-]<num>                                  Set volume to <num> or adjusts by [+-]<num>
  mpc repeat <on|off>                                   Toggle repeat mode, or specify state
  mpc random <on|off>                                   Toggle random mode, or specify state
  mpc single <on|off>                                   Toggle single mode, or specify state
  mpc consume <on|off>                                  Toggle consume mode, or specify state
  mpc search <type> <query>                             Search for a song
  mpc searchadd <type> <query>                          Search songs and add them to the queue
  mpc find <type> <query>                               Find a song (exact match)
  mpc findadd <type> <query>                            Find songs and add them to the queue
  mpc searchplay <pattern>                              Find and play a song in the queue
  mpc list <type> [<type> <query>]                      Show all tags of <type>
  mpc crossfade [<seconds>]                             Set and display crossfade settings
  mpc clearerror                                        Clear the current error
  mpc mixrampdb [<dB>]                                  Set and display mixrampdb settings
  mpc mixrampdelay [<seconds>]                          Set and display mixrampdelay settings
  mpc update [<path>]                                   Scan music directory for updates
  mpc rescan [<path>]                                   Rescan music directory (including unchanged files)
  mpc sticker <uri> <get|set|list|delete|find> [args..] Sticker management
  mpc stats                                             Display statistics about MPD
  mpc version                                           Report version of MPD
  mpc idle [events]                                     Idle until an event occurs
  mpc idleloop [events]                                 Continuously idle until an event occurs
  mpc replaygain [off|track|album]                      Set or display the replay gain mode
  mpc channels                                          List the channels that other clients have subscribed to.
  mpc sendmessage <channel> <message>                   Send a message to the specified channel.
  mpc waitmessage <channel>                             Wait for at least one message on the specified channel.
  mpc subscribe <channel>                               Subscribe to the specified channel and continuously receive messages.

See man 1 mpc for more information about mpc commands and options

Grundsystem ist OK… Das wars fast ..

So sieht mein Prototyp aus:




Hardware bei dem Prototyp:

-Raspberry Pi 4 mit 2 MB RAM (naja hab später noch mehr mit dem Radio vor…)
-DAC (Pi HAT) Pifi DAC+
-Stereo Verstärker und Lautsprecher (aus alten Aktivboxen mit Verstärker und Netzteil)
-das originale Netzteil des Pi und das 12V Netzteil der Aktivboxen hab ich im Gehäse mit untergebracht. (in der nächsten Version gibt es nur noch ein Netzteil und einen 5V Verstärker)

-einen kleinen Lüfter per 5V lass ich noch zwischen den Pi und dem HAT blasen. Sind Passivkühler auf dem Pi geklebt.

Der Pi läuft immer nur der Verstärker wird bei bedarf eingeschalten. So hab ich die Möglichkeit noch andere Sachen und Programme (Wetter und Temperatur) immer laufen zu lassen auch wenn keiner gerade Musik hört.

Software:
Steht das Grungsystem mit MPD kann man per SSH eigentlich alles schon machen und mit den Befehlen und eigenen Scripts loslegen.

Habe auch andere SYSTEME wie

https://github.com/project-owner/PeppyPlayers.doc/wiki
 
oder https://volumio.org ausprobiert. Sind ok… mir aber zu viel auf meinem Radio…

Daher hab ich eine einfache Lösung gesucht… und mir einfach den Webserver des Pi‘s mit einer einfachen Steuerung versehen.

Die index.html im Ordner var/www/html/ meine Hompage mit meinen Projekten und dabei die Steuerung des Radios.

Beispiel: index.html

<!DOCTYPE html>
<html>
<head>
<body>
<p style="text-align: center;"><span style="font-size: 28pt;">Pi Universal</span></p>
<p>&nbsp;</p>
<hr />
<p>&nbsp;</p>
<p>
</a><a title="radiophp" href="radio.php" target="">Internetradio...(Prototype) </a></p>
</a><a title="radio_pi" href="radio_pi.php" target="">Radio Pi...(NEU) </a></p>
</a><a title="radio_pi" href="radio_config.php" target="">Radio Pi...(Config) </a></p>
….
….
</body>
</html>

Beispiel: radio.php

<?php
    if(isset($_GET['off17']))
        {
                        echo "SWR3 1 is off";
                        shell_exec("mpc stop");
        }
            else if(isset($_GET['on17']))
            {
                        echo "SWR3 Webradio  is on";
                        shell_exec("mpc play 1");
            }
            else if(isset($_GET['on22']))
            {
                        echo "Playlist 2 is on";
                        shell_exec("mpc play 2");
            }
            else if(isset($_GET['off22']))
            {
                        echo "Play is off";
                        shell_exec("mpc stop");
            }
?>
 <html>
<head>
<meta name="viewport" content="width=device-width" />
<title>Raspberry Pi Controlled Radio</title>
</head>
       <body>
       <center><h1>Internet-Radio </h1>      
         <form method="get" action="radio.php">                
            <input type="submit" style = "font-size: 14 pt" value="OFF" name="off17">
            <input type="submit" style = "font-size: 14 pt" value="ON" name="on17">
            </a></p>
            <input type="submit" style = "font-size: 14 pt" value="OFF" name="off22">
            <input type="submit" style = "font-size: 14 pt" value="ON" name="on22">
         </form>
</a></p>
 <p><a>&nbsp; &nbsp;</a><a title="start" href="index.html" target="">HOME.. </a></p>  
</a></p>
</center>
   </body>
</html>

Das Radio läuft und läuft…. (seit etwa 2 Wochen ohne Probleme)
Bin aber weiter dabei es noch einfacher zu Steuern…


Bis Bald…

Schreibt mir einfach 
