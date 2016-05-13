##Dokumentácia Projektu
- [Databáza](https://github.com/snurkabill/PB138_projekt/wiki/Dokumentace#datab%C3%A1za)
- [Základná štruktura projektu](https://github.com/snurkabill/PB138_projekt/wiki/Dokumentace#z%C3%A1kladn%C3%A1-%C5%A1truktura-projektu)
- [Prihlasovanie a Autentizácia](https://github.com/snurkabill/PB138_projekt/wiki/Dokumentace#prihlasovanie-a-autentiz%C3%A1cia)
- [Odpovedanie](https://github.com/snurkabill/PB138_projekt/wiki/Dokumentace#odpovedanie)
- [Šum] (https://github.com/snurkabill/PB138_projekt/wiki/Dokumentace#%C5%A0um)
- [Statistiky] (https://github.com/snurkabill/PB138_projekt/wiki/Dokumentace#statistiky)


###Databáza

Popis inštalácie a inicializácie je [TU](https://github.com/snurkabill/PB138_projekt/wiki/MongoDB-init)

### Základná štruktura projektu

Popis základnej štruktúry projektu je k nájdeniu [TU](https://github.com/snurkabill/PB138_projekt/wiki/Struktura-projektu)


###Prihlasovanie a Autentizácia

Aby uživateľ mohol označkovávať slová, je potrebné, aby bol prihlásený. Každý uživateľ  musí mať svoje konto, a teda sa na začiatku registrovať. Pre registráciu je potrebné len uživateľské meno a heslo, ktoré je ukladané vo forme hashu, pre vyššiu bezpečnosť. Na hashovanie je použitá knižnica [jbcrypt](http://www.mindrot.org/projects/jBCrypt/). 

###Odpovedanie

Odpovedanie je urobené tak, aby bolo jednoduché, a zároveň pohodlne použité aj na mobilných zariadeniach. Dôlzité informácie sú sústredené na stred obrazovky. Možnosť odpovedania je sústredená na okraj, zelená znamená “áno”, červená “nie”.

 Slová su generované postupne, z dopredu daného balíčka slov, a odpoveď živateľa je zaznamenávaná na následné ďaľšie spracovanie. Odpovedanie je možné kedykoľvek prerušiť, náslené otvorenie balíčku bude pokračovať na prerušenom mieste.  Uživateľ môže značkovať len balíčky jemu dostupné, ich zoznam vidí po prihlásení v sekcii “Mark Words”.

Ostatné dôležité informácie, ako aj navigáciu v aplikácii, obdrží uživateľ po prihlásení.


###Šum

Každý balíček je pri vytvorení obohatený o pevný počet dopredu známych, nesprávnych slov, označovaných šum. Šum medzi slovami nám poskytuje informácie o dôveryhodnosti, prípadne sústredení uživateľa pri značkovaní slov. Šum je taktiež schopný detekovať uživateľov cielene narúšajúcich aplikáciu, napríklad neustálym konštantným označovaním slov “áno”.

###Statistiky

Během anotace dat uživateli je potřeba ukládat různé statistiky, ze kterých mohou být později data skutečně anotována. Statistiky mohou být ruzné a nemusejí se týkat pouze jednotlvých dat, ale i uživatelů a balíků dat.	
 - Pro každý datový záznam je počítán poměr ANO/NE a průměrná délka rozhodování uživatele.
 - Pro každý balík dat je počítán poměr ANO/NE a průměrná délka rozhodování uživatele
 - Pro každého uživatele je pčítán poměr ANO/NE, průměrná délka rozhodování, průměrná délka rozhodování nad zašuměnými daty a navic [confusion matrix] (https://en.wikipedia.org/wiki/Confusion_matrix), ze které je počítáno:
    - overall acuracy
    - average accuracy
    - mean classification accuracy
    - random agreement probability
    - cohen's kappa coefficient
 - statistiky jsou exportovány pomocí knihovny XStream do xml formátu a mohou být uloženy do soboru, popřípadě vytisknuty na obrazovku. 

