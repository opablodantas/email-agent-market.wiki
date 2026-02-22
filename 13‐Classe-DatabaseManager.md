
# 💾 Classe DatabaseManager - O Bloco de Notas do Sistema

## 🎯 Visão Geral

A classe `DatabaseManager` é o **bloco de notas permanente** do sistema. Pense nela como uma **agenda que nunca esquece** - ela guarda o registro de todos os emails que já foram respondidos para que o sistema nunca responda a mesma pessoa duas vezes sobre o mesmo assunto.

```python
# O que ela faz:
1. Gerencia um arquivo de banco de dados SQLite
2. Cria automaticamente a tabela de emails processados
3. Fornece conexões seguras para outras classes usarem
4. Mantém histórico permanente de todos os atendimentos
```

---

## 📝 Por que precisamos de um banco de dados?

### **Problema que resolve:**
```python
# Sem banco de dados:
Cliente envia email → Sistema responde ✅
Cliente reenvia o MESMO email → Sistema responde DE NOVO! ❌
Cliente fica: "Por que responderam duas vezes?"
Sistema: "Não lembro que já respondi..."

# Com banco de dados:
Cliente envia email → Sistema responde ✅
                      → Anota: "Email ID 123 já foi respondido"
Cliente reenvia o MESMO email → Sistema consulta: "Já respondi esse?"
                               → "Sim, ID 123 já está na agenda"
                               → IGNORA o email ❌ (não responde de novo)
Cliente fica: "Ah, já responderam, tudo certo"
```

### **Analogia do mundo real:**
É como uma **lista de tarefas concluídas**:
- O gestor pede para você fazer uma tarefa e após faze-la, você risca da lista
- No dia seguinte, o mesmo gestor esquece que pedir para você fazer a tarefa e pede pra fazer a mesma tarefa
- Você olha a lista e vê que já fez
- Não precisa fazer de novo!

---

## 🏗️ Estrutura da Classe

```python
class DatabaseManager:
    def __init__(self, db_path):
        # Prepara o bloco de notas
        
    def get_connection(self):
        # Abre o bloco de notas para escrever/ler
        
    def ensure_tables(self):
        # Cria a página certa no bloco de notas
```

---

## 🔧 1. Método `__init__()` - Preparando o Bloco de Notas

```python
def __init__(self, db_path):
    self.db_path = db_path        # Onde fica o bloco de notas
    self.ensure_tables()          # Cria a página certa
```

**O que acontece:**
```python
# Quando o sistema inicia:
db = DatabaseManager("clientes.db")

# Resultado:
db.db_path = "clientes.db"  # Arquivo onde tudo será guardado
# Já cria a tabela necessária (se não existir)
```

---

## 🔌 2. Método `get_connection()` - Abrindo o Bloco de Notas

```python
def get_connection(self):
    return sqlite3.connect(self.db_path)
```

**O que faz:** Abre o bloco de notas para leitura/escrita

**Por que ter um método só pra isso?**
- Centraliza a criação de conexões
- Se um dia mudar de SQLite para outro banco, muda só aqui
- Garante que todas as conexões são feitas do mesmo jeito

**Exemplo de uso:**
```python
# Quem quiser usar o banco faz assim:
conn = db.get_connection()
# ... faz operações ...
conn.close()  # SEMPRE fecha quando terminar!
```

---

## 📋 3. Método `ensure_tables()` - Criando a Página Certa

```python
def ensure_tables(self):
    conn = self.get_connection()  # Abre o bloco
    cursor = conn.cursor()         # Pega a caneta
    
    # Escreve no bloco: "Criar página 'emails_processados' se não existir"
    cursor.execute('''
        CREATE TABLE IF NOT EXISTS emails_processados (
            id_email TEXT PRIMARY KEY,
            data_processamento TEXT,
            remetente TEXT,
            assunto TEXT
        )
    ''')
    
    conn.commit()  # Salva o que escreveu
    conn.close()   # Fecha o bloco
    config.logger.info("✅ Banco de dados pronto")
```

---

## 📊 A Tabela `emails_processados` - A Página de Registros

### **Estrutura da Tabela:**

