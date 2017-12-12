# Details: linuxmuster-client-extras

Für den Ubuntu-Client existieren verschiedene add-ons, die im Paket linuxmuster-client-extras zusammengefasst sind 
Hier soll ein kurzer Überblick über die Zusatzfunktionen gegeben werden:

**create-desktop-icons**: 
Fügt Schülern und/oder Lehrern Icons auf dem Desktop ein, die in Tauschverzeichnissen auf dem Server bereitgestellt werden

**set-default-printer**: 
Richtet anhand des Rechnernamens und Übereinstimmungen mit installierten Druckern den Standarddrucker ein.

**setup-italc-rooms**: 
Passt die Konfigurationsdateien so an, dass Lehrer durch den private-key im Lehrertauschverzeichnis italc starten können. Die erforderlichen Konfigurationsdateien für die unterschiedli
chen Unterrichtsräume können mit 
''sophomorix-workstation'' auf dem Server erstellt werden.

**check-shutdown**: 
Richtet einen auto-shutdown ein, der vom Benutzer abgebrochen werden kann. 

**watch-my-home**: 
Warnt den Benutzer, wenn er in das flüchtige lokale home speichert (statt nach „Home_auf_Server“).

**show-server-information**
Gibt Informationen auf dem Desktop des angemeldeten Benutzers aus, die in dessen Heimatverzeichnis auf dem Server liegen.


# Dokumentation

Das Paket ''linuxmuster-client-extras'' beinhaltet verschiedene Werkzeuge, die nach der Installation des Pakets allerdings noch nicht aktiv sind. 
Sie werden beim Anmeldevorgang ab bzw. werden gestartet und sind während der Anmeldung aktiv. Für die korrekte Startreihenfolge gibt es einen Mechanismus der auch andere/eigene (shell-
, perl-, ...)Scripte beim Anmelden starten kann. 

Dieser Mechanismus ist in ''linuxmuster-client-extras-setup'' umgesetzt. 


## Anmeldescripte verwalten

Anmeldescripte werden mit ''linuxmuster-client-extras-setup --type login'' verwaltet.


Weitere Optionen:

*  ''-h'': zeigt die Hilfe

*  ''-i'': Gibt Informationen zu den aktiven Anmeldescripten aus

*  `--on --order XXX /PFAD/SCRIPTNAME`: Fügt das Script ''/PFAD/SCRIPTNAME'' zur Anmeldung hinzu, die Option `--order XXX` benötigt eine dreistell
ige Zahl (XXX), die angibt wie das Script zeitlich in den Ablauf integriert werden soll (Reihenfolge siehe Information ''-i'').

* `--off /PFAD/SCRIPTNAME`: Entfernt das Script ''/PFAD/SCRIPTNAME'' aus der Anmeldung. Zukünftig soll es auch möglich sein, den Scriptnamen aus der Information (''-i'') zum Entfernen zu benutzen.

Technischer Hintergrund: 

*  Angestossen wird die Abarbeitung durch''/etc/xdg/autostart/linuxmuster-client-extras.desktop''

*  Dadurch wird das Script ''/usr/bin/linuxmuster-client-extras-login'' ausgeführt, welches die in  ''/etc/linuxmuster-client/extras/login-enabled'' verlinkten Scripte beim login mit userrechten in asciibetischer Reihenfolge abarbeitet.

Beispiele:

`# linuxmuster-client-extras-setup --type login -i` gibt die Scripte aus, die in der Reihenfolge entsprechend ihrer vorangestellten Zahl beim Anmelden ausgeführt werden.
 Die Ausgabe könnte so aussehen:

     client#  linuxmuster-client-extras-setup --type login -i
     insgesamt 0
     lrwxrwxrwx 1 25 Sep 21 17:54 010-setup-virtualbox -> /usr/bin/setup-virtualbox
     lrwxrwxrwx 1 28 Sep 21 17:54 020-set-default-printer -> /usr/bin/set-default-printer
     lrwxrwxrwx 1 26 Sep 21 17:54 030-setup-italc-rooms -> /usr/bin/setup-italc-rooms
     lrwxrwxrwx 1 29 Sep 21 17:54 040-create-desktop-icons -> /usr/bin/create-desktop-icons
     lrwxrwxrwx 1 32 Sep 21 17:54 060-run-vm-printer-splitter -> /usr/bin/run-vm-printer-splitter
     lrwxrwxrwx 1 31 Sep 21 17:54 070-run-vm-printer-spooler -> /usr/bin/run-vm-printer-spooler
     lrwxrwxrwx 1 19 Okt 26 16:00 090-xhost-root -> /usr/bin/xhost-root''


