
<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&height=220&color=0:0B132B,45:1C2541,100:C9A227&text=EGYPT%20TOURISM%20ONTOLOGY&fontColor=F8F0D8&fontSize=38&fontAlignY=38&animation=fadeIn&desc=Knowledge%20%7C%20Semantics%20%7C%20Discovery&descAlignY=58&descSize=18" width="100%" />

<a href="#">
<img src="https://readme-typing-svg.demolab.com?font=Montserrat&weight=700&size=27&duration=2800&pause=900&color=E8C66A&center=true&vCenter=true&width=800&height=60&lines=Tourism+in+Egypt+Ontology;Discover+Egypt+Through+Semantic+Knowledge;OWL+2+%7C+Prot%C3%A9g%C3%A9+%7C+HermiT;From+Asserted+Facts+to+Inferred+Knowledge" alt="Animated title" />
</a>

<br/>

<img src="https://img.shields.io/badge/PROJECT-18-D6B45D?style=for-the-badge&labelColor=0B132B" />
<img src="https://img.shields.io/badge/OWL-2-75C9C8?style=for-the-badge&labelColor=0B132B" />
<img src="https://img.shields.io/badge/PROT%C3%89G%C3%89-5.6.9-A78BFA?style=for-the-badge&labelColor=0B132B" />
<img src="https://img.shields.io/badge/REASONER-HermiT-6EE7B7?style=for-the-badge&labelColor=0B132B" />

<br/><br/>

### 🏛️ Exploring Egyptian Tourism Through Semantic Knowledge

**Knowledge Base Management — Final Project**

Faculty of Computers and Information · Helwan National University

</div>

<br/>

---

<div align="center">

# 🌍 About the Project

</div>

An OWL 2 ontology of Egyptian tourism, built in **Protégé 5.6.9** and reasoned with **HermiT**. It describes landmarks, cities, governorates, tours, hotels and the people around them. The reasoner derives facts that nobody typed in, such as which governorate a landmark belongs to.

Final project for the **Knowledge Base Management** course, Faculty of Computers and Information, Helwan National University (Project 18).

<br/>

<div align="center">

<img src="https://img.shields.io/badge/GEOGRAPHY-Cities%20%26%20Governorates-75C9C8?style=flat-square&labelColor=0B132B" />
<img src="https://img.shields.io/badge/HERITAGE-Egyptian%20Landmarks-D6B45D?style=flat-square&labelColor=0B132B" />
<img src="https://img.shields.io/badge/TOURISM-Tours%20%26%20Hotels-A78BFA?style=flat-square&labelColor=0B132B" />

</div>

---

<div align="center">

# ✨ What the Reasoner Infers

<sub>Turning explicit facts into new knowledge through logical reasoning</sub>

</div>

Only two facts are asserted: *Qaitbay Citadel is in Alexandria City*, and *Alexandria City is in Alexandria Governorate*. HermiT works out the rest:

<table>
<tr>
<th>🔮 Inferred fact</th>
<th>⚡ Why</th>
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

<div align="center">

# 📊 Ontology at a Glance

</div>

<table>
<tr>
<th>Component</th>
<th>Count</th>
<th>Details</th>
</tr>
<tr>
<td>🧩 Classes</td>
<td><b>17 + 3 defined</b></td>
<td><code>Place</code> → <code>Landmark</code> (Temple, Pyramid, Citadel, Museum, Library), <code>City</code>, <code>Governorate</code>, <code>Hotel</code>; <code>Person</code> → <code>Tourist</code>, <code>TourGuide</code>; <code>Tour</code>; <code>TourOperator</code></td>
</tr>
<tr>
<td>🔗 Object properties</td>
<td><b>10</b></td>
<td><code>locatedIn</code> (Transitive), <code>isInCity</code> / <code>isInGovernorate</code> (Functional sub-properties), <code>nearTo</code> (Symmetric), <code>visits</code> ↔ <code>visitedBy</code> (inverse pair), <code>operatedBy</code>, <code>guidedBy</code>, <code>booksTour</code>, <code>staysAt</code></td>
</tr>
<tr>
<td>📝 Data properties</td>
<td><b>13</b></td>
<td><code>builtYear</code>, <code>ticketPriceEGP</code>, <code>isUNESCOSite</code>, <code>openingHour</code>, <code>population</code>, <code>areaKm2</code>, <code>tourPriceEGP</code>, <code>tourDate</code>, <code>durationHours</code>, <code>starRating</code>, <code>pricePerNightEGP</code>, <code>nationality</code>, <code>age</code></td>
</tr>
<tr>
<td>👤 Individuals</td>
<td><b>29</b></td>
<td>Landmarks, cities and governorates in Alexandria, Giza, Luxor and Cairo, plus tours, hotels, guides, operators and tourists</td>
</tr>
<tr>
<td>⚙️ Restrictions</td>
<td><b>6</b></td>
<td><code>Landmark ⊑ isInCity exactly 1 City</code>, <code>Tour ⊑ visits min 1 Landmark</code>, <code>Tour ⊑ operatedBy some TourOperator</code>, and 3 defined classes</td>
</tr>
</table>

