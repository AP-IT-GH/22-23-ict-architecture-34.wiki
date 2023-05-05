# Introductie
Welkom bij onze blueprint voor het vak ICT-architectuur. Hierin bevindt zich een overzicht van onze aanbevelingen voor het optimaliseren van de Proof of Concept (PoC) module van ACME corp voor het hosten van afbeeldingen en videomateriaal. ACME corp heeft deze module laten ontwikkelen om hun klanten een betere gebruikerservaring te bieden bij het delen en opslaan van media. <br /> <br /> Er is uitgebreid onderzoek gedaan naar de huidige status van de PoC module en we hebben aanbevelingen voor verbeteringen geformuleerd. De architectuurprincipes die we hebben geïdentificeerd als belangrijk voor de module en hoe we deze hebben geïmplementeerd om de prestaties, beveiliging en schaalbaarheid te verbeteren komen vervolgens aan bod. We zullen ook enkele belangrijke methoden en tools bespreken die we hebben gebruikt bij het ontwerpen en implementeren van onze aanbevelingen. <br /> <br /> Aan het einde van dit verslag hopen we dat u een beter begrip heeft van hoe ICT-architectuur kan worden toegepast om de prestaties en veiligheid van een module te verbeteren en om te zorgen dat deze schaalbaar is om te voldoen aan de behoeften van een groeiend klantenbestand.

# Casus
ACME corp heeft een Proof of Concept (PoC) module laten ontwikkelen voor het hosten van afbeeldingen en videomateriaal. Gebruikers kunnen afbeeldingen en video’s uploaden, bestaande items bekijken en items verwijderen. De module os ontwikkeld als monolitische webapplicatie, met een front-end voor het uploaden van afbeeldingen. <br /> <br /> ACME heeft plannen om deze module te gebruiken in haar websites en applicaties. We spreken over een twintig-tal websites en applicaties. In totaal spreken we over een databank van 2 miljoen afbeeldingen van ongeveer 5MB per stuk (volledige resolutie) en 100.000 video’s van ongeveer 500 MB per stuk (niet gecomprimeerd). Er worden ongeveer duizend afbeeldingen en 100 video’s per dag toegevoegd. Er worden naar schatting 1 miljoen afbeeldingen opgevraagd, veelal dezelfde afbeeldingen. Deze afbeeldingen worden gecomprimeerd opgevraagd, dit komt gemddeld op 500kB per stuk. Verder worden er ongeveer 10.000 video’s afgespeeld. Ook hier worden ze gecodeerd opgevraagd zodat de bestandsgrootte ongeveer een tiende is van het origineel. Opladen en downloaden/afspelen gebeurt voornamelijk tijdens de bedrijfsuren, van 9u tot 17u. <br /> <br />
De IT directeur is bang dat de applicatie in productie onder belastingen kan falen en wil er zeker van zijn dat ze klaar is voor de productie werklast.
# Vereisten
+ Kost efficient
+ Schaalbaar:
  + Toevoegen nieuwe content
  + Uitlezen van bestaande content (afbeeldingen inbedden in bestaande applicaties, doorlinken naar video’s)
+ Uitbreidbare werkflow
  + Module moet functioneel kunnen uitgebreid worden met bijkomende functionaliteiten:
    + Afbeeldingen herschalen
    + Video’s hercoderen
    + Content moderation: ongepaste afbeeldingen labelen
+ Piekbelasting
+ High availability (compute, storage, database moeten highly available opgezet worden)
+ AWS moet als cloudpartner gebruikt worden
+ Testplan voor performance testing

# Verwachtingen
+ Documentatie: blueprint + ontwerp
+ Github repository
+ Voortgangsverslagen
+ Werkende demo
+ Presentatie