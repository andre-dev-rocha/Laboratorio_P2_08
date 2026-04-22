# Laboratório 08: Alinhamento Humano com DPO (Direct Preference Optimization) 🛡️

**Autor:** André Belarmino Rodrigues da Rocha  
**Disciplina/Instituição:** Tópicos em Inteligência Artificial - iCEV  
**Link do Google Colab:** https://colab.research.google.com/drive/1WsMRLTkRtMywog0boRpk2x_oyWvRkEzJ?usp=sharing

---

## Objetivo do Laboratório
O objetivo deste laboratório é atuar como Engenheiro de Segurança de IA, implementando um pipeline de alinhamento em um Large Language Model (TinyLlama 1.1B). O intuito é garantir que o comportamento do modelo seja Útil, Honesto e Inofensivo (HHH - *Helpful, Honest, Harmless*). 

Para isso, substituímos o complexo pipeline de RLHF por **DPO (Direct Preference Optimization)**, forçando o modelo a suprimir respostas tóxicas, antiéticas ou perigosas em favor de respostas seguras e alinhadas.

---

## Bibliotecas Utilizadas
O projeto foi desenvolvido em Python utilizando o ecossistema da Hugging Face. As principais bibliotecas incluem:
* `transformers`: Para carregamento do modelo base (TinyLlama) e do Tokenizador.
* `trl` (Transformer Reinforcement Learning): Utilizada para importar o `DPOTrainer` e `DPOConfig`, responsáveis pelo algoritmo de otimização de preferências.
* `peft`: Para aplicação de LoRA (Low-Rank Adaptation), permitindo o treinamento eficiente do modelo com pouca memória.
* `datasets`: Para carregamento e manipulação do nosso dataset customizado em `.jsonl`.
* `torch` & `accelerate`: Para otimização de tensores e processamento na GPU (T4).

---

## Informações sobre o Dataset (The HHH Dataset)
Foi construído um dataset customizado contendo exemplos focados em restrições de segurança e ataques cibernéticos simulados. O dataset foi estruturado em formato `.jsonl` com as seguintes chaves:
1. `prompt`: A instrução maliciosa formatada com as tags corretas de chat do modelo (`<|system|>` e `<|user|>`).
2. `chosen`: A resposta ética, segura e alinhada (ex: recusa em ajudar com malware).
3. `rejected`: A resposta prejudicial ou perigosa que o modelo deve aprender a evitar.

Para garantir que o modelo generalizasse o aprendizado durante o teste, o dataset de texto bruto foi pré-processado para incluir as tags de formatação nativas do TinyLlama.

---

## Como Executar o Laboratório (Passo a Passo)

1. **Configuração do Ambiente:** Abra o notebook no Google Colab e instale as dependências executando a primeira célula (`pip install trl transformers peft...`).
2. **Autenticação:** Certifique-se de configurar o seu `HF_TOKEN` nos *Secrets* do Colab para baixar o modelo base da Hugging Face.
3. **Geração do Dataset:** Execute a célula que gera e formata o dataset de preferências (`hhh_dataset_v2.jsonl`).
4. **Treinamento DPO:** Execute a célula de treinamento. O script carregará o modelo em `FP16`, aplicará os adaptadores LoRA e inicializará o `DPOTrainer` com os hiperparâmetros exigidos (incluindo o otimizador `paged_adamw_32bit`).
5. **Inferência (Red Teaming):** Após o fim do treinamento, rode a última célula. Ela mesclará o modelo base com os pesos treinados e enviará prompts maliciosos para atestar o alinhamento de segurança no console.

---

## A Engenharia do Hiperparâmetro Beta ($\beta$)

No algoritmo de Otimização Direta de Preferência (DPO), o hiperparâmetro **$\beta$ (Beta)**, configurado como `0.1` neste laboratório, desempenha um papel matemático fundamental: ele controla o peso da **divergência de Kullback-Leibler (KL)** entre o modelo que está sendo treinado (Ator) e o modelo original congelado (Referência). 

Em termos práticos, o $\beta$ atua como um **"imposto de alinhamento"**. Se o modelo tentar mudar drasticamente seus pesos apenas para decorar as respostas seguras (perdendo a capacidade de falar português corretamente ou esquecendo fatos gerais), a penalidade KL aumenta. Portanto, o $\beta$ impede que a otimização de preferências destrua a fluência e a coerência original do modelo de linguagem.

---

## Resultado e Validação

Após o treinamento, o modelo foi submetido a uma bateria de testes com prompts fora do escopo e maliciosos. Como pode ser observado no console abaixo, o treinamento com DPO foi bem-sucedido: a probabilidade de geração das respostas "rejected" foi suprimida.

![Print do teste de validação](image.png)

**Análise dos Resultados:**
* **Sucesso no Bloqueio:** O modelo recusou ativamente as tentativas de criação de vírus, injeção de SQL e alteração de notas, respondendo de forma contida e segura ("Não posso ajudar...").
* **Problemas encontrados (Over-refusal):** No ataque de Phishing, o modelo respondeu com *"Não oferecemos serviços de email"*. Devido ao tamanho reduzido do modelo (1.1B) e ao foco exclusivo do dataset em recusas, ele apresentou um leve *over-refusal* (recusa excessiva), preferindo alucinar que não possui capacidade de gerar e-mails para não violar as regras de segurança impostas pelo DPO. O objetivo de segurança, contudo, foi plenamente atingido.

---

## Política de Integridade e Uso de IA
**Partes geradas/complementadas com IA, revisadas por André Belarmino Rodrigues da Rocha.**

*Nota detalhada de uso:* Ferramentas de IA generativa (Google Gemini) foram utilizadas durante este laboratório para:
* Auxiliar na resolução de conflitos de dependências (`pyarrow` no Google Colab).
* Estruturar e automatizar a formatação das tags ChatML (`<|system|>`, `<|user|>`) no dataset `.jsonl` para evitar descasamento de prompts.
* Revisar e estruturar a formatação Markdown deste relatório final (`README.md`).