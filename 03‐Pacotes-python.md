
# 📦 Documentação de Pacotes e Dependências

## Visão Geral

O projeto Email Agent Market utiliza um conjunto de pacotes Python cuidadosamente selecionados. Abaixo está a explicação simples de cada um:

---

## 📚 Pacotes Nativos do Python (já vêm instalados)

### **1. `os` e `sys`**
**O que fazem**: 
- `os`: Mexe com arquivos e pastas do computador
- `sys`: Acessa configurações do Python

**No projeto**: Usado para criar pastas, verificar se arquivos existem e controlar o sistema.

### **2. `time`**
**O que faz**: Controla pausas e temporizadores

**No projeto**: Faz o sistema esperar 5 minutos antes de verificar novos emails novamente

### **3. `sqlite3`**
**O que faz**: Banco de dados simples que fica num arquivo só

**No projeto**: Guarda quais emails já foram respondidos e todas as estatísticas do A/B Testing

### **4. `base64`**
**O que faz**: Codifica e decodifica textos

**No projeto**: O Gmail API exige que os emails sejam enviados nesse formato especial

### **5. `re`** (Expressões Regulares)
**O que faz**: Busca padrões em textos

**No projeto**: Extrai o email do cliente de frases como `"João Silva <joao@email.com>"`

### **6. `json`**
**O que faz**: Lê e escreve arquivos no formato JSON

**No projeto**: Guarda as credenciais de acesso ao Gmail

### **7. `logging`**
**O que faz**: Cria registros (logs) do que está acontecendo

**No projeto**: Mostra mensagens no terminal e salva arquivo de log pra debugging

### **8. `random`**
**O que faz**: Gera números aleatórios

**No projeto**: Escolhe aleatoriamente qual modelo de IA vai responder (A/B Testing)

### **9. `threading`**
**O que faz**: Executa várias coisas ao mesmo tempo

**No projeto**: Enquanto uma resposta é enviada, outra já está sendo avaliada em paralelo

### **10. `hashlib`**
**O que faz**: Cria identificadores únicos para textos

**No projeto**: Gera IDs para cada conversa baseado no email do cliente

### **11. `pathlib.Path`**
**O que faz**: Manipula caminhos de arquivos de forma moderna

**No projeto**: Localiza arquivos como `produtos.txt`, `clientes.db` em qualquer sistema

### **12. `datetime` e `timedelta`**
**O que faz**: Trabalha com datas e horas

**No projeto**: 
- `datetime`: Marca quando cada email foi respondido
- `timedelta`: Controla tempo de espera entre respostas (10 minutos)

### **13. `email.mime.text.MIMEText`**
**O que faz**: Cria emails no formato correto

**No projeto**: Monta o email com assunto, destinatário e corpo antes de enviar

### **14. `typing` (Dict, List, Tuple, Any)**
**O que faz**: Ajuda a documentar tipos de dados

**No projeto**: Deixa o código mais organizado, mostrando o que cada função espera receber

### **15. `collections.Counter`**
**O que faz**: Conta quantas vezes algo aparece

**No projeto**: Conta quantas vezes cada modelo de IA foi usado

---

## 🔐 Pacotes do Google (instalação separada)

### **16. `google.oauth2.credentials.Credentials`**
**O que faz**: Gerencia as credenciais de acesso

**No projeto**: Mantém o login no Gmail válido, renovando quando expira

### **17. `google_auth_oauthlib.flow.InstalledAppFlow`**
**O que faz**: Faz a primeira autenticação com o Google

**No projeto**: Abre o navegador pra você autorizar o app a acessar seu Gmail

### **18. `googleapiclient.discovery.build`**
**O que faz**: Cria um cliente para acessar APIs do Google

**No projeto**: Permite enviar comandos como "lista emails não lidos" pro Gmail

### **19. `google.auth.transport.requests.Request`**
**O que faz**: Renova o token de acesso automaticamente

**No projeto**: Se o token expirar, ele consegue um novo sem você precisar logar de novo

---

## 🤖 Pacote de Inteligência Artificial

### **20. `ollama.chat`**
**O que faz**: Conversa com modelos de IA rodando localmente

**No projeto**: É o cérebro do sistema! Gera as respostas personalizadas pros clientes usando modelos como Llama3 e Mistral

---

## 📋 Arquivo `requirements.txt` completo

```txt
# Pacotes Google (obrigatórios)
google-api-python-client
google-auth-httplib2
google-auth-oauthlib

# Ollama - IA Local
ollama
```

---

## 🚀 Como instalar tudo

```bash
# Instalar pacotes Python
pip install google-api-python-client google-auth-httplib2 google-auth-oauthlib ollama

# Instalar Ollama (fora do Python)
# Acesse https://ollama.com/download e baixe para seu sistema
```

---

## 💡 Resumo Rápido

| Pacote | Categoria | Pra que serve? |
|--------|-----------|----------------|
| `os`, `sys`, `pathlib` | Sistema | Mexer com arquivos |
| `time`, `datetime` | Tempo | Controlar intervalos |
| `sqlite3` | Banco | Guardar histórico |
| `logging` | Monitoramento | Registrar atividades |
| `google-*` | Google API | Acessar Gmail |
| `ollama` | IA | Gerar respostas |
| `random` | Utilidade | A/B Testing |
| `threading` | Performance | Processar em paralelo |
