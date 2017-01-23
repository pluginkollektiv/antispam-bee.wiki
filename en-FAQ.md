Language: [[en|en FAQ]], [[de|de Häufige Fragen]]

### Does Antispam Bee work with Jetpack, Disqus Comments and other comment plugins?
Antispam Bee works best with default WordPress comments. It is not compatible with Jetpack or Disqus Comments as those plugins load the comment form within an iframe. Thus Antispam Bee can not access the comment form directly.
It also won’t work with any AJAX-powered comment forms.

### Does Antispam Bee store any private user data, IP addresses or the like?
Nope. Antispam Bee is developed in Germany and Switzerland. You might have heard we can be a bit nitpicky over here when it comes to privacy.

### Will I have to edit any theme templates to get Antispam Bee to work?
No, the plugin works as is. You may want to configure your favorite settings, though.

### Does Antispam Bee work with shortened IPs?
Generally yes. However, commissioning the Antispam plugin for canceled or shortened IP addresses in comment metadata is not recommended. Because the name and the e-mail address of the comments are not unique, an IP address is the only reliable measure. The more complete the stored IP addresses, the more reliable the assignment or detection of spam.

### ### How can I submit undetected spam?
If the Antispam plugin has passed some spam comments, these comments can be reported for analysis. A [Google table](http://goo.gl/forms/ITzVHXkLVL) was created for this purpose.

### How do I find the country code for a spam comment?
Antispam Bee hat eine Aktion implementiert bekommen, die das Herkunftsland eines eingegangenen Kommentars ermittelt. Dieser Wert kann dazu genutzt werden, ausgewählte Länder zu blockieren bzw. zu erlauben. Man spricht von Black- und White-Listen. Diese Listen werden mit [ISO-Codes](http://www.iso.org/iso/country_names_and_code_elements) der Länder versehen, die der Administrator freigibt oder sperrt.
Der Dienst [MaxMind](http://www.maxmind.com/de/home) liefert zu jeder beliebigen IP-Adresse relevante Informationen (Eingabefeld in der Mitte der Webseite). Dazu gehört auch der zweistellige Ländercode am Anfang der ausgegebenen Tabelle.
Die IP des Kommentators befindet sich in WordPress innerhalb der Kommentarübersicht und in der E-Mail-Benachrichtigung.

### Antispam Bee with Varnish?
If WordPress is operated with Apache + Varnish, the actual IP address of the visitors does not appear in WordPress. Accordingly the Antispam-Plugin lacks the base for the correct functionality. An adaptation in the Varnish configuration file /etc/varnish/default.vcl provides a remedy and forwards the original (not from Apache) IP address in the HTTP header X-Forwarded-For:
`if (req.restarts == 0) {`
    `set req.http.X-Forwarded-For = client.ip;`
`}`

### Are there some paid services or limitations?
No, Antispam Bee is free forever, for both private and commercial projects. You can use it on as many sites as you want. There is no limitation to the number of sites you use the plugin on.

***

# Jumping marks
* [[Documentation|en Documentation]]
* [[Download|en Download]]
* [[Features|en Features]]
* [[Functionality|en Functionality]]
* [[FAQ|en FAQ]]
* [[Minimum requirements & notes|en Minimum requirements & notes]]
* [[Donate|en Donate]]
* [[Changelog|en Changelog]]