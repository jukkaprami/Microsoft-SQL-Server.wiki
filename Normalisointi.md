# Normalisointi

Normaalisoinnilla (Normalization) tarkoitetaan tietokannan rakenteen muokkaamista tietokannan hallintajärjestelmän kannalta optimaaliseen muotoon.
Normalisointia voidaan tehdä arkisesti, välttämällä useammasta sarakkeesta koostuvia avaimia ja pyrkimällä yksi-moneen-yhteyksiin taulujen välillä.
Hallintajärjestelmien käyttöohjeissa ja alan kirjallisuudessa puhutaan usein normaalimuodoista (Normal Form) tai käytetään lyhenteitä, kuten 1NF kuvaamaan rakenteen muutosta parempaan suuntaan. Normalisointi kuuluu ns. relaatioalgebraan, jota opetetaan nykyisin vasta korkeakouluissa, joten siihen liityviä käsitteitä ei tarvita perustutkinnoissa. Normaalimuotojen käyttöön voi kuitenkin tutustua ilman matemaattisten käsitteiden käyttöä.

## Ensimmäinen normaalimuoto 1NF

Tämä on tavallaan ensimmäinen vaihe normlisointityössä. Tavoitteena on se että missään taulun sarakkeessa ei olisi useampia arvoja esim. listan muodossa. Seuraavassa kuvassa Henkilö-taulussa on sarake puhelinnumeroita varten. Siihen voitaisiin sijoittaa useita arvoja, esim. pilkulla erotettuna. Normalisoidussa versioissa puhelinnumerot ovat erillisessä taulussa, jossa on viiten avain Henkilö_1-tauluun.

Perus-viite-avainpari ei liity suoraan ensimmäiseen normaalimuotoon, mutta estää puhelimen määrittelemisen olemattomille henkilöille. Normalisointia voidaan tehdä pitkälle arkikäsitteitä käyttäen miettimällä mitkä tiedot (attribuutit) liittyvät mihinkin käsitteeseen (tauluun).

` Moderneissa tietokantojen hallintajärjestelmissä, kuten esim. PostgreSQL, on mahdollista käyttää rakenteellisia tietotyyppejä: vektoreita tai vaikkapa kokonaisia XML- tai JSON dokumentteja tallentamalla ne yhteen taulun sarakkeeseen. Joskus saattaa olla järkevämpää tallentaa tietoja normalisoimatta. Maalaisjärjen käyttö on sallittua, pohjimmiltaan kyse on suosituksista. Ensimmäinen normaalimuoto on asetettu tavoitteeksi aikana, jolloin rakenteellisten tietotyyppien tukea ei ole ollut käytettävissä.`
