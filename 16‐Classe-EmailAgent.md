
A classe `EmailAgent` é o executivo e orquestrador de todo o sistema. Ele coordena todos os componentes, implementa o fluxo principal de processamento e gerencia o ciclo de vida completo da resposta automática a emails.

## 🏗️ Estrutura da Classe

### **Propósito**
- Orquestrar todo o pipeline de processamento de emails
- Coordenar comunicação entre todos os componentes
- Gerenciar autenticação, rate limiting e resiliência
- Implementar o loop principal de execução contínua

---

## 🔧 Atributos da Classe

### **1. Injeção de Dependências (Dependency Injection)**
```python
self.db = db_manager
self.state = state_manager
self.detector = intention_detector
self.rag = rag_manager
self.authenticator = authenticator
```
**Utilidade**:
- **Baixo acoplamento**: Cada componente é injetado, não criado internamente
- **Testabilidade**: Fácil mockar dependências para testes
- **Configurabilidade**: Pode trocar implementações sem modificar EmailAgent
- **Single Responsibility**: EmailAgent coordena, não implementa

### **2. Estado de Execução**
```python
self.service = None          # Cliente Gmail API
self.last_sent = {}          # Cache de rate limiting por destinatário
self.last_auth_check = None  # Timestamp última verificação de auth
```
**Utilidade**:
- **Cache de serviço**: Evita recriar cliente Gmail toda vez
- **Rate limiting in-memory**: `last_sent` previne spam ao mesmo cliente
- **Controle de autenticação**: Cache inteligente de verificação de token

---

## ⚙️ Métodos da Classe

### **1. `__init__(self, ...)` - Construtor com DI**
```python
def __init__(self, db_manager, state_manager, intention_detector, rag_manager, authenticator):
```
**Utilidade**:
- **Recebe TODAS dependências**: Nada é criado internamente
- **Inversão de Controle**: Dependências são "injetadas" de fora
- **Ordem lógica**: Componentes são passados na ordem de uso no pipeline

### **2. `ensure_authentication(self)` - Gerenciador de Sessão**

#### **Cache Inteligente de Autenticação**
```python
if (self.last_auth_check and 
    (current_time - self.last_auth_check).seconds < 1800 and  # 30 minutos
    self.service):
    return True  # ⬅️ Cache hit: evita verificação desnecessária
```
**Utilidade**:
- **Otimização**: Verifica auth apenas a cada 30 minutos, não a cada email
- **Estado persistente**: Mantém `self.service` entre chamadas
- **Fallback gracioso**: Se falhar, tenta reconexão completa

#### **Lógica de Reconexão**
```python
if not self.authenticator.check_and_renew():
    config.logger.error("❌ Falha na autenticação, tentando reconectar...")
    self.service = self.authenticator.authenticate()  # ⬅️ Reautenticação completa
else:
    self.service = self.authenticator.service  # ⬅️ Reusa serviço existente
```
**Utilidade**:
- **Degradação graciosa**: Se verificação leve falha, tenta autenticação completa
- **Logging informativo**: Diferencia entre "falha leve" e "reconexão necessária"
- **Transparência**: Fica claro no log o que está acontecendo

### **3. `get_unprocessed_emails(self)` - Coletor de Emails**

#### **Consulta à API Gmail com Filtros**
```python
result = self.service.users().messages().list(
    userId='me', 
    labelIds=['INBOX'],          # ⬅️ Apenas caixa de entrada
    maxResults=config.MAX_EMAILS_PROCESS  # ⬅️ Limite de 10 emails
).execute()
```
**Utilidade**:
- **Escopo limitado**: Apenas INBOX, não lixeira/spam
- **Controle de volume**: `MAX_EMAILS_PROCESS = 10` previne sobrecarga
- **Paginação simples**: API retorna apenas primeira página

#### **Filtragem por Estado**
```python
for msg in result.get('messages', []):
    if not self.state.is_email_processed(msg['id']):  # ⬅️ Verifica no banco
        email_data = self.extract_email_data(msg['id'])
        if email_data:
            unprocessed.append(email_data)
```
**Utilidade**:
- **Deduplicação ativa**: Verifica cada email contra banco de histórico
- **Pipeline otimizado**: Só extrai dados se email for novo
- **Tolerância a falhas**: Se extração falhar, email é ignorado (será reprocessado)

