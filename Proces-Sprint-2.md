**Aandachtspunten** 

* Views aanpassen, view, helpers etc.
* MouseHelper toevoegen.
* Events afhandelen.
* Stats wijzigen bij event
* Locaties benaderen
* Feedback

**Wijziging structuur code** | 
Tijdens sprint 2 is er meer structuur aangebracht in de code. Deze wijzigingen waren noodzakelijk om de code efficiënter in te zetten en minder te dupliceren. Om dit te realiseren is het oude UML-diagram (v1.0) geüpdatet naar een nieuwe versie (v2.0). De code is opgebouwd aan de hand van views, helper en entities. 

![](https://github.com/JoriamB/project-template/blob/master/Documents/Class_diagram1-002.jpg)

**Toevoegen MouseHelper** | 
Om de events op een correcte manier af te handelen wordt nu gebruik gemaakt van een MouseHelper. Deze is dusdanig opgebouwd dat deze ook in de minigames ingezet kan worden. Bepaalde waarden zijn tot nu toe nog niet relevant, maar zijn toegevoegd voor latere inzet.

**Events afhandelen** | 
Tijdens het afhandelen van de events hadden we het animationFrame als obstakel. Het toevoegen van de waarde bij de huidige waarde ging door tot het event afgelopen was. Dit ging echter 60x i.p.v. 1x. De code is na onderzoek aangepast, hierdoor wordt het event correct afgehandeld.

**Stats wijzigen** | 
De balkjes die de stats toonden waren statisch. Deze worden nu na het detecteren van een bepaald event aangepast.

**Locaties benaderen** | 
De locaties (school, thuis etc.) zijn door middel van assets naar de canvas geschreven. Door deze over de map heen te plaatsen zijn deze 'klikbaar'. Wanneer deze een click-event afvangt zal een nieuwe view geladen worden.

**Feedback doelgroep** |
Over het algemeen was de doelgroep enthousiast over de game. De speelwijze werd direct begrepen. Dit terwijl sommige elementen nog ontbraken aan de game. Die toevoegingen zouden het geheel vormen, het concept bleef aanspreken. Het gevoel van verantwoordelijkheid om zorg te dragen voor de character en op het juiste moment de juiste activiteiten uit te voeren sprak erg aan. De speelbaarheid en het complete spel was belangrijker dan zaken zoals details en het design.

* Nederlandse taal,  optie voor engelse taal. 
* Seizoenen aantonen op map & verschil dag en nacht.
* Meerdere kaarten toevoegen.
* Character selecteren.
* Vissen in de vijver.