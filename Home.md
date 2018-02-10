Plug-In Multipollerserver für Cacti

![](https://github.com/multipollerserver/pictures/blob/master/cluster.gif)

So das lange angekündigte Plug-In "Multipollerserver" für die Cactiversion 0.2.1 UNIX ist online! ......

Dies war 2012 ... mittlerweile ist die Version 0.8.8h fertig und wurde im Juli 2016 veröffentlicht.

Die Idee zu diesem Plug-In kam mir Mitte 2010. Ich war auf der Suche nach einer Möglichkeit ein Cacti-Cluster oder auch ein multipolling in Cacti zu ermöglichen. Einer der Gründe war das ich mein System auf mehr als nur einem Server verteilen wollte umso eine schnellere Abarbeitung der Poller Instanzen zu erreichen.

Wenn die Zahl der Sources und der Geräte bei Cacti eine gewisse Größe annimmt, kann es passieren, dass die Pollerzeit von 5 Minuten nicht mehr ausreicht. Gründe dafür können neben der Anzahl der Geräte und Poller Items auch langsam antwortende Geräte sein.

Um dann auch die Menge an RRD-Files Händeln zu können blieb nur noch die Variante Linux und NFS um die Dateien auch an die Poller zu verteilen. Das ist auch der Grund wieso das Plug-In „Multipollerserver“ in der jetzigen Version NUR unter Linux funktioniert.

Es gibt zwei Ansätze um das Plug-In richtig nutzen zu können:

* Die RRD sowie die HTML Dateien auf ein Storage auslagern und dann die beiden Verzeichnisse per NFS an die Server mounten.
* Wenn man kein Storage zur Verfügung hat, gibt es auch die Möglichkeit auf dem Masterserver die Verzeichnisse per NFS-Server freizugeben.

Die Datenbank kann natürlich auch ausgelagert werden (spätestens wenn ein Cluster der Datenbank geplant ist).

Das Plug-In ist so programmiert, das es bei der Installation auf alle bereits angelegte Graphen, Sources etc. zugreifen kann. Es muss lediglich für jeden Host ein Pollerserver eingerichtet werden und weiter geht es. Ebenso ist eine Deinstallation jederzeit möglich. Hierbei werden die Original Dateien von Cacti wieder eingespielt und die Einträge in der Datenbank wieder gelöscht. Nach einem „Rebuild Poller Cache“ werden die Graphen wieder dem Server zugeordnet der das Polling für Cacti übernehmen soll.

Ich übernehme natürlich keine Garantie bei Datenverlust etc. Das Plug-In ist nur eine Möglichkeit um die Last auf mehrere Server zu verteilen. Ob das Plug-In produktiv eingesetzt wird, muss jeder User selber entscheiden. (Bei mir läuft schon die Vorgängerversion seit 1,5 Jahren ohne zu meckern.)

Da die Zusammenarbeit mit den Entwicklern der Cactisoftware sehr gut ist, hoffe ich dass auch weitere Versionen eine noch bessere Einbindung des Plug-Ins möglich machen.



Die Features:

* Cacti kann nun als Multipoller betrieben werden.
* Es gibt einen Master der die Hauptarbeit übernimmt.
* Mehrere Server teilen sich die Arbeit des Pollens.
* Jedem Device wird ein Pollerserver zugeordnet.
* Updaten auf eine neue Version ist möglich.
* Patches könne eingespielt werden.

 

Es gibt mehrere Varianten um das Plug-In einzusetzen und sein IT-Umfeld zu Monitoren. Ich habe hier die getesteten Varianten mal vorgestellt.

 

## Privatpersonen und kleine Firmen:

Bei dieser Variante der ist es ideal auf dem Masterserver einen NFS Server und einen MySQL-Server zu installieren und die folgenden Dateien über NFS freizugeben:

* Cacti-HTML Files
* Cacti-RRD Files
* Cacti-Log Files

Auf dem Pollerserver werden dann nur die Verzeichnisse gemountet und natürlich muss Spine auf dem System installiert sein.

Somit ist der Aufwand an Hardware am geringsten und die Schwierigkeit der Konfiguration hält sich in Grenzen. Diese Variante ist Ideal um das Plug-In mit wenig Aufwand zu testen.

 
![](https://github.com/multipollerserver/pictures/blob/master/vari1.gif)

Variante 1

## Small Business-Lösungen:

Bei dieser Variante ist es ideal die

* Cacti-HTML Files
* Cacti-RRD Files
* Cacti-Log Files

auf ein Storage auszulagern. Die Ordner werden mit NFS wieder auf den Servern gemountet und die Datenbank auf einen eigenen Server aufspielen. Somit sind die Daten auf allen Pollern dieselben, ein Backup funktioniert wunderbar und ein Update auf eine neue Cactiversion ist somit eigentlich keine große Sache.

Die einzelnen Server könne eigene Maschinen sein, die über das Netzwerk an das Storage angeschlossen sind. Somit ist unter Linux das mounten der NFS Freigabe kein Problem.

Das System ist erweiterbar solange man genug Server findet.

 
![](https://github.com/multipollerserver/pictures/blob/master/vari2.gif)

Variante 2

## Profi-Lösung:

Für eine perfekte Nutzung des Plug-Ins ist es ideal die

* Cacti-HTML Files
* Cacti-RRD Files
* Cacti-Log Files

ebenfalls auf ein Storage auszulagern. Die Ordner werden mit NFS wieder auf den Servern gemountet und die Datenbank auf einen eigenen Server aufspielen. Somit sind die Daten auf allen Pollern dieselben, ein Backup funktioniert wunderbar und ein Update auf eine neue Cactiversion ist somit eigentlich keine große Sache.

Dies funktioniert sogar wunderbar mit VMware ESXi als Unterbau und Ubuntu Version 12.04 oder 14 Server als Betriebssystem.

Dies ist meiner Meinung nach die beste Lösung und wird von mir auch erfolgreich eingesetzt.

 

![](https://github.com/multipollerserver/pictures/blob/master/vari3.gif)

Variante 3
 

Das Plug-In kann mit den Dateien eines bestehenden Cacti weiterarbeiten. Es gehen keine Graphen oder Daten verloren. Wenn das Plug-In wieder deinstalliert wird, gehen ebenfalls keine Graphen verloren.

Leider müssen für die Installation 3 Dateien aus dem Core gepatcht werden, da sonst das Plug-In nicht arbeiten kann. Das Patchen passiert aber bei der Installation und als User bekommt man davon nichts mit. Die Dateien werden übrigens gebackupt und bei der Deinstallation wieder zurückgeschrieben.

 