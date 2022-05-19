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

Установка скрипта для sendmail, в целом, аналогична (+ необходим openssl). Включение в конфиге: `MAILER_SCRIPT="/opt/usr/bin/smarthtml_mailer_sendmail"`.

**Установка и настройка скрипта для телеграм-бота:**

Mailer-скрипт для телеграм на основе скрипта из [Padavan's wiki](https://bitbucket.org/padavan/rt-n56u/wiki/RU/%D0%9E%D1%82%D0%BF%D1%80%D0%B0%D0%B2%D0%BA%D0%B0%20%D1%81%D0%BE%D0%BE%D0%B1%D1%89%D0%B5%D0%BD%D0%B8%D0%B9%20%D0%B2%20Telegram).

1. Установить curl:

        opkg install curl

2. Скачать скрипт в `/opt/usr/bin`:

        wget --no-check-certificate -O /opt/usr/bin/smarthtml_mailer_tg https://raw.githubusercontent.com/gSpotx2f/smarthtml/master/usr/bin/smarthtml_mailer_tg
        chmod +x /opt/usr/bin/smarthtml_mailer_tg

3. В конфигурационном файле `/opt/etc/smarthtml.conf` задать путь к mailer-скрипту и включить оповещения:

        MAILER_SCRIPT="/opt/usr/bin/smarthtml_mailer_tg"
        USE_MAIL=1

4. Выполнить шаги из [инструкции](https://bitbucket.org/padavan/rt-n56u/wiki/RU/%D0%9E%D1%82%D0%BF%D1%80%D0%B0%D0%B2%D0%BA%D0%B0%20%D1%81%D0%BE%D0%BE%D0%B1%D1%89%D0%B5%D0%BD%D0%B8%D0%B9%20%D0%B2%20Telegram) для создания бота и заполнения переменных `API_TOKEN` и `CHAT_ID` в скрипте `/opt/usr/bin/smarthtml_mailer_tg`.

5. Проверить корректность работы оповещений можно отправив тестовое сообщение:

        /opt/usr/bin/smarthtml mailtest


Можно написать собственный скрипт для оповещений. При запуске, первым аргументом mailer-скрипту передаётся путь к файлу с сообщением (при стандартных настройках: `/opt/var/smarthtml/email`). Второй, опциональный, аргумент: `debug`, передаётся при отправке тестового сообщения (при его наличии добавляется аргумент `-v` в команду запуска msmtp или sendmail) и может применяться как ключ для вывода в консоль отладочной информации и пр.


## [Установка CGI модуля (опционально)](https://github.com/gSpotx2f/smarthtml/wiki/%D0%A3%D1%81%D1%82%D0%B0%D0%BD%D0%BE%D0%B2%D0%BA%D0%B0-CGI-%D0%BC%D0%BE%D0%B4%D1%83%D0%BB%D1%8F)


## Установка и настройка в других Linux-дистрибутивах.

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
