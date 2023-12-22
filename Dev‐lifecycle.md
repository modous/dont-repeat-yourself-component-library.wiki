Welcome to the dont-repeat-yourself-component-library wiki!


# Analyseren

## Team Canvas
> maandag 20 november 2023 · gezamelijk

Vandaag bespraken we het Team Canvas. Omdat we tijdens sprint 14. dezelfde opdrachtgever hadden besloten we alleen het hoofddoel aan te passen. Voor de rest waren er geen grote veranderingen.

<img width="711" alt="Schermafbeelding 2023-11-20 om 16 53 42" src="https://github.com/Stefan-Espant/dont-repeat-yourself-component-library/assets/89298385/5c4ab945-667c-46ad-a6e7-7cf3a28b40d5">

## Code conventies
> maandag 20 november 2023 · gezamelijk

In tegenstelling tot voorgaande projecten, begonnen we ook met code conventies om onze code zoveel mogelijk op elkaar te laten lijken om een beweging op te gaan. Zo spraken we af hoe we html, css en javascript schrijven. Bijvoorbeeld het gebruik van camelCasing van id's in css en variablen in javascript. 

Deze afspraken hadden we via Discord gemaakt en staan op gesteld in een Markdown bestand in de codebase.

<img width="1433" alt="Schermafbeelding 2023-11-20 om 16 56 08" src="https://github.com/Stefan-Espant/dont-repeat-yourself-component-library/assets/89298385/7373b26d-4f2d-4633-8a71-2eff6bfc3d7f">

## Feedback sprint 14
> woensdag 22 november 2023 · Mokhtar 

Om weer grip te krijgen op het project heeft Mokhtar de opname van sprint 14. nog eens bekeken en genoemde feedback genoteerd.

**Feedback van Michel**

status lijn omlaag trekken  
status tekst duidelijker maken zonder outline  
foto's vierkant  
zoekbalk pas laten werken na zoeken ivm data verkeer  
zoeken op fase/thema  
aparte filters implementeren voor bijv sdg, fase etc  
zoeken/filters moeten uit standaard componenten bestaan die makkelijk vervangen moeten kunnen worden door non designers  

## Github projectboard
> woensdag 22 november 2023 · Mohamed

We hebben het projectboard gekoppeld van strandeiland gekoppeld aan de huidige repository zodat we de oude issues mee konden nemen naar de nieuwe project. Ook heb ik nieuwe issues aangemaakt en mijn naam eraan gekoppeld. Voor de issues waar ik gelijk mee te werk zou gaan heb ik verplaatst naar in progress. Ik heb de atomic design van mijn navigatie bar toegevoegd en gewerkt aan de 17 sustainable life goals die op elke wens zou moeten komen te staan. 

<img width="1351" alt="Schermafbeelding 2023-11-23 om 10 44 04" src="https://github.com/Stefan-Espant/dont-repeat-yourself-component-library/assets/89298385/2a0e1bb2-818e-48a4-872c-b689543461d8">

