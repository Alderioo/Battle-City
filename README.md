# Tank Industry- spēles apraksts

## Spēles apraksts un mērķis
**Tank Industry** no Richard Dzirvinskis, tiek balstīta uz pazīstamo spēli
 [ Battle City ] (https://www.battlecityplay.com/history/) ir 2d spēle, kurā spēlētājs vada tanku un aizstāv savu bāzi pret pretinieku tankiem. Spēles mērķis ir iznicināt visus pretiniekus, nepieļaujot tiem sagraut bāzi un iznicināt sevi. Spēles žanrs ar arkādes spēle. Spēlē nebūs daudz līmeņu, būs 4 parastie līmeņi un piektajā būs boss fight. Spēles sarežģītums būs atkarīgs no kurā līmenī tu esi.

 ## Mērķis, noteikumi un spēles cikls
Spēlētājs cenšās aizsargāt savu bāzi noradītajā laikā un par katru nošauto pretinieku, dabū kādu punktu skaitu. Var katru līmeni pārspēlēt bezgalīgi daudz, mēģinot palielināt savu rekordas punktu skaitu. 
Pēc uzvaras boss fight'ā, spēle beigisies, bet tomēr var pārspēlēt jau pabeigtus līmeņus, par arī boss fight'u. Ja neizdevās uzvarēt, paradīsies loga ar tekstu **"Game Over"** un ar pogu **"Try Again"**. 
Viena spēļa soli
1) Start
2) Logs ar mapi, vienā stūri aizsargātā bāze ar spēlētājas tanku un otrajā stūri radīsies pēc brīžiem pretinieka tanki. 
3) Noradītajā laika neļaut nošaut sevi un neļaut iznicināt bāzi. Spēlētājam būs 3 dzīves.
4) Peč laika beigšanas, paradīsies teksts **"Wictory"** ar datiem, cik un kādus tankus tu nošāvi un cik punktus tu dabūji. Arī būs divs pogas **"Play Again"** un **"Next level"**.

## Vadība

| Darbība | Taustiņš | Rezultāts |
| --- | --- | --- |
| Kustība uz priekšu | W | Tanks kustās uz priekšu uz vienu vienību |
| Kustība pa labi | D | Tanks kustās pa labi uz vienu vienību |
| Kustība pa kreisi | A | Tanks kustās pa kreisi uz vienu vienību |
| Kustība atpakaļ | S | Tanks kustās atpakaļ uz vienu vienību |
| Šaut | Backspace | Tanks taisa šāvienu uz virzienu uz kurieni skatās tanks |

## Spēles objekti un mehānikas
| Objekts | Uzdevums | Mijiedarbība |
| --- | --- | --- |
| Spēlētājs | Nošaut pretiniekus un aizsargāt bāzi | Iznicināt pretiniekus un var bojāt sienas mapē |
| Pretinieks | Nojaukt bāzi un nošaut spēlētāju | Taisa šavienus
| Siena | Aizsargāt bāzi | Neļaut pretiniekam pārvietoties tā kā viņš grib

### Mehānika
1) 1 līmeņa tanka iznicināšana dod 100 punktus
2) 2 līmeņa tanka iznicināšana dod 200 punktus
3) 3 līmeņa tanka iznicināšana dod 300 punktus
4) Ir 3 dzīves spēlētājam
5) Kustība pa x un y

### Sadursmes situācija
Bāze tiek inzicināta, tad isBaseDestyoyed (boolean) is true, Spēle beidzas.

## Spēles ekrāna makets
Foto makēts 
![spēles foto](foto.png)

## Īss tehniskais plāns C++
1) playerx, playery - glābj spēlētāja tanka novietošanas koordinātes
2) score - spēlētāja iegūtie punkti
3) lives - glābj cik palika dzīves
4) isBaseDestroyed - vai spēlētāja bāze ir iznicināta

### Lodes sadursmes loģika
Ja lode ir aktīva: 
    pārbaudīt nākamo pozīciju(bulletx, bullety)
    Ja šajā vietā ir siena:
        noņemt vienu vienības sienu un diaktivizēt lodi
    Citādi ja šajā vietā ir pretinieks:
        iznicināt pretinieku, pieskaitit punktus, deaktivizēt lodi

## Minimālā spēlējamā versija un darba plāns
### MVP funkcijas
1) spēlētāja tanka kustības 4 virzienos(playerx, playery)
2) Šaušna un lodes sadursmes ar sienām un pretiniekiem
3) Vismaz viena pretinieka tanka kustība un šaušana
4) Dzīvību, punktu un bāzes uzksaite
5) spēles beigas un restarts

### Posmi 
1) Karte un tanka pārvietošnas bez iziešanas ārpus robežām
2) Lodes lidojums , sienu sagraušana un bāzes bojājumi
3) Pretinieka tanks paradās vēl un vēl

### Ko var pievienot
1) Bonusi(šaušanas gar sienam un atrums)
2) Vairaki līmeņi un pretinieku tipi

## Pārbaudes plāns
| Tests | Sākuma stāvoklis | Spēlētāja darbība | Rezultāts |
| --- | --- | --- | --- |
| Vadība | Spēlētāja tanks atrodas laukuma centrā | Nospiest taustiņu W | playery palielinās par vienu vienību, tanks skatās uz augšu |
| Objektu mijiedarbība | Tanks skatās pret pretinieku | Nospiest Space | lode izlidos un lido tiešu pretinieku virzienā un pēc saskaršanas ar viņu, score += x, pretinieks pazūd |
| Spēles beigšana | Pretinieka lode lido tieši spēlētāja bāzes virzienā (isBaseDestroyed = false) | Spēlētāja tanks nepaspēja nobloķiet lodi | Pretinieka lode saskarās ar bāz(isBaseDestroyed = true) spēle beidzās |

## Avoti

1) Battle City Wikipedia - https://en.wikipedia.org/wiki/Battle_City
2) Battle City Online - https://battlecityonline.com/ru/
3) ReadMe atrašanas vieta - https://github.com/Alderioo/Battle-City
