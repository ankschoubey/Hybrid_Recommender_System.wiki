## Option One:

1. Use tensors to represent ratings/multi-criteria data.
1. Find similarity matrix between tensors.

[How to calculate the Cosine similarity between two tensors?](https://stackoverflow.com/questions/43357732/how-to-calculate-the-cosine-similarity-between-two-tensors)

## Option Two:

1. Decompose tensor into multiple single criteria matrices. 
1. Find similarity matrix for each single criteria matrix.
1. Average out similarity between each item/user which gives the final multi-criteria.