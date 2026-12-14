# Savon Digiystävä – Brand book 2.0

**Savon järvimaisema | 14.12.2026 | Suunnitteluluonnos**

Tämä tiedosto on brändin ja verkkosivuston ensisijainen ohjeisto. Noudata sitä myös tekoälyllä tehtävissä muutoksissa. Älä keksi hintoja, yhteystietoja, asiakaskokemuksia tai palveluehtoja.

## 1. Brändin ydin

- Tarkoitus: helpottaa ja turvata pohjoissavolaisten seniorien digitaalista arkea ja vähentää läheisten huolta.
- Lupaus: digiasiat kuntoon rauhassa, kotona, ennen kuin ne ehtivät aiheuttaa huolta.
- Pääslogan: **Digiarjen turvaa. Ihan lähellä.**
- Positiointi: paikallinen, kasvokkain toimiva ja ennakoiva digitukipalvelu. Ei hoivapalvelu eikä pelkkä tekninen ongelmanratkaisija.
- Arvot: turvallisuus (tunnukset asiakkaan hallussa), lämpö (aikaa ja kunnioitusta), selkeys (hinta, sisältö ja seuraava askel näkyviin), ennakoivuus (sovitut tarkistukset ennen ongelmia).
- Tunnehyöty: mielenrauha. Käytännön hyöty: toimivampi digiarki ja itsenäinen asiointi.

## 2. Kohderyhmät

Seniorit: haluavat hoitaa omat asiansa, oppia rauhassa ja välttää huijauksia. Vakuuttavat selkeä hinta, kotikäynti ja puhelinyhteys. Puhu aikuiselle aikuisena.

Läheiset: haluavat tietää, että vanhemman digiasiat ovat kunnossa, ilman jatkuvaa omaa tukivastuuta. Vakuuttavat selkeä sopimus, ennakoiva palvelu ja helppo tilaaminen. Oma verkkosivupolku: Tilaa läheiselle.

## 3. Brand Salience – tunnistettavuus ja muistaminen

Brändin tulee palautua mieleen, kun uusi laite tarvitsee käyttöönottoa, epäilyttävä viesti herättää kysymyksiä, läheinen asuu kaukana tai digiasiat halutaan tarkistaa ennakolta.

Ensimmäisellä silmäyksellä sivustolta tulee selvitä: mitä palvelu tekee, kenelle, missä ja miten asiakkuus toimii. Toista johdonmukaisesti koti, paikallisuus, turvallisuus ja jatkuvuus. Tunnisteet: järvensininen, koti–signaali–aalto-symboli, slogan ja selkeä palvelupolku.

## 4. Asiakassuhde ja palvelumallit

### Näin Digiystävä toimii

1. Ota yhteyttä: soita tai pyydä yhteydenottoa. Kerro tarpeestasi.
2. Sovitaan käynti: kerrotaan hinta, sisältö ja kuka tulee kotiin ennen sitoutumista.
3. Tavataan kotonasi: käydään tarpeet läpi, autetaan ja opastetaan yhdessä.
4. Valitse jatko: kertakäynti riittää tai voit valita Oma Digiystävä -kuukausipalvelun.
5. Pidetään asiat kunnossa: kuukausipalvelussa toteutetaan sovitut tarkistukset ja yhteydenpito sopimuksen mukaisesti.

### Digiapu – kertakäynti

Yksittäinen ongelma, uuden laitteen käyttöönotto tai opastus. Ei pakollista kuukausitilausta.

### Oma Digiystävä – kuukausipalvelu

Jatkuva ennakoiva digituki. Mahdollisia sisältöjä ovat päivitysten, varmuuskopioiden ja turvallisuusasetusten tarkistukset sekä sovittu yhteydenpito. Suunnitellut tasot Kevyt, Perus ja Premium; sisältöjä, käyntivälejä, vasteaikoja ja hintoja ei ole vahvistettu. Älä lupaa rajatonta tukea, päivystystä tai täydellistä suojaa huijauksilta.

Jatkuvan asiakkuuden kierto: tarkistetaan → ehkäistään → autetaan → pidetään yhteyttä → tarkistetaan uudelleen.

Läheinen voi tilata ja maksaa asiakkaan hyväksynnällä. Asiakas päättää omista asioistaan. Tietoja ja käyntien sisältöjä jaetaan läheiselle vain asiakkaan suostumuksella. Salasanoja tai pankkitunnuksia ei pyydetä luovuttamaan. Lisätyöt hyväksytetään etukäteen. Irtisanomisen tulee olla selkeää.

