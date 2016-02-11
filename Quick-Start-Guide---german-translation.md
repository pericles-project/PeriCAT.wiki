Dies ist eine gekürzte und übersetzte Fassung der englischen Schnellstartanleitung zu Lehrzwecken für die Nestor School 2016.

## Installation
PeriCAT ist ein Java Programm, muss daher nicht installiert werden und läuft auf allen gängigen Betriebssystemen. Es benötigt aber Java 7 (oder höher) welches hier heruntergeladen werden kann: http://www.java.com/download 

Laden Sie die neuste Version von PeriCAT runter und extrahieren Sie das ZIP Archiv:
https://github.com/pericles-project/pericat/releases/latest

Führen Sie die .jar Datei aus (Windows: Doppelklick, Linux/OS X: java -jar PeriCAT.jar).

## Erste Schritte
Es folgt eie Schritt für Schritt Anleitung für PeriCAT.

1.Starten Sie PeriCAT. Die Benutzeroberfläche ("GUI") ist unterteilt in drei Registerkarten ("Tabs"). Öffnen Sie den Tab zum Verkapseln von Informationen ("Information Encapsulation")

2.Laden Sie zwei Datein hoch: Eine Trägerdatei ("carrier") und eine Nutzlastdatei ("payload"). In vielen Fällen entspricht die Trägerdatei dem digitalen Objekt und die Nutzlastdateien sind Metadaten.

![PeriCAT screenshot datasets](https://github.com/pericles-project/PeriCAT/blob/master/images/PeriCAT_screenshot_datasets.png)

3. Wechsel Sie zu dem Szenario-Tab: (Dieser Schritt kann übersprungen werden, wenn bekannt ist welcher Algorithmus verwendet werden soll.)

   a. Erstelln Sie ein neues Szenario mit einem Namen und einer aussagekräftigen Beschreibung.

   b. Füllen Sie den Szenariofrageboten aus. Kriterien die nicht für ihr Szenario relevant sind können aus dem Fragebogen ausgeschlossen werden (rotes X). Für eine genauere Beschreibung eines Kriteriums können sie mit der Maus über dessen Namen fahren, um eine Kurzbeschreibung angezeigt zu bekommen. Stellen Sie die Schieberegler ein um die Kriterien zu gewichten. Beobachten Sie dabei die Highscore, die sich automatisch beim Ändern der Gewichtungen anpasst.

   c. Speichern Sie ihr Szenario. Schauen Sie sich die Highscore an. Die Algorithmen mit der geringsten Distanz zu ihrem Szenario sind diejenigen die am besten zu ihrem Szenario passen. Wählen Sie einen der empfohlenen Algorithmen aus und klicken Sie auf den "use this technique"-Knopf, um diesen zu verwenden. Das Tool wird zum Informationsverkapselungs-Tab wechseln.

![PeriCAT screenshot datasets](https://github.com/pericles-project/PeriCAT/blob/master/images/PeriCAT_screenshot_highscore.png)

4. Ihr ausgewählter Algorithmus ist in der Liste vorausgewählt. Wenn dieser rot ist kann er aus technischen Gründen nicht für die hochgeladenen Dateien verwendet werden. Sie können dann entweder einen anderen Algorithmus verweden, oder die Liste der zu verkapselnden Dateien ändern.

5. Wenn der Algorithmus Optionen zum Konfigurieren hat wird eine Konfigurationsoberfläche angezeigt. Konfigurieren Sie den Algorithmus bei Bedarf.

6. Stellen Sie sicher dass die Option "Use selected algorithm" ausgewählt ist, um den ausgewählten Algorithmus zu verwenden.

7. Drücken Sie den verkapselungsknopf. Das Resultat wird unten in dem Tab im Ausgabebereich angezeigt.

![PeriCAT screenshot encapsulation](https://github.com/pericles-project/PeriCAT/blob/master/images/PeriCAT_screenshot_encapsulation.png)

8. Um verkapselte Informationen wieder zu entkapseln können Sie in den "Information decapsulation"-Tab wechseln. Die verkapselten Informationen werden hier als Optionen für eine Entkapselung angezeigt. Wenn das Tool nach der Verkapselung geschlossen wurde müssen die verkapselten Informationen zunächst wieder manuell hinzugefügt werden. Dies kann mit dem "add"-Knopf durchgeführt werden. Selektieren Sie diese Informationen.

9. Selektieren sie den Algorithmus der für die Verkapselung verwendet wurde. Dies wird viel Zeit sparen, die das Tool sonst benötigen würde um herauszufinden welcher Algorithmus verwendet wurde.

10. Drücken Sie den Entkapselungsknopf ("decapsulation"). Die originalen Datein werden nach der Entkapselung im Ausgabebereich angezeigt. Dies kann etwas dauern.

11. Wählen Sie eine der entkapselten Dateien aus um Zusatzinformationen z.B. über den Entkapselungsvorgang zu bekommen.

![PeriCAT screenshot decapsulation](https://github.com/pericles-project/PeriCAT/blob/master/images/PeriCAT_screenshot_decapsulation.png)

12. Schließen Sie das Programm. Dies ist das Ende des Tutorials.