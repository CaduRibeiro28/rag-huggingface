# RAG com Hugging Face

Atividade semanal (Sala e Laboratório da Semana #10): exploração da plataforma [Hugging Face](https://huggingface.co/).

**Tópico escolhido:** RAG (Retrieval-Augmented Generation)

## Integrantes

- Carlos Eduardo Ribeiro
- Eduardo Pelluci
- Luigi Molon

## Problema

Modelos de linguagem (LLMs) não conhecem documentos privados ou recentes e, sem uma fonte, tendem a responder de forma genérica ou a inventar informações (alucinação).

## Solução

Uma pequena aplicação de RAG em Python, com modelos do Hugging Face:

1. Uma base de documentos de exemplo (FAQ de uma empresa fictícia, a TechNova).
2. Os documentos e a pergunta viram vetores (embeddings) com `sentence-transformers/paraphrase-multilingual-MiniLM-L12-v2`.
3. Os trechos mais parecidos com a pergunta são recuperados por similaridade do cosseno.
4. Os trechos e a pergunta formam o prompt enviado ao LLM `Qwen/Qwen2.5-0.5B-Instruct`, que gera a resposta.
5. O notebook compara as respostas **sem RAG** e **com RAG**.

Os modelos são pré-treinados e vêm do Hugging Face; nenhum modelo foi treinado do zero.

## Arquivos

| Arquivo | Descrição |
|---|---|
| `rag_huggingface.ipynb` | Notebook com o código da aplicação |
| `slides.pdf` | Apresentação de 3 slides (problema, solução, resultados) |
| `README.md` | Este arquivo |

## Como executar

1. Abra `rag_huggingface.ipynb` no [Google Colab](https://colab.research.google.com/) (File → Upload notebook).
2. Execute todas as células (Runtime → Run all). Uma GPU ajuda, mas não é obrigatória.
3. A primeira execução baixa os modelos do Hugging Face.

Dependências (instaladas na primeira célula): `transformers`, `sentence-transformers`, `torch`, `numpy`.

## Referências

- Lewis, P. et al. (2020). *Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks*. https://arxiv.org/abs/2005.11401
- Hugging Face. Documentação: https://huggingface.co/docs
- Sentence-Transformers: https://www.sbert.net
- Modelo de embeddings: https://huggingface.co/sentence-transformers/paraphrase-multilingual-MiniLM-L12-v2
- Modelo de geração: https://huggingface.co/Qwen/Qwen2.5-0.5B-Instruct
- Ferramentas de IA usadas como apoio na construção do código e do material: Claude (Anthropic).