#### **Tratamento de Erros Específicos**
```python
except HttpError as e:
    if e.resp.status == 401:  # ⬅️ Token expirado
        config.logger.warning("🔓 Token expirado durante operação...")
        self.authenticator.authenticated = False  # ⬅️ Força reauth
        return []
```
**Utilidade**:
- **Tratamento diferenciado**: Erro 401 (auth) vs outros erros HTTP
- **Recuperação automática**: Marca auth como inválida para reconexão
- **Fail-fast**: Retorna lista vazia em vez de propagar exceção

### **4. `extract_email_data(self, message_id)` - Parser de Emails**

#### **Estrutura Complexa da API Gmail**
```python
message = self.service.users().messages().get(
    userId='me', 
    id=message_id, 
    format='full'  # ⬅️ Todos headers e corpo
).execute()
```
**Utilidade**:
- **Formato completo**: Pega todos os dados disponíveis
- **Eficiência**: Uma chamada por email vs múltiplas

#### **Parser de Headers Resiliente**
```python
for header in headers:
    if header['name'] == 'From':
        match = re.search(r'<(.+?)>', header['value'])
        remetente = match.group(1) if match else header['value'].split()[-1]
    elif header['name'] == 'Subject':
        assunto = header['value'] or "Sem assunto"
```
**Utilidade**:
- **Regex para email**: Extrai `email@dominio.com` de `"Nome <email@dominio.com>"`
- **Fallback robusto**: Se regex falha, pega última palavra (geralmente o email)
- **Valores default**: `"Sem assunto"` para emails sem assunto

#### **Extração de Corpo com Suporte a MIME**
```python
if 'parts' in message['payload']:
    for part in message['payload']['parts']:
        if part['mimeType'] == 'text/plain' and 'data' in part.get('body', {}):
            corpo = base64.urlsafe_b64decode(part['body']['data']).decode('utf-8')
            break
```
**Utilidade**:
- **Suporte a multipart**: Emails podem ter HTML + plain text
- **Prefere texto simples**: Ignora HTML, fica apenas com texto
- **Decodificação segura**: `urlsafe_b64decode` + `utf-8`
- **Break otimizado**: Encontra primeira parte de texto e para

### **5. `generate_response(self, email_data, intentions)` - Gerador de Respostas**

#### **Construção de Prompt Estruturado**
```python
prompt = f"""
# CONTEXTO DA EMPRESA:
{contexto_rag}

# INTENÇÕES DETECTADAS NO EMAIL:
{intencoes_str}

# EMAIL DO CLIENTE:
Assunto: {email_data['assunto']}
Mensagem: {email_data['corpo']}

# INSTRUÇÕES:
- Use APENAS as informações do CONTEXTO DA EMPRESA para responder
- Seja preciso, humano e direto
- Não invente informações que não estão no contexto
- Para pedidos, ofereça orçamento baseado nos produtos listados
- Para reclamações, siga as políticas da empresa
- Assine como "Equipe de Atendimento"

RESPOSTA:
"""
```
**Utilidade**:
- **Estrutura clara**: Seções separadas para contexto, intenções, email, instruções
- **Prompt engineering**: Instruções específicas para evitar alucinações
- **Contexto RAG**: Informações da empresa injetadas dinamicamente
- **Formatação para LLM**: Markdown-like com headers e listas

#### **Chamada ao Ollama com Timeout**
```python
resposta = chat(
    model="llama3",
    messages=[{"role": "user", "content": prompt}],
    options={'timeout': 45}  # ⬅️ Timeout de 45 segundos
)
```
**Utilidade**:
- **Modelo específico**: `llama3` como LLM padrão
- **Timeout agressivo**: Previne bloqueio infinito
- **Interface simples**: Uma mensagem de usuário

#### **Fallback para Falhas de LLM**
```python
except Exception as e:
    config.logger.error(f"❌ Erro ao gerar resposta: {e}")
    return "Obrigado pelo seu contato! Nossa equipe responderá em breve."
```
**Utilidade**:
- **Degradação graciosa**: Resposta genérica mas profissional em caso de falha
- **Logging específico**: Diferencia erro de LLM de outros erros
- **Sistema nunca quebra**: Sempre retorna resposta (mesmo que genérica)

### **6. `send_email(self, destinatario, assunto, mensagem)` - Enviador com Rate Limit**

#### **Rate Limiting In-Memory**
```python
if destinatario in self.last_sent and \
   (now - self.last_sent[destinatario]) < config.COOLDOWN:
    config.logger.warning(f"⏳ Rate limit: {destinatario}")
    return False
```
**Utilidade**:
- **Prevenção de spam**: Não envia para mesmo destinatário em menos de 10 minutos
- **Cache simples**: Dicionário `last_sent` mantém timestamps
- **Logging informativo**: Avisa quando rate limit é acionado

