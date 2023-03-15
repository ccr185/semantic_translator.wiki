To be able to reason about your models through the backed, it is necessary to have a definition of their semantics. Concretely, the semantics specifies the logical "meaning" of your model, and, in particular, what interests us for this application is that this meaning be executable.

The back-end utilizes several finite-domain constraint solvers to analyze the models and extract information. The exact mechanism for querying your model will be detailed in the [[Writing Queries]] section of this wiki. This guide assumes that the language has already been defined in VariaMos, i.e. it already has an abstract syntax definition.

## Formalizing the modeling language

To begin with it is necessary to determine what the logical semantics of your model are, either by looking for proposals in the literature or by otherwise defining them yourself if you are working with a new/unique/extended language. In particular, these semantics must be expressible in such a way that the logical theory they produce constitutes a constraint satisfaction problem over the finite domain of integers.

Once such a formalization of the language has been constructed, it is possible 