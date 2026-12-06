---
title: Login & Registrierung
subtitle: Wie startet man mit VoteEasy?
comments: false
---

Entweder man hat als Nutzer einen Zugangscode von einem Administrator erhalten, um sich zu registrieren und anzumelden, oder man registriert sich selbst als Administrator einer neuen Organisation und kann dann selbst Teilnehmer einladen.

# Selbstregistrierung

Um mit VoteEasy zu starten, muss man zuerst für sich eine eigene Organisation, auch Tenant genannt, registrieren.
Dies kann man selbst tun, indem nan die URL `http://localhost:8080/registerselfservice` aufruft:

![Registrierung - Name](/img/demo/registerlogin/selbstregistrierung-start.png)

Beispielsweise kann eine Organisation registriert werden, die **test** heißt. 

In dieser werden nach erfolgter Selbstregistrierung zwei Nutzer (Administrator und regulärer Teilnehmer) angelegt.
Ebenso werden Beispieldaten in der Organisation erzeugt, die zeigen, wie man VoteEasy verwenden kann.

Diese können vom Administrator der Organisation entfernt werden.

![Registrierung - Erfolg](/img/demo/registerlogin/selbstregistrierung-erfolg.png)

Nach erfolgter Selbstregistrierung einer Organisation werden die initialen Zugangsdaten angezeigt.
Diese müssen notiert werden, da sie nur durch Löschen und Neuanlage wieder erzeugt werden können vom VoteEasy-Superadmin.

Ein Login ist sofort nach Registrierung per QR-Code oder direkter Eingabe im Webformular möglich!

# Login

Solange man nicht bei VoteEasy angemeldet ist, kann man die Anwendung nicht verwenden.

![Login](/img/demo/registerlogin/login.png)

Nach erfolgter Selbstregistrierung - dem obigen Beispiel folgend - würde man in die drei Formularfelder die Werte
* **test** = Ihre Organisation
* **test-admin** = Ihr Benutzername
* **mqoXsj** = Ihr Passwort

eintragen und sich anmelden können.

## mit Zugangscode

Hat man vom Organisationsadmin einen Zugangscode erhalten, so muss man diesen als Benutzername eingeben, um den Token einmalig zu aktivieren und Zugang zu VoteEasy zu erhalten.

Im Beispiel wäre hier **00961102-87** der einzugebende Benutzername, um sich kombiniert mit einem selbst gewählten Passwort zu registrieren und anzumelden.

![Token](/img/demo/registerlogin/tokenbeispiel.png)

Nachdem der Zugangscode einmal verwendet wurde, kann er nicht mehr zur Registrierung verwendet werden.
Stattdessen kann man sich mit dem Code als Nutzername regulär anmelden.

# Passwörter gut aufbewahren

Die Anwendung unterstützt keine Passwortwiederherstellung, da keine Email-Adressen von Teilnehmern gesammelt werden.

Wenn man sein Passwort vergisst, kann man sich nur durch den Organisationsadmin einen neuen Zugangscode zusenden lassen, um sich erneut zu registrieren. Ein Zugriff auf bisher abgegebene Stimmen ist dann nicht mehr möglich, da diese an den alten Zugangscode gebunden sind.

# Anmeldung

## als Teilnehmer

![Teilnehmer Footer](/img/demo/registerlogin/user-footer.png)

Als regulärer Teilnehmer sieht man im Seitenfuß einen grünen Kringel.
Man kann nur an Abstimmungen teilnehmen.

## als Administrator

![Admin Footer](/img/demo/registerlogin/admin-footer.png)

Als Administrator einer Organisation sieht man im Seitenfuß einen grünen und einen gelben Kringel und hat ein orange gefärbtes Admin-Menü in der Menüleiste.
Neben der Teilnahme an Abstimmungen kann der Administrator neue Abstimmungen konfigurieren und selbst an Abstimmungen teilnehmen.

## als VoteEasy-Superadmin

![SuperAdmin Footer](/img/demo/registerlogin/superadmin-footer.png)

Als Superadmin sieht man im Seitenfuß einen grünen, gelben und roten Kringel und hat ein rot gefärbtes Admin-Menü in der Menüleiste.

**{{<icon class="fa fa-warning" style="font-size:16px;color:#ed9b57">}} Dieser Nutzer sollte nicht für Abstimmungen o.ä. benutzt werden, da er vorwiegend administrative Aufgaben wahrnimmt.**

zurück zur [{{<icon class="fa fa-backward" style="font-size:16px;color:#ed9b57">}} Übersicht]({{< relref "/page/demo.md" >}})