## 5. Äänensävy

Rauhallinen, lämmin, suora ja osaava. Sinuttele, ellei asiakas toisin toivo. Lyhyet lauseet, arkiset sanat, hyöty ensin. Ei pelottelua, teknistä jargonia, painostusta tai holhoavaa kieltä.

| Käytä | Vältä |
|---|---|
| Katsotaan yhdessä, miten se tehdään. | Toteutamme käyttöönoton. |
| Tarkistetaan tilisi turvallisuus. | Kyberturvallisuusauditointi. |
| Sinun tahtiin, omassa kodissasi. | Mullistava IT-ratkaisu. |
| Pidetään digiasiat kunnossa yhdessä. | Täydellinen suoja kaikilta huijauksilta. |

## 6. Värimaailma – Savon järvimaisema

| Väri | HEX | Käyttö |
|---|---|---|
| Kallaveden sininen | #244B63 | Logo, otsikot, linkit, pääpainikkeet |
| Järvenselkä | #739BAE | Aallot ja graafiset elementit |
| Aamusumu | #DCE8ED | Kortit ja vaaleat sisältöalueet |
| Pohjoisen valo | #F7F9FA | Päätausta |
| Rantahiekka | #C58C54 | Pienet lämpimät korostukset |
| Syvä vesi | #22343E | Leipäteksti |
| Tumma kupari | #8A542B | Tumma korostuspainike, valkoinen teksti |

Suhteet: 60 % vaaleita, 35 % sinisiä, 5 % lämpimiä korostuksia. Ei vanhan paletin sinivihreää tai aprikoosia. Käytä valkoista tekstiä tummansinisellä tai tummalla kuparilla. Älä käytä vaaleansinistä tai rantahiekkaa pienen tekstin värinä. Tarkista WCAG AA -kontrastit toteutuksessa.

```css
:root {
  --brand-primary: #244B63;
  --brand-secondary: #739BAE;
  --brand-surface: #DCE8ED;
  --brand-background: #F7F9FA;
  --brand-accent: #C58C54;
  --brand-text: #22343E;
  --brand-accent-dark: #8A542B;
  --font-heading: 'Lora', Georgia, serif;
  --font-body: 'Source Sans 3', Arial, sans-serif;
}
```

## 7. Typografia ja graafinen ilme

Lora SemiBold (600) otsikoihin, Source Sans 3 (400–600) leipätekstiin ja käyttöliittymään. H1 40–48 px, H2 28–32 px, leipäteksti 20 px (vähintään 18), painikkeet 18–20 px, lisätiedot vähintään 16 px. Riviväli 1,5–1,6; rivin pituus noin 70 merkkiä enintään. Painotuotteissa leipäteksti vähintään 12 pt. Käytä runsaasti tyhjää tilaa ja maltillisesti pyöristettyjä kortteja. Kuvakkeet yhtenäisiä, pyöreälinjaisia, tekstiselitteellä. Graafinen tunnuselementti: hillitty järven aalto.

## 8. Logo ja nimi

Kirjoita aina Savon Digiystävä. Logoehdotus: talon ääriviiva, yhteyssignaali ja järven aalto, rinnalla sanamerkki. Ensisijainen tumma sininen vaalealla, käänteinen valkoinen tummansinisellä. Ei korostusväriä logoon. Älä venytä tai kierrä. Suoja-alue vähintään symbolin korkeus; alustava minimileveys 120 px verkossa ja 25 mm painossa, tarkistettava. Lopullinen SVG-logo ja nimen rekisteröitävyys vielä vahvistamatta. Virallinen yhtiönimi ja Y-tunnus vain asianmukaisissa yritystiedoissa ja sopimuksissa. Taksitoiminta pidetään kokonaan erillään.

## 9. Tekoälykuvamaailma

Kaikki kuvitus tuotetaan tekoälyllä. Luonnollinen dokumentaarinen valokuvailme, suomalainen arkinen koti, järvimaisema, pehmeä päivänvalo, hillityt siniset ja luonnonpuu. Ei lavastettuja hymyjä, ylisiistiä luksussisustusta, hakkerikuvia tai robottikuvastoa. Seniorien ei tarvitse esiintyä jokaisessa kuvassa. Suuntaa-antava jakauma: 40 % arjen yksityiskohtia ja laitteita, 30 % luontoa ja koteja, 20 % ihmisten kohtaamisia, 10 % graafista kuvitusta.

