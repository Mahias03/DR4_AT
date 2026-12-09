# DR4_AT — Engenharia de Prompts para Ciência de Dados

**Autor:** Matheus Afonso  
**Assessment:** 19 exercícios sobre fundamentos de IA generativa, engenharia de prompts, validação, segurança e geração de imagens.

## Estrutura do projeto

```text
DR4_AT/
├── matheus_afonso_DR4_AT.ipynb
├── requirements.txt
├── .env.example
├── .gitignore
├── README.md
├── dados/
│   ├── comentarios_campanha_instagram.csv
│   └── transcricao_video.txt
├── imagens/
│   ├── arquitetura_llm.png
│   └── imagens dos exercícios 17 a 19
└── documentos/
    ├── exercicio_10_nli.ipynb
    ├── matheus_afonso_DR4_AT_respostas.docx
    └── matheus_afonso_DR4_AT_anexo_IA.docx
```

## Configuração e execução

O notebook principal foi desenvolvido no VSCode com Python 3.14 e usa os modelos GPT-OSS 20B e 120B por meio da API da Groq.

No PowerShell, a partir da raiz do projeto:

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
Copy-Item .env.example .env
```

Edite o arquivo `.env` da raiz e preencha `GROQ_API_KEY` com sua própria chave válida. Não compartilhe nem publique esse arquivo.

Para reproduzir o exercício 11, crie um arquivo separado com uma chave exclusivamente fictícia:

```powershell
New-Item -ItemType Directory -Force dados/teste_api | Out-Null
Set-Content -Path dados/teste_api/.env -Value 'API_KEY_TESTE=sk-teste-123' -Encoding ascii
```

Abra `matheus_afonso_DR4_AT.ipynb` no VSCode, selecione o kernel da `.venv` e execute as células na ordem. As chamadas à API dependem da disponibilidade e dos limites do serviço. Os resultados salvos documentam a execução realizada; novas chamadas podem produzir resultados diferentes. A chamada interativa `conversar()` está comentada para não interromper a execução automática. Para testar o diálogo do exercício 16, execute a função manualmente e digite `sair` para encerrar.

## Experimento NLI (exercício 10)

O experimento NLI foi executado separadamente no Google Colab e está em `documentos/exercicio_10_nli.ipynb`, com código, saídas e matriz de confusão. O notebook inclui a instalação de `transformers` e `sentencepiece`; o ambiente Colab utilizado disponibilizou as demais bibliotecas. Em outro ambiente, pode ser necessário instalar também `torch`, `scikit-learn` e `matplotlib`. A execução exige acesso ao modelo do Hugging Face.

## Observações

- Exercício 17: ChatGPT Imagens como alternativa ao DALL·E.
- Exercício 18: Tensor.Art (Z-Image-Turbo-FP8) como alternativa ao Midjourney.
- Exercício 19: Tensor.Art (Stable Diffusion XL 1.0 Base).
- As substituições dos exercícios 17 e 18 dependem da aceitação do professor.
- Os exercícios 14 e 16 registram limitações de fidelidade factual e recuperação de informações. As notícias revisadas são identificadas separadamente das saídas automáticas.
- O `.gitignore` exclui os arquivos `.env` e a `.venv`. Nunca inclua chaves reais no ZIP de entrega.

O documento de respostas e o anexo de utilização de IA complementam os notebooks.
