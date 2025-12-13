# Email Agent Market - Agente Automatizado de Resposta a Emails

## Introdução

O **Email Agent Market** é uma solução inteligente de automação de atendimento ao cliente via email, desenvolvida para otimizar processos manuais e repetitivos de respondas em emails que consomem tempo valioso das equipes de suporte e seus colaboradores.

##  Objetivo do Projeto

### Contexto da Criação
Este projeto surgiu de uma necessidade real identificada em uma loja de utensílios domésticos, então ele foi criado para simular a parte de fábrica onde eles lidam com esse problema em uma escala bem maior e os possíveis problemas encontrados por seus colaboradores são:

- **Dificuldade de Interpretação**: Muitos emails chegavam com informações pouco claras ou com termos técnicos que exigiam tempo para entender completamente.

- **Exaustão Operacional**: O volume repetitivo de consultas similares (preços, pagamento, entregas) desgastava a equipe, reduzindo sua produtividade.

- **Dependência Hierárquica**: Colaboradores frequentemente atuavam como meros intermediários, precisando consultar os tomadores de decisão para respostas simples, criando gargalos para responder.

- **Demora nas Respostas**: O tempo entre recebimento do email e resposta final era excessivo, podendo impactar na satisfação do cliente.

### Solução Proposta
O Email Agent Market foi desenvolvido para:

- **Automatizar Respostas Repetitivas**: Processar automaticamente consultas comuns sobre produtos, preços, prazos e políticas com base em seus contexto
- **Aumentar Produtividade**: Liberar colaboradores para focar em:
  - Demandas estratégicas que requerem pensamento crítico e urgência
  - Atividades manuais
  - Atendimentos complexos que necessitam totalmente da intervenção humana
- **Melhorar Consistência**: Garantir que todas as respostas sigam as políticas da empresa de maneira uniforme
- **Reduzir Tempo de Resposta**: Responder em minutos ao invés de horas ou dias

## Adaptabilidade do Projeto

### Filosofia de Design
Embora inspirado em uma loja de utensílios domésticos, o sistema foi **projetado para ser agnóstico ao segmento**, podendo ser facilmente adaptado para:

- **Utensílios de Cozinha e Domésticos**
- **Brinquedos e Artigos Infantis**
- **Produtos Esportivos e Fitness**
- **Ferramentas e Materiais de Construção**
- **Eletrônicos e Aparelhos**
- **Moda e Vestuário**
- **Qualquer negócio de varejo com atendimento via email**

### Características de Flexibilidade
1. **Sistema RAG Configurável**: Os arquivos de conhecimento (`produtos.txt`, `politicas.txt`, etc.) podem ser adaptados para qualquer tipo de produto ou serviço
2. **Detector de Intenções Genérico**: As categorias de intenções (pedido, dúvida, reclamação, negociação) são universais para negócios B2C
3. **Arquitetura Modular**: Cada componente pode ser substituído ou adaptado sem quebrar o sistema
4. **Integração Padrão**: Utiliza APIs padrão do Gmail, funcionando com qualquer conta corporativa Google