`# linuxmuster-client-extras-setup --type login --on /usr/bin/meinscript.sh --order 035` fügt das Script ''/usr/bin/meinscript.sh'' mit der vorangestellten Zahl ''035'' in den Anmeldeablauf der Scripte ein.

`# linuxmuster-client-extras-setup --type login --off /etc/linuxmuster-client/extras/login-enabled/035-meinscript.sh` entfernt den Link zum Script ''/usr/bin/meinscript.sh'' aus dem Anmeldeablauf.

Beispiele für diese Befehle zu Aktivieren eines scripts finden sich auch in ''/usr/share/linuxmuster-client-extras/examples/bszleo-setup''.


Folgende Scripte unter ''/usr/bin/'' liefert das Paket ''linuxmuster-client-extras'' mit:

*  create-desktop-icons

*  set-default-printer

*  setup-italc-rooms

*  check-shutdown

*  watch-my-home

*  show server information

*  xhost-root
Wenn Sie eigene, sinnvolle scripte haben, dann sorgen sie bitte dafür, dass diese mit in das Paket kommen und aktiviert werden können.

Weitere sinnvolle Scripte finden sich auch im Paket [leoclient](leoclient).


## Anmeldescript ''create-desktop-icons''

Das Script ''create-desktop-icons'' kopiert Dateien aus den Tauschverzeichnissen auf den Desktop des angemeldeten Benutzers.
Dabei wird auf dem Server in folgenden Tauschverzeichnissen nach dem Verzeichnis ''.Desktop'' gesucht:

*  `__tausch/tausch-Schule `

*  `__tausch/tausch-Lehrer `

Sind dort im Verzeichnis ''.Desktop'' Icons abgelegt (spezielle Dateien), erhalten die Benutzer zusätzliche Icons auf den Desktop. Sind es andere Dateitypen werden diese auf den Desktop kopiert.

Da das Verzeichnis `__tausch/tausch-Lehrer` nur den Lehrern zur Verfügung steht, erhalten nur diese die Dateien aus dem Lehrertauschverzeichnis. 

Die Dateien aus `__tausch/tausch-Schule` erhalten alle Domänenbenutzer, sofern das schulweite Tauschverzeichnis nicht deaktiviert ist.


## Anmeldescript ''set-default-printer''

Das Script ''set-default-printer'' vergleicht den Rechnernamen mit den installierten Druckern. Dabei wird standardmäßig vom Rechnername nur der Teil bis zum ersten enthaltenen "p" benutzt. Diesen Trenner kann man in der Konfigurationsdatei '' /etc/linuxmuster-client/extras/set-default-printer.conf'' eintragen mit der Zeile ''TRENNER=p''. Herbei sind auch mehrere Zeichen denkbar, z.B. ''TRENNER=pc'' oder ''TRENNER=rechner'' oder ...

Anmerkung: Die zu Grunde liegende Logik der Rechnernamen könnte sein: Beginnend mit $RAUM, dann "p" für Platz und abschließend eine Nummer. So steht beispielsweise ''a0123p03'' für den Platz/Rechner Nr.03 im Raum A0123. \\
ABER: ''la**p**2013p01'' trennt ''la'' ab und sucht dann nach ''la'' bei den Druckern.

