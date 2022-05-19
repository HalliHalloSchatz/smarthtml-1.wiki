Für die folgenden Installationsschritte muss das [Entware-](=https://bitbucket.org/padavan/rt-n56u/wiki/RU/%25D0%2598%25D1%2581%25D0%25BF%25D0%25BE%25D0%25BB%25D1%258C%25D0%25B7%25D0%25BE%25D0%25B2%25D0%25B0%25D0%25BD%25D0%25B8%25D0%25B5%2520Entware) Repository verbunden sein.

**1. Installieren Sie Abhängigkeiten**:

    opkg install smartmontools smartmontools-drivedb fdisk rrdtool msmtp

In der Assemblierung befindet sich "full" fdisk in der Firmware selbst. Außerdem enthält die Firmware sendmail und openssl, sodass Sie msmtp nicht installieren können, sondern das Mailer-Skript für sendmail verwenden (`MAILER_SCRIPT="/opt/usr/bin/smarthtml_mailer_sendmail"`).

**2. Das Skript muss heruntergeladen `/opt/usr/bin` und ausgeführt werden:**

    mkdir -p /opt/usr/bin
    wget --no-check-certificate -O /opt/usr/bin/smarthtml https://raw.githubusercontent.com/gSpotx2f/smarthtml/master/usr/bin/smarthtml
    chmod +x /opt/usr/bin/smarthtml

**3. Konfigurationsdatei in `/opt/etc`:**

    wget --no-check-certificate -O /opt/etc/smarthtml.conf https://raw.githubusercontent.com/gSpotx2f/smarthtml/master/etc/smarthtml_padavan.conf


**4. CSS- und JS-Dateien für die HTML-Seite in das Verzeichnis `/opt/share/www/custom`:**

    wget --no-check-certificate -O /opt/share/www/custom/style.css https://raw.githubusercontent.com/gSpotx2f/smarthtml/master/www/style.css
    wget --no-check-certificate -O /opt/share/www/custom/main.js https://raw.githubusercontent.com/gSpotx2f/smarthtml/master/www/main.js

**5. Sie müssen einen Cron-Job hinzufügen, der regelmäßig ausgeführt wird. Das Aktualisierungsintervall muss mit der gewählten RRD-Voreinstellung übereinstimmen. Standardmäßig wird die RRD-Basis in Schritten von 3 Stunden erstellt:**

    10 */3 * * * /opt/usr/bin/smarthtml

oder bei Verwendung von cron von Entware:

    10 */3 * * * admin /opt/usr/bin/smarthtml

Wenn Sie das Skript zum ersten Mal ausführen, erstellt es das Verzeichnis `/opt/var/smarthtml` und die erforderlichen Dateien für die Arbeit..

Standardmäßig enthält die Konfiguration Einstellungen für die Arbeit mit dem integrierten Webserver in Padavans Firmware, sodass sich die HTML-Seite im Verzeichnis befindet `/opt/share/www/custom` (Zugriff über URL: [http://my.router/custom/smart.html](http://my.router/custom/smart.html) ). Das CGI-Modul funktioniert mit diesem Webserver nicht, da der Webserver keine aktiven Inhalte in der `/opt/share/www/custom`. Das CGI-Modul erfordert einen vollwertigen CGI-fähigen Webserver (z. B. lighttpd von Entware).
