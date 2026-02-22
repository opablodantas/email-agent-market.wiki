
# 📊 Classe DashboardServer - O Painel do Sistema

## 🎯 Visão Geral

A classe `DashboardServer` é como uma **sala de controle** do sistema. Pense nela como um **painel de instrumentos de um avião** - mostra tudo o que está acontecendo em tempo real, de forma visual, simples e organizada.

```python
# O que ela faz:
1. Cria um servidor web local (acessível via navegador)
2. Gera uma página HTML bonita com todas as estatísticas
3. Fornece endpoints JSON para dados em tempo real
4. Mostra logs das avaliações
5. Atualiza automaticamente a cada 30 segundos
```

---

## 🌐 Por que um Dashboard Web?

### **Problema que resolve:**
```python
# Sem dashboard:
❌ Precisava olhar arquivos de log manualmente
❌ Difícil visualizar tendências
❌ Não dava pra compartilhar informações facilmente
❌ Time não tinha visibilidade do sistema

# Com dashboard:
✅ Abre o navegador e vê tudo
✅ Gráficos e números de fácil compreensão
✅ Pode compartilhar o link com a equipe
✅ Todo mundo vê os mesmos dados em tempo real
```

---

## 🏗️ Estrutura da Classe

```python
class DashboardServer:
    def __init__(self, mlops_db, ab_system):
        # Configura e inicia o servidor web
        
    def setup_web_server(self):
        # Cria o servidor HTTP e as rotas
        
    def generate_html(self):
        # Gera a página HTML com os dados
```

---

## 🔧 1. Método `__init__()` - Preparando o Dashboard

```python
def __init__(self, mlops_db: MLOpsDatabase, ab_system: ABTestingSystem):
    self.db = mlops_db              # Banco de dados (para estatísticas)
    self.ab_system = ab_system      # Sistema A/B (para estatísticas de seleção)
    self.setup_web_server()         # Inicia o servidor
```

**O que acontece:**
1. Recebe as conexões com o banco e o sistema A/B
2. Chama `setup_web_server()` para iniciar o servidor
3. Tudo isso em BACKGROUND (não trava o sistema principal)

---

## 🌐 2. Método `setup_web_server()` - Criando o Servidor

Este método cria um servidor web local e define as **rotas** (endpoints) disponíveis.

### **Arquitetura do servidor:**

```
Seu Navegador
    ↓
http://localhost:8081/
    ↓
DashboardServer (porta 8081)
    ↓
├── /        → Página HTML bonita
├── /data    → Dados em JSON (para atualizações)
├── /health  → Verifica se está vivo
├── /metrics → Métricas do A/B Testing
└── /logs    → Arquivo de avaliações completo
```

### **Cada rota tem uma função:**

| Rota | O que retorna | Para que serve |
|------|---------------|----------------|
| **`/`** | Página HTML completa | Visualização principal |
| **`/data`** | JSON com estatísticas | Atualizações via JavaScript |
| **`/health`** | "OK" em texto puro | Monitoramento |
| **`/metrics`** | Métricas em JSON | Integrações |
| **`/logs`** | Arquivo de log completo | Download/visualização |

### **Exemplo de uso das rotas:**
```bash
# Abrir dashboard no navegador
http://localhost:8081/

# Pegar dados via curl (para automação)
curl http://localhost:8081/data

# Verificar se está funcionando
curl http://localhost:8081/health

# Ver métricas em formato JSON
curl http://localhost:8081/metrics

# Ver logs completos
curl http://localhost:8081/logs
```

---

## 📄 3. O Handler HTTP - Processando Requisições

```python
class DashboardHandler(BaseHTTPRequestHandler):
    dashboard_server = self  # Referência para o servidor principal
    
    def do_GET(self):
        # Processa requisições GET
        if self.path == '/':
            # Retorna página HTML
        elif self.path == '/data':
            # Retorna JSON com dados
        # ... outros endpoints
```

### **Como funciona cada endpoint:**

#### **Rota `/` - Página Principal**
```python
if self.path == '/':
    html = self.dashboard_server.generate_html()  # Gera a página
    self.wfile.write(html.encode('utf-8'))        # Envia pro navegador
```

#### **Rota `/data` - Dados em JSON**
```python
elif self.path == '/data':
    data = self.db.get_dashboard_data()           # Pega dados do banco
    json_data = json.dumps(data, ensure_ascii=False)  # Converte pra JSON
    self.wfile.write(json_data.encode('utf-8'))   # Envia pro navegador
```

**Por que ter `/data` separado?**  
Assim a página pode atualizar só os números sem recarregar tudo!

