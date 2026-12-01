
<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&height=180&color=0:101B32,50:1C3554,100:B99A52&section=header" width="100%" />

<img src="https://readme-typing-svg.demolab.com?font=Montserrat&weight=700&size=32&duration=2500&pause=800&color=D6B96B&center=true&vCenter=true&width=900&height=65&lines=Tourism+in+Egypt+Ontology;Discover+Egypt+Through+Knowledge;Semantic+Web+%7C+OWL+2+%7C+Prot%C3%A9g%C3%A9" alt="Tourism in Egypt Ontology" />

<br/>

<sub>KNOWLEDGE · SEMANTICS · DISCOVERY</sub>

<br/><br/>

<img src="https://img.shields.io/badge/PROJECT-18-B99A52?style=flat-square&labelColor=101B32" />
<img src="https://img.shields.io/badge/OWL-2-75C9C8?style=flat-square&labelColor=101B32" />
<img src="https://img.shields.io/badge/Prot%C3%A9g%C3%A9-5.6.9-A78BFA?style=flat-square&labelColor=101B32" />
<img src="https://img.shields.io/badge/Reasoner-HermiT-69C6A5?style=flat-square&labelColor=101B32" />

<br/><br/>

### Exploring Egyptian Tourism Through Semantic Knowledge

**Knowledge Base Management — Final Project**

</div>

---

## About the Project

An OWL 2 ontology of Egyptian tourism, built in **Protégé 5.6.9** and reasoned with **HermiT**. It describes landmarks, cities, governorates, tours, hotels and the people around them. The reasoner derives facts that nobody typed in, such as which governorate a landmark belongs to.

Final project for the **Knowledge Base Management** course, Faculty of Computers and Information, Helwan National University (Project 18).

<br/>

<div align="center">

<img src="https://img.shields.io/badge/GEOGRAPHY-Cities%20%26%20Governorates-75C9C8?style=flat-square&labelColor=101B32" />
<img src="https://img.shields.io/badge/HERITAGE-Egyptian%20Landmarks-B99A52?style=flat-square&labelColor=101B32" />
<img src="https://img.shields.io/badge/TOURISM-Tours%20%26%20Hotels-A78BFA?style=flat-square&labelColor=101B32" />

</div>

---

## What the Reasoner Infers

<sub>Turning explicit facts into new knowledge through logical reasoning</sub>

Only two facts are asserted: *Qaitbay Citadel is in Alexandria City*, and *Alexandria City is in Alexandria Governorate*. HermiT works out the rest:

<table>
<tr>
<th>Inferred fact</th>
<th>Why</th>
</tr>
<tr>
<td>Qaitbay Citadel <code>locatedIn</code> Alexandria_Gov</td>
<td><code>locatedIn</code> is <b>Transitive</b></td>
</tr>
<tr>
<td>Bibliotheca Alexandrina <code>nearTo</code> Qaitbay Citadel</td>
<td><code>nearTo</code> is <b>Symmetric</b> (asserted in one direction only)</td>
</tr>
<tr>
<td>Qaitbay Citadel <code>visitedBy</code> Alex_Day_Tour</td>
<td><code>visitedBy</code> is the <b>inverse</b> of <code>visits</code></td>
</tr>
<tr>
<td>Alex_Day_Tour and Luxor_Temples_Tour are <code>CheapTour</code></td>
<td>Defined class: tour price &lt; 1500 EGP</td>
</tr>
<tr>
<td>Pyramids_View_Hotel and Nile_View_Hotel_Luxor are <code>LuxuryHotel</code></td>
<td>Defined class: 5-star hotels</td>
</tr>
<tr>
<td>Qaitbay Citadel and Bibliotheca Alexandrina are <code>AlexandrianLandmark</code></td>
<td>Defined class, reached through the transitive chain</td>
</tr>
</table>

---

## Ontology at a Glance

<table>
<tr>
<th>Component</th>
<th>Count</th>
<th>Details</th>
</tr>
<tr>
<td>Classes</td>
<td><b>17 + 3 defined</b></td>
<td><code>Place</code> → <code>Landmark</code> (Temple, Pyramid, Citadel, Museum, Library), <code>City</code>, <code>Governorate</code>, <code>Hotel</code>; <code>Person</code> → <code>Tourist</code>, <code>TourGuide</code>; <code>Tour</code>; <code>TourOperator</code></td>
</tr>
<tr>
<td>Object properties</td>
<td><b>10</b></td>
<td><code>locatedIn</code> (Transitive), <code>isInCity</code> / <code>isInGovernorate</code> (Functional sub-properties), <code>nearTo</code> (Symmetric), <code>visits</code> ↔ <code>visitedBy</code> (inverse pair), <code>operatedBy</code>, <code>guidedBy</code>, <code>booksTour</code>, <code>staysAt</code></td>
</tr>
<tr>
<td>Data properties</td>
<td><b>13</b></td>
<td><code>builtYear</code>, <code>ticketPriceEGP</code>, <code>isUNESCOSite</code>, <code>openingHour</code>, <code>population</code>, <code>areaKm2</code>, <code>tourPriceEGP</code>, <code>tourDate</code>, <code>durationHours</code>, <code>starRating</code>, <code>pricePerNightEGP</code>, <code>nationality</code>, <code>age</code></td>
</tr>
<tr>
<td>Individuals</td>
<td><b>29</b></td>
<td>Landmarks, cities and governorates in Alexandria, Giza, Luxor and Cairo, plus tours, hotels, guides, operators and tourists</td>
</tr>
<tr>
<td>Restrictions</td>
<td><b>6</b></td>
<td><code>Landmark ⊑ isInCity exactly 1 City</code>, <code>Tour ⊑ visits min 1 Landmark</code>, <code>Tour ⊑ operatedBy some TourOperator</code>, and 3 defined classes</td>
</tr>
</table>

