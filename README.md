<div align="center">

<!-- Header Banner -->
<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0B132B,50:1C3554,100:C5A55A&height=200&section=header&text=Tourism%20in%20Egypt%20Ontology&fontSize=38&fontColor=F4E3B2&fontAlignY=38&desc=Discover%20Egypt%20•%20Connect%20Knowledge%20•%20Infer%20Beyond%20the%20Facts&descSize=16&descAlignY=58&descColor=70C1C8" width="100%" />

<!-- Animated Subtitle -->
<img src="https://readme-typing-svg.demolab.com?font=Montserrat&weight=700&size=24&duration=3000&pause=1000&color=D6B96B&center=true&vCenter=true&width=900&height=55&lines=Exploring+Egypt+Through+Semantic+Knowledge;OWL+2+DL+%7C+Prot%C3%A9g%C3%A9+5.6.9+%7C+HermiT+Reasoner;Knowledge+Base+Management+%E2%80%94+Project+18" alt="Tourism in Egypt Ontology" />

<p>
  An <strong>OWL 2</strong> semantic knowledge representation of Egyptian tourism,<br/>
  connecting landmarks, cities, governorates, tours, hotels, guides, operators, and tourists.
</p>

<!-- Tech & Project Badges -->
<p>
  <img src="https://img.shields.io/badge/PROJECT-18-C5A55A?style=for-the-badge&labelColor=0B132B" alt="Project 18" />
  <img src="https://img.shields.io/badge/OWL-2%20DL-70C1C8?style=for-the-badge&labelColor=0B132B" alt="OWL 2" />
  <img src="https://img.shields.io/badge/Prot%C3%A9g%C3%A9-5.6.9-9B8BD5?style=for-the-badge&labelColor=0B132B" alt="Protégé 5.6.9" />
  <img src="https://img.shields.io/badge/Reasoner-HermiT-8FB8D8?style=for-the-badge&labelColor=0B132B" alt="HermiT Reasoner" />
  <img src="https://img.shields.io/badge/Query-SPARQL%20%26%20DL-E2B857?style=for-the-badge&labelColor=0B132B" alt="SPARQL and DL Query" />
</p>

<br/>

<!-- Quick Navigation Pills -->
<p>
  <a href="#-about-the-project"><img src="https://img.shields.io/badge/About-0B132B?style=flat-square&logo=bookstack&logoColor=C5A55A" /></a>
  <a href="#-reasoning--inferred-knowledge"><img src="https://img.shields.io/badge/Reasoning-0B132B?style=flat-square&logo=graphql&logoColor=70C1C8" /></a>
  <a href="#-ontology-overview"><img src="https://img.shields.io/badge/Ontology%20Schema-0B132B?style=flat-square&logo=diagramsdotnet&logoColor=C5A55A" /></a>
  <a href="#-competency-questions"><img src="https://img.shields.io/badge/Competency%20Questions-0B132B?style=flat-square&logo=stackexchange&logoColor=70C1C8" /></a>
  <a href="#-dl--sparql-queries"><img src="https://img.shields.io/badge/DL%20%26%20SPARQL-0B132B?style=flat-square&logo=databricks&logoColor=C5A55A" /></a>
  <a href="#-how-to-open-the-ontology"><img src="https://img.shields.io/badge/Usage%20Guide-0B132B?style=flat-square&logo=openjdk&logoColor=70C1C8" /></a>
  <a href="#-team-members"><img src="https://img.shields.io/badge/Team-0B132B?style=flat-square&logo=githubsponsors&logoColor=C5A55A" /></a>
</p>

</div>

---

## 📊 Ontology at a Glance

<div align="center">

| 🧩 Asserted Classes | 🎯 Defined Classes | 🔗 Object Properties | 🏷️ Data Properties | 🏛️ Individuals | 🛡️ Restrictions |
| :---: | :---: | :---: | :---: | :---: | :---: |
| **`17`** | **`3`** | **`10`** | **`13`** | **`29`** | **`6`** |

</div>

<div align="center">
  <img src="https://capsule-render.vercel.app/api?type=rect&color=0:0B132B,50:C5A55A,100:0B132B&height=2" width="85%" />
</div>

## 📖 About the Project

**Tourism in Egypt Ontology** is an **OWL 2** ontology developed using **Protégé 5.6.9** and validated with the **HermiT reasoner**.

The ontology models core concepts of Egyptian tourism—covering **Alexandria, Giza, Luxor, and Cairo**—by linking landmarks, cities, governorates, tours, hotels, tourists, tour guides, and tour operators into a connected semantic graph capable of inferring implicit knowledge.

