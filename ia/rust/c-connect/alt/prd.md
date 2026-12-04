# PRD — Aplicação de Suporte Remoto (Tipo AnyDesk)

**Produto:** Aplicação de acesso e suporte remoto multiplataforma  
**Versão:** 1.1 (atualizado com validação de escopo)  
**Status:** Escopo validado — pronto para arquitetura  
**Autor:** Analista de Requisitos e Arquitetura  
**Data:** 04/12/2026

---

## 1. Sumário Executivo

A solução é uma aplicação de suporte remoto que permite que técnicos de suporte acessem, diagnostiquem e resolvam problemas em dispositivos de usuários finais a distância, de forma segura, rápida e com o consentimento explícito do usuário remoto. O público-alvo inclui equipes de TI internas, provedores de serviços gerenciados (MSPs), help desks e usuários avançados que precisam prestar ou receber suporte remoto.

O foco desta versão é exclusivamente nos **requisitos de produto, funcionalidades e recursos**. Decisões técnicas (linguagens, frameworks, stack, infraestrutura) serão tratadas em documento de arquitetura separado.

---

## 2. Problema

Organizações e usuários finais enfrentam dificuldades para:

- Obter suporte técnico imediato sem deslocamento físico de técnicos;
- Compartilhar arquivos e acessar dispositivos remotos de forma segura;
- Gerenciar múltiplos dispositivos distribuídos geograficamente;
- Registrar sessões de suporte para auditoria e treinamento;
- Manter conformidade com leis de proteção de dados (ex.: LGPD/GDPR) durante acessos remotos.

Soluções existentes muitas vezes são complexas de instalar para o usuário final, carecem de granularidade de permissões ou não oferecem experiência unificada entre desktop e mobile.

---

## 3. Objetivos e Metas de Produto

| Objetivo | Métrica de Sucesso (exemplos) |
|----------|-------------------------------|
| Estabelecer sessão remota em menos de 60 segundos após o envio do ID | Tempo médio de conexão < 60s |
| Garantir que nenhum acesso ocorra sem consentimento explícito do usuário remoto | 100% das sessões iniciadas com aceite do destino |
| Permitir transferência de arquivos bidirecional durante sessão ativa | Sucesso em 99% das transferências |
| Oferecer experiência consistente em desktop (Windows/Linux) e mobile (apenas como origem) | Paridade funcional em desktop |
| Registrar auditoria completa de todas as sessões | 100% das sessões com log imutável |

---

## 4. Público-Alvo e Personas

### 4.1 Personas

| Persona | Papel | Necessidades Principais |
|---------|-------|-------------------------|
| **Técnico de Suporte (Alex)** | Presta suporte remoto a clientes e colegas | Conectar rapidamente, ver múltiplos monitores, transferir arquivos, reiniciar remotamente, anotar na tela |
| **Usuário Final (Maria)** | Recebe suporte no próprio dispositivo | Instalar/usar com mínimo esforço (agente portátil, sem instalação), entender o que o técnico está fazendo, revogar acesso a qualquer momento |
| **Gestor de TI / Admin (João)** | Gerencia dispositivos, usuários e políticas da organização | Criar perfis de permissão, visualizar logs de auditoria, gerar relatórios de uso, implantar o agente |
| **Cliente Empresarial (Contratante)** | Terceiriza suporte via MSP | SLA visível, histórico de atendimentos, isolamento de dados entre clientes, tela de boas-vindas com marca da organização |

---

## 5. Escopo

### 5.1 Dentro do Escopo (MVP e versões subsequentes)

**A. Dispositivos e Plataformas**
- Foco principal: estações de trabalho **Windows e Linux**
- Suporte a dispositivos móveis (iOS, Android) **apenas como ponto de partida (origem)** para iniciar sessões, não como destino de controle remoto
- Suporte a múltiplos monitores na máquina remota

**B. Início de Sessão**
- Identificação do dispositivo remoto por ID numérico ou apelido (alias) personalizado
- Envio de solicitação de conexão com exigência de aceitação explícita pelo usuário remoto
- Modo de acesso não assistido (unattended) para dispositivos gerenciados, com autenticação prévia
- **Agente leve portátil (clique e execute)**: o usuário final não precisa instalar nada; basta executar o agente para gerar o ID e aceitar a conexão
- Sem uso de navegador/web para estabelecer sessões

