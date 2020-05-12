To generate the data/topics.json file and computate the related topic graph:
```
cd impresso-middle-layer
CHUNK_SIZE=2 DEBUG=impresso/script* npm run update-topics
```
it may take up to 1h as co-occurrence is weighted by topic relevance