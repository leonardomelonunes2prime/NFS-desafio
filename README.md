# NFS-desafio
Este repositório contém a resolução do desafio técnico - Nebula Forge Studios. - O foco da estratégia adotada é implantar uma cultura de Shift-Left Testing, estruturar processos escaláveis de garantia de qualidade e desenvolver pessoas, equilibrando a velocidade de entrega contínua com a estabilidade do produto. 


---

##  1. Análise de Dados e Priorização Inicial

Você entrou recentemente na Nebula Forge Studios, um estúdio de games em crescimento que está desenvolvendo um jogo multiplayer com forte foco em progressão e retenção de jogadores. 

O time trabalha com um modelo de entregas contínuas internas, com builds semanais para validação, enquanto os releases públicos acontecem a cada trimestre. Nos últimos meses, a qualidade tem se tornado uma preocupação crescente: bugs críticos estão sendo identificados apenas após o período de freeze, e alguns deles têm escapado para produção, impactando diretamente a experiência dos jogadores.

Os dados dos últimos dois meses mostram: 

● 28 bugs críticos encontrados após freeze;   
● 9 bugs críticos escaparam para produção no último release;   
● 40% dos bugs são encontrados tardiamente (próximo ao release);   
● Tempo médio de correção: 3 dias. 

Estrutura do time:  

● 2 QAs juniores;   
● 6 desenvolvedores;  
● Não existe uma suíte de regressão estruturada;  
● Os testes atuais são majoritariamente exploratórios e reativos.  

Restrições: 

● Você não pode reduzir a cadência de entregas;   
● Você pode priorizar no máximo 3 iniciativas nas próximas 2 semanas;   
● O time de desenvolvimento está resistente a mudanças que impactem velocidade;  
● Não há orçamento imediato para ferramentas pagas sem que seja feito prova de conceito. 
  
Seu papel é melhorar a qualidade do 
produto sem comprometer significativamente a velocidade de entrega. Justifique suas decisões. 


### Os 3 Principais Problemas de Qualidade Identificados

1. **Falta de blindagem no deploy (Vazamento de Bugs Críticos):** O escape de 9 bugs críticos para produção no último release demonstra fragilidade nos critérios de liberação e ausência de uma camada de validação confiável.

2. **Ciclo de feedback tardio (Testes Reativos):** Com 40% dos bugs encontrados próximos ao release e 28 após o freeze, o time de QA está atuando como um "Goleiro de fim de linha", em vez de atuar na prevenção.

3. **Retrabalhos e correção ineficiente:** O tempo médio de correção de 3 dias indica que os bugs chegam complexos ou mal documentados para os desenvolvedores, agravado pela falta de uma suíte de regressão estruturada.

### o que priorizar nas próximas 2 Semanas (Máx. 3 Iniciativas)

* **Iniciativa 1: Acordo de Critérios de Entrada e Saída (Definição de pronto (DoD) / Pronto para testes (RFT)):** 
Alinhamento com os 6 desenvolvedores para estabelecer que nenhuma feature avança para o QA sem os critérios de DoD resolvidos ex: testes unitários básicos, SonarQube, e uma auto-validação gravada ou documentada(evidencias de testes).
    * *Justificativa:* Reduz o retrabalho e otimiza o tempo médio de correção de 3 dias sem impactar o fluxo de desenvolvimento - Bugs ja são pegos na etapa de Dev evitando vai e volta.
    
* **Iniciativa 2: Mapeamento e Execução do "Smoke Test Crítico Manual":** Criação de uma matriz enxuta cobrindo exclusivamente a jornada principal do jogador (Login, carregar, navegar no game).
    * *Justificativa:* Garante estabilidade básica nas builds semanais sem a necessidade imediata de ferramentas pagas ou automação.
* **Iniciativa 3: Introdução do QA no Refinamento Técnico (Shift-Left):** Alocar os QAs juniores nas reuniões de desenho de features(Discovery, decomposição, refinamento) para mapear cenários de teste *antes* do início do codigo no desenvolvimento.
    * *Justificativa:* Ataca a raiz dos 40% de bugs encontrados tardiamente atuando na prevenção de falhas de especificação ou comportamentos (BDD).

---

## 2. Estratégia e Estrutura de Testes Smoke, Regressão e Exploratórios

Smoke Test: Executado a cada build semanal interna. Focado exclusivamente nos fluxos críticos (ex: login, salvamento de progresso). Deve levar no máximo 30-40 minutos dos QAs.

Regressão: Focada no período pré-freeze. Inicialmente baseada em um checklist estruturado das funcionalidades principais do trimestre, expandindo conforme novas features são entregues.

