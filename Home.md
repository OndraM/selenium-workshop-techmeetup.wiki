## Nastavení lokálního vývojového prostředí

```sh
cd [vaše složka s projekty]
git clone git@github.com:OndraM/selenium-workshop-techmeetup
cd selenium-workshop-techmeetup
git checkout step-0
composer install
```

### Nastartovat Docker
```sh
docker run -p 4444:4444 -p 5900:5900 selenium/standalone-chrome-debug:3.6.0
```

```sh
vncviewer 127.0.0.1:5900 # Linux
open vnc://127.0.0.1:5900 # Mac
# heslo je secret
```

## Nápověda Stewarda
```sh
vendor/bin/steward run --help
```
## Spouštění testů přes Stewarda
```sh
vendor/bin/steward run staging chrome -vvv
```

## První jednoduchý test
https://demo.sylius.com/ 

**Scénář:**
"Na detailu produktu se načtou základní informace"

1. Přejdeme na detail produktu
2. Zboží má očekávaný nadpis
3. Je uvedena očekávaná cena zboží

### `⇒ git checkout step-1` - jednoduchý test (bez Page objektu)
### `⇒ git checkout step-1-fixed` - předchozí test s použitím Page objektu

## Načítání elementů na stránce

```php
$element = $this->findByCss('.foo');
$element = $this->findByXpath('//table/tr/td[2]//a');
$elements = $this->findMultipleByCss('.foo');
```
### Další způsoby
`findByClass`, `findById`, `findByName`, `findByLinkText`, `findByPartialLinkText`, `findByTag`

### Tradiční php-webdriver zápis
```php
$element = $this->wd->findElement(WebDriverBy::cssSelector('.foo'));
```

## Další interakce skrze Page Objecty
### `⇒ git checkout step-2` - použití více Page objektů
### `⇒ git checkout step-2-fixed` - použití více Page objektů (doimplementované)

## Spuštění pouze jednoho testcase
vendor/bin/steward run staging chrome -vvv --pattern ProductDetailTest.php

## Spuštění pouze jedné metody jednoho testcase
vendor/bin/steward run staging chrome -vvv --pattern ProductDetailTest.php --filter testShouldAddProductToCart 

### `⇒ git checkout step-3-fixed`

## Formuláře
```php
$element = $this->findByName('name');
$element->sendKeys('Some text');
$element->clear();
$element->submit();

// <select>
$element = $this->findByName('country');
$select = new WebDriverSelect($element);
$select->selectByVisibleText('Poland');
$select->selectByValue('pl');
$select->selectByIndex(13);

## Spuštění ve Firefoxu

```sh
docker run -p 4444:4444 -p 5900:5900 selenium/standalone-firefox-debug:2.53.1
vendor/bin/steward run staging firefox -vvv
```