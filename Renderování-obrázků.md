## Potřebné pluginy
* [Auto Cloudinary](https://cs.wordpress.org/plugins/auto-cloudinary/) - na localhostu nefunguje, stačí deaktivovat a použít až na produkci
* [Fly Dynamic Image Resizer](https://cs.wordpress.org/plugins/fly-dynamic-image-resizer/)

## Získaní potřebého rozměru obrázku
Použít funkci třídy `Utils/Image`

`getCloudImage(IdObrázku, šířka, výška)`

`getCloudImage($this->getThumbailId, 640, 480)`

Vrátí url daného obrázku v daném rozměru

## ImageCreator
`Helpers/ImageCreator`
Pomocí této třídy, stačí naplnit parametrama a o renderování img tagu se postará sama.
* Source tag
* Srcset atribut
* NoScript tag
* title atribut
* alt atribut
* třída
* draggable atribut (true/false)
* aria-hidden (true/false)

## Model
Uvedu jen příklad funkce, kterou si můžeš pak už upravit podle potřeby.

```

    public function getThumnailBySize($width, $height = null)
    {
        return Image::getCloudImage($this->getThumbnailId(), $width, $height);
    }


    public function renderThumbnail()
    {
        $Image = new ImageCreator($this->getThumbnailId());

        $Image->setSrc($this->getThumnailBySize(150, 150));
        $Image->addToSrcset($this->getThumnailBySize(300, 300), "2x");
        $Image->addSource($this->getThumnailBySize(1920), "(min-width: 600px)");
        $Image->setAriaHidden(true);

        return $Image->render();
    }
```

## Vykreslení
Následné vykreslení je už pouze vy echovat v dané místo v HTML funkci `renderThumbail()`
```
<div class="employee-img">
    <?= $Employee->renderThumbnail(); ?>
</div>
```

Výsledek:
```
<div class="employee-img">
    <picture>
        <source
            srcset=""
            data-srcset="uploads/fly-images/15/fezbot2000-MA7VYLQ_9ao-unsplash-scaled-1920x0-c.jpg"
            media="(min-width: 600px)"
        />
        <img
            src=""
            data-src="uploads/fly-images/15/fezbot2000-MA7VYLQ_9ao-unsplash-scaled-150x150-c.jpg"
            srcset=""
            data-srcset="
                         uploads/fly-images/15/fezbot2000-MA7VYLQ_9ao-unsplash-scaled-150x150-c.jpg 1x,
                         uploads/fly-images/15/fezbot2000-MA7VYLQ_9ao-unsplash-scaled-300x300-c.jpg 2x
                         "
            draggable="false"
            aria-hidden="true"
            alt="fezbot2000-MA7VYLQ_9ao-unsplash"
        />
        <noscript>
          <img src="uploads/fly-images/15/fezbot2000-MA7VYLQ_9ao-unsplash-scaled-150x150-c.jpg" alt="fezbot2000-MA7VYLQ_9ao-unsplash" />
        </noscript>
    </picture>
</div>
```