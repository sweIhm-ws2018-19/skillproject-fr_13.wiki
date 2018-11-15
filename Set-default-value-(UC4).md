<table style="page-break-before: always" width="605" cellspacing="0" cellpadding="7">
	<colgroup><col width="287">
	<col width="287">
	</colgroup><tbody><tr valign="top">
		<td style="border: 1px solid #000000; padding-top: 0cm; padding-bottom: 0cm; padding-left: 0.2cm; padding-right: 0.19cm" width="287" height="3">
			<p><b>Name</b></p>
		</td>
		<td style="border: 1px solid #000000; padding-top: 0cm; padding-bottom: 0cm; padding-left: 0.2cm; padding-right: 0.19cm" width="287">
			<p><b>Set default value (UC4)</b></p>
		</td>
	</tr>
	<tr valign="top">
		<td style="border: 1px solid #000000; padding-top: 0cm; padding-bottom: 0cm; padding-left: 0.2cm; padding-right: 0.19cm" width="287" height="23">
			<p>Kurzbeschreibung</p>
		</td>
		<td style="border: 1px solid #000000; padding-top: 0cm; padding-bottom: 0cm; padding-left: 0.2cm; padding-right: 0.19cm" width="287">
			<p>Der Alexa-Skill setzt nach der Einrichtung eines Spiel-Profils
			einen Startwert abhängig von dem Spiel, das gespielt werden
			soll (verschiedene Startwerte: Darts, Schafkopf, etc.) und
			bestätigt diesen Vorrang. 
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
			<p style="margin-bottom: 0cm">Der Game Admin sagt dem Skill
			ScoreKeeper, welches Spiel gespielt werden soll. 
			</p>
			<p>Der Akteur sagt z.B. „wir spielen jetzt Schafkopf“
			(daraufhin setzt Alexa den Startwert auf 0)</p>
		</td>
	</tr>
	<tr valign="top">
		<td style="border: 1px solid #000000; padding-top: 0cm; padding-bottom: 0cm; padding-left: 0.2cm; padding-right: 0.19cm" width="287" height="4">
			<p>Vorbedingungen</p>
		</td>
		<td style="border: 1px solid #000000; padding-top: 0cm; padding-bottom: 0cm; padding-left: 0.2cm; padding-right: 0.19cm" width="287">
			<p>UC2</p>
		</td>
	</tr>
	<tr valign="top">
		<td style="border: 1px solid #000000; padding-top: 0cm; padding-bottom: 0cm; padding-left: 0.2cm; padding-right: 0.19cm" width="287" height="4">
			<p>Eingehende Informationen</p>
		</td>
		<td style="border: 1px solid #000000; padding-top: 0cm; padding-bottom: 0cm; padding-left: 0.2cm; padding-right: 0.19cm" width="287">
			<p>Spiel, welches gespielt wird</p>
		</td>
	</tr>
	<tr valign="top">
		<td style="border: 1px solid #000000; padding-top: 0cm; padding-bottom: 0cm; padding-left: 0.2cm; padding-right: 0.19cm" width="287" height="42">
			<p>Ergebnisse</p>
		</td>
		<td style="border: 1px solid #000000; padding-top: 0cm; padding-bottom: 0cm; padding-left: 0.2cm; padding-right: 0.19cm" width="287">
			<p style="margin-bottom: 0cm">Der Startwert für jeden Spieler
			(für alle identisch) wird abhängig vom gespielten Spiel
			eingerichtet. 
			</p>
			<p>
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
<p style="margin-bottom: 0cm">Ein Spielprofil wird
				eingerichtet</p>
				</li><li>
<p style="margin-bottom: 0cm">Das Spiel, welches gespielt
				werden soll, wird analysiert</p>
				</li><li>
<p style="margin-bottom: 0cm">Abhängig davon wird ein
				spielspezifischer Startwert gesetzt (z.B. 501 beim Darts)</p>
				</li><li>
<p>Bestätigung des Startwerts wird ausgegeben</p>
			</li></ol>
		</td>
	</tr>
	<tr valign="top">
		<td style="border: 1px solid #000000; padding-top: 0cm; padding-bottom: 0cm; padding-left: 0.2cm; padding-right: 0.19cm" width="287" height="69">
			<p>Erweiterungen</p>
		</td>
		<td style="border: 1px solid #000000; padding-top: 0cm; padding-bottom: 0cm; padding-left: 0.2cm; padding-right: 0.19cm" width="287">
			<p><br>
			</p>
		</td>
	</tr>
	<tr valign="top">
		<td style="border: 1px solid #000000; padding-top: 0cm; padding-bottom: 0cm; padding-left: 0.2cm; padding-right: 0.19cm" width="287" height="68">
			<p>Alternativen</p>
		</td>
		<td style="border: 1px solid #000000; padding-top: 0cm; padding-bottom: 0cm; padding-left: 0.2cm; padding-right: 0.19cm" width="287">
			<p>
			</p>
		</td>
	</tr>
</tbody></table>