A classe `IntentionDetector` é o sistema de classificação simplificado do agente de emails. Ela atua como um "analista de conteúdo" que identifica a intenção principal do cliente usando um sistema baseado em palavras-chave, permitindo direcionar a resposta correta.

## 🏗️ Estrutura da Classe

### **Propósito**
- Analisar conteúdo de emails para detectar intenções
- Mapear palavras-chave para categorias de atendimento
- Fornecer scores de confiança para cada detecção
- Garantir fallback para emails não classificáveis

---

## 🔧 Atributos da Classe

### **1. Dicionário de Palavras-Chave**
```python
self.keywords = {
    'pedido': ['orçamento', 'pedido', 'comprar', 'cotação', 'preço', 'valor', 'quantidade'],
    'duvida': ['dúvida', 'duvida', 'pergunta', 'como funciona', 'informação'],
    'reclamacao': ['reclamação', 'reclamacao', 'problema', 'erro', 'defeito', 'quebrado', 'troc'],
    'negociacao': ['proposta', 'negociar', 'desconto', 'melhor preço', 'condições']
}
```
**Utilidade**:

#### **Mapeamento Intenção → Keywords**:
| Intenção | Palavras-Chave | Cobertura Semântica |
|----------|---------------|---------------------|
| **pedido** | `orçamento`, `pedido`, `comprar`, `cotação`, `preço`, `valor`, `quantidade` | Vendas, interesse em compra |
| **duvida** | `dúvida`, `pergunta`, `como funciona`, `informação` | Busca de informações |
| **reclamacao** | `reclamação`, `problema`, `erro`, `defeito`, `quebrado`, `troc` | Problemas, insatisfação |
| **negociacao** | `proposta`, `negociar`, `desconto`, `melhor preço`, `condições` | Barganha, condições especiais |

#### **Características do Dicionário**:
1. **Minúsculas**: Todas keywords em minúsculo (case-insensitive depois)
2. **Variações**: Inclui `dúvida` (com acento) e `duvida` (sem acento)
3. **Stemming básico**: `troc` cobre "troca", "trocar", "trocas"
4. **Frases multi-word**: `melhor preço`, `como funciona`

---

## ⚙️ Métodos da Classe

### **1. `__init__(self)` - Construtor**
```python
def __init__(self):
    self.keywords = { ... }  # Inicializa dicionário
```
**Utilidade**: 
- **Configuração hardcoded**: Simples, sem arquivos externos
- **Facilidade de manutenção**: Tudo em um lugar visível
- **Performance**: Em memória, zero I/O

### **2. `detect_intentions(self, corpo_email, assunto)` - Método Principal**

#### **Preparação do Texto**
```python
texto = f"{assunto} {corpo_email}".lower()
```
**Utilidade**:
- **Concatenação**: Assunto + corpo para análise completa
- **Case folding**: `.lower()` torna busca case-insensitive
- **Espaço como separador**: Garante que palavras não se juntem

#### **Loop de Análise por Intenção**
```python
for intent_name, words in self.keywords.items():
    score = sum(1 for word in words if word in texto)
    if score > 0:
        intentions.append({
            'intencao': intent_name,
            'score': score,
            'confianca': min(score / 3.0, 1.0)
        })
```
**Utilidade**:

##### **Cálculo do Score**:
```python
score = sum(1 for word in words if word in texto)
# Exemplo: texto = "qual o preço do produto e quantidade?"
# Keywords pedido: ['preço', 'valor', 'quantidade']
# score = 2 (preço + quantidade)
```

##### **Estrutura do Resultado**:
```python
{
    'intencao': 'pedido',      # Nome da intenção
    'score': 2,                # Quantas keywords encontradas
    'confianca': 0.666...      # score / 3, limitado a 1.0
}
```

##### **Lógica de Confiança**:
```python
confianca = min(score / 3.0, 1.0)
# score 1 → confiança 0.33
# score 2 → confiança 0.66  
# score 3+ → confiança 1.0
# Limite em 3: Diminishing returns além disso
```

#### **Fallback para Casos Não Classificados**
```python
return intentions if intentions else [
    {'intencao': 'geral', 'score': 1, 'confianca': 0.5}
]
```
**Utilidade**:
- **Never return empty**: Sempre retorna pelo menos uma intenção
- **Intenção "geral"**: Para emails que não se encaixam nas categorias
- **Confiança baixa (0.5)**: Indica ao sistema que é uma classificação fraca

---

## 🔄 Fluxo de Detecção de Intenções

```mermaid
graph TD
    A[Recebe email] --> B[Concatena assunto + corpo]
    B --> C[Converte para minúsculas]
    C --> D[Inicializa lista vazia]
    
    D --> E{Itera sobre intenções}
    E --> F[pedido]
    E --> G[duvida]
    E --> H[reclamacao]
    E --> I[negociacao]
    
    F --> J[Conta keywords encontradas]
    G --> J
    H --> J
    I --> J
    
    J --> K{score > 0?}
    K -->|Sim| L[Adiciona à lista]
    K -->|Não| M[Pula]
    
    L --> N{Próxima intenção?}
    N -->|Sim| E
    N -->|Não| O{Lista vazia?}
    
    O -->|Não vazia| P[Retorna intenções]
    O -->|Vazia| Q[Retorna fallback: 'geral']
```

