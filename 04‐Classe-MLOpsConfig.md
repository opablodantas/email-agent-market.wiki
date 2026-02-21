
# ⚙️ Classe MLOpsConfig - Configurações do Sistema MLOPS

## Visão Geral

A classe `MLOpsConfig` é o **painel de controle** de todas as configurações de Machine Learning Operations (MLOps) do sistema. É aqui que você define como o A/B Testing vai funcionar, quais modelos serão testados e como as respostas serão avaliadas.

---

## 📋 Estrutura da Classe

```python
class MLOpsConfig:
    """Configurações do sistema MLOPS"""
    # ... configurações ...
```

---

## 🎲 Configurações de A/B Testing

### **1. `AB_MODELS` - Modelos em Teste**
```python
AB_MODELS = [
    {"name": "llama3", "description": "Llama 3 Padrão", "weight": 1.0},
    {"name": "mistral", "description": "Mistral 7B", "weight": 1.0},
    {"name": "llama3.1:8b", "description": "Llama 3.1 8B", "weight": 1.0},
    {"name": "neural-chat", "description": "Neural Chat 7B", "weight": 1.0},
]
```

**O que é**: Lista de modelos de IA que serão testados e comparados.

**Cada modelo tem:**
- **`name`**: Nome exato do modelo no Ollama (como você chama ele)
- **`description`**: Descrição amigável para humanos entenderem
- **`weight`**: Peso/importância do modelo na seleção aleatória

**Como funciona o peso:**
- Peso `1.0` = chance normal de ser escolhido
- Peso `2.0` = 2x mais chances que os outros
- Peso `0.5` = metade das chances

**Exemplo prático:**
```python
# Modelo com peso maior = mais chances de ser testado
{"name": "llama3", "description": "Nosso preferido", "weight": 2.0}
```

No caso acima, todos os modelos tem a mesma chance de serem escolhido

---

## ⚖️ Configurações do LLM Juiz

### **2. `EVALUATION_CRITERIA` - Critérios de Avaliação**
```python
EVALUATION_CRITERIA = [
    "clareza",                # A resposta é fácil de entender?
    "precisão",               # Usou informações corretas?
    "empatia",                # Demonstrou compreensão do problema?
    "profissionalismo",       # Manteve tom profissional?
    "ação_concreta",          # Propôs soluções claras?
    "alinhamento_politicas"   # Seguiu as regras da empresa?
]
```

**O que é**: São os 6 aspectos que o LLM Juiz vai avaliar em cada resposta.

**Nota para cada critério**: De 0 a 100
- **0-50**: Precisa melhorar
- **51-80**: Bom
- **81-100**: Excelente

**Nota final**: Média de todos os critérios

### **3. `JUDGE_MODEL` - Modelo Juiz**
```python
JUDGE_MODEL = "llama3"  # Modelo que vai avaliar as respostas
```

**O que é**: Define qual modelo de IA será o "juiz" que vai dar notas para as respostas dos outros modelos.

**Por que `llama3`?**
- É rápido o suficiente
- Tem bom senso crítico
- Disponível em qualquer instalação do Ollama

### **4. `JUDGE_TEMPERATURE` - Temperatura do Juiz**
```python
JUDGE_TEMPERATURE = 0.2
```

**O que é**: Controla o quão "criativo" ou "rígido" o juiz vai ser.

**Valores:**
- **0.0**: Sempre dá a mesma nota (muito rígido)
- **0.2**: (ATUAL) Consistente mas com pouca variação
- **0.5**: Mais flexível
- **1.0**: Muito criativo (imprevisível)

**Recomendação**: Manter entre 0.1 e 0.3 para avaliações consistentes

### **5. `JUDGE_MAX_TOKENS` - Tamanho Máximo**
```python
JUDGE_MAX_TOKENS = 500
```

**O que é**: Limite de palavras na avaliação do juiz.

**500 tokens** ≈ 350-400 palavras em português

---

## 📊 Configurações do Dashboard

### **6. `DASHBOARD_UPDATE_INTERVAL` - Atualização**
```python
DASHBOARD_UPDATE_INTERVAL = 300  # 5 minutos em segundos
```

**O que é**: De quanto em quanto tempo o dashboard busca dados novos do banco.

**Valores comuns:**
- 60 = 1 minuto (muito frequente)
- 300 = 5 minutos (recomendado)
- 600 = 10 minutos (econômico)

### **7. `DASHBOARD_MAX_ITEMS` - Itens Máximos**
```python
DASHBOARD_MAX_ITEMS = 50
```

**O que é**: Quantas avaliações recentes aparecem no dashboard.

---

## 🗄️ Configurações de Banco de Dados

### **8. `DB_MLOPS` - Nome do Banco**
```python
DB_MLOPS = "mlops.db"
```

**O que é**: Nome do arquivo SQLite que guarda todas as estatísticas MLOPS.

**O que tem dentro:**
- Tabela `ab_responses`: Todas as respostas geradas
- Tabela `llm_evaluations`: Todas as avaliações
- Tabela `model_usage_stats`: Estatísticas de uso

