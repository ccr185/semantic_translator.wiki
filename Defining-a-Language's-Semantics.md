
## Formalizing the modeling language - Introduction

To be able to reason about your models through the backed, it is necessary to have a definition of their semantics. Concretely, the semantics specifies the logical "meaning" of your model, and, in particular, what interests us for this application is that this meaning be executable. The back-end utilizes several finite-domain constraint solvers to analyze the models and extract information. The exact mechanism for querying your model will be detailed in the [[Writing Queries]] section of this wiki.

To begin, it is necessary to determine what the logical semantics of your model are, either by looking for proposals in the literature or by otherwise defining them yourself if you are working with a new/unique/extended language. In particular, these semantics must be expressible in such a way that the logical theory they produce constitutes a constraint satisfaction problem over the finite domain of integers. Your semantics must therefore be based on the abstract syntax of your language, in such a way that your models can then be translated into a logical theory, whose "models" will correspond to satisfying assignments of the variables associated to the abstract syntactic elements of your model.

Once such a formalization of the language has been constructed, it is possible to begin defining the semantics of the language for use by the semantic translator. To do this, your language must first have a complete definition of its abstract syntax within VariaMos. Once this has been done, we can begin associating the semantics to the models.

## An example case - RECOCOS

We will examine the construction of the logical semantics of a complex language, namely the RECOCOS language that is an evolution of the KAOS variant presented in "[Using constraint programming to manage configurations in self-adaptive systems](https://hal.science/docs/00/74/77/23/PDF/CO_COMSI-2012-04-0066.R1_Sawyer-Full-Text.pdf)" by Sawyer et al.

Here is the model reconstructed in VariaMos:
![RECOCOSScreen](https://user-images.githubusercontent.com/91380506/228968696-3b939433-a123-413d-ba4c-b3963aedf0d0.png)

Here is an abbreviated version of the abstract syntax including the primary elements that interest us:
```jsonc
{
  "elements": {
    "Goal": { "properties": [...,{ "name": "Selected", ... }] },
    "Claim": { "properties": [...,{ "name": "Selected", ... }] },
    "SoftGoal": {...},
    "Cardinality": {"properties": [{"name": "From",...},{"name": "To",...}]},
    "SoftInfluence": { "properties": [...,{ "name": "Selected", ... }] },
    "ContextVariable": {"properties": [{"name": "SetValue",...},{"name": "PossibleValues",...}]},
    "Operationalization": { "properties": [...,{ "name": "Selected", ... }] },
  },
  "restrictions": {},
  "relationships": {
    "SubGoal": {..., "source": "Goal", "target": ["Goal"],},
    "SoftGoal_SoftGoal": {...},
    "Claim_SoftGoal": {...},
    "Cardinality_Goal": {...},
    "SoftInfluence_SoftGoal": {...,
      "properties": [{..., "name": "SatisfactionLevel","possibleValues": "--,-,=,+,++"}]},
    "ContextVariable_SoftInfluence": { ..., "properties": [{"name": "Value",...}] },
    "Operationalization_Claim_Goal": {..., "properties": [{"name": "Value", "possibleValues": " ,--,-,=,+,++" }]}
  }
}
```

On the basis of this abstract syntax we can begin to construct the representation of our model in CLIF. Our goal is to provide a representation in logic for each semantically significant element of the model.

## Building the semantics specification JSON

The JSON we must construct is composed of a series of attributes 

