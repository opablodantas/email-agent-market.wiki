 
# 🔍 Classe ModelChecker - Verificador de Modelos do Ollama

## 🎯 Visão Geral

A classe `ModelChecker` é como um **inventário inteligente** que verifica quais modelos de IA estão realmente instalados no seu computador. Pense nela como um "fiscal de estoque" que confere se os modelos que você quer usar estão disponíveis.

```python
# O que ela faz:
1. Pergunta ao Ollama: "Quais modelos você tem instalados?"
2. Compara com a lista de modelos que queremos testar
3. Ajusta a lista para usar SÓ os que existem
4. Se não achar nada, usa um modelo padrão (llama3)
```

---

## 🧠 Por que essa classe é necessária?

### **Problema que resolve:**
```python
# Imagine que você configurou:
AB_MODELS = ["llama3", "mistral", "gpt-4"]

# Mas no seu computador só tem:
Ollama instalado = ["llama3"]

# Sem o ModelChecker:
❌ O sistema tentaria usar "mistral" e daria erro!
❌ Toda resposta falharia!
❌ Experimento A/B Testing quebrado!

# Com o ModelChecker:
✅ Detecta que só tem "llama3"
✅ Ajusta a configuração automaticamente
✅ Sistema funciona perfeitamente!
```

---

## 📋 Estrutura da Classe

```python
class ModelChecker:
    """Verifica quais modelos LLM estão disponíveis no Ollama"""
    
    @staticmethod
    def get_available_models():
        # Pergunta ao Ollama: "O que você tem instalado?"
        
    @staticmethod
    def filter_available_models(configured_models):
        # Filtra a lista, mantendo só os disponíveis
```

**Por que `@staticmethod`?**
- Não precisa criar um objeto da classe
- Pode ser chamado diretamente: `ModelChecker.get_available_models()`
- Funciona como uma "função utilitária" organizada

---

## 🔎 1. Método `get_available_models()`

### **O que faz**: Pergunta ao Ollama quais modelos estão instalados

```python
@staticmethod
def get_available_models():
    try:
        import subprocess
        # Executa comando: ollama list
        result = subprocess.run(['ollama', 'list'], 
                              capture_output=True, text=True, timeout=5)
        
        # Processa a resposta...
        return models_list
    except:
        return ['llama3']  # Fallback seguro
```

### **Fluxo detalhado:**

```
1. TENTA executar: ollama list
        ↓
2. CONSEGUIU? → Processa a lista de modelos
        ↓        Extrai os nomes
        ↓        Retorna ["llama3", "mistral", ...]
        ↓
3. FALHOU? (timeout, erro, etc)
        ↓
4. USA FALLBACK → ["llama3"] (nunca deixa o sistema quebrar)
```

### **Exemplo de execução:**
```bash
$ ollama list
NAME                    ID              SIZE    MODIFIED
llama3:latest           365c0bd3c000    4.7 GB  2 days ago
mistral:latest          f9a9c8d8d8f0    4.1 GB  5 days ago
```

```python
# O método retorna:
models = ["llama3:latest", "mistral:latest"]
```

### **Camadas de proteção (fallbacks):**

| Problema | Ação | Resultado |
|----------|------|-----------|
| Ollama não instalado | Log de aviso | Usa `llama3` |
| Comando demora >5s | Timeout | Usa `llama3` |
| Erro inesperado | Captura exceção | Usa `llama3` |
| Lista vazia | Fallback | Usa `llama3` |

**Filosofia**: "É melhor ter um modelo funcionando do que nenhum modelo!"

---

## 🔧 2. Método `filter_available_models()`

### **O que faz**: Compara a lista desejada com a lista disponível

```python
@staticmethod
def filter_available_models(configured_models):
    # configured_models = [
    #     {"name": "llama3", "weight": 1.0},
    #     {"name": "mistral", "weight": 1.0},
    # ]
    
    available_models = ModelChecker.get_available_models()  # ["llama3"]
    
    filtered = []  # Só os que existem
    
    for model in configured_models:
        if model['name'] in available_models:
            filtered.append(model)  # OK, modelo existe
        else:
            # Tenta encontrar variação (llama3 vs llama3:latest)
            busca_variante()
    
    return filtered
```

