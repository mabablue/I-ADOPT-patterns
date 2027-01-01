# How to Read and Use I-ADOPT Patterns

## How PATTERNS Relate to Each Other

<img width="1199" height="469" alt="image" src="https://github.com/user-attachments/assets/0544d4e1-c897-46da-9496-6ef6db288b12" />

ontology:
  title: I-ADOPT Pattern Ontology
  namespace: https://w3id.org/iadopt/pattern/
  description: >-
    Variables are decomposed by using one pattern per component role (Property,
    Object of Interest, Matrix), supplemented by Constraint Types where needed.
    Because patterns need to have a persistent identifier with enough metadata
    to be reused, a small ontology is proposed.

tables:
  - id: tab:iadopt-patterns
    title: Decision Tree and Pattern Classes of the I-ADOPT Pattern Ontology
    classes:
      - name: Decision Tree
        abbreviation: DT
        description: >-
          Defines a structured branching structure of questions and conditions
          that guides the selection of an I-ADOPT pattern for a variable.
        parent_class: null

      - name: Pattern
        abbreviation: null
        description: >-
          Defines requirements on the decomposition of a variable according to
          the I-ADOPT Interoperability Framework, as observed across recurring
          variable decompositions.
        parent_class: null

      - name: Matrix Design Pattern
        abbreviation: MDP
        description: >-
          Defines the entity or system structure of the I-ADOPT Matrix component
          as observed across recurring variable decompositions.
        parent_class: Pattern

      - name: Object of Interest Design Pattern
        abbreviation: ODP
        description: >-
          Defines the entity or system structure of the I-ADOPT
          Object-Of-Interest component as observed across recurring variable
          decompositions.
        parent_class: Pattern

      - name: Property Design Pattern
        abbreviation: PDP
        description: >-
          Defines requirements on the I-ADOPT Property component as observed
          across recurring variable decompositions.
        parent_class: Pattern

      - name: Variable Community Pattern
        abbreviation: VCP
        description: >-
          Defines the complete set of human- and machine-readable instructions
          to orchestrate the decomposition of a variable into its I-ADOPT
          components, as practiced within a specific community.
        parent_class: Pattern

      - name: Variable Design Pattern
        abbreviation: VDP
        description: >-
          Defines the complete set of human- and machine-readable instructions
          to orchestrate the decomposition of a variable into its I-ADOPT
          components, as observed across recurring variable decompositions.
        parent_class: Pattern

The **Decision Trees (DT)** guide you to the appropriate **Variable Design Pattern (VDP)**.

A **[Variable Design Pattern (VDP)](https://github.com/mabablue/I-ADOPT-patterns-playground/blob/main/Guide/VDP.md)** acts as the orchestrator. It contains the complete set of instructions for humans and machines to decompose a variable and formally links to:

DTs are provided as plain-text Markdown using Mermaid syntax, allowing GitHub to render the hierarchical trees automatically. Design patterns are published in two formats: Markdown, for human readability and easy cross-linking between associated patterns, and YAML, for improved machine interpretability.

The VDP is described by two different machine-actionable specifications:

* **Variable Design Pattern Schema (VDPS)**: A declarative LinkML-Map specification that describes the shape of a record detailing the existing fields, what kind of value each takes and which are required. It serves as blueprint for subsequent transformation between patterns.
* **SHACL Shapes (VDPC)**: Validates that the instantiated variables conform to the structural rules and constraints of the selected pattern decomposition.

Variable Community Patterns are alternative decompositions as practiced by communities and require a crosswalk between different patterns based on a transformation specification. More details are explained in Chapter 4. Semantic Interoperability.

**Table 2: Specification and Validation Classes of the I-ADOPT Pattern Ontology**

| Class | Description | Parent Class |
| --- | --- | --- |
| Specification | Defines a machine-readable ruleset specifying how to decompose or transform variables within the I-ADOPT Interoperability Framework. | — |
| Transformation Specification (TS) | Defines a LinkML-Map specifying a transformation from one I-ADOPT pattern to another. | Specification |
| Variable Design Pattern Schema (VDPS) | LinkML Schema defining a Variable Design Pattern. | Specification |
| Validation Shape (VS) | Defines a machine-readable set of constraints (such as a SHACL shape) used to validate whether a variable instance conforms to the structure and rules of a Variable Design Pattern. | Specification |


- **Property Design Pattern (PDP)**: Defines requirements on the property being observed or quantified.
- **Object of Interest Design Pattern (ODP)**: Defines the entity or system structure (e.g., single entity, ratio, symmetric/asymmetric system).
- **Matrix Design Pattern (MDP)** *(optional)*: Defines the environmental or embedding matrix context when relevant.
- **Constraint Type (CT)** *(optional)*: Declares required qualifiers or reference points (e.g., reference, spatial, or temporal constraints).
- **[Variable Community Pattern (VCP)](https://github.com/mabablue/I-ADOPT-patterns-playground/blob/main/Guide/VCP.md)** *(optional, domain-specific)*: Specializes or overrules the core VDP according to domain conventions (e.g., atmospheric sciences).
- **[Mapping Rule (MR)](https://github.com/mabablue/I-ADOPT-patterns-playground/blob/main/Guide/MR.md)** *(optional)*: Captures cross-pattern alignments, relationships, or community equivalences (`exactMatch`, `relatedMatch`, etc.).
- **SHACL Shapes (`associated_shacl`)** *(optional)*: Validates that instantiated variables conform to the selected pattern decomposition.
