
# 🤖 Classe EmailAgent - O Cérebro do Sistema

## 🎯 Visão Geral

A classe `EmailAgent` é o **maestro da orquestra** do sistema. Pense nela como o **gerente geral** que coordena todos os outros componentes para fazer o trabalho acontecer.

```python
# O que ela faz:
1. Coordena todos os outros componentes (RAG, IntentionDetector, etc)
2. Lê emails do Gmail
3. Decide se já respondeu aquele email
4. Gera respostas inteligentes
5. Envia as respostas de volta
6. Faz tudo isso em loop, 24/7
```

---

## 🏗️ Estrutura da Classe

### **Analogia com uma Empresa:**
```
EmailAgent = O Gerente Geral
├── StateManager = Secretária (controla o que já foi feito)
├── DatabaseManager = Arquivo (guarda registros)
├── IntentionDetector = Analista (entende o cliente)
├── RAGManager = Biblioteca (guarda informações da empresa)
├── ABTestingSystem = Laboratório (testa diferentes modelos)
├── LLMJudge = Consultor (avalia a qualidade)
└── Dashboard = Quadro de avisos (mostra resultados)
```

---

## 🔧 1. Método `__init__()` - Contratando a Equipe

```python
def __init__(self, db_manager, state_manager, intention_detector, rag_manager):
    # Recebe os gerentes já contratados
    self.db = db_manager
    self.state = state_manager
    self.detector = intention_detector
    self.rag = rag_manager
    
    # Contrata a equipe de MLOPS
    self.mlops_db = MLOpsDatabase()
    self.ab_system = ABTestingSystem(self.mlops_db)
    self.llm_judge = LLMJudge(evaluation_logger)
    self.dashboard = DashboardServer(self.mlops_db, self.ab_system)
    
    # Prepara a comunicação com o Gmail
    self.service = self.authenticate_gmail()
    self.last_sent = {}  # Caderninho: "quem já recebeu email hoje?"
```

**O que acontece:**
1. Recebe os gerentes prontos (injeção de dependência)
2. Contrata a equipe especializada em MLOPS
3. Faz a autenticação no Gmail
4. Prepara um caderninho para controlar rate limiting

---

## 🔐 2. Método `authenticate_gmail()` - Conseguindo a Chave do Gmail

```python
def authenticate_gmail(self):
    creds = None
    
    # Já tenho a chave guardada?
    if config.TOKEN_FILE.exists():
        creds = Credentials.from_authorized_user_file(str(config.TOKEN_FILE), config.SCOPES)
    
    # A chave é válida?
    if not creds or not creds.valid:
        if creds and creds.expired and creds.refresh_token:
            # Chave expirou mas pode renovar
            creds.refresh(Request())
        else:
            # Primeira vez: precisa autorizar
            flow = InstalledAppFlow.from_client_secrets_file(
                str(config.CLIENT_SECRET_FILE), config.SCOPES
            )
            creds = flow.run_local_server(port=8080)
            # Guarda a chave pra próxima vez
            with open(config.TOKEN_FILE, 'w') as token:
                token.write(creds.to_json())
    
    return build('gmail', 'v1', credentials=creds)
```

### **Fluxo de autenticação:**
```
Já tenho token salvo?
    ↓
   Sim → É válido? → Sim → USAR
    ↓           ↓
    ↓          Não → Expirado? → Sim → Renova
    ↓                        ↓
    ↓                       Não → Vai pro primeiro acesso
    ↓
   Não → Primeiro acesso: abre navegador pra autorizar
    ↓
 Guarda token pra próxima vez
```

---

## 📥 3. Método `get_unprocessed_emails()` - Buscando Novos Emails

```python
def get_unprocessed_emails(self):
    try:
        # Pede ao Gmail: "Me dá os últimos 10 emails da caixa de entrada"
        result = self.service.users().messages().list(
            userId='me', 
            labelIds=['INBOX'], 
            maxResults=config.MAX_EMAILS_PROCESS
        ).execute()
        
        unprocessed = []
        for msg in result.get('messages', []):
            # Já respondi esse email?
            if not self.state.is_email_processed(msg['id']):
                # Não respondi ainda → extrai os dados
                email_data = self.extract_email_data(msg['id'])
                if email_data:
                    unprocessed.append(email_data)
        
        return unprocessed
    except Exception as e:
        config.logger.error(f"❌ Erro ao buscar emails: {e}")
        return []  # Se deu erro, retorna lista vazia (melhor que quebrar)
```