Kuva-aiheet: järvimaisema ikkunasta, puhelin ja muistikirja tavallisella pöydällä, kotiin saapuminen, eri-ikäisten aikuisten luonnollinen kohtaaminen, laitteen käyttö lähikuvassa, rauhallinen järvenranta. Asiakas pitää laitetta itse. Ei tunnistettavia oikeita henkilöitä, tekaistuja asiakastarinoita tai työntekijäpotretteja. Kuvitteellisia käyttöliittymiä ei käytetä varsinaisina käyttöohjeina. Sivustolle maininta: Kuvitus on luotu tekoälyllä.

Kuvageneroinnin perusprompti: Natural documentary photograph of ordinary Finnish everyday life in North Savo, soft overcast daylight, muted lake blues, natural wood, unposed composition, realistic details, subtle imperfections, no logos, no text, no exaggerated smiles, landscape 16:9.

Optimoi kuvat WebP/AVIF-muotoon, määritä mitat, kuvaile olennaiset kuvat alt-tekstillä ja käytä koristekuville tyhjää alt-tekstiä.

## 10. Verkkosivusto

Etusivun järjestys: logo ja puhelinyhteys; pääotsikko ja selkeä palvelukuvaus; kaksi palvelumallia; asiakassuhteen viisi vaihetta; hinnat ja sisältö; läheisen oma polku; turvallisuus; yhteystiedot.

Sivut: Etusivu, Palvelut ja hinnat, Tilaa läheiselle, Turvallisuus ja huijaukset, Meistä, Yhteystiedot ja tietosuoja.

Etusivun tekstiehdotus:

**Digiarjen turvaa. Ihan lähellä.**

Paikallista digitukea Pohjois-Savossa. Autamme digiasioissa kotonasi ja pidämme sovitut asiat kunnossa myös jatkossa. Voit tilata yksittäisen käynnin tai valita Oma Digiystävä -kuukausipalvelun.

Pääkehotus: Soita meille / Varaa kotikäynti. Toissijainen: Tutustu Oma Digiystävä -palveluun. Läheisille: Tilaa läheisellesi.

Kertakäyntikortti vaaleansininen, kuukausipalvelukortti tumma järvensininen. Näytä hinnat, sisältö, mahdolliset lisäkulut ja sopimusehdot ennen tilaamista. Puhelinnumero jokaisella sivulla, kun vahvistettu. Ei pakollista lomaketta, ponnahdusikkunoita tai automaattivideoita. Lomakkeessa vain tarpeelliset tiedot ja tietosuojainfo.

Tavoite WCAG 2.1 AA (mieluiten 2.2 AA): näppäimistökäyttö, näkyvä fokus, semanttinen HTML, selkeät linkit, vähintään 48 px korkeat pääpainikkeet, mobiilitoimivuus, zoomaus ja kontrastit. Testaa ennen julkaisua; ohjeisto ei yksin takaa vaatimustenmukaisuutta.

## 11. Markkinointimateriaalit

A5-esite: palvelut, toimintamalli, hinta ja puhelin. Käyntikortti: logo, slogan ja yhteystiedot. Juliste: yksi selkeä viesti. Lahjakortti: hillitty kuparikorostus. Facebook: hyödyllisiä ennakoivia vinkkejä, ei pelottelua. Sähköpostiallekirjoitus: logo, nimi, puhelin ja verkkosivu. Kaikissa sama paletti ja typografia. Ei taksiviittauksia.

## 12. Ohje Claudelle ja tekninen toteutus

Suositeltu rakenne: GitHub + Netlify, staattinen HTML/CSS/JavaScript. Varmista käytössä olevat liittimet ja käyttöoikeudet ennen muutoksia. Säilytä tämä tiedosto projektin juuressa nimellä BRAND-BOOK.md. Luo tarvittaessa CLAUDE.md, joka ohjaa lukemaan tämän tiedoston ennen jokaista muutosta. Käytä CSS-muuttujia ja uudelleenkäytettäviä komponentteja. Älä tallenna asiakastietoja GitHubiin. Näytä muutokset esikatselussa ennen tuotantojulkaisua.

Ennen julkaisua vahvistettavat: virallinen nimi, Y-tunnus, yhteystiedot, verkkotunnus, toiminta-alue, hinnat, matkakulut, palvelutasot, käyntivälit, vasteajat, peruutus- ja irtisanomisehdot, tietosuojaseloste, lopullinen logo sekä esteettömyystestaus. Käytä puuttuville tiedoille kehitysvaiheessa selkeitä paikkamerkkejä; älä julkaise niitä asiakkaille.