**C. Controle Remoto**
- Controle total de teclado e mouse do dispositivo remoto
- Visualização em tempo real da área de trabalho remota
- Ajuste de qualidade/resolução da transmissão conforme largura de banda
- Alternância entre monitores em ambiente multi-monitor
- Bloqueio de teclado/mouse local durante a sessão (opcional)
- Reinicialização remota e reconexão automática (modo seguro / modo normal)
- Inserção do Ctrl+Alt+Del (ou equivalente) remotamente

**D. Colaboração durante a Sessão**
- Chat de texto entre técnico e usuário final
- Compartilhamento de área de trabalho bidirecional (técnico também pode compartilhar)
- Ferramenta de anotação/destaque na tela remota (caneta, seta, texto)
- Transferência de arquivos bidirecional (arrastar e soltar / navegador de arquivos)
- Compartilhamento de área de transferência (clipboard) entre dispositivos

**E. Gerenciamento de Dispositivos e Identidade**
- Lista de contatos / address book com dispositivos frequentes
- Grupos de dispositivos por cliente, departamento ou localização
- Perfis de permissão (funções): Administrador, Técnico, Usuário Final, Visitante
- Autenticação de usuário (login/senha) e autenticação de dois fatores (2FA)
- Gerenciamento de sessões ativas e encerramento remoto de sessões por admin

**F. Administração e Auditoria**
- Log de auditoria imutável (quem acessou, quando, de onde, por quanto tempo, ações realizadas)
- Relatórios de uso e desempenho de sessões
- Políticas de retenção de logs
- Tela de boas-vindas personalizável (branding) para o usuário final

**G. Segurança e Privacidade (visão de produto)**
- Criptografia de ponta a ponta das sessões
- Consentimento explícito e revogável a qualquer momento pelo usuário remoto
- Notificação visual constante ao usuário final de que a sessão está ativa
- Máscara ou desfoque de campos sensíveis (senhas) opcional
- Conformidade com LGPD/GDPR (direito ao esquecimento, exportação de dados, anonimização)

**H. Mobile (apenas como origem)**
- Iniciar sessões de suporte a partir de smartphones/tablets para desktops remotos
- Suporte a gestos de toque adaptados para controle remoto
- Notificações push para solicitações de conexão pendentes

### 5.2 Fora do Escopo (versão 1.0)

- Gravação de sessão em vídeo
- Chamada de áudio/vídeo nativa entre técnico e usuário
- Controle remoto de dispositivos móveis (mobile como destino)
- Acesso via navegador/web (sem agente)
- Gerenciamento de patches e atualização de SO remota
- Acesso a servidores via SSH/RDP nativo
- Impressão remota
- Integração com sistema de tickets (Jira, Zendesk, etc.)
- Modo de atendimento por call center com discagem automática

---

## 6. Requisitos Funcionais

### RF-01 — Identificação do Dispositivo
O sistema deve gerar um identificador único (ID) para cada dispositivo e permitir que o usuário defina um apelido (alias) personalizado e memorizável.

### RF-02 — Solicitação de Conexão Assistida
O sistema deve permitir que o técnico informe o ID ou alias do dispositivo remoto e envie uma solicitação de conexão. A sessão só se estabelece após o usuário remoto aceitar explicitamente.

### RF-03 — Acesso Não Assistido (Unattended)
O sistema deve permitir o cadastramento prévio de credenciais em dispositivos gerenciados, possibilitando conexão sem interação do usuário final, sujeita a políticas de permissão e auditoria.  
*(O volume estimado de dispositivos e método de implantação serão definidos em arquitetura.)*

### RF-04 — Controle Remoto de Interface
Durante a sessão ativa, o técnico deve visualizar a área de trabalho remota em tempo real e controlar teclado e mouse, com opção de alternar entre monitores.

### RF-05 — Qualidade de Transmissão Adaptativa
O sistema deve ajustar automaticamente resolução, taxa de quadros e compactação com base na condições de rede, com opção de ajuste manual pelo técnico.

### RF-06 — Chat em Sessão
Deve existir um canal de chat de texto em tempo real entre técnico e usuário final durante a sessão remota, com histórico visível para ambos.

### RF-07 — Transferência de Arquivos
O técnico e o usuário final devem poder enviar e receber arquivos durante a sessão, com indicação de progresso e confirmação de conclusão.

### RF-08 — Área de Transferência Compartilhada
O sistema deve sincronizar o clipboard entre os dispositivos conectados, permitindo copiar/colar texto e arquivos pequenos entre eles.

### RF-09 — Anotação na Tela
O técnico deve poder desenhar, destacar e adicionar texto sobre a tela remota em tempo real, visível ao usuário final.

