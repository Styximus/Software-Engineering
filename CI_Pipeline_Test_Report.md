## CI/CD-Pipeline – Implementierung und Test

Für das QuizMaster-Projekt wurde eine CI/CD-Pipeline mit GitHub Actions eingerichtet. Ziel ist es, den Build-Prozess zu automatisieren und sicherzustellen, dass die Anwendung sowie die zugehörigen Tests erfolgreich ausgeführt werden können.

Die Pipeline befindet sich unter `.github/workflows/quizmaster.yml` und wird bei Push-Ereignissen, Pull Requests auf den `main`-Branch sowie bei manueller Ausführung gestartet.

### Ablauf der Pipeline

Die Pipeline verwendet einen Windows-2022-Runner und richtet zunächst Java 21 (Eclipse Temurin) ein. Anschließend wird das Maven-Projekt gebaut. Dabei werden sowohl die Anwendung als auch die Testklassen kompiliert.

Im nächsten Schritt wird die Klasse `QuizUiTest` im Headless-Modus ausgeführt. Dadurch können die Quiz- und Workshop-Funktionen überprüft werden, ohne dass dafür eine grafische Oberfläche benötigt wird.

Abschließend wird das erzeugte JAR als GitHub Artifact hochgeladen. Dieses bleibt für 14 Tage verfügbar und kann über den jeweiligen Workflow-Run heruntergeladen werden.

### Durchführung des Tests

Zur Überprüfung wurde die Pipeline über die GitHub-Actions-Oberfläche manuell gestartet (`workflow_dispatch`). Dadurch konnte der vorhandene Workflow getestet werden, ohne dafür eine zusätzliche Codeänderung committen zu müssen.
<img width="1844" height="106" alt="grafik" src="https://github.com/user-attachments/assets/137166fe-9bf9-4405-b516-3a2d7c7e518a" />
<img width="1954" height="707" alt="grafik" src="https://github.com/user-attachments/assets/8565c7ce-01f4-45b3-894a-9d3fcb195f82" />


**Testergebnis:**
- Workflow: QuizMaster CI
- Ausführung: #3
- Status: Erfolgreich (Success)
- Build-Dauer: 28 Sekunden
- Umgebung: Windows Server 2022
- Java-Version: 21 (Eclipse Temurin)
- Build-System: Maven

Alle Schritte der Pipeline wurden erfolgreich abgeschlossen. Insbesondere verliefen der Maven-Build, die Ausführung von `QuizUiTest` und die Bereitstellung des JAR-Artefakts ohne Fehler.

### Fazit

Die CI-Pipeline konnte erfolgreich getestet werden. Der automatisierte Build und die anschließende Überprüfung der Quiz- und Workshop-Funktionen funktionieren wie vorgesehen. Durch die automatische Bereitstellung des JAR-Artefakts steht außerdem nach jedem erfolgreichen Durchlauf eine geprüfte Version der Anwendung zur Verfügung.

Die Pipeline bietet damit eine Grundlage für die weitere Automatisierung des Entwicklungs- und Bereitstellungsprozesses.
