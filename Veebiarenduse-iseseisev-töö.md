# Minu veebipood on leitav aadressil: http://earistt.xyz.klient.veebimajutus.ee/et/


## Saidil on HTTPS ja kasutakse muid turvalisuse norme (nt admin kataloogile on ligipääs keelatud).
Kuna kasutan veebimajutust, siis läbi selle pakutakse tasuta Let's Enncrypt SSL sertifikaati, mille saab läbi veebimajutuse kodulehe tellida. Turvalisuse koha pealt on ära muudetud admin kausta nimi ning peale installimist on ära kustutatud install ja docs kaust ning README.md fail. Vajaliku info/juhendi leidsin siit: http://doc.prestashop.com/m/mobile.action?exitMobile=true#page/20840671

## Saidil on näidissisu piisavas mahus, et paistab korralik leht ja ei ole liigseid komponente, mida ei kasutata.
Sisu muutmiseks on kasutatud Prestashopi erinevaid mooduleid ja standartseid seadistusi. Põhiliselt uute toodete lisamine (Catalog- Products), kategooriate muutmine (Catalog- Categories) ja CMS lehtede muutmine (Preferences- CMS). Põhiline info on saadud aadressilt http://doc.prestashop.com/display/PS16/Understanding+the+Preferences , lisaks on kasutatud YouTube videote ja foorumite abi.

## Saidil on kasutusel oma Post Type nt sündmus/arvustus/vms või nt postitusele lugemise aeg nagu Medium keskkonnas. E-poe puhul on tootel eriväli nt kaunisus (1-10) vms.
Hinnangute andmiseks on Prestashopil olemas eraldi moodul (Modules and Services) Product Comments. Selleks tuleb tasuta moodul alla laadida ja konfigureerida oma soovi järgi. Hinnangu/kommentaaride ala kuvatakse tootepildi kõrval.

## Saidil saab lisada kommentaare postitustele või e-poe puhul toodetele, soovitavalt DISQUS.
Kommentaaride lisamine tuleb kaasa eelnevalt mainitud mooduliga Product Comments.

## Saidil on kontaktivorm, soovitatavalt reCAPTCHA‘ga.
Kuna reCAPTCHA lisamiseks pakub Prestashop vaid tasulisi mooduleid Prestashop Addons Marketplace keskkonnas üsna kalli hinnaga, siis neid ma tellima ei hakanud ning moodulite seas ei olnud ka teist alternatiivi. Selle asemel leidsin SlideCaptcha, allalaadimislink aadressil https://catalogo-onlinersi.net/en/add-ons-prestashop-modules/264-slide-captcha-prestashop-module.html . Selleks et moodul ise üles laadida, tuleb Modules and Services alt valida Add a New Module ning üles laadida antud .zip fail. Seejärel see moodul üles otsida, alla laadida, seadistada. Lisaks vastav koodirida {include file="$tpl_dir./../../modules/slidecaptcha/views/templates/front/slidecaptcha.tpl"} lisada contact-form.tpl (htdocs-themes-"teemanimi"-contact-form.tpl) soovitavale kohale.