#### **Rota `/logs` - Arquivo de Avaliações**
```python
elif self.path == '/logs':
    with open(config.EVALUATIONS_LOG_FILE, 'r') as f:
        self.wfile.write(f.read().encode('utf-8'))  # Envia o arquivo inteiro
```

**Útil para:** Baixar ou visualizar todas as avaliações de uma vez.

---

## 🎨 4. Método `generate_html()` - A Página Bonita

Este método gera **HTML puro** (sem dependências externas) com todo o estilo embutido.

### **Estrutura da página:**

```
┌─────────────────────────────────────┐
│  HEADER                             │
│  Título e última atualização        │
├─────────────────────────────────────┤
│  STATS BAR                          │
│  Respostas | Avaliações | Modelos   │
├─────────────────────────────────────┤
│  ┌─────────────┐  ┌─────────────┐  │
│  │ A/B Testing │  │  Métricas   │  │
│  │             │  │   Principais│  │
│  └─────────────┘  └─────────────┘  │
│  ┌─────────────┐  ┌─────────────┐  │
│  │ Avaliações  │  │ Configura-  │  │
│  │  Recentes   │  │   ções      │  │
│  └─────────────┘  └─────────────┘  │
└─────────────────────────────────────┘
```

### **Seção 1: Stats Bar (Topo)**
```html
<div class="stats-bar">
    <div class="stat-item">
        <span class="stat-number">157</span>  ← Total de respostas
        <span class="stat-label">Respostas Enviadas</span>
    </div>
    <div class="stat-item">
        <span class="stat-number">142</span>  ← Total de avaliações
        <span class="stat-label">Avaliações</span>
    </div>
    ...
</div>
```

**Mostra:** Números grandes e importantes de um relance.

### **Seção 2: Card A/B Testing**
```html
<div class="card">
    <h2>🎲 A/B Testing - Configuração</h2>
    <div class="model-list">
        <span class="model-tag">llama3</span>
        <span class="model-tag">mistral</span>
    </div>
    
    <h3>Distribuição de Pesos:</h3>
    <div>llama3: 157 seleções (52.3%)</div>
    
    <h3>Uso Real dos Modelos:</h3>
    <div>llama3: 157 respostas (52.3%)</div>
</div>
```

**Mostra:**
- Quais modelos estão em teste
- Quantas vezes cada um foi selecionado
- Distribuição percentual real

### **Seção 3: Card de Métricas**
```html
<div class="card">
    <h2>📈 Métricas Principais</h2>
    <div class="metric">87.3</div>  ← Nota média geral
    <p>Pontuação Média (LLM Juiz)</p>
    
    <div class="log-info">
        <h3>📝 Sistema de Log TXT:</h3>
        <p>Arquivo: avaliacoes_llm_juiz.txt</p>
        <p>Total: 142 avaliações</p>
        <p>Média: 87.3/100</p>
        <a href="/logs">Ver log completo</a>
    </div>
</div>
```

**Mostra:**
- Nota média de todas as avaliações
- Estatísticas do arquivo de log
- Link para ver logs completos

### **Seção 4: Avaliações Recentes**
```html
<table>
    <tr>
        <th>Modelo</th>
        <th>Pontuação</th>
        <th>Feedback</th>
    </tr>
    <tr>
        <td><span class="badge">llama3</span></td>
        <td class="score-high">92.5</td>
        <td>Resposta clara e objetiva...</td>
    </tr>
    ...
</table>
```

**Mostra:** As 10 avaliações mais recentes, com cores indicando performance:
- 🟢 **Verde** (≥80): Excelente
- 🟠 **Laranja** (60-79): Regular
- 🔴 **Vermelho** (<60): Precisa melhorar

### **Seção 5: Configurações do Sistema**
```html
<div class="card">
    <h2>⚙️ Configurações do Sistema</h2>
    <div class="config-item">
        <span>A/B Testing:</span>
        <span class="status-active">✅ ATIVO</span>
    </div>
    <div class="config-item">
        <span>Avaliação Automática:</span>
        <span class="status-active">✅ ATIVA</span>
    </div>
    ...
</div>
```

**Mostra:** Todas as configurações atuais do sistema em um só lugar.

---

## 🔄 5. Atualização Automática

A página tem JavaScript que atualiza os dados:

```javascript
// Recarrega a página a cada 30 segundos
setTimeout(() => location.reload(), 30000);

// Também busca dados via AJAX (para futuras melhorias)
fetch('/data')
    .then(response => response.json())
    .then(data => {
        console.log('📊 Dados carregados:', data);
    });
```

**Por que recarregar a página?**  
É mais simples e garante que você sempre veja os dados mais recentes.

---

## 🎨 6. Design e CSS

O CSS está todo embutido no HTML (não depende de arquivos externos):

