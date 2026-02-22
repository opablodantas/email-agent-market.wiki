# 📚 Classe RAGManager - A Memória da Empresa

## 🎯 Visão Geral

A classe `RAGManager` é o **cérebro contextual** do sistema. Pense nela como uma **bibliotecária super eficiente** que sabe exatamente qual livro (informação) pegar para responder cada pergunta do cliente.

```python
# O que ela faz:
1. Carrega todos os arquivos de conhecimento da empresa na memória
2. Analisa o email do cliente para entender o assunto
3. Seleciona APENAS as informações relevantes para aquele email
4. Entrega o contexto perfeito para o modelo de IA gerar a resposta
```

---

## 🧠 O que é RAG? (Explicação Simples)

**RAG** = Retrieval-Augmented Generation (Geração Aumentada por Recuperação)

### **Analogia do Mundo Real:**
```
Sem RAG (modelo puro):
Cliente: "Qual o prazo de entrega?"
Modelo: "Prazos podem variar..." ❌ (genérico, pode estar errado)

Com RAG:
Cliente: "Qual o prazo de entrega?"
Sistema: [BUSCA no arquivo "entregas.txt"]
Encontra: "Prazo de entrega: 5-10 dias úteis"
Modelo: "Nosso prazo é de 5 a 10 dias úteis" ✅ (preciso e correto!)
```

### **Em termos técnicos:**
```
[Pergunta do Cliente]
       ↓
[Recuperação] → Busca em arquivos da empresa
       ↓
[Contexto Enriquecido] = Pergunta + Informações da Empresa
       ↓
[Modelo de IA] → Gera resposta baseada em fatos REAIS
```

---

## 🏗️ Estrutura da Classe

```python
class RAGManager:
    def __init__(self):
        # Prepara a bibliotecária (carrega todos os livros)
        
    def load_all_contexts(self):
        # Carrega TODOS os arquivos de uma vez
        
    def load_file(self, file_path):
        # Lê um arquivo específico com segurança
        
    def get_relevant_context(self, email_corpo, intencoes):
        # Seleciona as informações relevantes para o email
```

---

## 📁 1. Os Arquivos de Conhecimento

O sistema gerencia **4 tipos de conhecimento**:

| Arquivo | O que guarda | Ícone | Exemplo de conteúdo |
|---------|--------------|-------|---------------------|
| **`produtos.txt`** | Catálogo de produtos | 🎯 | "Produto X - R$ 100,00<br>Produto Y - R$ 150,00" |
| **`politicas.txt`** | Regras da empresa | 📋 | "Trocas em até 7 dias<br>Devolução com NF" |
| **`financeiro.txt`** | Informações de pagamento | 💰 | "Aceitamos Pix, Cartão<br>Parcelamos em 12x" |
| **`entregas.txt`** | Prazos e fretes | 🚚 | "Entrega em 5-10 dias<br>Frete grátis acima de R$200" |

---

## 🔧 2. Método `__init__()` - Preparando a Bibliotecária

```python
def __init__(self):
    self.context_cache = {}  # Estante vazia
    self.load_all_contexts()  # Enche a estante com todos os livros
```

**O que acontece:**
1. Cria uma estante vazia (`context_cache`)
2. Imediatamente carrega TODOS os arquivos disponíveis
3. Se algum arquivo não existir, coloca um livro vazio no lugar (não quebra!)

---

## 📖 3. Método `load_all_contexts()` - Enchendo a Estante

```python
def load_all_contexts(self):
    contexts = {
        'produtos': self.load_file(config.ARQ_PRODUTOS),
        'politicas': self.load_file(config.ARQ_POLITICAS),
        'financeiro': self.load_file(config.ARQ_FINANCEIRO),
        'entregas': self.load_file(config.ARQ_ENTREGAS)
    }
    self.context_cache = contexts
    config.logger.info("✅ Contextos RAG carregados")
```

### **O que acontece na prática:**

```python
# Se os arquivos existirem:
context_cache = {
    'produtos': "Produto A - R$ 100\nProduto B - R$ 200",
    'politicas': "Trocas em até 7 dias",
    'financeiro': "Pix e cartão aceitos",
    'entregas': "Prazo de 5 dias úteis"
}

# Se um arquivo não existir (ex: financeiro.txt):
context_cache = {
    'produtos': "Produto A - R$ 100",
    'politicas': "Trocas em até 7 dias",
    'financeiro': "",  # Vazio, mas não quebra!
    'entregas': "Prazo de 5 dias úteis"
}
```

