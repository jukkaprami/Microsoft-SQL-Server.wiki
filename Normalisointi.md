# Normalisointi

Normaalisoinnilla (Normalization) tarkoitetaan tietokannan rakenteen muokkaamista tietokannan hallintajärjestelmän kannalta optimaaliseen muotoon.
Normalisointia voidaan tehdä arkisesti, välttämällä useammasta sarakkeesta koostuvia avaimia ja pyrkimällä yksi-moneen-yhteyksiin taulujen välillä.
Hallintajärjestelmien käyttöohjeissa ja alan kirjallisuudessa puhutaan usein normaalimuodoista (Normal Form) tai käytetään lyhenteitä, kuten 1NF kuvaamaan rakenteen muutosta parempaan suuntaan. Normalisointi kuuluu ns. relaatioalgebraan, jota opetetaan nykyisin vasta korkeakouluissa, joten siihen liityviä käsitteitä ei tarvita perustutkinnoissa. Normaalimuotojen käyttöön voi kuitenkin tutustua ilman matemaattisten käsitteiden käyttöä.

## Ensimmäinen normaalimuoto 1NF

Tämä on tavallaan ensimmäinen vaihe normlisointityössä. Tavoitteena on se että missään taulun sarakkeessa ei olisi useampia arvoja esim. listan muodossa. Seuraavassa kuvassa Henkilö-taulussa on sarake puhelinnumeroita varten. Siihen voitaisiin sijoittaa useita arvoja, esim. pilkulla erotettuna. Normalisoidussa versioissa puhelinnumerot ovat erillisessä taulussa, jossa on viiten avain Henkilö_1-tauluun.

Perus-viite-avainpari ei liity suoraan ensimmäiseen normaalimuotoon, mutta estää puhelimen määrittelemisen olemattomille henkilöille. Normalisointia voidaan tehdä pitkälle arkikäsitteitä käyttäen miettimällä mitkä tiedot (attribuutit) liittyvät mihinkin käsitteeseen (tauluun).

` Moderneissa tietokantojen hallintajärjestelmissä, kuten esim. PostgreSQL, on mahdollista käyttää rakenteellisia tietotyyppejä: vektoreita tai vaikkapa kokonaisia XML- tai JSON dokumentteja tallentamalla ne yhteen taulun sarakkeeseen. Joskus saattaa olla järkevämpää tallentaa tietoja normalisoimatta. Maalaisjärjen käyttö on sallittua, pohjimmiltaan kyse on suosituksista. Ensimmäinen normaalimuoto on asetettu tavoitteeksi aikana, jolloin rakenteellisten tietotyyppien tukea ei ole ollut käytettävissä.`


## Toinen normaalimuoto 2NF

Toisessa normaalimuodossa otetaan kantaa kaksoisavainten (composite key) käyttämiseen. Esimerkissä on taulu julkaisun, kuten oppikirjan, tietojen tallentamiseen. Ensimmäisessä ratkaisussa on luotu kaksoisavain nimestä ja formaatista (painettu tai e-kirja). Kaksoisavainta tarvitaan kuitenkin vain hinnan määrittämiseen. Muut tiedot ovat samat formaatista riippumatta. Siksi normalisoitaessa tehdään kaksi taulua

Kaksoisavainta tarvittiin vain hintaa varten. Muut tiedot saatiin yksilöityä pelkästään julkaisun nimen perusteella. Tästä syystä tiedot hajautettiin kahteen tauluun. Ilman hajautusta jouduttaisiin kirjoittamaan toistuvasti samoja tietoja (julkaisija, sivumäärä ja kieli), kun tarpeena on vain lisätä uusi formaatti. Normalisoimalla säästetään tässä tapauksessa jonkin verran levytilaa.


## Kolmas normaalimuoto 3NF

Esimerkissä alkuperäisessä taulussa on opiskelijan syntymävuosi, joka ei millään tavalla liity kaksoisperusavaimena olevaan vuoteen tai kurssiin. Ratkaisussa ne on sijoitettu omaan tauluunsa.

image

Lähes identtinen määrittely on nimeltään Boyce-Codd:n normaalimuoto, joka on määritelty Amerikkalaisen tuomioistuinvalan muotoon: "Each attribute must represent a fact about the key, the whole key, and nothing but the key." Termi attribuutti viittaa taulun sarakkeeseen. Edellisessä esimerkissä kurssin vuoden nörtiksi valitun opiskelijan nimi liittyy molempiin perusavaimiin vuoteen ja kurssiin. Hänen syntymäaikansa sen sijaan ei oikeasti kuulu vuoden nörttivalintaan, vaan on opiskelijaa täydentävä tieto, joka on syytä tallentaa toiseen tauluun. Jos syntymävuoden sijaan käytettäisiin opiskelijan ikää, normalisointia ei tarvitsisi tehdä, koska se riippuisi vuodesta. Yleisesti ottaen tietokantaan ei kannata tallentaa tietoa, joka on laskettavissa muista tiedoista. Laskutoimituksen suorittaminen on huomattavasti nopeampaa, kuin tallennetun tiedon hakeminen kiintolevyltä.

Yleensä kolmannen normaalimuodon saavuttamista pidetään tavoitteena. Tässä yhteydessä on syytä korostaa, että 3NF edellyttää aina myös 2NF:n 1NF:n ehtojen täyttymistä.

Näiden lisäksi on vielä määritelty neljäs, viides ja kuudes normaalimuoto. Seuraavasta Wikipedia-artikkelista voi lukea lisää: 
[https://en.wikipedia.org/wiki/Database_normalization#Normal_forms](https://en.wikipedia.org/wiki/Database_normalization#Normal_forms)