# 🗄️ Classe MLOpsDatabase - O Banco de Dados do Sistema MLOPS

## 🎯 Visão Geral

A classe `MLOpsDatabase` é o **arquivo central** onde todo o conhecimento do sistema é guardado. Pense nela como um **grande gaveteiro de escritório**, onde cada gaveta guarda um tipo específico de informação sobre o funcionamento do sistema.

```python
# O que ela faz:
1. Cria e gerencia todas as tabelas do banco de dados
2. Salva cada resposta gerada pelos modelos
3. Guarda as avaliações do LLM Juiz
4. Mantém estatísticas de uso dos modelos
5. Fornece dados formatados para o dashboard
```

---

## 🏗️ Estrutura do Banco de Dados

### **Arquivo Físico**
```python
self.db_path = config.DB_MLOPS  # "mlops.db"
```
É um único arquivo SQLite que contém **todas as tabelas** do sistema MLOPS.

### **Diagrama das Tabelas**

```
┌─────────────────────────────────────────────────┐
│                mlops.db                         │
├─────────────────────────────────────────────────┤
│                                                 │
│  ┌─────────────────────────────────────────┐    │
│  │        ab_responses                     │    │
│  │  (Todas as respostas geradas)           │    │
│  └─────────────────────────────────────────┘    │
│                      ↑                          │
│                      │ (relacionamento)         │
│                      ↓                          │
│  ┌─────────────────────────────────────────┐    │
│  │      llm_evaluations                    │    │
│  │  (Notas e feedbacks das respostas)      │    │
│  └─────────────────────────────────────────┘    │
│                                                 │
│  ┌─────────────────────────────────────────┐    │
│  │     model_usage_stats                   │    │
│  │  (Quantas vezes cada modelo foi usado)  │    │
│  └─────────────────────────────────────────┘    │
│                                                 │
└─────────────────────────────────────────────────┘
```

---

## 📋 1. Tabela `ab_responses` - Todas as Respostas

### **Estrutura da Tabela**
```sql
CREATE TABLE ab_responses (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    email_id TEXT,              -- ID do email no Gmail
    thread_id TEXT,             -- ID da conversa (agrupa respostas)
    model_used TEXT,            -- Qual modelo gerou a resposta
    response_text TEXT,         -- A resposta em si
    timestamp TEXT,             -- Quando foi gerada
    intention_detected TEXT,    -- Intenções do cliente (JSON)
    customer_email TEXT,        -- Email do cliente
    email_subject TEXT,         -- Assunto do email
    original_email TEXT         -- Email original (resumido)
)
```

### **Exemplo de Registro:**
| id | model_used | intention_detected | customer_email|
|----|------------|--------------------|---------------|
| 42 | llama3 | ["duvida", "pedido"]   |joao@email.com |

### **Por que cada campo existe:**
- **`email_id`**: Evita responder o mesmo email duas vezes
- **`thread_id`**: Agrupa toda uma conversa (vários emails sobre o mesmo assunto)
- **`model_used`**: Saber qual IA respondeu (essencial para A/B Testing)
- **`response_text`**: Guardar a resposta para análise posterior
- **`intention_detected`**: Entender o que o cliente queria
- **`original_email`**: Contexto completo (limitado a 1000 caracteres pra economizar espaço)

---

## ⚖️ 2. Tabela `llm_evaluations` - Avaliações do Juiz

### **Estrutura da Tabela**
```sql
CREATE TABLE llm_evaluations (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    response_id INTEGER,        -- Qual resposta foi avaliada (liga com ab_responses)
    judge_model TEXT,           -- Qual modelo foi o juiz
    overall_score REAL,         -- Nota geral (média)
    clarity_score REAL,         -- Clareza
    accuracy_score REAL,        -- Precisão
    empathy_score REAL,         -- Empatia
    professionalism_score REAL, -- Profissionalismo
    action_score REAL,          -- Ação concreta
    policy_score REAL,          -- Alinhamento com políticas
    feedback_text TEXT,         -- Feedback textual do juiz
    timestamp TEXT              -- Quando foi avaliado
)
```