---

## 🧪 Controle de Experimentos

### **9. `ENABLE_AB_TESTING` - Ligar/Desligar A/B Testing**
```python
ENABLE_AB_TESTING = True
```

**O que faz**: 
- `True` = Sistema testa vários modelos aleatoriamente
- `False` = Usa sempre o primeiro modelo da lista

**Quando desligar?**
- Em produção com modelo já definido
- Para testes rápidos
- Se estiver com pouca memória

### **10. `ENABLE_AUTO_EVALUATION` - Avaliação Automática**
```python
ENABLE_AUTO_EVALUATION = True
```

**O que faz**: 
- `True` = Cada resposta é avaliada pelo LLM Juiz
- `False` = Pula a avaliação (mais rápido, menos dados)

**Quando desligar?**
- Se quiser economizar processamento
- Durante testes de carga

### **11. `SAVE_ALL_RESPONSES` - Salvar Todas as Respostas**
```python
SAVE_ALL_RESPONSES = True
```

**O que faz**: 
- `True` = Guarda tudo no banco de dados
- `False` = Guarda só as avaliações

---

## 📝 Configuração de Log

### **12. `EVALUATIONS_LOG_FILE` - Arquivo de Log**
```python
EVALUATIONS_LOG_FILE = "avaliacoes_llm_juiz.txt"
```

**O que é**: Arquivo de texto onde são salvas TODAS as avaliações completas.

**Conteúdo do arquivo:**
```
================================================================================
AVALIAÇÃO #42 - 21/02/2026 14:35:22
================================================================================
📧 Cliente: cliente@email.com
🤖 Modelo: llama3
📊 Notas: Clareza 92, Precisão 88, ...
💬 Feedback: Resposta clara e objetiva...
================================================================================
```

**Vantagens do formato TXT:**
- Pode ser aberto em qualquer editor
- Fácil de compartilhar
- Não precisa de ferramentas especiais
- Histórico completo e legível

---

## 🎯 Resumo das Configurações

| Configuração | Valor Padrão | O que Controla |
|--------------|--------------|----------------|
| `AB_MODELS` | 4 modelos | Quais IAs estão em teste |
| `EVALUATION_CRITERIA` | 6 critérios | O que é avaliado |
| `JUDGE_MODEL` | "llama3" | Quem avalia |
| `JUDGE_TEMPERATURE` | 0.2 | Rigor do juiz |
| `ENABLE_AB_TESTING` | True | Testar múltiplos modelos |
| `ENABLE_AUTO_EVALUATION` | True | Avaliar automaticamente |
| `EVALUATIONS_LOG_FILE` | "avaliacoes_llm_juiz.txt" | Onde salva os logs |

---

## 💡 Dicas de Configuração

### **Para começar (iniciante):**
```python
# Use o padrão, já está otimizado
AB_MODELS = [...]  # Mantém como está
ENABLE_AB_TESTING = True
```

### **Para produção (quando já escolheu o melhor modelo):**
```python
ENABLE_AB_TESTING = False  # Usa só o melhor modelo
# Mas mantém avaliação ligada pra monitorar qualidade
ENABLE_AUTO_EVALUATION = True
```

### **Para testes rápidos (desenvolvimento):**
```python
ENABLE_AUTO_EVALUATION = False  # Pula avaliação (mais rápido)
DASHBOARD_UPDATE_INTERVAL = 60   # Atualiza a cada 1 minuto
```

### **Para análise detalhada (pesquisa):**
```python
AB_MODELS = [
    {"name": "llama3", "weight": 1.0},
    {"name": "llama3.1:8b", "weight": 1.0},
    {"name": "mistral", "weight": 1.0},
    # Testa todos igualmente
]
JUDGE_TEMPERATURE = 0.1  # Juiz bem rígido
```

---

## 🔧 Como Modificar

### **Adicionar novo modelo:**
```python
AB_MODELS = [
    # ... modelos existentes ...
    {"name": "novo-modelo", "description": "Modelo Novo", "weight": 1.0},
]
```

### **Dar mais chances para um modelo:**
```python
AB_MODELS = [
    {"name": "llama3", "description": "Nosso melhor", "weight": 3.0},  # 3x mais chances
    {"name": "mistral", "description": "Teste", "weight": 1.0},
]
```

### **Mudar o juiz:**
```python
JUDGE_MODEL = "mistral"  # Agora o Mistral que avalia
JUDGE_TEMPERATURE = 0.3  # Um pouco mais flexível
```

---

## 📊 Impacto no Sistema

Cada configuração afeta:

| Configuração | Afeta... |
|--------------|----------|
| `AB_MODELS` | Quantidade de memória RAM usada |
| `ENABLE_AUTO_EVALUATION` | Velocidade de processamento |
| `DASHBOARD_UPDATE_INTERVAL` | Carga no banco de dados |
| `JUDGE_TEMPERATURE` | Consistência das notas |

---

**Resumo**: A classe `MLOpsConfig` é o coração das configurações de Machine Learning do sistema. Mexa com cuidado e sempre teste depois de cada alteração! 😊