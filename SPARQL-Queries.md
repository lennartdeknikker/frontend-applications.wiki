# Alle afkomsten van voorouderbeelden en hoeveelheden
- plaatsnaam
- aantal objecten met die plaatsnaam
```
PREFIX rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
PREFIX dc: <http://purl.org/dc/elements/1.1/>
PREFIX dct: <http://purl.org/dc/terms/>
PREFIX skos: <http://www.w3.org/2004/02/skos/core#>
PREFIX edm: <http://www.europeana.eu/schemas/edm/>
PREFIX foaf: <http://xmlns.com/foaf/0.1/>
PREFIX hdlh: <https://hdl.handle.net/20.500.11840/termmaster>

# http://hdl.handle.net/20.500.11840/termmaster15202 - voorouderbeelden

SELECT ?placeName (COUNT(?placeName) AS ?placeCount) WHERE {
   	<https://hdl.handle.net/20.500.11840/termmaster7745> skos:narrower* ?place .
   	?place skos:prefLabel ?placeName .

  VALUES ?type { "Voorouderbeelden" "Voorouderbeeld" "voorouderbeelden" "voorouderbeeld" }
  
  	?cho dct:spatial ?place ;
        dc:type ?type ;
        dc:title ?title .
}
ORDER BY DESC(?placeCount)
# LIMIT ... 
```
# Alle voorouderbeelden
- herkomst
- titel
- beschrijving
- afbeeldingslink
```
PREFIX rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
PREFIX dc: <http://purl.org/dc/elements/1.1/>
PREFIX dct: <http://purl.org/dc/terms/>
PREFIX skos: <http://www.w3.org/2004/02/skos/core#>
PREFIX edm: <http://www.europeana.eu/schemas/edm/>
PREFIX foaf: <http://xmlns.com/foaf/0.1/>
PREFIX hdlh: <https://hdl.handle.net/20.500.11840/termmaster>

# http://hdl.handle.net/20.500.11840/termmaster15202 - voorouderbeelden

SELECT ?placeName ?title  ?description ?imageLink WHERE {
   	<https://hdl.handle.net/20.500.11840/termmaster7745> skos:narrower* ?place .
   	?place skos:prefLabel ?placeName .

  <https://hdl.handle.net/20.500.11840/termmaster15202> skos:narrower* ?cat .
    ?cat skos:prefLabel ?catLabel .
  
  	?cho dct:spatial ?place ;
        dc:type ?type ;
        dc:title ?title ;
        dc:description ?description ;
  		edm:isShownBy ?imageLink
}
GROUP BY ?place ?placeName
```