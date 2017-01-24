Language: [[en|en FAQ]], [[de|de Häufige Fragen]]

Hat das Online-Handbuch nicht alle Fragen beantwortet? Vielleicht helfen die nachfolgenden Antworten auf die häufig gestellten Fragen.

***

### Funktioniert Antispam Bee mit Jetpack, Disqus Comments und anderen Kommentar-Plugins?
Anti-Spam-Bee funktioniert am besten mit Standard-WordPress Kommentaren. Es ist nicht kompatibel mit Jetpack oder Disqus Comments, da diese Plugins die Kommentarfunktion über ein IFrame laden. Auf diese Weise kann Antispam Bee nicht direkt auf das Kommentar-Formular zugreifen. Es funktioniert auch nicht mit AJAX Kommentar-Formularen.

***

### Speichert Antispam Bee irgendwelche empfindlichen Benutzerdaten, wie z.B. IP-Adressen?
Nein. Antispam Bee wird in Deutschland und der Schweiz entwickelt. Dir ist vielleicht zu Ohren gekommen, dass wir ein bisschen pingelig mit unseren Daten sind.

***

### Müssen Theme Vorlagen bearbeitet werden, damit Antispam Bee funktioniert?
Nein, das Plugin funktioniert ohne dein Zutun. Falls du jedoch möchtest kannst du deine favorisierten Einstellungen selbst festlegen.

***

### Arbeitet Antispam Bee mit gekürzten IPs?
Generell ja. Allerdings ist eine Inbetriebnahme des Antispam-Plugins bei gekürzten bzw. annullierten IP-Adressen in Kommentar-Metadaten nicht empfohlen. Da der Name und die E-Mail-Adresse der Kommentare nicht eindeutig sind, ist eine IP-Adresse die einzig verlässliche Kennzahl. Je vollständiger die gespeicherten IP-Adressen sind, desto zuverlässiger auch die Zuordnung bzw. Erkennung von Spam.

***

### Nicht erkannten Spam einreichen?
Hat das Antispam-Plugin einige Spam-Kommentare durchgelassen, so können diese Kommentare zwecks Analyse gemeldet werden. Hierfür wurde eine [Google Tabelle](http://goo.gl/forms/ITzVHXkLVL) angelegt.

***

### Wie finde ich den Ländercode eines Spam-Kommentars heraus?
Antispam Bee hat eine Aktion implementiert bekommen, die das Herkunftsland eines eingegangenen Kommentars ermittelt. Dieser Wert kann dazu genutzt werden, ausgewählte Länder zu blockieren bzw. zu erlauben. Man spricht von Black- und White-Listen. Diese Listen werden mit [ISO-Codes](https://www.iso.org/iso/country_names_and_code_elements) der Länder versehen, die der Administrator freigibt oder sperrt.
Der Dienst [MaxMind](https://www.maxmind.com/de/home) liefert zu jeder beliebigen IP-Adresse relevante Informationen (Eingabefeld in der Mitte der Webseite). Dazu gehört auch der zweistellige Ländercode am Anfang der ausgegebenen Tabelle.
Die IP des Kommentators befindet sich in WordPress innerhalb der Kommentarübersicht und in der E-Mail-Benachrichtigung.

***

### Funktioniert Antispam Bee mit Varnish?
Wird WordPress mit Apache + Varnish betrieben, so kommt in WordPress die reale IP-Adresse der Besucher nicht an. Entsprechend fehlt dem Antispam-Plugin die Basis für die korrekte Funktionsweise.
Eine Anpassung in der Varnish-Konfigurationsdatei /etc/varnish/default.vcl schafft Abhilfe und leitet die ursprüngliche (nicht die von Apache) IP-Adresse im HTTP-Header X-Forwarded-For weiter:
`if (req.restarts == 0) {`
    `set req.http.X-Forwarded-For = client.ip;`
`}`

***

### Gibt es einige bezahlte Dienstleistungen oder Einschränkungen?
Nein, Antispam Bee ist und bleibt sowohl für private und als auch kommerzielle Projekte kostenlos. Es kann auf so vielen Websites verwendet werden, wie Sie wollen. Es gibt keine Beschränkung für die Anzahl der Websites, auf denen Sie das Plugin verwenden können.

***

# Sprungmarken
* [[Dokumentation|de Dokumentation]]
* [[Download|de Download]]
* [[Funktionen|de Funktionen]]
* [[Funktionsweise|de Funktionsweise]]
* [[Häufige Fragen|de Häufige Fragen]]
* [[Mindestanforderungen & Hinweise|de Mindestanforderungen & Hinweise]]
* [[Unterstützung|de Unterstützung]]
* [[Versionsverlauf|de Versionsverlauf]]