### **Analogia:**
```
É como um funcionário que:
1. Vai até a caixa de entrada
2. Pega os 10 emails de cima
3. Verifica na lista: "Esse já foi respondido?"
4. Se não foi, separa pra responder
5. Se der problema, volta de mãos vazias (mas não desiste!)
```

---

## 📄 4. Método `extract_email_data()` - Abrindo o Envelope

```python
def extract_email_data(self, message_id):
    try:
        # Busca o email completo no Gmail
        message = self.service.users().messages().get(
            userId='me', id=message_id, format='full'
        ).execute()
        
        headers = message['payload']['headers']
        remetente = assunto = "desconhecido"
        
        # Procura nos cabeçalhos quem enviou e o assunto
        for header in headers:
            if header['name'] == 'From':
                # Extrai email de "João Silva <joao@email.com>"
                match = re.search(r'<(.+?)>', header['value'])
                remetente = match.group(1) if match else header['value'].split()[-1]
            elif header['name'] == 'Subject':
                assunto = header['value'] or "Sem assunto"
        
        # Extrai o corpo do email (texto puro)
        corpo = ""
        if 'parts' in message['payload']:
            for part in message['payload']['parts']:
                if part['mimeType'] == 'text/plain' and 'data' in part.get('body', {}):
                    # Decodifica de base64 para texto normal
                    corpo = base64.urlsafe_b64decode(part['body']['data']).decode('utf-8')
                    break
        
        return {
            'id': message_id, 
            'remetente': remetente, 
            'assunto': assunto, 
            'corpo': corpo
        }
        
    except Exception as e:
        config.logger.error(f"❌ Erro ao extrair email: {e}")
        return None
```

### **O que ele extrai:**
```python
# De um email como:
De: "João Silva <joao@gmail.com>"
Assunto: "Dúvida sobre produto"
Corpo: "Olá, gostaria de saber o preço do produto X"

# Extrai:
{
    'id': '189d7a8c0f8e12a3',
    'remetente': 'joao@gmail.com',
    'assunto': 'Dúvida sobre produto',
    'corpo': 'Olá, gostaria de saber o preço do produto X'
}
```

---

## 💬 5. Método `generate_response()` - Criando a Resposta

```python
def generate_response(self, email_data, intentions):
    # Busca contexto relevante nos arquivos da empresa
    contexto_rag = self.rag.get_relevant_context(email_data['corpo'], intentions)
    
    # Junta as intenções numa string bonita
    intencoes_str = ", ".join([i['intencao'] for i in intentions])
    
    # Monta o prompt para o modelo de IA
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
- Assine como "Equipe de Atendimento"

RESPOSTA:
"""
    
    # Usa A/B testing se estiver ligado
    if config.mlops.ENABLE_AB_TESTING:
        resposta, modelo_usado, response_id = self.ab_system.run_ab_test(
            email_data, prompt, intentions
        )
        
        # Avalia a resposta em background (não trava o sistema)
        if config.mlops.ENABLE_AUTO_EVALUATION and contexto_rag:
            self.evaluate_response_async(
                response_id, email_data, resposta, 
                contexto_rag, modelo_usado, intentions
            )
        
        return resposta
    else:
        # Modo tradicional: usa sempre o mesmo modelo
        try:
            resposta = chat(
                model="llama3",
                messages=[{"role": "user", "content": prompt}],
                options={'timeout': 45}
            )
            return resposta["message"]["content"]
        except Exception as e:
            config.logger.error(f"❌ Erro ao gerar resposta: {e}")
            return "Obrigado pelo seu contato! Nossa equipe responderá em breve."
```

### **O prompt montado:**
```
# CONTEXTO DA EMPRESA:
Produto X - R$ 100
Prazo de entrega: 5 dias

# INTENÇÕES DETECTADAS:
duvida, pedido

# EMAIL DO CLIENTE:
Assunto: Dúvida sobre produto
Mensagem: Quanto custa o produto X e qual o prazo?

# INSTRUÇÕES:
[regras para o modelo seguir]

RESPOSTA:
```

