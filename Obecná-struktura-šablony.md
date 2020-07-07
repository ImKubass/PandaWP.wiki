## Obecná struktura šablony (nativní)

 Není třeba definovat všechny tyto adresáře, ale pouze ty, které budou využívány.
 
	wp-content/themes/{theme-name}/
	|--images/
	|--pages/
	|--singles/
	|--taxonomies/
	|--categories/
	|--archives/
	|--panda/
	|--kt/

- images (statické obrázky šablony)
- pages (soubory pro stránky – Templates)
- singles (soubory pro detaily **post_type**)
- taxonomies (soubory pro výpis taxonomy)
- categories (soubory pro výpis kategorií)
- archives (soubory pro zobrazení archivů)
- panda (Hlavní projektová složka v rámci Frameworku PandaWP, viz [Rozložení projektu](#rozložení-projektu))
- kt (Legacy součást WPframeworku)
- index.php
- functions.php (Inicializace PandaWP)
- style.css 
- functions.js 



### Nazývání souborů

Obecně platí, že názvy jednotlivých souborů šablony začínají prefixem, který určuje o jaký typ souboru se jedná.

Např:
- **page**-{*template_name*}.php
- **sidebar**-{*type/location*}.php
- **single**-{*post_type*}.php

&nbsp;