---

## 📊 Exemplos de Detecção em Ação

### **Cenário 1: Pedido Simples**
```python
# Email: "Gostaria de um orçamento para 10 unidades"
# Assunto: "Cotação"
# texto.lower() = "cotação gostaria de um orçamento para 10 unidades"

# Análise:
# pedido: 'orçamento' ✓, 'cotação' ✓, 'quantidade' (10 unidades) ✓ → score=3
# duvida: 0
# reclamacao: 0  
# negociacao: 0

# Resultado:
[{'intencao': 'pedido', 'score': 3, 'confianca': 1.0}]
```

### **Cenário 2: Reclamação com Dúvida**
```python
# Email: "Produto veio quebrado, como faço a troca?"
# Assunto: "Problema com entrega"
# texto = "problema com entrega produto veio quebrado, como faço a troca?"

# Análise:
# reclamacao: 'problema' ✓, 'quebrado' ✓, 'troc' (troca) ✓ → score=3
# duvida: 'como' (como faço) → score=1

# Resultado:
[
    {'intencao': 'reclamacao', 'score': 3, 'confianca': 1.0},
    {'intencao': 'duvida', 'score': 1, 'confianca': 0.33}
]
```

### **Cenário 3: Negociação**
```python
# Email: "Tem desconto para compra no PIX?"
# Assunto: "Proposta"
# texto = "proposta tem desconto para compra no pix?"

# Análise:
# negociacao: 'proposta' ✓, 'desconto' ✓ → score=2
# pedido: 'compra' ✓ → score=1

# Resultado:
[
    {'intencao': 'negociacao', 'score': 2, 'confianca': 0.66},
    {'intencao': 'pedido', 'score': 1, 'confianca': 0.33}
]
```

### **Cenário 4: Email Não Classificável**
```python
# Email: "Bom dia! Tudo bem?"
# Assunto: "Saudações"
# texto = "saudações bom dia! tudo bem?"

# Análise:
# Nenhuma keyword encontrada → intentions = []

# Resultado (fallback):
[{'intencao': 'geral', 'score': 1, 'confianca': 0.5}]
```

---

## ⚠️ Limitações e Considerações Atuais

### **1. Substring Matching Simples**
```python
# Problema: "preço" também encontra "emprego", "apreço"
if word in texto:  # ⬅️ Matching ingênuo
```
**Impacto**: Falsos positivos possíveis

### **2. Sem Stemming Avançado**
```python
# "troc" cobre "troca", mas não cobre "trocado", "trocando"
# "comprar" não cobre "compra", "comprou", "comprando"
```
**Impacto**: Perde variações morfológicas

### **3. Sem Análise de Contexto**
```python
# "Não tenho dúvidas" vs "Tenho dúvidas"
# Ambas contam como 'duvida'
```
**Impacto**: Não detecta negações

### **4. Dicionário Estático e Limitado**
```python
# Hardcoded, não aprende com novos emails
# Não cobre sinônimos: "valor" ≠ "custo", "preço" ≠ "tarifa"
```
**Impacto**: Cobertura limitada do vocabulário

### **5. Sem Ordem ou Posição**
```python
# "preço" no assunto vs no corpo tem mesmo peso
# "preço" mencionado 10x vs 1x tem mesmo score (apenas presence)
```
**Impacto**: Não captura ênfase

---

## 🛠️ Integração com o Sistema

### **Uso no EmailAgent**
```python
class EmailAgent:
    def process_emails(self):
        for email in emails:
            intentions = self.detector.detect_intentions(
                email['corpo'], 
                email['assunto']
            )
            config.logger.info(f"🎯 Intenções: {[i['intencao'] for i in intentions]}")
            # Passa para RAGManager e geração de resposta
```

### **Uso no RAGManager**
```python
class RAGManager:
    def get_relevant_context(self, email_corpo, intencoes):
        intencoes_str = [i['intencao'] for i in intencoes]
        # Usa intenções para selecionar contexto
        if any(i in intencoes_str for i in ['pedido', 'negociacao']):
            # Retorna contexto de produtos
```

---

## 🎯 Resumo da Utilidade Atual

1. **Funcionalidade Imediata**: Sistema já opera e classifica emails
2. **Simplicidade Extrema**: Fácil de entender, debugar e modificar
3. **Cobertura Razoável**: Cobre casos comuns de atendimento ao cliente
4. **Múltiplas Intenções**: Captura emails complexos com múltiplas necessidades
5. **Fallback Seguro**: Nunca falha, sempre retorna algo útil
6. **Integração Limpa**: Interface simples com resto do sistema
7. **Performance Excelente**: Milissegundos por email, zero dependências externas
8. **Transparência Total**: Fácil ver porque classificou de determinada forma

---

**Estado Atual**: O IntentionDetector é um exemplo de **"simplicidade inteligente"** que resolve o problema de classificação com abordagem mínima mas efetiva para esse caso. É o tipo de código que "funciona hoje" mas tem caminho claro para evoluir conforme o sistema cresce.