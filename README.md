# k-NN Movie Recommender (MovieLens 100K)

A user-based k-nearest-neighbours collaborative filtering recommender written in JavaScript, evaluated against a popularity baseline on the MovieLens 100K dataset.

I built this to find out which part of a neighbour's similarity actually drives recommendation quality: how close two users' ratings are (distance), or how many movies they have both rated (overlap count).

## Result in short

- Overlap count is the dominant signal. Rating distance adds almost nothing once overlap count is included.
- This held on all three standard MovieLens splits (u1, u2, u3).
- The model does **not** beat the popularity baseline on any split. Recall@20 stays below it.

## Method

1. For a target user, find the k = 20 nearest neighbours.
2. Each neighbour contributes a weight to the items they rated 4 or higher.
3. Item scores are summed across all neighbours (sum-pooling), then the top 20 unseen items are recommended.
4. Neighbour weight is varied in three ways:
   - **Distance only:** weight = 5 - d, where d is the RMS rating distance over co-rated movies
   - **Count only:** weight = n, where n is the number of co-rated movies
   - **Combined:** weight = n / (d + eps)

## Evaluation

- Metric: recall@20 on each split's held-out test file
- Relevance threshold: rating >= 4 counts as relevant
- k = 20 neighbours
- Baseline: recommend the most-rated items the user has not already rated

## Results (recall@20)

| Split | Users evaluated | Popularity baseline | Distance only | Count only | Combined (eps = 100) |
| ----- | --------------- | ------------------- | ------------- | ---------- | -------------------- |
| u1    | 456             | 17.68%              | 11.05%        | 13.85%     | 13.87%               |
| u2    | 644             | 20.52%              | 11.60%        | 14.52%     | 14.51%               |
| u3    | 849             | 19.37%              | 11.67%        | 14.94%     | 14.92%               |

On u2, the combined weight plateaus at 14.51 to 14.56% for eps >= 10 and is lower for smaller eps.

## Limitations

- Three splits of one small dataset. No statistical significance test was run, so the differences between weighting schemes are observations, not proven effects.
- The finding applies to this dataset and this distance formula (RMS rating distance). I do not know whether it holds elsewhere.
- I do not yet know **why** overlap count beats rating distance. That is the open question.
- The model is below the popularity baseline, so it should not be treated as a competitive recommender.

## Bugs found and fixed

These changed my early numbers, so they are recorded here:

- An off-by-one error: 1-indexed user IDs from the test file were used as 0-indexed array positions, so the wrong users were compared.
- A test file had been manually edited to keep only rating 5, so early results were measured at threshold 5 instead of the standard threshold 4.
- The eps-weighted score was computed but never read, so eps had no effect on the first eps sweep.
- Scoring was tie-blind: items rated identically by one neighbour received identical scores. Sum-pooling across neighbours fixed this and also removed duplicate items.

## Project structure

- The data parser and the model are separate JavaScript projects.
- The parser serves parsed data from an Express endpoint, cached in memory.
- The model polls that endpoint every n seconds.

## How to run

TODO: add the install and run commands for the parser and the model.
(See model/package.json >> scripts, start the encoder/dataset_parser (after installing the ))

1. Load the ml-100k dataset
2. Start the encoder/dataset_parser
3. Go to '''model''' directory
4. run '''npm run startML''' to start the model
5. run '''npm run stopML''' to stop the model
6. run '''npm run getRec''' to get recommendations

See model/package.json >> scripts for all scripts

## Dataset

MovieLens 100K from GroupLens. Download it from the official GroupLens site and place the u1, u2 and u3 base and test files where the parser expects them.

## License

MIT