<br/>

> <img src="https://img.shields.io/badge/DESIGN%20NOTE-OWL%202%20DL-B99A52?style=flat-square&labelColor=101B32" />
>
> A Transitive property cannot be Functional or used in cardinality restrictions (OWL 2 DL). So `isInCity` is a Functional sub-property of the Transitive `locatedIn`, and the reasoner still completes the chain.

---

## Questions the Ontology Answers

<table>
<tr>
<td width="45"><b>01</b></td>
<td>Which landmarks are in a given governorate?</td>
</tr>
<tr>
<td><b>02</b></td>
<td>Which landmarks are in a given city?</td>
</tr>
<tr>
<td><b>03</b></td>
<td>Which tours cost less than 1500 EGP, cheapest first?</td>
</tr>
<tr>
<td><b>04</b></td>
<td>Which landmarks are near Qaitbay Citadel?</td>
</tr>
<tr>
<td><b>05</b></td>
<td>How many landmarks does each governorate have?</td>
</tr>
</table>

---

## DL Query Examples

<sub>Querying asserted and inferred knowledge</sub>

### Asserted Fact

```text
Landmark and isInCity value Alexandria_City
```

### Inferred Through Transitivity

```text
Landmark and locatedIn value Alexandria_Gov
```

### Inferred Defined Class

```text
CheapTour
```

### Inferred Through Symmetry

```text
nearTo value Qaitbay_Citadel
```

---

## SPARQL Examples

<sub>Query · Filter · Aggregate · Analyze</sub>

### Tours Under 1500 EGP — Cheapest First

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

### Number of Landmarks per Governorate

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

---

## Built With

<div align="center">

<img src="https://img.shields.io/badge/OWL-2%20Ontology-75C9C8?style=for-the-badge&labelColor=101B32" />
<img src="https://img.shields.io/badge/Prot%C3%A9g%C3%A9-5.6.9-A78BFA?style=for-the-badge&labelColor=101B32" />
<img src="https://img.shields.io/badge/HermiT-Reasoner-69C6A5?style=for-the-badge&labelColor=101B32" />
<img src="https://img.shields.io/badge/DL_Query-Reasoning-B99A52?style=for-the-badge&labelColor=101B32" />
<img src="https://img.shields.io/badge/SPARQL-Queries-E6A56B?style=for-the-badge&labelColor=101B32" />

</div>

---

## How to Open It

1. Install [Protégé Desktop 5.6.9](https://protege.stanford.edu/software/).
2. **File → Open** → `tourism.owl`.
3. **Reasoner → HermiT**, then **Reasoner → Start reasoner**.
4. Switch the class hierarchy from **Asserted** to **Inferred**. Inferred facts show with a yellow background.

---

## Repository Structure

```text
tourism.owl      the ontology (RDF/XML)
screenshots/     evidence for every rubric item
report/          project report (PDF)
```

---

## Team

| Member | Part |
|:---|:---|
| Osama Abdulhamid (Team Leader) | Restrictions, defined classes, reasoner and DL Query |
| Ziad Amr | Class hierarchy and disjointness |
| Ahmed Ashraf | Object properties and property characteristics |
| Omar Mubarak | Data properties and data values |
| Omnya Ayman | Individuals and assertions |
| Ibrahim Galal | SPARQL queries |
| Nadia Salem | Visualization (OntoGraf) and report |

---

<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&height=130&color=0:101B32,50:1C3554,100:B99A52&section=footer" width="100%" />

### Discover Egypt. Connect Knowledge. Infer Beyond the Facts.

<br/>

<img src="https://img.shields.io/badge/Knowledge%20Base%20Management-Final%20Project-B99A52?style=for-the-badge&labelColor=101B32" />

<br/><br/>

**Ontology IRI**

`http://www.semanticweb.org/kbm-team/ontologies/tourism-egypt`

<br/>

</div>
