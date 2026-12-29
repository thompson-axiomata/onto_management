# MDS-Onto at a glance

![MDS-Onto overview: Top level; Materials data science](overview.svg)

Drawn from MDS-Onto 0.3.1.77, SDLE Research Center. Counts include imported terms where the release contains them.

## What is inside

| Layer | Parts |
| --- | --- |
| Top level | Continuants (17), Occurrents (6) |
| Materials data science | MaterialProperty (162), Molecule (114), FunctionalGroup (94), ProcessingParameter (89), AnalyticalResult (90), Simulated Quantity Value (75), MaterialComposition (56), MaterialsProcessing (41) |

## Relationships on the map

- MaterialsProcessing → `hasprocessingparameter` → ProcessingParameter

## Try a query

This lists the largest class families. It works in any SPARQL 1.1 tool.

```sparql
# The classes with the most direct subclasses: a quick way to see how an ontology is organized.
PREFIX skos: <http://www.w3.org/2004/02/skos/core#>
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
SELECT ?children (SAMPLE(STR(?l)) AS ?label) ?class WHERE {
  { SELECT ?class (COUNT(DISTINCT ?child) AS ?children) WHERE {
      ?child rdfs:subClassOf ?class FILTER(isIRI(?class) && isIRI(?child))
    } GROUP BY ?class ORDER BY DESC(?children) LIMIT 12 }
  OPTIONAL { ?class rdfs:label|skos:prefLabel ?l FILTER(LANG(?l) = "" || LANGMATCHES(LANG(?l), "en")) }
} GROUP BY ?class ?children ORDER BY DESC(?children) ?class
```

## Browse the graph

[`webvowl/`](webvowl/) holds a static [WebVOWL](https://github.com/VisualDataWeb/WebVOWL) graph of the main terms. It needs no server code. From the repository root:

```bash
python -m http.server -d docs/overview/webvowl 8000
```

Then open <http://localhost:8000>. It also works as it is on GitHub Pages. WebVOWL keeps its MIT license.
