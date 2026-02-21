# ⚙️ Classe Config - Central de Configurações do Sistema

## 🎯 Visão Geral

A classe `Config` é o **cérebro das configurações** do Email Agent Market. Pense nela como o **painel de controle** onde você ajusta todos os parâmetros do sistema sem precisar procurar em vários lugares.

```python
config = Config()  # Uma única instância global usada por TODO o sistema
```

---

## 📁 1. Diretório Base - Onde Tudo Fica

```python
self.BASE_DIR = Path(__file__).parent.absolute()
```

**O que faz**: Descobre automaticamente onde o script está rodando.

**Exemplo prático**:
```python
# Se você executar de qualquer lugar:
# /home/usuario/projetos/email-agent/main.py
self.BASE_DIR = "/home/usuario/projetos/email-agent"

# Agora todos os arquivos serão criados nessa pasta!
```

**Por que isso é importante**: O sistema sempre sabe onde criar/ler arquivos, independente de onde você executa o programa.

---

## 📧 2. Configurações do Gmail - Acesso aos Emails

```python
self.SCOPES = ['https://www.googleapis.com/auth/gmail.modify']
self.TOKEN_FILE = self.BASE_DIR / "token.json"
self.CLIENT_SECRET_FILE = self.BASE_DIR / "credentials.json"
```

### **`SCOPES` - Permissões do Gmail**
```python
# O que esse escopo permite:
✅ Ler emails não lidos
✅ Enviar respostas
✅ Marcar como lido
✅ Mover entre pastas
❌ DELETAR emails (não permitido - segurança!)
```

### **`TOKEN_FILE` - Seu "Crachá" de Acesso**
- Arquivo gerado após você autorizar o app
- Contém um token que **expira e renova sozinho**
- Se deletar, você precisa autorizar novamente

### **`CLIENT_SECRET_FILE` - Identidade do App**
- Você baixa do Google Cloud Console
- **É o ÚNICO arquivo essencial obrigatório**
- Sem ele, o sistema nem inicia!

---

## 💾 3. Banco de Dados - Memória do Sistema

```python
self.DB_CLIENTES = self.BASE_DIR / "clientes.db"
```

**O que guarda**: Quais emails já foram respondidos

**Tabela interna**:
| id_email | data | remetente | assunto |
|----------|------|-----------|---------|
| abc123 | 21/02 | joao@email.com | Dúvida |
| xyz789 | 21/02 | maria@email.com | Reclamação |

**O que que isso evita?**: Responder o MESMO email duas vezes!

---

## 📚 4. Arquivos RAG - A "Memória" da Empresa, a base de conhecimentos que o LLM usa

```python
self.ARQ_PRODUTOS = self.BASE_DIR / "produtos.txt"
self.ARQ_POLITICAS = self.BASE_DIR / "politicas.txt"
self.ARQ_FINANCEIRO = self.BASE_DIR / "financeiro.txt"
self.ARQ_ENTREGAS = self.BASE_DIR / "entregas.txt"
```

### **Cada arquivo tem uma função:**

| Arquivo | O que guardar | Exemplo de conteúdo |
|---------|--------------|---------------------|
| **`produtos.txt`** | Catálogo completo | "Produto X - R$ 100" |
| **`politicas.txt`** | Regras da empresa | "Trocas em até 7 dias" |
| **`financeiro.txt`** | Info de pagamento | "Aceitamos Pix, Cartão" |
| **`entregas.txt`** | Prazos e fretes | "Entrega em 5 dias úteis" |

### **Como o sistema usa:**
```
Email: "Quanto custa o produto X?"
    ↓
Sistema procura em produtos.txt
    ↓
Encontra: "Produto X - R$ 100"
    ↓
Resposta: "O produto X custa R$ 100"
```

---

## ⏱️ 5. Configurações de Operação - Comportamento do Sistema

```python
self.LOG_FILE = self.BASE_DIR / "email_agent.log"
self.COOLDOWN = timedelta(minutes=10)
self.CHECK_INTERVAL = 300
self.MAX_EMAILS_PROCESS = 10
```

### **`LOG_FILE` - O diário**
```python
# O que fica registrado:
2026-02-21 14:30:15 - Email recebido de joao@email.com
2026-02-21 14:30:16 - Intenção detectada: duvida
2026-02-21 14:30:18 - Resposta enviada com sucesso
```

### **`COOLDOWN` - Anti-SPAM Humano**
```python
timedelta(minutes=10)  # 10 minutos de espera

# Cliente envia email 09:00 → Responde 09:01
# Cliente reenvia 09:05 → SISTEMA IGNORA (cooldown ativo)
# Cliente reenvia 09:12 → RESPOSTA (já passou 10 minutos)
```

### **`CHECK_INTERVAL` - Ritmo de Trabalho**
```python
CHECK_INTERVAL = 300  # 300 segundos = 5 minutos

# Ciclo de vida:
Verifica emails (1 segundo)
Aguarda 5 minutos
Verifica emails novamente (1 segundo)
Aguarda 5 minutos
... (repete infinitamente)
```

