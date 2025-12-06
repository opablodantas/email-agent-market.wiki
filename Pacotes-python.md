# Documentação de Dependências e Pacotes

## Visão Geral das Dependências

Este documento visa detalhar todos os pacotes Python utilizados no projeto Email Agent Market, com suas respectivas justificativas de uso e como cada um contribui para o funcionamento do sistema visando o melhor desempenho possível.

## Sumário de Pacotes por Categoria

| Categoria | Pacotes | Finalidade |
|-----------|---------|------------|
| Core Python | `os`, `sys`, `time`, `sqlite3`, `base64`, `re`, `json`, `logging` | Funcionalidades básicas do sistema |
| Manipulação de Datas | `datetime`, `timedelta` | Controle de tempo e agendamento |
| Sistema de Arquivos | `pathlib`, `Path` | Gerenciamento de arquivos e diretórios |
| Email e MIME | `email.mime.text`, `MIMEText` | Construção de emails |
| Google APIs | `google.oauth2.credentials`, `google_auth_oauthlib.flow`, `googleapiclient.discovery`, `googleapiclient.errors`, `google.auth.transport.requests` | Autenticação e comunicação com Gmail |
| IA/LLM | `ollama` | Interface com modelo de linguagem local |

---

## 🔧 Dependências do Sistema Principal

### **Pacotes Nativos do Python**

#### 1. **`os`** e **`sys`**
```python
import os
import sys
```
**Justificativa**: 
- `os`: Manipulação de caminhos de arquivos, verificação de existência de diretórios, operações do sistema operacional
- `sys`: Acesso a parâmetros de linha de comando e manipulação do interpretador Python, sua colaboração permite que o aplicativo seja executado de forma independente do sistema operacional, manipulando arquivos de configuração e logs.

#### 2. **`time`**
```python
import time
```
**Justificativa**: Controle de pausas entre verificações de email. O pacote ajuda com o loop principal com intervalos configuráveis (`CHECK_INTERVAL = 300s`), evitando sobrecarga da API do Gmail e consumo excessivo de CPU.

#### 3. **`sqlite3`**
```python
import sqlite3
```
**Justificativa**: Banco de dados embutido leve e sem necessidade de servidor
**Contribuição**: 
- Armazena histórico de emails processados
- Evita duplicação de respostas
- Rastreabilidade de atendimentos
- Requer zero configuração adicional

#### 4. **`base64`**
```python
import base64
```
**Justificativa**: Codificação/decodificação de conteúdo de email
**Contribuição**: 
- Decodifica o corpo dos emails recebidos do Gmail API
- Codifica emails para envio via API
- Necessário pelo protocolo MIME do Gmail

#### 5. **`re`** (Expressões Regulares)
```python
import re
```
**Justificativa**: Extração de informações de headers de email
**Contribuição**: 
- Extrai endereço de email do remetente de strings complexas
- Parseia formato: `"Nome do Remetente <email@dominio.com>"`
- Limpeza e validação de dados

#### 6. **`json`**
```python
import json
```
**Justificativa**: Manipulação de arquivos de configuração e tokens
**Contribuição**: 
- Leitura/escrita do `token.json` da autenticação OAuth
- Serialização de credenciais do Google
- Formato padrão para configurações futuras

#### 7. **`logging`**
```python
import logging
```
**Justificativa**: Sistema de logs estruturado para monitoramento
**Contribuição**: 
- Logs em tempo real no console
- Arquivo de logs persistente (`logs.txt`)
- Níveis de severidade (INFO, WARNING, ERROR)
- Debugging em produção

---

### **Pacotes de Data e Hora**

#### 8. **`datetime`** e **`timedelta`**
```python
from datetime import datetime, timedelta
```
**Justificativa**: Controle preciso de tempo e datas
**Contribuição**: 
- `datetime`: Timestamp de processamento de emails
- `timedelta`: 
  - Controle de cooldown entre respostas (`COOLDOWN = 10 minutos`)
  - Verificação de expiração de token
  - Agendamento de verificações

---

### **Pacotes de Sistema de Arquivos**

