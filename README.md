# founder-anime-recomendation
Anime AI Finder — финальная версия
Этот ноутбук использует только готовые embeddings из Kaggle Dataset.

В ноутбуке нет:

SentenceTransformer;
pip install;
загрузки модели из интернета;
пересчета embeddings.
Перед запуском подключи Kaggle Dataset через Add Data. В датасете должны быть файлы:

clean_anime_dataset_v2.csv
anime_embeddings_v2.npy
query_queries.csv
query_embeddings.npy
Пользователь выбирает запрос из готового списка по query_id, а система использует заранее рассчитанный embedding этого запроса.
