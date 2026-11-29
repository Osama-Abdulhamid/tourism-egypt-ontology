# Tourism in Egypt Ontology

An OWL 2 ontology of Egyptian tourism, built in **Protégé 5.6.9** and reasoned with **HermiT**. It describes landmarks, cities, governorates, tours, hotels and the people around them. The reasoner derives facts that nobody typed in, such as which governorate a landmark belongs to.

Final project for the **Knowledge Base Management** course, Faculty of Computers and Information, Helwan National University (Project 18).

## What the reasoner infers

Only two facts are asserted: *Qaitbay Citadel is in Alexandria City*, and *Alexandria City is in Alexandria Governorate*. HermiT works out the rest:

| Inferred fact | Why |
| --- | --- |
| Qaitbay Citadel `locatedIn` Alexandria_Gov | `locatedIn` is **Transitive** |
| Bibliotheca Alexandrina `nearTo` Qaitbay Citadel | `nearTo` is **Symmetric** (asserted in one direction only) |
| Qaitbay Citadel `visitedBy` Alex_Day_Tour | `visitedBy` is the **inverse** of `visits` |
| Alex_Day_Tour and Luxor_Temples_Tour are `CheapTour` | Defined class: tour price < 1500 EGP |
| Pyramids_View_Hotel and Nile_View_Hotel_Luxor are `LuxuryHotel` | Defined class: 5-star hotels |
| Qaitbay Citadel and Bibliotheca Alexandrina are `AlexandrianLandmark` | Defined class, reached through the transitive chain |

## Ontology at a glance

| Component | Count | Details |
| --- | --- | --- |
| Classes | 17 + 3 defined | `Place` → `Landmark` (Temple, Pyramid, Citadel, Museum, Library), `City`, `Governorate`, `Hotel`; `Person` → `Tourist`, `TourGuide`; `Tour`; `TourOperator` |
| Object properties | 10 | `locatedIn` (Transitive), `isInCity` / `isInGovernorate` (Functional sub-properties), `nearTo` (Symmetric), `visits` ↔ `visitedBy` (inverse pair), `operatedBy`, `guidedBy`, `booksTour`, `staysAt` |
| Data properties | 13 | `builtYear`, `ticketPriceEGP`, `isUNESCOSite`, `openingHour`, `population`, `areaKm2`, `tourPriceEGP`, `tourDate`, `durationHours`, `starRating`, `pricePerNightEGP`, `nationality`, `age` |
| Individuals | 29 | Landmarks, cities and governorates in Alexandria, Giza, Luxor and Cairo, plus tours, hotels, guides, operators and tourists |
| Restrictions | 6 | `Landmark ⊑ isInCity exactly 1 City`, `Tour ⊑ visits min 1 Landmark`, `Tour ⊑ operatedBy some TourOperator`, and 3 defined classes |

**Design note:** a Transitive property cannot be Functional or used in cardinality restrictions (OWL 2 DL). So `isInCity` is a Functional sub-property of the Transitive `locatedIn`, and the reasoner still completes the chain.

## Questions the ontology answers

1. Which landmarks are in a given governorate?
2. Which landmarks are in a given city?
3. Which tours cost less than 1500 EGP, cheapest first?
4. Which landmarks are near Qaitbay Citadel?
5. How many landmarks does each governorate have?

## DL Query examples

```
Landmark and isInCity value Alexandria_City        # asserted
Landmark and locatedIn value Alexandria_Gov        # inferred (Transitive)
CheapTour                                          # inferred (defined class)
nearTo value Qaitbay_Citadel                       # inferred (Symmetric)
```

## SPARQL examples

```sparql
PREFIX : <http://www.semanticweb.org/kbm-team/ontologies/tourism-egypt#>

# Tours under 1500 EGP, cheapest first
SELECT ?tour ?price
WHERE {
  ?tour a :Tour ;
        :tourPriceEGP ?price .
  FILTER (?price < 1500)
}
ORDER BY ASC(?price)
```

```sparql
PREFIX : <http://www.semanticweb.org/kbm-team/ontologies/tourism-egypt#>

# Number of landmarks per governorate
SELECT ?governorate (COUNT(?landmark) AS ?landmarks)
WHERE {
  ?landmark :isInCity ?city .
  ?city :isInGovernorate ?governorate .
  FILTER NOT EXISTS { ?landmark a :Hotel }
}
GROUP BY ?governorate
ORDER BY DESC(?landmarks)
```

## How to open it

1. Install [Protégé Desktop 5.6.9](https://protege.stanford.edu/software/).
2. **File → Open** → `tourism.owl`.
3. **Reasoner → HermiT**, then **Reasoner → Start reasoner**.
4. Switch the class hierarchy from **Asserted** to **Inferred**. Inferred facts show with a yellow background.

## Repository structure

```
tourism.owl      the ontology (RDF/XML)
screenshots/     evidence for every rubric item
report/          project report (PDF)
```

## Team

| Member | Part |
| --- | --- |
| Osama Abdulhamid (Team Leader) | Restrictions, defined classes, reasoner and DL Query |
| Ziad Amr | Class hierarchy and disjointness |
| Ahmed Ashraf | Object properties and property characteristics |
| Omar Mubarak | Data properties and data values |
| Omnia Ayman | Individuals and assertions |
| Ibrahim Galal | SPARQL queries |
| Nadia Salem | Visualization (OntoGraf) and report |

**Ontology IRI:** `http://www.semanticweb.org/kbm-team/ontologies/tourism-egypt`