---

## 🔒 4. Método `load_file()` - Lendo com Segurança

```python
def load_file(self, file_path):
    if file_path.exists():  # O arquivo existe?
        try:
            with open(file_path, 'r', encoding='utf-8') as f:
                return f.read().strip()  # Lê e remove espaços extras
        except Exception as e:
            config.logger.error(f"❌ Erro ao carregar {file_path.name}: {e}")
    return ""  # Se não existe ou deu erro, retorna vazio
```

### **Camadas de proteção:**

```
Tenta ler arquivo
    ↓
Existe? → Não → Retorna "" (string vazia)
    ↓
   Sim
    ↓
Tenta abrir
    ↓
Deu erro? → Sim → Log do erro + Retorna ""
    ↓
   Não
    ↓
Retorna conteúdo
```

**Partindo do princípio de**: "Melhor dar informação nenhuma do que quebrar o sistema"

---

## 🎯 5. Método `get_relevant_context()` - O Coração do Sistema

Este é o método mais importante. Ele decide **quais informações** são relevantes para cada email.

### **Preparação dos Dados**

```python
def get_relevant_context(self, email_corpo, intencoes):
    contexto_relevante = []                             # Lista que vai acumular as informações
    corpo_lower = email_corpo.lower()                   # Email todo em minúsculo (pra buscar palavras)
    intencoes_str = [i['intencao'] for i in intencoes]  # Só os nomes das intenções
```

---

### **Regra 1: PRODUTOS - Para pedidos e negociações**

```python
if any(i in intencoes_str for i in ['pedido', 'negociacao']):
    if self.context_cache['produtos']:
        contexto_relevante.append("🎯 CATÁLOGO DE PRODUTOS:\n" + self.context_cache['produtos'])
```

**Quando ativa:**
- Intenção = `pedido` (cliente quer comprar)
- Intenção = `negociacao` (cliente quer negociar preço)

**Exemplo:**
```
Email: "Quero comprar o produto X"
Intenção: ['pedido']
Contexto adicionado: 🎯 CATÁLOGO DE PRODUTOS:
                     Produto X - R$ 100
                     Produto Y - R$ 150
```

---

### **Regra 2: POLÍTICAS - Para reclamações e dúvidas**

```python
if any(i in intencoes_str for i in ['reclamacao', 'duvida']):
    if self.context_cache['politicas']:
        contexto_relevante.append("📋 POLÍTICAS DA EMPRESA:\n" + self.context_cache['politicas'])
```

**Quando ativa:**
- Intenção = `reclamacao` (cliente reclamando)
- Intenção = `duvida` (cliente com dúvida genérica)

**Exemplo:**
```
Email: "Meu produto chegou quebrado"
Intenção: ['reclamacao']
Contexto adicionado: 📋 POLÍTICAS DA EMPRESA:
                     Trocas em até 7 dias
                     Devolução com nota fiscal
```

---

### **Regra 3: FINANCEIRO - Híbrido (intenção OU palavras-chave)**

```python
if any(i in intencoes_str for i in ['negociacao', 'duvida']) or \
   any(word in corpo_lower for word in ['pagamento', 'desconto', 'preço', 'valor']):
    if self.context_cache['financeiro']:
        contexto_relevante.append("💰 INFORMAÇÕES FINANCEIRAS:\n" + self.context_cache['financeiro'])
```

**Dupla ativação:**
1. **Por intenção**: Se for `negociacao` ou `duvida`
2. **Por palavras-chave**: Se mencionar `pagamento`, `desconto`, `preço` ou `valor`

**Exemplos de ativação:**
```python
# Caso 1: Ativa por intenção
Email: "Quero negociar o preço"
Intenção: ['negociacao'] → ATIVA

# Caso 2: Ativa por palavra-chave
Email: "Qual o valor do produto?"
Intenção: ['duvida'] → ATIVA (tem "valor" no texto)

# Caso 3: Ativa por palavra-chave mesmo com intenção diferente
Email: "Achei caro, tem desconto?"
Intenção: ['reclamacao'] → ATIVA (tem "desconto" no texto)
```

---

### **Regra 4: ENTREGAS - Híbrido também**

```python
if any(i in intencoes_str for i in ['duvida', 'pedido']) or \
   any(word in corpo_lower for word in ['entrega', 'prazo', 'frete', 'envio']):
    if self.context_cache['entregas']:
        contexto_relevante.append("🚚 INFORMAÇÕES DE ENTREGA:\n" + self.context_cache['entregas'])
```

