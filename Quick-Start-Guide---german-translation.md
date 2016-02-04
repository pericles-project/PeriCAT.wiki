Dies ist die gekürzte und übersetzte Fassung der englischen Schnellstartanleitung zu Lehrzwecken für die Nestor School 2016.

## Installation
PeriCAT ist ein Java Programm, muss daher nicht installiert werden und läuft auf allen gängigen Betriebssystemen. Es benötigt aber Java 7 (oder höher) welches hier heruntergeladen werden kann: http://www.java.com/download 

Lade die neuste Version von PeriCAT hier runter und extrahiere das ZIP Archiv:
https://github.com/pericles-project/pericat/releases/latest

Führe die .jar Datei aus (Windows: Doppelklick, Linux/OS X: java -jar PeriCAT.jar).

## Erste Schritte
Es folgt eie Schritt für Schritt Anleitung für PeriCAT.

1.Starte PeriCAT. Die Benutzeroberfläche ist unterteilt in drei Registerkarten ("Tabs"). Öffne den Tab zum verkapseln von Informationen ("Information Encapsulation")

2.Lade zwei Datein hoch: Eine Trägerdatei ("carrier") und eine Nutzlastdatei ("payload"). In vielen Fällen entspricht die Trägerdatei dem digitalen Objekt und die Nutzlastdateien den Metadaten.

![PeriCAT screenshot datasets](https://github.com/pericles-project/PeriCAT/blob/master/images/PeriCAT_screenshot_datasets.png)

3. Wechsel Sie zu dem Szenario-Tab: (Dieser Schritt kann übersprungen werden, wenn bekannt ist welcher Algorithmus verwendet werden soll.)

   a. Erstell ein neues Profil mit einem Namen und einer aussagekräftigen Beschreibung.

   b. Füllen Sie den Szenariofrageboten aus. Kriterien die nicht für ihr Szenario relevant sind können aus dem Fragebogen ausgeschlossen werden. Für eine genauere Beschreibung eines Kriteriums können sie mit der Maus über dessen Namen fahren, um eine Kurzinformation angezeigt zu bekommen. Stellen Sie die Schieberegler ein um die Kriterien zu gewichten. Beobachten Sie dabei die Bestenliste, die sich automatisch beim Ändern der Gewichtungen anpasst.

   c. Speichern Sie ihr Szenario. Schauen Sie sich die Bestenliste an. Die Informationsverkapselungsalgorithmen mit der geringsten Distanz zu ihrem Szenario sind diejenigen die am besten auf ihr Szenario passen. Wählen Sie einen der empfohlenen Algorithmen aus und klicken Sie auf den "use this technique" Knopf, um diesen Algorithmus zu verwenden. Das Tool wird zum Informationsverkapselungstab wechseln.

![PeriCAT screenshot datasets](https://github.com/pericles-project/PeriCAT/blob/master/images/PeriCAT_screenshot_highscore.png)

4. Ihr ausgewählter Algorithmus ist in der Liste vorausgewählt. Wenn dieser rot ist kann er aus technischen Gründen nicht für die hochgeladenen Dateien verwendet werden. Überlegen Sie dann einen anderen Algorithmus zu verweden.

5. Wenn der Informationsverkapselungsalgorithmus Konfigurationsoptionen hat wird eine Konfigurationsoberfläche angezeigt. Konfigurieren Sie den Algorithmus, wenn gewünscht.

6. Stellen Sie sicher dass die Option "Use selected algorithm" ausgewählt ist, um den ausgewählten Algorithmus zu verwenden.

7. Drücken Sie den verkapselungsknopf. Das Resultat wird unten in der Informationsverkapselungsregisterkarte im Ausgabebereich angezeigt.

![PeriCAT screenshot encapsulation](https://github.com/pericles-project/PeriCAT/blob/master/images/PeriCAT_screenshot_encapsulation.png)

8. Um verkapselte Informationen wieder zu entkapseln können sie zu der Informationsentkapselungsregisterkarte wechseln. Die verkapselten Informationen werden hier als Optionen für eine Entkapselung angezeigt. Wenn das Tool nach der Verkapselung geschlossen wurde müssen die verkapselten Informationen manuell hinzugefügt werden. Dies kann mit dem "add"-Knopf durchgeführt werden. Selektieren Sie diese Informationen.

9. Selektieren sie den Algorithmus der für die Verkapselung verwendet wurde. Dies wird viel Zeit sparen, die das Tool sonst benötigen würde um herauszufinden welcher Algorithmus verwendet wurde.

10. Drücken Sie den Entkapselungsknopf ("decapsulation"). Die originalen Datein werden nach der Entkapselung im Ausgabebereich angezeigt. Dies kann etwas dauern.

11. Wählen Sie eine der entkapselten Dateien aus um Zusatzinformationen z.B. über den Entkapselungsvorgang zu bekommen.

![PeriCAT screenshot decapsulation](https://github.com/pericles-project/PeriCAT/blob/master/images/PeriCAT_screenshot_decapsulation.png)

12. Schließen Sie das Programm. Dies ist das Ende des Tutorials.