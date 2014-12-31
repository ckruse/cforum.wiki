Diese Installations-Anleitung basiert auf der folgenden Diskussion: https://github.com/ckruse/cforum/issues/153

Diese Schritte wurden erfolgreich auf einem "Linux Mint Maya"-System getestet. Für andere Linux-Derivate und -Versionen ist diese Anleitung nur eingeschränkt tauglich.

_mustermann_ sollte in den folgenden Anweisungen durch euren Linux-Benutzernamen ersetzt werden.

## cURL
~~~~shell
sudo apt-get install curl
sudo apt-get install git
~~~~

## Ruby
1. Ruby Version Manager (RVM). Die offiziellen Paketquellen verweise auf eine veraltete Version. Die aktuelle RVM lässt sich folgendermaßen installieren:
`sudo \curl -sSL https://get.rvm.io | bash`
2. Um RVM sofort in der Shell-Sitzung nutzen zu können, kann man den Vorschlag des Installations-Assistenten aus dem vorherigen Schritt folgen und folgende Anweisung ausführen:
`source /home/mustermann/.rvm/scripts/rvm`
3. Mit RVM wird dann eine passende Ruby-Version installiert.
`rvm install ruby 2.1.2`
4. Ruby 2.1.2 zum Standard-Ruby ernennen: `rvm use --default ruby-2.1.2`

TL;DR:

```shell
sudo \curl -sSL https://get.rvm.io | bash
source /home/mustermann/.rvm/scripts/rvm
rvm install ruby 2.1.2
rvm use --default ruby-2.1.2
```

## PostgreSQL
Auch hier verweisen die offiziellen Paketquellen auf veraltete Versionen.
Für die nächsten Schritte dient ein [Artikel](https://wiki.postgresql.org/wiki/Apt) aus dem offiziellen PostgreSQL-Wiki als Vorlage

```shell
sudo sh -c 'echo "deb http://apt.postgresql.org/pub/repos/apt/ precise-pgdg main" > /etc/apt/sources.list.d/pgdg.list'
```

Linux Mint Maya basiert auf Ubuntu _precise_. Für andere Derivate oder Versionen muss dieser Codename entsprechend angepasst werden.

```shell
sudo apt-get install wget ca-certificates
wget --quiet -O - https://www.postgresql.org/media/keys/ACCC4CF8.asc | sudo apt-key add -
sudo apt-get update
sudo apt-get upgrade
sudo apt-get install postgresql-9.3 pgadmin3
```

Die folgenden Schritte stammen nicht aus der PostgreSQL-Anleitung, sind aber für das cforum obligatorisch.

```shell
sudo apt-get install postgresql-server-dev-9.3
sudo apt-get install libpq-dev
sudo apt-get install postgresql-contrib-9.3
```

## Datenbank

Das cforum benötigt während der Installation einen Datenbank-Superuser.

```shell
sudo -u postgres createuser -s mustermann
```

Die Datei `config/database.yml` muss dementsprechend angepasst werden. Das heißt, dass _ckruse_ durch _mustermann_ ersetzt werden muss.

## git
Es muss ein Arbeitsverzeichnis angelegt, etwa `mustermann/cforum`, und git vorbereitet werden.
~~~~shell
mkdir cforum
cd cforum
git init
~~~~

## cforum

```shell
gem install bundler
git clone https://github.com/ckruse/cforum.git
cd cforum #aktueller Pfad ist jetzt mustermann/cforum/cforum
bundle install
rake db:create
rake db:migrate
rails s
```

Anschließend läuft das Forum unter: http://127.0.0.1:3000/