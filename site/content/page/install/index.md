---
title: Installation
subtitle: Wie bringe ich VoteEasy bei mir zum Laufen?
comments: false
---

## Technologiestack

### Als Nutzer von VoteEasy

Es wird empfohlen einen aktuellen Browser zu verwenden, um VoteEasy zu nutzen. Die Anwendung ist für die Nutzung auf Desktop-PCs optimiert, funktioniert aber je nach Bildschirmgröße auch auf Tablets und Smartphones.

Mögliche Browser sind:
* [Mozilla Firefox](https://www.mozilla.org/firefox/)
* [Vivaldi](https://vivaldi.com/)
* [Google Chrome](https://www.google.com/chrome/)

Der Instanzadmin wird Dir dann die genaue Adresse mitteilen, unter der Du VoteEasy aufrufen kannst. Die Adresse kann z.B. so aussehen: `https://voteeasy.meine-domain.de`.

Bei Installation auf dem eigenen Rechner erreichst Du die Startseite über [http://localhost:8080](http://localhost:8080) .

### Wenn Du VoteEasy selbst betreibst

Als Administrator sollte man sich mit den folgenden Technologien auskennen, um VoteEasy installieren und betreiben zu können:

* Programmiersprache: [Java](https://java.sun.com) 17
* Framework: [SpringBoot](https://spring.io/projects/spring-boot) Version 4
* Datenbank: [PostgreSQL](https://www.postgresql.org/) (standardmäßig konfiguriert, andere sind aber möglich und denkbar)
* Build-Tool: [Maven](https://maven.apache.org/)
* Containerisierung: [Docker](https://www.docker.com/)
* Frontend: HTML5, CSS3, JavaScript libraries:
     * [Charts JS](https://www.chartjs.org/)
     * [Bootstrap 5.3.9](https://getbootstrap.com/docs/4.6/getting-started/introduction/) mit Popper 2
     * [Font Awesome Free 7.3.1](https://fontawesome.com/v7.3.1)
     * [Flag-Icons 7.6.0](https://www.npmjs.com/package/flag-icons)
     * [jQuery 3.7.1](https://jquery.com/)
     * [Show Password Toggle](https://github.com/coliff/bootstrap-show-password-toggle)

Der Betrieb von VoteEasy verursacht Aufwände, obwohl die Anwendung selbst kostenfrei zur Verfügung steht. Aspekte wie HTTPS, Backups, Updates und Datenbankabsicherung müssen beachtet werden, um Teilnehmerdaten zu schützen und die Anwendung stabil betreiben zu können.

In Vorjahren haben wir die Anwendung öffentlich mit [Heroku](https://www.heroku.com/) (Datenbank und Web-Knoten) betrieben, aber jedes andere Hosting von Java-Anwendungen und SQL-Datenbanken ist möglich.

## Installationshinweise

### {{<icon class="fa fa-magnifying-glass-plus" style="font-size:32px;color:#ed9b57">}} Ausprobieren in 3 Schritten

Unter der Annahme, dass Java, Maven und Docker bereits installiert sind, kann die [VoteEasy](https://github.com/voteeasy/webapp)-Anwendung mit den folgenden Befehlen gestartet werden:

```bash
$ git clone https://github.com/voteeasy/webapp.git
$ cd webapp
$ ./sh/cleanUpDBAndStartDocker.sh
```

Die Anwendung ist dann in der Standardkonfiguration unter [http://localhost:8080](http://localhost:8080) aufrufbar.

### {{<icon class="fa fa-people-group" style="font-size:32px;color:#ed9b57">}} Beispielkonfiguration

Standardmäßig gibt es in VoteEasy **zwei** Organisationen, die mit Beispieldaten gefüllt sind:
* `Partei`
* `Gartenverein` (ist deaktiviert, um zu zeigen, dass Organisationen deaktiviert werden können)

Jede der Organisationen hat **vier** Nutzer:

* Teilnehmer 1: `emil` mit Passwort: `emil`
* Teilnehmer 2: `traudel` mit Passwort: `traudel`
* Administrator 1: `sandmann` mit Passwort: `sandmann`
* Administrator 2: `gongbing` mit Passwort: `gongbing`

### {{<icon class="fa fa-key" style="font-size:32px;color:#ed9b57">}} Was sollte man umgehend tun?

Aus Sicherheitsgründen sollten **alle** Passwörter verändert werden!

Da es keine Passwortwiederherstellung gibt, ist es wichtig, dass man sich die Passwörter gut aufbewahrt. Denkbar ist hierbei ein kostenfreier Password-Manager wie [KeePassXC](https://keepassxc.org), der die Passwörter verschlüsselt speichert. Jeder angemeldete Nutzer kann sein Passwort in den Einstellungen selbst verändern.

Das gilt insbesondere für das Instanzadministratorkonto in der Organisation VoteEasy.

Die initialen Standardzugangsdaten sind:

* VoteEasy-Organisation: `voteeasy`
* VoteEasy-Superadmin: `gongbing`
* VoteEasy-Superadmin-Passwort: `gongbing`

Nur der Superadmin/Instanzadmin kann obige Beispielorganisationen entfernen, um die Anwendung für die eigene Umgebung anzupassen.

Es ist jederzeit möglich, weitere Organisationen anzulegen!

## Lizenzbedingungen

Die Anwendung selbst ist unter der Lizenz [AGPL v3.0](https://www.gnu.org/licenses/agpl-3.0.de.html) verfügbar und kann lokal installiert werden. Änderungen am Quellcode sind möglich und können in der eigenen Installation vorgenommen werden. Weiterentwicklung und umfangreichere Anpassungen sind möglich, solange die Lizenzbedingungen eingehalten werden.

## Individuelle Unterstützung, Support und Anfragen

VoteEasy ist ein einfaches Abstimmungstool, das als freie Software zur Verfügung steht.

Bei technischen oder inhaltlichen Anfragen besteht die Möglichkeit, sich [individuell zu melden](&#109;&#97;&#105;&#108;&#116;&#111;&#58;&#118;&#111;&#116;&#101;&#101;&#97;&#115;&#121;&#64;&#97;&#105;&#107;&#105;&#45;&#105;&#116;&#46;&#100;&#101;&#63;&#115;&#117;&#98;&#106;&#101;&#99;&#116;&#61;&#65;&#110;&#102;&#114;&#97;&#103;&#101;&nbsp;&#122;&#117;&nbsp;&#86;&#111;&#116;&#101;&#69;&#97;&#115;&#121;).
Ein kostenpflichtiger Support ist vereinbar und grundsätzlich möglich.

Wir finden einen Weg und freuen uns über Feedback.

## VoteEasy Ende-2-Ende-Testsuite

Hat man die Anwendung bei sich selbst installiert, kann man zur Funktionsprüfung die [VoteEasy-Ende-2-Ende-Testsuite](https://github.com/voteeasy/webapp-e2e-tests) laufen lassen. Dabei werden Anwendungsfälle durchgeprüft und die Ergebnisse auf Video aufgezeichnet und lokal auf Deinem Rechner abgelegt. Auf diese Art und Weise erhälst Du Einblicke in die Funktionsweise der Anwendung und kannst prüfen, ob die Installation korrekt funktioniert.

Derzeit laufen die Tests ca. 5 Minuten und geben am Ende beispielsweise folgende Ausgabe:

```text
       Spec                                              Tests  Passing  Failing  Pending  Skipped
  ┌────────────────────────────────────────────────────────────────────────────────────────────────┐
  │ ✔  00login_logout_spec.ts                   00:05        9        9        -        -        - │
  ├────────────────────────────────────────────────────────────────────────────────────────────────┤
  │ ✔  01admin_gathering_spec.ts                00:05        1        1        -        -        - │
  ├────────────────────────────────────────────────────────────────────────────────────────────────┤
  │ ✔  02meeting_participation_spec.ts          00:02        1        1        -        -        - │
  ├────────────────────────────────────────────────────────────────────────────────────────────────┤
  │ ✔  03tenant_admin_spec.ts                   00:13        1        1        -        -        - │
  ├────────────────────────────────────────────────────────────────────────────────────────────────┤
  │ ✔  04tsettings_workflow_spec.ts             00:15        1        1        -        -        - │
  ├────────────────────────────────────────────────────────────────────────────────────────────────┤
  │ ✔  05tsettings_invitation_workflow_spe      00:06        1        1        -        -        - │
  │    c.ts                                                                                        │
  ├────────────────────────────────────────────────────────────────────────────────────────────────┤
  │ ✔  06urlParametersLogin_spec.ts             00:01        2        2        -        -        - │
  ├────────────────────────────────────────────────────────────────────────────────────────────────┤
  │ ✔  07selfservice_spec.ts                    00:07        7        7        -        -        - │
  ├────────────────────────────────────────────────────────────────────────────────────────────────┤
  │ ✔  08urlParametersRegister_spec.ts          474ms        1        1        -        -        - │
  ├────────────────────────────────────────────────────────────────────────────────────────────────┤
  │ ✔  09tenant_isolation_spec.ts               00:09        1        1        -        -        - │
  ├────────────────────────────────────────────────────────────────────────────────────────────────┤
  │ ✔  10voting_rules_spec.ts                   00:10        1        1        -        -        - │
  ├────────────────────────────────────────────────────────────────────────────────────────────────┤
  │ ✔  11invitation_lifecycle_spec.ts           00:21        3        3        -        -        - │
  ├────────────────────────────────────────────────────────────────────────────────────────────────┤
  │ ✔  12selfservice_credentials_spec.ts        00:02        1        1        -        -        - │
  ├────────────────────────────────────────────────────────────────────────────────────────────────┤
  │ ✔  13setting_validation_spec.ts             00:09        1        1        -        -        - │
  ├────────────────────────────────────────────────────────────────────────────────────────────────┤
  │ ✔  14multiuser_voting_spec.ts               00:23        3        3        -        -        - │
  ├────────────────────────────────────────────────────────────────────────────────────────────────┤
  │ ✔  15voting_lifecycle_spec.ts               00:16        3        3        -        -        - │
  ├────────────────────────────────────────────────────────────────────────────────────────────────┤
  │ ✔  16account_validation_spec.ts             00:39        6        6        -        -        - │
  ├────────────────────────────────────────────────────────────────────────────────────────────────┤
  │ ✔  17organisation_lifecycle_spec.ts         00:31        3        3        -        -        - │
  ├────────────────────────────────────────────────────────────────────────────────────────────────┤
  │ ✔  18authorisation_matrix_spec.ts           00:48        5        5        -        -        - │
  ├────────────────────────────────────────────────────────────────────────────────────────────────┤
  │ ✔  19organisation_name_spec.ts              00:06        2        2        -        -        - │
  ├────────────────────────────────────────────────────────────────────────────────────────────────┤
  │ ✔  20participation_privacy_spec.ts          00:16        2        2        -        -        - │
  ├────────────────────────────────────────────────────────────────────────────────────────────────┤
  │ ✔  21remember_me_spec.ts                    00:03        3        3        -        -        - │
  ├────────────────────────────────────────────────────────────────────────────────────────────────┤
  │ ✔  22local_icons_spec.ts                    00:04        3        3        -        -        - │
  ├────────────────────────────────────────────────────────────────────────────────────────────────┤
  │ ✔  23local_bootstrap_spec.ts                00:02        1        1        -        -        - │
  └────────────────────────────────────────────────────────────────────────────────────────────────┘
    ✔  All specs passed!                        05:04       62       62        -        -        -
```
