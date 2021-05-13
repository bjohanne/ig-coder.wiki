This page documents the first version of our IG data model. Due to comprehensive changes, version 2 is documented [separately](Data-model-v2).

![Sample Statement Tree v1](https://github.com/jbog777/ig-coder/blob/561d73cb3c51151d7a60b51ed8bc5c35192228cf/sample_statement_tree_v1.png)

This illustration is an encoding of the below statement according to our data model. The two main requirements for our data model were that it should be suitable for a graph database and that it should adhere to the latest ABDICO specification as of writing. We decided to take a tree approach due to the nesting capabilities of nADICO/ABDICO.

### Example statement

«The Program Manager may initiate suspension or revocation proceedings against a certified operation:

(1) When the Program Manager has reason to believe that a certified operation has violated or is not in compliance with the Act or regulations in this part; or

(2) When a certifying agent or a State organic program's governing State official fails to take appropriate action to enforce the Act or regulations in this part.»

### Key

**Green**: Norm or Convention node

**Yellow**: Junction node

**Red**: Negation node

**Light blue**: Component node

**Dark blue**: Subcomponent node

**Brown**: Sanction node (not shown)

**[text]**: Component/subcomponent type

**"text"**: Text content of the node

**XOR/OR**: Logical operator of junction node

**NOT**: Logical operator of negation node

### Glossary

**policy** = a written legal document or document of rules

**document** = the class that represents a policy

**statement** = a sentence in a policy

**entry** = the class that represents a statement

**text content** = a property of a node that holds text data extracted from a statement

**N/C** = abbreviation for Norm/Convention

**C/SC** = abbreviation for Component/Subcomponent

### Simplifications in the illustration

* The text content of activation and execution conditions is set to "\*" for no condition (always applies/no restrictions). In the illustration, "no condition" is truncated to "*" on the conditions node itself for simplicity.

* When an Object node only has one child, that child represents the Direct Object and the Indirect is omitted. Also, the Subcomponent node that is normally the left child of the Object node is omitted.

### Document

* A complete policy is represented by a document, holding a forest in which the trees have a fixed chronological order.

* All node IDs are unique within a document.

### Entry

* An entry is represented by a tree which is built from one or more directly related statements in a policy.

* To read the coded statement, the tree should be traversed depth-first. According to the ABDICO specification, however, the Object comes directly after the Attributes, so you can read the Object after the Aim for the statement to make better sense in English.

* The root of a tree can be any node type except Component and Subcomponent.

* In a tree, all leaf nodes must have text content (though a leaf node can have the value "*"), and only leaf nodes can have text content.

* Text content should not contain negation strings ("not", "no"). This is a recommendation rather than a rule for now, because it's difficult to be sure that an occurrence of such a string actually constitutes a negation. For instance, "No." meaning "number" is not a negation. However, there is potential to implement such a rule using NLP.

**Subtrees**

* Norm and Convention (N/C) nodes can be regarded as roots of subtrees within the tree. Such a subtree extends until, but not including, the root’s descendant N/C nodes. Using the illustration as an example, one such subtree starts at the only green (Norm) node and stops after the red (Negation) node. The latter is a leaf node of the subtree. These subtrees correspond to statements or sentence fragments in a policy and are often incomplete in meaning on their own.

**Null vs. empty string**

* In policy coding, null is interpreted as “not yet encoded”, “forgotten to encode” or “not sure how to”. Therefore, null values on properties mean that the property has not yet been set. Empty strings, on the other hand, mean that the property has been set and is intentionally empty. For that reason, a special value "*" is used when the property is not applicable. In this specification, this applies to the text content property of all component types. Text content with value null invalidates the entry, as it is incomplete.

**References**

* Norm, Convention, Component and Subcomponent nodes with text content can refer to another such node within the same tree. This is done by storing the referred node ID in a field on the referring node. The referring node must also have text content, but the text content of the two nodes need not match. The two nodes are considered to represent the same semantic thing, e.g. the same person.

### Node types

* **Norm**
  * Represents an ADIC-statement (with Deontic)
  * The ADIC-statement starts at this node and stops before its descendant Norm or Convention nodes
  * Must have exactly these children: Attributes, Object, Deontic, Aim, Conditions (five Component nodes), where Object can be omitted
  * Can be the root of a tree
* **Convention**
  * Represents an AIC-statement (without Deontic)
  * The AIC-statement starts at this node and stops before its descendant Norm or Convention nodes
  * Must have exactly these children: Attributes, Object, Aim, Conditions (four Component nodes), where Object can be omitted
  * Can be the root of a tree
* **Junction**
  * Represents horizontal nesting
  * Must have exactly two children
  * Each of its children can be any node type except Sanction, independently of each other
  * Must have a logical operator out of [AND, OR, XOR]
  * Can be the root of a tree
* **Negation**
  * Must have exactly one child
  * Has the logical operator NOT
  * Negates the meaning of its child: when parent of a Junction node, turns the meaning of OR into NOR, AND into NAND and XOR into XNOR
  * Its child can be a Junction, Norm or Convention node
  * Can be the root of a tree
* **Sanction**
  * Represents the O in ABDICO, “Or else”, also a type of horizontal nesting
  * Must have exactly two children
  * Differentiates between left and right child
  * Semantically, has the logical operator XOR
  * Left child represents a monitored statement
  * Right child represents a sanction
  * Each of its children can be of type Norm, Convention, Junction or Negation, independently of each other
  * Descendants of a Sanction node above N/C nodes cannot be C/SC nodes
  * If this node appears in a tree, it must be the root
* **Component**
  * Must have a type out of those below and adhere to its rules
  * If it has children, it must not have text content and vice versa
  * If it has children, all its descendant leaf nodes within its N/C subtree must either match its component type or be of a matching subcomponent type
  * When not applicable to the policy, text content must be "*"
* **Subcomponent**
  * Must have a type out of those below and adhere to its rules
  * If it has children, it must not have text content and vice versa
  * If it has children, all its descendant leaf nodes within its N/C subtree must match its subcomponent type
  * When not applicable to the policy, text content must be "*"

### Component types

* **Attributes**
  * Must have either one child or none
  * Its child can be of type Junction, Negation or Convention
  * Grammar: corresponds to the subject of the sentence
* **Object**
  * Cannot have text content
  * Must have exactly these children: Direct, Indirect (two Subcomponent nodes)
  * Its left child represents a Direct object; all this child’s descendant leaf nodes within its N/C subtree must be Subcomponent nodes of type Direct
  * Its right child represents an Indirect object; all this child’s descendant leaf nodes within its N/C subtree must be Subcomponent nodes of type Indirect
  * Grammar: corresponds to the direct and indirect object (obviously)
* **Deontic**
  * Cannot have children
  * Must have text content
  * Grammar: is an auxiliary verb to the principal verb found in the Aim
* **Aim**
  * Must have either one child or none
  * Its child can be of type Junction or Negation
  * Grammar: represents the action of the sentence; contains the principal verb
* **Conditions**
  * Cannot have text content
  * Must have exactly these children: Activation, Execution (two Subcomponent nodes)
  * Grammar: are clauses connected to the primary clause (the other components) by a preposition or subordinating conjunction; modify the primary clause

### Subcomponent types

Types are on the second level; the first level indicates the component type they belong to.

* **Object**
  * **Direct**
  * **Indirect** 
  * Each of the Object subtypes must have exactly one child of type Convention, Junction, Negation or Subcomponent
* **Conditions**
  * **Activation**
  * **Execution**
  * Each of the Condition subtypes must have exactly one child of type Norm, Convention, Junction or Negation


### Deviations from the syntax specification

* Negation nodes (the NOT operator) can only be parent of Junction, Norm or Convention nodes; there is no way to specify negation on the component level (in text content)
* Negation nodes cannot be chained (a Negation node cannot have a Negation node as child)
  * The above two are intended to reduce ambiguity, i.e. reduce the number of possible ways to code the same statement.