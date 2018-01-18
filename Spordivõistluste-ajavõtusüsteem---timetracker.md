PHP põhine back-end realiseeritud kasutades Lumen raamistikku ning front-end kirjutatud AngularJS’s.

Front-end kood kaustas **timetracker_ui** ja back-end kood kaustas **timetracker**.

### Rakenduse käivitamine

* Back-end failidega kaust tuleks paigutada arvutis asukohta ~/.composer/vendor/bin ning seejärel liikuda käsurealt paigutatud kausta.

* Esmalt teha kindlaks, et env.example failis oleks õige andmebaasi config. Muuta ära failis env.example andebaasi config ning rakenduse toimimiseks nimetada fail ümber käsuga `mv env.example .env`

Seejärel käivitada käsurealt

* `php artisan migrate` //andmebaasitabelite loomine
* Uues terminali aknas (olles rakenduse kaustas) käivitada` php -S localhost:8000 -t public` //service’i käivitamine, et oleks võimalik API call’e teha
* Seejärel avada front-endi poolelt index.html fail

### Testandmete loomine käsurealt

* `php artisan db:seed --class=CorridoreSeeder` //genereerib viie osaleja andmed ja finišikoridori sisenemise aja - ui’s ilmub tabelisse võistleja nimi ja stardinumber
* `php artisan db:seed --class=FinishSeeder` //lisab tabelisse finišeerimise aja 

Jäin hätta testandmete loomisega, andmebaasis on deklareeritud, et võistleja stardinumber ja kiibinumber peab olema unikaalne, kuid kui seeder’iga mitu korda fake andmeid tabelisse genereerida, on tõenäosus, et genereeritakse kattuvaid andmeid. Lisaks finišeerimisaja lisamisel, ei lisata igale reale erinevat aega. 

Lisan ka mõned SQL laused, et rakenduse toimimist paremini demonstreerida, failis **testdata.sql**

Veel puudub sekundi murdosa täpsus kellaaja kuvamisel.

Realiseeritud 2. lisafunktsionaalsus - kui tab ei ole aktiivne siis API’st andmeid ei küsita.