To ensure minimum consistency, only records with:

- a UOID 
- a "user-generated" date (field "Update")
- a token in ls that corresponds to a WS in herams 

are integrated in HeRAMS dashboards

When several time versions (responses) exist for a given MoSD/HF, the combination of both unique UOID and most relevant "Update" is used to determine which version is intergated in the dashboards

When several time versions exist with the same UOID and the same "Update", then the highest response ID is chosen