### **Exemplo de Registro:**
| response_id | overall_score | clarity_score | feedback_text |
|-------------|---------------|---------------|---------------|
| 42 | 92.5 | 95.0 | "Resposta clara e objetiva..." |

### **Relacionamento entre tabelas:**
```python
# A resposta de ID 42 na tabela ab_responses
# Tem uma avaliação na tabela llm_evaluations com response_id = 42
```

---

## 📊 3. Tabela `model_usage_stats` - Estatísticas de Uso

### **Estrutura da Tabela**
```sql
CREATE TABLE model_usage_stats (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    model_name TEXT UNIQUE,     -- Nome do modelo (llama3, mistral, etc)
    usage_count INTEGER,        -- Quantas vezes foi usado
    last_used TEXT              -- Última vez que foi usado
)
```

### **Exemplo de Registro:**
| model_name | usage_count | last_used |
|------------|-------------|-----------|
| llama3 | 157 | 2026-02-21T14:35:22 |
| mistral | 89 | 2026-02-21T13:12:05 |

### **Para que serve:**
- Saber qual modelo está sendo mais usado
- Ver se a distribuição está de acordo com os pesos
- Identificar modelos que podem estar com problemas (muito pouco usados)

---

## 🔍 Índices - Acelerando as Consultas

```sql
CREATE INDEX idx_model_used ON ab_responses(model_used);
CREATE INDEX idx_timestamp ON ab_responses(timestamp);
CREATE INDEX idx_response_id ON llm_evaluations(response_id);
```

**O que são índices?**  
Pense como o **sumário de um livro**: em vez de ler página por página, você vai direto ao assunto.

**O que cada índice acelera:**
- **`idx_model_used`**: Buscas por modelo (ex: "mostre todas respostas do llama3")
- **`idx_timestamp`**: Ordenações por data (ex: "últimas 10 respostas")
- **`idx_response_id`**: Junções entre tabelas (ligar resposta com avaliação)

---

## 🔧 Métodos Principais

### **1. `__init__()` - Inicialização**
```python
def __init__(self):
    self.db_path = config.DB_MLOPS      # "mlops.db"
    self.setup_database()                # Cria as tabelas se não existirem
    self.model_usage_counter = Counter() # Contador em memória (mais rápido)
```

**O que acontece:**
1. Define onde o banco vai ficar
2. Garante que todas as tabelas existem
3. Prepara um contador em memória para acesso rápido

---

### **2. `get_connection()` - Conexão Thread-Safe**
```python
def get_connection(self):
    return sqlite3.connect(self.db_path, check_same_thread=False)
```

**Por que `check_same_thread=False`?**  
Permite que diferentes partes do sistema (threads) acessem o banco ao mesmo tempo sem travarem.

**Cuidado:** Isso exige que a gente mesmo gerencie a concorrência (fechar conexões sempre!)

---

### **3. `save_ab_response()` - Salvando uma Resposta**
```python
def save_ab_response(self, email_data, model_used, response_text, intentions):
    # 1. Gera um thread_id único
    thread_id = hashlib.md5(f"{email_data['remetente']}{email_data['assunto']}".encode()).hexdigest()
    
    # 2. Salva a resposta no banco
    cursor.execute('INSERT INTO ab_responses ...')
    response_id = cursor.lastrowid  # Pega o ID gerado
    
    # 3. Atualiza estatísticas do modelo
    cursor.execute('INSERT OR REPLACE INTO model_usage_stats ...')
    
    # 4. Atualiza contador em memória
    self.model_usage_counter[model_used] += 1
    
    return response_id
```

