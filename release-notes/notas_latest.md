📋 Notas de Alterações — Pratic RH / Pratic SIP
Últimos 15 dias (25/11/2026 a 10/12/2026)

Atualizado em: 10/12/2026 09:01

---

🗂️ APP PRATIC RH  - CLOUD

🔧 Melhoria | OS #20391 — Colocar Funcionários ATIVOS

⚠️ Em desenvolvimento...

✅ Correção | OS #20369 — Previsão de Férias

Funcionário 171 (filial 1), foi transferido dia 01/09/2026 para a filial 002, no código 238, quando ele foi transferido ele tinha 15 dias de férias do periodo 24/11/2024 a 25/11/2025, que foi gozado em 10/2026 na filial 002, [ 1 - colado-20261126-162728.png ] ou seja ele tirou 15 dias de férias ref. a esse periodo na filial 001 [ 2 - colado-20261126-162855.png ] e o restante dos 15 dias, na filial 002. E agora quando lista o relatório de previsão de férias, o sistema continua trazendo 15 dias desse período, sistema não está conseguindo olhar os históricos dessas férias. [ 3 - colado-20261126-163344.png ] [ 4 - colado-20261126-163422.png ]

🔧 Melhoria | OS #20371 — Habilitar Multiplos Empregadores na Listagem Completa

Habilitar quando parametrizado Multiplos Empregadores na Listagem de Folha Completa [ 1 - colado-20261126-165455.png ]

🔧 Melhoria | OS #20368 — Geração dos S-1200/S-1210 separados quando tem FILIAIS

⚠️ Em desenvolvimento...

🔧 Melhoria | OS #20355 — DIAS CONTRATO/EXPERIÊNCIA - ESTAGIARIO

Preciso dar manutenção nos campos dias de contrato e experiência no Contrato do Estagiário, no Desktop permiti [ 1 - colado-20261124-173824.png ]. Na Nuvem o campo precisa ser liberado (esta fechado apos concluir registro) [ 2 - colado-20261124-173910.png ].

🔧 Melhoria | OS #20345 — Inclusão de dúvidas na IA Pratic

Como vincular um evento na Tabela de Códigos Especiais ?
Como Cadastrar Calendário?
Como Cadastrar Tabelas de Impostos?
Como Cadastrar Beneficiário de Pensão Judicial?
Como Cadastrar Dependentes?
Como Cadastrar a Classificação da Causa da Rescisão para o e-Social?

🔧 Melhoria | OS #20341 — Duvidas IA

Como alterar o quadro de horário para 5x2?
Como Importar o Consignado?
Como cadastrar uma empresa para usar Tomador de Serviço?

🔧 Melhoria | OS #20332 — Descrição: Quadro Horario Específico

Acrescentar no nome Quandro Horario (Específico), tanto no atalho como ao abrir a tela. [ 1 - colado-20261118-164229.png ]

🔧 Melhoria | OS #20255 — Calculo de IR Adiantamento e PLR

Adicionar a rotina de apuração de adiantamento/plr na nuvem ... [ 1 - colado-20261030-155712.png ]
O Dashboard do calculo de folha não ta ataulizando o holerite e a conferencia da folha quando mexenos no digitado e nas férias [ 2 - colado-20261105-100646.png ]
na tela de contrato de trabalho padrão, o contrato de trabalho tem que passar o campo novo CONISG = false

🔧 Melhoria | OS #19800 — APP RH NUVEM - IMPLEMENTACAO DO ASSISTENTE DE IA

Consultar Admissão de colaborador demitido
Consultar Colaboradores que recebem por pix
Quais Colaboradores tem multiplo Vinculo?
Existem nessa empresa Colaborador Intermitente?
Sócios - Cadastros e Ficha de Registro + Dependentes - Cadastro e Pensão Judicial + Aniversários
não ta respondendo perguntas sobre sócios
Autônomos - Cadastro + Aniversários
Conferência de Imposto - Sistema vs ESocial ->
Tem Acesso as mesmos dados que a tela apresenta
Rpa de Autônomos ->
Tem Acesso as masmas informações que a pesquisa e visualização do RPA tem
Sindicatos - dados - parametros de calculo
Situação: ativo/inativo (se o evento está disponível para uso)
Por empresa: conseguir ver os dados
Por evento: conseguir ver os dados

