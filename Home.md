# Welkom op de CucumberTestlab wiki!

![Cucumber](https://cucumber.io/images/cucumber-logo.svg)

***

#### In dit testlab gaan wij als team de mogelijkheden van een tool als cucumber uitzoeken.

Het doel is:
* In aanraking komen met nieuwe test tooling
* Je __CV__ uitbreiden met nieuwe skills als __Cucumber Selenium__ en __git / github__
* Een beter begrip van BDD ontwikkeling krijgen. 
Testen doen we niet meer als laatst in het software ontwikkel proces, het is een __First class citizen__ in het ontwikkel proces.
* __Features__ leren schrijven
* __Cucumber__ leren opzetten 
* Achterliggende code leren schrijven in __Java__ en __Selenium Webdriver__.

#### Acheraf kunnen wij stukken als dit begrijpen, opzetten en schrijven.

Voorbeeld van een cucumber feature.
```cucumber
Feature: New feature

Scenario: The list should be sorted on alphabet
Given that a customer visits the team page while logged in as himself
When the customer wants to assign a new team member to his team called "Steven"
Then the customer should see a list sorted by first name
And "Steven" should be selected as a new team member
```
> bijbehorende java code komt nog