### **Lógica de matching inteligente:**

#### **Caso 1: Match exato**
```python
Configurado: "llama3"
Disponível:  ["llama3", "mistral"]
Resultado: ✅ USA "llama3"
```

#### **Caso 2: Match por variante**
```python
Configurado: "llama3" 
Disponível:  ["llama3:latest", "mistral:7b"]
Resultado: ✅ USA "llama3:latest" (mesmo nome base)
```

#### **Caso 3: Não encontrado**
```python
Configurado: "gpt-4"
Disponível:  ["llama3", "mistral"]
Resultado: ⚠️ PULA e avisa
```

### **Exemplo completo:**

```python
# Lista que queremos testar
configurados = [
    {"name": "llama3", "weight": 1.0},
    {"name": "mistral", "weight": 1.0},
    {"name": "neural-chat", "weight": 1.0},
]

# O que está instalado
disponiveis = ["llama3:latest", "mistral:7b"]

# Aplicando o filtro:
filtered = ModelChecker.filter_available_models(configurados)

# Resultado:
[
    {"name": "llama3:latest", "weight": 1.0},  # ✓ match variante
    {"name": "mistral:7b", "weight": 1.0},     # ✓ match variante
    # neural-chat foi pulado (não encontrado)
]
```

---

## 📊 Logs e Feedback Visual

A classe é **muito comunicativa** - ela mostra exatamente o que está acontecendo:

### **Cenário 1: Tudo certo**
```bash
📋 Modelos detectados no Ollama: ['llama3:latest', 'mistral:7b', 'neural-chat:latest']
✅ Modelo llama3 disponível (match exato)
✅ Usando variante mistral:7b para mistral
✅ Modelo neural-chat disponível (match exato)
🎯 Modelos ativos no A/B Testing: ['llama3:latest', 'mistral:7b', 'neural-chat:latest']
   • llama3:latest: peso 1.0 (33.3% de chance)
   • mistral:7b: peso 1.0 (33.3% de chance)
   • neural-chat:latest: peso 1.0 (33.3% de chance)
```

### **Cenário 2: Modelos faltando**
```bash
📋 Modelos detectados no Ollama: ['llama3:latest']
✅ Modelo llama3 disponível (match exato)
⚠️ Modelo mistral não encontrado. Pulando...
⚠️ Modelo neural-chat não encontrado. Pulando...
🎯 Modelos ativos no A/B Testing: ['llama3:latest']
   • llama3:latest: peso 1.0 (100.0% de chance)
```

### **Cenário 3: Ollama não rodando**
```bash
⚠️ O Ollama pode não estar rodando ou 'ollama list' falhou
⚠️ Nenhum modelo configurado encontrado. Usando llama3 como fallback.
🎯 Modelos ativos no A/B Testing: ['llama3']
   • llama3: peso 1.0 (100.0% de chance)
```

---

## 🛡️ Sistema de Fallback em Ação

A classe tem **múltiplas camadas de segurança**:

```python
# Camada 1: Timeout no comando
except subprocess.TimeoutExpired:
    return ['llama3']  # Resposta rápida, não trava o sistema

# Camada 2: Erro genérico
except Exception as e:
    return ['llama3']  # Seguro contra qualquer imprevisto

# Camada 3: Nenhum modelo encontrado
if not filtered:
    return [{"name": "llama3", "weight": 1.0}]  # Sempre tem um modelo
```

**Garantia**: O sistema **NUNCA** fica sem modelos para testar!

---

## 🔄 Integração com o Sistema

No final do arquivo, a mágica acontece:

```python
# Atualiza a lista de modelos com apenas os disponíveis
config.mlops.AB_MODELS = ModelChecker.filter_available_models(config.mlops.AB_MODELS)
```

**O que essa linha faz:**
1. Pega a lista de modelos que o usuário configurou
2. Passa pelo `ModelChecker` que filtra só os disponíveis
3. **Substitui** a configuração original pela lista filtrada
4. Agora o A/B Testing só testa modelos que realmente existem!

