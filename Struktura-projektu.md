Aplikace bude rozdělena triviálním MVC, kde:

* servlety odpovídají controllerům (viz Login), jejich úkolem je vytáhnout data z modelu a předat na výstup (html / export do xml)
* jsp šablony odpovídají view, pouze zobrazují data předaná controllerem
* model obsahuje veškerou business logiku - přidávání slov, jejich rozdělování do balíků apod.

Předpokládané rozdělení funkcí v controllerech:
* Login - přihlásí uživatele
* Logout - odhlásí uživatele
* Vote - zpracovává hlasování o jednotlivých slovech
* PackageImport - zpracovává csv soubory a předává je dál ke zpracování
* Statistics - umožňuje zobrazit / exportovat statistiky
* další můžou přibýt podle potřeba podpůrných funkcí

Modelová vrstva:
* není závislá na controlleru ani view
* třídy jsou rozděleny do domén (ty spolu mohou interagovat)
    * word
    * package
    * user
    * type
    * statistics