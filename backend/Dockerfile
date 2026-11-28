
FROM python:3.13.15-slim

WORKDIR /app

ENV PIP_DEFAULT_TIMEOUT=120 \
    UV_HTTP_TIMEOUT=120 \
    PIP_RETRIES=5

RUN pip install --no-cache-dir --upgrade pip

# 1. Install CPU-only torch first
RUN pip install --no-cache-dir \
    torch \
    --index-url https://download.pytorch.org/whl/cpu

# 2. Copy only requirements.txt first so code edits don't invalidate layer cache
COPY requirements.txt .
RUN pip install --no-cache-dir \
    --extra-index-url https://download.pytorch.org/whl/cpu \
    -r requirements.txt

# 3. Pre-download the embedding model into the image
ENV HF_HOME=/app/huggingface
RUN python -c "\
from langchain_huggingface import HuggingFaceEmbeddings; \
HuggingFaceEmbeddings( \
    model_name='HarishMaths/Hotel-Policy-Embedding', \
    model_kwargs={'device': 'cpu'}, \
    encode_kwargs={'normalize_embeddings': True} \
)"

# 4. Copy your application code last
COPY . .

# Force offline mode at runtime so it uses the cached model
ENV TRANSFORMERS_OFFLINE=1 \
    HF_HUB_OFFLINE=1

EXPOSE 7860

CMD ["gunicorn", "-w", "1", "--timeout", "120", "-b", "0.0.0.0:7860", "app:rag_api"]
