# Mappenstructuur
Ik ben de bouwfase begonnen met het maken van een goede mappenstructuur. Hieronder valt een apart mapje voor de styling, scripts en assets.
Het assets mapje is ook weer verdeeld voor de verschillende soorten assets zoals logo, font, studio, icons en cases.

|<img src="https://user-images.githubusercontent.com/43402897/212358205-7f7e2c15-e433-4ef4-804b-3c76ba5cf184.png" width=200>|<img src="https://user-images.githubusercontent.com/43402897/212358118-e42267c6-74da-4d25-9a54-75f522c28f87.png" width=200>|
|:--:|:--:|
|*Project folder*|*Assets folder*|

# Content
Ik ben begonnen met het maken van alle elementen en heb alle content in de code gezet zonder styling toe te passen.

|<img src="https://user-images.githubusercontent.com/43402897/212189119-1f6f0fe0-9686-4f77-b71c-517711761f7a.png" width=200>|
|:--:|
|*Content zonder styling*|


## Setting up css
Vervolgens ben ik bezig geweest met het aanmaken van variabelen voor css values die ik vaak gebruik. 
Ook voeg ik hier de reset classes, fonts en general css toe.

|<img src="https://user-images.githubusercontent.com/43402897/212189246-5c1047cb-e2dd-4d62-aded-baef969c49ae.png" width=400>|<img src="https://user-images.githubusercontent.com/43402897/212189279-96af0016-d82e-42c3-bf27-30a648496998.png" width=400>|
|:--:|:--:|
|*Root Variables*|*Reset classes*|

|<img src="https://user-images.githubusercontent.com/43402897/212189327-3aaf053b-0b5d-49a9-abd8-114e2bbb3280.png" width=400>|<img src="https://user-images.githubusercontent.com/43402897/212189380-1a634a1f-59d1-4746-90b1-9128160726db.png" width=400>|
|:--:|:--:|
|*Font imports*|*General CSS*|

## After reset
Na deze CSS toegevoegd te hebben zag de website er als volgt uit.

|<img src="https://user-images.githubusercontent.com/43402897/212189882-6b22ba59-0106-465b-8c95-96bc1241a44a.png" width=200>|
|:--:|
|*Content styling na reset classes*|

# Mobile V1
Ik ben begonnen met het bouwen van de website volgens het mobile first principe. Daar is uiteindelijk de volgende layout uitgekomen:

|<img src="https://user-images.githubusercontent.com/43402897/213938371-d8c670a5-d1b4-4ccb-818d-02e97991929e.png" width=400>|<img src="https://user-images.githubusercontent.com/43402897/213938373-9d366507-4080-4464-8d00-f4b6b2e0861c.png" width=400>|
|:--:|:--:|
|*Hero & Quote*|*Steps*|

|<img src="https://user-images.githubusercontent.com/43402897/213938377-8b5c3a86-62d0-4999-8b95-249990fbc63f.png" width=400>|<img src="https://user-images.githubusercontent.com/43402897/213938380-09825cab-97b7-4b92-a136-f84a4b81aca4.png" width=400>|
|:--:|:--:|
|*Cases, Contact & Related*|*Navigation, Tagline & Credentials*|

# Desktop V1
Na het maken van de mobile versie ben ik begonnen met het maken van de verschillende media queries. Ik ben begonnen met de kleinste media query zodra de website er niet meer mooi uitzag. Elk volgende media query is op dezelfde manier ontstaan. Hiervan is de volgende layout het resultaat:

|<img src="https://user-images.githubusercontent.com/43402897/213938908-49b8cc11-6e24-465a-9943-6aa2bf0d6a47.png" width=400>|<img src="https://user-images.githubusercontent.com/43402897/213938912-6ee8cb83-0c4c-464e-9cde-1737809cedae.png" width=400>|
|:--:|:--:|
|*Hero*|*Quote*|

|<img src="https://user-images.githubusercontent.com/43402897/213938915-54e8e862-c016-44ac-bb07-7f28eebaa077.png" width=400>|<img src="https://user-images.githubusercontent.com/43402897/213938921-d69940e8-14b5-4687-8297-e0531bb79f7f.png" width=400>|
|:--:|:--:|
|*Steps*|*Cases*|

|<img src="https://user-images.githubusercontent.com/43402897/213938924-4fb21c28-46ca-46dd-8f8a-9c4b8aa97ce5.png" width=400>|<img src="https://user-images.githubusercontent.com/43402897/213938928-5eb233ab-77bb-469c-ac1a-ae92eeaad184.png" width=400>|
|:--:|:--:|
|*Contact & Related*|*Navigation footer, Tagline & Credentials*|

# Animaties
Na het toevoegen van alle media queries ben ik bezig geweest met het toevoegen van animaties om de website iets dynamischer te maken. Ik heb hierbij gebruik gemaakt van de gsap library. Alle animaties worden door middel van scrollen op de website geactiveerd. Dit doe ik met de scrolltrigger plugin binnen gsap.

![website](https://user-images.githubusercontent.com/43402897/213940084-2f2fd626-efd3-4f04-a9d3-0a92c6a72a18.gif)


