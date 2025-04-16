
##  Subzero
###  Lighthouse Performance test Mobile

<img width="1432" alt="Subzero mobile" src="https://github.com/user-attachments/assets/2e686fe3-1909-4e45-916b-f7a0753a1a73" />

### Metrics
<img width="1194" alt="Subzero mobile statistieken" src="https://github.com/user-attachments/assets/6bb232e4-987b-4f3b-9456-5acf5ef1adcd" />

### Diagnose

<img width="1196" alt="Subzero mobile perfomance gegevens" src="https://github.com/user-attachments/assets/a8e03323-5258-4b4a-aeb9-cf5560897da2" />

<img width="1198" alt="Subzero mobile perfomance uitslag" src="https://github.com/user-attachments/assets/9e40c3c0-e765-4856-9c06-c9ae9ec1e016" />


**

### LCP 

### Probleem:
De afbeelding kost veel tijd om te laden

<img width="1196" alt="LCP mobile" src="https://github.com/user-attachments/assets/40a9c26a-db83-40eb-a04f-a72e5d5a9d2d" />

### Oplossingen:

* De afbeeldingen omzetten naar AVIF of WebP. Hierdoor worden ze verkleind en sneller ingeladen
* Geef afbeeldingen een vaste breedte en hoogte om onverwachte verschuivingen in de layout te voorkomen.

### Voorbeeld code:

Gebruik de picture tag om meerdere afbeeldingsformaten aan te bieden, zoals AVIF en WebP, met een <img>-tag als fallback voor oudere browsers.

### Afbeeldingen 

<img width="1198" alt="Afbeeldingen ( mobile )" src="https://github.com/user-attachments/assets/7c3dbe43-72cf-47f0-a1cc-966e6f59860f" />

### Probleem

Afbeeldingen kunnen veel tijd kosten om in te laden als ze te groot zijn.

### Oplossing

De oplossing is om de afbeeldingen omzetten naar AVIF of WebP. Hierdoor worden ze verkleind en sneller ingeladen.
Geef de afbeeldingen een vaste breedte en hoogte om layout shift te voorkomen. 

Als sommige afbeeldingen nog niet direct zichtbaar zijn, kun je hiervoor lazy loading gebruiken. De afbeeldingen worden dan pas ingeladen zodra je er naartoe scrolt.

### Zet de tekst compressie aan

### Probleem
De tekst en ongebruikte ruimte in HTML,CSS,JS,JSON bestanden zorgen ervoor dat de bestanden te groot zijn.

### Oplossing
Je kunt de tekst compressie (Gzip & Brotli) aanzetten zodat het bestand verkleind word. Hiervoor kun je een npm pakket compression installeren.

Voordelen van Gzip het word goed ondersteund ook in de oudere browsers. 
Brotli word goed ondersteund door de moderne browsers en is iets krachtiger dan Gzip.

Gebruik beiden zodat je ook een fallback hebt.

<img width="1186" alt="Tekst compressie mobile" src="https://github.com/user-attachments/assets/4240bcc4-3a3e-4f65-a853-9116c069318f" />

### Verwijder bronnen die weergave blokkeren

Probleem
Sommige bestanden (zoals CSS of JavaScript) vertragen het tonen van de pagina aan je bezoekers.

<img width="1176" alt="Verwijder bronnen" src="https://github.com/user-attachments/assets/df91c091-8ccd-4a06-a360-93af7a8eba68" />

Oplossingen

Deze code zorgt ervoor dat javascript later ingeladen word nadat HTML ingeladen is. 

script src="script.js" defer script