**Fluxo completo:**
```
Email recebido
    ↓
Modelo gera resposta
    ↓
save_ab_response()
    ↓
├── Gera thread_id
├── Salva no banco
├── Atualiza estatísticas
└── Retorna ID da resposta
    ↓
(Depois) Avaliação vai usar esse ID
```

---

### **4. `save_evaluation()` - Salvando uma Avaliação**
```python
def save_evaluation(self, response_id, scores, feedback):
    cursor.execute('''
        INSERT INTO llm_evaluations 
        (response_id, judge_model, overall_score, ..., feedback_text, timestamp)
        VALUES (?, ?, ?, ..., ?, ?)
    ''', (response_id, ..., feedback, datetime.now().isoformat()))
```

**Importante:** O `response_id` é o mesmo gerado no `save_ab_response()`, criando o vínculo entre resposta e avaliação.

---

### **5. `get_dashboard_data()` - Alimentando o Dashboard**
Este é o método mais complexo, pois coleta dados de várias tabelas e formata tudo para o dashboard.

```python
def get_dashboard_data(self):
    data = {
        'total_responses': 0,         # Total de respostas
        'total_evaluations': 0,       # Total de avaliações
        'model_usage': [],            # Uso por modelo
        'model_distribution': {},     # Distribuição percentual
        'model_stats': [],            # Estatísticas detalhadas
        'top_intentions': [],         # Intenções mais comuns
        'recent_evaluations': [],     # Últimas 10 avaliações
        'score_metrics': {}           # Médias das notas
    }
    
    # ... várias consultas SQL ...
    
    return data
```

### **Cada parte do retorno:**
```python
# Exemplo do que o dashboard recebe:
{
    'total_responses': 246,
    'total_evaluations': 198,
    'model_usage': [
        {'model': 'llama3', 'count': 157, 'last_used': '2026-02-21...'},
        {'model': 'mistral', 'count': 89, 'last_used': '2026-02-21...'}
    ],
    'model_distribution': {
        'llama3': {'count': 157, 'percentage': 63.8},
        'mistral': {'count': 89, 'percentage': 36.2}
    },
    'recent_evaluations': [
        {'score': 92.5, 'feedback': 'Resposta clara...', 'model': 'llama3', 'time': '14:35'},
        ...
    ]
}
```

---

## 🛡️ Tratamento de Erros Robusto

O método `get_dashboard_data()` tem várias camadas de proteção:

```python
try:
    # Tenta fazer as consultas
    cursor.execute('SELECT COUNT(*) FROM ab_responses')
    total_resp = cursor.fetchone()[0]
    
except sqlite3.OperationalError as e:
    # Erro específico do SQLite (tabela não existe, etc)
    config.logger.warning(f"⚠️ Erro no banco: {e}")
    # Continua com dados vazios
    
except Exception as e:
    # Qualquer outro erro
    config.logger.warning(f"⚠️ Erro inesperado: {e}")
    
finally:
    # SEMPRE fecha a conexão
    conn.close()
```

**Seguimos o princípio do:** "É melhor mostrar um dashboard vazio do que quebrar o sistema"

---

## ⚡ Otimizações de Performance

### **1. Contador em Memória**
```python
self.model_usage_counter = Counter()

# Em vez de consultar o banco toda vez:
self.model_usage_counter[model_used] += 1  # Instantâneo

# vs
cursor.execute('SELECT usage_count FROM model_usage_stats...')  # Mais lento
```

### **2. Limite de Tamanho no Email Original**
```python
email_data['corpo'][:1000]  # Só guarda os primeiros 1000 caracteres
```
**Por quê?** Emails podem ser enormes, mas para análise geral os primeiros 1000 caracteres já são suficientes.

### **3. Índices Estratégicos**
As consultas mais frequentes são aceleradas pelos índices criados.

### **4. Conexões Fechadas Imediatamente**
```python
conn.commit()
conn.close()  # Sempre fecha logo após usar
```
Evita "vazamento" de conexões e travamentos.

