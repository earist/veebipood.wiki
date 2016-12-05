# Minu veebipood on leitav aadressil: https://earistt.xyz/et/


## Saidil on HTTPS ja kasutakse muid turvalisuse norme (nt admin kataloogile on ligipääs keelatud).
Kuna kasutan veebimajutust, siis läbi selle pakutakse tasuta Let's Encrypt SSL sertifikaati, mille saab läbi veebimajutuse kodulehe tellida. Kuna esialgu minu Hostingeris registreeritud domeeni A kirje ei viitanud Veebimajutuse serveri IP aadressile, siis ei saanud sertifikaati tellida ega paigaldada. Seetõttu suunasin kodulehe päringud antud serveri IP aadressile ([pilt](http://www.tlu.ee/~earist/veebiarendus/dns_final.png)), tund hiljem sain vastava sertifikaadi paigaldatud.![](http://www.tlu.ee/~earist/veebiarendus/dns_final.png) Seejärel pidin veebimajutuses Domeeni suunamise alt muutma kodulehe suunamise seadeid (Eelistatav kodulehe protokoll- Mõlemad HTTP ja HTTPS; Eelistatav kodulehe URL- Mõlemad www ja ilma). Lisaks veel sellele tuleb Prestashopis SSL lubamine sisse lülitada (Preferences- General- Enable SSL ja Enable SSL on all pages). HTTPS on [olemas](http://www.tlu.ee/~earist/veebiarendus/https.png)  Turvalisuse koha pealt on ära muudetud admin kausta nimi ning peale installimist on ära kustutatud install ja docs kaust ning README.md fail. Vajaliku info/juhendi leidsin siit: http://doc.prestashop.com/m/mobile.action?exitMobile=true#page/20840671

## Saidil on näidissisu piisavas mahus, et paistab korralik leht ja ei ole liigseid komponente, mida ei kasutata.
Sisu muutmiseks on kasutatud Prestashopi erinevaid mooduleid ja standartseid seadistusi. Põhiliselt uute toodete lisamine (Catalog- Products), kategooriate muutmine (Catalog- Categories) ja CMS lehtede muutmine (Preferences- CMS). Põhiline info on saadud aadressilt http://doc.prestashop.com/display/PS16/Understanding+the+Preferences , lisaks on kasutatud YouTube videote ja foorumite abi.

## Saidil on kasutusel oma Post Type nt sündmus/arvustus/vms või nt postitusele lugemise aeg nagu Medium keskkonnas. E-poe puhul on tootel eriväli nt kaunisus (1-10) vms.
Hinnangute andmiseks on Prestashopil olemas eraldi moodul (Modules and Services) Product Comments, mis sisaldab ka 5-star ratingut. Selleks tuleb tasuta moodul alla laadida ja konfigureerida oma soovi järgi. Hinnangu/kommentaaride ala kuvatakse tootepildi kõrval. Lisaks lisasin toodetele tooteomadused- materjali ja stiili (Catalog-Product Features- Add new feature). Iga omaduse alla lisasin alamkategooria omadused (nt puuvill, plastik, linane). Salvestatud omadusi saab lisada toodete lisamise käigus (Catalog-Products- Add new- Features).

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
Modules and Services alt saab alla laadida RSS products feed'i, Configure vajutades saab seadistada mis lehe feed'i enda lehel kuvada soovid, kuna see on ainult test, lisasin Postimehe feed'i. [Pilt](http://www.tlu.ee/~earist/veebiarendus/feed.png).

## Saidil on saidikaart XML kujul (ingl sitemap).
XML saidikaart on [siin](http://earistt.xyz.klient.veebimajutus.ee/1_en_0_sitemap.xml).

## Saidil on kasutusel kohanduvad pildid (kes julgeb siis Art Directioniga).

## Saidi kujundus töötab hästi mobiilsel seadmel.

## Saidil on varundamine väljaspool serverit (andmebaas ja failid).
Kuna Prestashop pakub varundamiseks nüüd vaid tasulisi mooduleid nagu nt Cloud Storage Backup (99€), siis ainukeseks robustseks varundamisviisiks jäi andmete allalaadimine. Üks võimalus on oma andmebaas .sql.bz2 failina alla laadida ([pilt](http://www.tlu.ee/~earist/veebiarendus/phpmyad.png)) läbi phpMyAdmin'i kaudu või teha seda Prestashopi siseselt (Advanced Parameters- DB backup- Create a new backup). Failide varundamiseks ei jäänud muu üle, kui serverist kogu juurikas arvutisse laadida. 

## Saidil on genereeritud sobivad favicon’id.
Faviconina kasutasin veebilehel logo pilti. Selleks kasutasin Favicon & App Icon Generator'it, kust allalaadides sain vajaliku .ico faili kätte. Preferences- Themes- Icons alt leiab Favicon'id, kuhu tuleb vastav .ico fail üles laadida. 
Abi leidsin aadressil http://www.templatemonster.com/help/prestashop-1-6-x-how-to-change-the-logo-and-favicon.html#gref

## Saidil on üles seatud A-B testimine.
A-B testimiseks kasutasin [MockingFish'i](https://www.mockingfish.com/), valida saab A-B testimine ja heatmapi vahel. A-B testimise jaoks tuleb luua uus Experiment ning määrata mida muutma hakatakse. Muutsin teise versiooni puhul ära firma logo (inverted colors) ning seejärel tuleb vastav kood(script src="//control.mockingfish.com/js/011183.js" /script ) lisada oma faili (lisasin header faili). Lisada saab mitu katsetust korraga. [Pilt](http://www.tlu.ee/~earist/veebiarendus/muckingfish.png).

## Installeerimise juhis ja tõendus kogu eelpool loetletud funktsionaalsuste kohta GitHub’i Wik‘i keskkonnas.
Olemas :)
