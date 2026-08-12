# 🧪 LAB 10: Construção Interna da Arquitetura Transformer Auto-Regressiva (PyTorch)

## 🎯 Objetivo do Lab
Compreender matematicamente e programaticamente o funcionamento interno dos Transformers implementando o mecanismo de decodificação do zero em PyTorch.

---

## 📋 Pré-requisitos
- Ter concluído *Deep Learning Specialization (Sequence Models)* e *NLP Specialization* (DeepLearning.AI).
- Python 3.10+, PyTorch 2.0+.

---

## 🛠️ O que você deve construir neste Lab:

### Etapa 1: Camadas de Atenção & Embedding
1. Escreva a classe `RotaryPositionalEmbeddings` (RoPE).
2. Escreva a classe `MaskedMultiHeadAttention` garantindo a máscara causal para impedir que o modelo olhe tokens futuros durante o treino/decodificação.

### Etapa 2: Loop de Decodificação Auto-Regressiva
1. Implemente a função `generate(prompt: str, max_tokens: int, temperature: float)` que executa a amostragem token-a-token.

---

## ✅ Critérios de Aceitação & Entrega
- [ ] Código PyTorch sem dependência de Hugging Face `transformers` para as camadas principais.
- [ ] Geração auto-regressiva de tokens funcionando corretamente no teste em console.
