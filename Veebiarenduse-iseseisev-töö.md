# Minu veebipood on leitav aadressil: http://earistt.xyz.klient.veebimajutus.ee/et/


## Saidil on HTTPS ja kasutakse muid turvalisuse norme (nt admin kataloogile on ligipääs keelatud).
Kuna kasutan veebimajutust, siis läbi selle pakutakse tasuta Let's Enncrypt SSL sertifikaati, mille saab läbi veebimajutuse kodulehe tellida. Turvalisuse koha pealt on ära muudetud admin kausta nimi ning peale installimist on ära kustutatud install ja docs kaust ning README.md fail. Vajaliku info/juhendi leidsin siit: http://doc.prestashop.com/m/mobile.action?exitMobile=true#page/20840671

## Saidil on näidissisu piisavas mahus, et paistab korralik leht ja ei ole liigseid komponente, mida ei kasutata.
Sisu muutmiseks on kasutatud Prestashopi erinevaid mooduleid ja standartseid seadistusi. Põhiliselt uute toodete lisamine (Catalog- Products), kategooriate muutmine (Catalog- Categories) ja CMS lehtede muutmine (Preferences- CMS). Põhiline info on saadud aadressilt http://doc.prestashop.com/display/PS16/Understanding+the+Preferences , lisaks on kasutatud YouTube videote ja foorumite abi.

## Saidil on kasutusel oma Post Type nt sündmus/arvustus/vms või nt postitusele lugemise aeg nagu Medium keskkonnas. E-poe puhul on tootel eriväli nt kaunisus (1-10) vms.
Hinnangute andmiseks on Prestashopil olemas eraldi moodul (Modules and Services) Product Comments. Selleks tuleb tasuta moodul alla laadida ja konfigureerida oma soovi järgi. Hinnangu/kommentaaride ala kuvatakse tootepildi kõrval.

## Saidil saab lisada kommentaare postitustele või e-poe puhul toodetele, soovitavalt DISQUS.
Kommentaaride lisamine tuleb kaasa eelnevalt mainitud mooduliga Product Comments. [Pilt](http://www.tlu.ee/~earist/veebiarendus/rating.png).

## Saidil on kontaktivorm, soovitatavalt reCAPTCHA‘ga.
Kuna reCAPTCHA lisamiseks pakub Prestashop vaid tasulisi mooduleid Prestashop Addons Marketplace keskkonnas üsna kalli hinnaga, siis neid ma tellima ei hakanud ning moodulite seas ei olnud ka teist alternatiivi. Selle asemel leidsin SlideCaptcha, allalaadimislink aadressil https://catalogo-onlinersi.net/en/add-ons-prestashop-modules/264-slide-captcha-prestashop-module.html . Selleks et moodul ise üles laadida, tuleb Modules and Services alt valida Add a New Module ning üles laadida antud .zip fail. Seejärel see moodul üles otsida, alla laadida, seadistada. Lisaks vastav koodirida {include file="$tpl_dir./../../modules/slidecaptcha/views/templates/front/slidecaptcha.tpl"} lisada contact-form.tpl (htdocs-themes-"teemanimi"-contact-form.tpl) soovitavale kohale. Peale seda tuli liikuda Advanced Parameters- Performance ning Template compilation muuta Force compilation'ks ja tühendada vahemälu, et muudatused ka kontakti lehel avalduksid. [Pilt 1](http://www.tlu.ee/~earist/veebiarendus/captcha.png) ja [pilt 2](http://www.tlu.ee/~earist/veebiarendus/include_captcha.png).

## Saidile on lisatud Google Analytics.
[Link](http://www.tlu.ee/~earist/veebiarendus/analytics.png) tõestuseks.

## Saidil on üks leht küljemenüüga alamlehtedest ja nendele saab ligi.
[Pilt](http://www.tlu.ee/~earist/veebiarendus/kylgmenu.png).

## Saidil on galerii (töötab ka mobiilsel seadmel näpu pühkimisega), e-poe puhul toote juures tootepiltidele sama nõue.

## Saidil on erilahendusena korralikud Not Found 404 ja Site Down 500 lehed (mõtteid). Leht on tavaliselt maas siis kui arendaja midagi uuendab või parandab. 
Not Found 404 lehe lõin ise. Leidsin endale sobiva pildi (PS. Pilt on otsitud Creative Commonsi kaudu, märgitud taaskasutamiseks muudetul kujul)ja lisasin Photoshopi kasutades oma teksti. Soovi korral saab antud lehte muuta htdocs/themes/"minuteema"/404.tpl ja pildi asendasin htdocs/themes/"minuteema"/img/img-404.img, üleliigse teksi eemaldasin. Abi leidsin aadressil https://www.prestashop.com/forums/topic/514669-image-in-page-not-found-404-tpl/

http://earistt.xyz.klient.veebimajutus.ee/et/404

## Saidil on töötav otsing.
Prestashopil on sisseehitatud 3 tasuta otsingumoodulit: Quick search block, Search engine keywords, Shop search. Kasutasin neid ka oma veebilehel.

## Saidil on töötav RSS viide.
Modules and Services alt saab alla laadida RSS products feed'i. ..

## Saidil on saidikaart XML kujul (ingl sitemap).
XML saidikaart on siit. (lisa link!)

## Saidil on kasutusel kohanduvad pildid (kes julgeb siis Art Directioniga).

## Saidi kujundus töötab hästi mobiilsel seadmel.

## Saidil on varundamine väljaspool serverit (andmebaas ja failid).

## Saidil on genereeritud sobivad favicon’id.
Faviconina kasutasin veebilehel logo pilti. Selleks kasutasin Favicon & App Icon Generator'it, kust allalaadides sain vajaliku .ico faili kätte. Preferences- Themes- Icons alt leiab Favicon'id, kuhu tuleb vastav .ico fail üles laadida. 
Abi leidsin aadressil http://www.templatemonster.com/help/prestashop-1-6-x-how-to-change-the-logo-and-favicon.html#gref

## Saidil on üles seatud A-B testimine (nt Google Analytcs’i kaudu).
A-B testimine on loodud Google Analytics Experiment kaudu. ...

## Installeerimise juhis ja tõendus kogu eelpool loetletud funktsionaalsuste kohta GitHub’i Wik‘i keskkonnas.
Olemas :)