<br/>

> <img src="https://img.shields.io/badge/DESIGN%20NOTE-OWL%202%20DL-D6B45D?style=flat-square&labelColor=0B132B" />
>
> A Transitive property cannot be Functional or used in cardinality restrictions (OWL 2 DL). So `isInCity` is a Functional sub-property of the Transitive `locatedIn`, and the reasoner still completes the chain.

---

<div align="center">

# 🔎 Questions the Ontology Answers

</div>

<table>
<tr>
<td align="center">🗺️</td>
<td><b>Geographical Discovery</b></td>
<td>Which landmarks are in a given governorate?</td>
</tr>
<tr>
<td align="center">🏙️</td>
<td><b>City Exploration</b></td>
<td>Which landmarks are in a given city?</td>
</tr>
<tr>
<td align="center">💰</td>
<td><b>Tour Price Analysis</b></td>
<td>Which tours cost less than 1500 EGP, cheapest first?</td>
</tr>
<tr>
<td align="center">📍</td>
<td><b>Nearby Attractions</b></td>
<td>Which landmarks are near Qaitbay Citadel?</td>
</tr>
<tr>
<td align="center">📈</td>
<td><b>Governorate Statistics</b></td>
<td>How many landmarks does each governorate have?</td>
</tr>
</table>

---

<div align="center">

# 🧠 DL Query Examples

<sub>Querying asserted and inferred knowledge</sub>

</div>

### 🟢 Asserted Fact

```text
Landmark and isInCity value Alexandria_City
```

### 🔵 Inferred Through Transitivity

```text
Landmark and locatedIn value Alexandria_Gov
```

### 🟣 Inferred Defined Class

```text
CheapTour
```

### 🟠 Inferred Through Symmetry

```text
nearTo value Qaitbay_Citadel
```

---

<div align="center">

# 💻 SPARQL Examples

<sub>Query · Filter · Aggregate · Analyze</sub>

</div>

### 💰 Tours Under 1500 EGP — Cheapest First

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

### 📊 Number of Landmarks per Governorate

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

<div align="center">

# ⚙️ Built With

</div>

<div align="center">

<img src="https://img.shields.io/badge/OWL-2%20Ontology-75C9C8?style=for-the-badge&labelColor=0B132B" />
<img src="https://img.shields.io/badge/Prot%C3%A9g%C3%A9-5.6.9-A78BFA?style=for-the-badge&labelColor=0B132B" />
<img src="https://img.shields.io/badge/HermiT-Reasoner-6EE7B7?style=for-the-badge&labelColor=0B132B" />
<img src="https://img.shields.io/badge/DL_Query-Reasoning-D6B45D?style=for-the-badge&labelColor=0B132B" />
<img src="https://img.shields.io/badge/SPARQL-Queries-F59E0B?style=for-the-badge&labelColor=0B132B" />

</div>

---

<div align="center">

# 🚀 How to Open It

</div>

1. Install [Protégé Desktop 5.6.9](https://protege.stanford.edu/software/).
2. **File → Open** → `tourism.owl`.
3. **Reasoner → HermiT**, then **Reasoner → Start reasoner**.
4. Switch the class hierarchy from **Asserted** to **Inferred**. Inferred facts show with a yellow background.

---

<div align="center">

# 📁 Repository Structure

</div>

```text
tourism.owl      the ontology (RDF/XML)
screenshots/     evidence for every rubric item
report/          project report (PDF)
```

---

<div align="center">

# 👥 Team

</div>

<table>
<tr>
<th>Member</th>
<th>Part</th>
</tr>
<tr>
<td>🥇 Osama Abdulhamid (Team Leader)</td>
<td>Restrictions, defined classes, reasoner and DL Query</td>
</tr>
<tr>
<td>🧩 Ziad Amr</td>
<td>Class hierarchy and disjointness</td>
</tr>
<tr>
<td>🔗 Ahmed Ashraf</td>
<td>Object properties and property characteristics</td>
</tr>
<tr>
<td>📝 Omar Mubarak</td>
<td>Data properties and data values</td>
</tr>
<tr>
<td>👩‍💻 Omnia Ayman</td>
<td>Individuals and assertions</td>
</tr>
<tr>
<td>🔍 Ibrahim Galal</td>
<td>SPARQL queries</td>
</tr>
<tr>
<td>📊 Nadia Salem</td>
<td>Visualization (OntoGraf) and report</td>
</tr>
</table>

---

<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&height=140&color=0:0B132B,50:1C2541,100:C9A227&section=footer" width="100%" />

### 🏺 Discover Egypt · Connect Knowledge · Infer Beyond the Facts

<img src="https://img.shields.io/badge/Knowledge%20Base%20Management-Final%20Project-D6B45D?style=for-the-badge&labelColor=0B132B" />

<br/><br/>

**Ontology IRI**

`http://www.semanticweb.org/kbm-team/ontologies/tourism-egypt`

<br/>

⭐ **Tourism in Egypt Ontology — Project 18** ⭐

🇪🇬 &nbsp; 🏛️ &nbsp; 🌍 &nbsp; 🧠

</div>