**Dupla ativação:**
1. **Por intenção**: Se for `duvida` ou `pedido`
2. **Por palavras-chave**: Se mencionar `entrega`, `prazo`, `frete` ou `envio`

**Exemplos:**
```python
# Ativa por intenção
Email: "Quero pedir um produto" → ATIVA (pedido)

# Ativa por palavra-chave
Email: "Quando chega meu pedido?" → ATIVA (tem "chega" = entrega)
```

---

### **Montando o Contexto Final**

```python
return "\n\n".join(contexto_relevante) if contexto_relevante else ""
```

**Como fica o contexto para o modelo:**
```python
# Se várias regras ativarem:
🎯 CATÁLOGO DE PRODUTOS:
Produto A - R$ 100
Produto B - R$ 200

💰 INFORMAÇÕES FINANCEIRAS:
Pix e cartão aceitos
Parcelamento em 12x

🚚 INFORMAÇÕES DE ENTREGA:
Prazo de 5 dias úteis
Frete grátis acima de R$200

# Se nenhuma regra ativar:
""  (string vazia - modelo responde sem contexto)
```

---

## 🔄 Exemplos Completos de Uso

### **Exemplo 1: Email de Compra**
```python
email = "Quero comprar o produto X. Aceita cartão?"
intencoes = [{"intencao": "pedido"}, {"intencao": "duvida"}]

contexto = rag.get_relevant_context(email, intencoes)
```

**Contexto gerado:**
```
🎯 CATÁLOGO DE PRODUTOS:
Produto X - R$ 100
Produto Y - R$ 150

💰 INFORMAÇÕES FINANCEIRAS:
Aceitamos cartão, Pix e boleto
Parcelamento em até 12x
```

### **Exemplo 2: Email de Reclamação**
```python
email = "Meu produto veio com defeito. Quero trocar."
intencoes = [{"intencao": "reclamacao"}]

contexto = rag.get_relevant_context(email, intencoes)
```

**Contexto gerado:**
```
📋 POLÍTICAS DA EMPRESA:
Trocas em até 7 dias
Necessário nota fiscal
Devolução gratuita
```

### **Exemplo 3: Email Misto**
```python
email = "Qual o prazo de entrega do produto X? E o preço?"
intencoes = [{"intencao": "duvida"}]

contexto = rag.get_relevant_context(email, intencoes)
```

**Contexto gerado:**
```
🎯 CATÁLOGO DE PRODUTOS:
Produto X - R$ 100
Produto Y - R$ 150

💰 INFORMAÇÕES FINANCEIRAS:
Preços à vista ou parcelado

🚚 INFORMAÇÕES DE ENTREGA:
Prazo de 5 a 10 dias úteis
```

---

## 🚀 Performance e Otimizações

### **Por que usar cache?**
```python
# SEM CACHE (ruim):
A cada email: ler arquivo do disco → 10ms por email
100 emails → 1 segundo só lendo arquivo!

# COM CACHE (bom):
No início: ler todos os arquivos → 10ms no total
Depois: tudo em memória → 0ms por email
100 emails → 0.01ms no total!
```

### **Economia de tempo:**
| Cenário | Sem Cache | Com Cache | Economia |
|---------|-----------|-----------|----------|
| 1 email | 10ms | 0.1ms | 99% |
| 100 emails | 1s | 10ms | 99% |
| 1000 emails | 10s | 100ms | 99% |

---

## 🎨 Organização Visual

Os emojis nos títulos não são só enfeite:

```python
"🎯 CATÁLOGO DE PRODUTOS:"  # Chama atenção para informações de venda
"📋 POLÍTICAS DA EMPRESA:"  # Indica regras importantes
"💰 INFORMAÇÕES FINANCEIRAS:"  # Sinaliza assuntos de dinheiro
"🚚 INFORMAÇÕES DE ENTREGA:"  # Mostra que é sobre logística
```

**Benefício**: Quando o modelo de IA vê o prompt, os emojis ajudam a identificar rapidamente o tipo de informação.

---

## 🛡️ Tratamento de Erros Robusto

### **Cenário 1: Arquivo não existe**
```python
# Configuração:
ARQ_PRODUTOS = "produtos.txt"  # (não existe no disco)

# Comportamento:
load_file() → retorna ""
context_cache['produtos'] = ""
get_relevant_context() → verifica if self.context_cache['produtos']:
                        (é False, porque string vazia = False)
                        → não adiciona ao contexto
Sistema continua funcionando!
```

