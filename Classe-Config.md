
A classe `Config` é o **coração da configuração** do sistema Email Agent Market. Ela centraliza TODAS as configurações, paths e parâmetros operacionais em um único local, seguindo o princípio de **Single Source of Truth**.

## 🏗️ Estrutura da Classe

### **Propósito Principal**
- Centralizar todas as configurações em um único lugar
- Gerenciar paths de arquivos e diretórios
- Definir parâmetros operacionais do sistema
- Configurar o sistema de logging
- Validar ambiente de execução

---

## 🔧 Atributos da Classe

### **1. Diretórios Base**
```python
self.BASE_DIR = Path(__file__).parent.absolute()
```
Sua utilidade define o diretório raiz do projeto de forma automática, garantindo que todos os paths relativos funcionem independentemente de onde o script é executado.

### **2. Configurações Gmail API**
```python
self.SCOPES = ['https://www.googleapis.com/auth/gmail.modify']
self.TOKEN_FILE = self.BASE_DIR / "token.json"
self.CLIENT_SECRET_FILE = self.BASE_DIR / "credentials.json"
```
**Utilidade**:
- `SCOPES`: Define permissões mínimas necessárias (ler, enviar e modificar emails, sem deletar)
- `TOKEN_FILE`: Armazena token OAuth renovável após primeira autenticação
- `CLIENT_SECRET_FILE`: Credenciais do projeto Google Cloud (arquivo ESSENCIAL que é o credentials.json)

### **3. Banco de Dados**
```python
self.DB_CLIENTES = self.BASE_DIR / "clientes.db"
```
**Utilidade**: Arquivo SQLite para armazenar histórico de emails processados, prevenindo duplicação de respostas.

### **4. Arquivos RAG (Base de Conhecimento)**
```python
self.ARQ_PRODUTOS = self.BASE_DIR / "produtos.txt"
self.ARQ_POLITICAS = self.BASE_DIR / "politicas.txt"
self.ARQ_FINANCEIRO = self.BASE_DIR / "financeiro.txt"
self.ARQ_ENTREGAS = self.BASE_DIR / "entregas.txt"
```
**Utilidade**:
- **produtos.txt**: Catálogo de produtos para respostas precisas sobre itens
- **politicas.txt**: Regras da empresa para reclamações, trocas e garantias
- **financeiro.txt**: Informações sobre pagamentos, preços e descontos
- **entregas.txt**: Prazos, fretes e condições de envio

### **5. Configurações de Operação**
```python
self.LOG_FILE = self.BASE_DIR / "logs.txt"
self.COOLDOWN = timedelta(minutes=10)
self.CHECK_INTERVAL = 300
self.MAX_EMAILS_PROCESS = 10
self.TOKEN_REFRESH_INTERVAL = 3600
```
**Utilidade**:
- `LOG_FILE`: Armazena histórico de execução para debugging
- `COOLDOWN`: **Previne SPAM** - intervalo mínimo entre respostas para mesmo cliente
- `CHECK_INTERVAL`: Ajuda na otimização de recursos e verifica novos emails a cada 5 minutos
- `MAX_EMAILS_PROCESS`: **Controle de carga** - processa no máximo 10 emails por ciclo
- `TOKEN_REFRESH_INTERVAL`: **Segurança** - verifica token OAuth a cada hora

---

## ⚙️ Métodos da Classe

### **1. `__init__(self)`**
**Utilidade**: 
- Construtor que inicializa TODAS as configurações
- Garante que diretórios existam antes de qualquer operação
- Configura logging imediatamente para capturar erros de inicialização

### **2. `ensure_directories(self)`**
```python
def ensure_directories(self):
    self.BASE_DIR.mkdir(exist_ok=True)
```
**Utilidade**: Cria o diretório base se não existir, prevenindo erros de "arquivo/diretório não encontrado" na primeira execução.