### RF-10 — Reinicialização e Reconexão
O sistema deve oferecer opção de reiniciar o dispositivo remoto e reconectar automaticamente após o boot, incluindo suporte a reinicialização em modo de segurança.

### RF-11 — Agente Portátil (Sem Instalação)
O sistema deve fornecer um agente leve executável que o usuário final pode rodar sem instalar, gerando o ID do dispositivo e aguardando a solicitação de conexão. Não há uso de navegador para estabelecer sessões.

### RF-12 — Address Book
O usuário deve poder salvar dispositivos frequentes em uma lista de contatos, com agrupamento por etiquetas, clientes ou departamentos.

### RF-13 — Gerenciamento de Usuários e Perfis
O administrador deve criar usuários, atribuir perfis de permissão (Administrador, Técnico, Usuário Final, Visitante) e definir quais dispositivos cada perfil pode acessar.

### RF-14 — Autenticação e 2FA
O sistema deve oferecer login com usuário/senha e suporte a autenticação de dois fatores para acesso ao console de gerenciamento.

### RF-15 — Encerramento de Sessão
Qualquer participante (técnico ou usuário final) deve poder encerrar a sessão a qualquer momento. O administrador também deve poder forçar o encerramento de sessões ativas.

### RF-16 — Log de Auditoria
O sistema deve registrar, de forma imutável: data/hora, ID do técnico, ID do dispositivo remoto, duração, ações realizadas, arquivos transferidos e resultado da sessão.

### RF-17 — Relatórios de Uso
O administrador deve visualizar e exportar relatórios de sessões por período, técnico, dispositivo e cliente.

### RF-18 — Notificações Push
O sistema deve notificar o usuário remoto sobre solicitações de conexão pendentes, mesmo com o aplicativo em segundo plano (mobile e desktop).

### RF-19 — Branding da Tela de Boas-Vindas
O administrador da organização deve personalizar logotipo, cores e texto da tela apresentada ao usuário final ao iniciar uma sessão de suporte.

### RF-20 — Consentimento e Revogação
O sistema deve exibir aviso visual permanente durante a sessão ativa e permitir que o usuário final cancele o acesso com um clique, encerrando a conexão imediatamente.

---

## 7. Requisitos Não Funcionais (Visão de Produto)

### RNF-01 — Segurança
Todas as comunicações de sessão devem ser criptografadas de ponta a ponta. Credenciais não devem ser armazenadas em texto simples.

### RNF-02 — Privacidade e Conformidade
A solução deve estar em conformidade com LGPD e GDPR, incluindo consentimento explícito, direito à exclusão de dados e portabilidade de informações do usuário. Uso interno da organização (não comercialização do aplicativo).

### RNF-03 — Disponibilidade
O serviço de sinalização e emparelhamento deve estar disponível 24×7, com mecanismo de reconexão automática em caso de queda de rede.

### RNF-04 — Latência e Desempenho
A latência percebida no controle remoto deve ser inferior a 150 ms em conexões de banda larga estáveis.

### RNF-05 — Escalabilidade
A solução deve suportar milhares de sessões concorrentes sem degradação perceptível na experiência do usuário.

### RNF-06 — Usabilidade
Um usuário final não técnico deve conseguir iniciar ou aceitar uma sessão de suporte em menos de 3 cliques, sem necessidade de configuração de rede (firewall, portas, etc.) e sem instalar software (agente portátil).

### RNF-07 — Localização
A interface deve suportar múltiplos idiomas, com português do Brasil e inglês como idiomas prioritários.

### RNF-08 — Acessibilidade
A aplicação deve seguir diretrizes de acessibilidade (contraste, navegação por teclado, leitores de tela) para os módulos de administração e chat.

---

## 8. Histórias de Usuário (User Stories)

1. Como **técnico de suporte**, quero digitar o ID do computador do cliente e solicitar conexão, para que eu possa iniciar o atendimento rapidamente.
2. Como **usuário final**, quero receber uma janela de autorização antes de qualquer acesso remoto, para que eu mantenha o controle do meu dispositivo.
3. Como **técnico**, quero transferir um arquivo de driver para o computador remoto durante a sessão, para resolver o problema sem enviar e-mail.
4. Como **gestor de TI**, quero visualizar o log de todas as sessões realizadas no mês, para auditoria de segurança.
5. Como **usuário final**, quero ver uma barra visível informando que a sessão está ativa e poder encerrá-la a qualquer momento, para garantir minha privacidade.
6. Como **técnico**, quero reiniciar o computador remoto e reconectar automaticamente, para concluir atualizações que exigem reinicialização.
7. Como **administrador**, quero criar um perfil "Técnico Júnior" com permissão apenas para visualizar e chat, sem controle total, para supervisionar estagiários.
8. Como **técnico em trânsito**, quero iniciar uma sessão de suporte pelo meu smartphone para o computador (Windows/Linux) de um cliente, para atender fora do escritório.

