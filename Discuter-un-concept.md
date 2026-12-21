Dans le cas où on ne trouverait pas de concept adéquat dans l'ontologie Nomisma et qu'on voudrait créer un nouveau concept en même temps que pouvoir le discuter avec la communauté Nomisma. Prenons comme exemple le dinar ALM_1067 : https://iramat-apps.cnrs.fr/numishare/almacir/id/ALM_1067

---

## Fonctionnement natif Numishare/Nomisma

### Côté utilisateur

Le lien du terme `Dinar` (en jaune) pointe vers http://nomisma.org/id/dinar

<img width="500" alt="image" src="https://github.com/user-attachments/assets/085a292f-ec18-45c0-831c-2f93c3c8a7fe" />

Et ouvre cette URL (en jaune) qui pointe vers le RDF https://github.com/nomisma/data/blob/master/id/dinar.rdf

<img width="500" alt="image" src="https://github.com/user-attachments/assets/a11cec5f-8614-4df3-b638-5a15463f8453" />

Ce dernier se compose comme suit:

<img width="500" alt="image" src="https://github.com/user-attachments/assets/c18bad69-2b27-4652-9fb0-7469d24be859" />

### Côté _server_

Dans la fiche d'objet ALM_1067.xml

```xml
...
<denomination xlink:type="simple" xlink:href="http://nomisma.org/id/dinar">Dinar</denomination>
...
```

## Versionnage des vocabulaires contrôlés 

### Création d'un nouveau concept

Si on veut discuter le terme `Dinar` on pourra:
- (i) mettre un RDF édité (https://github.com/zoometh/nomisma-data/blob/master/id/dinar.rdf) sur un _fork_ de https://github.com/nomisma/data
- (ii) côté serveur: le faire pointer (directement? indirectement?) vers ce RDF   

### Discussion du concept avec la communauté

Par exemple dans le cadre du groupe de travail sur la numismatique islamique<sup><a href="#fn-1" id="ref-1">1</a></sup>:

- créer une _Issue_ dédiée à ce concept ([ici](https://github.com/iramat/almacir/issues/3))
- fixer un quorum qui, une fois atteint, valide le RDF. Ce RDF validé est ensuite proposé dans une _Pull Request_ à https://github.com/nomisma/data

---

<a id="fn-1">1.</a> Dans le SPARQL de Nomisma: 
```sparql
PREFIX dcterms:  <http://purl.org/dc/terms/>
PREFIX skos:  <http://www.w3.org/2004/02/skos/core#>
SELECT ?concept ?label WHERE {
  ?concept dcterms:isPartOf <http://nomisma.org/id/islamic_numismatics> .
  OPTIONAL { ?concept skos:prefLabel ?label . FILTER (lang(?label) = "en") }
}
```
[↩](#ref-1)