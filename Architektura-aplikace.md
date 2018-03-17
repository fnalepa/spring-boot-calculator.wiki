# Frontend
## calculator.html
Statická stránka obsahující formulář pro vyplnění vstupních parametrů úvěru a zobrazující údaje na základně vstupních dat.
Na stránce jsou použity knihovny Bootstrap a jQuery.
Po změně vstupních parametrů úvěru je proveden AJAX požadavek na CalculatorController pro získání vypočítaných údajů o úvěru.

## calculator_scripts.js
Skript pro obsluhu formuláře a pro komunikaci s CalculatorController.

# Backend
## CalculatorController
Přijme vstupní parametry z formuláře v calculator.html a použije LoanCalculator pro získání vypočítaných údajů o úvěru (LoanInfoData).
Vstupní parametry jsou reprezentovány pomocí instance třídy LoanInputData.

## LoanCalculator
Rozhraní pro vypočítání údajů o úvěru na základě vstupních parametrů LoanInputData.

## LoanCalculatorImpl
Implementace LoanCalculator využívající LoanPropertiesRuleRepository pro získání vhodného objektu LoanPropertiesRule na základě vstupních parametrů. Z LoanPropertiesRule pak vypočítají informace o úvěru (LoanInfoData).

## Models
### LoanPropertiesRule
Entita obsahující údaje nutné pro výpočet údajů o úvěru. Instance entity jsou uloženy v in-memory databázi. Soubor data.sql obsahuje příkaz pro počáteční naplnění databáze.

### LoanInputData
Vstupní data pro výpočet úvěru. Obsahuje částku k půjčení, délku splácení a informaci, jestli je požadováno pojištění.

### LoanInfoData
Vypočítaná data úvěru. Obsahuje měsíční splátku, výši úroku, RPSN, měsíční pojištění a celkovou částku, která se během úvěru zaplatí.
