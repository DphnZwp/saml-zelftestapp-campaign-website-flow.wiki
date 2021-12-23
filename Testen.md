**De website moet responsive zijn. Dat betekend dat de website er goed uit moet zien op schermen van verschillende groottes. Ook moet ik controleren als de website 100% accessibility heeft of niet.**

## Browsers
Ik heb de website op Iphone 6 safari getest.

### De talen selectie ziet er niet uit zoals verwacht

<img src="https://user-images.githubusercontent.com/69635977/147293146-95b9b79e-0d6c-40aa-b4b8-bbbc488e1c46.PNG" width="300"/>

### De opties van de selectie zien er ook anders uit
Ik vind deze opties er wel mooi uitzien.

<img src="https://user-images.githubusercontent.com/69635977/147293301-db75c50b-85e2-4643-854f-6417a42fd951.PNG" width="300"/>

### Het nummer wordt zwart op de contactpagina
Het nummer wordt zwart, omdat je kan bellen. Het nadeel van deze kleur is dat het een slechte contrast heeft op deze blauwe achtergrond. Dat is dus niet de bedoeling. Ik heb liever een andere lichte kleur hiervoor zoals licht blauw.

<img src="https://user-images.githubusercontent.com/69635977/147293353-5d91d3f2-cc9e-4432-b710-952a9891da0d.PNG" width="300"/>

### Tekst inputs op mobiel
De tekst inputs zien er kleiner uit op mobiel. Dit had ik niet verwacht, omdat de mobiele versie op desktop er normaal uitziet. Dus ik moet er de volgende keer beter opletten hoe groot een mobiel is vergeleken met een desktop.

<img src="https://user-images.githubusercontent.com/69635977/147293362-556d463f-412f-483e-b086-5dfed119a0e6.PNG" width="300"/>

## Accessibility
![Schermafbeelding 2021-12-22 211737](https://user-images.githubusercontent.com/69635977/147295544-bef143f8-51d1-4770-b857-c5a1248e8f4c.png)

Dit is de enigste foutmelding bij accessibility bij Lighthouse: Lijsten bevatten niet alleen ``````<li>``````-elementen en scriptondersteunende elementen (<script> en <template>). Dit was moeilijk voor mij om op te lossen, omdat er een hr (verticale lijn) en een select in de navigatie zit. Wanneer ik een li van de ``````<select>`````` en ``````<hr>`````` maak veranderen ze van plek. Ik had jammer genoeg niet genoeg tijd om dit probleem op te lossen.
