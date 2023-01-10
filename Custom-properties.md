# Custom properties
Mijn analysefase en bouwfase voor het gebruik van custom properties waardoor mijn CSS overzichtelijker wordt.

## Analyse
In de styleguide hebben we afgesproken een bepaalde set van kleuren te gebruiken. Om dit op een handige manier te doen zonder elke kleer de hex of rgba code neer te zetten in de css kan ik elke kleur één keer neerzetten in mijn root waardoor ik gebruik kan maken van custom propperties waardoor ik altijd de juiste kleur gebruik. Eerst begon ik met het bekijken van de lijst van kleuren die in de styleguide stonden. 

## Bouwen
De lijst met kleuren die ik gemaakt heb van alle kleuren heb ik omgezet in hex en rgba waardes. Ik heb alle kleuren in mijn root gezet. Zo kan ik makkelijk kleuren van de styleguide gebruiken in mijn css.

Dit zijn mijn custom properties:

Een lijst met alle plain kleuren van de styleguide.
```css
  /* styleguide colors */
  --c-white: #fff;
  --c-red: #E30059;
  --c-yellow: #FFD05F;
  --c-green: #25AE93;
  --c-teal: #46BECD;
  --c-blue: #606eb3;
  --c-magenta: #B9005F;
  --c-brown: #6A4955;
  --c-dirt: #C9B5B2;
  --c-black: #111;
```

Ik heb aangeraden gekregen om mijn custom properties de naam te geven van waar het voor dient, dus dat ik makkelijk achteraf de kleur van bepaalde componenten kan aanpassen. Een lijst met alle kleuren van componenten:


Propertie die geld voor globable gedeeltes van de website:
```css
  --background: #f3f3f3;

  --global-text: #000;
  --link-hover: #E30059;
```

Gebundelde propertie voor desktop en mobile navbar:
```css
  --desktop-navbar: #fff;
  --mobile-navbar: #444444;
```

Een aparte gradient proppertie zodat de header gemakkelijk aangepast kan worden:
```css
  --header-gradient: linear-gradient(332deg, rgba(185, 0, 95, 1) 0%, rgba(227, 0, 89, 1) 100%);
```

Apparte properties voor de accordion buttons:
```css
  --accordion: #606eb3;
  ;
  --accordion-hover: #46BECD;
  --accordion-active: #46BECD;
```

Overige componenten:
```css
  --box-gradient: linear-gradient(to right, #B9005F, #E30059);
  --box-shadow: rgba(50, 50, 93, 0.25) 0px 6px 12px -2px, rgba(0, 0, 0, 0.3) 0px 3px 7px -3px;

  --footer: #444444;
}
```