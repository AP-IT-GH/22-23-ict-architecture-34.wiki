## Changes made on 3-4-2023
Deze pull request bevat een .gitignore, Dockerfile voor de app-container, kleine wijzigingen aan de app-code en wijzigingen aan het docker-compose.yml-bestand voor het opnemen van de app in de container-orchestratie. Let op dat de variabelen van postgres en de S3-bucket (.env) uitgesloten zijn van het project.
## Changes made on 5-5-2023
We hebben de app up-to-date gebracht door de resizer code toe te voegen. Deze hebben we van de casus repository. We kunnen de applicatie runnen en deze werkt ook zoals het hoort tot nu toe.
## Changes made on 15-5-2023
Uploaden van bestanden zorgde ervoor dat de app crashte, dit is nu opgelost.
## Changes made on 17-5-2023
We hebben de poort van de applicate van 300 naar 80 veranderd voor gebruikersgemak(http-protocol). De img-resize image hebben we gepushed op de Elastic Container Registry repo. Deze wordt gebruikt in de lambda-functie om originele afbeeldingen via een Simple Queue System gecomprimeerd worden door de gecontainiseerde image.
We hebben een extra voorziening toegepast: adhv een tweede lambda-functie resizing ge-automatiseerd. bucket triggered de lambda en stuurt ze naar de SQS.
## Changes made on 18-5-2023
We hebben onze webserver voorzien van een domeinnaam via de DNS-service GoDaddy. In de DNS instellingen hebben we geroute naar de elastic IP die geassociëerd is met onze EC2. We hebben een SSL-certificaat bemachtigd via ZeroSSL. We zijn gestart met Cognito authenticatie in orde te brengen.
## Changes made on 19-5-2023
Onze applicatie maakt nu gebruik van RDS. Als de applicatie nu zou crashen, blijven de Postgres tabellen bewaard.
## Changes made on 20-5-2023
Cognito authenticatie met google OAuth 2.0 zorgt ervoor dat users kunnen inloggen. Ook is de RDS aangepast geweest toor een extra email-field toe te voegen waardoor de afbeeldingen getagged zijn door de user die ze aangemaakt hebben.
## Changes made on 20-5-2023
Website(HTML/JS) filtert nu de tabel op de ingelogde user zijn/haar email. En de ingelogde user kan zijn/haar bestanden zien. Het is nu ook mogelijk om terug uit te loggen.