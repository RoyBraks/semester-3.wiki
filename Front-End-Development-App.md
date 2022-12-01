# Front-End Development App

# Wat heb ik gedaan?

Voor de development van de app heb ik gewerkt aan de front-end van de settings en traveloptions page.

# Waarom heb ik dit gedaan?

Voor de app hebben wij een taakverdeling gemaakt wie welke onderdelen van de app maakt. Ik heb gekozen als eerst gekozen voor de settingspage, want in deze pagina kan de gebruiker belangrijke instellingen veranderen die voor sommige gebruikers fijner zijn. Hierna ben ik begonnen met het maken van de traveloptions page. Dit is namelijk een should have user story en daarom is deze handig om toe te voegen in de eerste versie van de app. 

# Hoe heb ik dit gedaan?

Als eerst ben ik begonnen met het namaken van de front-end van de settingspage. Dit is puur alleen de vormgeving. Dit proces heb ik ook gedaan met de traveloptions page. Hierbij heb ik ook nog geen gebruik gemaakt van vue components. 

Nadat de designs waren nagemaakt ben ik begonnen met het maken van usable buttons en dergelijke. 

Hiervoor heb ik twee vue componenten gemaakt:

- Een switch knop waarbij je iets aan of uit kan zetten
- Een dropdown menu waarbij de gebruiker uit verschillende opties kan kiezen

Hierbij een screenshot van beide components

![image](https://user-images.githubusercontent.com/99334263/205062604-a968a503-0a92-4507-a0a0-7510f5bf0489.png)
![image](https://user-images.githubusercontent.com/99334263/205062686-4099dc2d-24ca-4935-a500-02b1b282db34.png)

Deze components worden aangeroepen in de settings page.

Screenshot settingspage (Eerste drie instellingen zijn de switch knop. Onderste twee zijn dropdown menus):

![image](https://user-images.githubusercontent.com/99334263/205070375-40277499-36f0-4d06-a136-8891158e473e.png)

Hierna ben ik begonnen met het maken van de werkende knoppen in de traveloptions page:

![image](https://user-images.githubusercontent.com/99334263/205070912-a1601c3e-27b9-4342-ad3a-c979dc7ec80b.png)

Hierbij heb ik gekeken naar het maken van input secties. De locaties zijn een typ input div. De datum en tijd zijn een date input en time input div. Als er op deze word geklikt kan de gebruiker een datum kiezen met een kalender en de tijd met een soort scroll menu. De knop "zie mogelijkheden" kan er een request worden gestuurd naar API die de alle mogelijke transport opties laat zien. Dit hebben wij nog niet mogelijk gemaakt.

# Wat zijn de resultaten?

We hebben nu een qua front-end werkende settings en traveloptions page. Hierbij moet alleen nog een back-end systeem aan worden toegevoegd. Met de traveloptions page laten wij een begin van een user story zien waarmee de stakeholder verder mee kan werken als hij dat wil.