[Bekijk het projectboard](https://github.com/users/Stefan-Espant/projects/10/views/1)

## Nieuwe indeling wiki
> woensdag 22 november 2023 · Stefan

Om de documentatie goed op orde te houden, hanteren we weer de Developer Life Cycle (DLC) om de scrum methode goed in kaart te brengen. Voor deze indeling zijn twee dingen nieuw op basis van de feedback die is gegeven. 

* Met behulp van de `h1` geven we vanavond nu aan welke cyclus van de `DLC` de activiteit is uitgevoerd. Omdat de DLC meerdere keren is doorlopen laten we dat op deze wijze zien.
* Vanaf nu is bij `ontwerpen` en `bouwen` een kopje te zien genaamd: Tip voor de ontwerper/ontwikkelaar 💡. Hiermee willen we aangeven hoe zij verder met het project kunnen. Zo vertellen we aan de ontwerper dat er bijvoorbeeld van een Figma ontwerp gebruik is gemaakt en voor de ontwikkelaar van de methode `atomic design` is gebruikt om componenten op te delen in kleinere materie.



## Collaborating conventions
> maandag 27 november 2023 · Mohamed

Wij zijn maandag bij elkaar gaan komen zitten om de collaboration conventions bestand aan te maken. Hierin hebben we paar dingen besproken hoe  we verder te werk zouden gaan werken de aankomende week.

<img width="1352" alt="Schermafbeelding 2023-11-27 om 13 19 37" src="https://github.com/Stefan-Espant/dont-repeat-yourself-component-library/assets/89298385/34faddb3-3f2f-481a-a25f-d55b6b52fa8d">



# Ontwerpen
> woensdag 22 november 2023 · Mohamed

## Atomic design component

Na het college over atomic design, was het de bedoeling dat ik mijn component zou opdelen in atoms en molecules. Hiervoor heb ik eerst een schets gemaakt.

Ik moest een breakdown schets maken van mijn navigatie component. Ik heb hem zo getekend dat je de navigatie ziet zonder hamburger menu op een groot scherm maar ook met een hamburger menu op een klein scherm. De bedoeling is dat de hamburger menu verdwijnt nadat je scherm boven de 980 Pixels breed is.

Hieronder kan je mijn Breakdown schets vinden van de NAV-BAR:
![image](https://github.com/modous/dont-repeat-yourself-component-library/assets/34092733/dda6c17b-27c5-436f-9328-33d719f76fa8)

Na een checkpoint te hebben gedaan bleek dat je in mijn schets geen progressive enhancement kon terugzien. Ik heb toen maar een nieuwe schets gemaakt waar dat wel zo is:

![image](https://github.com/modous/dont-repeat-yourself-component-library/assets/34092733/2331a2a9-9c69-4131-a7ac-235a97e566f0)







# Bouwen
> woensdag 22 november 2023 · Mohamed

Ik heb een atomic component gebouwd voor mijn navbar. Ik moest voor progressive enhancement een button toevoegen en met javascript deze werkend krijgen.

Ik gebruik nu een onClick met javascript. Als de onClick true is dan laat hij de navigatie zien en door op de button te klikken veranderd hij van true naar false.

Mijn javascript ziet er nu zo uit voor de button:

```js
<script>
	import NavLogo from '../atoms/navLogo.svelte';
	import Link from '../atoms/navLink.svelte';

	let mobileDropdownActive = true;

	function openMobileMenu() {
		mobileDropdownActive = !mobileDropdownActive;
	}
</script>
```

In mijn html heb ik een button toegevoegd met de onClick. Er zit nu een If functie om mijn navigatie heen zodat hij de navigatie wel en niet toont:

```html
<ul>
            <button class="Menu" on:click={openMobileMenu}>Menu</button>
            {#if mobileDropdownActive}
            <li>
               <div> <a class="nav-link" href="/Berichten">Berichten</a></div>
            </li>
            <li>
               <div> <a class="nav-link" href="/Activiteiten">Activiteiten</a></div>
            </li>
            <li>
                <a class="nav-link" href="/Over Strandeiland">Over Strandeiland</a>
            </li>
            <li>
                <a class="nav-link" href="/Planning">Planning</a>
            </li>
            <li>
                <a class="nav-link" href="/Participatieteam">Participatieteam</a>
            </li>
            <li>
                <a class="nav-link" href="/Personen">Personen</a>
            </li>
            <li>
                <a class="nav-link" href="/Organisaties">Organisaties</a>
            </li>
            <li>
                <a class="nav-link" href="/Wensen">Wensen</a>
            </li>
          {/if}
        </ul>
```

Voor het maken van de X wanneer mijn menu uitklapt op de mobiele versie heb ik gebruik gemaakt van deze link:
https://www.sliderrevolution.com/resources/css-hamburger-menu/

Ik heb gebruik gemaakt van deze link voor de juiste font grootte:
https://www.wix.com/studio/blog/font-size#:~:text=Headings%20%2D%20The%20headings%20should%20be,use%20around%2035px%20for%20headings.



# Integreren

## Live zetten op Vercel

Wij hadden de website eerst live gezet op Vercel maar nadat er een error verscheen over een graph-ql request zijn we overgestapt naar Netlify

## Live zetten op Netlify

Wij hebben de website live kunnen zetten op Netlify:
[Bekijk de site 📶](https://hallostrandeiland-s16.netlify.app/)

# Testen

Ik heb eerst een test gedaan op performance en accessibility door middel van een Lighthouse test.

## Performance

In ligthouse heb ik een performance test gedaan, die kwam positief terug wat ik ook had verwacht.

## Accesibility

Ik heb een ligthouse test gedaan, op Accessibility heb ik een score van 100%. Om verder te kijken of alles werkt op basis van toegankelijkheid doe ik nog een user test.


Ik heb daarna zelf ook de Navigatie Component getest door middel van een User test en een Browser test. Ik heb de Browsers Safari en Chrome gebruikt om te testen beide werkten prima zonder problemen.

![image](https://github.com/modous/dont-repeat-yourself-component-library/assets/34092733/2523e4a0-e611-4701-bc2c-c1daa588a8e0)

Ook is mijn code volledig responsive dit heb ik zelf getest op verschillende beeldbreedtes ik gebruik hiervoor media query's.

## Google Lighthouse test

Resultaten mobiel

<img width="203" alt="Schermafbeelding 2023-11-23 om 10 21 26" src="https://github.com/Stefan-Espant/dont-repeat-yourself-component-library/assets/89298385/1456a254-699a-462a-afc4-d88778e2997d">

Resultaten op Desktop

<img width="198" alt="Schermafbeelding 2023-11-23 om 10 21 44" src="https://github.com/Stefan-Espant/dont-repeat-yourself-component-library/assets/89298385/e4aa1055-5ab1-4922-a90c-a12216766546">


### Toegankelijkheid

De toegankelijkheid gaf op mobiel en desktop een score van 100%. 

### Performance

De performance was veel slechter op zowel mobiel als desktop. Dat lag aan de grote afbeeldingen. 

![Schermafbeelding 2023-11-23 om 20 16 13](https://github.com/Stefan-Espant/dont-repeat-yourself-component-library/assets/89298385/fe9d5580-c391-47ef-8950-1b7c1326f1e4)

## HTML Validatie

Ook had ik naast de Lighthouse test een validatie uitgevoerd of de html acceptabel was. Ik kreeg geen errors.

![Schermafbeelding 2023-11-23 om 20 07 43](https://github.com/Stefan-Espant/dont-repeat-yourself-component-library/assets/89298385/2aa20f53-d8a9-4ba9-9460-48773b2c18f2)

## Progressive enhancement

Ook heb ik ervoor gezorgd dat de navigatiebar op elke device te gebruiken is ook als javascript niet werkt. Die ziet er zo uit:

<img width="1244" alt="image" src="https://github.com/modous/dont-repeat-yourself-component-library/assets/34092733/5dba380b-fb50-405c-86f3-788988f6df3f">

Het menu is uitgeklapt wanneer de javascript het niet doet. Je kan de button dan ook niet dichtklappen.
