<h2> RAG Based Sysetm: </h2>
<h3> 1. The Process Start with wispher to mp3 </h3>
<h3> 2. Mp3 to chunks</h3>
<h3> 3. chunks to vector(Embbedding) process through ollama </h3>
<h3> 4. Using Machine learning Cosine similarity</h3>
<h3> 5. After that Use LLm for taking response using prompt</h3>
<h3> 6. Ollama model names "bge-m3" || deepseek-r1 || lama3 || lama3.2 </h3>


 <h2> RAG Based File description:</h2>
 <h3>main.py: it's is original file process embbedding in embbedding.joblib</h3>
 <h3>function.py: it's is secondary file load embbedding and using prompts process get the output through LLM use model and prompt</h3>