Wird der Anfang des Rechnernamens (bis zum ersten Trenner) im Namen eines installierten Druckers gefunden, so wird dieser Drucker als Standarddrucker gesetzt. (Im Beispiel muss ein Druckername die Zeichenkette "a0123" enthalten, um als Standarddrucker gesetzt zu werden.)
Werden mehrere Übereinstimmungen gefunden, so wird der letzte Treffen benutzt. Groß-/Kleinschreibung spielt keine Rolle.

Anschließend wird überprüft, ob Drucker per USB angeschlossen und eingerichtet sind. Diese werden bevorzugt vor Netzwerkdruckern als Standarddrucker eingerichtet. Auch hier gewinnt der letzte Treffen, wenn mehrere USB-Drucker gefunden werden. \\

(Anmerkung: Im Ubuntu-Image sollten keine USB-Drucker eingerichtet sein, sonst würden die Netzwerkdrucker nicht mehr als Standard gesetzt werden - USB hat Vorrang. Ist allerdings ein Drucker lokal per USB angeschlossen, so werden diese automatisch von Ubuntu erkannt und korrekt eingerichtet. Beim Kauf auf Unterstützung der Drucker durch Ubuntu achten.)

Um den Standarddrucker setzen zu dürfen, benötigt der Benutzer die zugehörigen Rechte. Dazu muss der zusätzliche Eintrag "lpadmin" in der Datei ''/etc/security/group.conf'' am Zeilenende der Zeile
''*;*;*;Al0000-2400;dialout,cdrom,floppy,audio,dip,video,plugdev,scanner,vboxusers,lpadmin'' 
angehängt werden.

## Anmeldescript ''setup-italc-rooms''

Möchte man die Schlüssel und Konfigurationsdateien für ''italc'' den Lehrern zur Verfügung stellen, kann man dies über die Aktivierung des Scripts ''setup-italc-rooms'' umsetzen.
Dieses wird bei der Anmeldung aufgerufen, wenn man es wie folgt integriert:

`# linuxmuster-client-extras-setup --type login --on /usr/bin/setup-italc-rooms`  (`--order` ist nicht notwendig, da für dieses Script schon eine Standardposition in der Reihenfolge hinterlegt ist - 30 )

Dadurch steht italc nur einem angemeldeten Lehrer mit hinterlegten Konfigurationsdateien für diesen Rechner (Lehrerrechner) zur Verfügung.

### Vor-Konfiguration auf dem Server


Die Konfigurationsdateien müssen auf dem Server in ''/home/share/teachers/.italc'' liegen. 

Sie können mit:

`sophomorix-workstation --italc-dir /home/share/teachers/.italc`

erzeugt werden. Davor müssen auf dem Server die Keys für italc in ''/etc/sophomorix/italc/private[admin|supporter|teacher]'' hintelegt sein.
Außerdem müssen in  ''/etc/sophomorix/italc/italcrooms.conf'' die Räume konfiguriert werden, deren Rechner mit ''italc'' übrwacht werden solle.

Dadurch dass die Keys nur zugänglich sind, wenn sich LehrerInnen angemeldet haben, steht italc auch nur LehrerInnen zur Verfügung.
In ''italcrooms.conf'' (paedML 5.x: ''italcrooms'') wird konfiguriert, an welchen Rechnern die Benutzung von italc möglich ist.



Siehe dazu:

    # man sophomorix-workstation
    # man italcrooms.conf

(''man italcrooms.conf'' gibt es nicht in paedML5.x)
## Script ''check-shutdown''

Über dieses Script kann man zeitgesteuert den Rechner herunterfahren sofern niemand angemeldet ist oder der angemeldete Benutzer nicht innerhalb von 2 Minuten dem Herunterfahren wieder
spricht.

Da das Script mit root-Rechten abläuft, muss dem Benutzer ''root'' eine Ausgabe auf dem Desktop des Benutzers erlaubt werden.
Dazu muss das Script ''/usr/bin/xhost-root'' bei der Anmeldung gestartet werden. Dies erreicht man auf dem Client mit:

