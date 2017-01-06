Language: [[en|en FAQ]], [[de|de Häufige Fragen]]

Hat das Online-Handbuch nicht alle Fragen beantwortet? Vielleicht helfen die nachfolgenden Antworten auf die häufig gestellten Fragen.

### Arbeitet Antispam Bee mit gekürzten IPs?
Generell ja. Allerdings ist eine Inbetriebnahme des Antispam-Plugins bei gekürzten bzw. annullierten IP-Adressen in Kommentar-Metadaten nicht empfohlen. Da der Name und die E-Mail-Adresse der Kommentare nicht eindeutig sind, ist eine IP-Adresse die einzig verlässliche Kennzahl. Je vollständiger die gespeicherten IP-Adressen sind, desto zuverlässiger auch die Zuordnung bzw. Erkennung von Spam.
### Warum und wie kann ich Antispam Bee unterstützen?
Die wichtige Frage nach Warum?: Die permanente Weiterentwicklung des Plugins, die Bearbeitung der Nutzeranfragen auf unterschiedlichsten Kanälen, die Überwachung des Spam-Aufkommens, zahlreiche Testphasen und Updates beanspruchen Zeit. Viel Zeit.
Zur Analyse der Spam-Kommentare werden sogenannte „Fässer für Honig oder Honey Pots“ aufgestellt, um Spammer anzulocken und deren Verhalten auszuwerten. Dafür sind mehrere Server angemietet. Selbst im Antispam Bee Plugin wird auf kostenpflichtige Dienstleistungen zurückgegriffen (beispielsweise die Erkennung des Herkunftslandes), um auf zuverlässige, aktuelle und stets erreichbare Daten zurückgreifen zu können. Kurz: Der Betrieb der WordPress-Erweiterung und die Forschung im Segment „Antispam“ kosten zusätzlich auch Geld.

### Nicht erkannten Spam einreichen?
Hat das Antispam-Plugin einige Spam-Kommentare durchgelassen, so können diese Kommentare zwecks Analyse gemeldet werden. Hierfür wurde eine [Google Tabelle](http://goo.gl/forms/ITzVHXkLVL) angelegt.

### – Wie finde ich den Ländercode eines Spam-Kommentars heraus?
Antispam Bee hat eine Aktion implementiert bekommen, die das Herkunftsland eines eingegangenen Kommentars ermittelt. Dieser Wert kann dazu genutzt werden, ausgewählte Länder zu blockieren bzw. zu erlauben. Man spricht von Black- und White-Listen. Diese Listen werden mit [ISO-Codes](http://www.iso.org/iso/country_names_and_code_elements) der Länder versehen, die der Administrator freigibt oder sperrt.
Der Dienst [MaxMind](http://www.maxmind.com/de/home) liefert zu jeder beliebigen IP-Adresse relevante Informationen (Eingabefeld in der Mitte der Webseite). Dazu gehört auch der zweistellige Ländercode am Anfang der ausgegebenen Tabelle.
Die IP des Kommentators befindet sich in WordPress innerhalb der Kommentarübersicht und in der E-Mail-Benachrichtigung.

### – Antispam Bee mit Varnish betreiben?
Wird WordPress mit Apache + Varnish betrieben, so kommt in WordPress die reale IP-Adresse der Besucher nicht an. Entsprechend fehlt dem Antispam-Plugin die Basis für die korrekte Funktionsweise.
Eine Anpassung in der Varnish-Konfigurationsdatei /etc/varnish/default.vcl schafft Abhilfe und leitet die ursprüngliche (nicht die von Apache) IP-Adresse im HTTP-Header X-Forwarded-For weiter:
`if (req.restarts == 0) {`
    `set req.http.X-Forwarded-For = client.ip;`
`}`

### – Warum wurde auf Project Honey Pot verzichtet?
Die öffentliche Spammer-Datenbank Project Honey Pot ist eine sehr gute Quelle für die Erkennung aktiver Spam-Versender. Anhand der IP-Adresse kann prompt herausgefunden werden, ob ein Kommentator im Blog anderswo bereits als Bösewicht gemeldet wurde.
Bedauerlicherweise setzt Project Honey Pot für die Nutzung einen registrierungspflichtigen Account voraus. Nach einer trivialen Anmeldung erhält jeder Account-Inhaber einen kostenlosen API-Schlüssel, der ihn für die Nutzung des Dienstes autorisiert.
Genau diese Registrierung empfanden sehr viele Antispam Bee Nutzer als störend – eben aus Angst vor eventuellen Verpflichtungen, Zahlungen und Spam-Zusendungen an die hinterlassene E-Mail-Adresse. Heutzutage auch irgendwie verständlich.
Mit [Stop Forum Spam](http://www.stopforumspam.com/) wurde brauchbare Alternative gefunden, die über qualitativ hochwertige und aktuelle Datenbestände verfügt. Dabei verlangt der Dienst keine Authentifizierung der Anwender.
Die Nutzung der öffentlichen Spammer-Datenbank steht als Plugin-Option “Öffentliche Spamdatenbank berücksichtigen” zur Verfügung und wird oben detailliert vorgestellt.

***

# Sprungmarken
* [[Dokumentation|de Dokumentation]]
* [[Download|de Download]]
* [[Funktionen|de Funktionen]]
* [[Funktionsweise|de Funktionsweise]]
* [[Häufige Fragen|de Häufige Fragen]]
* [[Mindestanforderungen & Hinweise|de Mindestanforderungen & Hinweise]]
* [[Versionsverlauf|de Versionsverlauf]]