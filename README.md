
<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0B132B,50:1C3554,100:C5A55A&height=180&section=header" width="100%" />

<img src="https://readme-typing-svg.demolab.com?font=Montserrat&weight=700&size=32&duration=3200&pause=1200&color=D6B96B&center=true&vCenter=true&width=950&height=85&lines=Tourism+in+Egypt+Ontology;Exploring+Egypt+Through+Semantic+Knowledge;Knowledge+Representation+%7C+OWL+2;Discover+Egypt+Through+Connected+Knowledge" alt="Tourism in Egypt Ontology" />

<h3>Discover Egypt. Connect Knowledge. Infer Beyond the Facts.</h3>

<p>
An ontology-based knowledge representation of Egyptian tourism,
connecting landmarks, cities, governorates, tours, hotels, and people.
</p>

<br/>

<img src="https://img.shields.io/badge/PROJECT-18-C5A55A?style=for-the-badge&labelColor=0B132B" />
<img src="https://img.shields.io/badge/OWL-2-70C1C8?style=for-the-badge&labelColor=0B132B" />
<img src="https://img.shields.io/badge/Protégé-5.6.9-9B8BD5?style=for-the-badge&labelColor=0B132B" />
<img src="https://img.shields.io/badge/Reasoner-HermiT-8FB8D8?style=for-the-badge&labelColor=0B132B" />

<br/><br/>

</div>

---

## Table of Contents

