# 📄 Translator DOCX (Azure Translator + Python)

Projeto em Python para **traduzir automaticamente documentos `.docx`** usando a **API Azure Cognitive Services Translator**.

O script lê um arquivo Word em inglês e gera uma versão traduzida (ex: português brasileiro), mantendo a estrutura básica do documento.

---

## 🚀 Funcionalidades

- ✅ Tradução automática de documentos `.docx`
- ✅ Uso da API oficial do **Azure Translator**
- ✅ Chave da API protegida via `.env`
- ✅ Estrutura simples e organizada
- ✅ Pronto para VS Code

---

## 🛠️ Tecnologias Utilizadas

- Python 3.9+
- requests
- python-docx
- python-dotenv
- Azure Cognitive Services Translator

---

## 📁 Estrutura do Projeto

translator-vscode/
│
├── src/
│ └── main.py
│
├── docs/
│ └── Documento_sem_nome.docx
│
├── .env
├── requirements.txt
└── README.md


---

## ⚙️ Pré-requisitos

- Python instalado (3.9 ou superior)
- Conta no Azure com acesso ao **Translator**
- VS Code (ou outro editor de sua preferência)

---

## 📦 Instalação

### 1️⃣ Clone o repositório
```bash
git clone https://github.com/seu-usuario/seu-repositorio.git
cd translator-vscode

### 2️⃣ Instale as dependências
python -m pip install -r requirements.txt

🔐 Configuração da API (Obrigatório)

Crie um arquivo .env na raiz do projeto:
AZURE_TRANSLATOR_KEY=SUA_CHAVE_AQUI
AZURE_TRANSLATOR_REGION=brazilsouth

⚠️ Nunca compartilhe sua chave de API
Adicione .env ao .gitignore.
▶️ Como executar

No terminal do VS Code:

python src/main.py


Após a execução, um novo arquivo será gerado:

Documento_sem_nome_pt-br.docx

🌎 Idiomas

Por padrão:

Origem: Inglês (en)

Destino: Português do Brasil (pt-br)

Você pode alterar o idioma destino no arquivo main.py:

TARGET_LANGUAGE = "pt-br"


Exemplos:

"es" → Espanhol

"fr" → Francês

"de" → Alemão

📌 Possíveis Melhorias Futuras

🔹 Tradução de tabelas e cabeçalhos

🔹 Detecção automática de idioma

🔹 Interface gráfica

🔹 Suporte a PDF

🔹 Modo linha de comando (CLI)

🔹 API REST (FastAPI / Flask)

👨‍💻 Autor

Desenvolvido por João Manoel
Projeto educacional para estudo de Python + APIs + automação.
