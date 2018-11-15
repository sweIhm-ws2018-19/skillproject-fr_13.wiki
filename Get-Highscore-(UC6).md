<table style="page-break-before: always" width="605" cellspacing="0" cellpadding="7">
	<colgroup><col width="287">
	<col width="287">
	</colgroup><tbody><tr valign="top">
		<td style="border: 1px solid #000000; padding-top: 0cm; padding-bottom: 0cm; padding-left: 0.2cm; padding-right: 0.19cm" width="287" height="3">
			<p><b>Name</b></p>
		</td>
		<td style="border: 1px solid #000000; padding-top: 0cm; padding-bottom: 0cm; padding-left: 0.2cm; padding-right: 0.19cm" width="287">
			<p><b>Get Highscore (UC6)</b></p>
		</td>
	</tr>
	<tr valign="top">
		<td style="border: 1px solid #000000; padding-top: 0cm; padding-bottom: 0cm; padding-left: 0.2cm; padding-right: 0.19cm" width="287" height="23">
			<p>Kurzbeschreibung</p>
		</td>
		<td style="border: 1px solid #000000; padding-top: 0cm; padding-bottom: 0cm; padding-left: 0.2cm; padding-right: 0.19cm" width="287">
			<p>Der Alexa-Skill kann userabhängige Highscores für
			unterschiedliche Spiele speichern und mit jeder neuen Spielrunde
			updaten. Diese werden persistent gespeichert und sind frei
			abrufbar für jeden gelisteten User. 
			</p>
		</td>
	</tr>
	<tr valign="top">
		<td style="border: 1px solid #000000; padding-top: 0cm; padding-bottom: 0cm; padding-left: 0.2cm; padding-right: 0.19cm" width="287" height="4">
			<p>Akteure</p>
		</td>
		<td style="border: 1px solid #000000; padding-top: 0cm; padding-bottom: 0cm; padding-left: 0.2cm; padding-right: 0.19cm" width="287">
			<p>User</p>
		</td>
	</tr>
	<tr valign="top">
		<td style="border: 1px solid #000000; padding-top: 0cm; padding-bottom: 0cm; padding-left: 0.2cm; padding-right: 0.19cm" width="287" height="43">
			<p>Auslöser</p>
		</td>
		<td style="border: 1px solid #000000; padding-top: 0cm; padding-bottom: 0cm; padding-left: 0.2cm; padding-right: 0.19cm" width="287">
			<p style="margin-bottom: 0cm">Der User frägt den Skill
			ScoreKeeper, wie sein Highscore für ein bestimmtes Spiel,
			welches er bereits gespielt hat, ist. 
			</p>
			<p style="margin-bottom: 0cm"><br>
			</p>
			<p style="margin-bottom: 0cm">(Daraufhin richtet der Skill die
			„Value Change Function“ auf das ausgewählte Spiel
			aus.)</p>
			<p style="margin-bottom: 0cm"><br>
			</p>
			<p>Der Akteur sagt z.B. „sag mir, wie mein Highsore beim
			Kniffel ist“ 
			</p>
		</td>
	</tr>
	<tr valign="top">
		<td style="border: 1px solid #000000; padding-top: 0cm; padding-bottom: 0cm; padding-left: 0.2cm; padding-right: 0.19cm" width="287" height="4">
			<p>Vorbedingungen</p>
		</td>
		<td style="border: 1px solid #000000; padding-top: 0cm; padding-bottom: 0cm; padding-left: 0.2cm; padding-right: 0.19cm" width="287">
			<p>UC1, UC3; User muss das betreffende Spiel schonmal gespielt
			haben</p>
		</td>
	</tr>
	<tr valign="top">
		<td style="border: 1px solid #000000; padding-top: 0cm; padding-bottom: 0cm; padding-left: 0.2cm; padding-right: 0.19cm" width="287" height="4">
			<p>Eingehende Informationen</p>
		</td>
		<td style="border: 1px solid #000000; padding-top: 0cm; padding-bottom: 0cm; padding-left: 0.2cm; padding-right: 0.19cm" width="287">
			<p>Spielendergebnisse</p>
		</td>
	</tr>
	<tr valign="top">
		<td style="border: 1px solid #000000; padding-top: 0cm; padding-bottom: 0cm; padding-left: 0.2cm; padding-right: 0.19cm" width="287" height="42">
			<p>Ergebnisse</p>
		</td>
		<td style="border: 1px solid #000000; padding-top: 0cm; padding-bottom: 0cm; padding-left: 0.2cm; padding-right: 0.19cm" width="287">
			<p>Der Skill addiert die Anzahl der gewonnenen und verlorenen
			Spiele und kann daraus einen userspezifischen Highscore errechnen.
			Zur Bestätigung kann er diesen dem anfragenden User ausgeben.
						</p>
		</td>
	</tr>
	<tr valign="top">
		<td style="border: 1px solid #000000; padding-top: 0cm; padding-bottom: 0cm; padding-left: 0.2cm; padding-right: 0.19cm" width="287" height="4">
			<p>Nachbedingungen</p>
		</td>
		<td style="border: 1px solid #000000; padding-top: 0cm; padding-bottom: 0cm; padding-left: 0.2cm; padding-right: 0.19cm" width="287">
			<p>Keine</p>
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
<p style="margin-bottom: 0cm">Befehl, einen Highscore zu
				erstellen/upzudaten in der Äußerung finden</p>
				</li><li>
<p style="margin-bottom: 0cm">Neuen Highscore berechnen</p>
				</li><li>
<p>Zur Bestätigung neuen Highscore ausgeben</p>
			</li></ol>
		</td>
	</tr>
	<tr valign="top">
		<td style="border: 1px solid #000000; padding-top: 0cm; padding-bottom: 0cm; padding-left: 0.2cm; padding-right: 0.19cm" width="287" height="69">
			<p>Erweiterungen</p>
		</td>
		<td style="border: 1px solid #000000; padding-top: 0cm; padding-bottom: 0cm; padding-left: 0.2cm; padding-right: 0.19cm" width="287">
			<p>Offene Punkte: persistente Speicherung der Highscores</p>
		</td>
	</tr>
	<tr valign="top">
		<td style="border: 1px solid #000000; padding-top: 0cm; padding-bottom: 0cm; padding-left: 0.2cm; padding-right: 0.19cm" width="287" height="68">
			<p>Alternativen</p>
		</td>
		<td style="border: 1px solid #000000; padding-top: 0cm; padding-bottom: 0cm; padding-left: 0.2cm; padding-right: 0.19cm" width="287">
			<p>3a.  Reprompt Message (User daran erinnern, neue
			Spielendergebnisse zum Highscore hinzuzufügen)</p>
		</td>
	</tr>
</tbody></table>