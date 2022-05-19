## Beschreibung

SMARTHTML ist ein Skript zur Überwachung von SMART-Festplattenparametern im Linux-Betriebssystem. Das Skript erstellt eine HTML-Seite mit einer Liste von SMART-Attributen und zeigt deren Änderungen an. Kann Diagramme mit RRDtool zeichnen und E-Mail-Benachrichtigungen senden. Die Lösung wurde ursprünglich entwickelt, um eine USB-Festplatte auf Routern mit Firmware von „Enthusiasten“ ( [http://wl500g.info](http://wl500g.info) ) und Padavan'a ( [https://bitbucket.org/padavan/](https://bitbucket.org/padavan/) ) zu überwachen, und ist daher vollständig kompatibel mit ash und awk von busybox...

## Arbeitsprinzip

Das Skript nimmt die Daten aus der Ausgabe von smartctl, vergleicht sie mit den gespeicherten Werten der vorherigen Prüfung und erstellt eine HTML-Seite mit einer Attributtabelle, in der die letzten Wertänderungen angezeigt werden. Es schreibt auch in das Protokoll, wenn kritische Attribute geändert werden, und kann Nachrichten per E-Mail senden. Verwendet optional RRDtool, um die Temperatur darzustellen (im Allgemeinen ermöglicht Ihnen das Skript, RRD-Diagramme für alle SMART-Attribute zu erstellen). Für RRD gibt es je nach Datenaktualisierungsintervall mehrere Optionen für Datenbankerstellungsvoreinstellungen.


## Abhängigkeiten

+ Zum Arbeiten erforderlich: smartmontools (Versionen >= 7.0), fdisk.
+ Um Diagramme zu zeichnen, müssen Sie RRDtool (Versionen >= 1.2) installieren.
+ Zur Verwendung von E-Mail-Benachrichtigungen ist ein SMTP-Client erforderlich.


## Installation

**[Installation und Konfiguration für Firmware von Padavan](https://github.com/HalliHalloSchatz/smarthtml-1/wiki/Installation-und-Konfiguration-f%C3%BCr-Firmware-von-Padavan)**


## E-Mail-Benachrichtigungen einrichten (optional).

E-Mail-Benachrichtigungen werden durch eine Option `USE_MAIL=1` in der Konfigurationsdatei aktiviert. Der gesamte Code für den Betrieb von Warnungen befindet sich in einem separaten Skript, sodass alle verfügbaren Dienstprogramme verwendet werden können. Es gibt fertige Skripte für sendmail und msmtp.

**Installation und Konfiguration mit dem Beispielskript für msmtp:**

1. msmtp installieren:

        opkg install msmtp

2. Skript herunterladen unter `/opt/usr/bin`:

        wget --no-check-certificate -O /opt/usr/bin/smarthtml_mailer_msmtp https://raw.githubusercontent.com/gSpotx2f/smarthtml/master/usr/bin/smarthtml_mailer_msmtp
        chmod +x /opt/usr/bin/smarthtml_mailer_msmtp

3. Legen Sie in der Konfigurationsdatei `/opt/etc/smarthtml.conf` den Pfad zum Mailer-Skript fest und aktivieren Sie Benachrichtigungen::

        MAILER_SCRIPT="/opt/usr/bin/smarthtml_mailer_msmtp"
        USE_MAIL=1

4. Um korrekt zu funktionieren, müssen die folgenden Variablen im Mailer-Skript gesetzt werden (`/opt/usr/bin/smarthtml_mailer_msmtp`):

        MAIL_RECIPIENT="email@gmail.com"    # email на который будут приходить оповещения
        MAIL_SENDER="email@gmail.com"       # email для отправки оповещений (можно использовать предыдущий из MAIL_RECIPIENT)
        MAIL_LOGIN="email@gmail.com"        # логин для аутентификации на SMTP сервере (в случае gmail - это сам адрес почты)
        MAIL_PASSWORD="password"            # пароль для аутентификации на SMTP сервере
        MAIL_SMTP="smtp.gmail.com"          # адрес SMTP сервера для отправки сообщения
        MAIL_SMTP_PORT=587                  # порт SMTP сервера

5. Sie können die Korrektheit der Einstellungen überprüfen, indem Sie eine Testnachricht senden:

        /opt/usr/bin/smarthtml mailtest

Die Installation des Skripts für sendmail ist im Grunde dasselbe (+ benötigt openssl). Aktiviert in der Konfiguration:  `MAILER_SCRIPT="/opt/usr/bin/smarthtml_mailer_sendmail"`.

**Installation und Konfiguration des Skripts für den Telegram-Bot:**

Telegramm-Mailer-Skript basierend auf [Padavans Wiki-](https://translate.google.com/website?sl=auto&tl=de&hl=de&client=webapp&u=https://bitbucket.org/padavan/rt-n56u/wiki/RU/%25D0%259E%25D1%2582%25D0%25BF%25D1%2580%25D0%25B0%25D0%25B2%25D0%25BA%25D0%25B0%2520%25D1%2581%25D0%25BE%25D0%25BE%25D0%25B1%25D1%2589%25D0%25B5%25D0%25BD%25D0%25B8%25D0%25B9%2520%25D0%25B2%2520Telegram) Skript .

1. Curl installieren:

        opkg install curl

2. Skript herunterladen unter `/opt/usr/bin`:

        wget --no-check-certificate -O /opt/usr/bin/smarthtml_mailer_tg https://raw.githubusercontent.com/gSpotx2f/smarthtml/master/usr/bin/smarthtml_mailer_tg
        chmod +x /opt/usr/bin/smarthtml_mailer_tg

3. Legen Sie in der Konfigurationsdatei `/opt/etc/smarthtml.conf` den Pfad zum Mailer-Skript fest und aktivieren Sie Benachrichtigungen:

        MAILER_SCRIPT="/opt/usr/bin/smarthtml_mailer_tg"
        USE_MAIL=1

4. Befolgen Sie die Schritte aus [den Anweisungen](https://translate.google.com/website?sl=auto&tl=de&hl=de&client=webapp&u=https://bitbucket.org/padavan/rt-n56u/wiki/RU/%25D0%259E%25D1%2582%25D0%25BF%25D1%2580%25D0%25B0%25D0%25B2%25D0%25BA%25D0%25B0%2520%25D1%2581%25D0%25BE%25D0%25BE%25D0%25B1%25D1%2589%25D0%25B5%25D0%25BD%25D0%25B8%25D0%25B9%2520%25D0%25B2%2520Telegram) zum Erstellen eines Bots und zum Ausfüllen von Variablen `API_TOKEN` und `CHAT_ID` im Skript `/opt/usr/bin/smarthtml_mailer_tg`.

5. Sie können die korrekte Funktion der Benachrichtigungen überprüfen, indem Sie eine Testnachricht senden:

        /opt/usr/bin/smarthtml mailtest


Sie können Ihr eigenes Benachrichtigungsskript schreiben. Beim Start ist das erste Argument für das Mailer-Skript der Pfad zu der Datei mit der Nachricht (mit Standardeinstellungen: `/opt/var/smarthtml/email`). Das zweite, optionale Argument: `debug` wird beim Senden einer Testnachricht übergeben (falls vorhanden, wird ein Argument `-v` zum msmtp- oder sendmail-Startbefehl hinzugefügt) und kann als Schlüssel zum Debuggen von Informationsausgaben an die Konsole usw. verwendet werden.


## [Installieren des CGI-Moduls (optional)](https://github.com/HalliHalloSchatz/smarthtml-1/wiki/Installieren-des-CGI-Moduls)


## Installation und Konfiguration in anderen Linux-Distributionen.

Что касается настройки под различные версии Linux, то обычно изменений требует путь к директории с данными скрипта (`SCRIPT_DATA_DIR`), директории веб-сервера (`HTML_DIR`), расположение скрипта для email-оповещений (`MAILER_SCRIPT`), для CGI модуля (smarthtml.cgi) путь к основному скрипту smarthtml (`SMARTHTML_CMD`) и имя суперюзера (`CGI_SUDO_USER="root"`). В самом скрипте `smarthtml`, возможно, понадобится изменить путь к конфигурационному файлу (`CONFIG_FILE`). Все главные конфигурационные параметры вынесены в начало скрипта (секция "Platform-specific settings"). Также, можно задать мониторинг нескольких дисковых устройств (через пробел) в переменной `DEVICES="/dev/sda /dev/sdb /dev/sdc"` и т.п. Некоторые дистрибутивы (например Ubuntu) изначально содержат урезанную версию awk (`mawk`), поэтому для работы скрипта нужно доустановить полноценный awk (`gawk`), который можно найти в репозитории любого дистрибутива.


## Параметры вызова.

    smarthtml               # запуск основной процедуры выполнения (запускается cron'ом по расписанию)
    smarthtml norrd         # запуск без обновления базы RRD (используется CGI модулем)
    smarthtml resetwarn     # сброс предупреждений (красной строки) после изменений критических параметров
    smarthtml resetcount    # сброс счётчиков улучшения и ухудшения параметров
    smarthtml makerrdgraph  # только отрисовка графиков RRD без проверки SMART и без изменения данных
    smarthtml mailtest      # отправка тестового сообщения (в случае использования email-оповещений)
    smarthtml -h|--help     # инфо о параметрах вызова


## Обновление до версии 2.0.

Базы SMART атрибутов и RRD совместимы с предыдущими версиями, конфигурационные файлы (`/opt/etc/smarthtml.conf`) **не** совместимы. В v2.0 код обработки SMART данных полностью переписан под smartctl >= 7.0, более старые версии smartctl не поддерживаются. Также, изменилось имя файла скрипта: `smarthtml` вместо `smarthtml.sh`.


## Screenshots

![](https://raw.githubusercontent.com/HalliHalloSchatz/smarthtml-1/master/screenshots/01.jpg)
