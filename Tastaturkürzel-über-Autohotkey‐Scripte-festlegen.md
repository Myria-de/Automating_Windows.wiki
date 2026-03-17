Autohotkey bietet eine einfache Scriptsprache, über die Sie Tastenkombinationen Aktionen zuordnen können. Aus den Scripts lassen sich auch eigenständige EXE-Dateien erstellen, die Sie auf anderen Rechnern verwenden können, ohne dass Autohotkey installiert sein muss. Autohotkey eignet sich auch für relativ komplexe Abläufe. Das setzt jedoch eine eingehende Beschäftigung mit der verwendeten Programmiersprache voraus. Auf https://autohotkey.com finden Sie eine ausführliche Dokumentation und ein sehr aktives Forum - auch mit einem deutschsprachigen Bereich.

**Vorbereitungen:** Installieren Sie Autohotkey über das Setup-Programme. Entpacken Sie das Archiv „Autohotkey-Beispielscripte“ in einen beliebigen Ordner, etwa nach „Dokumente\Autohotkey“. Starten Sie dann das Script Autohotkey-Demo.ahk im Ordner „Autohotkey“ per Doppelklick. Im Infobereich neben der Uhr sehen Sie jetzt das Autohotkey-Symbol. Klicken Sie im Kontextmenü des Icons auf „Edit this Script“.

In der ersten Zeile wird die Funktion AutoUpdate() aus der Bibliothek „Autohotkey\Lib\Autoupdate.ahk“ aufgerufen. Sie bewirkt, dass Änderungen im Script sofort wirksam werden. Ohne diese Funktion müssen Sie Autohotkey-Scripts nach Änderungen entweder neu starten oder über das Infobereich-Icon „Reload This Script“ aufrufen.

**Beispiele:** Die Datei Autohotkey-Demo.ahk enthält mehrere Abschnitte mit Script-Beispielen, die jeweils über eine andere Tastenkombination angesteuert werden. Die Zeile
```
#z::Run("www.pcwelt.de")
```
ruft über die Tastenkombination Win-Z im Browser die angegebene Internet-Adresse auf. „#“ steht für die Windows-Taste. 

„:*:mfg`n::Mit freundlichen Grüßen“ wird ausgeführt, wenn Sie beispielsweise in der Textverarbeitung mfg eintippen und dann die Enter-Taste drücken. 
Im Abschnitt „Windows 10 Tastaturkürzel“ gibt es einige Beispiele für die Neubelegung von Funktionstasten. F12 entspricht Win-I und öffnen die „Einstellungen“. F11 aktiviert Cortana (Win-C) und F10 die Text-Suche über Cortana. Es ist vor lohnend, vor allem umständliche Tastenkombinationen wie Win-Strg-Pfeil-nach-rechts und Win-Strg-Pfeil-nach-links. Damit schalten Sie zum nächsten beziehungsweise vorherigen virtuellen Desktop. Mithilfe des Autohotkey-Scripts erledigen Sie das über die Tasten F8 und F7.

Pfad oder Dateinamen im Windows-Explorer kopieren: Das Script hinter „^!c:“ (Strg-Alt-C) verwendet Funktionen aus „Autohotkey\Lib\Explorer.ahk“. Diese ermitteln im gerade aktiven Windows-Explorer-Fenster den aktuellen Pfad. Um das Script auszuprobieren, gehen Sie im Windows-Explorer in einen Ordner und drücken Strg-Alt-C. In einem Text-Editor oder einem „Datei öffnen“-Dialog fügen Sie den Pfad mit Strg-V ein. Wenn Sie Pfad und Dateinamen benötigen, setzen Sie im Script ein Kommentarzeichen (;) vor die Zeile „toClip := Explorer“_GetPath() und entfernen es vor „toClip := Explorer_GetSelected()“. Mit „toClip := Explorer_GetAll()“ erhalten Sie eine Liste aller Dateien und Ordner.

**Neues Textdokument erstellen:** Per Script lässt sich auch ganz schnell ein neues Dokument in einem gewünschten Ordner erstellen. Gehen Sie zuerst im Windows-Explorer in das Verzeichnis, in dem das Dokument gespeichert werden soll. Mit der Tastenkombination Str-Alt-O („^!o“) rufen Sie das Script auf. Sie müssen dann einen Dateinamen eingeben und mit „OK“ bestätigen. Danach startet LibreOffice und das neue Dokument wird unter dem angegebenen Namen gespeichert. Das Script mit der gleichen Funktion für Word rufen Sie mit Str-Alt-W („^!w“) auf.
