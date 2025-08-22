<html>
<body>


## A aplicaçao é Gerenciador de passeio com seu pet 
<!--StartFragment--><h1>✅ Requisitos</h1>
<h2>Épico: Gerenciador de Passeio Pet</h2>
<p><strong>Descrição:</strong></p>
<p>Como tutor de pet, desejo agendar e gerenciar passeios para meu animal, e como cuidador, registrar o início e término dessas atividades, a fim de organizar e documentar a rotina do pet de forma eficiente.</p>
<p><strong>Requisitos Funcionais:</strong></p>
<ul>
<li><strong>Agendamento de passeios com data e hora específicas</strong></li>
<li><strong>Validação de tempo mínimo de antecedência (mínimo de 10 minutos)</strong></li>
<li><strong>Iniciar e finalizar passeios</strong></li>
<li><strong>Remover passeios agendados</strong></li>
<li><strong>Limpar histórico completo de passeios</strong></li>
<li><strong>Agendamento de múltiplos passeios</strong></li>
<li><strong>Exibição de mensagens de feedback para cada ação</strong></li>
</ul>
<p><strong>Requisitos Não Funcionais:</strong></p>
<ul>
<li><strong>Persistência de dados para manutenção dos agendamentos</strong></li>
<li><strong>Formato padronizado para entrada de data e hora</strong></li>
<li><strong>Interface intuitiva com botões específicos para cada funcionalidade</strong></li>
</ul>
<p><strong>Potenciais Bugs:</strong></p>
<p><strong>Identificados após análise:</strong></p>
<ul>
<li><strong>Validação de tempo mínimo: Rejeição de agendamentos com menos de 10 minutos</strong></li>
<li><strong>Seleção de passeio imprecisa: Botões de iniciar/finalizar sem especificar qual passeio</strong></li>
<li><strong>Problemas com botão de exclusão: Uso de teste indica problemas de visibilidade</strong>
<ul>
<li><strong>Exclusão total sem confirmação: Risco de perda acidental de dados</strong></li>
</ul>
</li>
</ul>
<h2>Plano e Estratégia de Testes</h2>
<p><strong>Baseado na ISO-29119-3</strong></p>
<ol>
<li><strong>Épico: Gerenciador de Passeio Pet - Estimativa: 40 horas-teste</strong></li>
</ol>
<p><strong>User Stories e Estimativa de Esforço:</strong></p>

Código | Descrição | Esforço
-- | -- | --
US-1 | Agendar Passeios | 12h
US-2 | Gerenciar Passeios | 10h
US-3 | Gerenciar Histórico | 8h
US-4 | Agendamento Múltiplo | 10h


caso de teste 
<html>
<body>
<!--StartFragment--><ul>
<li></li>
</ul>
<p><strong>Caso de teste</strong></p>

ID | Objetivo | Passos | Resultado Esperado
-- | -- | -- | --
TC01 | Validar agendamento com data/hora futura. | 1. Acessar app. 2. Inserir data/hora futura. 3. Clicar "Agendar". | Mensagem de sucesso com "agendado".
TC02 | Verificar rejeição com menos de 10min. | 1. Acessar app. 2. Inserir data/hora com <10min. 3. Clicar "Agendar". | Erro com "menos de 10 minutos".
TC03 | Testar fluxo início-conclusão. | 1. Acessar app. 2. Clicar "Iniciar". 3. Clicar "Finalizar". | Mensagens "iniciado" e "concluído".
TC04 | Validar remoção de agendamento. | 1. Agendar passeio. 2. Clicar botão exclusão. | Mensagem "removido".
TC05 | Verificar limpeza do histórico. | 1. Agendar passeios. 2. Clicar "Limpar Histórico". | Lista vazia.
TC06 | Validar múltiplos agendamentos. | 1. Agendar 3 passeios seguidos. | Lista com 3 historico.
TC07 | Impedir agendamento no passado. | 1. Inserir data/hora passada. 2. Clicar "Agendar". | Erro "não é possível agendar no passado".
TC08 | Rejeitar agendamento incompleto. | 1. Acessar app. 2. Deixar campos vazios. 3. Clicar "Agendar". | Erro indicando campos obrigatórios.
TC09 | Validar status no histórico. | Verificar histórico após iniciar e finalizar. | Status "iniciado" e "finalizado" no histórico.


<p><strong>Caso de Teste</strong></p>
<!-- notionvc: 257a003f-8eb9-4191-95cc-3ad14d7fd4f4 --><!--EndFragment-->
</body>
</html>

<!-- notionvc: 5aafb36e-5850-4367-8444-1bec7fb7bb08 --><!--EndFragment-->
</body>
</html>
<img width="1652" height="861" alt="image" src="https://github.com/user-attachments/assets/e213a97b-32fc-41b8-87d9-06d1ef83fd03" />


