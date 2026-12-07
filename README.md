# Portfólio — Gabriel Pupim Silva

Analista de Suporte Técnico / Implantação de Sistemas Jr — Agentes de IA e Automação
Batatais/SP · LinkedIn: https://www.linkedin.com/in/gabriel-pupim-silva/
Trabalho atual: 3D Infoshop, Batatais/SP, desde jan/2023.

## Sobre

Atendo cerca de 20 clientes por dia em suporte Help Desk N1 a N3 e participo, junto à equipe,
das implantações do 3D ERP e do 3D Chatbot — sistemas whitelabel da 3D Infoshop, desenvolvidos
por terceiros — para uma base de aproximadamente 100 clientes, sendo a
referência técnica da equipe no sistema. Desenvolvi os prompts de 2 agentes de IA para clientes
e participei da criação de 3 agentes internos.

## Projetos

### 1. Agentes de IA para clientes (2 agentes)

- O que eu fiz: desenvolvi os prompts dos 2 agentes.
- O que eles fazem: automação de atendimento e triagem no WhatsApp.

### 2. Agentes internos (3 agentes)

- O que eu fiz: criei junto com a equipe.

### 3. Fluxos de chatbot com webhooks → WhatsApp

- O que eu fiz: desenvolvo fluxos do simples ao complexo, com integrações via webhooks que
  buscam informações em outros sites/sistemas e enviam ao cliente que entrou em contato pelo WhatsApp.
- Plataforma do chatbot: 3D Chatbot (sistema whitelabel da 3D Infoshop, desenvolvido por terceiros). ERP: 3D ERP.
- Exemplo concreto — integração com o Asaas: o cliente digita o CPF no WhatsApp e o fluxo
  consulta as cobranças em aberto dele no Asaas. O fluxo pede o CPF, verifica se o CPF existe,
  busca os boletos em aberto (overdue e pending) via requisição HTTP à API do Asaas
  (`api.asaas.com/v3/payments`), filtra os boletos com scripts, monta a mensagem com as opções
  e devolve o boleto escolhido ao cliente no WhatsApp. Se não houver boletos, o fluxo informa
  e oferece encerrar ou transferir para atendimento; se o boleto for inválido, pede para digitar
  novamente. Prints do fluxo (sem dados de clientes):

  ![Fluxo Integração Asaas — início, CPF e consulta de boletos](images/fluxo-asaas-1.jpg)
  ![Fluxo Integração Asaas — boletos, scripts e montagem da mensagem](images/fluxo-asaas-2.jpg)
  ![Fluxo Integração Asaas — seleção e validação do boleto](images/fluxo-asaas-3.jpg)
  ![Fluxo Integração Asaas — retorno do boleto e encerramento](images/fluxo-asaas-4.jpg)

### 4. Meta Business — conexão à API Oficial do WhatsApp

- O que eu fiz: criação e configuração de portfólios empresariais no Meta Business para
  conectar os clientes à API Oficial do WhatsApp — a conexão que o chatbot oferece aos clientes.

## Contato

- LinkedIn: https://www.linkedin.com/in/gabriel-pupim-silva/
- E-mail: gabrielps1605@gmail.com
