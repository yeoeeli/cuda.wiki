### 0_Preparation
  - pip install torch torchvision torchaudio --extra-index-url https://download.pytorch.org/whl/cu116
  - pip install bertopic
  - pip install cuml-cu11 --extra-index-url=https://pypi.nvidia.com

Data spec - refer [here](https://github.com/yeoeeli/nlp_topic_modelling/wiki/2.4_Implementation-(BERTopic)). 

Reference
  - https://medium.com/rapids-ai/faster-topic-modeling-with-bertopic-and-rapids-cuml-5c7559aba898
  - tips on how to make it run faster https://maartengr.github.io/BERTopic/getting_started/tips_and_tricks/tips_and_tricks.html#speed-up-umap

Implementation
```
from bertopic import BERTopic
import json
import cudf
import pandas as pd
from cuml.cluster import HDBSCAN
from cuml.manifold import UMAP

# # df = pd.DataFrame()
df = pd.read_csv('Reviews.csv') 
docs = df.Text.values.tolist()

# Create instances of GPU-accelerated UMAP and HDBSCAN
umap_model = UMAP(n_components=5, n_neighbors=15, min_dist=0.0)
hdbscan_model = HDBSCAN(min_samples=10, gen_min_span_tree=True)

# Pass the above models to be used in BERTopic
topic_model = BERTopic(umap_model=umap_model, hdbscan_model=hdbscan_model)
topics, probs = topic_model.fit_transform(docs)

df_bert = topic_model.get_document_info(docs)
df_bert.to_csv('bertopic_cudf.csv')

```