<table style="page-break-before: always" width="605" cellspacing="0" cellpadding="7">
	<colgroup><col width="287">
	<col width="287">
	</colgroup><tbody><tr valign="top">
		<td style="border: 1px solid #000000; padding-top: 0cm; padding-bottom: 0cm; padding-left: 0.2cm; padding-right: 0.19cm" width="287" height="3">
			<p><b>Name</b></p>
		</td>
		<td style="border: 1px solid #000000; padding-top: 0cm; padding-bottom: 0cm; padding-left: 0.2cm; padding-right: 0.19cm" width="287">
			<p><b>Increase score</b><b> (UC11)</b></p>
		</td>
	</tr>
	<tr valign="top">
		<td style="border: 1px solid #000000; padding-top: 0cm; padding-bottom: 0cm; padding-left: 0.2cm; padding-right: 0.19cm" width="287" height="23">
			<p>Kurzbeschreibung</p>
		</td>
		<td style="border: 1px solid #000000; padding-top: 0cm; padding-bottom: 0cm; padding-left: 0.2cm; padding-right: 0.19cm" width="287">
			<p>Die Punktezahl eines Spielers kann erhöht werden.</p>
		</td>
	</tr>
	<tr valign="top">
		<td style="border: 1px solid #000000; padding-top: 0cm; padding-bottom: 0cm; padding-left: 0.2cm; padding-right: 0.19cm" width="287" height="4">
			<p>Akteure</p>
		</td>
		<td style="border: 1px solid #000000; padding-top: 0cm; padding-bottom: 0cm; padding-left: 0.2cm; padding-right: 0.19cm" width="287">
			<p>Player</p>
		</td>
	</tr>
	<tr valign="top">
		<td style="border: 1px solid #000000; padding-top: 0cm; padding-bottom: 0cm; padding-left: 0.2cm; padding-right: 0.19cm" width="287" height="43">
			<p>Auslöser</p>
		</td>
		<td style="border: 1px solid #000000; padding-top: 0cm; padding-bottom: 0cm; padding-left: 0.2cm; padding-right: 0.19cm" width="287">
			<p style="margin-bottom: 0cm">Der Player sagt dem Skill
			ScoreKeeper, um wie viel  seine Punktezahl erhöht werden
			soll.</p>
			<p>Der Akteur sagt z.B. „erhöhe Punkte von Musterman um
			10“ (daraufhin addiert der Alexa-Skill 10 zu der Punktezahl
			des Spielers Musterman)</p>
		</td>
	</tr>
	<tr valign="top">
		<td style="border: 1px solid #000000; padding-top: 0cm; padding-bottom: 0cm; padding-left: 0.2cm; padding-right: 0.19cm" width="287" height="4">
			<p>Vorbedingungen</p>
		</td>
		<td style="border: 1px solid #000000; padding-top: 0cm; padding-bottom: 0cm; padding-left: 0.2cm; padding-right: 0.19cm" width="287">
			<p>UC1</p>
		</td>
	</tr>
	<tr valign="top">
		<td style="border: 1px solid #000000; padding-top: 0cm; padding-bottom: 0cm; padding-left: 0.2cm; padding-right: 0.19cm" width="287" height="4">
			<p>Eingehende Informationen</p>
		</td>
		<td style="border: 1px solid #000000; padding-top: 0cm; padding-bottom: 0cm; padding-left: 0.2cm; padding-right: 0.19cm" width="287">
			<ul>
				<li>
<p style="margin-bottom: 0cm">Zahl der Punkte, um die
				erhöht werden soll</p>
				</li><li>
<p>Spieler, dessen Punkte erhöht werden sollen</p>
			</li></ul>
		</td>
	</tr>
	<tr valign="top">
		<td style="border: 1px solid #000000; padding-top: 0cm; padding-bottom: 0cm; padding-left: 0.2cm; padding-right: 0.19cm" width="287" height="42">
			<p>Ergebnisse</p>
		</td>
		<td style="border: 1px solid #000000; padding-top: 0cm; padding-bottom: 0cm; padding-left: 0.2cm; padding-right: 0.19cm" width="287">
			<p style="margin-bottom: 0cm">Die Punktezahl des Spielers wurde um
			den Wert erhöht</p>
			<p><br>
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
<p style="margin-bottom: 0cm">Der Punktewert des gegebenen
				Spielers wird geholt</p>
				</li><li>
<p style="margin-bottom: 0cm">Der geholte Wert wird mit dem
				gegebenen Punkten addiert</p>
				</li><li>
<p>Der neue Punktewert wird dem gewählten Spieler
				zugeordnet</p>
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
			<p><br>
			</p>
		</td>
	</tr>
</tbody></table>