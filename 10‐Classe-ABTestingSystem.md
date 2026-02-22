
# 🎲 Classe ABTestingSystem - O Sistema de Testes A/B

## 🎯 Visão Geral

A classe `ABTestingSystem` é o **coração dos experimentos** do sistema. Pense nela como um **cientista** que decide qual modelo de IA vai reger cada resposta, baseado em regras estatísticas e pesos configurados.

```python
# O que ela faz:
1. Gerencia múltiplos modelos de IA em competição
2. Escolhe aleatoriamente qual modelo vai responder cada email
3. Respeita os pesos configurados (alguns modelos podem ter mais chances caso os pesos sejam alterados)
4. Mantém cache de respostas para não repetir trabalho
5. Tem fallbacks robustos para quando algo dá errado
6. Registra estatísticas de seleção para análise
```

---

## 🧠 Por que precisamos de A/B Testing?

### **Problema que resolve:**
```python
# Sem A/B Testing:
✅ Um único modelo responde tudo
❌ Como saber se outro modelo seria melhor?
❌ Dados concretos para comparar? Não temos!

# Com A/B Testing:
✅ Modelo A responde 50% dos emails
✅ Modelo B responde 50% dos emails
✅ LLM Juiz avalia todas as respostas
✅ Dados mostram: Modelo A nota 92, Modelo B nota 87
✅ Decisão: Vamos usar mais o Modelo A!
```

### **Analogia do mundo real:**
É como testar dois sabores de sorvete:
- Metade dos clientes experimenta o sabor Chocolate
- Metade experimenta o sabor Morango
- Depois pergunta: "Qual você prefere?"
- Com os dados, você sabe qual sabor dar maior prioridade mais!

---

## 🏗️ Estrutura da Classe

```python
class ABTestingSystem:
    def __init__(self, mlops_db):
        # Configura o sistema com os modelos e pesos
        
    def select_model(self):
        # Escolhe qual modelo vai responder
        
    def generate_with_model(self, prompt, model_name):
        # Gera resposta com um modelo específico
        
    def run_ab_test(self, email_data, prompt, intentions):
        # Executa o teste completo
        
    def get_selection_stats(self):
        # Retorna estatísticas das escolhas
```

---

## 🔧 1. Método `__init__()` - Preparando o Experimento

```python
def __init__(self, mlops_db: MLOpsDatabase):
    self.db = mlops_db                           # Banco para salvar resultados
    self.models = config.mlops.AB_MODELS         # Lista de modelos em teste
    self.total_weight = sum(model['weight'] for model in self.models)  # Soma dos pesos
    self.response_cache = {}                     # Cache de respostas (evita repetir)
    self.available_models = [model['name'] for model in self.models]  # Nomes dos modelos
    self.model_selection_log = []                # Histórico das escolhas
```

### **O que acontece na criação:**
```python
# Exemplo de configuração:
self.models = [
    {"name": "llama3", "weight": 2.0},    # Peso 2.0 (mais chances)   # Mas por padrão, todos os modelos estão com o mesmo peso
    {"name": "mistral", "weight": 1.0},   # Peso 1.0
    {"name": "neural-chat", "weight": 1.0} # Peso 1.0
]

self.total_weight = 4.0  # 2.0 + 1.0 + 1.0
self.available_models = ["llama3", "mistral", "neural-chat"]
```

### **Logs informativos:**
```bash
🎲 A/B Testing ativo com 3 modelo(s)
   • llama3 (peso: 2.0)
   • mistral (peso: 1.0)
   • neural-chat (peso: 1.0)
📊 Probabilidade de seleção por modelo:
   • llama3: 50.0%
   • mistral: 25.0%
   • neural-chat: 25.0%
```

---

## 🎲 2. Método `select_model()` - O Sorteio

Este é o método mais importante. Ele escolhe qual modelo vai responder baseado nos pesos.

### **Como funciona a seleção:**

```python
def select_model(self) -> str:
    # Se A/B testing desligado, usa o primeiro modelo
    if not config.mlops.ENABLE_AB_TESTING:
        return self.models[0]['name']
    
    # Se só tem um modelo, usa ele
    if len(self.models) == 1:
        return self.models[0]['name']
    
    # Gera número aleatório entre 0 e total_weight
    rand = random.uniform(0, self.total_weight)
    
    # Percorre os modelos somando os pesos
    cumulative = 0
    for model in self.models:
        cumulative += model['weight']
        if rand <= cumulative:
            return model['name']  # Achou o modelo!
```

### **Exemplo prático com pesos [2.0, 1.0, 1.0]:**

```
Números possíveis: 0.0 a 4.0

llama3 (peso 2.0): 0.0 a 2.0  ← 50% de chance
mistral (peso 1.0): 2.0 a 3.0 ← 25% de chance
neural-chat (peso 1.0): 3.0 a 4.0 ← 25% de chance

Se rand = 1.7 → caiu no llama3
Se rand = 2.5 → caiu no mistral
Se rand = 3.8 → caiu no neural-chat
```

