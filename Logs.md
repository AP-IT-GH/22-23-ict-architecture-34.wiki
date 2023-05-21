## Changes made on 3-4-2023
Deze pull request bevat een .gitignore, Dockerfile voor de app-container, kleine wijzigingen aan de app-code en wijzigingen aan het docker-compose.yml-bestand voor het opnemen van de app in de container-orchestratie. Let op dat de variabelen van postgres en de S3-bucket (.env) uitgesloten zijn van het project.
## Changes made on 5-5-2023
We hebben de app up-to-date gebracht door de resizer code toe te voegen. Deze hebben we van de casus repository. We kunnen de applicatie runnen en deze werkt ook zoals het hoort tot nu toe.
## Changes made on 15-5-2023
upload crash preventie<br>
(uitgebreider noteren)
## Changes made on 17-5-2023
port app veranderd: 3000 -> 80 <br>
img-resize update: original file lezen van bucket A opslaan als resized in bucket B (adhv lambda-functie)<br>
auto-send-to-sqs: automatisatie resizing (adhv lambda-functie)<br>
(uitgebreider noteren)
## Changes made on 18-5-2023
domainname (DNS)<br>
SSL-certifcaat (HTTPS)<br>
Cognito authenticatie met google OAuth 2.0
## Changes made on 19-5-2023
RDS (PostgresQL)<br>
## Changes made on 20-5-2023
Cognito authenticatie met google OAuth 2.0 zorgt ervoor dat images apart getoond worden<br>