| Coluna | Tipo | O que guarda | Exemplo |
|--------|------|--------------|---------|
| **`id_email`** | `TEXT PRIMARY KEY` | ID único do email no Gmail | `'189d7a8c0f8e12a3'` |
| **`data_processamento`** | `TEXT` | Quando foi respondido | `'2026-02-22T10:30:15'` |
| **`remetente`** | `TEXT` | Email do cliente | `'joao@email.com'` |
| **`assunto`** | `TEXT` | Assunto do email | `'Dúvida sobre produto'` |

### **Exemplo de uma linha (registro):**

| id_email | data_processamento | remetente | assunto |
|----------|-------------------|-----------|---------|
| `189d7a8c0f8e12a3` | `2026-02-22T10:30:15` | `joao@email.com` | `Dúvida sobre produto` |

---

## 🔍 Para que serve cada coluna?

### **1. `id_email` - A Identidade Única**
```python
# Por que é PRIMARY KEY?
- Cada email no Gmail tem um ID único
- Se esse ID já estiver na tabela, significa que JÁ FOI RESPONDIDO
- A chave primária GARANTE que não tem dois registros iguais
```

### **2. `data_processamento` - O Carimbo de Tempo**
```python
# Para que serve?
- Saber QUANDO o email foi respondido
- Útil para auditoria: "Esse email foi respondido ontem ou ano passado?"
- No futuro: limpar registros antigos (ex: manter só últimos 30 dias)
```

### **3. `remetente` - Quem enviou**
```python
# Para que serve?
- Estatísticas: "Quantos emails o João já enviou?"
- Debugging: "O cliente X está com problema recorrente?"
- Futuro: Cooldown por remetente (já implementado no sistema!)
```

### **4. `assunto` - Sobre o que era**
```python
# Para que serve?
- Identificar conversas sobre o mesmo assunto
- Útil para o sistema saber se é continuação ou novo tópico
- Logs mais informativos

# Exemplo de log:
"✅ Respondido: joao@email.com - Assunto: Dúvida sobre entrega"
```

---

## 🛡️ O Poder do `IF NOT EXISTS`

```python
CREATE TABLE IF NOT EXISTS emails_processados (...)
```

**O que significa:** "Crie esta tabela SOMENTE SE ela não existir ainda"

### **Por que isso é importante?**

```python
# Primeira execução (banco novo):
Banco: vazio
→ CREATE TABLE IF NOT EXISTS → Cria a tabela ✅

# Segunda execução (banco já existe):
Banco: já tem a tabela
→ CREATE TABLE IF NOT EXISTS → Não faz nada (mas não dá erro!) ✅

# Sem o IF NOT EXISTS:
Banco: já tem a tabela
→ CREATE TABLE → ERRO! "Tabela já existe" ❌
```

**Resultado:** O sistema pode ser reiniciado quantas vezes quiser sem quebrar!

---

## 🔄 Como as Outras Classes Usam o DatabaseManager

### **StateManager - O Guardião do Estado**

```python
class StateManager:
    def __init__(self, db_manager):
        self.db = db_manager  # Recebe o DatabaseManager
    
    def is_email_processed(self, email_id):
        conn = self.db.get_connection()
        cursor = conn.cursor()
        # Pergunta: "Este email já está na tabela?"
        cursor.execute("SELECT 1 FROM emails_processados WHERE id_email = ?", (email_id,))
        result = cursor.fetchone() is not None
        conn.close()
        return result  # True se já foi processado, False se não
    
    def mark_email_processed(self, email_id, remetente, assunto):
        conn = self.db.get_connection()
        cursor = conn.cursor()
        # Anota: "Respondi este email, pode registrar"
        cursor.execute(
            "INSERT OR IGNORE INTO emails_processados VALUES (?, ?, ?, ?)",
            (email_id, datetime.now().isoformat(), remetente, assunto)
        )
        conn.commit()
        conn.close()
```

### **Fluxo completo:**
```
Email chega ID: "abc123"
    ↓
StateManager.pergunta: "Já processei abc123?"
    ↓
DatabaseManager.consulta: "abc123" está na tabela?
    ↓
Resposta: NÃO → Pode processar!
    ↓
(Processa e responde)
    ↓
StateManager.anota: "Marque abc123 como processado"
    ↓
DatabaseManager.insere: (abc123, data, joao@email.com, "Dúvida")
```

---

## 📈 Exemplos Práticos

### **Exemplo 1: Primeiro email do cliente**

