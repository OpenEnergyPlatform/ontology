# CIM-OEO Alignment
Files for aligning the terms of the Open Energy Ontology (OEO) with the terms of the Common Information Model (CIM). This ontology alignment is created by NFDI4Energy.

## Terminology Sources

The vocabulary terms and definitions used for this alignment can be found here:
- OEO: <https://openenergyplatform.org/viewer/oeo/>
- CIM: <https://modellen.netbeheernederland.nl/tc57cim/cim17/schema/index.html>

## Notes on Terminology

- mapping vs alignment: We prefer the term *alignment* for the artifacts in this folder, rather than *mapping*. However, as SSSOM uses the term *mapping* in its documentation, we use both interchangeably in this repository in an attempt to reduce confusion when referencing the instructions in the SSSOM documentation.
   - The reason for preferring *alignment* over *mapping* is because the OEO and CIM have very different use cases - OEO is a reference ontology, and CIM is an application ontology. With their substantial differences in scope and usage, a direct, one-to-one mapping of terms between these vocabularies is not possible. What is possible is a looser association of terms, in which multiple CIM terms roughly correlate to a single OEO term at a higher level of abstraction (e.g. the CIM terms "WindGenTurbineType1aIEC", "WindGenTurbineType2IEC", and "WindGenType3IEC" are all related through the predicate `skos:broadMatch` to the OEO term "wind rotor").
