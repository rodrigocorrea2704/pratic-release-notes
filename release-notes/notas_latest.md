📋 Notas de Alterações — Pratic RH / Pratic SIP
Últimos 15 dias (09/12/2026 a 24/12/2026)

Atualizado em: 24/12/2026 09:01

---

🗂️ APP PRATIC RH  - CLOUD

🔧 Melhoria | OS #20451 — Cadastrar ADMISSÃO - Campo Tipo da Jornada

⚠️ Em desenvolvimento...

🔧 Melhoria | OS #20443 — GERADOR CONTRATO - TOMADOR

⚠️ Em desenvolvimento...

🔧 Melhoria | OS #20430 — Relação de Decimo Terceiro Pelo Assistente de IA

⚠️ Em desenvolvimento...

🗂️ FOLHA DE PAGAMENTO - BANCO DE DADOS

🔧 Melhoria | OS #20466 — Férias com Empréstimo

⚠️ Em desenvolvimento...

🔧 Melhoria | OS #20460 — Cálculo Férias com IRRF 

⚠️ Em desenvolvimento...

🔧 Melhoria | OS #20453 — Cálculo da Folha / Horas Extras / Escala 5x2

⚠️ Em desenvolvimento...

🔧 Melhoria | OS #20452 — S-1210 - TAG 13º MULTIPLO VINCULO

⚠️ Em desenvolvimento...

🔧 Melhoria | OS #20454 — Importação Faltas (Porto)

⚠️ Em desenvolvimento...

🔧 Melhoria | OS #20446 — 2ª PARC 13º NEGATIVA

⚠️ Em desenvolvimento...

🔧 Melhoria | OS #20444 — Rescisão / Empréstimo / Desconto 1ª parcela

⚠️ Em desenvolvimento...

🔧 Melhoria | OS #20441 — S-1210 13º e FOLHA - ULTIMO DIA DO MES

⚠️ Em desenvolvimento...

🔧 Melhoria | OS #20439 — Erro para recepcionar evento S-3000

⚠️ Em desenvolvimento...

✅ Correção | OS #20438 — Apuração manual do IRRF s/ adiantamento 

Em Processamentos / Colaboradores / Calcular IRRF Adiantamento/PLR digitado: Estou tentando calcular o o IRRF, usando o Tipo = 1 e o

🔧 Melhoria | OS #20433 — TIPO DE JORNADA - COM DOIS DIGITOS (13 , 14 .... 19 )

⚠️ Em desenvolvimento...

🔧 Melhoria | OS #20429 — Geração do S-1200/S-1210 com FILIAIS / DATA implantação diferentes

Em Cadastro / Empresas / Filiais - aba: Parametros de Cálculo, [ 1 - colado-20261210-154000.png ] precisamos trocar as datas da implantação da FILIAL 003

🔧 Melhoria | OS #20426 — S-2205 gerando com a TAG - COTA 

⚠️ Em desenvolvimento...

🔧 Melhoria | OS #20406 — Novos Afastamentos PATERNIDADE - 2027

Em Cadastro / Colaboradores / Funcionários - campo situação / motivo de afastamentos, [ 1 - colado-20261204-153400.png ] adicionar os novos código abaixo:
Licença-paternidade - trocar o código 32 para 46 - as regras do cálculo vai ser igual o Q1 e no xml do S-2230 levar o código 46 se o afastamento for maior que 01/01/2027
Licença-paternidade - Afastamento temporário por motivo de licença-paternidade para o responsável parental sobreviventeou decorrente de adoção ou de guarda judicial de criança ou adolescente - as regras do cálculo ai ser igual o afastamento 20
Licença-paternidade- Antecipação e/ou prorrogação mediante atestado médico - as regras do cálculo vai ser igual Q2

🔧 Melhoria | OS #20382 — Novas Rubricas - Afastamento Paternidade

⚠️ Em desenvolvimento...

🔧 Melhoria | OS #20321 — ALTERAÇÕES ESCALA 5X2 - PEC Nº 141/2026

Funcs 0007 
Funcs 0011 (horista com DSR): precisa calcular o evento 2 (salário em 
Funcs 

✅ Correção | OS #20233 — Abrir Tela pela Pesquisa Rapida

Ao executar a tela para abrir pelo pesquisar não esta abrindo Enviar notificaçao para App (app cloud) [ 2 - colado-20261028-160110.png ]

🔧 Melhoria | OS #20163 — Controle Automático do Vencimento do Contrato/Prorrogação

Bel do União, solicitou que o sistema faça o controle automático do vencimento do contrato seguido de prorrogação.
Em Trabalhadores / Colaboradores / Contratos de Experiência: eu efetivei o funcionário errado (2021 / funcs: 41), [ 9 - colado-20261126-132127.png ] após efetivar o funcionário, o sistema alterou o vinculo para o código 10, nesse caso eu entrei no cadastro do funcionário, e voltei o vinculo para o código 60, [ 10 - colado-20261126-132318.png ] porém o campo de dias de contrato está bloqueado, precisamos liberar o campo dias dos contratos, [ 11 - colado-20261126-132402.png ] e incluir uma forma de fazer aparecer o funcionário em contrato de experiência novamente.
Em Contratos de experiência, quem já foi efetivado/prorrogado ganha o botão Desfazer efetivação / Desfazer prorrogação (informar o motivo). [ 12 - tela-desfazer-prorrogacao.jpg ]
Efetivação desfeita: o vínculo volta ao de antes e o colaborador volta para a lista. Prorrogação desfeita: os dias voltam ao anterior e dá para prorrogar de novo.
S-2206 já transmitido: marcar "Gerar o S-2206 de reversão" e transmitir o novo evento.
No cadastro, os dias de contrato liberam com vínculo 60/65/70/75; o vínculo fica bloqueado enquanto estiver efetivado (use o Desfazer).

🔧 Melhoria | OS #20133 — Menu Adicionado no Atalho / Não funciona

⚠️ Em desenvolvimento...
