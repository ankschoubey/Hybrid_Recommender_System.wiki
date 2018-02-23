## Read text bellow the image if image is not clear

To get top down view of architecture recommended order for read is:
(1) Generate Defaults 
(2) Dataset.py 
(3) JSON formatter
(4) themoviedb.py 
(5) Hybridization 
(6) Content Based 
(7) Collaborative 
(8) Recommender.py 
(9) Core.py


![](https://i.imgur.com/qGOVaXg.png)

# core.py
=======

includes all helper function that will be used in other modules

- **reverse_argsort**

Returns the indices that would sort an array

in descending order

- **pairwise_cosine**

# generates similarity matrix

// Replacement in progress. That combines

pairwise_cosine and reverse_argsort with

limited data stored in memory at a time.

will be useful for loading larger dataset

- **load_pickle**

- **save_pickle**

- **union**

pass any number of lists are argument and it will return

union of them

# generate_defaults.py
====================

**Used by almost all classes. **

**Gets information** such as

- MySQL Database Connection

- Location of MovieLens Dataset

- API key for The Movie DB

The output is saved in defaults.pickle

# dataset.py
==========

3 classes

- **Database**

Operations like save a dataframe to table,

select query, insert and update query, check if a table exists, check if a specific record in a table excists

- **Movielens_Prepare**

Loads a **extracted movielens dataset into mysql**

- **MovieLens**

**Useless** class. was used to when database was not implemented. Will be soon deleted after removing all references.

# content_based_filtering.py

==============================

- generation of similarity matrix

- save the similarity in database

- find top n similar items for all items and push the prediction to database

- If time a item prediction is needed it will be directly gathered from dataset

_____ Needs little code modification so that generation/saving to database and

getting precomputed values from database are seperate classes. #CleanCode

# collaborative_filtering.py
==========================

One import variable: cf_table which stores names of database tables to be used

2 Classes

- **PrepareCollaborativeFiltering**

Generate similarity matrix, save top n similar users to database, save top n item based

collaborative filtering to database, save top n user based collaborative filtering to database

- **CollaborativeFiltering**

Fetched Item and User based data from database.

One function named **generate_prediction** can be used to get newly computer prediction //to be removed

# hybridization.py

====================

Includes functions to perform different types of Hybridization.

Currently only mixed hybridization is implemented

**Pass multiple lists** to perform the operation

# json_formater.py
============================================================================================================================

After performing all recommender_algorithm the data is passed to this.

deals with getting movie info from database and if info is not available, download the data from API along with image and repeat and generating a JSON output.

Input for recommender is in this form of dictionary:

{

"Popular": [ids of popular movies],

"Because you like this you also like this": [ids of movies]

}

Output is a json with same for and extra key named 

"movies": [] //need a little change

# themoviedb.py
=============

Get information from TheMovieDB API and save return it

# recommender.py
==============

Currently** links all other modules** together

If **for demo** and** testing purposes only**.

While making actual recommendation through website we will be needing separate classes to provide connections.