| 📋 Project Metadata | Details |
| :--- | :--- |
| **Project Title** | Tourism in Egypt Ontology |
| **Project Number** | `18` |
| **Course** | Knowledge Base Management |
| **Institution** | Faculty of Computers and Information, Helwan National University |
| **Ontology Language** | OWL 2 |
| **Development Tool** | Protégé 5.6.9 |
| **Reasoner** | HermiT |

<div align="center">
  <img src="https://capsule-render.vercel.app/api?type=rect&color=0:0B132B,50:70C1C8,100:0B132B&height=2" width="85%" />
</div>

## 🧠 Reasoning & Inferred Knowledge

One of the primary goals of this ontology is demonstrating how **semantic reasoning** uncovers new facts from asserted axioms and property characteristics (`Transitive`, `Symmetric`, `Inverse`, and `Defined Classes`).

### 📌 Asserted vs. Inferred Flow

```mermaid
flowchart LR
    Q["🏛️ Qaitbay Citadel"] -- "locatedIn (Asserted)" --> AC["🏙️ Alexandria City"]
    AC -- "locatedIn (Asserted)" --> AG["🗺️ Alexandria Governorate"]
    Q -. "locatedIn (Inferred via Transitivity)" .-> AG

    classDef landmark fill:#C5A55A,stroke:#0B132B,stroke-width:2px,color:#0B132B,font-weight:bold
    classDef city fill:#1C3554,stroke:#70C1C8,stroke-width:2px,color:#FFFFFF
    classDef gov fill:#0B132B,stroke:#C5A55A,stroke-width:2px,color:#F4E3B2,font-weight:bold

    class Q landmark
    class AC city
    class AG gov
```

> [!NOTE]
> Only **`Qaitbay Citadel locatedIn Alexandria City`** and **`Alexandria City locatedIn Alexandria Governorate`** are explicitly asserted. The **HermiT** reasoner automatically infers **`Qaitbay Citadel locatedIn Alexandria Governorate`** via the **Transitive** property characteristic.

### ✨ Complete Inference Results (HermiT Reasoner)

| # | Inferred Fact | Reasoning Mechanism | Type |
| :---: | :--- | :--- | :---: |
| **1** | **Qaitbay Citadel** is located in **Alexandria Governorate** | Transitive `locatedIn` | `Property` |
| **2** | **Bibliotheca Alexandrina** is near **Qaitbay Citadel** | Symmetric `nearTo` | `Property` |
| **3** | **Qaitbay Citadel** is visited by **Alex Day Tour** | Inverse of `visits` (`visitedBy`) | `Property` |
| **4** | **Alex Day Tour** is a `CheapTour` | Defined class (`tourPriceEGP < 1500`) | `Class` |
| **5** | **Luxor Temples Tour** is a `CheapTour` | Defined class (`tourPriceEGP < 1500`) | `Class` |
| **6** | **Pyramids View Hotel** is a `LuxuryHotel` | Defined class (`starRating = 5`) | `Class` |
| **7** | **Nile View Hotel Luxor** is a `LuxuryHotel` | Defined class (`starRating = 5`) | `Class` |
| **8** | **Qaitbay Citadel** is an `AlexandrianLandmark` | Location-based class definition | `Class` |
| **9** | **Bibliotheca Alexandrina** is an `AlexandrianLandmark` | Location-based class definition | `Class` |

<div align="center">
  <img src="https://capsule-render.vercel.app/api?type=rect&color=0:0B132B,50:C5A55A,100:0B132B&height=2" width="85%" />
</div>

## 🗺️ Ontology Overview

### Semantic Model Architecture

```mermaid
flowchart TB
    subgraph Geo["🌍 Places & Geography"]
        Place["Place"]
        City["City"]
        Gov["Governorate"]
        Hotel["Hotel"]
        Landmark["Landmark"]
        SubL["Temple • Pyramid • Citadel • Museum • Library"]

        Place --> City
        Place --> Gov
        Place --> Hotel
        Place --> Landmark
        Landmark --> SubL
    end

    subgraph Ops["🧭 Tours & People"]
        Tour["Tour"]
        Operator["TourOperator"]
        Person["Person"]
        Tourist["Tourist"]
        Guide["TourGuide"]

        Person --> Tourist
        Person --> Guide
    end

    Landmark -- "isInCity / locatedIn" --> City
    City -- "isInGovernorate / locatedIn" --> Gov
    Landmark <-- "nearTo (Symmetric)" --> Landmark
    Tour -- "visits / visitedBy" --> Landmark
    Tour -- "operatedBy" --> Operator
    Tour -- "guidedBy" --> Guide
    Tourist -- "booksTour" --> Tour
    Tourist -- "staysAt" --> Hotel

    classDef main fill:#0B132B,stroke:#C5A55A,stroke-width:2px,color:#F4E3B2,font-weight:bold
    classDef sub fill:#1C3554,stroke:#70C1C8,stroke-width:1.5px,color:#FFFFFF
    classDef leaf fill:#243B55,stroke:#C5A55A,stroke-width:1px,color:#F4E3B2

    class Place,Tour,Person,Operator main
    class City,Gov,Hotel,Landmark,Tourist,Guide sub
    class SubL leaf
```