Testes Exploratórios: Deixaria de ser a atividade majoritaria do time e passaria a ser direcionado por sessões (com tempo/prazo definido). Exemplo: "Sessão de 1 hora focada em quebrar o sistema de login" "Sessão de 4 horas com testes de Carga e performance).  


 **O que NÃO testar agora:** Automação de interface (UI) complexa, fluxos cosméticos (ex:erros visuais, conquistas secundárias que não impactem a retenção imediata). Focar nisso agora geraria um custo de manutenção insustentável para 2 QAs juniores.

---

## 3. Mudança no Fluxo (Shift-Left)

Para antecipar a descoberta de bugs, o fluxo deve passar a contar com a participação ativa do QA desde a concepção:

Ideação e Refinamento Técnico

Como funcionará: O QA deixa de esperar a build semanal para testar. No momento em que o desenvolvedor começa a planejar as atividades da feature, o QA apoia desenhando os cenários de teste (usando abordagens como BDD/Gherkin). Isso ajuda o desenvolvedor a pensar nas exceções antes de codificar, e ao executar os principais cenários antes de mandar para o QA eliminando o bug antes mesmo dele existir.


## 4. Alocação do QA no Ciclo de Produção

O QA atuará de forma contínua e não mais como uma "fase final" de checkout.

 Momento 1: Planejamento/Refinamento. Responsabilidade: Validar regras de negócio, apontar riscos de integração e definir critérios de aceite junto com o time.
 
 Momento 2: Desenvolvimento Ativo. Responsabilidade: Apoiar o desenvolvedor com massa de dados e entendimento de cenários de borda. Preparar os roteiros de testes da build semanal.  
 
 Momento 3: Validação da Build (Semanal). Responsabilidade: Executa e acompanha os resultados da build da semana com foco  no incremento entregue.
 
 Momento 4: Encerramento do Ciclo (Trimestral). Responsabilidade: Executar regressão enxuta e liderar sessões de testes exploratórios com o time.  


 ## 5. Governança e Liderança de Pessoas - Divisão de Responsabilidades

Atividades do QA Lead (Estratégico)

Negociar e sustentar os novos processos (Definição de pronto (DoD)/ Pronto para desenvolver (DoR) ) com os devs, mitigando a resistência a mudanças;  
Modelar a estratégia macro de testes e estruturar os templates de planos de teste e métricas(Ferramentas Gherking + BDD + DORA Metrics);  
Avaliar capacidade e limite de WIP do time;  
Blindar o time júnior de cobranças externas diretas, atuando como facilitador;


O que Delegar (para os 2 QAs Juniores)

Execução diária/semanal dos Smoke Tests criados e testes funcionais das histórias;
Escrita dos casos de teste baseados nos refinamentos;  
Condução das sessões de testes exploratórios direcionados;  
Abertura e acompanhamento de bugs detalhados (com logs, passos e comportamento esperado).


## 6. Iniciativa de 8 Semanas para Elevar o Nível do QA

Proposta: Programa de Mentoria Prática e Guilda de Qualidade.

Semanas 1 a 4 focada em estruturação e definição de processo: Treinar os QAs juniores em técnicas de design de testes para que elevem seus critérios de regressão focadas em games; 
Capacitar ao uso de uma ferramenta/framework gratuita para gerenciamento dos teste cases (Muitas de mercado ja conta com IA para acelerar);  
Criar um template padrão para criação de bugs com clareza para reduzir o tempo de correção;  
Mentoria e encorajamento do TESTADOR vs QA, mostrar que o QA que participa desde o inicio e aplica shift-left consegue obter mais valor na esteira e não só na etapa final como um testador.  


Semanas 5 a 8 Focada na introdução técnica e PoC de automações): Iniciar uma Prova de Conceito (PoC) com uma ferramenta de automação gratuita/open-source (ex: uma ferramenta de teste de API ou framework leve) para validar os principais testes que se repetem com frequencia;   
Observabilidade: Capacitação básica em leitura de logs do servidor/engine do jogo para relatórios mais técnicos;  
Introduzir a primeiros code reviews, aprendendo assim a arquitetura proposta e descobrindo talentos.

## 7. Gestão de Crise e Tomada de Decisão

Cenário: 1 Bug crítico, afeta 20% dos jogadores, correção leva 2 dias, release é amanhã

Decisão: 🔴 BLOQUEAR O RELEASE PÚBLICO.

A comunicação deve ser transparente, baseada em dados (sem tom de acusação) e focada na experiência do jogador.

Mensagem para os Stakeholders / Time:

"Time, identificamos um bug impeditivo durante o freeze que afeta diretamente a experiência de 20% dos nossos jogadores em um fluxo crítico do jogo. 
Alinhado com nosso foco em retenção e para evitar o impacto que tivemos no último release (onde 9 bugs escaparam), tomei a decisão de adiar o release público por 3 dias. O time de desenvolvimento estimou 2 dias para a correção, e utilizaremos o terceiro dia para revalidação e garantia da build. 
Conto com o apoio de todos para entregarmos a melhor experiência possível.

Estou à disposição para esclarecer eventuais dúvidas."