---

## ⚖️ 6. Método `evaluate_response_async()` - Avaliando em Segundo Plano

```python
def evaluate_response_async(self, response_id, email_data, response_text, 
                          context, model_used, intentions):
    """Avalia resposta em background para não atrasar o envio"""
    def evaluate():
        try:
            # Pede para o LLM Juiz avaliar a resposta
            scores, feedback = self.llm_judge.evaluate_response(
                email_data['corpo'], response_text, context, model_used
            )
            
            # Salva no banco de dados
            self.mlops_db.save_evaluation(response_id, scores, feedback)
            
            # Salva no arquivo TXT (log completo)
            evaluation_logger.log_evaluation(
                email_data, model_used, response_text, scores, feedback, intentions
            )
            
            config.logger.info(f"⚖️ Nota: {scores.get('overall', 0):.1f}/100")
            
        except Exception as e:
            config.logger.error(f"❌ Erro na avaliação: {e}")
    
    # Cria uma thread separada (não bloqueia o sistema)
    thread = threading.Thread(target=evaluate, daemon=True)
    thread.start()
```

**Por que em background?**
- Enviar email é rápido (segundos)
- Avaliar pode ser mais lento (10-15 segundos)
- Se esperasse a avaliação, cliente demoraria mais pra receber resposta
- Fazendo em background, cliente recebe rápido e a avaliação acontece depois

---

## 📤 7. Método `send_email()` - Enviando a Resposta

```python
def send_email(self, destinatario, assunto, mensagem):
    now = datetime.now()
    
    # Verifica se já mandou email pra essa pessoa recentemente
    if destinatario in self.last_sent and \
       (now - self.last_sent[destinatario]) < config.COOLDOWN:
        config.logger.warning(f"⏳ Rate limit: {destinatario}")
        return False  # Não envia, pra não spamar
    
    try:
        # Cria o email no formato MIME
        mime_message = MIMEText(mensagem, 'plain', 'utf-8')
        mime_message['to'] = destinatario
        mime_message['subject'] = f"Re: {assunto}"
        
        # Codifica pra base64 (formato que o Gmail API exige)
        raw = base64.urlsafe_b64encode(mime_message.as_bytes()).decode()
        
        # Envia!
        self.service.users().messages().send(userId='me', body={'raw': raw}).execute()
        
        # Anota que enviou agora (pra controlar rate limit)
        self.last_sent[destinatario] = now
        return True
    except Exception as e:
        config.logger.error(f"❌ Erro no envio: {e}")
        return False
```

### **Rate limiting explicado:**
```python
# Cliente envia email 09:00
# Sistema responde 09:01 → last_sent[cliente] = 09:01

# Cliente reenvia 09:05 (mesmo assunto)
# Sistema vê: já enviei às 09:01, passaram 4 minutos (< 10)
# → IGNORA! (não envia de novo)

# Cliente reenvia 09:12
# Sistema vê: passaram 11 minutos (> 10)
# → Pode enviar de novo!
```

---

## 🔄 8. Método `process_emails()` - Processando Lote

```python
def process_emails(self):
    # Pega emails não processados
    emails = self.get_unprocessed_emails()
    
    if not emails:
        config.logger.info("⏳ Nenhum email novo")
        return 0
    
    config.logger.info(f"📨 {len(emails)} email(s) para processar")
    processed = 0
    
    for email in emails:
        # 1. Entende o que o cliente quer
        intentions = self.detector.detect_intentions(email['corpo'], email['assunto'])
        config.logger.info(f"🎯 Intenções: {[i['intencao'] for i in intentions]}")
        
        # 2. Gera a resposta
        resposta = self.generate_response(email, intentions)
        
        # 3. Envia e registra
        if self.send_email(email['remetente'], email['assunto'], resposta):
            self.state.mark_email_processed(
                email['id'], email['remetente'], email['assunto']
            )
            processed += 1
            config.logger.info(f"✅ Respondido: {email['remetente']}")
    
    return processed
```

---