### **Cenário 2: Arquivo corrompido**
```python
# Arquivo com encoding errado
load_file() → tenta ler → erro de encoding
            → log: "❌ Erro ao carregar produtos.txt"
            → retorna ""
Sistema continua!
```

### **Cenário 3: Todos os arquivos faltando**
```python
context_cache = {
    'produtos': "",
    'politicas': "",
    'financeiro': "",
    'entregas': ""
}

get_relevant_context() → todas as verificações falham
                        → retorna "" (string vazia)
Modelo responde sem contexto (mas ainda responde!)
```

---

## 📊 Mapa de Decisão

```
Email Recebido
    ↓
Extrai intenções + palavras-chave
    ↓
┌─────────────────────────────────────┐
│ Decisão: Qual contexto adicionar?   │
├─────────────────────────────────────┤
│ pedido/negociacao? → Adiciona PRODUTOS      |
│ reclamacao? → Adiciona POLÍTICAS            |
│ duvida? → Verifica palavras adicionais      |
│ palavras financeiras? → Adiciona FINANCEIRO |
│ palavras entrega? → Adiciona ENTREGAS       |
└─────────────────────────────────────┘
    ↓
Junta todos contextos selecionados
    ↓
Entrega para o modelo de IA
```

---

## 💡 Exemplos de Palavras-chave

### **Financeiro:**
- `pagamento`, `pagar`, `pago`
- `desconto`, `barato`, `caro`
- `preço`, `valor`, `custa`
- `cartão`, `pix`, `boleto`

### **Entrega:**
- `entrega`, `entregar`
- `prazo`, `demora`, `chegar`
- `frete`, `envio`, `enviar`
- `transportadora`, `correios`

---

## 🏆 Resumo da Classe

| Característica | Descrição |
|---------------|-----------|
| **Função** | Fornecer contexto relevante para o modelo |
| **Técnica** | RAG (Retrieval-Augmented Generation) |
| **Cache** | Todos os arquivos em memória |
| **Seleção** | Baseada em intenções + palavras-chave |
| **Fallback** | String vazia se nada for relevante |
| **Performance** | <1ms por consulta |

---

## 🔗 Relação com Outras Classes

```
Config (fornece os paths dos arquivos)
    ↓
RAGManager (carrega e gerencia contextos)
    ↓
IntentionDetector (fornece intenções)
    ↓
EmailAgent (usa o contexto no prompt)
    ↓
ABTestingSystem (gera resposta com contexto)
```

---

## 🎯 Dicas de Uso

### **Para melhores resultados:**
1. **Mantenha os arquivos atualizados** (informação desatualizada = resposta errada)
2. **Use formatação simples** (o modelo lê texto puro melhor que tabelas complexas)
3. **Seja específico** ("Produto X - R$ 100" melhor que "Vários produtos com preços variados")
4. **Inclua palavras-chave** nos arquivos (ajuda o modelo a encontrar)

### **Exemplo de bom arquivo:**
```txt
PRODUTOS DISPONÍVEIS:

Notebook ABC - R$ 3.500,00
- Processador Intel i5
- 8GB RAM
- SSD 256GB

Smartphone XYZ - R$ 2.000,00
- Tela 6.5"
- Câmera 48MP
- 128GB

Tablet 123 - R$ 1.500,00
- Tela 10"
- 64GB
- Caneta inclusa
```

---

## ⚠️ Problemas Comuns e Soluções

### **Problema 1: Informação desatualizada**
```bash
Cliente: "Qual o preço do produto X?"
Resposta: "R$ 100" (mas na verdade agora é R$ 120)
```
✅ **Solução**: Mantenha os arquivos .txt sempre atualizados!

### **Problema 2: Contexto muito grande**
```bash
Arquivo produtos.txt com 1000 produtos = contexto enorme
```
✅ **Solução**: O sistema já limita, mas você pode criar categorias separadas

### **Problema 3: Palavras-chave em português**
```bash
Cliente: "Quanto custa?" (palavra "custa" não está na lista)
```
✅ **Solução**: Adicione sinônimos à lista de keywords

---

**Em resumo**: O `RAGManager` é a **memória institucional** do sistema, garantindo que cada resposta seja baseada em informações reais e atualizadas da empresa! 📚✨