### **Registro da seleção:**
```python
self.model_selection_log.append({
    'timestamp': '2026-02-22T10:30:15',    # Quando foi escolhido
    'model': 'llama3',                     # Qual modelo
    'random_value': 1.7,                   # Número sorteado
    'weight': 2.0                          # Peso do modelo
})
```

---

## 💾 3. Método `generate_with_model()` - Gerando a Resposta

Este método gera a resposta com o modelo escolhido, mas com **várias camadas de segurança**.

### **Camada 1: Cache**
```python
cache_key = hashlib.md5(f"{prompt}{model_name}".encode()).hexdigest()

if cache_key in self.response_cache:
    return self.response_cache[cache_key]  # Resposta já existe!
```

**Por que cache?** Se o mesmo prompt aparecer de novo (ex: mesmo cliente reenviando), não precisa gerar outra vez.

### **Camada 2: Tentativa principal**
```python
try:
    response = chat(model=model_name, messages=[...], timeout=45)
    result = response["message"]["content"]
    self.response_cache[cache_key] = result
    return result
```

### **Camada 3: Fallback por variante**
```python
# Se o modelo não for encontrado (ex: "llama3" vs "llama3:latest")
if "not found" in error_msg:
    # Tenta outras versões do mesmo modelo
    for available in self.available_models:
        if available.startswith(base_name):
            # Tenta com a variante
```

### **Camada 4: Fallback para outro modelo**
```python
# Se a variante também falhar, tenta QUALQUER outro modelo disponível
for fallback_model in self.available_models:
    if fallback_model != model_name:
        try:
            # Tenta com outro modelo
```

### **Camada 5: Resposta genérica (último recurso)**
```python
fallback_response = """Obrigado pelo seu contato!

Nossa equipe analisará sua mensagem cuidadosamente e responderá em breve...

Atenciosamente,
Equipe de Atendimento"""
```

### **Árvore de decisão do fallback:**
```
Tenta modelo original
    ↓
Falhou? → Tenta variante (llama3 → llama3:latest)
    ↓
Falhou? → Tenta outros modelos disponíveis
    ↓
Falhou? → Usa resposta genérica
    ↓
✅ Nunca deixa o cliente sem resposta!
```

---

## 🧪 4. Método `run_ab_test()` - Executando o Experimento

Este método orquestra todo o processo:

```python
def run_ab_test(self, email_data, prompt, intentions):
    # 1. ESCOLHE: Qual modelo vai responder?
    model_selected = self.select_model()
    config.logger.info(f"🔬 A/B Testing: modelo selecionado → {model_selected}")
    
    # 2. GERA: Cria a resposta com o modelo escolhido
    response = self.generate_with_model(prompt, model_selected)
    
    # 3. REGISTRA: Salva no banco para análise futura
    response_id = self.db.save_ab_response(
        email_data, model_selected, response, intentions
    )
    
    # 4. RETORNA: Tudo que precisamos
    return response, model_selected, response_id
```

### **Fluxo completo:**
```
Email do cliente
    ↓
Cria prompt com contexto
    ↓
run_ab_test()
    ↓
├── select_model() → "llama3"
├── generate_with_model() → "Prezado cliente..."
├── save_ab_response() → ID #42
└── Retorna (resposta, "llama3", 42)
    ↓
Email é enviado ao cliente
    ↓
(Depois) LLM Juiz avalia usando o ID 42
```

---

## 📊 5. Método `get_selection_stats()` - Estatísticas

```python
def get_selection_stats(self):
    if not self.model_selection_log:
        return {}
    
    # Conta quantas vezes cada modelo foi escolhido
    counts = Counter([entry['model'] for entry in self.model_selection_log])
    total = len(self.model_selection_log)
    
    stats = {}
    for model, count in counts.items():
        stats[model] = {
            'count': count,
            'percentage': (count / total * 100)
        }
    
    return stats
```

### **Exemplo de retorno:**
```python
{
    'llama3': {'count': 157, 'percentage': 52.3},
    'mistral': {'count': 78, 'percentage': 26.0},
    'neural-chat': {'count': 65, 'percentage': 21.7}
}
```

**Importante:** Isso mostra o que REALMENTE aconteceu, não apenas a probabilidade teórica!

---

## ⚖️ Pesos vs Realidade

### **O que era esperado (teoria):**
```python
Configuração:
- llama3: peso 2.0 (50% de chance)
- mistral: peso 1.0 (25% de chance)
- neural-chat: peso 1.0 (25% de chance)
```

### **O que pode acontecer (prática):**
```python
Após 300 seleções:
- llama3: 157 vezes (52.3%)  ← Perto do esperado
- mistral: 78 vezes (26.0%)   ← Perto do esperado
- neural-chat: 65 vezes (21.7%) ← Um pouco abaixo

# Com mais amostras, tende a ficar mais próximo dos pesos
```

---

## 🗄️ 6. Cache Inteligente