## ♾️ 9. Método `run()` - O Loop Infinito

```python
def run(self):
    # Mostra banner de inicialização
    config.logger.info("=" * 70)
    config.logger.info("🚀 EMAIL AGENT MARKET v2.0")
    config.logger.info("=" * 70)
    config.logger.info(f"📊 Dashboard: http://localhost:8081")
    config.logger.info(f"⏰ Verificando a cada {config.CHECK_INTERVAL/60} minutos")
    config.logger.info("=" * 70)
    
    ciclo = 0
    while True:
        ciclo += 1
        config.logger.info(f"\n🔄 Ciclo #{ciclo} - {datetime.now().strftime('%H:%M:%S')}")
        
        try:
            # Processa os emails deste ciclo
            processed = self.process_emails()
            
            if processed > 0:
                config.logger.info(f"📊 {processed} email(s) processado(s)")
                
                # Mostra estatísticas do A/B Testing
                selection_stats = self.ab_system.get_selection_stats()
                if selection_stats:
                    config.logger.info("🎲 Estatísticas A/B:")
                    for model, stats in selection_stats.items():
                        config.logger.info(f"   • {model}: {stats['count']} ({stats['percentage']:.1f}%)")
            
            # Aguarda o próximo ciclo
            config.logger.info(f"⏰ Próxima verificação em {config.CHECK_INTERVAL/60} minutos...")
            time.sleep(config.CHECK_INTERVAL)
            
        except KeyboardInterrupt:
            # Usuário pressionou Ctrl+C
            config.logger.info("\n👋 Sistema encerrado")
            break
        except Exception as e:
            # Erro inesperado: tenta de novo em 1 minuto
            config.logger.error(f"❌ Erro: {e}")
            time.sleep(60)
```

---

## 📊 Exemplo de Execução Completa

```python
# Inicialização
🚀 EMAIL AGENT MARKET v2.0
📊 Dashboard: http://localhost:8081
🤖 Modelos ativos: llama3, mistral, neural-chat
⏰ Verificando a cada 5 minutos

# Ciclo #1 - 14:30:00
📨 3 email(s) para processar
🎯 Intenções: ['pedido']
✅ Respondido: joao@email.com
🎯 Intenções: ['duvida', 'pedido']
✅ Respondido: maria@email.com
🎯 Intenções: ['reclamacao']
✅ Respondido: pedro@email.com
📊 3 email(s) processado(s)

# Ciclo #2 - 14:35:00
⏳ Nenhum email novo

# Ciclo #3 - 14:40:00
📨 1 email(s) para processar
🎯 Intenções: ['duvida']
⚠️ Rate limit: ana@email.com (já recebeu há 8 minutos)
📊 0 email(s) processado(s)

# (Ctrl+C)
👋 Sistema encerrado
```

---

## 🛡️ Resiliência e Tratamento de Erros

### **Camadas de proteção:**
```
Erro na API Gmail → Retorna lista vazia, tenta de novo no próximo ciclo
Erro no LLM → Usa resposta genérica, cliente não fica sem resposta
Erro no banco → Email pode ser reprocessado (mas melhor que perder)
Erro inesperado → Espera 1 minuto e tenta de novo
```

### **Princípios de design:**
1. **Nunca quebre completamente** - Sempre tenha um fallback
2. **Log tudo** - Saber o que aconteceu é essencial
3. **Não bloqueie** - Operações longas vão em background
4. **Seja gentil** - Rate limiting evita spam

---

## 🏆 Resumo do EmailAgent

| Característica | Descrição |
|---------------|-----------|
| **Função** | Orquestrar todo o sistema |
| **Componentes** | 8+ subsistemas coordenados |
| **Pipeline** | Buscar → Extrair → Entender → Responder → Enviar → Registrar |
| **Resiliência** | Fallbacks em todas as camadas |
| **Performance** | Background processing para tarefas lentas |
| **Monitoramento** | Logs detalhados em cada etapa |
| **Configuração** | Centralizada via Config |

---

**Em resumo**: O `EmailAgent` é o **coração pulsante** do sistema, coordenando todos os outros componentes para transformar emails recebidos em respostas inteligentes, de forma contínua e confiável! 🤖✨