Mit Autoit entwickeln Sie unter Windows Scripte für fast alle Aufgaben. Die Scripte lassen sich als EXE-Dateien compilieren und laufen dann auch auf PCs, auf denen Autoit nicht installiert ist. Bei der Installation wird der Script-Editor Scite eingerichtet, der als Entwicklungsumgebung dient.

Wer sich schon einmal mit der Programmiersprache BASIC beschäftigt hat, findet sich in Autoit schnell zurecht. Außerdem haben zahlreiche Autoit-Anwender nützliche Scripte veröffentlicht haben. Als Ausgangspunkt für die Suche kann das Forum von www.autoitscript.com dienen. In das Archiv Autoit-Demo haben wir mehrere Scripte gepackt, die Ihnen einen ersten Eindruck vermitteln.

**Lautstärke regeln:** Das Script VolControl.au3 zeigt, wie sich die Lautstärke per Script ändern lässt. Das ist vor allem dann nützlich, wenn Sie nach dem Windows-Start immer eine vordefinierte Lautstärke haben oder die Lautstärke per Tastenkombination steuern möchten. Autoit benötigt dazu allerdings die Hilfe der Programmbibliothek Bass.dll sowie der zugehörigen Autoit-Wrapper, die im gleichen Verzeichnis liegen müssen.

VolControl.au3 ist als Tool für die Kommandozeile konfiguriert. Öffnen Sie es über den Kontextmenüpunkt „Edit Script“ in Scite. Gehen Sie auf „Tools -> Compile“, um die Exe-Datei zu erstellen. Im Fenster „Autoit3Wrapper“ klicken Sie einfach auf „Compile Script“. Öffnen Sie eine Eingabeaufforderung und wechseln Sie mit cd in das Verzeichnis, in dem VolControl.exe liegt. Sie können jetzt mit folgendem Befehl den Lautsprecher stumm schalten:
```
VolControl.exe /s 0
```
Verwenden Sie _VolControl.exe /s 50_, um eine mittlere Lautstärke einzustellen. Der Maximalwert ist „100“. Die Batch-Datei „VolControl.bat“ (in Autoit-Demo enthalten) zeigt, wie Sie das Autoit-Script als Umschalter verwenden. Definieren Sie für die Batch-Datei eine Tastenkombination, wie in -> Punkt 2 oder 3 für Programme beschrieben. 

**Standarddrucker wechseln:** Das Autoit-Script „Standard_Drucker_setzen.au3“ demonstriert, wie sich der Standard-Drucker abhängig von bestimmten Bedingungen ändern lässt. Das Script kann dafür die IP-Adresse oder die SSID des WLANs auswerten. Das ist praktisch, wenn Sie mit Ihrem Notebook zuhause oder im Firmennetzwerk automatisch den passenden Drucker einstellen möchten. Die Kommentare im Script informieren Sie über die unterschiedlichen Optionen.

**Standard-Wiedergabegerät wechseln:** Sie verwenden Kopfhörer, Bluetooth-Boxen und USB-Lautsprecher? Dann ist es umständlich je nach Bedarf zwischen diesen umzuschalten. Im Ordner „Audio_umschalten“ finden Sie das bereits kompilierte Autoit-Script SSD.exe. Darüber legen Sie Verknüpfungen an, über die Sie das eine oder andere Gerät aktivieren. Wie ein Umschalter funktioniert zeigt die Datei „AudioSwitch.bat“. Sie müssen hier nur die Nummer der gewünschten Geräte konfigurieren. Die Reihenfolge zeigt Ihnen SSD.exe an.
