Dit is een logboek waarin ik per dag heb opgeschreven wat ik heb gedaan en geleerd.

# Week 1
## Ma 14-10
Dit was de kick-off in het Tropenmuseum. Ik vond dit een leuke en leerzame dag, waarbij we meerdere lessen hebben gevolgd. Ook mochten we rondlopen in het museum.

## Di 15-10
Dit was de eerste dag in Leiden, en ik vond het een overweldigende dag. Eerst hebben we les gekregen en later gingen we zelf aan de slag. Ik had nog nooit iets met de terminal of NPM gedaan, dus dat was voor mij een behoorlijke uitdaging.
Ik ben begonnen met het installeren van Node en met het klaarzetten van Github. Daarna heb ik de terminal een beetje onderzocht en heb ik geprobeerd camelcase te downloaden (dit was gelukt). Verder op de dag moesten we een framework kiezen, ik had gekozen voor Vue. Na veel geprobeerd te hebben kwam ik uiteindelijk bij een goede tutorial die ik gevolgd heb, waardoor ik toen via de terminal node en vue gedownload had.

Dit heb ik gedaan met 
```bash
npm install -g @vue/cli
```

## Wo 16-10
Vandaag zijn we bezig gegaan met het concept, ik had al als idee dat ik iets met muziekinstrumenten wilde doen. Omdat alles nog nieuw is en ik het nog lastig vind, wilde ik het niet te moeilijk maken. Mijn idee is nu dat je de muziekinstrumenten door de jaren heen kunt zien, gefilterd op cultuurregio of muziekinstrument.
Daarnaast ben ik verder gegaan met de tutorial over vue en heb ik de helloworld geprobeerd. Dit is uiteindelijk gelukt. Het opzetten ging met 

Dit heb ik gedaan met 
```bash
vue create hello-world

npm run serve
```

## Do 17-10
Vandaag hebben we een dag waarin we kunnen werken. Ik ben begonnen met youtube filmpjes over vue kijken, dit heeft mij heel veel inzicht gekregen in wat Vue nou precies is. Daarnaast heb ik extra uitleg gekregen van groepsgenoten en snap ik eindelijk een beetje hoe alles ongeveer werkt.
Verder ben ik aan de slag gegaan met SPARQL en met mijn webapp. Het is gelukt om de data op te halen en als json string in mijn console te krijgen. Dit heb ik gedaan met de code van Laurens, sommige stukjes heb ik verwijderd en ik heb mijn eigen query hierin gezet

```bash
const url ="https://api.data.netwerkdigitaalerfgoed.nl/datasets/ivo/NMVW/services/NMVW-40/sparql"
const query = `
EIGEN QUERY
`
runQuery(url, query)

function runQuery(url, query){
  fetch(url)
    .then(res => el.innerText = "Status of API: " + res.status)
	fetch(url+"?query="+ encodeURIComponent(query) +"&format=json")
	.then(res => res.json())
	.then(json => {
	console.log(json)
	console.table(json.results.bindings);
	})
}
```

Wat nog niet gelukt is is om de data vervolgens op mijn site weer te geven, dit wil ik vrijdag gaan doen.

## Vrij 18-10
Na de uitleg van vanochtend kreeg ik weer opnieuw het gevoel dat ik het niet snapte, maar met hulp van Kris is het uiteindelijk wel gelukt om de data op mijn webapp te krijgen. Dit heb ik gedaan met

```bash
<article v-for="result in results" v-bind:key="result.title.value">
  <div>
    <h3 {{ result.title.value }} </h3>
    <img v-bind:src="result.img.value" alt="">
  </div>
</article>
```

Eerst had ik alleen de titels, maar uiteindelijk is het ook gelukt om de afbeeldingen te laten zien. Dit heb ik gedaan met een stukje code van Wiebe, een functie waarin de 'http' omgezet wordt naar 'https'. 

# Week 2
## Vakantie
In de herfstvakantie heb ik geprobeerd mijn SPARQL query zo te schrijven, dat ik van alle cultuurgebieden de muziekinstrumenten kon zien. Dit was alleen helaas niet gelukt. Verder ben ik een beetje verder gegaan met de styling van mijn pagina. 

# Week 3
## Ma 28-10
Vandaag heb ik veel aan de styling van mijn pagina gedaan. Ook heb ik wat dingen in de basis aangepast, eerst was mijn opbouw met componenten heel omslachtig: in het ene component haalde ik de SPARQL op, die ik in een ander component aansprak en op mijn pagina liet zien. Nu heb ik dit allemaal in één component staan, waardoor het voor mezelf ook overzichtelijker is. Verder heb ik mijn SPARQL query verder geschreven, zodat ik straks dingen heb om op te kunnen filteren. Verder heb ik nu bij elk instrument naast de titel en een plaatje ook het jaartal en de plaats waar het vandaan komt neer gezet. 

## Di 29-10
Vandaag ben ik in de ochtend bezig geweest met errors oplossen, zo had ik een probleem met ‘this’. Dit hadden meer mensen in mijn groepje en heb ik uiteindelijk opgelost door de code van Manouk in mijn functie te plaatsen:

```bash
const self = this;
var results = self.results;
```