### **`MAX_EMAILS_PROCESS` - Limite por Rodada**
```python
MAX_EMAILS_PROCESS = 10

# Se chegar 50 emails:
Rodada 1: Processa 10
Rodada 2: Processa 10 (5 min depois)
Rodada 3: Processa 10 (5 min depois)
... e assim vai
```

**Por que limitar?** Para não sobrecarregar o sistema e a API do Gmail!

---

## 🤖 6. Configurações MLOPS - Inteligência do Sistema

```python
self.mlops = MLOpsConfig()  # Classe já documentada anteriormente
self.DB_MLOPS = self.BASE_DIR / self.mlops.DB_MLOPS
self.EVALUATIONS_LOG_FILE = self.BASE_DIR / self.mlops.EVALUATIONS_LOG_FILE
```

### **`DB_MLOPS` - Banco das Estatísticas**
Guarda tudo sobre o A/B Testing:
- Qual modelo respondeu cada email
- Que nota o juiz deu
- Quantas vezes cada modelo foi usado

### **`EVALUATIONS_LOG_FILE` - Histórico Completo**
```python
# Arquivo TXT com TODAS as avaliações
avaliacoes_llm_juiz.txt

# Conteúdo:
AVALIAÇÃO #1 - 21/02/2026
Modelo: llama3 → Nota: 85/100
Modelo: mistral → Nota: 92/100
AVALIAÇÃO #2 - 21/02/2026
...
```

---

## 🛠️ 7. Métodos Importantes

### **`ensure_directories()` - Preparando o Terreno**
```python
def ensure_directories(self):
    self.BASE_DIR.mkdir(exist_ok=True)
```

**O que faz**: Cria a pasta do projeto se ela não existir

**Quando é útil**: Na primeira execução, quando nada está criado ainda

### **`setup_logging()` - Ligando os Alto-falantes**
```python
def setup_logging(self):
    logging.basicConfig(
        level=logging.INFO,  # Mostra tudo (INFO, WARNING, ERROR)
        format='%(asctime)s - %(message)s',  # Padrão: "14:30:15 - Mensagem"
        handlers=[logging.StreamHandler(sys.stdout)]  # Mostra no terminal
    )
```

**Resultado**: Você vê tudo o que acontece em tempo real!

### **`setup_evaluations_log()` - Criando o Livro de Notas**
```python
def setup_evaluations_log(self):
    if not arquivo_existe:
        cria_arquivo_com_cabecalho()
    else:
        adiciona_marcador_de_reinicio()
```

**Comportamento inteligente**:
- **Primeira execução**: Cria arquivo com cabeçalho bonito
- **Reinicializações**: Adiciona separador e continua de onde parou

### **`validate_environment()` - Check-up do Sistema**
```python
def validate_environment(self):
    essential_files = [self.CLIENT_SECRET_FILE]
    # Verifica se o arquivo existe
    
    if faltando:
        mostra_erro()
        return False  # Não deixa o sistema iniciar
    
    return True  # Tudo certo, pode começar!
```

**Por que só verifica `credentials.json`?**
- É o ÚNICO arquivo que você precisa baixar do Google
- Os outros arquivos o sistema cria sozinho!

---

## 🌍 7. A Instância Global

```python
config = Config()  # Criada uma ÚNICA vez no final do arquivo
```

**Como usar em qualquer lugar do sistema**:
```python
# Em qualquer arquivo, depois de importar:
from modulo_principal import config

# Acessar configurações
print(config.BASE_DIR)  # Mostra o diretório
print(config.COOLDOWN)  # Mostra 00:10:00

# Usar o logger
config.logger.info("Minha mensagem aqui!")
```

---


## 📊 8. Tabela Resumo das Configurações

| Configuração | Valor Padrão | O que Controla | Quando Mexer |
|-------------|--------------|----------------|--------------|
| `SCOPES` | `gmail.modify` | Permissões | Quase nunca |
| `COOLDOWN` | 10 minutos | Tempo entre respostas | Clientes frequentes |
| `CHECK_INTERVAL` | 5 minutos | Frequência de verificação | Volume de emails |
| `MAX_EMAILS` | 10 emails | Carga por ciclo | Picos de demanda |
| `LOG_FILE` | `email_agent.log` | Arquivo de log | Nunca (só se quiser outro nome) |
| `ARQ_PRODUTOS` | `produtos.txt` | Catálogo | Quando atualizar produtos |
| `ARQ_POLITICAS` | `politicas.txt` | Regras | Quando mudar políticas |

---

## 🎯 Resumo Final

A classe `Config` é **o centro de comando** do Email Agent Market. Ela:

1. **Organiza** todas as configurações em um lugar só
2. **Facilita** a manutenção (muda uma vez, reflete em todo sistema)
3. **Previne** erros (valida ambiente antes de começar)
4. **Registra** tudo (logs e avaliações)
5. **Se adapta** (fácil de personalizar)

Pense nela como o **painel** - mostra tudo o que você precisa saber e permite ajustar o comportamento do sistema! 