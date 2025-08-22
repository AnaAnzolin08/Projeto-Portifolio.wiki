<html>
<body>
<!--StartFragment--><p><strong>Caso de Teste: Agendar e Iniciar Passeio</strong></p>
<p><strong>Pré-condições:</strong></p>
<ul>
<li>Usuário autenticado no sistema.</li>
<li>Aplicativo de Gerenciamento de Passeio Pet com cachorro cadastrado.</li>
</ul>
<p><strong>Passos e Resultados Esperados:</strong></p>

Passo | Ação | Resultado Esperado
-- | -- | --
1 | Acessar o aplicativo | Interface inicial carregada corretamente.
2 | Preencher data futura e hora válida | Formulário aceita os dados inseridos.
3 | Clicar no botãoAgendar | Passeio é adicionado à lista de agendamentos.
4 | Selecionar o passeio do cão | Informações detalhadas do passeio são exibidas.
5 | Clicar emIniciar Passeio | Sistema inicia o passeio e exibe cronômetro.
6 | Clicar emFinalizar Passeio | Sistema finaliza o passeio e o adiciona ao histórico.


<p>Bugs encontrados</p>
<p><a href="https://github.com/AnaAnzolin08/Projeto-Portifolio/issues/6">**Bug 6 - Quando atualiza a pagina , o histórico automaticamente apaga</a>r**</p>
<p><a href="https://github.com/AnaAnzolin08/Projeto-Portifolio/issues/5"><strong>Bug 5 - Problemas ocorrem após o agendamento de horário e data, quando as informações do passeio são registradas</strong></a></p>
<p><a href="https://github.com/AnaAnzolin08/Projeto-Portifolio/issues/4"><strong>Bug 4 - Problemas com botão de excluir histórico</strong></a></p>
<p><a href="https://github.com/AnaAnzolin08/Projeto-Portifolio/issues/3"><strong>Bug 3 - Botão &quot;Limpar Históric</strong></a></p>
<p><a href="https://github.com/AnaAnzolin08/Projeto-Portifolio/issues/2"><strong>Bug 2- Falha na validação de tempo mínimo (10 min</strong></a></p>
<p><strong>Bug1 -Permite iniciar passeio com apenas horário sem data</strong></p>
<!-- notionvc: f8743d01-181d-4a45-a603-443cc6b7ebee --><!--EndFragment-->
</body>
</html>**Caso de Teste: Agendar e Iniciar Passeio**

**Pré-condições:**

- Usuário autenticado no sistema.
- Aplicativo de Gerenciamento de Passeio Pet com cachorro cadastrado.

**Passos e Resultados Esperados:**

| **Passo** | **Ação** | **Resultado Esperado** |
| --- | --- | --- |
| 1 | Acessar o aplicativo | Interface inicial carregada corretamente. |
| 2 | Preencher data futura e hora válida | Formulário aceita os dados inseridos. |
| 3 | Clicar no botão**Agendar** | Passeio é adicionado à lista de agendamentos. |
| 4 | Selecionar o passeio do cão | Informações detalhadas do passeio são exibidas. |
| 5 | Clicar em**Iniciar Passeio** | Sistema inicia o passeio e exibe cronômetro. |
| 6 | Clicar em**Finalizar Passeio** | Sistema finaliza o passeio e o adiciona ao histórico. |

**Requisitos Funcionais:**

- Agendamento de passeios com data e hora específicas
- Validação de tempo mínimo de antecedência (mínimo de 10 minutos)
- Iniciar e finalizar passeios
- Remover passeios agendados
- Limpar histórico completo de passeios
- Agendamento de múltiplos passeios
- Exibição de mensagens de feedback para cada ação (agendamento, início, conclusão, etc.)

**Requisitos Não Funcionais:**

| **ID** | RNF-001 |
| --- | --- |
| **Tipo** | Performance |
| **Descrição** | O aplicativo deve carregar todas as funcionalidades em no máximo 3 segundos, garantindo uma experiência fluida para os usuários que precisam agendar passeios rapidamente. |
| **Prioridade** | Alta |
| **Métrica/Medida** | Tempo de carregamento em segundos |
| **Método de Verificação** | Teste automatizado com Cypress para medição de performance |
| **Restrições** | Limitações de processamento em dispositivos móveis mais antigos |
| **Responsável** | Equipe de Desenvolvimento Frontend |
| **Dependências** | Otimização do banco de dados, implementação de cache local |

**Requisitos** 

**Épico: Gerenciador de Passeio Pet**

**Descrição:** Como tutor de pet, desejo agendar e gerenciar passeios para meu animal, e como cuidador, registrar o início e término dessas atividades.

**User Stories:**

- **US-1:** **Agendar Passeios**
    - **Como** tutor, **quero** agendar passeios com data/hora, **para** organizar a rotina do pet.
    - **Critérios de Aceitação:**
        - **CA-1.1:** Selecionar data via #-data (atual/futura)**CA-1.1:** Selecionar data via #-data (atual/futura)
        - **CA-1.2:** Selecionar hora via #time (atual/futura)**CA-1.2:** Selecionar hora via #time (atual/futura)
        - **CA-1.3:** Rejeitar agendamentos com <10 min**CA-1.3:** Rejeitar agendamentos com <10 min
        - **CA-1.4:** Exibir confirmação após agendamento**CA-1.4:** Exibir confirmação após agendamento
- **US-2:** **Gerenciar Passeios**
    - **Como** cuidador, **quero** iniciar/finalizar passeios, **para** documentar atividades.
    - **Critérios de Aceitação:**
        - **CA-2.1:** Botão para iniciar passeio**CA-2.1:** Botão para iniciar passeio
        - **CA-2.2:** Botão para finalizar passeio**CA-2.2:** Botão para finalizar passeio
        - **CA-2.3:** Exibir confirmações de início/fim**CA-2.3:** Exibir confirmações de início/fim
- **US-3:** **Gerenciar Histórico**
    - **Como** usuário, **quero** remover passeios/limpar histórico, **para** organizar agenda.
    - **Critérios de Aceitação:**
        - **CA-3.1:** Remover passeios via botão .delete
        - **CA-3.2:** Botão historico  para limpar histórico
        - **CA-3.3:** Exibir confirmação após remoção
- **US-4:** **Agendamento Múltiplo**
    - **Como** tutor, **quero** agendar múltiplos passeios, **para** planejar várias atividades.
    - **Critérios de Aceitação:**
        - **CA-4.1:** Permitir inclusão de vários passeios
        - **CA-4.2:** Exibir todos os passeios agendados
        

**Caso de Teste: Agendar e Iniciar Passeio**

**Pré-condições:**

- Usuário autenticado no sistema.
- Aplicativo de Gerenciamento de Passeio Pet com cachorro cadastrado.

**Passos e Resultados Esperados:**

| **Passo** | **Ação** | **Resultado Esperado** |
| --- | --- | --- |
| 1 | Acessar o aplicativo | Interface inicial carregada corretamente. |
| 2 | Preencher data futura e hora válida | Formulário aceita os dados inseridos. |
| 3 | Clicar no botão**Agendar** | Passeio é adicionado à lista de agendamentos. |
| 4 | Selecionar o passeio do cão | Informações detalhadas do passeio são exibidas. |
| 5 | Clicar em**Iniciar Passeio** | Sistema inicia o passeio e exibe cronômetro. |
| 6 | Clicar em**Finalizar Passeio** | Sistema finaliza o passeio e o adiciona ao histórico. |

**Potenciais Bugs:**

Após análise do código de teste Cypress para o Gerenciador de Passeio Pet, foram identificados os seguintes possíveis problemas:

- **Validação de tempo mínimo:** O sistema rejeita agendamentos com menos de 10 minutos de antecedência (identificado no TC02). Este comportamento pode ser intencional conforme requisitos ou pode ser considerado uma limitação indesejada.
- **Seleção de passeio imprecisa:** No TC03, os testes acionam os botões de iniciar e finalizar sem especificar qual passeio está sendo afetado, sugerindo possível falha na identificação específica de passeios ou limitação para gerenciar apenas um passeio por vez.
- **Problemas de interface com botão de exclusão:** O TC04 utiliza {force: true} para clicar no botão de exclusão, indicando possíveis problemas de visibilidade ou sobreposição de elementos na interface.
    - **Exclusão total sem confirmação:** O TC05 sugere que a função de limpar histórico remove todos os passeios sem solicitar confirmação, representando risco de perda acidental de dados.

**Plano e Estratégia de Testes**

**Estratégia de Testes Adaptada**

Baseado na ISO-29119-3.

1. **Épico e Estimativa Geral de Esforço em Testes**

Épico: Gerenciador de Passeio Pet - Estimativa: 40 horas-teste

1. **User Stories e Estimativa de Esforço em Testes**

Baseado na análise dos requisitos e casos de testes existentes.

1. **Condições de Teste e Camadas**

As condições de teste serão implementadas em diferentes camadas: UI (interface do usuário), integração e unitário.

**US-1: Agendar Passeios**

| **ID** | **Condição** | **Resultado Esperado** | **Camada** |
| --- | --- | --- | --- |
| CT-1.1 | Agendar passeio com data e hora válidas | Passeio adicionado à lista de agendamentos | UI |
| CT-1.2 | Agendar passeio com menos de 10 minutos de antecedência | Sistema rejeita o agendamento e exibe mensagem | UI / Unitário |
| CT-1.3 | Validar formato de entrada de data e hora | Sistema aceita apenas formatos válidos | Unitário |
| CT-1.4 | Iniciar o passeio | Sistema exibe mensagem de que o passeio foi iniciado | UI |
| CT-1.5 | Finalizar o passeio | Sistema exibe mensagem de que o passeio foi concluído | UI |
| CT-1.6 | Remover um passeio agendado | Passeio removido da lista e mensagem exibida | UI |
| CT-1.7 | Limpar histórico de passeios | Lista de agendamentos deve ficar vazia | UI |
| CT-1.8 | Agendar múltiplos passeios | Lista deve conter todos os passeios agendados | UI |

**US-2: Gerenciar Passeios**

| **ID** | **Condição** | **Resultado Esperado** | **Camada** |
| --- | --- | --- | --- |
| CT-2.1 | Iniciar passeio agendado | Sistema inicia o passeio e exibe cronômetro | UI |
| CT-2.2 | Finalizar passeio em andamento | Sistema finaliza o passeio e o adiciona ao histórico | UI |
| CT-2.3 | Validar a identificação correta do passeio selecionado | Sistema manipula apenas o passeio selecionado | Integração |

**US-3: Gerenciar Histórico**

| **ID** | **Condição** | **Resultado Esperado** | **Camada** |
| --- | --- | --- | --- |
| CT-3.1 | Remover passeio individual | Passeio removido do histórico | UI |
| CT-3.2 | Limpar histórico completo | Todos os passeios removidos | UI |
| CT-3.3 | Verificar visibilidade do botão de exclusão | Botão de exclusão visível e clicável | UI |
1. **Missões de Teste Exploratório**

Missões de teste exploratório para descobrir problemas não identificados nos testes estruturados:

- Missão 1: Explorar o limite de agendamentos múltiplos (verificar se há restrições de quantidade)
- Missão 2: Verificar o comportamento do sistema quando um passeio é iniciado e o aplicativo é fechado
- Missão 3: Testar a usabilidade da interface em diferentes dispositivos e tamanhos de tela
1. **Testes Não-Funcionais**

Os seguintes testes não-funcionais serão executados:

- Teste de persistência de dados: Verificar se os agendamentos são mantidos após o fechamento e reabertura do aplicativo
- Teste de performance: Validar o tempo de resposta para adicionar e gerenciar múltiplos passeios
- Teste de usabilidade: Avaliar a intuitividade da interface para as principais funcionalidades

**Requisitos** 

**Épico: Gerenciador de Passeio Pet**

**Descrição:** Como tutor de pet, desejo agendar e gerenciar passeios para meu animal, e como cuidador, registrar o início e término dessas atividades.

**User Stories:**

- **US-1:** **Agendar Passeios**
    - **Como** tutor, **quero** agendar passeios com data/hora, **para** organizar a rotina do pet.
    - **Critérios de Aceitação:**
        - **CA-1.1:** Selecionar data via #-data (atual/futura)**CA-1.1:** Selecionar data via #-data (atual/futura)
        - **CA-1.2:** Selecionar hora via #time (atual/futura)**CA-1.2:** Selecionar hora via #time (atual/futura)
        - **CA-1.3:** Rejeitar agendamentos com  iniciar quando for horario e data atual
        - **CA-1.4:** Exibir confirmação após agendamento
        - Exibir confirmação após agendamento
- **US-2:** **Gerenciar Passeios**
    - **Como** cuidador, **quero** iniciar/finalizar passeios, **para** documentar atividades.
    - **Critérios de Aceitação:**
        - **CA-2.1:** Botão para iniciar passeio**CA-2.1:** Botão para iniciar passeio
        - **CA-2.2:** Botão para finalizar passeio**CA-2.2:** Botão para finalizar passeio
        - **CA-2.3:** Exibir confirmações de início/fim**CA-2.3:** Exibir confirmações de início/fim
- **US-3:** **Gerenciar Histórico**
    - **Como** usuário, **quero** remover passeios/limpar histórico, **para** organizar agenda.
    - **Critérios de Aceitação:**

Caso de Teste

| **ID** | **Objetivo** | **Passos** | **Resultado Esperado** |
| --- | --- | --- | --- |
| **TC01** | Validar agendamento com data/hora futura. | 1. Acessar app. 2. Inserir data/hora futura. 3. Clicar "Agendar". | Mensagem de sucesso com "agendado". |
| **TC02** | Verificar rejeição com menos de 10min. | 1. Acessar app. 2. Inserir data/hora com <10min. 3. Clicar "Agendar". | Erro com "menos de 10 minutos". |
| **TC03** | Testar fluxo início-conclusão. | 1. Acessar app. 2. Clicar "Iniciar". 3. Clicar "Finalizar". | Mensagens "iniciado" e "concluído". |
| **TC04** | Validar remoção de agendamento. | 1. Agendar passeio. 2. Clicar botão exclusão. | Mensagem "removido". |
| **TC05** | Verificar limpeza do histórico. | 1. Agendar passeios. 2. Clicar "Limpar Histórico". | Lista vazia. |
| **TC06** | Validar múltiplos agendamentos. | 1. Agendar 3 passeios seguidos. | Lista com 3 historico. |
| **TC07** | Impedir agendamento no passado. | 1. Inserir data/hora passada. 2. Clicar "Agendar". | Erro "não é possível agendar no passado". |
| **TC08** | Rejeitar agendamento incompleto. | 1. Acessar app. 2. Deixar campos vazios. 3. Clicar "Agendar". | Erro indicando campos obrigatórios. |
| **TC09** | Validar status no histórico. | Verificar histórico após iniciar e finalizar. | Status "iniciado" e "finalizado" no histórico. |

Bugs encontrados

  

[[**Bug 6 - Quando atualiza a pagina , o histórico automaticamente apaga](https://github.com/AnaAnzolin08/Projeto-Portifolio/issues/6)](https://github.com/AnaAnzolin08/Projeto-Portifolio/issues/6)r**

[**[Bug 5 - Problemas ocorrem após o agendamento de horário e data, quando as informações do passeio são registradas](https://github.com/AnaAnzolin08/Projeto-Portifolio/issues/5)**](https://github.com/AnaAnzolin08/Projeto-Portifolio/issues/5)

[**[Bug 4 - Problemas com botão de excluir histórico](https://github.com/AnaAnzolin08/Projeto-Portifolio/issues/4)**](https://github.com/AnaAnzolin08/Projeto-Portifolio/issues/4)

[**[Bug 3 - Botão "Limpar Históric](https://github.com/AnaAnzolin08/Projeto-Portifolio/issues/3)**](https://github.com/AnaAnzolin08/Projeto-Portifolio/issues/3)

[**[Bug 2- Falha na validação de tempo mínimo (10 min](https://github.com/AnaAnzolin08/Projeto-Portifolio/issues/2)**](https://github.com/AnaAnzolin08/Projeto-Portifolio/issues/2)

**Bug1 -Permite iniciar passeio com apenas horário sem data**