```python
self.response_cache = {}

# Gera chave única baseada no prompt + modelo
cache_key = hashlib.md5(f"{prompt}{model_name}".encode()).hexdigest()
```

### **Exemplo de cache em ação:**
```python
# Primeira vez que aparece este email
cache = {}  # Vazio
→ Gera resposta, salva no cache

# Mesmo cliente reenvia o mesmo email (ou parecido)
cache = {"abc123": "Prezado cliente..."}
→ Retorna resposta do cache (instantâneo!)

# Economia: 5 segundos de processamento por resposta em cache!
```

---

## 🛡️ Sistema de Fallback em Ação

### **Cenário 1: Modelo não instalado**
```python
Tentou: "llama3:70b" (não instalado)
    ↓
"not found" detectado
    ↓
Busca variantes: "llama3:latest" (instalado!)
    ↓
Usa variante com sucesso
```

### **Cenário 2: Ollama travou**
```python
Tentou: "llama3" (timeout)
    ↓
Tenta "mistral" (também timeout)
    ↓
Tenta "neural-chat" (também timeout)
    ↓
Usa resposta genérica
    ↓
Cliente recebe resposta, não fica no vácuo!
```

### **Cenário 3: Modelo específico removido**
```python
Config ainda tem "neural-chat" mas foi removido
    ↓
Tentativa falha
    ↓
Fallback para outros modelos
    ↓
Sistema continua funcionando!
```

---

## 📈 Exemplo Completo de Uso

```python
# 1. Configuração
models = [
    {"name": "llama3", "weight": 3.0},  # Novo modelo favorito
    {"name": "mistral", "weight": 1.0},
    {"name": "llama3.1", "weight": 2.0}
]

# 2. Sistema inicia
ab_test = ABTestingSystem(mlops_db)
# Log: 
# 🎲 A/B Testing ativo com 3 modelo(s)
#    • llama3 (peso: 3.0)
#    • mistral (peso: 1.0)  
#    • llama3.1 (peso: 2.0)
# 📊 Probabilidades: llama3 50%, mistral 16.7%, llama3.1 33.3%

# 3. Processa 100 emails
for email in emails:
    response, model, id = ab_test.run_ab_test(email, prompt, intentions)

# 4. Verifica estatísticas
stats = ab_test.get_selection_stats()
# Resultado aproximado:
# - llama3: 52 emails (52%)
# - mistral: 15 emails (15%)
# - llama3.1: 33 emails (33%)
```

---

## 🎯 Benefícios do Sistema

| Benefício | Como é alcançado |
|-----------|------------------|
| **Experimentos controlados** | Pesos definem probabilidades |
| **Zero downtime** | Múltiplos fallbacks |
| **Economia de recursos** | Cache de respostas |
| **Dados para decisões** | Log de todas as seleções |
| **Adaptabilidade** | Fallbacks automáticos |
| **Transparência** | Logs detalhados de cada escolha |

---

## ⚠️ Possíveis Problemas e Soluções

### **Problema 1: Distribuição muito desigual**
```bash
llama3: 90%, mistral: 10% (mas pesos eram 50/50)
```
✅ **Solução**: Aumente o número de amostras (lei dos grandes números)

### **Problema 2: Cache muito grande**
```python
# Se o cache crescer demais, pode consumir muita memória
```
✅ **Solução**: Implementar limite de tamanho ou expiração

### **Problema 3: Fallback lento**
```python
# Tentar vários modelos em sequência pode demorar
```
✅ **Solução**: Timeouts menores nos fallbacks (30s vs 45s)

---

## 📊 Métricas Coletadas

Para cada seleção, o sistema registra:
- **Timestamp**: Quando foi feita
- **Modelo**: Qual foi escolhido
- **Valor aleatório**: O número sorteado
- **Peso**: O peso do modelo na época

Isso permite:
- Verificar se a distribuição está correta
- Auditar decisões passadas
- Detectar padrões suspeitos

---

## 🏆 Resumo da Classe

| Característica | Descrição |
|---------------|-----------|
| **Função** | Gerenciar testes A/B entre modelos |
| **Seleção** | Probabilística baseada em pesos |
| **Fallbacks** | 5 camadas de segurança |
| **Cache** | Evita reprocessamento |
| **Logs** | Registro detalhado de cada escolha |
| **Integração** | Salva no MLOpsDatabase |

---

## 🔗 Relação com Outras Classes

```
MLOpsConfig (define modelos e pesos)
    ↓
ModelChecker (filtra modelos disponíveis)
    ↓
ABTestingSystem (executa testes)
    ↓
├── MLOpsDatabase (salva resultados)
└── LLMJudge (avalia respostas)
    ↓
Dashboard (mostra estatísticas)
```

---

**Em resumo**: O `ABTestingSystem` é o **cientista dos experimentos**, garantindo que cada modelo tenha sua chance de mostrar do que é capaz, enquanto mantém o sistema robusto e sempre funcionando! 🎲🚀✨