---

## 📈 Exemplo de Uso Completo

```python
# 1. Inicializa o banco
mlops_db = MLOpsDatabase()

# 2. Salva uma resposta
response_id = mlops_db.save_ab_response(
    email_data=email,
    model_used="llama3",
    response_text="Prezado cliente...",
    intentions=[{"intencao": "duvida"}]
)

# 3. Depois, salva a avaliação
mlops_db.save_evaluation(
    response_id=response_id,
    scores={"overall": 92.5, "clareza": 95.0, ...},
    feedback="Resposta muito boa..."
)

# 4. Pega dados para o dashboard
dashboard_data = mlops_db.get_dashboard_data()
print(f"Total de respostas: {dashboard_data['total_responses']}")
```

---

## 🎯 Resumo das Tabelas

| Tabela | O que guarda | Tamanho esperado | Consultas comuns |
|--------|--------------|-------------------|------------------|
| **ab_responses** | Todas as respostas | MUITAS linhas | Buscas por modelo, contagem total |
| **llm_evaluations** | Avaliações do juiz | MUITAS linhas | Médias, últimas avaliações |
| **model_usage_stats** | Estatísticas de uso | POUCAS linhas (1 por modelo) | Distribuição de uso |

---

## 🔗 Relacionamentos entre Tabelas

```
ab_responses
    │
    │ id (chave primária)
    │
    └──► llm_evaluations.response_id (chave estrangeira)
    
    Cada resposta pode ter UMA avaliação (ou nenhuma, se não avaliada)
```

---

## 💡 Dicas de Consultas Manuais

Se quiser explorar o banco diretamente:

```bash
# Abrir o banco
sqlite3 mlops.db

# Ver todas as tabelas
.tables

# Ver estrutura de uma tabela
.schema ab_responses

# Consultar respostas de um modelo específico
SELECT COUNT(*) FROM ab_responses WHERE model_used = 'llama3';

# Ver média das notas por modelo
SELECT r.model_used, AVG(e.overall_score)
FROM ab_responses r
JOIN llm_evaluations e ON r.id = e.response_id
GROUP BY r.model_used;
```

---

## ⚠️ Possíveis Problemas e Soluções

### **Problema 1: Banco corrompido**
```python
# Solução: O sistema sempre recria as tabelas se não existirem
# Mas dados antigos podem ser perdidos. Faça backups!
```

### **Problema 2: Muitas conexões abertas**
```python
# Solução: Sempre usar try/finally ou with statement
conn = self.get_connection()
try:
    # operações
finally:
    conn.close()
```

### **Problema 3: Lentidão com muitos dados**
```python
# Solução: Os índices ajudam, mas se crescer muito:
# - Limpar dados antigos periodicamente
# - Fazer sumarizações diárias
```

---

## 🏆 Resumo da Classe

| Característica | Descrição |
|---------------|-----------|
| **Função** | Centralizar todos os dados MLOPS |
| **Tecnologia** | SQLite (banco embutido, sem servidor) |
| **Tabelas** | 3 principais + índices |
| **Thread-safe** | Sim (com check_same_thread=False) |
| **Performance** | Índices + cache em memória |
| **Robustez** | Tratamento de erros em todas as consultas |

---

## 🔄 Integração com o Sistema

```
EmailAgent (processa emails)
    ↓
ABTestingSystem (escolhe modelo)
    ↓
MLOpsDatabase.save_ab_response()
    ↓
LLMJudge (avalia resposta)
    ↓
MLOpsDatabase.save_evaluation()
    ↓
DashboardServer.get_dashboard_data()
    ↓
Usuário vê estatísticas
```

---

**Em resumo**: O `MLOpsDatabase` é o **coração de dados** do sistema MLOPS. Tudo que acontece é registrado aqui, e é daqui que o dashboard tira as informações para mostrar o desempenho do sistema! 💾📊✨