`# linuxmuster-client-extras-setup --type login --on /usr/bin/xhost-root` (`--order` ist nicht notwendig, da für dieses Script schon eine Standard
position in der Reihenfolge hinterlegt ist - 090 - siehe Script ''show-server-information'' ). 

Nicht zuletzt muss der cronjob aktiviert werden, der den Rechner herunterfahren soll. Dazu editiert man die Datei ''/etc/cron.d/linuxmuster-client-extras'' mit einem Editor der Wahl. 
Um diesen Prozess um 20 Uhr zu starten, verwendet man folgenden Eintrag (Kommentarzeichen ''#'' am Zeilenanfang entfernen) 

''0 20    * * *    root    DISPLAY=:0 /usr/bin/check-shutdown''

 
## Script ''watch-my-home''

Dieses Script überwacht nach Anmeldung das Homeverzeichnis des angemeldeten users und schlägt Alarm, wenn Dateien, Verzeichnisse, ... angelegt werden, die


*  nicht in 'Home_auf_Server' liegen.

*  UND die keine Dot-Files sind (also nicht mit . beginnen).

*  UND nicht extra ausgenommen sind (Das sind bisher ganz wenige Dateien)


Die Warnung lautet in etwa: "Das, was sie gerade speichern ist beim nächten Anmelden wahrscheinlich weg!"

Das Script arbeitet nicht Rekursiv: Das Anlegen des Verzeichnisses $HOME/mydir wird bemerkt, die darin enthaltene Datei $HOME/mydir/myscript bleibt aber unbemerkt.

Die Liste der ausgenommenen Dateien kann bei Bedarf erweitert werden. Bitte dazu ein Ticket anlegen im [Bugtracker](https://github.com/linuxmuster/linuxmuster-client-extras/issues).

## Script ''show-server-information''

Über dieses Script, welches per cronjob aufgerufen wird, können Meldungen auf dem Desktop der angemeldeten Benutzer ausgegeben werden, die im Heimatverzeichnis des Benutzer abgelegt sind.
Dabei werden die Dateien ''.majestix-motd'' und ''.majestix-quota'' im Heimatverzeichnis des Benutzers gesucht und deren Inhalt ausgegeben.

Da das Script mit root-Rechten abläuft, muss dem Benutzer root die Ausgabe der Dateiinhalte auf dem Desktop des Benutzers erlaubt werden.
Dazu muss das Script ''/usr/bin/xhost-root'' bei der Anmeldung gestartet werden. Dies erreicht man auf dem Client mit:
`# linuxmuster-client-extras-setup --type login --on /usr/bin/xhost-root` (`--order` ist nicht notwendig, da für dieses Script schon eine Standardposition in der Reihenfolge hinterlegt ist - 090 - siehe Script ''check-shutdown'' ). 

Außerdem muss die Datei ''/tmp/heimatverzeichnis'' beim Anmelden erzeugt werden. Das erfolgt über das Script ''/usr/bin/setup-show-server-information'', welches wie folgt für den Anmeldeprozess eingerichtet wird:

`# linuxmuster-client-extras-setup --type login --on /usr/bin/setup-show-server-information` (`--order` ist nicht notwendig, da für dieses Script schon eine Standardposition in der Reihenfolge hinterlegt ist - 050). 

Nicht zuletzt muss der cronjob aktiviert werden, der regelmäßig nach den auf dem Server abgelegten Dateien ausschau hält. Dazu editiert man die Datei /etc/cron.d/linuxmuster-client-extras mit dem Editor der Wahl. 
Um minütlich nach den Dateien auf dem Server zu suchen, ist folgender vorgefertigter Eintrag zu aktivieren (Kommentarzeichen ''#'' am Zeilenanfang entfernen) 

''*/1 *    * * *    root    DISPLAY=:0 /usr/bin/show-server-information''

## Script ''xhost-root''

Dieses Script wird benötigt, damit ''root'' grafische Meldungen auf dem Display des angemeldeten Users ausgeben kann.

Z.B. beim Script ''show-server-information'' (siehe oben)

... es geht bald weiter ...