#### **Construção de Email MIME**
```python
mime_message = MIMEText(mensagem, 'plain', 'utf-8')
mime_message['to'] = destinatario
mime_message['subject'] = f"Re: {assunto}"  # ⬅️ Prefixo padrão
raw = base64.urlsafe_b64encode(mime_message.as_bytes()).decode()
```
**Utilidade**:
- **Encoding UTF-8**: Suporta acentos e caracteres especiais
- **Formato "Re:"**: Padroniza assunto de respostas
- **Codificação base64**: Formato exigido pela API Gmail

#### **Envio via API Gmail**
```python
self.service.users().messages().send(userId='me', body={'raw': raw}).execute()
self.last_sent[destinatario] = now  # ⬅️ Atualiza cache de rate limit
```
**Utilidade**:
- **API nativa**: Usa método oficial `send()` do Gmail
- **Atualização de estado**: Atualiza timestamp após sucesso
- **Retorno booleano claro**: `True` se enviou, `False` se não

### **7. `process_emails(self)` - Pipeline Principal**

#### **Fluxo Orquestrado**
```python
for email in emails:
    # 1. Detecta intenções
    intentions = self.detector.detect_intentions(email['corpo'], email['assunto'])
    config.logger.info(f"🎯 Intenções: {[i['intencao'] for i in intentions]}")
    
    # 2. Gera resposta
    resposta = self.generate_response(email, intentions)
    
    # 3. Envia e marca como processado
    if self.send_email(email['remetente'], email['assunto'], resposta):
        self.state.mark_email_processed(email['id'], email['remetente'], email['assunto'])
        processed += 1
        config.logger.info(f"✅ Respondido: {email['remetente']}")
```
**Utilidade**:
- **Pipeline linear**: Cada etapa depende da anterior
- **Logging detalhado**: Mostra progresso em tempo real
- **Contagem precisa**: Só conta como processado se envio for bem-sucedido
- **Ordem crítica**: Marca como processado APÓS envio bem-sucedido

### **8. `run(self)` - Loop de Execução Infinita**

#### **Inicialização Controlada**
```python
config.logger.info("🔐 Iniciando autenticação...")
if not self.ensure_authentication():
    config.logger.error("❌ Falha na autenticação inicial")
    return  # ⬅️ Fail-fast na inicialização
```
**Utilidade**:
- **Verificação inicial**: Se não consegue autenticar, para imediatamente
- **Logging claro**: Mostra cada etapa do startup

#### **Loop Principal com Resiliência**
```python
ciclo = 0
while True:
    ciclo += 1
    config.logger.info(f"\n🔄 Ciclo #{ciclo} - {datetime.now().strftime('%H:%M:%S')}")
    
    try:
        # Verifica autenticação a cada ciclo
        if not self.ensure_authentication():
            config.logger.warning("⏳ Problema de autenticação...")
            time.sleep(60)
            continue  # ⬅️ Tenta novamente em 1 minuto
        
        processed = self.process_emails()
        if processed > 0:
            config.logger.info(f"📊 {processed} email(s) processado(s) neste ciclo")
        
        config.logger.info(f"⏰ Próxima verificação em {config.CHECK_INTERVAL/60} minutos...")
        time.sleep(config.CHECK_INTERVAL)  # ⬅️ Espera configurável
        
    except KeyboardInterrupt:
        config.logger.info("👋 Encerrado pelo usuário")
        break
    except Exception as e:
        config.logger.error(f"❌ Erro no ciclo: {e}")
        time.sleep(60)  # ⬅️ Backoff em caso de erro não tratado
```
**Utilidade**:
- **Contador de ciclos**: Para debugging e monitoring
- **Timestamp**: Mostra hora de cada execução
- **Resiliência a falhas**: Continua mesmo se um ciclo falhar
- **Graceful shutdown**: Captura Ctrl+C para encerramento limpo
- **Backoff inteligente**: Espera 1 minuto em caso de erro vs 5 minutos normal

---

## 🔄 Fluxo Completo do Pipeline

```mermaid
graph TD
    A[Loop Principal] --> B[ensure_authentication]
    B --> C{Autenticado?}
    C -->|Não| D[Espera 1 minuto]
    D --> B
    C -->|Sim| E[get_unprocessed_emails]
    
    E --> F{Novos emails?}
    F -->|Não| G[Espera CHECK_INTERVAL]
    F -->|Sim| H[Para cada email]
    
    H --> I[extract_email_data]
    I --> J[detect_intentions]
    J --> K[get_relevant_context RAG]
    K --> L[generate_response LLM]
    L --> M[send_email]
    
    M --> N{Enviou com sucesso?}
    N -->|Sim| O[mark_email_processed]
    N -->|Não| P[Loga erro, próxima tentativa no próximo ciclo]
    
    O --> Q[Próximo email]
    P --> Q
    
    Q --> R{Todos emails processados?}
    R -->|Sim| G
    R -->|Não| H
    
    G --> S[Espera CHECK_INTERVAL]
    S --> A
```