### 1. Classes (`17 Asserted` + `3 Defined`)

<table>
  <tr>
    <th align="left">Main Class</th>
    <th align="left">Subclasses / Scope</th>
  </tr>
  <tr>
    <td><code>Place</code></td>
    <td><code>Landmark</code>, <code>City</code>, <code>Governorate</code>, <code>Hotel</code></td>
  </tr>
  <tr>
    <td><code>Landmark</code></td>
    <td><code>Temple</code>, <code>Pyramid</code>, <code>Citadel</code>, <code>Museum</code>, <code>Library</code></td>
  </tr>
  <tr>
    <td><code>Person</code></td>
    <td><code>Tourist</code>, <code>TourGuide</code></td>
  </tr>
  <tr>
    <td><code>Tour</code></td>
    <td>Tourism tours</td>
  </tr>
  <tr>
    <td><code>TourOperator</code></td>
    <td>Tour operators</td>
  </tr>
</table>

#### 🎯 Defined Classes

| Defined Class | Logical Condition |
| :--- | :--- |
| `CheapTour` | Tours with `tourPriceEGP < 1500` |
| `LuxuryHotel` | Hotels with a `5-star` rating |
| `AlexandrianLandmark` | Landmarks located in Alexandria |

---

### 2. Properties & Restrictions

<details open>
<summary><strong>🔗 Object Properties (10 Properties)</strong></summary>

<br/>

| Property | Description | Characteristic |
| :--- | :--- | :--- |
| `locatedIn` | Connects a place to its location | `Transitive` |
| `isInCity` | Connects a landmark to its city | `Functional` sub-property of `locatedIn` |
| `isInGovernorate` | Connects a city to its governorate | `Functional` sub-property of `locatedIn` |
| `nearTo` | Represents proximity between landmarks | `Symmetric` |
| `visits` | Connects a tour to landmarks | `Inverse` of `visitedBy` |
| `visitedBy` | Connects landmarks to tours visiting them | `Inverse` of `visits` |
| `operatedBy` | Connects a tour to its operator | — |
| `guidedBy` | Connects a tour to its guide | — |
| `booksTour` | Connects a tourist to a tour | — |
| `staysAt` | Connects a tourist to a hotel | — |

</details>

<details>
<summary><strong>🏷️ Data Properties (13 Properties)</strong></summary>

<br/>

| Category | Data Properties |
| :--- | :--- |
| **Landmarks** | `builtYear`, `ticketPriceEGP`, `isUNESCOSite`, `openingHour` |
| **Geography** | `population`, `areaKm2` |
| **Tours** | `tourPriceEGP`, `tourDate`, `durationHours` |
| **Hotels** | `starRating`, `pricePerNightEGP` |
| **People** | `nationality`, `age` |

</details>

<details>
<summary><strong>🛡️ Class Restrictions (6 Restrictions)</strong></summary>

<br/>

| # | Restriction / Axiom | Meaning |
| :---: | :--- | :--- |
| **1** | `Landmark ⊑ isInCity exactly 1 City` | Every landmark belongs to exactly one city |
| **2** | `Tour ⊑ visits min 1 Landmark` | Every tour visits at least one landmark |
| **3** | `Tour ⊑ operatedBy some TourOperator` | Every tour has at least one tour operator |
| **4** | `CheapTour` | Defined class (`tourPriceEGP < 1500`) |
| **5** | `LuxuryHotel` | Defined class (`starRating = 5`) |
| **6** | `AlexandrianLandmark` | Defined class (located in Alexandria) |

</details>

> [!IMPORTANT]
> **OWL 2 DL Design Note:** In OWL 2 DL, a **transitive** property cannot be **functional** or used inside **cardinality restrictions**. To preserve decidability while enforcing `exactly 1 City`, `isInCity` and `isInGovernorate` are modeled as **functional sub-properties** of the transitive `locatedIn` property.

---

### 3. Individuals (`29 Individuals`)

