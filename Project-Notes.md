#h2 Data:
The data was generated  by students. We wrote tons and tons of questions that we would ask in the mobile store.
We tagged the data:
I want a Samsung Galaxy S6

Samsung - Brand
Galaxy  - Model
S6 - Version
We also tagged the data with the intent of the query

# Step 1: Building NER
- This was built using MEMM and Viterbi algorithm

# Step 2: Relationship Extractor
- This was using Max-ent Classifier
- This was used to classify a query into different types: that is detect the intent of the user. 

# Step 3: Response Generator
- The output of the NER and the RE were use to query the dataset, and the results were stitched together using a language generation model
- Did basic NLG to generate a Natural language response.

Read up on
1. Max-ent classifier
2. MEMM
3. Viterbi

