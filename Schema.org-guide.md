# Schema.org průvodce

## Třída SchemaGenerator
Třída "SchemaGenerator" se stará o plnění dat a následně k renderovaní dat do stránky


## Vykreslení dat
V souboru _footer.php_ před tím než končí tag `</body>` za funkcí `wp_footer();` zavolat metodu  `SchemaGenerator::render()`. Než se kód dostane k této metodě, tak do té doby třída **SchemaGenerator** sbírá data a poté je překonvertuje a vykreslí.

```
<?php
use Components\SchemaGenerator\SchemaGenerator; 
wp_footer();
SchemaGenerator::render();
?>
</body>
</html>
```


## Společný základ 
Každá stránka má informace o webu. Stačí mít v souboru _header.php_ zavolanou metodu `SchemaGenerator::addSite()`

```
{
	"@context": "http://schema.org",
	"@type": "WebSite",
	"name": "nazevmojistranky",
	"url": "http://mojeurlwebu",
	"description": "Popis webu"
}
```
### Atributy

* **name** -        get_bloginfo("name")
* **description** - get_bloginfo("description")
* **url** -         get_home_url()


## Úvodní stránka
Použít metodu `SchemaGenerator::addOrganization()` před Footerem
```
SchemaGenerator::addOrganization();

get_template_part(COMPONENTS_PATH . "Footer/Footer");
```

## Blog/Archív článků
Přidat za Header metodu: `SchemaGenerator::addArchive(Post::KEY)`

Články je potřeba přidat do ItemList. Do modelu Postu, přidat metodu:
```
public function addItemToSchema()
{
	SchemaGenerator::addItem([
		"@type" => "ListItem",
		"url" => $this->permaLink(),
		"name" => $this->title(),
	]);
}
```

Poté už jen metodu zavolat, aby se přidala do SchemaGenetator::$items

```
$Post = PostFactory::create();
$Post->addItemToSchema();
```

## Detail článků

## Stránka s kontakty
Použít metodu `SchemaGenerator::addOrganization()` před Footerem.

Pokud existují kontaktní osoby(zaměstnanci), je potřeba přidat seznam zaměstnanců do Objektu Organizace v datech. Do metody `addOrganization()` implementovat přidání osob. [Jak naplnit osobama?](#přidání-osoby-do-pole-person)

```
if (is_page_template("pages/page-contact.php")) {
	if (Util::arrayIssetAndNotEmpty(self::$persons)) {
		foreach (self::$persons as $person) {
			$values["employees"][] = $person;
		}
	}
}
```

### Přidání osoby do pole $person
Při výpisu osob/zaměstnanců mít u procházené položky metodu napřidání do `SchemaGenerator::$persons`
```
public function tryAddPersonJsonLdData()
{
	SchemaGenerator::addPerson([
		"@type" => "Person",
		"name" => $this->getTitle(),
		"jobTitle" => $this->getParamJob(),
		"email" => $this->getParamEmail(),
		"telephone" => $this->getParamPhone(),
	]);
}
```

Poté už jen metodu při výpisu zavolat. Např. _employee.php_
```
$Employee = EmployeeFactory::create();
$Employee->tryAddPersonJsonLdData();
```


## addOrganization()
Data se plní z Nastavení šablony z fieldsetu **Kontaktní údaje pro vyhledávače**

![Nastaveni sablony](https://i.imgur.com/PyWMzq9.png)

**Na stránkách:**
* [Úvodní stránka](#úvodní-stránka)
* [Stránka s kontakty](#stránka-s-kontakty)

```
{
	"@context": "http://schema.org",
	"@type": "Organization",
	"logo": "OrganizationLogo.png",
	"name": "Moje Firma s.r.o",
	"description": "Firma zabývající se tím a tím a proto jsme tak dobrý",
	"email": "mojefirma@bt.cz",
	"url": "http://localhost/brilotheme",
	"telephone": "78946123",
	"taxID": "CZ55890955",
	"sameAs": 	[
	"https://www.facebook.com/ - social network profile (Facebook)",
	"https://twitter.com/ - social network profile (Twitter)",
	"https://www.instagram.com/ - social network profile (Instagram)"
	],
	"address": 	{
		"@type": "PostalAddress",
		"streetAddress": "Horákova 18",
		"postalCode": "39402",
		"addressLocality": "Praha 3",
		"addressCountry": 		{
			"@type": "Country",
			"name": "CZ"
		}
	}
}
```