#### 9. **`pathlib`** e **`Path`**
```python
from pathlib import Path
```
**Justificativa**: Manipulação cross-platform de caminhos de arquivos
**Contribuição**: 
- Criação automática de diretórios
- Verificação de existência de arquivos
- Caminhos relativos/absolutos consistentes
- Substitui `os.path` com API mais moderna

---

### **Pacotes de Email**

#### 10. **`email.mime.text`** e **`MIMEText`**
```python
from email.mime.text import MIMEText
```
**Justificativa**: Construção de emails no formato MIME
**Contribuição**: 
- Cria emails com encoding UTF-8 apropriado
- Adiciona headers necessários (To, Subject)
- Prepara corpo para codificação base64
- Formatação correta para API do Gmail

---

## 🔐 Pacotes de Autenticação Google

### **Google OAuth 2.0**

#### 11. **`google.oauth2.credentials.Credentials`**
```python
from google.oauth2.credentials import Credentials
```
**Justificativa**: Gerenciamento de credenciais OAuth 2.0
**Contribuição**: 
- Carrega token salvo do arquivo `token.json`
- Mantém access token e refresh token
- Gerencia expiração automática

#### 12. **`google_auth_oauthlib.flow.InstalledAppFlow`**
```python
from google_auth_oauthlib.flow import InstalledAppFlow
```
**Justificativa**: Fluxo de autenticação para aplicativos instalados
**Contribuição**: 
- Abre navegador para autenticação do usuário
- Obtém autorização para escopos do Gmail
- Gera tokens iniciais
- Implementa OAuth 2.0 completo

#### 13. **`googleapiclient.discovery.build`**
```python
from googleapiclient.discovery import build
```
**Justificativa**: Cliente para APIs do Google
**Contribuição**: 
- Cria serviço Gmail API autenticado
- Interface com todos os endpoints do Gmail
- Comunicação HTTP com autenticação automática

#### 14. **`googleapiclient.errors.HttpError`**
```python
from googleapiclient.errors import HttpError
```
**Justificativa**: Tratamento de erros da API Google
**Contribuição**: 
- Captura erros HTTP específicos (401, 429, etc.)
- Permite tratamento diferenciado por status code
- Renew automático de token em caso de 401

#### 15. **`google.auth.transport.requests.Request`**
```python
from google.auth.transport.requests import Request
```
**Justificativa**: Objeto de requisição para renovação de token
**Contribuição**: 
- Atualiza access token usando refresh token
- Gerencia automaticamente expiração
- Interface entre credenciais e HTTP

---

## 🤖 Pacotes de Inteligência Artificial

### **Ollama - LLM Local**

#### 16. **`ollama.chat`**
```python
from ollama import chat
```
**Justificativa**: Interface com modelos de linguagem locais
**Contribuição**: 
- Executa modelo Llama3 localmente
- Gera respostas contextualizadas
- Sem custos de API externa
- Privacidade total (dados não saem da máquina)
- Configuração simplificada

---

## 📦 Dependências Indiretas (requirements.txt)

### **Pacotes Adicionais Necessários**

#### 17. **`google-api-python-client`**
```bash
# No requirements.txt
google-api-python-client
```
**Justificativa**: Cliente oficial das APIs Google
**Contribuição**: 
- Comunicação REST com Gmail API
- Serialização/deserialização JSON
- Tratamento de paginação
- Suporte a todos os endpoints

#### 18. **`google-auth-httplib2`**
```bash
google-auth-httplib2
```
**Justificativa**: Adaptador HTTP para autenticação Google
**Contribuição**: 
- Integra autenticação OAuth com httplib2
- Adiciona headers de autorização automaticamente
- Gerencia sessões HTTP

#### 19. **`google-auth-oauthlib`**
```bash
google-auth-oauthlib
```
**Justificativa**: Implementação OAuth para aplicativos instalados
**Contribuição**: 
- Fluxo de autenticação completo
- Armazenamento seguro de tokens
- Renovação automática

#### 20. **`ollama`**
```bash
ollama
```
**Justificativa**: Cliente Python para Ollama
**Contribuição**: 
- Interface simples com servidor Ollama
- Suporte a múltiplos modelos
- Streaming de respostas
- Configuração de parâmetros

---

## 🎯 Arquivo `requirements.txt` Completo

