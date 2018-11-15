<table style="page-break-before: always" width="607" cellspacing="0" cellpadding="7">
	<colgroup><col width="288">
	<col width="288">
	</colgroup><tbody><tr valign="top">
		<td style="border: 1px solid #000000; padding-top: 0cm; padding-bottom: 0cm; padding-left: 0.2cm; padding-right: 0.19cm" width="288" height="3">
			<p><b>Name</b></p>
		</td>
		<td style="border: 1px solid #000000; padding-top: 0cm; padding-bottom: 0cm; padding-left: 0.2cm; padding-right: 0.19cm" width="288">
			<p><b>Set score (UC10)</b></p>
		</td>
	</tr>
	<tr valign="top">
		<td style="border: 1px solid #000000; padding-top: 0cm; padding-bottom: 0cm; padding-left: 0.2cm; padding-right: 0.19cm" width="288" height="23">
			<p>Kurzbeschreibung</p>
		</td>
		<td style="border: 1px solid #000000; padding-top: 0cm; padding-bottom: 0cm; padding-left: 0.2cm; padding-right: 0.19cm" width="288">
			<p>Der Alexa-Skill kann einen veränderten (erhöht/verringert)
			Spielstand setzen. 
			</p>
		</td>
	</tr>
	<tr valign="top">
		<td style="border: 1px solid #000000; padding-top: 0cm; padding-bottom: 0cm; padding-left: 0.2cm; padding-right: 0.19cm" width="288" height="4">
			<p>Akteure</p>
		</td>
		<td style="border: 1px solid #000000; padding-top: 0cm; padding-bottom: 0cm; padding-left: 0.2cm; padding-right: 0.19cm" width="288">
			<p>Player</p>
		</td>
	</tr>
	<tr valign="top">
		<td style="border: 1px solid #000000; padding-top: 0cm; padding-bottom: 0cm; padding-left: 0.2cm; padding-right: 0.19cm" width="288" height="43">
			<p>Auslöser</p>
		</td>
		<td style="border: 1px solid #000000; padding-top: 0cm; padding-bottom: 0cm; padding-left: 0.2cm; padding-right: 0.19cm" width="288">
			<p>Durch den Befehl des Akteurs, den Spielstand zu ändern,
			wird im &lt;&lt;Subsystem&gt;&gt; ‘‘Universal Game
			Profile‘‘ der Spielstand erhöht/verringert und
			gesetzt. Der Akteur sagt z.B. „ändere den Spielstand
			des Spielers XYZ um…/auf…“. 
			</p>
		</td>
	</tr>
	<tr valign="top">
		<td style="border: 1px solid #000000; padding-top: 0cm; padding-bottom: 0cm; padding-left: 0.2cm; padding-right: 0.19cm" width="288" height="4">
			<p>Vorbedingungen</p>
		</td>
		<td style="border: 1px solid #000000; padding-top: 0cm; padding-bottom: 0cm; padding-left: 0.2cm; padding-right: 0.19cm" width="288">
			<p>UC1, UC2, UC3, UC7, Increase Score, Decrease Score</p>
		</td>
	</tr>
	<tr valign="top">
		<td style="border: 1px solid #000000; padding-top: 0cm; padding-bottom: 0cm; padding-left: 0.2cm; padding-right: 0.19cm" width="288" height="4">
			<p>Eingehende Informationen</p>
		</td>
		<td style="border: 1px solid #000000; padding-top: 0cm; padding-bottom: 0cm; padding-left: 0.2cm; padding-right: 0.19cm" width="288">
			<p>Erhöhter/verringerter Spielstand</p>
		</td>
	</tr>
	<tr valign="top">
		<td style="border: 1px solid #000000; padding-top: 0cm; padding-bottom: 0cm; padding-left: 0.2cm; padding-right: 0.19cm" width="288" height="43">
			<p>Ergebnisse</p>
		</td>
		<td style="border: 1px solid #000000; padding-top: 0cm; padding-bottom: 0cm; padding-left: 0.2cm; padding-right: 0.19cm" width="288">
			<p>Der zu ändernde wird nach der Veränderung
			festgesetzt, gespeichert und an ‘‘Change Score‘‘
			übergeben. Zur Bestätigung wird dies ggf. ausgegeben.</p>
		</td>
	</tr>
	<tr valign="top">
		<td style="border: 1px solid #000000; padding-top: 0cm; padding-bottom: 0cm; padding-left: 0.2cm; padding-right: 0.19cm" width="288" height="4">
			<p>Nachbedingungen</p>
		</td>
		<td style="border: 1px solid #000000; padding-top: 0cm; padding-bottom: 0cm; padding-left: 0.2cm; padding-right: 0.19cm" width="288">
			<p>Keine</p>
		</td>
	</tr>
	<tr valign="top">
		<td style="border: 1px solid #000000; padding-top: 0cm; padding-bottom: 0cm; padding-left: 0.2cm; padding-right: 0.19cm" width="288" height="62">
			<p>Ablauf</p>
		</td>
		<td style="border: 1px solid #000000; padding-top: 0cm; padding-bottom: 0cm; padding-left: 0.2cm; padding-right: 0.19cm" width="288">
			<ol>
				<li>
<p style="margin-bottom: 0cm">Spielstand wird
				erhöht/verringert</p>
				</li><li>
<p style="margin-bottom: 0cm">Änderung wird gesetzt
				und gespeichert</p>
				</li><li>
<p>Änderung wird an ‘‘Change Score‘‘
				übergeben 
				</p>
			</li></ol>
		</td>
	</tr>
	<tr valign="top">
		<td style="border: 1px solid #000000; padding-top: 0cm; padding-bottom: 0cm; padding-left: 0.2cm; padding-right: 0.19cm" width="288" height="70">
			<p>Erweiterungen</p>
		</td>
		<td style="border: 1px solid #000000; padding-top: 0cm; padding-bottom: 0cm; padding-left: 0.2cm; padding-right: 0.19cm" width="288">
			<p>Offene Punkte: persistente Speicherung des neu gesetzten
			Spielstands.</p>
		</td>
	</tr>
	<tr valign="top">
		<td style="border: 1px solid #000000; padding-top: 0cm; padding-bottom: 0cm; padding-left: 0.2cm; padding-right: 0.19cm" width="288" height="69">
			<p>Alternativen</p>
		</td>
		<td style="border: 1px solid #000000; padding-top: 0cm; padding-bottom: 0cm; padding-left: 0.2cm; padding-right: 0.19cm" width="288">
			<p><br>
			</p>
		</td>
	</tr>
</tbody></table>