This describes how to perform a new static code analysis and generate an analysis report using Sonarqube and SonarScanner using my existing Sonarqube setup.

1. *Run Sonarqube* by running the Docker container from Docker Desktop
2. Visit localhost:9000 in a web browser to view the Sonarqube dashboard
3. Generate a new scan token for the tournamention project in the dashboard
4. In cmd, run the command `sonar-scanner.bat -D"sonar.projectKey=tournamention" -D"sonar.sources=." -D"sonar.host.url=http://localhost:9000" -D"sonar.token=${TOKEN}"
5. The latest report is now available in the Sonarqube dashboard