The ontology models **29 individuals** across **Alexandria, Giza, Luxor, and Cairo**, spanning:
`Landmarks` • `Cities` • `Governorates` • `Tours` • `Hotels` • `Tourists` • `Tour Guides` • `Tour Operators`

<div align="center">
  <img src="https://capsule-render.vercel.app/api?type=rect&color=0:0B132B,50:70C1C8,100:0B132B&height=2" width="85%" />
</div>

## ❓ Competency Questions

| # | Question |
| :---: | :--- |
| **CQ1** | Which landmarks are located in a given governorate? |
| **CQ2** | Which landmarks are located in a given city? |
| **CQ3** | Which tours cost less than 1500 EGP, ordered from cheapest to most expensive? |
| **CQ4** | Which landmarks are near Qaitbay Citadel? |
| **CQ5** | How many landmarks exist in each governorate? |

<div align="center">
  <img src="https://capsule-render.vercel.app/api?type=rect&color=0:0B132B,50:C5A55A,100:0B132B&height=2" width="85%" />
</div>

## 🔍 DL & SPARQL Queries

### ⚡ Description Logic (DL) Queries

| Query | Expression | Expected Knowledge Type |
| :--- | :--- | :--- |
| **1. Landmarks in Alexandria City** | `Landmark and isInCity value Alexandria_City` | `Asserted` |
| **2. Landmarks in Alexandria Governorate** | `Landmark and locatedIn value Alexandria_Gov` | `Inferred (Transitivity)` |
| **3. Cheap Tours** | `CheapTour` | `Inferred (Defined Class)` |
| **4. Landmarks Near Qaitbay Citadel** | `nearTo value Qaitbay_Citadel` | `Inferred (Symmetry)` |

### 🔎 SPARQL Queries

<details open>
<summary><strong>1️⃣ Tours Under 1500 EGP (Ordered by Price)</strong></summary>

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

</details>

<details open>
<summary><strong>2️⃣ Number of Landmarks per Governorate</strong></summary>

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

</details>

<div align="center">
  <img src="https://capsule-render.vercel.app/api?type=rect&color=0:0B132B,50:70C1C8,100:0B132B&height=2" width="85%" />
</div>

## 🚀 How to Open the Ontology

### Requirements
- **[Protégé Desktop 5.6.9](https://protege.stanford.edu/software/)**
- **`tourism.owl`**

### Step-by-Step Guide

1. Install and launch **Protégé Desktop 5.6.9**.
2. Go to **File → Open** and select **`tourism.owl`**.
3. Open the **Reasoner** menu from the top toolbar.
4. Select **HermiT**.
5. Click **Start reasoner** (`Ctrl + R` / `Cmd + R`).
6. Switch the **Class Hierarchy** view from **Asserted** to **Inferred** to inspect all derived facts.

> [!TIP]
> After starting **HermiT**, try running the **DL Queries** tab with `CheapTour` or `Landmark and locatedIn value Alexandria_Gov` to see inferred individuals live!

---

## 📁 Repository Structure

```text
tourism-egypt-ontology/
├── 📄 tourism.owl          # Main OWL 2 ontology file (RDF/XML)
├── 🖼️ screenshots/         # Evidence for project rubric items
└── 📑 report/              # Project documentation report (PDF)
```

<div align="center">
  <img src="https://capsule-render.vercel.app/api?type=rect&color=0:0B132B,50:C5A55A,100:0B132B&height=2" width="85%" />
</div>

## 👥 Team Members

| Member | Role & Contribution |
| :--- | :--- |
|  **Osama Abdulhamid** | **Team Leader** — Restrictions, defined classes, reasoner, and DL Query |
|  **Ziad Amr** | Class hierarchy and disjointness |
|  **Ahmed Ashraf** | Object properties and property characteristics |
|  **Omar Mubarak** | Data properties and data values |
|  **Omnya Ayman** | Individuals and assertions |
|  **Ibrahim Galal** | SPARQL queries |
|  **Nadia Salem** | Visualization (OntoGraf) and report |

---

## 🌐 Ontology IRI

```text
http://www.semanticweb.org/kbm-team/ontologies/tourism-egypt
```

<div align="center">

<br/>

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0B132B,50:1C3554,100:C5A55A&height=130&section=footer&text=Tourism%20in%20Egypt%20Ontology&fontSize=22&fontColor=F4E3B2&fontAlignY=65&desc=Knowledge%20%E2%80%A2%20Semantics%20%E2%80%A2%20Discovery&descSize=13&descAlignY=83&descColor=70C1C8" width="100%" />

</div>
