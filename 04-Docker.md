# Dockerfile
- docker build -t novadesk-request-tracker. geeft de volgende melding <img width="683" height="173" alt="image" src="https://github.com/user-attachments/assets/317be6e6-b09b-40d8-b309-f455001187bb" />
- dockerfile van de powerpoint gekopieerd en gevraagd aan copilot (in VS code) om mij te helpen dit aan te passen naar mijn huidige project 
- docker build en run uitgevoerd <img width="689" height="795" alt="image" src="https://github.com/user-attachments/assets/0e4d5d2f-73bb-4a0f-a3d8-b159062c6844" />
<img width="1259" height="711" alt="image" src="https://github.com/user-attachments/assets/6cac7c5c-bbdb-459b-82d9-92c61f3b46ea" />
<img width="1247" height="705" alt="image" src="https://github.com/user-attachments/assets/ecfff23a-73c7-4acb-bbe8-3d9a6463bb38" />
<img width="529" height="170" alt="image" src="https://github.com/user-attachments/assets/1cd37c5c-092d-4235-ae9d-8df18762e05c" />
- applicatie via docker: <img width="1911" height="1029" alt="image" src="https://github.com/user-attachments/assets/aed0885e-2e7f-4110-9c75-a1392497a0fd" />

# Docker compose
- er is geen configuratiefile gevonden: <img width="534" height="182" alt="image" src="https://github.com/user-attachments/assets/48aa9643-3960-44b0-b7cb-aa2faabfc466" />
- docker-composefile van de powerpoint gekopieerd en gevraagd aan copilot (in VS code) om mij te helpen dit aan te passen naar mijn huidige project 
- docker compose up --build uitgevoerd 
<img width="1518" height="1222" alt="image" src="https://github.com/user-attachments/assets/620fbde4-e54a-4c1e-8315-746090e969be" />
<img width="1518" height="1222" alt="image" src="https://github.com/user-attachments/assets/0de45e1d-ad93-4e00-b4d4-a6f599407607" />
<img width="942" height="316" alt="image" src="https://github.com/user-attachments/assets/35144107-b907-49a0-a29f-91394cc1e20a" />- dit is niet helemaal goed gegaan. Ik krijg een foutmelding over 'psycopg' in mijn DATABASE_URL. Ik probeer een keer om dit uit de URL te halen en dezelfde als in de powerpoint te gebruiken, maar dit werkt ook niet.
- ik zoek in de officiële documentatie van Docker naar een duidelijk voorbeeld of oplossing https://docs.docker.com/compose/gettingstarted/
- de documentatie helpt me niet echt verder. Ik vraag opnieuw hulp aan copilot. <img width="449" height="253" alt="image" src="https://github.com/user-attachments/assets/24d65cc8-771f-444e-b181-2828c832e6d1" />
- dit werkt wel <img width="1277" height="425" alt="image" src="https://github.com/user-attachments/assets/020d026e-a436-4ade-8e83-790395be6ac5" />
- nu krijg ik een internal server error <img width="1680" height="489" alt="image" src="https://github.com/user-attachments/assets/5043c802-d97b-4633-ab56-98caeca9f70c" />
- ik ben vergeten om seed.py uit te voeren, dus voer ik dit uit: docker compose run --rm web python seed.py en nu werkt het wel<img width="1344" height="199" alt="image" src="https://github.com/user-attachments/assets/7ad0af81-8a3b-4597-a63d-7238293c7730" /> <img width="1915" height="1024" alt="image" src="https://github.com/user-attachments/assets/5fec1a31-37af-4095-a251-afc5b1ebd0b0" />
- het eerste wat opvalt is dat de requests die ik heb aangemaakt voor mijn tests voor de gebruikersklachten, verdwenen zijn. Deze waren er wel lokaal en via dockerfile. 
- Docker Compose kan dus in een teamcontext zeker nuttig zijn, omdat iedereen dan dezelfde versie heeft. Als je lokaal draait of via dockerfile, kunnen aanpassingen wel lokaal gebeuren, maar zijn ze niet met iedereen gedeeld 
- docker compose down uitgevoerd <img width="534" height="140" alt="image" src="https://github.com/user-attachments/assets/7a5def59-6ad1-4ddc-a313-35d03987f844" />

# Vergelijking
- Lokaal zonder Docker: gaat snel en makkelijk voor development, maar hier zal je heel snel het "het werkt op mijn machine"-scenario meemaken
- Via Dockerfile: dit gaat via een container die overal op dezelfde manier draait, dus iets minder gevoelig voor "het werkt op mijn machine". Het is wel beperkt, aangezien mijn nieuw aangemaakte requests daar wel nog in staan, en het dus mijn lokale versie gebruikt. 
- Via Docker Compose: één configuratiebestand met één commando dat voor iedereen hetzelfde resultaat geeft, inclusief database. Het vraagt wat meer installatiewerk, maar is wel de minst foutgevoelige optie voor teams. 