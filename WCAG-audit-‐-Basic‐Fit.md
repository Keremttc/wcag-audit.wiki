# Hierbij de score van Basic-Fit!

![image](https://github.com/user-attachments/assets/d7bad6ac-f141-48be-927b-792ebbc42772)


## # 1. Lighthouse test


## **Hierbij een paar positieve uitkomsten**


**"<title>"** Het heeft een titel tag, zo kunnen gebruikers weten waar het over gaat. Een korte beschrijving. 

**"[lang] attribute"** De browser weet welke taal ze moeten verwachten in de tekst van de pagina. Bijvoorbeeld, als er staat lang="en", weet de browser dat de inhoud in het Engels is.


**"Touch targets have sufficient size and spacing"** voldoende grootte en ruimte zodat het gemakkelijk is op knoppen te klikken.

## Hierbij de problemen en de goede uitkomsten 

**"[user-scalable="no"]** is used in the <meta name="viewport"> element or the [maximum-scale] attribute is less than 5" Dit probleem komt voor wanneer het user-scalable="no" attribuut kleiner dan 5 in het <meta name="viewport"> element wordt gebruikt. Dit kan je website negatief beinvloeden omdat de gebruiker problemen kan krijgen als hij/zij wilt inzoomen. Om dit te voorkomen moet je user-scalable="no" weghalen. 


**"Background and foreground colors do not have a sufficient contrast ratio"** Te weinig contrast tussen achtergrond en voorgrond. Dit kan je oplossen met een ander kleur te gebruiken. 

**"[accesskey] values are unique"** acceskey zijn attributen, die kunt toewijzen aan HTML elementen. Als meerdere elementen dezzelfde accesskey hebben kan dat leiden tot verwarring of conflicten. Zorg er dus voor dat ieder uniek is. 

**"Elements with role="dialog" or role="alertdialog"** have accessible names" De dialogen of waarschuwingen op je website hebben geen duidelijke naam of label. Hierdoor kunnen mensen die schermlezers gebruiken niet goed begrijpen waar het over gaat. Dit maakt het moeilijker voor hen om je website goed te gebruiken. Dit kan je voorkomen door goed je dialoogvensters en alertdialogen te labelen.

**"ARIA input fields have accessible names"** betekent dat invoervelden (input fields) die het ARIA-attribuut gebruiken geen duidelijke of beschrijvende naam hebben. Dit kan lastig zijn voor blinden omdat hen niet weten wat er dan staat. Zorg ervoor dat elk invoerveld een duidelijke naam heeft. Zichtbaar labels zijn voor de beste toegankelijkheid en test altijd of alles goed werkt met schermlezers.

**"<object> elements have alternate text"**  <object> elementen op je website bevat geen alternatieve tekst. Terwijl alternatieve teksten belangrijk is voor de toegankelijkheid, omdat de gebruike van schermlezers helpt te begrijpen wat het object is of wat het doet. Door alternatieve tekst en fallback-inhoud toe te voegen, maak je je <object> elementen toegankelijker voor iedereen, inclusief mensen die visueel beperkt zijn. 

**"Skip links are focusable"** Skip links zijn links die gebruikers helpen om snel naar specifieke secties van een pagina te navigeren, wat vooral handig is voor mensen die schermlezers zijn. Zorg dat skiplinks zichtbaar is voor de gebruiker, style met CSS de skiplinks opvallend en test de functionaliteit, controleer of de links werken met toetsenborden en schermlezers.

**"[lang] attributes have a valid value"** Dit geeft aan dat hij niet de juiste taal code bevat. Het lang attribuut geeft aan in welke taal de inhoud van een bepaald element is geschreven, wat belangrijk is voor toegankelijkheid voor de gebruiker. Om dit te voorkomen gebruik je altijd een geldige waarden voor het atribuut. 

## 2. Handmatige tests

Basic-Fit heeft een onduidelijke keyboard tab functie naar mijn mening. Het heeft bijvoorbeeld geen skip link. Het heeft ook geen focus ring. 

Basic-Fit heeft geen toegankelijke screen reader. De functie verteld heel weinig en niet de gehele pagina. Enorm slecht als je blind bent bijvoorbeeld.

De Basic-Fit heeft paar kleine contrast fouten zoals in de footer is er een knop met wit op oranje. 

Basic-Fit heeft geen interactieve elementen. 

Basic-Fit heeft wel duidelijke landmarks.