🗂️ FOLHA DE PAGAMENTO - BANCO DE DADOS

🔧 Melhoria | OS #20401 — S-1200 13º SALARIO

⚠️ Em desenvolvimento...

🔧 Melhoria | OS #20396 — S-1210 FUNC AFASTADO C/ DECIMO

⚠️ Em desenvolvimento...

🔧 Melhoria | OS #20393 — FERIAS BI PARTIDA - CONSIGNADO RENEGOCIADO

⚠️ Em desenvolvimento...

🔧 Melhoria | OS #20387 — ERRO CALCULO FOLHA - GUMERCINDO

⚠️ Em desenvolvimento...

🔧 Melhoria | OS #20383 — Admissão de Transferência 

⚠️ Em desenvolvimento...

🔧 Melhoria | OS #20381 — TPJORNADA - erro envio S-2200 E S-2206

⚠️ Em desenvolvimento...

🔧 Melhoria | OS #20359 — Alteração Layout ESOCIAL - Escala 5x2

Incluir no campo: Tipo de Jornada, as novas opções conforme abaixo: (Layout: [ 4 - Layout ] )

🔧 Melhoria | OS #20352 — RELATORIO DE BASES - EM EXCEL

Fazer o Gerador em Excel Nuvem - [ 2 - colado-20261124-152117.png ]

🔧 Melhoria | OS #20344 — Alterações LAYOUT - ESOCIAL

Na geração o S-1010 (ID = 33589 ) agora tem um tag <observacao> obrigatória somente para evento com tpRubr = 4, pensei ao invés de criar esse campo, mandar o nome da rubrica nesse campo automático, porque são poucos eventos usando esse tipo 4, caso não concordar, então criar o campo Observação em Cadastro / Tabelas / Eventos - [ 1 - colado-20261123-144204.png ]
Na geração o S-1000 (ID = 33588 ) agora a tag <indOptRegEletron> não pode preencher se iniValid for igual ou posterior a [2026-02]. [ 2 - colado-20261123-144726.png ] - T:\Layout\E-social\Layout_v. S-1.3\Layout_v.S-1.3 - nota 07.2026

🔧 Melhoria | OS #20163 — Controle Automático do Vencimento do Contrato/Prorrogação

Bel do União, solicitou que o sistema faça o controle automático do vencimento do contrato seguido de prorrogação.
Em Trabalhadores / Colaboradores / Contratos de Experiência: eu efetivei o funcionário errado (2021 / funcs: 41), [ 9 - colado-20261126-132127.png ] após efetivar o funcionário, o sistema alterou o vinculo para o código 10, nesse caso eu entrei no cadastro do funcionário, e voltei o vinculo para o código 60, [ 10 - colado-20261126-132318.png ] porém o campo de dias de contrato está bloqueado, precisamos liberar o campo dias dos contratos, [ 11 - colado-20261126-132402.png ] e incluir uma forma de fazer aparecer o funcionário em contrato de experiência novamente.
Em Contratos de experiência, quem já foi efetivado/prorrogado ganha o botão Desfazer efetivação / Desfazer prorrogação (informar o motivo). [ 12 - tela-desfazer-prorrogacao.jpg ]
Efetivação desfeita: o vínculo volta ao de antes e o colaborador volta para a lista. Prorrogação desfeita: os dias voltam ao anterior e dá para prorrogar de novo.
S-2206 já transmitido: marcar "Gerar o S-2206 de reversão" e transmitir o novo evento.
No cadastro, os dias de contrato liberam com vínculo 60/65/70/75; o vínculo fica bloqueado enquanto estiver efetivado (use o Desfazer).

🔧 Melhoria | OS #19847 — SOLICITAÇÃO / BANCO ELETRÔNICO / FUNCS EM LOTE

⚠️ Em desenvolvimento...

🔧 Melhoria | OS #14952 — SOLICITAÇÃO - APP HOLERITE / FÉRIAS

Relatórios / Férias / Aviso de Férias / Aviso Prévio de Férias (Pagto Digital) - essa opção não existe cálculo, então precisamos ver uma forma para o cliente enviar a notificação
Precisamos também incluir no APP, o "Recibo de Férias Modelo 2 - por Periodo", o relatório fica em: Relatórios / Férias / Recibo de Férias / Recibo de Férias - Por Periodo - acrescentar essa
