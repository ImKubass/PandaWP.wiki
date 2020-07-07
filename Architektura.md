## Architektura

### Model
Objekt slouží pro přípravu dat. Model data stahuje z DB, připravuje do potřebných struktur a pomocí připravených funkcí je vrací. Velmi často využívá definované data z Configu.

### Config
Zde jsou definované formuláře, různé statické prvky, názvy tabulek nebo sloupců (v případě využití vlastní tabulkové struktury) a řada potřebných constant.
### Factory
Objekt sloužící k přípravě vytvoření objektu.
### Presenter

> Měl by být nahrazen Controlerem, který bude používat šablonovací systém (Twig) 

Když už se Model a Config postarají o přípravu dat, presenter je bude všechny vracet a zobrazovat na frontendu vašeho webového projektu.

### Komponenta
Mystická bytost nebývalích rozměrů a tvarů.

Logická část, která obsahuje veškeré potřebné části architektury(Model, Config), které s komponentou přímo souvísí. Název souborů odpovídá názvu složky(komponenty).

	Post/
	|-- Term/
		|-- Category.php
		|-- CategoryConfig.php
		|-- CategoryFactory.php
		|-- CategoryModel.php
	|-- templates/
		|-- Post.php
		|-- asidePost.php
		|-- gridPost.php
	|-- Post.php
	|-- PostConfig.php
	|-- PostModel.php
	|-- PostFactory.php
	|-- PostHook.php

&nbsp;