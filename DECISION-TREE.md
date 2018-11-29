

- Naive Bayes has over other classification algorithms : 
    + its ability to handle an extremely large number of features 
    + it is relative simplicity.
    + Recall = [True Positives/(True Positives + False Negatives)]
    + Precision = [True Positives/(True Positives + False Positives)]


- Scikit-Learn is a machine learning library

- DT is very fast compared to other classification algorithm

- But a small change in the  training data can result in large change in the tree and consequently the final predictions.

- Root / node - condition / leaf - decision

- A decision tree is drawn upside down with its root at the top.

- Which feature to choose and what conditions to use

    + the split that cost least is chosen


- the cost function try to find the most homogeneous branches, or branches having groups with similar responses

- Gini score  G = sum(pk*(1-pk))

    where pk is proportion of same class inputs present in a particular group. 
    With a perfect class purity, pk is either 0 or 1, and G = 0.
    Where as a node having a 50-50 split of classes in a group has the worst purity, pk=0.5 and G=0.5


- Information gain is used to decide which feature to split on at each step.
- Information gain is a statistical property
- The value of information gain should be high.


- Entropy measures the level of impurity in a group of examples. 
  Its value ranges from 0 to 1. 
  Its value is close to 0 if all the example belongs to the same class, i.e there is no randomness
  Its value is close to 1 if the data is split  ted equally into different classes

  Entropy of dataset S:
  Entropy(S) = sum(-p*log(p))

- Information gain = Entropy(parent node) - [AverageEntropy(children)]
   Dataset S, attribute (feature) A,     
    P(v) is the probability of event v
    Gain(S,A) = Entropy(S) - sum(P(v) * Entropy(Sv)) with v in values(A)


- The algorithm is recursive in nature

-  However in real world with millions of data, dividing into pure class is not feasible

- When to stop splitting: 
    > set a mininum number of inputs on each leaf.
    > set a maximum depth of the model
    > tolerate some percentage of impurity.


- pruning : il involves removing the branches that make use of features having low importance.
