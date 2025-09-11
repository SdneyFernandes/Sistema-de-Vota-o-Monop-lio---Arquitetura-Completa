# 🚀 Sistema de Votação "Monopólio" - Arquitetura Completa

**Monopólio** é uma plataforma de votação, construída sobre uma arquitetura de microsserviços, projetada para modernizar e resolver os desafios de processos eleitorais manuais.

**➡️ Aplicação ao vivo:** **[www.meuvoto.giize.com](https://www.meuvoto.giize.com/)**

**Usuario teste, liberado apenas em dias sem decorencia de sessão:**

**Login|senha admin:** adminteste@teste.com  |  admin0

**Login|senha user:** userteste@teste.com  |  user00

<img width="1364" height="647" alt="Captura de tela 2025-09-11 115953" src="https://github.com/user-attachments/assets/bf283f50-717e-4d3a-ad1a-8601f9aad332" />
<img width="1351" height="648" alt="Captura de tela 2025-09-11 122641" src="https://github.com/user-attachments/assets/47d793e9-048b-46ee-9bc8-49ed51fc5876" />
<img width="1343" height="637" alt="Captura de tela 2025-09-11 122727" src="https://github.com/user-attachments/assets/c4a4060a-252a-4bf8-abd9-ea7098007e7b" />
<img width="1356" height="644" alt="Captura de tela 2025-09-11 115543" src="https://github.com/user-attachments/assets/7d204028-e41e-4ed7-b403-289d07c211ba" />
![488463365-bf206dd8-7c6c-4681-b9d3-41d0091284f8](https://github.com/user-attachments/assets/a41355d4-5522-46f5-92cd-9c7cc144b388)
![488463360-02d91510-da7d-47ab-8dd2-d2b224379928](https://github.com/user-attachments/assets/bab3f302-488d-436b-85df-bc08bee58538)



## 🎯 O Problema e a Solução!
Este projeto nasceu como uma iniciativa voluntária para digitalizar o processo de eleições da comunidade acadêmica da minha faculdade. O método tradicional, baseado em papel e contagem manual, era lento, propenso a erros, pouco transparente e dificultava a participação.

O **Monopólio** foi criado para substituir esse sistema obsoleto por uma plataforma:

  * **Acessível:** Permite que os membros votem de qualquer lugar.
  * **Transparente:** Fornece resultados apurados.
  * **Segura:** Garante a integridade do voto e o controle de acesso dos participantes.
  * **Eficiente:** Automatiza a criação de sessões, o registro de votos e a apuração, eliminando o trabalho manual.

-----

## 🏗️ Arquitetura de Microsserviços

O sistema é distribuído em componentes independentes que se comunicam via API. Toda a infraestrutura está implantada na plataforma **Render**, utilizando o plano gratuito.

```mermaid
graph TD
    subgraph "Domínio: meuvoto.giize.com"
        A[Frontend - Next.js] --> B(API Gateway);
    end

    subgraph "Rede Interna - Render"
        B --> C[User Service - Java/Spring];
        B --> D[Vote Service - Java/Spring];
        C --> E[PostgreSQL Database];
        D --> E;
    end

    subgraph "Serviços Externos"
        F[UptimeRobot] -- Ping 5 min --> A;
        F -- Ping 5 min --> B;
        F -- Ping 5 min --> C;
        F -- Ping 5 min --> D;
        C -- Métricas --> G[Grafana Cloud];
    end

    style A fill:#4CAF50,stroke:#333,stroke-width:2px,color:#fff
    style B fill:#2196F3,stroke:#333,stroke-width:2px,color:#fff
    style C fill:#FFC107,stroke:#333,stroke-width:2px,color:#000
    style D fill:#FF9800,stroke:#333,stroke-width:2px,color:#000
    style E fill:#9E9E9E,stroke:#333,stroke-width:2px,color:#fff
    style F fill:#E91E63,stroke:#333,stroke-width:2px,color:#fff
    style G fill:#00BCD4,stroke:#333,stroke-width:2px,color:#fff
```

| Componente | Link Público / Interno | Descrição |
| :--- | :--- | :--- |
| **Frontend** | `www.meuvoto.giize.com` | Interface do usuário em Next.js para login, votação e dashboards. |
| **API Gateway**| `api.meuvoto.giize.com` | Ponto de entrada único. Gerencia roteamento e autenticação via cookies. |
| **User Service**| `...user-service.onrender.com` | Microsserviço interno para gerenciar usuários, registro e validação. |
| **Vote Service**| `...vote-service.onrender.com`| Microsserviço interno para gerenciar sessões de votação e votos. |
| **Database** | `...oregon-postgres.render.com`| Instância PostgreSQL compartilhada pelos serviços. |

-----

## 🛠️ Desafios em Produção e Soluções Implementadas

Esta seção destaca os principais problemas técnicos enfrentados durante o desenvolvimento e a implantação, e as estratégias utilizadas para resolvê-los.

### 1\. **Autenticação Quebrada no Mobile**

  * **Problema:** A autenticação baseada em cookies funcionava perfeitamente em navegadores de desktop, mas falhava em dispositivos móveis (especialmente Safari/iPhone). Os usuários faziam login e eram imediatamente desconectados.
  * **Causa Raiz:** Os navegadores móveis têm políticas de privacidade extremamente rígidas contra **cookies de terceiros (third-party cookies)**. Como o frontend (`voting-frontend.onrender.com`) e o backend (`...api-gateway.onrender.com`) estavam em domínios diferentes, o navegador bloqueava o cookie de autenticação por segurança.
  * **Solução Definitiva:**
    1.  **Domínio Personalizado:** Adquiri o domínio `meuvoto.giize.com`.
    2.  **Unificação via Subdomínios:** Configurei o frontend para rodar em `www.meuvoto.giize.com` e o API Gateway em `api.meuvoto.giize.com`.
    3.  **Transformação para Same-Site:** Com essa mudança, a comunicação passou a ser **"same-site"**. O cookie deixou de ser um "terceiro suspeito" e se tornou um **cookie primário (first-party)**, que é aceito e confiável por todos os navegadores.
    <!-- end list -->
      * **Resultado:** A autenticação tornou-se robusta e funcional em todas as plataformas, resolvendo o problema de forma definitiva.

### 2\. Fuso Horário

  * **Problema:** Ao criar uma sessão de votação, o sistema acusava erros absurdos, como "a data de término não pode ser anterior à data de início", mesmo com as datas corretas.
  * **Causa Raiz:** O servidor do banco de dados na Render está localizado no fuso horário de Oregon (UTC-7), enquanto o desenvolvimento e os usuários estavam em outro fuso. O código Java estava usando `LocalDateTime` (que não tem informação de fuso horário) para comparar com `Instant` (que é sempre UTC), causando inconsistências.
  * **Solução Aplicada:** Padronizei todas as operações de data e hora no backend para usar exclusivamente o tipo `Instant`. Todas as datas são agora tratadas em **UTC**, garantindo que a lógica de negócio seja consistente e agnóstica em relação à localização do servidor ou do usuário.

### 3\. Mantendo os Serviços Vivos (E o Monitoramento Ativo)

  * **Problema:** O plano gratuito da Render coloca os serviços em modo de repouso ("sleep") após 15 minutos de inatividade. Isso causava dois grandes problemas: longos "cold starts" para o primeiro usuário a acessar, e a interrupção da coleta de métricas para o Grafana Cloud.
  * **Solução Criativa:** Implementei uma estratégia de **"keep-alive"** utilizando o serviço gratuito **UptimeRobot**.
    1.  **Monitores de Heartbeat:** Configurei monitores para fazer uma requisição "ping" a cada 5 minutos para os endpoints de saúde (`/actuator/health`) de todos os serviços (Frontend, Gateway, User e Vote).
    2.  **Atividade Constante:** Essas chamadas simulam tráfego contínuo, impedindo que a Render suspenda os serviços.
    <!-- end list -->
      * **Resultado:** Eliminei o "cold start", melhorei drasticamente o tempo de resposta e, mais importante, garanti a **coleta de métricas 24/7**, viabilizando um monitoramento profissional e contínuo com Prometheus e Grafana em um ambiente com custo zero.

### 4\. Controle de Acesso com Whitelist

  * **Requisito de Negócio:** A aplicação precisava restringir o registro de contas apenas para um grupo autorizado de usuários.
  * **Solução Implementada:** Criei um sistema de **whitelist** gerenciado por uma **Variável de Ambiente** (`REGISTRATION_WHITELIST_EMAILS`) no `user-service`.
      * **Flexibilidade:** A lista de e-mails permitidos pode ser atualizada diretamente no painel da Render, sem necessidade de um novo deploy.
      * **Segurança:** O serviço valida cada tentativa de registro e bloqueia e-mails não autorizados, gerando logs e métricas de segurança para monitorar tentativas de acesso indevido.

-----

## 📚 Repositórios do Projeto

Este projeto é dividido em múltiplos repositórios, cada um representando um microsserviço ou componente da arquitetura.

| Repositório | Descrição |
| :--- | :--- |
| 💻 **[voting-system-frontend](https://github.com/SdneyFernandes/voting-frontend.git)** | Aplicação Next.js/TypeScript que serve como interface para os usuários. |
| 🚪 **[voting-system-api-gateway](https://github.com/SdneyFernandes/voting-system-api-gateway.git)** | Gateway central em Spring Cloud, responsável por roteamento e segurança. |
| 👤 **[voting-system-user-service](https://github.com/SdneyFernandes/voting-system-user-service.git)** | Microsserviço em Java/Spring para gerenciamento de usuários. |
| 🗳️ **[voting-system-vote-service](https://github.com/SdneyFernandes/voting-system-vote-service.git)** | Microsserviço em Java/Spring para gerenciamento de votações e votos. |

-----

## ⚙️ Stack de Tecnologias

| Categoria | Tecnologias |
| :--- | :--- |
| **Frontend** | Next.js, React, TypeScript, Axios, React Context API, CSS |
| **Backend** | Java 21, Spring Boot 3, Spring Cloud Gateway, Spring Security, Spring Data JPA |
| **Database** | PostgreSQL 16 |
| **Infra & Deploy**| Docker, Render, UptimeRobot |
| **Monitoramento**| Micrometer, Prometheus, Grafana Cloud |
| **Documentação** | OpenAPI (Swagger) |

-----

## 📝 Próximos Passos e Melhorias

  - [ ] **Refatoração de Estilos no Frontend:** Criar um sistema de design coeso com componentes reutilizáveis e uma estratégia de estilização mais escalável (ex: CSS Modules ou Tailwind CSS).
  - [ ] **Cobertura de Testes:** Implementar testes unitários e de integração em todos os microsserviços para aumentar a confiabilidade.
  - [ ] **Comunicação Assíncrona:** Introduzir um message broker (como RabbitMQ ou Kafka) para notificações (ex: "uma nova sessão foi criada"), desacoplando ainda mais os serviços.