- [About the Project](#about-the-project)
- [Reasoning and Inferred Knowledge](#reasoning-and-inferred-knowledge)
- [Ontology Overview](#ontology-overview)
- [Competency Questions](#competency-questions)
- [DL Queries](#dl-queries)
- [SPARQL Queries](#sparql-queries)
- [How to Open the Ontology](#how-to-open-the-ontology)
- [Repository Structure](#repository-structure)
- [Team Members](#team-members)
- [Ontology IRI](#ontology-iri)

---

## About the Project

**Tourism in Egypt Ontology** is an OWL 2 ontology developed using **Protégé 5.6.9** and validated with the **HermiT reasoner**.

The ontology represents Egyptian tourism knowledge, including landmarks, cities, governorates, tours, hotels, tourists, guides, and tour operators.

It connects tourism entities through semantic relationships and enables a reasoner to derive new facts that were not explicitly asserted.

### Project Information

| Item | Description |
|---|---|
| Project | Tourism in Egypt Ontology |
| Project Number | 18 |
| Course | Knowledge Base Management |
| Institution | Faculty of Computers and Information, Helwan National University |
| Ontology Language | OWL 2 |
| Development Tool | Protégé 5.6.9 |
| Reasoner | HermiT |

---

## Reasoning and Inferred Knowledge

One of the main objectives of the ontology is to demonstrate how semantic reasoning can discover new relationships from existing facts and property characteristics.

### Asserted Knowledge

Only the following location facts are explicitly asserted:

- Qaitbay Citadel is located in Alexandria City.
- Alexandria City is located in Alexandria Governorate.

### Inferred Knowledge

After running the HermiT reasoner, the ontology derives the following:

| Inference | Reasoning Mechanism |
|---|---|
| Qaitbay Citadel is located in Alexandria Governorate | Transitive `locatedIn` |
| Bibliotheca Alexandrina is near Qaitbay Citadel | Symmetric `nearTo` |
| Qaitbay Citadel is visited by Alex Day Tour | Inverse of `visits` |
| Alex Day Tour is a CheapTour | Defined class based on tour price |
| Luxor Temples Tour is a CheapTour | Defined class based on tour price |
| Pyramids View Hotel is a LuxuryHotel | Defined class based on 5-star rating |
| Nile View Hotel Luxor is a LuxuryHotel | Defined class based on 5-star rating |
| Qaitbay Citadel is an AlexandrianLandmark | Location-based class definition |
| Bibliotheca Alexandrina is an AlexandrianLandmark | Location-based class definition |

### How Inference Works

<div align="center">

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:1C3554,100:C5A55A&height=3" width="70%" />

</div>

```text
Qaitbay Citadel
      |
      | locatedIn
      v
Alexandria City
      |
      | locatedIn
      v
Alexandria Governorate

        HermiT Reasoner
               |
               v
Qaitbay Citadel locatedIn Alexandria Governorate
```

The reasoner uses the transitive characteristic of `locatedIn` to infer the connection between Qaitbay Citadel and Alexandria Governorate.

---

## Ontology Overview

### 1. Classes

The ontology contains **17 asserted classes and 3 defined classes**.

| Main Class | Subclasses / Related Classes |
|---|---|
| `Place` | `Landmark`, `City`, `Governorate`, `Hotel` |
| `Landmark` | `Temple`, `Pyramid`, `Citadel`, `Museum`, `Library` |
| `Person` | `Tourist`, `TourGuide` |
| `Tour` | Tourism tours |
| `TourOperator` | Tour operators |

### Defined Classes

| Defined Class | Definition |
|---|---|
| `CheapTour` | Tours with price less than 1500 EGP |
| `LuxuryHotel` | Hotels with a 5-star rating |
| `AlexandrianLandmark` | Landmarks located in Alexandria |

---

### 2. Object Properties

The ontology contains **10 object properties**.

| Property | Description | Characteristic |
|---|---|---|
| `locatedIn` | Connects a place to its location | Transitive |
| `isInCity` | Connects a landmark to its city | Functional sub-property |
| `isInGovernorate` | Connects a city to its governorate | Functional sub-property |
| `nearTo` | Represents proximity between landmarks | Symmetric |
| `visits` | Connects a tour to landmarks | Inverse property |
| `visitedBy` | Connects landmarks to tours visiting them | Inverse of `visits` |
| `operatedBy` | Connects a tour to its operator | — |
| `guidedBy` | Connects a tour to its guide | — |
| `booksTour` | Connects a tourist to a tour | — |
| `staysAt` | Connects a tourist to a hotel | — |

---

### 3. Data Properties

The ontology contains **13 data properties**.

| Data Property | Description |
|---|---|
| `builtYear` | Construction year |
| `ticketPriceEGP` | Landmark ticket price in EGP |
| `isUNESCOSite` | UNESCO site status |
| `openingHour` | Opening time |
| `population` | City population |
| `areaKm2` | Area in square kilometers |
| `tourPriceEGP` | Tour price in EGP |
| `tourDate` | Tour date |
| `durationHours` | Tour duration |
| `starRating` | Hotel star rating |
| `pricePerNightEGP` | Hotel price per night |
| `nationality` | Person nationality |
| `age` | Person age |

---

### 4. Individuals

The ontology contains **29 individuals** representing entities from Egyptian tourism.

They include:

- Landmarks
- Cities
- Governorates
- Tours
- Hotels
- Tourists
- Tour guides
- Tour operators

The represented locations include Alexandria, Giza, Luxor, and Cairo.

---

### 5. Restrictions

The ontology contains **6 restrictions**.

| Restriction | Description |
|---|---|
| `Landmark ⊑ isInCity exactly 1 City` | Every landmark belongs to exactly one city |
| `Tour ⊑ visits min 1 Landmark` | Every tour visits at least one landmark |
| `Tour ⊑ operatedBy some TourOperator` | Every tour has a tour operator |
| Defined Class 1 | `CheapTour` |
| Defined Class 2 | `LuxuryHotel` |
| Defined Class 3 | `AlexandrianLandmark` |

### Design Note

In OWL 2 DL, a transitive property cannot be functional or used in cardinality restrictions.

To satisfy this constraint, `isInCity` is defined as a functional sub-property of the transitive `locatedIn` property. This allows the ontology to preserve the intended location hierarchy while supporting reasoning.

---

## Competency Questions

The ontology is designed to answer the following questions:

| # | Question |
|---|---|
| 1 | Which landmarks are located in a given governorate? |
| 2 | Which landmarks are located in a given city? |
| 3 | Which tours cost less than 1500 EGP, ordered from cheapest to most expensive? |
| 4 | Which landmarks are near Qaitbay Citadel? |
| 5 | How many landmarks exist in each governorate? |

---

## DL Queries

The following DL Queries demonstrate both asserted and inferred knowledge.

### Query 1 — Landmarks in Alexandria City

```text
Landmark and isInCity value Alexandria_City
```

**Expected type:** Asserted knowledge

---

### Query 2 — Landmarks in Alexandria Governorate

```text
Landmark and locatedIn value Alexandria_Gov
```

**Expected type:** Inferred knowledge through transitivity

---

### Query 3 — Cheap Tours

```text
CheapTour
```

**Expected type:** Inferred membership through the defined class condition.

---

### Query 4 — Landmarks Near Qaitbay Citadel

```text
nearTo value Qaitbay_Citadel
```

**Expected type:** Inferred knowledge through the symmetric property.

---

## SPARQL Queries

### 1. Tours Under 1500 EGP

Returns tours costing less than 1500 EGP, sorted by ascending price.

```sparql
PREFIX : <http://www.semanticweb.org/kbm-team/ontologies/tourism-egypt#>

SELECT ?tour ?price
WHERE {
  ?tour a :Tour ;
        :tourPriceEGP ?price .
  FILTER (?price < 1500)
}
ORDER BY ASC(?price)
```

---

### 2. Number of Landmarks per Governorate

Counts the landmarks associated with each governorate and orders governorates by descending landmark count.

```sparql
PREFIX : <http://www.semanticweb.org/kbm-team/ontologies/tourism-egypt#>

SELECT ?governorate (COUNT(?landmark) AS ?landmarks)
WHERE {
  ?landmark :isInCity ?city .
  ?city :isInGovernorate ?governorate .
  FILTER NOT EXISTS { ?landmark a :Hotel }
}
GROUP BY ?governorate
ORDER BY DESC(?landmarks)
```

---

## How to Open the Ontology

### Requirements

- [Protégé Desktop 5.6.9](https://protege.stanford.edu/software/)
- `tourism.owl`

### Steps

1. Install Protégé Desktop.
2. Open Protégé.
3. Select **File → Open**.
4. Load `tourism.owl`.
5. Navigate to **Reasoner**.
6. Select **HermiT**.
7. Click **Start reasoner**.
8. Switch the class hierarchy from **Asserted** to **Inferred** to explore the inferred knowledge.

<div align="center">

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:1C3554,100:C5A55A&height=3" width="70%" />

</div>

## Repository Structure

```text
tourism-egypt-ontology/
│
├── tourism.owl
│   └── Main ontology file (RDF/XML)
│
├── screenshots/
│   └── Evidence for project rubric items
│
└── report/
    └── Project report (PDF)
```

---

## Team Members

| Team Member | Contribution |
|---|---|
| Osama Abdulhamid | Team Leader — Restrictions, defined classes, reasoner and DL Query |
| Ziad Amr | Class hierarchy and disjointness |
| Ahmed Ashraf | Object properties and property characteristics |
| Omar Mubarak | Data properties and data values |
| Omnia Ayman | Individuals and assertions |
| Ibrahim Galal | SPARQL queries |
| Nadia Salem | Visualization (OntoGraf) and report |

---

## Ontology IRI

```text
http://www.semanticweb.org/kbm-team/ontologies/tourism-egypt
```

<div align="center">

<br/>

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0B132B,50:1C3554,100:C5A55A&height=130&section=footer" width="100%" />

**Tourism in Egypt Ontology**

<sub>Knowledge • Semantics • Discovery</sub>

</div>