---

## 💡 Exemplos Práticos de Uso

### **Exemplo 1: Usuário com muitos modelos**
```python
# Configuração original (otimista)
AB_MODELS = ["llama3", "mistral", "llama3.1", "neural-chat", "codellama"]

# ModelChecker descobre que só tem 3 instalados
disponiveis = ["llama3", "mistral", "neural-chat"]

# Sistema ajusta automaticamente
AB_MODELS_ATIVOS = ["llama3", "mistral", "neural-chat"]
```

### **Exemplo 2: Usuário com Ollama recém-instalado**
```python
# Configuração (padrão)
AB_MODELS = ["llama3", "mistral", "llama3.1"]

# Ollama só tem o padrão (llama3)
disponiveis = ["llama3"]

# Sistema funciona com 1 modelo
AB_MODELS_ATIVOS = ["llama3"]
```

### **Exemplo 3: Pesos personalizados**
```python
# Configuração com pesos diferentes
AB_MODELS = [
    {"name": "llama3", "weight": 2.0},  # 2x mais chances
    {"name": "mistral", "weight": 1.0},
]

# Só tem llama3 instalado
disponiveis = ["llama3"]

# Mantém o peso original
AB_MODELS_ATIVOS = [{"name": "llama3", "weight": 2.0}]
```

---

## 📈 Estatísticas e Distribuição

A classe também calcula e mostra a **probabilidade real** de cada modelo:

```python
total_weight = sum(model['weight'] for model in filtered)
for model in filtered:
    probability = (model['weight'] / total_weight * 100)
    # Ex: peso 2.0 em total 4.0 = 50% de chance
```

**Exemplo de distribuição:**
```python
Modelos ativos:
• llama3 (peso 2.0) → 50% de chance
• mistral (peso 1.0) → 25% de chance
• neural-chat (peso 1.0) → 25% de chance
```

---

## ⚠️ Possíveis Problemas e Soluções

### **Problema 1: "Ollama não está instalado"**
```bash
⚠️ O Ollama pode não estar rodando...
🎯 Usando llama3 como fallback.
```

✅ **Solução**: Instale o Ollama (https://ollama.com/download)

### **Problema 2: "Nenhum modelo encontrado"**
```bash
⚠️ Nenhum modelo configurado encontrado.
🎯 Usando llama3 como fallback.
```

✅ **Solução**: Execute `ollama pull llama3` para baixar o modelo padrão

### **Problema 3: "Timeout no comando"**
```bash
⚠️ Timeout ao verificar modelos. Usando fallback...
```

✅ **Solução**: Verifique se o Ollama está rodando (`ollama serve`)

---

## 🎯 Resumo da Classe

| Característica | Descrição |
|---------------|-----------|
| **Função** | Verificar modelos disponíveis no Ollama |
| **Métodos** | `get_available_models()` e `filter_available_models()` |
| **Fallback** | Sempre retorna `llama3` como plano B |
| **Logs** | Mostra tudo que está acontecendo |
| **Matching** | Inteligente (nomes exatos + variantes) |
| **Pesos** | Preserva a configuração original |

---

## 💬 Filosofia de Design

A classe `ModelChecker` foi criada com base em três princípios:

1. **Robustez**: Nunca quebrar, sempre ter um plano B
2. **Transparência**: Mostrar exatamente o que está acontecendo
3. **Inteligência**: Entender variações de nomes de modelos

```python
# Resultado final:
Um sistema que:
✅ Funciona em qualquer ambiente
✅ Se adapta ao que você tem instalado
✅ Avisa quando algo não está certo
✅ Mantém suas preferências de peso
```

---

## 🔗 Relação com Outras Classes

```
MLOpsConfig (lista desejada)
       ↓
ModelChecker (filtra disponíveis)
       ↓
ABTestingSystem (usa só os disponíveis)
       ↓
LLMJudge (avalia respostas)
       ↓
Dashboard (mostra resultados)
```

**Em resumo**: O `ModelChecker` é o **guardião** que garante que o A/B Testing só trabalhe com modelos que realmente existem, evitando erros e frustrações! 🛡️✨