Daarnaast heb ik mijn hele readme en wiki opnieuw geschreven en verbeterd. Verder heb ik in mijn code bronvermelding toegevoegd, van wie ik bijvoorbeeld sommige stukjes code had. Daarnaast heb ik geprobeerd routing toe te voegen, maar dit vind ik nog erg lastig. Ook heb ik knoppen toegevoegd met type instrument, waarbij ik morgen wil proberen dat je hierop kunt klikken en dat je dan deze instrumenten te zien krijgt (filteren). 

## Wo 30-10
Vandaag ben ik begonnen met mijn SPARQL code herschrijven en dankzij Ivo ben ik op het idee gekomen om meerdere queries te schrijven per gebied. Nu heb ik voor Afrika, Azië, Oceanië en Amerika een losse query geschreven. 

Mijn SPARQL code (deze is voor Afrika) ziet er nu als volgt uit
```bash
    PREFIX xsd: <http://www.w3.org/2001/XMLSchema#>
    PREFIX rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
    PREFIX dc: <http://purl.org/dc/elements/1.1/>
    PREFIX dct: <http://purl.org/dc/terms/>
    PREFIX skos: <http://www.w3.org/2004/02/skos/core#>
    PREFIX edm: <http://www.europeana.eu/schemas/edm/>
    PREFIX foaf: <http://xmlns.com/foaf/0.1/>

    SELECT ?cho ?title ?typeLabel ?img ?year ?placeName
    WHERE {
      <https://hdl.handle.net/20.500.11840/termmaster1248> skos:narrower* ?type .
      <https://hdl.handle.net/20.500.11840/termmaster3> skos:narrower* ?place .

      ?type skos:prefLabel ?typeLabel .
      ?cho edm:object ?type .
      ?cho dc:title ?title .
      ?cho edm:isShownBy ?img .
      OPTIONAL {?cho dct:created ?year } .
      ?cho dct:spatial ?place .
      ?place skos:prefLabel ?placeName .

      FILTER langMatches(lang(?title), "ned")
    }
```

Daarna ben ik begonnen met routing, dit is uiteindelijk gelukt met een [tutorial](https://www.youtube.com/watch?v=mY2MiaYiSdw). Verder ben ik begonnen met filteren op mijn site: ik wilde dat als je op een knop klikt dat je dan de goede query ophaalt en deze content op mijn site kwam te staan. Dit lukte mij eerst met mijn eigen code, ik had een apart component 'Afrika' gemaakt, waarbij die de query van Afrika ophaalde en liet zien wanneer je op de knop klikte. Dit deed ik aan de hand van routing. Het enige probleem hierbij was dat ik dan voor alle continenten (Afrika, Azië, etc.) weer een apart component moest maken, waardoor het dus niet dynamisch wordt ingeladen. 

Toen ik aan Robert vroeg hoe ik dat dan moest doen, zei hij dat het handig zou zijn om een apart bestand met de queries aan te maken die je dan vervolgens bij de buttons in laat. Dit heb ik geprobeerd en hier struggelde ik eerst heel erg mee, omdat ik echt geen idee had hoe ik dat voor elkaar kon krijgen. Uiteindelijk heeft Kris mij hiermee geholpen en is het uiteindelijk gelukt. 

Onderstaande code is de code voor mijn knoppen, wanneer je op een knop klikt wordt die functie uitgevoerd. In de functie wordt de bijpassende querie opgehaald en omgezet in json. In het component 'Instrumenten' worden de resultaten doorgegeven en in html elementen ingeladen. 

```bash
<section class="buttons">
   <button v-on:click="getAfrikaResults">Afrika</button>
   <button v-on:click="getAzieResults">Azië</button>
   <button v-on:click="getOceanieResults">Oceanië</button>
   <button v-on:click="getAmerikaResults">Amerika</button>
</section>
<Instrumenten
 v-bind:instrumenten="results"
/>
```

Verder heb ik een homepagina aangemaakt en een pagina waarin je de instrumenten kunt zien, dit heb ik gedaan om te oefenen met routen. 

## Do 31-10
Vandaag heb ik ervoor gezorgd dat er bij default al instrumenten op de pagina staan. Eerst moest je eerst op een knop drukken voordat er content wordt ingeladen, nu staan er standaard de muziekinstrumenten uit Afrika. Dit heb ik in de created() gezet 

```bash
created() {
    this.runQuery(this.url, queries.afrikaQuery);
  },
```

Wanneer je op een andere knop klikt worden de results overschreven en zie je andere muziekinstrumenten. Ook heb ik wat extra css toegepast.
Wat ik ook nog graag wilde doen, was de muziekinstrumenten op tijd selecteren. Dit was alleen met mijn data helaas niet mogelijk, omdat ik dan mijn SPARQL code om had moeten schrijven zodat er alleen vaste jaartallen zouden komen te staan. Het probleem is alleen dat als ik dat zou doen, ik bijna geen instrumenten meer zou over houden. 

Verder heb ik vandaag issues aangemaakt met wat ik nog moest doen, heb ik mijn readme en wiki bijgewerkt en heb ik  uiteindelijk mijn website gedeployd. 