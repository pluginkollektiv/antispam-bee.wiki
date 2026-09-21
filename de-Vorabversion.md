Language: [[en|en Pre-release]], [[de|de Vorabversion]]

# Die Vorabversion von Antispam Bee 3.0 testen

Antispam Bee 3.0 ist eine vollständige Neuentwicklung. Vor der Veröffentlichung muss sie auf echten Websites mit echtem Kommentaraufkommen laufen — und genau dafür werden Testerinnen und Tester gebraucht.

Eine Vorabversion ist **nicht für den Produktivbetrieb gedacht**. Sie sollte auf einer Staging-Website getestet werden oder auf einer Website, die sich wiederherstellen lässt.

***

### Voraussetzungen

* WordPress 4.7 oder neuer
* PHP 7.4 oder neuer

### Installation

1. Auf der [Releases-Seite](https://github.com/pluginkollektiv/antispam-bee/releases) den neuesten Eintrag mit der Markierung **Pre-release** auswählen und die dort angehängte `antispam-bee.zip` herunterladen.
2. In WordPress unter *Plugins → Installieren → Plugin hochladen* die Datei hochladen.
3. Die Ersetzung bestätigen, wenn WordPress danach fragt, und das Plugin aktivieren.

Die Verknüpfung **Latest release** auf GitHub führt hier nicht zum Ziel: Sie überspringt Vorabversionen bewusst und liefert stattdessen die aktuelle Version 2.x.

### Was mit den Einstellungen passiert

Die Einstellungen aus Antispam Bee 2.x werden beim ersten Start der neuen Version automatisch übernommen. Ein Blick unter *Einstellungen → Antispam Bee* lohnt sich anschließend, um zu prüfen, ob alles wie erwartet angekommen ist.

Die alten Einstellungen werden **nicht gelöscht** — die Optionen aus 2.x bleiben unverändert in der Datenbank. Eine Rückkehr zur alten Version ist dadurch möglich (siehe unten).

***

### Was besonders hilfreich zu testen ist

* Das Absenden von Kommentaren im Frontend, mit dem üblichen Theme
* Die Einstellungsseite: Speichern sowie das Ein- und Ausschalten einzelner Regeln
* Die Übernahme der Einstellungen aus einer echten 2.x-Konfiguration statt aus einer Neuinstallation
* Multisite, sofern im Einsatz
* Ein Seiten-Cache vor dem Kommentarformular
* Ein persistenter Objekt-Cache (Redis, Memcached), sofern der Hoster einen bereitstellt

### Rückmeldungen geben

Bitte ein Issue im [Issue-Tracker](https://github.com/pluginkollektiv/antispam-bee/issues) anlegen. Deutschsprachige Meldungen sind willkommen.

Eine Rückmeldung lässt sich deutlich leichter bearbeiten, wenn sie Folgendes enthält:

* die verwendete **Version von Antispam Bee** — der Hinweis im Adminbereich zeigt sie an
* die Versionen von **WordPress** und **PHP**
* ob es sich um eine **Einzelinstallation oder eine Multisite** handelt
* ob ein **Seiten-Cache** oder ein **Objekt-Cache** aktiv ist
* was getan wurde, was erwartet wurde und was stattdessen passiert ist

Kommentare, die fälschlich als Spam eingestuft wurden, sind ausführlich beschrieben besonders wertvoll: welche Regel gegriffen hat, sofern der Grund gespeichert wurde, und wie der Kommentar aussah.

### Der Hinweis im Adminbereich

Die Vorabversion zeigt auf der Plugin-Übersicht und auf ihrer Einstellungsseite einen ausblendbaren Hinweis. Das Ausblenden gilt für die jeweils installierte Version; eine spätere Vorabversion zeigt den Hinweis erneut.

***

### Zurück zu 2.x

WordPress bietet keine Downgrades an. Die ZIP-Datei der Version 2.11.x lässt sich von der [Releases-Seite](https://github.com/pluginkollektiv/antispam-bee/releases) auf demselben Weg installieren wie die Vorabversion. Die Einstellungen aus 2.x liegen weiterhin in der Datenbank und werden wieder verwendet.

### Wenn 3.0.0 erscheint

Dann ist nichts weiter zu tun. Die stabile Version wird als normales Plugin-Update angeboten, und die Aktualisierung läuft anschließend wieder über den regulären Weg.

***

Vielen Dank fürs Testen. Jede Rückmeldung vor der Veröffentlichung ist ein Problem weniger auf der Live-Website von jemand anderem.
