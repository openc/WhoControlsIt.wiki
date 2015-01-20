First draft of [OWL](http://www.w3.org/TR/owl2-overview/) Ontology, based on article [Every person’s guide to Beneficial Ownership/ company control as data](http://blog.opencorporates.com/2015/01/18/every-persons-guide-to-beneficial-ownership-company-control-as-data/)

Related code available in [whocontrolsit-rdf](https://github.com/elf-pavlik/whocontrolsit-rdf), sample data [on JSON-LD playground](http://bit.ly/1zraoVq)

```ttl
@prefix : <http://ns.whocontrolsit.com/#> .
@prefix owl: <http://www.w3.org/2002/07/owl#> .
@prefix rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#> .
@prefix xsd: <http://www.w3.org/2001/XMLSchema#> .
@prefix rdfs: <http://www.w3.org/2000/01/rdf-schema#> .
@base <http://ns.whocontrolsit.com/#> .

<http://ns.whocontrolsit.com> a owl:Ontology;
  rdfs:comment "A vocabulary for representing beneficial ownership"@en .

:Entity a owl:Class;
  rdfs:comment "Generic top level class for representing business entities"@en .

:Person a owl:Class;
  rdfs:comment "Represents an individual"@en;
  rdfs:subClassOf :Entity .

:Company a owl:Class;
  rdfs:comment "Represents a company"@en;
  rdfs:subClassOf :Entity .

:ControlRelationship a owl:Class;
  rdfs:comment "Generic top level class for representing control relationships"@en;
  rdfs:subClassOf :ControlRelationship .

:Shareholding a owl:Class;
  rdfs:comment "Represents relationship based on holding percentage of shares"@en .
  rdfs:subClassOf :ControlRelationship

:control a owl:ObjectProperty;
  rdfs:comment "Relationship in which the subject has controls"@en;
  rdfs:domain :Entity;
  rdfs:range :ControlRelationship .

:over a owl:ObjectProperty;
  rdfs:comment "Entity, control over which relationship expreses"@en;
  rdfs:domain :ControlRelationship;
  rdfs:range :Entity .

:percentage a owl:DatatypeProperty;
  rdfs:comment "% 0-100"@en;
  rdfs:domain :ControlRelationship;
  rdfs:range xsd:decimal .
```