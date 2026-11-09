# Foutscenario
 - Ik verzend een leeg formulier. Ik zie de volgende logs:
 - in docker: <img width="1905" height="1023" alt="image" src="https://github.com/user-attachments/assets/4fdf8e8b-f936-41fc-a8f1-504098689819" />
 Het relevante deel hier is vooral <img width="810" height="56" alt="image" src="https://github.com/user-attachments/assets/2c0efdda-8f05-4361-a94d-a77af09c3365" />
 - in VS Code: <img width="920" height="348" alt="image" src="https://github.com/user-attachments/assets/869e4d6d-0bd0-4da6-806d-be3f08732070" />
 Hier is het relevante deel vooral <img width="387" height="34" alt="image" src="https://github.com/user-attachments/assets/ebd4f643-40e5-4fa3-a4f6-cc04dfb4a759" />
 - Hieruit kan ik afleiden dat 'title' een required veld is. Ik heb niets ingevuld in het hele formulier, maar de controle stopt al wanneer de titel niet is ingevuld. 

 ## Klacht
 K-001 - Leeg formulier geeft technische foutmelding 
 https://github.com/MartheVerelstUCLL/it-landscape-project/issues/1#issue-6261288591

 ## Alertregel
 Een melding als 'Titel is een verplicht veld' zou nuttig zijn voor de gebruiker om te weten wat die fout deed.

 # Endpoints
 ## /health
 <img width="437" height="139" alt="image" src="https://github.com/user-attachments/assets/4e956214-3a3a-499e-9a30-8511d3a8ae37" />
 - Health toont een JSON waarin staat dat de status van de app ok is. De app is dus operationeel en draait op mijn computer. 
 - Dit endpoint controleert dus puur of de app bereikbaar is.
 - Het controleert geen enkele andere functionaliteit, bijvoorbeeld of de connectie met de database in orde is, of users kunnen inloggen. 
 - Dit is belangrijk voor support omdat het een eerste controle is die aangeeft dat de app bereikbaar is. Hiermee kan je de monitoring automatiseren zodat het systeem een melding geeft als de status niet ok is, eventueel automatisch de container te stoppen en opnieuw te starten en als er een melding binnenkomt dat er een probleem is met de app, kan dit de eerste check zijn om zeker te weten dat de server zelf niet gecrasht is.