
# Query weight optimization

## Intro

The search engine has a number of parameters, which we optimize for this
dataset. The title, author, abstract, and full text of each document are stored
and queried separately in the database. When performing a query, the scores for
each sub-document (title, author, etc) are combined using a weighted sum. It is
these weights that are optimized to obtain the best balance for the average
query.

## Optimization

Formally, we define a query function $Q(q; \theta)$ that takes a query string $q$
and a set of parameters $\theta$ and outputs a set of documents and their
similarity scores. In this case, $theta$ is the set of weights on the title,
author, abstract, and full text field scores. We can optimize $Q$ with respect
to $\theta$ using a simple evolutionary algorithm.

Our algorithm starts with a mapping table $M$ that maps a set of queries to
their respective sets of relevant documents, as judged by a human. We
additionally define an $Eval(Q, \theta)$ function that returns a fitness score
for a given set of parameters, and a $ChildParameters(\theta)$ function that
returns a set of new parameter sets, based on $\theta$. Finally, we maintain a
set $S$ of sets of _seed parameters_, which initially contains a single set of
random parameters.

The core algorithm works as follows: For each $\theta \in S$, we call
$ChildParameters(\theta)$, and we put all the resulting child parameters into a
set $C$ of _candidate parameters_. Formally, we write this as:

![equation](http://mathurl.com/render.cgi?C%20%3A%3D%20S%20%5Ccap%20%5Cleft%5C%7BChildParameters%28%5Ctheta%29%5C%20%5Cforall%20%5Ctheta%20%5Cin%20S%5Cright%5C%7D%5Cnocache)

Note the initialization of $C$ to $S$. This becomes important when candidates
are being evaluated, as it is possible that no children are better than the seed
parameters, so we must include seed parameters in the evaluation to check.

We then call $Eval(Q, \theta)$ for each $\theta \in C$ and pick the fittest $k$
parameter sets as the new $S$, where $k$ is an integer constant ($k=3$ in the
code). We repeat this process (generating children from $S$, evaluating them,
and picking the fittest $k$) for $N$ iterations ($N=10$ in the code). Finally,
the fittest parameters from the final iteration are the result.

The code for this algorithm can be found in `optimize_query_weights.py`.
