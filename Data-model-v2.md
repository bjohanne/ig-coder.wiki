### Version 2

Version 2 of the data model makes several major changes:

* Supports constitutive as well as regulative statements

* Supports IG Extended features: component-level nesting, Object-Property Hierarchy and Context Taxonomy

* Declarative way of differentiating between statement and component level for the purposes of horizontal nesting: the Junction node type has statement and component level variants

* The Or else component is now a Component type rather than a special node type

* Negation is supported on all nodes, and is now a field on the base node class instead of its own node type

* Object and Context subtypes (direct and indirect object, activation conditions and execution constraints) are unpacked to the same level as the other components, eliminating the Subcomponent node type for the sake of simplicity

![sample_statement_tree_v2](https://github.com/jbog777/ig-coder/blob/561d73cb3c51151d7a60b51ed8bc5c35192228cf/sample_statement_tree_v2.png)

This figure shows a coding of the below institutional statement according to version 2 of the data model. The coding follows IG Extended. The statement exemplifies most features of the data model.

Furthermore, the figure makes the following simplifications:

* In the top-level statement, all optional components are shown, even though the original statement does not have an Or else component.

* Nested statements that have no Activation Conditions or Execution Constraints have those children truncated to a single node labelled Context. The top-level statement shows the correct way.

Node types are color coded according to the key in the figure. The Or else component type is treated specially, having the same color as a Statement Junction, because this component can be seen as a junction between two statements, the monitored statement on the left side and the consequential on the right, joined by an implicit XOR operator. However, the data model finds it more practical to implement as a Component.

### Example statement

«The Program Manager may initiate suspension or revocation proceedings against a certified operation:

(1) When the Program Manager has reason to believe that a certified operation has violated or is not in compliance with the Act or regulations in this part; or

(2) When a certifying agent or a State organic program's governing State official fails to take appropriate action to enforce the Act or regulations in this part.»

### Glossary

**policy** = a written legal document or document of rules

**document** = the class that represents a policy

**statement** = a sentence in a policy that ends with a period

**entry** = the class that represents a statement

**text content** = a field on a node that holds text data extracted from a statement

**Statement** = umbrella term for RegulativeStatement and ConstitutiveStatement (Node types)

**Junction** = umbrella term for StatementJunction, ComponentJunction and PropertyJunction (Node types)

**Context** = umbrella term for ActivationConditions and ExecutionConstraints (Component types)

### Deviations from the IG 2.0 specification and limitations

* When a statement has e.g. multiple Aims, IG 2.0 splits the original statement into two or more statements. However, because such duplication of data is inefficient in a computer system, this data model stores logically combined components within the same statement. Such statements can be split at the time of exporting to shorthand or other formats.
* IG Logico features are not yet supported.
* Polymorphic institutional statements are not yet supported.

### Document

* A complete policy is represented by a Document. It has a field `entries` which is an array of Entries, each representing a statement in that policy. The Entries have a fixed chronological order.

* It holds an `entryMap` which is a mapping of entry IDs to their respective indices in the `entries` array.

* Other fields on a Document are `name`, `description` and `id`.

* All Entry and Node IDs are unique within a Document.

### Entry

* A statement in a policy is represented by an Entry. It has a field `root` which contains the root node of the tree representing that statement.

* It further has a field `original` which contains the raw, unedited text of the statement, and an optional field `rephrased` which holds a rewritten version of the statement.

* Also has a field `document` to hold the ID of the Document it belongs to.

### Node

* Nodes represent and compartmentalize the various elements of a statement: the root statement, nested statements, regulative and constitutive components of those statements, properties of Attributes and Objects as well as logical combinations of those elements.

* All Nodes have the following common fields:
  * `id`: A number unique to the Node within its Document
  * `document`: The ID of the Node's Document
  * `nodeType`: The Node's role in the tree
  * `isNegated`: Whether the Node's meaning is negated (default: false)
  * `contextType`: [Optional] A Context Taxonomy label for the node
  * `parent`: [Optional] The ID of the Node's parent Node, if it has one
  * `createdAt`: The date and time this Node was created - for debugging
  * `updatedAt`: The date and time this Node was last changed - for debugging
  * `children`: An array of Nodes that are this Node's children

The `updatedAt` field is set to the current date when a node's own fields are changed, when a child node is added to it and when a child node is deleted from it.

### Trees

* Valid node types for the root of a tree are Statement and StatementJunction.

* Invalid node types for the root of a tree are Component, ComponentJunction, Property and PropertyJunction.

* Ignoring the existence of Property nodes, all leaf nodes in a tree must be Component nodes and have text content, and only leaf nodes can have text content.

* To read the coded statement, the tree should be traversed depth-first. According to the IG specification, the Object comes directly after the Attribute but you can read the Object after the Aim for the statement to make better sense in English.

### Text content

* If a Component or Property node has text content, it represents a primitive.
* The text content of Junction nodes contains the string from the raw statement that constitutes a logical conjunction or disjunction, usually "and" or "or".
* Component, Property and Junction nodes have a `text` field which must always be defined.
* The `text` field is an object consisting of:
  * `main` - the text that most narrowly fits the Component, Property or Junction, taken directly from the raw statement
  * `prefix` - text from the statement that precedes the main part, e.g. prepositions and articles
  * `suffix` - text from the statement that succeeds the main part, e.g. "suspects (I) *that*"
  * `inferredOrRephrased` - an explicit specification of an inferred Component or Property, a rephrased version of the text in the `main` field, or a combination of both
    * An inferred Component or Property can be empty in the raw text, and can thus be specified explicitly.
    * A common use case for rephrasing text is if the raw text is written in passive voice and the coder rewrites it to be active.
* The existence of text content is determined by whether at least one of the `main` and `inferredOrRephrased` fields is non-empty. This is because an inferred component may be completely absent in the source text, so that `main` is empty and `inferredOrRephrased` is not.
* The `text` field supports two coding states.
  * The `main` OR `inferredOrRephrased` fields are a non-empty string, e.g. `"Program Manager"` for nodes whose content has been coded.
  * The `main` AND `inferredOrRephrased` fields are both an empty string `""` for nodes whose content has not yet been coded.
* Previous versions of the data model supported a third state, "intentionally empty". The empty string was reserved for this state, and the "not yet coded" state was signified by an undefined `main` field. This is no longer the case, as there is no need for this state due to optional components.
* The following exceptions apply: The `main` and `inferredOrRephrased` fields are always empty strings for Component nodes of type ActivationConditions/ExecutionConstraints and Property nodes whose child is a Statement/StatementJunction.
* If the `main` and `inferredOrRephrased` fields are both empty strings, the `prefix` and `suffix` fields are to be ignored.

### Negation

* A Component, Property or Junction node should be marked as negated if its text source in the raw statement indicates a logical negation, or in other words, the text source has a negative meaning.
* The text content of a negated node should retain any negation strings (e.g. "not", "no") from the raw statement.

### Node types

* **Statement**
  * Common base class for RegulativeStatement and ConstitutiveStatement; not to be used directly
  * Can be a root
  * **RegulativeStatement**
    * Represents an regulative statement where DirectObject, IndirectObject, Deontic and Or else are optional
    * Must have exactly eight Component children: Attribute, DirectObject (optional), IndirectObject (optional), Deontic (optional), Aim, ActivationConditions, ExecutionConstraints, OrElse (optional)
	* Optional children must exist but can be empty
  * **ConstitutiveStatement**
    * Represents a constitutive statement where ConstitutingProperties, Modal and Or else are optional
    * Must have exactly seven Component children: ConstitutingProperties (optional), Modal (optional), ConstitutiveFunction, ConstitutedEntity, ActivationConditions, ExecutionConstraints, OrElse (optional)
	* Optional children must exist but can be empty
* **Junction**
  * Represents a logical combination of two elements (nodes)
  * Common base class for StatementJunction, ComponentJunction and PropertyJunction; not to be used directly
  * Has a field `junctionType` that holds a logical operator out of [AND, OR, XOR]
  * Has a field `text` that holds text content
  * Must have exactly two children
  * **StatementJunction**
    * Used for horizontal nesting of statements
    * Each of its children must be of type Statement or StatementJunction, independently of each other
    * Can be a root
  * **ComponentJunction**
    * Used for horizontal nesting of components within a statement
    * Has a field `componentType` that holds one of those listed below; used to pass down component type from ancestor Component node
    * Each of its children must be of type Component or ComponentJunction, independently of each other
    * Cannot be a root
  * **PropertyJunction**
    * Used for horizontal nesting of Property nodes
    * Has a field `isFunctionallyDependent` that is used to pass descendant Property node's state to ancestor Component or Property node
    * Each of its children must be of type Property or PropertyJunction
    * Cannot be a root
* **Component**
  * Represents a component of a regulative or constitutive statement
  * Has a field `text` that holds text content
  * Has a field `componentType` that holds one of those listed below; its component type gives it additional rules that override those on this level
  * If it has text content, it must not have children
  * If it has children, it must not have text content
  * If it has children, all its descendant leaf nodes that do not come from another Statement node or a Property node must be of a component type matching its own. For the purposes of this, ActivationConditions and ExecutionConstraints are not valid component types.
  * Cannot be a root
* **Property**
  * Represents a property or object in the Object-Property Hierarchy
  * Has a field `text` that holds text content
  * Has a field `isFunctionallyDependent` that holds whether or not the property or object this node represents is functionally dependent on its parent
  * Must have either one child or none
  * Its child, if it has one, must be of type Statement, StatementJunction, Property or PropertyJunction
  * If it has text content and a child, the child must be of type Property or PropertyJunction
  * If its child is of another type than Property and PropertyJunction, it must not have text content
  * Cannot be a root

### Component types

**Common:**

* **ActivationConditions**
  * Can have any number of children, including 0
  * Cannot have text content
  * Each of its children must be of type Statement, StatementJunction, Component or ComponentJunction
  * If its child is of type Component, that child must have the component type SimpleContext
* **ExecutionConstraints**
  * Can have any number of children, including 0
  * Cannot have text content
  * Each of its children must be of type Statement, StatementJunction, Component or ComponentJunction
  * If its child is of type Component, that child must have the component type SimpleContext
* **OrElse**
  * Must have either one child or none
  * Cannot have text content
    * EXCEPTION: The above rule is not implemented by the codebase, which treats Or else as able to have text content.
  * Its child, if it has one, must be of type Statement or StatementJunction
  
**Regulative:**

* **Attribute**
  * Must have either one child or none
  * Its child, if it has one, must be of type Statement, StatementJunction or ComponentJunction
  * If it has text content, it can have any number of children if each of them is of type Property or PropertyJunction
* **DirectObject**
  * Must have either one child or none
  * Its child, if it has one, must be of type Statement, StatementJunction or ComponentJunction
  * If it has text content, it can have any number of children if each of them is of type Property or PropertyJunction
* **IndirectObject**
  * Must have either one child or none
  * Its child, if it has one, must be of type Statement, StatementJunction or ComponentJunction
  * If it has text content, it can have any number of children if each of them is of type Property or PropertyJunction
* **Deontic**
  * Cannot have children
  * Must have text content
* **Aim**
  * Must have either one child or none
  * Its child, if it has one, must be of type ComponentJunction

**Constitutive:**

* **ConstitutingProperties**
  * Must have either one child or none
  * Its child, if it has one, must be of type Statement, StatementJunction or ComponentJunction
  * If it has text content, it can have any number of children if each of them is of type Property or PropertyJunction
* **Modal**
  * Cannot have children
  * Must have text content
* **ConstitutiveFunction**
  * Must have either one child or none
  * Its child, if it has one, must be of type ComponentJunction
* **ConstitutedEntity**
  * Must have either one child or none
  * Its child, if it has one, must be of type Statement, StatementJunction or ComponentJunction
  * If it has text content, it can have any number of children if each of them is of type Property or PropertyJunction

**Special:**

* **SimpleContext**
  * Matches the ActivationConditions and ExecutionConstraints types
  * Cannot have children
  * Must have text content

### Context types
Context types are in a hierarchy, although the hierarchy is syntactically inconsequential. They are numerically indexed, and the recurring "Beginning" and "End" types are prefixed with either "t" or "sp" to be distinct.

* Temporal
  * Point in time
    * Beginning
    * End
  * Time frame
  * Frequency
* Spatial
  * Location
    * Beginning
    * End
  * Direction
  * Path
* Domain
* State
* State transition
* Event
* Cause/Reason
* Outcome/Effect
* Procedural order
* Method
  * Means
  * Instrument
* Purpose/Function

### Lists of Context components and Properties
Component nodes of types Attribute, DirectObject, IndirectObject, ConstitutingProperties and ConstitutedEntity can have any number of Property children. Likewise, Component nodes of types ActivationConditions and ExecutionConstraints can have any number of children. These children are implicitly combined with the logical AND operator. Optionally, properties can be coded using PropertyJunction nodes to make the logical combination explicit.

To find the index of such a child, all nodes have a function that takes a node ID and returns the children array index of the child node if it is a child of the current node. This method is preferred to keeping a mapping of IDs to indices on the node itself, because the latter method adds unnecessary data to the document tree.

### Validity of a tree
While a tree is saveable and loadable in any state, in order to export it to another format, the tree's completeness must be validated. Below are the conditions that must be checked for during validation. The rules system is built into the data model and enforces all but the below rules.

* For every node, each of its children must have the node's ID in their `parent` field
* Each leaf node that is not BaseNode must have non-empty text content
* Each Component node whose first child is Property/PropertyJunction must have non-empty text content
* For each Junction node, neither of its children can be BaseNode
* Each TextContent object with empty `main` AND `inferredOrRephrased` fields must also have `prefix`, and `suffix` empty