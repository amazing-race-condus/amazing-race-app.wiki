# ci/cd
Projektilla on yksinkertainen ci/cd joka testaa backendin sekä frontendin linttauksen ja ajaa testit automaattisesti. Ci/cd myös buildaa sovelluksen juurikansiossa olevan [docker-tiedoston](https://github.com/amazing-race-condus/amazing-race-app/blob/d31cf75e79fd36639653decfa8782da055cd91ca/Dockerfile) ja pushaa (tämän) GitHub organisaation container registryyn. Dev-branchiin tehdyt muutokset luo docker-imagen "[condus-amazing-race-staging](https://github.com/orgs/amazing-race-condus/packages/container/package/condus-amazing-race-staging)" ja main-branchiin tehdyt muutokset buildaa imagen "[condus-amazing-race](https://github.com/orgs/amazing-race-condus/packages/container/package/condus-amazing-race)"

# Openshift
Sovelluksen web-versio toimii pyörii tiken yhteisellä openshift-klusterilla. Sovelluksesta on olemassa tuotantoversio prod-openshiftissä ja staging-versio testi-openshitissä. Dev-branchiin tehdyt muutokset buildaavat staging dockerimagen jonka openshift päivittää noin 15min välein uuteen versioon automaattisesti [imagestreamin](https://github.com/amazing-race-condus/amazing-race-app/blob/d31cf75e79fd36639653decfa8782da055cd91ca/Dockerfile) avulla. Ohjeita openshiftiin löytyy kurssin [GitHub-sivuilta](https://github.com/HY-TKTL/TKT20007-Ohjelmistotuotantoprojekti/tree/master/openshift) sekä [DevOps With Kubernetes](https://courses.mooc.fi/org/uh-cs/courses/devops-with-kubernetes) kurssilta.

### manifest-tiedostot / konfiguraatiot
Konfigutaatioista on kaksi varianttia "prod" ja "staging" jotka löytyy overlays-hakemiston alta. Suurin poikkeus näiden välillä on, että ne sisältää eri secretit ja url osoitteet. Secret.yaml tiedostoa ei ole laitettu suoraan githubiin sillä se sisältää arkaluontoista tietoa. Omaa kehitystä varten täytyy luoda oma secret.yaml-tiedosto joka näyttää suunnilleen tältä: 

```
apiVersion: v1
kind: Secret
metadata:
    name: condus-secret
data:
    DB_KEY: <BASE64 encodattu tietokanta url>
    SECRET: <BASE64 encodattu JWT-tokenin secret>
    EMAIL: <BASE64 encodattu palautus sähköpostin osoite>
    EMAILPW: <BASE64 encodattu palautus sähköpostin salasana>
```

enemmän tietoa secreteistä löytyy [DevOps With Kubernetes](https://courses.mooc.fi/org/uh-cs/courses/devops-with-kubernetes/chapter-3/configuring-applications)-kurssilta


# Tietokannat
Sovellus käyttää tiken jaettua tietokanta-klusteria. Klusterilta löytyy kaksi tietokantaa "condustestdb" ja "condusproddb" jotka nimiensä mukaan vastaa testi- ja tuotantotietokantoja. Staging käyttää "condustestdb" ja tuotantopuoli vastaavasti "condusproddb". Lisää tietoa miten tietokantoihin pääsee saa [kurssin sivuilta](https://devops.pages.helsinki.fi/guides/platforms/shared-dbs.html) tai [tiken ohjeista
](https://devops.pages.helsinki.fi/guides/platforms/shared-dbs.html)

### varoitus migraatioista
Sovelluksen backendistä löytää prisma-hakemiston alta kaikki tietokantaan tehtävät migraatiot. Tietokantoihin ainoastaan pääsee openshiftin sisältä käsin joten migraatioita on haastavaa tai mahdotonta ajaa paikallisesta ympäristöstä suoraan tiken tietokantoihin. (erittäin huonoksi) Ratkaisuksi keksimme tehdä migraatiot aina backendin koodissa kun se viedään openshiftiin dockerimagena. Toisena huomiona koodi ajaa prisman CLI-komentoja openshitin sisällä mikä vaikuttaa erikoiselta mutta prisma ei tarjoa muuta työkalua ajaa migraatioita koodissa. Tämä ratkaisu toimii, mutta ei välttämättä ole optimaali. 

# Android build
Android buildit tehdään Expon EAS palvelun avulla paikallisesti omalla koneella Buildeihin tarvitsee Expon käyttäjätilin ja EAS-cli työkalun. Expo tarjoaa myös pilvipalvelun jossa voi tehdä Android buildeja, mutta ilmainen versio on varsin rajoitettu. Lokaalisti buildin voi ajaa komennolla: `eas build --platform android --local`. Lisää tietoa buildaamisesta lokaalisti löytää [Expon dokumentaatiosta](https://docs.expo.dev/build-reference/local-builds/).

### sovelluksen julkaisu sovelluskauppoihin?
sovellusta ei ole julkaistu Applen tai Googlen virallisiin sovelluskauppoihin, sillä molemmat ovat maksullisia.