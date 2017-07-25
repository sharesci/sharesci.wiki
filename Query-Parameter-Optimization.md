
# Query weight optimization

## Intro

The search engine has a number of parameters, which we optimize for this
dataset. The title, author, abstract, and full text of each document are stored
and queried separately in the database. When performing a query, the scores for
each sub-document (title, author, etc) are combined using a weighted sum. It is
these weights that are optimized to obtain the best balance for the average
query.

## Optimization

Formally, we define a query function _Q(q; θ)_ that takes a query string _q_
and a set of parameters _θ_ and outputs a set of documents and their
similarity scores. In this case, _θ_ is the set of weights on the title,
author, abstract, and full text field scores. We can optimize _Q_ with respect
to _θ_ using a simple evolutionary algorithm.

Our algorithm starts with a mapping table _M_ that maps a set of queries to
their respective sets of relevant documents, as judged by a human. We
additionally define an _Eval(Q, θ)_ function that returns a fitness score
for a given set of parameters, and a _ChildParameters(θ)_ function that
returns a set of new parameter sets, based on _θ_. Finally, we maintain a
set _S_ of sets of _seed parameters_, which initially contains a single set of
random parameters.

The core algorithm works as follows: For each ![\theta \in S](http://mathurl.com/y9v6qpff.png), we call
_ChildParameters(θ)_, and we put all the resulting child parameters into a
set _C_ of _candidate parameters_. Formally, we write this as:

![C := S \cap \left\{ChildParameters(\theta)\ \forall \theta \in S\right\}](http://mathurl.com/ybo77nxn.png)

Note the initialization of _C_ to _S_. This becomes important when candidates
are being evaluated, as it is possible that no children are better than the seed
parameters, so we must include seed parameters in the evaluation to check.

We then call _Eval(Q, θ)_ for each ![\theta \in C](http://mathurl.com/y9b7soc4.png) and pick the fittest _k_
parameter sets as the new _S_, where _k_ is an integer constant (_k_=3 in the
code). We repeat this process (generating children from _S_, evaluating them,
and picking the fittest _k_) for _N_ iterations (_N_=10 in the code). Finally,
the fittest parameters from the final iteration are the result.

The code for this algorithm can be found in `optimize_query_weights.py`.