```txt
# Google APIs
google-api-python-client==2.108.0
google-auth-httplib2==0.1.1
google-auth-oauthlib==1.1.0

# Ollama - LLM Local
ollama==0.1.9

# (Opcional, mas recomendado)
python-dotenv==1.0.0  # Para variáveis de ambiente
pytest==7.4.3         # Para testes
black==23.11.0        # Formatação de código
```

---

## 🔄 Fluxo de Dependências no Sistema

```mermaid
graph TD
    A[Email Agent Market] --> B[Google APIs]
    A --> C[Ollama LLM]
    A --> D[SQLite Database]
    
    B --> E[Autenticação OAuth]
    B --> F[Gerenciamento Emails]
    
    C --> G[Geração de Respostas]
    C --> H[Contexto RAG]
    
    D --> I[Histórico Emails]
    D --> J[Controle Duplicidade]
    
    E --> K[token.json]
    F --> L[API Gmail]
    
    G --> M[Modelo Llama3]
    H --> N[Arquivos .txt]
```

---

## ⚠️ Considerações de Versão

### **Compatibilidade Python**
- **Versão mínima**: Python 3.8+
- **Recomendada**: Python 3.11+
- **Testada em**: Ubuntu 22.04, Windows 11, macOS Ventura

### **Dependências Críticas**
1. **Ollama**: Requer servidor Ollama rodando separadamente
   ```bash
   # Instalação pré-requisito
   curl -fsSL https://ollama.com/install.sh | sh
   ollama pull llama3
   ```

2. **Google APIs**: Necessário projeto no Google Cloud Console
   - Gmail API ativada
   - Credenciais OAuth configuradas
   - URIs de redirecionamento definidas

### **Alternativas Consideradas e Rejeitadas**

| Pacote | Alternativa | Por que não usamos |
|--------|-------------|-------------------|
| `requests` | `google-api-python-client` | Cliente Google já lida com autenticação |
| `openai` | `ollama` | Custo, latência, privacidade |
| `postgresql` | `sqlite3` | Complexidade desnecessária para MVP |
| `schedule` | `time.sleep()` | Simplicidade e controle direto |
| `pandas` | Nenhuma | Processamento leve não justifica overhead |

---

## 📈 Escalabilidade de Dependências

### **Para Volumes Maiores**
```python
# Possíveis upgrades futuros
# requirements-upgraded.txt
psycopg2-binary  # PostgreSQL para alta concorrência
redis            # Cache de respostas frequentes
celery           # Processamento assíncrono
fastapi          # API de monitoramento
```

### **Para Produção Enterprise**
```python
# requirements-enterprise.txt
docker           # Containerização
prometheus-client # Métricas
sentry-sdk      # Error tracking
pydantic        # Validação de dados
```

---

## 🛠️ Instalação Simplificada

```bash
# 1. Instalar Python 3.11+
sudo apt update && sudo apt install python3.11 python3-pip

# 2. Clonar repositório
git clone https://github.com/seu-usuario/email-agent-market.git
cd email-agent-market

# 3. Criar ambiente virtual
python3.11 -m venv venv
source venv/bin/activate  # Linux/Mac
# ou venv\Scripts\activate  # Windows

# 4. Instalar dependências
pip install -r requirements.txt

# 5. Instalar Ollama separadamente
# Visite: https://ollama.com/download
ollama pull llama3

# 6. Configurar Google APIs
# Siga guia de autenticação na wiki
```

---

## 🔍 Verificação de Instalação

```python
# script_verificacao.py
import sys
print(f"Python {sys.version}")

try:
    import googleapiclient
    print("✅ Google APIs instalado")
except ImportError:
    print("❌ Google APIs faltando")

try:
    import ollama
    print("✅ Ollama instalado")
except ImportError:
    print("❌ Ollama faltando")
```

---

**Nota Final**: Esta arquitetura de dependências foi cuidadosamente escolhida para balancear:
- **Simplicidade**: Fácil setup e manutenção
- **Custo Zero**: Todas as dependências são gratuitas
- **Privacidade**: Processamento local de dados sensíveis
- **Confiabilidade**: Pacotes maduros e bem mantidos