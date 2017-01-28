Language: [[en|en Hooks]], [[de|de Hooks]]

Hooks allow to the user to extend the functional extent of a WordPress-Plugins. The following Hooks are deposited in _Antispam Bee_ and can be addressed or controlled via code:

### antispam_bee_patterns
Erweiterung der RegExp-Regeln bzw. der Regulären Ausdrücke. Somit lassen sich benutzerdefinierte und an die aktuelle Art des Spam-Aufkommens angepasste Antispam-Regel jederzeit bestimmen. Fazit: Schnellere Reaktion bei weniger Spam. Dennoch bitten wir diesen [Spam zu melden](http://goo.gl/forms/ITzVHXkLVL) oder die Erweiterung hier auf dem GitHub Repository einzureichen.

*Type: Array*

**Beispiel:**

```
function antispam_bee_patterns() {
    add_filter( 'antispam_bee_patterns', 'antispam_bee_add_custom_patterns' );
}
add_action( 'init', 'antispam_bee_patterns' );
 
// Einzelne Filter bestimmen (author, host, body, ip, email). Mehrere Reguläre Ausdrücke durch | trennen
function antispam_bee_add_custom_patterns($patterns) {
	
	// Autoren filtern
	$patterns[] = array(
		'author' => 'Autor1|Autor2|Autor3'
	);

	// URL filtern (Beispiel filtert example.de.cool und example.de mit und ohne www.)
	$patterns[] = array(
		'host' => '^(www\.)?example\.de\.cool$|^(www\.)?example\.de$'
	);

	// Kommentarinhalt filtern (Beispiel behandelt 3 oder mehr Links im Kommentar als Spam)
	$patterns[] = array(
		'body' => '(.*(http|https|ftp|ftps)\:\/\/){3,}'
	);

	// IP Adresse filtern (Beispiel filtert 192.168.XXX.XXX)
	$patterns[] = array(
		'ip' => '^(192\.)(168\.)(([0-9]|[1-9][0-9]|1[0-9]{2}|2[0-4][0-9]|25[0-5])\.)([0-9]|[1-9][0-9]|1[0-9]{2}|2[0-4][0-9]|25[0-5])$'
	);

	// E-Mail-Adresse filtern (Beispiel behandelt .xx oder .xxx als Spam)
	$patterns[] = array(
		'email' => '(^[a-zA-Z0-9_.+-]+@[a-zA-Z0-9-]+\.(xx|xxx)+$)'
	);

	return $patterns;
}
```

### antispam_bee_notification_subject
Mithilfe dieses Plugin-Filters kann der Betreff der Benachrichtigungsmails nach eigenen Wünschen definiert werden.

*Type: String*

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