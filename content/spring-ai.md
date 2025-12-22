AI Models - these are algorithms that are designed to process and generate information.

Embedding means converting information ( text/audio/video/image ) into vector representation understandable to the AI model.

Ways to provide an AI model with information that it is not currently trained on include :- 

1. Fine tuning -> involves changing the model "weights".
2. Prompt stuffing -> this involves feeding the model data within the prompt sent to it, challenge here is the model context window as such our "stuffing" should not exceed this limit.
3. Tool calling - this involves providing the model with necessary services access to an external system example a sports api that provides access to real time sport results.

One famous way to do prompt stuffing is via Retrieval Augmented Generation (RAG)

***RAG***

Retrieval Augmented Generation is a case of an ETL pipeline ( Extract, Transform, Load )

Where data is extracted example from documents, then is transformed in this case to vectors and is then loaded when needed.

Big challenge for RAG is in the extraction process, when you think about it, normal text, f randomly split can result into information that is poor. Example a half method implementation from a code base is always never a good information to a model.

 