---

## 9. Fluxos Principais (UX de Alto Nível)

### Fluxo A — Suporte Assistido (Atendido)
1. Usuário final executa o agente portátil e vê seu ID/alias na tela inicial (não instala nada).
2. Usuário final comunica o ID ao técnico (telefone, chat, portal).
3. Técnico digita o ID e envia solicitação de conexão.
4. Usuário final recebe notificação: "Técnico Alex deseja acessar seu dispositivo. Aceitar?".
5. Ao aceitar, a sessão é estabelecida; barra de status aparece no topo da tela.
6. Técnico controla o dispositivo, transfere arquivos, usa chat e anotações.
7. Ao concluir, técnico ou usuário encerra a sessão; log é salvo (sem gravação de vídeo).

### Fluxo B — Acesso Não Assistido (Gerenciado)
1. Dispositivo corporativo é cadastrado com credenciais prévias no console de administração.
2. Técnico acessa o console, seleciona o dispositivo da lista de gerenciados e inicia conexão.
3. Sessão é estabelecida sem interação do usuário final (sujeito a política).
4. Todas as ações são logadas para auditoria.

### Fluxo C — Encerramento de Emergência pelo Usuário
1. Durante sessão ativa, usuário final clica em "Encerrar sessão" na barra de status.
2. Conexão é imediatamente interrompida.
3. Técnico recebe notificação de desconexão; evento é registrado no log.

---

## 10. Métricas e KPIs

- Taxa de sucesso de conexão na primeira tentativa
- Tempo médio desde a solicitação até o estabelecimento da sessão
- Tempo médio de duração das sessões por categoria de incidente
- Número de sessões encerradas pelo usuário final (indica desconforto/desconfiança)
- Volume de arquivos transferidos por sessão
- Percentual de sessões com log de auditoria vs. totais
- Nível de satisfação (CSAT) pós-atendimento remoto

---

## 11. Roadmap Sugerido (Fases)

| Fase | Foco | Entregas Principais |
|------|------|---------------------|
| **Fase 1 — MVP** | Funcionalidade core | ID/alias, conexão assistida, agente portátil sem instalação, controle remoto, chat, transferência de arquivos, log básico |
| **Fase 2 — Gestão** | Administração | Address book, perfis de permissão, 2FA, console de admin, relatórios |
| **Fase 3 — Avançado** | Produtividade | Anotação na tela, reinicialização remota, multi-monitor |
| **Fase 4 — Mobile e Escala** | Mobilidade | Apps iOS/Android como origem, notificações push, branding da tela de boas-vindas, unattended access em massa |

---

## 12. Decisões de Escopo (Validadas com Stakeholders)

| Pergunta | Decisão |
|----------|---------|
| Dispositivos móveis como destino ou apenas ponto de partida? | **Apenas ponto de partida (origem).** Foco principal: Desktop para Desktop (Windows/Linux). |
| Suporte remoto sem instalação ou agente leve? | **Agente leve portátil**, sem instalação no destino. Sem uso de navegador. |
| Gravação de sessão: obrigatória ou opcional? | **Não necessária.** Removida do escopo da versão 1. |
| Integração com sistema de tickets (Jira, Zendesk)? | **Não na versão 1.** |
| White-label completo ou apenas tela de boas-vindas? | **Somente tela de boas-vindas.** |
| Exigências setoriais além de LGPD/GDPR? | **Uso próprio, não comercialização da app.** Suporte técnico a clientes. Conformidade LGPD/GDPR mantida. |
| Volume de dispositivos para unattended access e método de implantação? | **A definir em arquitetura.** |

---

## 13. Anexos e Referências (sugestão)

- Fluxogramas de navegação (wireframes de baixa fidelidade)
- Mapa de personas detalhado
- Matriz de riscos
- Benchmark de concorrentes (AnyDesk, TeamViewer, RustDesk, Splashtop)

---

*Documento gerado pelo Analista de Requisitos e Arquitetura. Escopo validado com stakeholders. Aprovação pendente para início da arquitetura técnica.*