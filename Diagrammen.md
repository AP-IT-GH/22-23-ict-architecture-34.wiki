# ERD

### Schema



### Tabel: File <br  /> 
Deze tabel representeert een bestand dat opgeslagen kan worden in een computersysteem. Het bevat informatie over het bestand, zoals de naam, grootte, type en compressie status.
### Kolommen <br  />
+ Id (Primaire Sleutel): Een unieke identificatie voor elk bestand in het systeem.
+ Name: De naam van het bestand.
+ Size_kb: De grootte van het bestand in kilobytes.
+ Mimetype: Het type bestand, geïdentificeerd door zijn MIME-type.
+ Compressed: Een Boolean-waarde die aangeeft of het bestand gecomprimeerd is of niet.

### Voorbeeld

Id | Name | Size_kb | Mimetype | Compressed
-- | -- | -- | -- | --
1 | image.jpg | 5000 | image/jpeg | false
2 | image.jpg | 1250 | image/jpeg | true
3 | video.mp4 | 500.000 | video/mpeg-4 | false
4 | video.mkv | 250.000 | video/mpeg-4 | true

# Netwerk schema

### Schema


# Architectuur schema