```python
# Banco antes:
Tabela vazia

# Email recebido: ID = "email_123"
is_processed = state.is_email_processed("email_123")
→ Consulta no banco: SELECT * FROM emails_processados WHERE id_email = 'email_123'
→ Retorna: NADA (0 resultados)
→ is_processed = False

# Sistema responde o email
# Depois de responder:
state.mark_email_processed("email_123", "joao@email.com", "Dúvida")

# Banco depois:
| id_email  | data_processamento       | remetente        | assunto  |
|-----------|--------------------------|------------------|----------|
| email_123 | 2026-02-22T10:30:15      | joao@email.com   | Dúvida  |
```

### **Exemplo 2: Mesmo email reenviado**

```python
# Email recebido: ID = "email_123" (MESMO ID!)
is_processed = state.is_email_processed("email_123")
→ Consulta: SELECT * FROM emails_processados WHERE id_email = 'email_123'
→ Retorna: 1 linha (encontrou!)
→ is_processed = True

# Sistema IGNORA o email (não responde de novo)
# Não chama mark_email_processed (já está marcado)
```

---

## 🚀 Performance e Escalabilidade

### **Tamanho do Banco**
```python
# Cada registro ocupa aproximadamente:
id_email: 20 caracteres
data: 25 caracteres
remetente: 30 caracteres (média)
assunto: 50 caracteres (média)
Total: ~125 bytes por email

# 1.000 emails → ~125 KB (cabe num disquete!)
# 10.000 emails → ~1.25 MB (cabe num email!)
# 100.000 emails → ~12.5 MB (cabe num pendrive velho!)
```

### **Velocidade das Operações**
| Operação | Tempo | Explicação |
|----------|-------|------------|
| Criar tabela | 10ms | Só na primeira vez |
| Consultar por ID | < 1ms | Usa índice da chave primária |
| Inserir registro | 5ms | Escrever no disco |
| Fechar conexão | < 1ms | Só limpeza de memória |

---

## 🛠️ Manutenção e Utilitários

### **Ver o que tem no banco:**
```bash
# No terminal, dentro da pasta do projeto
sqlite3 clientes.db "SELECT * FROM emails_processados;"

# Ver só os últimos 10
sqlite3 clientes.db "SELECT * FROM emails_processados ORDER BY data_processamento DESC LIMIT 10;"

# Contar quantos emails já processou
sqlite3 clientes.db "SELECT COUNT(*) FROM emails_processados;"
```

### **Fazer backup:**
```bash
# Backup simples (cópia do arquivo)
cp clientes.db clientes_backup_$(date +%Y%m%d).db

# Restaurar (se precisar)
cp clientes_backup_20260222.db clientes.db
```

### **Limpar registros antigos (se necessário):**
```python
# Exemplo: apagar registros com mais de 30 dias
import datetime
limite = (datetime.now() - timedelta(days=30)).isoformat()

conn = db.get_connection()
cursor = conn.cursor()
cursor.execute("DELETE FROM emails_processados WHERE data_processamento < ?", (limite,))
conn.commit()
conn.close()
```

---

## 🎯 Resumo da Classe

| Característica | Descrição |
|---------------|-----------|
| **Função** | Persistir histórico de emails processados |
| **Tecnologia** | SQLite (banco embutido, sem servidor) |
| **Arquivo** | `clientes.db` (configurável) |
| **Tabelas** | 1 (`emails_processados`) |
| **Chave Primária** | `id_email` (evita duplicação) |
| **Idempotente** | `IF NOT EXISTS` permite reinicializações |
| **Thread-safe** | Sim (cada operação abre/fecha conexão) |

---

## 🔗 Relação com Outras Classes

```
Config (fornece o caminho: config.DB_CLIENTES)
    ↓
DatabaseManager (gerencia o banco)
    ↓
StateManager (usa o banco para consultar/registrar)
    ↓
EmailAgent (usa StateManager para evitar duplicatas)
```

---

## 💡 Dicas Finais

1. **Nunca delete o `clientes.db` sem necessidade** - você perde o histórico!
2. **Faça backups periódicos** - principalmente antes de atualizações
3. **Monitore o tamanho** - se crescer muito rápido, talvez tenha algum problema
4. **Use o StateManager** - nunca acesse o DatabaseManager diretamente de outras classes
5. **Sempre feche conexões** - em `finally` ou com context managers

---

**Em resumo**: O `DatabaseManager` é a **memória de longo prazo** do sistema. Pequeno, simples e eficiente, ele garante que o sistema nunca esqueça o que já fez! 💾✨