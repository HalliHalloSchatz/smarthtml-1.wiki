Ein optionales CGI-Modul (smarthtml.cgi) ermöglicht es Ihnen, SMART-Daten jederzeit von einer Webseite aus zu aktualisieren, was für die Echtzeitüberwachung nützlich sein kann. Dieses Verfahren wirkt sich nicht auf die RRD aus (RRD wird von cron nach einem Zeitplan aktualisiert) und kann daher jederzeit durchgeführt werden, wenn Sie die aktuellen Daten benötigen.

Im Folgenden wird davon ausgegangen, dass sich das Webserververzeichnis in `/opt/share/www` und das CGI-Skriptverzeichnis in befindet `/opt/share/www/cgi-bin`.

Das CGI-Skript muss heruntergeladen `/opt/share/www/cgi-bin/` und ausgeführt werden:

    mkdir -p /opt/share/www/cgi-bin
    wget --no-check-certificate -O /opt/share/www/cgi-bin/smarthtml.cgi https://raw.githubusercontent.com/gSpotx2f/smarthtml/master/www/cgi-bin/smarthtml.cgi
    chmod +x /opt/share/www/cgi-bin/smarthtml.cgi

Damit das Modul funktioniert, ist es notwendig, in den Webserver-Einstellungen die Ausführung `.cgi` von Dateien mit `/bin/sh`. Für busybox_httpd müssen Sie beispielsweise die folgende Zeile zur Konfiguration hinzufügen:

    *.cgi:/bin/sh

Für lighttpd müssen Sie das Modul installieren `mod_cgi`:

    opkg install lighttpd-mod-cgi

Als nächstes ändern Sie in der Modulkonfiguration`/opt/etc/lighttpd/conf.d/30-cgi.conf` die Zeile:

    ".cgi" => "/opt/bin/perl",

auf der

    ".cgi" => "/bin/sh",

Dadurch wird der Server `.cgi` die Dateien mit dem Programm ausführen `/bin/sh`...

In der Konfigurationsdatei `/opt/etc/smarthtml.conf` müssen Sie die Variablen festlegen:

    HTML_DIR="/opt/share/www"
    USE_CGI_MODULE=1

Es gibt eine Nuance bei den Zugriffsrechten ... Nur der Root-Benutzer (admin) hat Zugriff auf Festplattengeräte (/dev/sda usw.), wenn Ihr Webserver mit Superuser-Rechten gestartet wird (was im Prinzip nicht gut ist, aber für eingebettete Systeme üblich ist), dann gibt es kein Problem. Wenn der Server beispielsweise öffentlich ist und mit den Rechten eines speziell erstellten nicht privilegierten Benutzers ausgeführt wird, können Sie das Dienstprogramm sudo von Entware verwenden, um das CGI-Skript auszuführen. In der Konfig `/opt/etc/smarthtml.conf` musst du einstellen `CGI_USE_SUDO=1`. Installieren und konfigurieren Sie dann sudo:

    opkg install sudo

Als nächstes konfigurieren Sie über visudo:

    /opt/sbin/visudo

Es wird geöffnet `/opt/etc/sudoers`, Sie müssen dort die folgenden Zeilen hinzufügen (vorausgesetzt, der Webserver wird unter dem Benutzer www gestartet):

    admin ALL=(ALL) ALL
    www ALL=(admin) NOPASSWD:/opt/bin/smartctl, /opt/usr/bin/smarthtml


Die zweite Zeile ermöglicht es dem Benutzer `www`, ohne Eingabe eines Passworts (dies ist wichtig!) mit Rechten auszuführen `/opt/bin/smartctl`, was zum Ausführen des CGI-Skripts erforderlich ist ...`/opt/usr/bin/smarthtml` `admin`

Bei erfolgreicher Einrichtung sollte beim "Klicken" auf die Schaltfläche "Jetzt prüfen" oben auf der Seite die SMART-Tabelle zusammen mit dem Datum der letzten Prüfung aktualisiert werden.

