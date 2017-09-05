
## Intro

The search engine has a number of parameters, which we optimize for our
dataset. The title, author, abstract (or journal for the Cranfield dataset), and full text of each document are stored
and queried separately in the database. When performing a query, the scores for
each sub-document (title, author, etc) are combined using a weighted sum. It is
these weights that are optimized to obtain the best balance for the average
query.

The code for weight optimization is in `sharesci/script/custom_search/optimize_query_weights.py`.

## Optimization

The code for this algorithm can be found in `optimize_query_weights.py`.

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


### The Eval function

To evaluate the fitness of a given set of parameters θ, we first run _Q(q; θ)_ for each query _q_ in the mapping set _M_ and take the top 20 results of each. For each query, we take the sum of 1/0 whether the result is relevant (i.e. 1 if relevant, 0 if not) divided by the square root of its position in the results list. For example, if we find that for query _q1_ the results 1, 4, and 5 are judged as relevant, then score of _q1_ is (1/1 + ½ + 1/sqrt(5))~=1.94. We sum these scores over each query to obtain the fitness score. In essence, the score represents what is more commonly referred to as the _recall_, the number of correct answers given, regardless of how many false positives appear in the results. We do not measure the _precision_, which does penalize false positives, because we do not know with certainty that our judged results represent _all_ the relevant answers to a query from our dataset, simply because our dataset is so large.


### The ChildParameters function

We use a very simple approach to generate child parameters. Given a set of parameters _θ_, each individual weight _w_ is adjusted according to the rule _w_ = _w + random(-η, η) * w_, where _η_ is the step size, equal to 0.3 in our code. Adjusting all the weights of _θ_ in this way produces one set of child parameters, and we repeat this process on _θ_ five times to obtain a set of sets of child parameters.