### **3. `setup_logging(self)`**
```python
def setup_logging(self):
    log_format = '%(asctime)s - %(levelname)s - %(message)s'
    logging.basicConfig(
        level=logging.INFO,
        format=log_format,
        handlers=[
            logging.StreamHandler(sys.stdout),
            logging.FileHandler(self.LOG_FILE, encoding='utf-8')
        ]
    )
    self.logger = logging.getLogger(__name__)
```
**Utilidade**:
- **Duplo canal de logs**: Console (tempo real) + Arquivo (histórico)
- **Formato padronizado**: Timestamp + Nível + Mensagem
- **UTF-8 garantido**: Suporta acentos e caracteres especiais
- **Logger global**: Acessível via `config.logger` em todo o sistema

### **4. `validate_environment(self)`**
```python
def validate_environment(self):
    essential_files = [self.CLIENT_SECRET_FILE]
    missing = [f for f in essential_files if not f.exists()]
    # ... verificação e logging
```
**Utilidade**:
- **Fail-fast**: Detecta problemas críticos ANTES da execução
- **Verifica apenas essenciais**: Foca no arquivo sem o qual o sistema NÃO funciona
- **Logging informativo**: Exibe exatamente o que está faltando
- **Retorno booleano**: Permite tratamento elegante de falhas

---

## 🌐 Instância Global

```python
config = Config()
```
**Utilidade**: Cria uma instância global acessível por TODOS os módulos do sistema, garantindo consistência nas configurações.

---

## ⚠️ Pontos de Atenção Atuais

### **Arquivos Essenciais Mínimos**
```python
# No momento, valida APENAS:
essential_files = [self.CLIENT_SECRET_FILE]
# MAS poderá expandir para:
# essential_files = [
#     self.CLIENT_SECRET_FILE,
#     self.ARQ_PRODUTOS,  # Se tornar obrigatório
#     self.ARQ_POLITICAS  # Para certos negócios
# ]
```

### **Paths Absolutos vs Relativos**
```python
# Atual: Relativo ao arquivo do script
self.BASE_DIR = Path(__file__).parent.absolute()
# Vantagem: Funciona em qualquer lugar
# Desvantagem: Depende da estrutura de diretórios
```

### **Logging Síncrono**
```python
# Atual: Logs imediatos para arquivo
# Pode causar slowdown em alta carga
# Futuro: Async logging ou rotacionamento
```

---

## 📊 Configurações que Mais Impactam o Sistema

| Configuração | Valor Padrão | Impacto | Quando Ajustar |
|-------------|-------------|---------|----------------|
| `CHECK_INTERVAL` | 300s (5min) | **CPU/API Calls** | Volume de emails |
| `MAX_EMAILS_PROCESS` | 10 | **Performance** | Picos de demanda |
| `COOLDOWN` | 10min | **Prevenção de SPAM** | Clientes frequentes |
| `TOKEN_REFRESH_INTERVAL` | 3600s (1h) | **Segurança** | Tokens instáveis |

---

## 🛠️ Exemplo de Customização

```python
# Para uma loja com alto volume:
class ConfigCustom(Config):
    def __init__(self):
        super().__init__()
        self.CHECK_INTERVAL = 60  # 1 minuto
        self.MAX_EMAILS_PROCESS = 50
        self.COOLDOWN = timedelta(minutes=5)
        
        # Arquivos RAG específicos
        self.ARQ_PRODUTOS = self.BASE_DIR / "meus_produtos.txt"
        self.ARQ_POLITICAS = self.BASE_DIR / "minhas_politicas.txt"
```

---

## 🔍 Validação do Ambiente em Ação

```bash
# Execução normal
$ python main.py
✅ Ambiente validado
🚀 Email Agent iniciado

# Sem credentials.json
$ python main.py
❌ Arquivos essenciais faltando:
   - credentials.json
# Sistema para IMEDIATAMENTE
```

---

## 🎯 Resumo da Utilidade Atual

1. **Centralização**: Todas as configurações em um lugar só
2. **Consistência**: Mesmos valores em todo o sistema
3. **Manutenibilidade**: Ajuste rápido sem caçar no código
4. **Robustez**: Validação preventiva do ambiente
5. **Monitoramento**: Logging configurado desde o início
6. **Flexibilidade**: Fácil adaptação para diferentes negócios
7. **Segurança**: Controle de rate limiting e cooldown

---