---

## 🛠️ Exemplos de Cenários de Operação

### **Cenário 1: Operação Normal**
```python
# Ciclo #1 - 14:30:00
# ✅ Autenticação válida
# 📨 3 email(s) para processar
# 🎯 Intenções: ['pedido']
# ✅ Respondido: cliente1@email.com
# 🎯 Intenções: ['duvida', 'pedido'] 
# ✅ Respondido: cliente2@email.com
# 🎯 Intenções: ['reclamacao']
# ✅ Respondido: cliente3@email.com
# 📊 3 email(s) processado(s) neste ciclo
# ⏰ Próxima verificação em 5 minutos...
```

### **Cenário 2: Token Expirado**
```python
# Ciclo #5 - 15:30:00
# 🔓 Token expirado durante operação, tentando renovar...
# 🔄 Token renovado automaticamente
# ✅ Autenticação válida por mais 59 minutes
# 📨 2 email(s) para processar
# ... continua normal
```

### **Cenário 3: Rate Limit Acionado**
```python
# Ciclo #3 - 14:40:00
# ⏳ Rate limit: cliente@frequente.com
# (Este cliente já recebeu resposta há 8 minutos, precisa esperar 2)
# 📊 0 email(s) processado(s) neste ciclo (apenas rate limit)
```

### **Cenário 4: Falha no LLM**
```python
# Ciclo #7 - 15:10:00
# ❌ Erro ao gerar resposta: Connection timeout
# ✅ Respondido: cliente@email.com (com resposta fallback genérica)
```

---

## 🔧 Integração com Outros Componentes

### **Orquestração Completa**:
```python
EmailAgent
    ├── GmailAuthenticator (autenticação)
    ├── IntentionDetector (classificação)
    ├── RAGManager (contexto)
    ├── StateManager (controle de estado)
    └── DatabaseManager (persistência)
```

### **Fluxo de Dados**:
1. **Entrada**: API Gmail → `get_unprocessed_emails()`
2. **Processamento**: `detect_intentions()` → `get_relevant_context()` → `generate_response()`
3. **Saída**: `send_email()` → API Gmail
4. **Estado**: `mark_email_processed()` → DatabaseManager

### **Controle de Erros em Cascata**:
```python
# Se um componente falha, afeta fluxo inteiro
Gmail API falha → get_unprocessed_emails() retorna [] → nada processado
LLM falha → generate_response() retorna fallback → resposta genérica enviada
Database falha → mark_email_processed() falha → email reprocessado
```

---

## 📈 Otimizações de Performance

### **Cache Estratégico**:
```python
self.service = None  # Cache do cliente Gmail
self.last_sent = {}  # Cache de rate limiting
self.last_auth_check = None  # Cache de verificação de auth
```

### **Limites Protetores**:
```python
maxResults=config.MAX_EMAILS_PROCESS  # ⬅️ Máximo 10 emails por ciclo
timeout=45  # ⬅️ Máximo 45 segundos para LLM
COOLDOWN=10 minutos  # ⬅️ Mínimo entre emails para mesmo destinatário
```

### **Otimizações de I/O**:
```python
# Apenas uma consulta para lista de emails
# Apenas extrai dados se email for novo
# Banco consultado por email individual (PK lookup rápido)
```

---

## 🎯 Resumo da Utilidade Atual

1. **Orquestração Completa**: Coordena todos componentes do sistema
2. **Resiliência Robusta**: Lida com falhas em qualquer ponto do pipeline
3. **Performance Adequada**: Para volume de MVP (até ~100 emails/dia)
4. **Monitorabilidade Excelente**: Logs detalhados em cada etapa
5. **Manutenibilidade**: Código bem estruturado, responsabilidades claras
6. **Configurabilidade**: Usa configuração centralizada
7. **Segurança**: Rate limiting, autenticação robusta
8. **Degradação Graciosa**: Sempre tem fallback, nunca quebra completamente

---

**Estado Atual**: O EmailAgent, eu julgo ser um orquestrador maduro para MVP pois implementa todas funcionalidades necessárias com código limpo e resiliente. É a "cola" que une todos os componentes em um sistema coeso e funcional.