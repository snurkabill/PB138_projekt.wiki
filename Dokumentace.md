Statistiky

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