```css
/* Gradiente bonito no fundo */
background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);

/* Cards com sombra e efeito hover */
.card {
    transition: transform 0.3s, box-shadow 0.3s;
}
.card:hover {
    transform: translateY(-5px);
    box-shadow: 0 10px 25px rgba(0,0,0,0.15);
}

/* Cores para as notas */
.score-high { color: #4CAF50; }
.score-medium { color: #FF9800; }
.score-low { color: #F44336; }
```

**Vantagens:**
- Funciona em qualquer lugar (não precisa de internet)
- Rápido de carregar
- Fácil de modificar

---

## 🛡️ 7. Tratamento de Erros

O dashboard é **robusto** contra falhas:

```python
try:
    # Tenta processar a requisição
    if self.path == '/':
        html = self.generate_html()
        self.wfile.write(html.encode('utf-8'))
except Exception as e:
    # Se algo der errado, mostra erro 500
    self.send_response(500)
    self.wfile.write(f'Erro interno: {str(e)}'.encode('utf-8'))
```

**Também para dados faltantes:**
```python
# Se não há avaliações, mostra mensagem amigável
if not data['recent_evaluations']:
    html += '<tr><td colspan="3" class="no-data">Nenhuma avaliação disponível</td></tr>'
```

---

## 🚀 8. Endpoints Úteis

### **Endpoint `/health`**
```bash
$ curl http://localhost:8081/health
OK
```
**Uso:** Sistemas de monitoramento (ex: ver se o dashboard está vivo)

### **Endpoint `/metrics`**
```bash
$ curl http://localhost:8081/metrics
{
  "timestamp": "2026-02-22T10:30:15",
  "status": "running",
  "models_available": 3,
  "selection_stats": {
    "llama3": {"count": 157, "percentage": 52.3}
  }
}
```
**Uso:** Integração com outros sistemas

### **Endpoint `/logs`**
```bash
$ curl http://localhost:8081/logs
================================================================================
AVALIAÇÃO #1 - 21/02/2026 10:05:22
...
```
**Uso:** Download do arquivo completo de avaliações

---

## 📱 9. Responsividade

O dashboard se adapta a diferentes telas:

```css
@media (max-width: 768px) {
    .grid {
        grid-template-columns: 1fr;  /* Uma coluna em celular */
    }
    .header h1 {
        font-size: 2em;  /* Fonte menor */
    }
}
```

**Funciona em:**
- 💻 Desktop (várias colunas)
- 📱 Celular (uma coluna, fonte ajustada)
- 📟 Tablet (adaptação intermediária)

---

## ⚡ 10. Performance

O dashboard é **leve e rápido**:

```python
# Geração da página
generate_html() → 0.01 segundos

# Queries no banco
get_dashboard_data() → 0.05 segundos

# Servidor rodando
thread em background → quase zero de CPU
```

**Total:** Página carrega em < 0.1 segundos!

---

## 🎯 Exemplo de Uso

```python
# 1. Sistema inicia
dashboard = DashboardServer(mlops_db, ab_system)
# Log: 📊 Dashboard disponível em: http://localhost:8081

# 2. Desenvolvedor abre o navegador
# → http://localhost:8081

# 3. Vê na tela:
# - Total de respostas: 157
# - Nota média: 87.3
# - Modelos ativos: llama3, mistral
# - Últimas avaliações
# - Configurações do sistema

# 4. A cada 30 segundos, os números atualizam
```

---

## 🏆 Resumo da Classe

| Característica | Descrição |
|---------------|-----------|
| **Função** | Fornecer visualização em tempo real |
| **Tecnologia** | HTTP Server nativo do Python |
| **Porta** | 8081 (localhost apenas) |
| **Atualização** | A cada 30 segundos (auto-reload) |
| **Endpoints** | 5 rotas diferentes |
| **Design** | CSS embutido, responsivo |
| **Dependências** | Nenhuma (só Python puro!) |

---

## 🔗 Relação com Outras Classes

```
MLOpsDatabase (dados brutos)
    ↓
DashboardServer.get_dashboard_data()
    ↓
ABTestingSystem (estatísticas de seleção)
    ↓
DashboardServer.generate_html()
    ↓
Navegador do usuário
```

---

## 💡 Dicas de Uso

1. **Deixe aberto em um monitor**: Acompanhe o sistema em tempo real
2. **Compartilhe o link**: Se estiver na mesma rede, outros podem acessar
3. **Use `/logs` para auditoria**: Todas as avaliações estão lá
4. **Monitore `/health`**: Crie um alerta se o dashboard cair

---

**Em resumo**: O `DashboardServer` transforma dados complexos em uma **interface visual simples e amigável**, permitindo que qualquer pessoa (técnica ou não) entenda o que está acontecendo com o sistema! 📊🚀✨