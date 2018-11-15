<table style="page-break-before: always" width="605" cellspacing="0" cellpadding="7">
	<colgroup><col width="287">
	<col width="287">
	</colgroup><tbody><tr valign="top">
		<td style="border: 1px solid #000000; padding-top: 0cm; padding-bottom: 0cm; padding-left: 0.2cm; padding-right: 0.19cm" width="287" height="3">
			<p><b>Name</b></p>
		</td>
		<td style="border: 1px solid #000000; padding-top: 0cm; padding-bottom: 0cm; padding-left: 0.2cm; padding-right: 0.19cm" width="287">
			<p><b>Add new Player (UC3)</b></p>
		</td>
	</tr>
	<tr valign="top">
		<td style="border: 1px solid #000000; padding-top: 0cm; padding-bottom: 0cm; padding-left: 0.2cm; padding-right: 0.19cm" width="287" height="23">
			<p>Kurzbeschreibung</p>
		</td>
		<td style="border: 1px solid #000000; padding-top: 0cm; padding-bottom: 0cm; padding-left: 0.2cm; padding-right: 0.19cm" width="287">
			<p>Der Alexa-Skill kann Spieler zu einer laufenden Spielsitzung
			hinzufügen und den Vorgang bestätigen. 
			</p>
		</td>
	</tr>
	<tr valign="top">
		<td style="border: 1px solid #000000; padding-top: 0cm; padding-bottom: 0cm; padding-left: 0.2cm; padding-right: 0.19cm" width="287" height="4">
			<p>Akteure</p>
		</td>
		<td style="border: 1px solid #000000; padding-top: 0cm; padding-bottom: 0cm; padding-left: 0.2cm; padding-right: 0.19cm" width="287">
			<p>Game Admin</p>
		</td>
	</tr>
	<tr valign="top">
		<td style="border: 1px solid #000000; padding-top: 0cm; padding-bottom: 0cm; padding-left: 0.2cm; padding-right: 0.19cm" width="287" height="43">
			<p>Auslöser</p>
		</td>
		<td style="border: 1px solid #000000; padding-top: 0cm; padding-bottom: 0cm; padding-left: 0.2cm; padding-right: 0.19cm" width="287">
			<p>Der Game Admin sagt dem Skill ScoreKeeper, dass ein Spieler /
			eine Spielerin zur neu angelegten Spielsitzung hinzugefügt
			werden soll. Der Akteuer sagt z.B. „füge den/die
			Spieler/-in zur Spielrunde hinzu“</p>
		</td>
	</tr>
	<tr valign="top">
		<td style="border: 1px solid #000000; padding-top: 0cm; padding-bottom: 0cm; padding-left: 0.2cm; padding-right: 0.19cm" width="287" height="4">
			<p>Vorbedingungen</p>
		</td>
		<td style="border: 1px solid #000000; padding-top: 0cm; padding-bottom: 0cm; padding-left: 0.2cm; padding-right: 0.19cm" width="287">
			<p>UC1, UC2</p>
		</td>
	</tr>
	<tr valign="top">
		<td style="border: 1px solid #000000; padding-top: 0cm; padding-bottom: 0cm; padding-left: 0.2cm; padding-right: 0.19cm" width="287" height="4">
			<p>Eingehende Informationen</p>
		</td>
		<td style="border: 1px solid #000000; padding-top: 0cm; padding-bottom: 0cm; padding-left: 0.2cm; padding-right: 0.19cm" width="287">
			<p>Spieler/-innen, die hinzugefügt werden sollen</p>
		</td>
	</tr>
	<tr valign="top">
		<td style="border: 1px solid #000000; padding-top: 0cm; padding-bottom: 0cm; padding-left: 0.2cm; padding-right: 0.19cm" width="287" height="42">
			<p>Ergebnisse</p>
		</td>
		<td style="border: 1px solid #000000; padding-top: 0cm; padding-bottom: 0cm; padding-left: 0.2cm; padding-right: 0.19cm" width="287">
			<p>Ein/-e Spieler/-in wird zur Spielrunde hinzugefügt. Der
			Skill wiederholt zur Bestätigung, dass ein der/die
			Spieler/-in hinzugefügt wurde.</p>
		</td>
	</tr>
	<tr valign="top">
		<td style="border: 1px solid #000000; padding-top: 0cm; padding-bottom: 0cm; padding-left: 0.2cm; padding-right: 0.19cm" width="287" height="4">
			<p>Nachbedingungen</p>
		</td>
		<td style="border: 1px solid #000000; padding-top: 0cm; padding-bottom: 0cm; padding-left: 0.2cm; padding-right: 0.19cm" width="287">
			<p>Default-Wert setzen, Funktion zur Änderung der Spielstände
			einfügen</p>
		</td>
	</tr>
	<tr valign="top">
		<td style="border: 1px solid #000000; padding-top: 0cm; padding-bottom: 0cm; padding-left: 0.2cm; padding-right: 0.19cm" width="287" height="61">
			<p>Ablauf</p>
		</td>
		<td style="border: 1px solid #000000; padding-top: 0cm; padding-bottom: 0cm; padding-left: 0.2cm; padding-right: 0.19cm" width="287">
			<ol>
				<li>
<p style="margin-bottom: 0cm">Äußerung
				analysieren</p>
				</li><li>
<p style="margin-bottom: 0cm">Befehl, den/die Spieler/-in
				hinzuzufügen in Äußerung finden</p>
				</li><li>
<p style="margin-bottom: 0cm">Spieler/-in hinzufügen</p>
				</li><li>
<p>Bestätigung ausgeben</p>
			</li></ol>
		</td>
	</tr>
	<tr valign="top">
		<td style="border: 1px solid #000000; padding-top: 0cm; padding-bottom: 0cm; padding-left: 0.2cm; padding-right: 0.19cm" width="287" height="69">
			<p>Erweiterungen</p>
		</td>
		<td style="border: 1px solid #000000; padding-top: 0cm; padding-bottom: 0cm; padding-left: 0.2cm; padding-right: 0.19cm" width="287">
			<p>Offene Punkte: persistente Speicherung der teilnehmenden
			Spieler</p>
		</td>
	</tr>
	<tr valign="top">
		<td style="border: 1px solid #000000; padding-top: 0cm; padding-bottom: 0cm; padding-left: 0.2cm; padding-right: 0.19cm" width="287" height="68">
			<p>Alternativen</p>
		</td>
		<td style="border: 1px solid #000000; padding-top: 0cm; padding-bottom: 0cm; padding-left: 0.2cm; padding-right: 0.19cm" width="287">
			<p>3a.  Reprompt Message (Akteur erinnern, Spieler zur Spielrunde
			hinzuzufügen)</p>
		</td>
	</tr>
</tbody></table>