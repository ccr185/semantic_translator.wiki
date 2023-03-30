
## Formalizing the modeling language - Introduction

To be able to reason about your models through the backed, it is necessary to have a definition of their semantics. Concretely, the semantics specifies the logical "meaning" of your model, and, in particular, what interests us for this application is that this meaning be executable. The back-end utilizes several finite-domain constraint solvers to analyze the models and extract information. The exact mechanism for querying your model will be detailed in the [[Writing Queries]] section of this wiki.

To begin, it is necessary to determine what the logical semantics of your model are, either by looking for proposals in the literature or by otherwise defining them yourself if you are working with a new/unique/extended language. In particular, these semantics must be expressible in such a way that the logical theory they produce constitutes a constraint satisfaction problem over the finite domain of integers. Your semantics must therefore be based on the abstract syntax of your language, in such a way that your models can then be translated into a logical theory, whose "models" will correspond to satisfying assignments of the variables associated to the abstract syntactic elements of your model.

Once such a formalization of the language has been constructed, it is possible to begin defining the semantics of the language for use by the semantic translator. To do this, your language must first have a complete definition of its abstract syntax within VariaMos. Once this has been done, we can begin associating the semantics to the models.

## An example case - RECOCOS

We will examine the construction of the logical semantics of a complex language 