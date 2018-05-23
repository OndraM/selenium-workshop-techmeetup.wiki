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
