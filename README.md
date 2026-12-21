# Controle de Viagens — Código-fonte

Este é o código-fonte legível do app "Controle de Viagens" (L. L. Campos Transportes).
O arquivo que roda de verdade no GitHub Pages (`index.html`) é gerado **a partir destes
arquivos**, empacotado (minificado) num único `.html`. Este README explica como tudo
se encaixa, o que o app já faz hoje, e como retomar o desenvolvimento numa conversa nova
com o Claude caso esta aqui não possa mais continuar.

**Versão atual:** v2026.12.04-558

> **Nota:** o código-fonte (`app-sheets-source.tsx`) foi reconstruído na v457 a partir da v431 + todas as mudanças feitas depois, e conferido contra o `index.html` da v457. A seção "Mudanças desde a v431" abaixo é o histórico dessas mudanças.

## Arquivos deste pacote

| Arquivo                  | O que é                                                             |
|---------------------------|----------------------------------------------------------------------|
| `entry-sheets.jsx`         | Ponto de entrada. Só monta o app React na página.                   |
| `app-sheets-source.jsx`    | **O código de verdade.** Todos os componentes, telas, cálculos e a integração com o Google Sheets estão neste único arquivo. |
| `README.md`                | Este arquivo.                                                       |
| `index.html`                | O arquivo final, já empacotado, pronto pra subir no GitHub Pages.  |
| `codigo-fonte-controle-viagens-vX.tsx` | Cópia extra do `app-sheets-source` com o número da versão no nome — só enviada a cada marco de 10 alterações, como registro histórico de cada versão. |

Não existe CSS separado — todo o estilo visual está embutido dentro do próprio
`app-sheets-source.jsx`, usando o estilo nativo do React (`style={{...}}`).

## Como retomar isso numa conversa nova com o Claude

Se por qualquer motivo esta conversa não puder continuar, abra uma conversa nova e
mande pro Claude os três arquivos deste pacote (`app-sheets-source.jsx`,
`entry-sheets.jsx`, `README.md`) junto com uma mensagem tipo: *"Esse é um app de
controle de viagens de transportadora que já está em produção. Aqui está o
código-fonte atual — preciso que você continue evoluindo a partir daqui, sem
recomeçar do zero."* O Claude deve ler o código, entender a estrutura (ela é
bem repetitiva — cada "módulo" novo, tipo Seguro ou Troca de Óleo, segue o mesmo
padrão dos outros) e seguir adicionando ou ajustando funcionalidades.

## O que o app faz hoje (visão geral por aba)

- **🚚 Viagens** — cadastro de caminhões, lançamento de viagens (origem/destino, km,
  contrato, adiantamento/saldo a receber, abastecimentos e gastos extras por viagem),
  cálculo de comissão do motorista (13% sobre valor de comissão menos pedágio, com
  opção de comissão prefixada pra rotas curtas, e desconto de "carregamento" quando
  teve troca de motorista no meio da viagem), gestão de vales/reembolsos, fechamento
  de saldo por motorista (com histórico e ferramenta de correção manual caso algo
  entre errado num fechamento), relatório mensal por caminhão (receita, comissão,
  abastecimento, despesas, líquido).
- **🧾 Boletos** — lançamento de boletos avulsos ou vinculados a nota fiscal (com
  ferramenta de dividir o valor total da nota em parcelas iguais, revisão antes de
  salvar, e trava pra não deixar a soma passar do valor da nota), relatório com
  filtro de período, empresa e status (pendente/vencido/pago).
- **⛽ Abastecimentos** — relatório agrupado por posto, com litragem separada por
  Diesel e Arla, valor por litro calculado automaticamente, e ferramenta de colar e
  somar créditos copiados de extrato/PDF.
- **🛢️ Troca de Óleo** — alerta automático quando um caminhão passa de 25.000km desde
  a última troca (calculado a partir do km das viagens), com opção de marcar
  caminhões cuja manutenção é feita pela fábrica (fica de fora do alerta). Tem também
  uma seção separada de "Outros Serviços" (pneu, freio, suspensão etc.) que não entra
  na conta da troca de óleo.
- **🛣️ Sem Parar** — lançamento de pedágio por vencimento (pedágio − crédito, mais um
  espaço pra "outras arrecadações" que não são por placa), com botão de confirmar que
  gera um boleto e lança a despesa no relatório mensal automaticamente.
- **🛡️ Seguro** — lançamento combinado de cavalo + carreta (valores separados, mas
  contam juntos na placa do cavalo no relatório mensal), com vencimento fixo todo
  dia 15 (antecipado pra sexta-feira anterior se cair em fim de semana), e confirmação
  manual que gera o boleto e a despesa.

### Novidades recentes (v183 → v219)

- **Serviços do caminhão, unificados**: além da Troca de Óleo, agora dá pra
  marcar um gasto extra de viagem como **"serviço importante"** — ele passa a
  aparecer junto com as trocas de óleo em "Outros Serviços Importantes". Tanto
  ali quanto direto no lançamento de "Outros Serviços" e na Troca de Óleo, dá
  pra: registrar **vários itens (descrição + valor)** no mesmo lançamento —
  serviços e peças separados —, marcar a **empresa** que fez o serviço (ex:
  Força Diesel) e, se quiser, **gerar um boleto pendente** direto dali
  (vencimento digitado na hora, sem puxar data automática).
- **Novo campo "Onde foi feito"** em Gastos Extras: texto livre, sempre
  visível, só pra anotar em qual estabelecimento algo foi comprado/pago à
  vista (ex: "Movesa Motores") — não entra em nenhum relatório financeiro
  nem gera boleto, é só uma notinha de referência pra achar nota fiscal depois.
- **Novo relatório "Serviços por empresa"** (menu Relatórios): mostra tudo
  que já foi feito numa empresa específica (ou todas) — Data, Placa, KM,
  Serviço, Valor — puxando de Outros Serviços Importantes e das trocas de
  óleo que tiverem empresa marcada. Total em destaque no rodapé.
- **Novo relatório "Consumo (km/L)"** (menu Relatórios): calcula km rodado
  ÷ litros abastecidos entre um posto e o seguinte, por caminhão, sempre na
  ordem da **data do abastecimento** (não da ordem de lançamento). Quando um
  abastecimento não tem km lançado, a litragem dele soma no próximo que
  tiver km, em vez de sumir da conta. Mostra a média por caminhão, e cada
  posto da lista é clicável — leva direto pra viagem daquele abastecimento,
  pra conferir/corrigir o km.
- **Troca de óleo ganhou**: campo Valor (pré-fixado em R$80, editável),
  campo Empresa (pré-selecionado "Força Diesel"), gerar boleto, e uma lista
  de **Peças usadas** (descrição + valor, quantas quiser).
- **PDF de relatórios corrigido**: os relatórios mais novos (Gastos extras,
  Consumo, Serviços por empresa) não tinham a versão específica pra
  impressão — o PDF saía em branco. Corrigido, e também corrigido pra abrir
  um relatório sempre fechar os outros que estivessem abertos (antes, dois
  relatórios abertos ao mesmo tempo saíam misturados no mesmo PDF).
- **Boletos**: o resumo de desconto/juros agora também mostra as baixas já
  pagas, batendo com o "Saldo restante" (antes podiam aparecer dois valores
  diferentes pro mesmo boleto).
- **Lançamento de viagem**: campos de Adiantamento e Saldo a receber em
  negrito, ficando verdes quando a respectiva data de recebimento é
  preenchida — mais fácil de bater o olho e ver o que já foi recebido.
- **Celular**: menus de navegação e tabelas que ficavam cortados/desalinhados
  numa tela estreita foram corrigidos.



- **Boletos — lógica de quitação e baixas parciais revista**: um boleto só
  conta como realmente quitado quando tem "Data de pagamento (quitação
  total)" preenchida **e** não sobra saldo depois das baixas. Se tiver
  "Novo vencimento" preenchido e ainda sobrar saldo, o boleto continua
  contando como pendente/vencido (mesmo com a data de pagamento
  preenchida) — evita contar como pago um valor que na verdade só teve
  uma baixa parcial. Um aviso ⚠️ aparece nesses casos, tanto na lista
  quanto no formulário de edição.
- **Cada baixa entra na sua própria data**: nos cartões "Pago" (tela de
  Boletos, relatório de Boletos e Dashboard Geral), cada baixa parcial
  conta como paga no mês em que ela foi feita, e o valor de fechamento
  conta no mês da quitação total — em vez de tudo cair de uma vez só no
  mês do fechamento. Isso vale pros totais, pra lista, pro PDF e pro CSV,
  todos com o mesmo critério.
- **Baixas parciais**: agora têm campo de **conta bancária** própria (além
  de data, valor e observação) — útil pra registrar de qual conta saiu
  cada baixa quando o pagamento foi dividido entre bancos diferentes.
- **Boleto com valor coberto só por baixas**: mostra "✓ Quitado com as
  baixas" em vez de "restam R$ 0,00", que soava como se ainda faltasse
  pagar.
- **Botão "Limpar"** ao lado dos campos de data de pagamento e novo
  vencimento (no iPad/Safari, às vezes não dá pra apagar a data só pelo
  seletor nativo).
- **Dashboard Geral redesenhado**: o "Detalhamento" virou um cartão único,
  centralizado, com as linhas clicáveis — cada uma (Receita bruta,
  Comissões, Gastos extras, Boletos pagos, Taxa de viagem) abre, ao
  clicar, a lista detalhada correspondente logo abaixo (viagens,
  comissões por viagem, gastos extras com placa do caminhão, boletos
  considerados, ou taxas de viagem por caminhão). As listas de Receita
  bruta e Comissões têm um seletor "Ordenar por: Data / Motorista"; a de
  Boletos tem "Ordenar por: Data / Empresa". Itens com valor zerado não
  aparecem na lista de Gastos extras (mas continuam entrando na soma).
- **Gerenciar empresas**: agora tem um campo "+ Adicionar" pra cadastrar
  empresa nova sem precisar lançar um boleto primeiro (útil, por exemplo,
  antes de migrar um lançamento de uma empresa pra outra).
- **Taxa de viagem (rateio)**: a descrição lançada em "Despesas do
  veículo" ficou padronizada — sempre "Taxa de viagem (rateio: R$X
  dividido entre os N caminhões)", em vez de listar nome por nome de cada
  lançamento do cofrinho daquele mês.
- **Editar despesa do veículo** (dentro do Relatório de líquido mensal):
  o formulário de edição agora abre no lugar exato do item que você tocou
  "editar", em vez de sempre pular pro topo do relatório. Lançar uma
  despesa nova continua abrindo no topo.
- **Novo relatório "Consumo (km/L)"** (menu Relatórios): calcula km
  rodado ÷ litros abastecidos entre um posto e o seguinte, por caminhão,
  sempre na ordem da **data do abastecimento** (nunca pela ordem de
  lançamento no sistema — motorista às vezes manda o comprovante depois,
  com data retroativa). Quando um abastecimento não tem km lançado, ele
  não vira um "ponto" de cálculo, mas a litragem dele continua sendo
  somada no próximo abastecimento que tiver km, pra não sumir litro
  nenhum da conta (aparece uma notinha "+ litros de N sem km" nesses
  casos). Mostra a média geral por caminhão, filtro por período e por
  placa, e avisa em vermelho quando o km rodado ficar zerado ou negativo
  (sinal de km lançado errado). O mesmo critério (ordenar por data, somar
  litros de abastecimentos sem km) também foi aplicado no perfil de
  consumo que já existia na tela de Abastecimentos.
- **Celular — menu de navegação**: o menuzinho que abre ao tocar em
  "Dashboard" (Viagens/Geral) e em "Relatórios" ficava cortado/escondido
  no celular, porque a faixa de navegação horizontal tem rolagem lateral
  que cortava qualquer coisa posicionada `absolute`. Corrigido pra esses
  menus abrirem fixos, colados embaixo da faixa, ocupando a largura da
  tela.
- **Celular — tabelas desalinhadas**: o CSS que fazia as tabelas rolarem
  de lado no celular estava, sem querer, transformando cada linha numa
  "tabela" independente — por isso as colunas de uma linha não ficavam
  alinhadas com as da linha de baixo. Corrigido: agora é o quadrado que
  envolve a tabela que rola de lado, e a tabela em si mantém a estrutura
  normal (colunas alinhadas em todas as linhas).


- **Dashboard Geral (novo!)**: Receita bruta − comissões − gastos extras
  (Despesas Estrada) − boletos pagos (das categorias escolhidas) − taxa de
  viagem = Rendimento líquido geral. Cartões visuais no topo (igual o
  Dashboard de Viagens) + detalhamento linha por linha + tabela de "boletos
  considerados" (com categoria e vencimento, pra bater o olho e achar
  qualquer diferença). Em Configurações → Geral, um checklist escolhe quais
  categorias de empresa entram no cálculo. Só conta boleto com data de
  pagamento preenchida dentro do período (dinheiro que já saiu de verdade).
- **Barra lateral**: "Dashboard" virou um menu com duas opções — 🚚 Viagens
  (o de sempre) e 🌐 Geral (novo) — igual já tínhamos feito com Relatórios.
- **Alerta de boleto vencido**: novo alerta no sino 🔔, clicável — leva
  direto pro boleto específico pra editar, não só pra tela geral. Em
  Configurações → Geral, um checklist de empresas escolhe quais entram
  nesse alerta (útil pra ignorar uma que você paga direto, fora do sistema).
- **Correção crítica: cartão "Comissão" da tela de Viagens** estava
  ignorando o filtro de período e sempre somava a comissão de TODAS as
  viagens já lançadas, mesmo com "Este mês" selecionado. Corrigido pra
  respeitar o período/placa escolhidos, igual ao resto da tela.
- **Formulário de boleto reorganizado**: "Data de vencimento" e "Data de
  pagamento (baixa)" lado a lado; "Novo vencimento" logo abaixo.
- **Novo vencimento (renegociação de boleto)**: campo opcional que, se
  preenchido, passa a valer pra status/período/relatórios, mantendo a data
  original só como referência.
- **PDF do Relatório de Boletos**: cabeçalho não lista mais o nome de cada
  empresa selecionada (só a contagem), evitando poluir o topo do PDF.
- **Tela de Editar Viagem redesenhada**: layout de duas colunas, painel bem
  mais largo, ícones em cada seção, textos longos entre parênteses viraram
  um ⓘ, resumo (Total a receber, Comissão, Abastecimentos, Total de
  despesas) centralizado no rodapé, junto com "Salvar viagem".
- **Setor nos gastos extras**: campo opcional pra marcar tipos específicos
  (ex: "Borracharia Miradouro"), com filtro e total por setor no relatório.
- **Carreta vinculada ao cavalo**, **trocar tipo cavalo/carreta em
  Configurações**, **senha extra do sistema**, **categorias de empresa
  editáveis**, **menu "Relatórios" consolidado**, **relatório de Gastos
  Extras por caminhão**, **leitor de código de barras com câmera ou leitor
  USB/sem fio + linha digitável + dígito verificador**, **alertas
  clicáveis**, entre outras melhorias das últimas versões.

- **Tela de Editar Viagem redesenhada**: layout de duas colunas (esquerda:
  Viagem + Financeiro; direita: Abastecimentos + Gastos extras), painel bem
  mais largo (até 1100px), ícones em cada seção, textos longos entre
  parênteses viraram um ⓘ (clicável/hover) em vez de quebrar o layout,
  botão "+ adicionar abastecimento" em verde, "Salvar viagem" bem mais
  largo. Um resumo (Total a receber, Comissão, Abastecimentos, Total de
  despesas) fica fixo embaixo, logo abaixo do botão Salvar, centralizado —
  sempre visível não importa o quanto role em qualquer coluna.
- **Títulos de campo em azul**: em todo o sistema (não só Viagens), os
  rótulos dos campos (tipo "Data", "Placa", "Valor") usam o azul
  predominante do sistema (#2451A6) em vez de cinza.
- **Novo vencimento (renegociação de boleto)**: ao editar um boleto, um
  campo opcional "Novo vencimento" — se preenchido, passa a valer pra
  status (vencido/pendente), filtro de período e relatórios, mantendo a
  data original só como referência histórica. Útil quando dá baixa parcial
  e renegocia o saldo restante.
- **Trocar tipo cavalo/carreta em Configurações**: um botão "🔁 Marcar como
  carreta/cavalo" em cada card, pra corrigir um cadastro errado sem
  precisar ir em outra tela.
- **Carreta vinculada ao cavalo**: em Configurações → Caminhões, cada cavalo
  pode ter uma carreta padrão vinculada — ao lançar Seguro, a carreta já
  vem preenchida sozinha ao escolher o cavalo.
- **Setor nos gastos extras**: além da Categoria (que continua sempre
  "Despesas Estrada" por padrão), um campo novo opcional "Setor" pra
  marcar tipos específicos (ex: "Borracharia Miradouro", "Lavador") — o
  relatório de Gastos Extras ganhou um filtro por Setor com o total de
  cada um somando todos os caminhões juntos.
- **Senha extra do sistema**: em Configurações → Geral, uma senha própria
  do app (além do login do Google) que pede sempre que o app abre.
- **Categorias de empresa editáveis**: renomear (em cascata), remover e
  criar categorias novas em Boletos → gerenciar empresas; empresas sem
  cadastro (só texto num boleto) aparecem numa seção própria pra
  categorizar na hora.
- **Menu "Relatórios" consolidado**: Relatório mensal, Recebimento e Gastos
  extras viraram um único item na barra lateral com um menu que abre pra
  baixo.
- **Relatório novo: Gastos extras por caminhão**: pedágio pago na hora,
  comida, conserto de estrada, taxa de viagem (rateio) — tudo que nunca
  vira boleto, com período flexível e PDF.
- **Leitor de código de barras**: escolha entre câmera OU leitor USB/sem
  fio (que funciona como teclado) antes de abrir a câmera; bipe sonoro ao
  ler com sucesso; confere o dígito verificador do banco antes de aceitar;
  gera a linha digitável (não só o código de barras cru); opção de digitar
  a linha manualmente quando a câmera não conseguir ler.
- **Dashboard — clicar num caminhão abre o Relatório mensal detalhado**,
  com período flexível (Hoje, Semana, Mês, Tudo, intervalo escolhido) em
  vez de só mês fechado, e uma tabela de comissão gerada por motorista no
  período.
- **Alertas clicáveis**: 🛢️ troca de óleo e os itens dentro do 🔔 outros
  alertas levam direto pro lançamento ou tela certa.

- **Carreta vinculada ao cavalo**: em Configurações → Caminhões, cada cavalo
  pode ter uma carreta padrão vinculada. Ao lançar um Seguro, escolhendo o
  cavalo, a carreta já vem preenchida sozinha (dá pra trocar manualmente se
  precisar). Útil pra quem sempre roda com o mesmo par.
- **Senha extra do sistema**: em Configurações → Geral, dá pra ativar uma
  senha própria do app (além do login do Google) — pede toda vez que o app
  abre, útil se o computador/iPad já fica logado sozinho no Google. É uma
  trava do navegador (não é segurança de banco), mas evita alguém abrir o
  sistema direto num aparelho já conectado.
- **Categorias de empresa editáveis**: em Boletos → gerenciar empresas, uma
  seção nova deixa renomear categorias existentes (atualiza em cascata todas
  as empresas que já estavam nela), remover, e criar categorias novas. Uma
  seção separada mostra empresas que só existem como texto solto num boleto
  (sem cadastro) pra você dar uma categoria — vira cadastro na hora.
- **Menu "Relatórios" consolidado**: Relatório mensal, Recebimento e Gastos
  extras viraram um único item na barra lateral, com um menu que abre pra
  baixo, em vez de três botões separados.
- **Relatório novo: Gastos extras por caminhão**: pedágio pago na hora,
  comida, conserto de estrada, taxa de viagem (rateio) — tudo que nunca vira
  boleto, agora dá pra ver separado por caminhão, com período flexível e
  PDF. Gasto extra ganhou um campo de categoria (com sugestões), já vindo
  marcado "Despesas Estrada" por padrão — e tem um botão pra aplicar essa
  categoria de uma vez em todos os gastos antigos que ainda não tinham.
- **Dashboard renomeado nos cartões**: "Receita" e "Rendimento" viraram
  "Receita bruta" e "Rendimento líquido", pra ficar mais claro — prepara o
  terreno pra um futuro "Dashboard Geral" (separado desse, que vai juntar
  boletos categorizados e despesas pessoais/de casa).
- **Leitor de código de barras com câmera OU leitor USB/sem fio**: agora
  pergunta primeiro como você vai ler (câmera, ou leitor USB/digitar) —
  quem tem leitor físico (que funciona como teclado) não precisa mais
  esperar a câmera carregar, só clica em "digitar" e escaneia direto.
- **Correção crítica: código de barras com dígito verificador**: a FEBRABAN
  mudou a fórmula da data de vencimento em fev/2025; corrigido pra nova
  regra. O app confere o dígito verificador (mesmo cálculo dos bancos) antes
  de aceitar uma leitura, e gera a linha digitável (formato que os apps de
  banco esperam pra colar e pagar), não só o código de barras cru.
- **Alertas clicáveis**: 🛢️ troca de óleo e os itens dentro do 🔔 outros
  alertas (comissão/frete sem valor, documento, IPVA, licenciamento) agora
  são clicáveis, levando direto pro lançamento ou tela certa.
- **PDF do card de Comissão por motorista**: com toda a lista de viagens e
  vales de cada motorista, sem logo — igual aparece na tela.
- **Correção crítica: correção de ano digitado brigava com a digitação**: a
  correção automática de ano (completa "26" pra "2026") rodava a cada tecla
  e bagunçava o valor. Agora só corrige quando a pessoa termina de mexer no
  campo.

- **Correção crítica: correção de ano digitado brigando com a digitação**: a
  correção automática de ano (que completa "26" pra "2026") rodava a cada
  tecla digitada, e isso bagunçava o valor enquanto a pessoa ainda estava no
  meio de digitar (podia virar um ano errado tipo 2006 em vez de 2026).
  Corrigido: agora só corrige quando a pessoa termina de mexer no campo
  (sai dele), sem interferir na digitação.
- **Alertas clicáveis**: tanto o 🛢️ de troca de óleo quanto os itens dentro do
  🔔 de outros alertas (comissão/frete sem valor, documento, IPVA,
  licenciamento) agora são botões — clicar leva direto pra tela ou pro
  lançamento certo, sem precisar procurar.
- **Leitor de código de barras com lanterna e bipe**: um botão de lanterna
  aparece quando o aparelho permite controlar isso pelo navegador (funciona
  em Android; no iPhone/iPad a Apple não libera esse controle, é uma
  limitação da plataforma, não do app). Também toca um bipe curto e tenta
  vibrar (vibração só funciona em Android) assim que o código é lido com
  sucesso, pra ficar claro que capturou mesmo sem olhar pra tela.
- **PDF do card de Comissão por motorista**: agora tem um "Baixar PDF" nesse
  painel, sem logo (só o conteúdo), mostrando pra cada motorista: totais
  (gerado, reembolsos, pago em vales, saldo), a lista completa de viagens, e
  a lista de vales/reembolsos — igual aparece na tela.
- **Comissão gerada por motorista no Dashboard**: uma tabela nova, só de
  visualização, mostrando quanto cada motorista gerou de comissão no período
  escolhido — sem misturar com pendente/pago/vale, é só o valor bruto
  gerado, sem mexer em nada da tela de Comissão.
- **Relatório mensal — seletor de placa e quebra de página**: um dropdown de
  placa direto no cabeçalho do relatório (sem precisar fechar/reabrir), e no
  modo detalhado cada caminhão agora começa numa página nova (com o
  cabeçalho repetido em cada uma), mesmo que a placa anterior só tenha
  ocupado meia folha.
- **Dashboard — clicar num caminhão abre o Relatório mensal detalhado**: com
  uma seta "← Voltar" pra retornar ao Dashboard, e período flexível (Hoje,
  Esta semana, Este mês, Tudo, ou intervalo escolhido) em vez de só mês
  fechado.
- **Foto do caminhão com compressão progressiva**: se a primeira compressão
  ainda ficar grande demais pra uma célula da planilha, tenta de novo com
  menos qualidade/tamanho automaticamente.
- **Correção do dígito verificador e nova fórmula de vencimento no código de
  barras**: a FEBRABAN mudou a fórmula da data em fev/2025; corrigido pra
  nova regra. O app também confere o dígito verificador do banco antes de
  aceitar uma leitura, e gera a linha digitável (não só o código de barras
  cru) — que é o formato que os apps de banco esperam pra colar e pagar.
  Tem também opção de digitar a linha manualmente quando a câmera não
  conseguir ler.

- **Correção do dígito verificador na leitura do código de barras**: a
  FEBRABAN mudou a fórmula da data de vencimento em fevereiro de 2025 (a
  data-base antiga estourou o limite); corrigido pra nova regra. Além disso,
  o app agora confere o "dígito verificador" (o mesmo cálculo que os bancos
  fazem) antes de aceitar uma leitura da câmera, evitando salvar um código
  que o banco recusaria depois.
- **Linha digitável, não só código de barras**: ao escanear um boleto, o app
  gera e guarda a linha digitável (os 47 números com pontinhos, formato que
  os apps de banco esperam pra "colar e pagar"), além do código de barras
  cru. Tem também uma opção de **digitar a linha manualmente** quando a
  câmera não conseguir ler (comum em boleto com dobra, papel curvado, ou
  código de barras pequeno na tela).
- **Dashboard — clicar num caminhão abre o Relatório mensal detalhado**: em
  vez de ir pra Viagens, agora abre direto o relatório daquela placa, com uma
  seta "← Voltar" no topo pra retornar ao Dashboard, e um link "ver todos os
  caminhões" pra trocar sem fechar tudo.
- **Dashboard com período flexível**: antes só dava pra escolher um mês
  fechado; agora tem o mesmo dropdown de período das outras telas (Hoje,
  Esta semana, Este mês, Tudo, ou um intervalo escolhido).
- **Foto do caminhão com compressão progressiva**: se a primeira compressão
  ainda ficar grande demais pra uma célula da planilha (o que dependia muito
  do quanto de detalhe a foto tinha), o app agora tenta de novo com menos
  qualidade/tamanho, em vez de travar salvando sempre a mesma foto grande
  demais.
- **Upload de documento pro Google Drive**: fotos/PDFs de documento anual
  (CRLV) agora sobem pro Google Drive da própria pessoa (numa pasta que o
  app cria sozinho) em vez de tentar caber na célula da planilha — sem
  limite de tamanho. Precisa de uma permissão adicional (`drive.file`) da
  conta Google, só de arquivos criados pelo próprio app.
- **IPVA (cavalo) separado de Taxa de licenciamento (carreta)**: cada um com
  seu próprio texto e alerta, já que carreta não paga IPVA de verdade.
- **Placa editável**: em Configurações → Caminhões/Carretas, dá pra corrigir
  a placa direto ali, sem afetar nenhum dado já lançado (o sistema liga tudo
  por um ID interno, não pela placa).
- **Campos de CRLV/documentação nas Carretas também**: RENAVAM, chassi,
  **CRV**, ano fabricação/modelo, cor, categoria, município, UF — numa seção
  própria (sem foto do veículo, já que carreta não precisa).
- **Correção automática de ano digitado errado**: em todos os campos de
  data do sistema, se a pessoa digitar só os 2 últimos dígitos do ano (ex:
  "26" em vez de "2026"), o sistema completa sozinho pro ano certo.
- **Relatório de Recebimento — período padrão corrigido**: antes vinha só
  com "hoje"; agora vem do início do mês até hoje, evitando que um
  recebimento de outro dia pareça estar "faltando" no relatório.
- **Sino de alertas dividido em dois**: 🛢️ troca de óleo tem indicador
  próprio, separado do 🔔 resto dos alertas (documentos, IPVA/licenciamento,
  comissão e frete sem valor).

- **Correção do leitor de código de barras**: o leitor de câmera precisava de
  uma segunda biblioteca (`@zxing/browser`, separada da `@zxing/library`) que
  não estava sendo carregada — corrigido, agora o leitor funciona de verdade.
- **Correção automática de ano digitado errado**: em todos os 34 campos de
  data do sistema, se a pessoa digitar só os 2 últimos dígitos do ano (ex:
  "26" em vez de "2026") e isso acabar salvando como "0026", o sistema já
  corrige sozinho pro ano certo (20XX) assim que o campo muda.
- **Relatório de Recebimento — período padrão corrigido**: antes vinha com
  "De" e "Até" iguais a hoje, então um saldo/adiantamento recebido em outro
  dia não aparecia até a pessoa alargar o filtro manualmente. Agora o padrão
  é do início do mês até hoje.
- **Dashboard — "maior rendimento" em vez de "maior faturamento"**: o cartão
  de destaque agora ranqueia pelo líquido (receita menos comissão,
  carregamento, abastecimento, gastos e despesas do veículo), não pelo
  faturamento bruto — e mostra a foto do caminhão bem grande.
- **Upload do documento anual pro Google Drive**: em vez de guardar a
  foto/PDF direto na célula da planilha (que tem limite de tamanho), agora
  sobe pro Google Drive da própria pessoa (numa pasta criada automaticamente
  pelo app) e guarda só o link — sem limite de tamanho pra anexar. Precisa de
  uma permissão adicional (`drive.file`, só arquivos criados pelo próprio
  app) da conta Google.
- **Placa editável**: em Configurações → Caminhões/Carretas, a placa agora
  pode ser corrigida direto ali (útil pra digitação errada). Como o sistema
  usa um ID interno pra ligar os dados, mudar a placa não afeta nada mais.
- **Taxa de licenciamento (carreta) separada de IPVA (cavalo)**: como carreta
  não paga IPVA, o texto e o alerta ficaram certos — "taxa de licenciamento"
  pra carreta, "IPVA" pra cavalo — cada um com seu próprio aviso no sino.
- **Sino de alertas dividido em dois**: 🛢️ troca de óleo tem seu próprio
  indicador, separado do 🔔 resto dos alertas (documentos, IPVA/licenciamento,
  comissão e frete sem valor) — pra não ficar escondido entre os avisos
  administrativos.
- **Leitor de código de barras também em "+ Lançar boleto"**: antes só
  funcionava editando um boleto já existente; agora cada boleto dentro da
  tela de "novo lançamento" (que divide nota em parcelas) também tem seu
  próprio botão de leitor.

- **IPVA marcado por ano** (separado do documento): em Configurações →
  Caminhões/Carretas, um botão "Marcar pago"/"Desmarcar" pra registrar se o
  IPVA do ano atual já foi pago — separado de ter o documento (CRLV) anexado,
  já que às vezes o IPVA já saiu mas o CRLV do ano ainda não chegou. Vira um
  alerta próprio no sino, distinto do alerta de documento não anexado.

- **Anexar documento anual do caminhão e da carreta (CRLV)**: em
  Configurações → Caminhões (e agora também Carretas, numa seção própria, sem
  precisar de foto do veículo), dá pra anexar uma foto **ou um PDF** do
  documento pago de cada ano, e preencher RENAVAM, chassi, **CRV**, ano
  fabricação/modelo, cor, categoria, município e UF. O sino de alertas avisa
  sozinho, sem precisar lembrar de nenhuma data, se o **ano atual** ainda não
  tiver documento anexado pra alguma placa (cavalo ou carreta). Fica um
  histórico dos anos anteriores também, com link pra ver o arquivo de cada um.
- **PDFs modernizados**: cabeçalhos de tabela padronizados no azul novo do
  sistema (#2563EB), com uma barrinha colorida de destaque abaixo do título
  de cada relatório — vale pra todos os PDFs (relatório mensal, boletos,
  recebimento, abastecimentos, troca de óleo, sem parar, seguro, e as listas
  de a receber/recebido/comissão).

- **Dashboard** (novo, na barra lateral): visão geral da frota por mês — cartão
  por caminhão (foto, viagens, abastecimento, receita, rendimento), destaques
  de "maior faturamento" e "menor gasto de abastecimento" (com foto grande do
  caminhão), e totais gerais. Clicar num caminhão leva direto pra Viagens
  filtrado naquela placa.
- **Leitor de código de barras de boleto** (câmera): no formulário de boleto,
  um botão "📷 Ler código de barras" abre a câmera (usa a biblioteca ZXing,
  carregada na hora, sem precisar de servidor) e, ao apontar pro código de
  barras de um boleto bancário, preenche sozinho o **valor** e a **data de
  vencimento** — só falta preencher a empresa. Guarda o código completo no
  boleto. Não funciona pra decodificar valor/vencimento de boleto de
  concessionária/convênio (formato diferente), mas ainda guarda o código lido.
- **Caminhões com foto, modelo e documentação**: em Configurações → Caminhões,
  cada placa pode ter foto (upload com redimensionamento automático), modelo, e
  campos de CRLV/documentação (RENAVAM, chassi, ano fabricação/modelo, cor,
  combustível, categoria, município, UF) — útil pra emitir multa ou conferir
  dado do veículo sem precisar do papel. O modal de Configurações virou um
  acordeão (Geral / Seguradoras / Caminhões), abrindo uma seção de cada vez.
- **Repaginada visual completa**: o app deixou o tema escuro antigo e ganhou
  uma cara mais atual — fonte Inter em tudo (números com dígitos tabulares,
  pra ficar alinhados em colunas de valores), cabeçalho claro com a logo solta
  (sem caixinha), barra de navegação vertical (logo, abas, Relatórios,
  Configurações, Salvar/Atualizar/Backup, e um botão "Sair" que avisa se tiver
  algo não salvo antes de desconectar), bordas mais arredondadas em tudo,
  cartões de estatística com degradê sutil e ícone, badges de status em
  pílula colorida, e destaque ao passar o mouse/tocar nas linhas de lista.
- **Sino de alertas** (no cabeçalho): consolida os avisos de troca de óleo,
  comissão sem valor e frete sem valor num só ícone com contador (🔔 X
  alertas), abrindo um painel com os detalhes ao clicar — a tela principal não
  fica mais cheia de faixas de aviso.
- **Filtros consolidados numa única linha** (Viagens, Boletos, Abastecimentos,
  Sem Parar, Seguro): cada tela tem uma barra só com os filtros relevantes
  (caminhão/empresa, período — com atalhos Hoje/Esta semana/Este mês/Tudo
  dentro do mesmo campo dropdown —, status/posto, e busca por texto).
- **Perfil do caminhão** (Abastecimentos): ao selecionar uma placa, mostra
  foto, KM atual, último abastecimento, consumo médio (km/l), gasto no mês,
  gráfico de consumo e histórico completo daquela placa.
- **Correção na fórmula da comissão**: o carregamento (troca de motorista) é
  descontado do valor final da comissão (depois de aplicar o percentual), não
  do valor base antes de calcular — e agora também entra como despesa própria
  no relatório mensal e no Dashboard.
- **Carregamento (troca de motorista)**: campo pra escolher qual motorista
  recebeu esse valor — gera reembolso automático pra ele na tela de Comissão,
  igual gastos extras e abastecimentos marcados "motorista pagou do próprio
  bolso".
- **Comissão já paga fora do sistema**: viagens antigas (cuja comissão já foi
  paga por fora) entram no relatório mensal normalmente, mas não aparecem
  como "a receber" de nenhum motorista.
- **Baixas parciais em boletos**: cada boleto pode ter várias baixas ao longo
  do tempo (ex: vale adiantado), com data, valor e observação — o
  relatório/PDF/CSV já descontam do total.
- **Busca de boletos mais completa**: busca por empresa, descrição,
  observação e nota fiscal.
- **Relatório de Recebimento** (novo): filtra por período e caminhão, mostra
  todos os contratos recebidos, com exportação em PDF.
- **Unificar postos com nome parecido**: ferramenta manual pra corrigir postos
  duplicados nos abastecimentos e gastos extras já lançados.
- **Correção em campos de KM**: os campos de KM ignoram ponto e vírgula
  digitados sem querer.

- **Repaginada visual completa**: o app deixou o tema escuro antigo e ganhou
  uma cara mais atual — cabeçalho claro, barra de navegação vertical (logo,
  abas de Viagens/Boletos/Abastecimentos/Troca de Óleo/Sem Parar/Seguro,
  seção de Relatórios, Configurações, Salvar/Atualizar/Backup e um botão
  "Sair" no final, que avisa se tiver algo não salvo antes de desconectar da
  conta Google).
- **Filtros consolidados numa única linha** (Viagens, Boletos e
  Abastecimentos): cada tela tem uma barra só com os filtros relevantes
  (caminhão/empresa, período — com atalhos Hoje/Esta semana/Este mês/Tudo
  dentro do mesmo campo dropdown —, status/posto, e uma busca por texto),
  em vez de coluna lateral ou campos espalhados. Em Boletos, o campo
  "Empresa" é um dropdown com busca e categorias, e tem um atalho pra
  "gerenciar empresas" (renomear, mudar categoria, ou marcar como "não
  aparece no relatório de boletos a pagar").
- **Cartões modernizados**: lista de viagens e cartões de troca de óleo com
  visual mais limpo — badge de status em pílula colorida (verde/amarelo/
  vermelho), ícones (📅 data, 📍 rota, 👤 motorista), barra de progresso de km
  até a próxima troca de óleo, e aviso "⚠️ Atenção" quando faltar 1.000 km ou
  menos pra trocar (além do aviso de "precisa trocar" quando já passou).
- **Perfil do caminhão** (Abastecimentos): cada placa cadastrada pode ter foto
  (upload direto, redimensionada automaticamente) e modelo, ajustáveis em
  Configurações → Caminhões. Ao selecionar uma placa em Abastecimentos, mostra
  um cartão com foto, KM atual, último abastecimento, consumo médio (km/l,
  calculado entre reabastecimentos de diesel), gasto no mês, um gráfico de
  consumo e o histórico completo daquela placa. Quando uma placa é selecionada
  em Viagens, o mesmo cartão de foto + modelo aparece no topo.
- **Correção na fórmula da comissão**: o carregamento (troca de motorista) é
  descontado do valor final da comissão (depois de aplicar o percentual), não
  do valor base antes de calcular — e agora também entra como despesa própria
  no relatório mensal, que antes não contabilizava esse valor em lugar nenhum.
- **Carregamento (troca de motorista)**: tem um campo pra escolher qual
  motorista recebeu esse valor — gera automaticamente um reembolso pra ele na
  tela de Comissão, igual já acontece com gastos extras e abastecimentos
  marcados "motorista pagou do próprio bolso".
- **Comissão já paga fora do sistema**: viagens antigas (lançadas só pro
  histórico, cuja comissão já foi paga por fora) podem ser marcadas assim —
  entram no relatório mensal normalmente, mas não aparecem como "a receber"
  de nenhum motorista, nem geram reembolso de gasto extra/abastecimento/
  carregamento.
- **Filtro de período na lista de viagens**: Tudo / Este mês / Hoje / Escolher
  mês — o cartão "Recebido" acompanha esse período (o "A Receber" continua
  sempre com o total geral). O cartão de Comissão tem uma opção "Saldo
  devido", somando só o que falta pagar pra cada motorista, e nunca mais
  filtra por placa — sempre mostra todos os motoristas.
- **Correção em campos de KM**: os campos de KM (troca de óleo, KM início/fim
  da viagem, KM do abastecimento) ignoram ponto e vírgula digitados sem
  querer, evitando o erro clássico de "320.186" virar 320 em vez de 320 mil.
- **Baixas parciais em boletos**: cada boleto pode ter várias baixas ao longo
  do tempo (ex: um vale adiantado pro funcionário), cada uma com data, valor e
  observação. O sistema mostra o saldo restante automaticamente, e o
  relatório/PDF/CSV de boletos já descontam as baixas do total.
- **Busca de boletos mais completa**: busca por empresa, descrição,
  observação e nota fiscal — antes só buscava pelo nome da empresa.
- **Relatório de Recebimento** (novo): filtra por período e caminhão, mostra
  todos os contratos recebidos (data da viagem, data recebido, caminhão,
  contrato, empresa, tipo e valor), com exportação em PDF.
- **Unificar postos com nome parecido**: ferramenta manual (você escolhe quais
  grafias são o mesmo lugar) pra corrigir postos duplicados nos abastecimentos
  e gastos extras já lançados — o campo Posto também ganhou autocomplete.
- **⚙️ Configurações**: porcentagem da comissão dos motoristas, km padrão de troca
  de óleo, e **vencimento por seguradora** (dia do mês + se antecipa pra sexta-feira
  quando cai em fim de semana) ficam ajustáveis pela própria Laís. Cada caminhão
  também pode ter seu próprio km de troca de óleo, diferente do padrão, além
  de foto e modelo.
- **Cavalo x Carreta**: placas de carreta ficam separadas das placas de cavalo —
  não aparecem em lançamento de viagem, filtro de frota, abastecimento nem troca de
  óleo. Uma correção automática detecta e ajusta placas que ficaram marcadas errado
  (olhando o histórico de Seguro), e também dá pra marcar/desmarcar manualmente.
  O Relatório mensal mostra "Cavalo/Carreta" juntos numa coluna só, baseado no que
  foi lançado no Seguro daquele mês.
- **Seguro com seguradoras diferentes por veículo**: cavalo e carreta do mesmo
  lançamento podem ter seguradoras diferentes (ex: ATCMG no cavalo, TRANSPOSEG na
  carreta) — o "Confirmar e gerar financeiro" gera um **boleto separado por
  seguradora**, cada um com o vencimento certo dela. Excluir um lançamento já
  confirmado remove também o boleto e a despesa gerados a partir dele (ajustando,
  em vez de apagar, se o boleto for compartilhado com outra placa).
- **Categorias de empresa** (Boletos): cada empresa cadastrada tem uma categoria
  (Caminhões, Despesas Operacionais, Financiamentos/Bancos e Cartões, Funcionários,
  Administrativo, Outros), e a lista de empresas fica agrupada por categoria. Tem
  uma tela de "gerenciar empresas" pra renomear (atualiza os boletos antigos junto,
  fundindo em vez de duplicar se o novo nome já existir) e trocar a categoria. Nome
  de empresa sempre em maiúscula, automaticamente.
- **Trava de segurança**: boletos já pagos e viagens já lançadas abrem travadas
  pra edição — aparece um botão "Editar" no lugar de "Salvar", que precisa ser
  clicado antes de poder mexer em qualquer campo, evitando alteração acidental.
- **Boletos**: campos de **desconto** (com descrição) e **juros**, mostrando o
  valor final pago.
- **Sem Parar por remessa**: cada remessa (data de vencimento) aparece separada
  na tela/PDF/CSV, com seu próprio subtotal e status (pendente/confirmado). O
  "Confirmar e gerar financeiro" só processa remessas ainda não confirmadas —
  não duplica mais boleto de uma remessa que já tinha sido paga. Despesa por
  placa nunca fica negativa (mesmo quando o crédito é maior que o pedágio); o
  boleto continua com o valor real da fatura. Tem um botão "já confirmado?"
  pra corrigir manualmente lançamentos antigos que ficaram com status errado.
- **Aviso de comissão sem valor lançado**: se uma viagem tem motorista definido
  mas ainda não tem o valor da comissão preenchido (ex: esperando o valor da
  viagem chegar), aparece um aviso no topo do app e a viagem fica visível na
  tela de Comissão, zerada e destacada em vermelho com "⚠️ falta valor", em vez
  de simplesmente não aparecer em lugar nenhum. O mesmo vale pra viagens sem
  valor de frete lançado, que aparecem destacadas em "A Receber".
- **Editar lançamentos**: além de excluir, dá pra editar diretamente troca de
  óleo, outros serviços, despesas do veículo, taxas de viagem, Sem Parar, vales e
  reembolsos, e lançamentos de Seguro ainda não confirmados — sem precisar excluir
  e lançar tudo de novo por um erro de digitação.
- Cadastro de motoristas e contas bancárias, com opção de adicionar novos direto nos
  formulários ("+ nova placa...", "+ novo motorista...", "+ nova conta...").
- Ferramenta de unificar motoristas com nome grafado de forma diferente (ex:
  "TIAGO" vs "Tiago"), corrigindo viagens/vales/fechamentos antigos sem mexer em
  valores.
- Confirmação antes de excluir qualquer lançamento (vale, boleto, despesa, taxa etc).
- Modo de acesso somente leitura: se a pessoa só tiver permissão de leitura na
  planilha, o app mostra um aviso claro em vez de travar ou mostrar planilha "vazia".
- Backup manual (baixar/importar um `.json` com tudo) e um botão "Salvar" pra forçar
  salvar na hora, além do salvamento automático a cada ação.
- Renovação automática do token do Google a cada 45 minutos (o token expira sozinho
  depois de ~1h; sem isso, sessões longas paravam de salvar silenciosamente), e
  tentativa automática de salvar de novo se uma gravação falhar, com botão de
  "Reconectar" pra quando a renovação silenciosa não funciona.
- Aviso ao tentar fechar a aba (ou clicar em "Sair") com alterações ainda não
  confirmadas na planilha.
- Relatórios em PDF com visual colorido (cabeçalho colorido, linhas listradas,
  status em cores) — incluindo a correção pra forçar o navegador a realmente
  imprimir essas cores (por padrão ele esconde cor de fundo na impressão).
- Ajustes responsivos gerais pra uso em celular (tabelas com rolagem
  horizontal, campos empilhados, modais que não passam da largura da tela).

## Mudanças desde a v431

- **Preços combinados por posto (Configurações):** campos só gravam ao clicar em **Salvar**, com a data "preço vale desde" (a data real da mudança); aviso de alteração não salva; preços com 2 casas (6,3 vira 6,30); histórico de preços por posto com "restaurar"; postos removidos vão pra lista "Postos removidos" e dá pra restaurar com o histórico; "Unificar postos com nome parecido" também junta os preços. **v457:** botão **Imprimir relatório** (postos em ordem alfabética, diesel/arla com "vale desde" e histórico de alterações). **v458:** ao salvar um preço com data retroativa, se já existir uma troca mais nova, aparece um aviso explicando que o preço atual continua o da troca mais nova e que os lançamentos entre as duas datas usam o preço salvo. **v459:** relatório "Preço divergente por posto" ganhou a coluna **Total da diferença** (R$, diferença por litro × litros), na tela e na impressão/PDF. **v460:** mesmo relatório ganhou o seletor **Ordenar por** (Data ou Posto A–Z), que vale também para o PDF. **v461:** na opção "Por posto" aparece uma linha de **total de cada posto** no período (litros e diferença em R$), na tela e no PDF. **v462:** boleto ganhou o anexo da **imagem do QR code** (foto/imagem/PDF enviado pro Google Drive, link guardado na coluna V "qrCodeUrl" da aba Boletos, que agora vai de A a V), pra boletos sem código de barras; botões ver / trocar / remover. **v463:** as imagens de QR code vão para uma pasta própria no Drive, "Controle de Viagens - Boletos" (os outros documentos continuam em "Controle de Viagens - Documentos"). **v464:** na lista de boletos aparece o ícone 📎 quando o boleto tem QR code anexado (o 📷 continua indicando código de barras salvo).
- **Cheques — aviso de depósito (v465):** cheque cuja data de vencimento (compensação) é hoje ou já passou, ainda com saldo e não marcado como depositado, aparece no sininho de alertas (💵) e com a etiqueta "DEPOSITAR" na lista. No cheque, botão "Marcar como depositado" (guarda a data na coluna K "dataDeposito" da aba Cheques, que agora vai de A a K) e "desmarcar". **v466:** a tela de Cheques saiu do menu Financeiro e passou para o submenu de Compra e Venda de Carros (Carros, Cheques, Controle de Custo Financeiro). **v467:** campo "Conta do depósito" no cheque (lista das contas bancárias; coluna L "contaDeposito" da aba Cheques, que agora vai de A a L); aparece no cheque e na etiqueta DEPOSITADO da lista.
- **Boletos — aviso de nota fiscal repetida (v468):** ao digitar a nota fiscal (no boleto novo e na edição), se a mesma empresa já tem boleto lançado com esse número (principal ou extra, ignorando zeros à esquerda e símbolos), aparece um aviso amarelo listando os boletos (vencimento, valor, se já foi pago). É só aviso, não bloqueia (a mesma nota pode ter várias parcelas).
- **Financeiro → Juros pagos (v469):** relatório com os boletos que tiveram juros (campo "juros" do boleto): total, total por empresa e o detalhe de cada boleto (data do pagamento, empresa, nota fiscal, descrição, valor do boleto e juros), com período, filtro "só pagos / pagos e em aberto" e Baixar PDF. É só consulta, não altera nenhum outro relatório. **v471:** botão **+ Lançar só juros** (juros pago sem boleto: data, empresa/credor, descrição, valor), com editar/remover; guardado na aba Config (chave `jurosAvulsos`) e somado no relatório e no PDF, marcado "· só juros". Não entra em nenhum outro relatório. **v472:** no lançamento de juros dá pra incluir vários valores com a mesma data, empresa e descrição ("+ outro valor de juros"); cada valor vira um lançamento separado na lista. **v473:** no relatório de juros: filtro por **Empresa**, campo de **busca** (empresa, descrição ou nota) e **Ordenar por** Data / Empresa / Descrição; total, resumo por empresa e PDF seguem o filtro.
- **Frota — compra e venda do veículo (v474):** nos cadastros de Cavalo e Carreta (Configurações), bloco "🧾 Compra e venda" com data da compra, comprado de, data da venda e vendido para (só informativo). Colunas X–AA da aba Caminhoes (agora A a AA): dataCompra, compradoDe, dataVenda, vendidoPara. **v475:** valor da compra e da venda, e várias formas de pagamento em cada uma (dinheiro/PIX, cheque, veículo na troca, financiamento, outro — com detalhe e valor), com a soma conferida contra o valor total. Colunas AB–AE (aba Caminhoes agora A a AE): valorCompra, pagamentosCompraJSON, valorVenda, pagamentosVendaJSON. **v476:** relatório **Relatórios → Compra e venda de veículos** (tabela com compra, venda, valores e formas de pagamento de cada cavalo/carreta, totais, filtros por tipo e situação, Baixar PDF). **v477:** nas formas de pagamento Financiamento e Cheque dá pra informar a **quantidade de parcelas** (mostra "Nx de R$ …" no cadastro e no relatório; o valor informado é o total). **v478:** ao clicar numa placa (Cavalo/Carretas, em Configurações) abre uma tela cheia com todas as informações do veículo, com botão "← Voltar", em vez de abrir pra baixo (tela montada via createPortal no body). **v479:** (substitui a tela cheia da v478) clicar numa placa abre a ficha do veículo como **aba no topo** (view `veiculo-<id>`, junto das outras abas abertas, pra comparar com outras telas); a aba mostra a placa atual. A ficha é montada por `fichaCavalo(tr)` / `fichaCarreta(tr)`. **v480:** campos **KM na compra** e **KM na venda** (colunas AF–AG da aba Caminhoes, agora A a AG; também no relatório de compra e venda) e o card "Compra/Venda" ficou com fundo azulado mais escuro pra destacar. **v481:** valores (compra, venda, formas de pagamento) e KM da ficha do veículo ganharam o componente `CampoDinheiro`: colocam os pontinhos de milhar enquanto digita (1.368.830,60; vírgula pros centavos); o valor guardado segue o número puro. **v482:** no Financiamento (formas de pagamento da compra/venda) o campo "Valor" virou **Valor financiado** (é o que conta pra fechar com o valor da compra) e ganhou **Total pago com juros** (mostra os juros e a parcela); o relatório mostra os dois. **v483:** valor da parcela aparece logo abaixo do "Valor financiado" (usa o total com juros quando preenchido; senão avisa que é sem juros); aviso com botão "Mover pra Total pago com juros" quando o financiamento passa do valor da compra. **v484:** o relatório de compra e venda de veículos também aparece no menu **Frota** ("Compra e venda (relatório)"), além de Relatórios. **v485:** o relatório virou **Relatório de frota** (menus Frota e Relatórios): lista todos os cavalos e carretas (não só os com compra/venda preenchidos), com compra, venda, KM, valores e formas de pagamento; PDF com título "FROTA". **v486:** o Relatório de frota ganhou, antes da parte de compra e venda, a tabela dos veículos da frota (placa, tipo, modelo, ano fab./modelo, cor, RENAVAM, chassi e situação Na frota/Vendido), na tela e no PDF. **v487:** Relatório de frota só no menu **Frota** (saiu de Relatórios, pra não confundir com compra e venda de carros) e com a opção **Relatório: Detalhado / Resumido (só as placas, cavalos e carretas)**, na tela e no PDF. **v488:** no PDF do Relatório de frota (detalhado) a parte "Compra e venda do veículo" começa numa folha nova (quebra de página), separada da lista dos veículos. **v489:** na ficha do veículo o bloco "Compra/Venda" passou pro fim da página; ano de fabricação/modelo, cor, categoria e município/UF ficam logo depois de RENAVAM, chassi e CRV.
- **Campos de data — limpar (v490):** em qualquer campo de data preenchido (do sistema todo), ao tocar nele aparece um botão flutuante vermelho "✕ Limpar data" que apaga a data (no iPad o campo de data não tem como apagar). Implementado com listeners globais (focusin/focusout/input) + botão via createPortal no componente principal; o apagar usa o setter nativo do input e dispara input/change pra o React atualizar o estado.
- **Ficha do veículo — Salvar/Cancelar (v491):** na ficha do cavalo/carreta (incluindo o card de compra e venda) as alterações viram rascunho local; nada vai pra planilha até clicar em **Salvar** (barra amarela fixa embaixo "Alterações ainda não salvas"). **Cancelar** descarta e volta ao que estava salvo. Rascunho por veículo (`rascunhosVeic`), funções `editarFicha`/`salvarFicha`/`cancelarFicha`. Outras telas continuam com salvamento automático.
- **Compra e Venda de Carros — Salvar/Cancelar (v492):** na tela de detalhe do carro (aba Carros) os campos viram rascunho; barra amarela "Alterações ainda não salvas" com Cancelar/Salvar; "Voltar pra lista" com alterações pendentes pede confirmação. Lançar/remover despesa e anexar documento continuam gravando na hora (são ações). `rascunhosCarro`, `editarCarro`/`salvarCarro`/`cancelarCarro`.
- **Compra e Venda de Carros — campo Ano (v493):** novo campo "Ano" (aceita 2020 ou 2020/2021) no cadastro e no detalhe do carro; nova coluna O ("ano") na aba CarrosVenda (cabeçalho atualizado sozinho; carros antigos ficam com ano vazio).
- **Compra e Venda de Carros — vendidos fora da tela principal (v494):** a lista principal mostra só os carros em estoque (sem data+valor de venda). O card "TOTAL VENDIDO" do Resumo geral agora é clicável e mostra/oculta a seção "Carros vendidos" (mais recentes primeiro). Os cards usam a função `cardCarroVenda`. Totais do resumo continuam contando todos.
- **Card do carro vendido mostra o lucro (v495):** nos cards de Compra e Venda de Carros, quando o carro está vendido aparece "LUCRO" (venda − compra − despesas, verde/vermelho), igual ao da tela de detalhe.
- **PDF mais leve (v496):** no PDF gerado pelo ícone instalado (html2canvas + jsPDF), a escala passou de fixa 2x pra ~1240px de largura por página (entre 1x e 2x) e a qualidade JPEG de 0,92 pra 0,80. Páginas bem menores e mais leves de abrir no celular (o leitor piscava e fechava com as imagens enormes). Não afeta a impressão normal do navegador (Ctrl+P / Salvar como PDF).
- **Relatório mensal resumido — teste do PDF que pisca no iPad (v497):** análise dos PDFs do mês mostrou que a única diferença técnica do resumido pro detalhado é um grupo de transparência com opacidade 0,8 (rótulo "RESULTADO LÍQUIDO"); trocado por cor sólida. Hipótese ainda não confirmada no iPad. Emojis NÃO foram alterados.
- **Relatório de Venda de Carros — vendidos por último (v498):** no PDF de Compra e Venda de Carros, os carros em estoque saem primeiro e os vendidos por último (ordem dentro de cada grupo inalterada). A ficha de um carro só não muda.
- **Relatório mensal — aba "Comparativo de meses" (v499):** nova aba ao lado de Resumido/Detalhado. Escolhe "De (mês)" e "Até (mês)" (máx. 36 meses) e mostra uma linha por mês (viagens, receita, comissão, carregamento, abastecimento, gastos, desp. do veículo, líquido, margem e variação do líquido vs mês anterior), total do período, média por mês e barras de receita × líquido. Mesma conta do resumido; respeita o filtro de caminhão; "Baixar PDF" gera a versão impressa (sem emojis e sem transparência, pra ficar leve). Estados `cmpDe`/`cmpAte`, memo `comparativoMeses`, `blocoComparativoMeses()`.
- **Comparativo de meses — por caminhão (v500):** novo seletor "Mostrar": "Total da frota" (como na v499) ou "Por caminhão (mês a mês)". No modo por caminhão aparece um seletor "Número a comparar" (líquido, receita, viagens, comissão, carregamento, abastecimento, gastos extras, despesas do veículo ou margem): uma linha por cavalo, uma coluna por mês, mais total do período, média por mês e linha TOTAL DA FROTA. O PDF imprime o modo escolhido. Estados `cmpModo`/`cmpMetrica`, memo `comparativoCaminhoes`, `blocoComparativoCaminhoes()`.
- **Contas a pagar — "Parcela 2/5" (v501):** novas colunas W (parcelamentoId), X (parcelaNum) e Y (parcelaTotal) na aba Boletos (faixa A..Y). Parcelas lançadas de uma vez em "Lançar boleto" já saem numeradas pela ordem de vencimento. Na lista (selo azul "Parcela x/y") e no painel do boleto ("Parcela x de y") aparece qual parcela é. Boletos antigos com nota fiscal preenchida (mesma empresa + mesma NF, 2 ou mais) recebem o número automaticamente; os sem nota fiscal podem ser agrupados à mão em "Selecionar vários" → "Marcar como parcelas" (numera pelo vencimento) ou "Tirar de parcelas". `infoParcela()`, `agruparParcelas()`.
- **Parcela digitada à mão (v502):** no painel do boleto (editar) há "Parcela nº __ de __" — dá pra corrigir quando o agrupamento só enxergou as parcelas em aberto (ex.: 5 de 6 em vez de 2/2). O que está digitado vale sobre a numeração automática. Em branco = não parcelado.
- **"Marcar como parcelas" pergunta o total (v503):** ao agrupar boletos em aberto, o sistema pergunta quantas parcelas tem no total (contando as já pagas) e qual número é a primeira marcada (ex.: 6 no total, a primeira marcada é a 4 → 4/6, 5/6, 6/6).
- **Relatório de pendências nos alertas (v504):** no painel do sino de alertas, botão "Imprimir relatório de pendências". Gera uma folha com: viagens com valor faltando, uma linha por viagem (data, caminhão, motorista, empresa, rota, contrato e o que falta: frete, comissão e/ou pedágio), boletos vencidos, cheques na data de depositar, financeiro pessoal vencido/hoje e documentos/IPVA/licenciamento da frota. Só aparece na impressão (`print-pendencias`); `imprimirComAviso(seletor)` agora aceita o seletor do bloco a imprimir.
- **Quitação de várias parcelas — um pagamento só (v506):** em Contas a pagar → "Selecionar vários" → "Quitar selecionados" (parcelas da mesma empresa). Pede o total pago e a data e cria UM boleto pago "Quitação de N parcelas" com valor = soma dos saldos, desconto = diferença e pago = total digitado; a observação lista cada parcela quitada (nº, vencimento, valor). As parcelas originais ficam quitadas (desconto = saldo, sem pagamento próprio) e somem da lista de abertos; só o pagamento de quitação conta nos relatórios. Não aceita pagar mais que o saldo. `quitarBoletos()`.
- **Rotas do pedágio em ordem alfabética (v507):** em Configurações → Rotas — valor do pedágio, a lista agora é ordenada pelo par de cidades (ordem alfabética), de modo que ida e volta (ex.: Simões Filho → São Paulo e São Paulo → Simões Filho) ficam uma colada na outra. Só visual: não muda os valores nem o preenchimento automático do pedágio.
- **Conta bancária na quitação de várias parcelas (v508):** ao "Quitar selecionados", depois do total e da data o sistema pergunta qual conta bancária foi usada (digita o número da lista ou o nome de uma conta nova, que é cadastrada). A conta vai no pagamento "Quitação de N parcelas" (antes ficava "sem conta definida" se a 1ª parcela não tinha conta). Aparece no resumo da confirmação. `quitarBoletos(ids, total, data, conta)`.
- **Cursor ao voltar do Cmd+Tab no iPad (v509):** o App já devolvia o foco ao último campo (efeito no início de `App`), mas no iPad (app da tela inicial) o campo ficava só com a bordinha e soltava o foco na 1ª tecla (foco por código, sem toque, não liga o campo ao teclado). Agora, ao voltar, o campo é marcado como "precisa reativar"; na 1ª tecla (letra/número, Backspace, Delete) o app refaz blur+focus dentro do próprio evento do teclado, restaura a posição do cursor e insere a tecla via `execCommand`. Só vale para campos de texto/textarea e só na 1ª tecla após voltar; clique em qualquer lugar cancela. Hipótese NÃO confirmada no iPad (só testado em Chromium).
- **Aviso de KM não dispara ao trocar de tela (v510):** o campo KM do abastecimento conferia o KM no `onBlur`; trocar de janela (Alt+Tab/Cmd+Tab) também dispara blur, e o aviso "KM menor que o já registrado" aparecia com o número pela metade. Agora o `onBlur` ignora a saída quando `!document.hasFocus()` ou a página está oculta. O aviso continua ao sair do campo de verdade e ao salvar a viagem (`verificarKmCompativel`).
- **Unificar postos também nos abastecimentos avulsos (v511):** "Unificar postos com nome parecido" (aba Abastecimentos) só olhava viagens (abastecimentos e gastos extras) e a lista de preços; os abastecimentos avulsos dos carros pessoais, que aparecem na mesma aba, ficavam de fora (nem na lista de grafias para marcar, nem no renomear). Agora `postosList` inclui os avulsos e `confirmUnificarPostos` renomeia o posto neles e grava a aba AbastecimentosAvulsos (`persist` com nextAvulsos na 20ª posição).
- **Viagem de socorro / continuação (v512):** no painel da viagem (seção Viagem, logo após Contrato) há a caixa "🆘 Viagem de socorro / continuação" + campo opcional "Viagem principal (contrato ou placa)". Serve quando um caminhão socorre o outro na mesma carga: o frete fica só na viagem principal; a de socorro guarda abastecimentos e KM da outra placa. Efeitos: não entra nos alertas "sem valor de frete", "sem valor de comissão" nem "aguardando pedágio"; pode repetir o contrato da principal (a checagem de contrato duplicado ignora viagens de socorro nos dois sentidos); não exige pedágio ao salvar da empresa "com pedágio"; mostra etiqueta "🆘 Socorro" na lista. Planilha: aba Viagens ganhou as colunas AD (socorro = "sim") e AE (socorroRef); faixa agora A..AE (linhas antigas de 29 colunas continuam lendo normalmente). Não muda nenhum total/relatório: a viagem de socorro só tem frete se a pessoa lançar.
- **Viagem de socorro sem comissão (v513):** a viagem marcada como socorro não aparece na aba Comissão (lista por motorista) e `comissao(t)` devolve 0 para ela, então não soma em nenhum total/relatório de comissão. Decisão da usuária: se outro motorista tiver direito a comissão, ela é lançada na viagem principal. Vales/reembolsos de abastecimento ou gasto pago pelo motorista (que são vales separados) não foram alterados.
- **Viagem de socorro: explicação atrás do ⓘ (v514):** a caixa "🆘 Viagem de socorro / continuação" agora mostra só o título + um botão ⓘ; tocar no ⓘ abre/fecha a explicação (funciona no toque do iPad/iPhone; `title` só aparece com mouse). Estado `socorroInfoAberto`.
- **Viagem de socorro fora de "Viagens a receber" (v515):** `pendingList` (modal "Viagens a receber" e o PDF dele) listava a viagem de socorro como "falta valor". Agora a viagem de socorro só entra se tiver valor pendente lançado nela.
- **Backup completo (v516):** o backup manual (arquivo .json) e o automático (aba Backups) só levavam 15–17 das 23 partes do sistema; faltavam Cheques, Compra e Venda de Carros, carros pessoais e seus abastecimentos avulsos, Financeiro pessoal (no manual), Multas (no manual), Estoque e Configurações. Agora `dadosParaBackup()` leva tudo e `importBackup` restaura tudo (backups antigos continuam abrindo: o que o arquivo não tem, o sistema mantém como está). As configurações importadas são aplicadas por `aplicarConfig(cfg)` (extraída de `reloadFromSheets`, que também a usa). Backup automático: o JSON ia numa célula só (limite do Google Sheets: 50.000 caracteres por célula, a gravação falhava em silêncio); agora é fatiado em pedaços de 45.000 nas colunas C..Z e juntado na hora de baixar (linhas antigas, de 1 célula, continuam funcionando). Limite: ~1 milhão de caracteres por backup automático.
- **Desconto de contrato no "Resultado mensal da frota" (v517):** o relatório mensal resumido (tela, PDF e CSV) e o comparativo mês a mês / por caminhão não subtraíam o desconto de contrato do líquido, ao contrário do Dashboard e do relatório detalhado. Agora `monthlyReport`, `comparativoMeses` e `comparativoCaminhoes` têm `descontoContratoTotal` e o subtraem do líquido; ganharam coluna "Desconto contrato" (tabelas, total e média; no CSV), cartão "DESC. DE CONTRATO" (só se houver desconto) e a métrica "Desconto de contrato" no comparativo por caminhão. Os textos "Líquido = …" foram atualizados. Comissão do motorista não muda.
- **Simulação de frete (v518):** nova tela em Frota > Simulação. Escolhe o cavalo, digita origem, destino e valor do frete; o sistema busca sozinho o consumo (média dos últimos abastecimentos), o diesel (últimos abastecimentos do caminhão), o KM da ida (média das viagens na mesma rota, em qualquer sentido) e o pedágio (Rotas do pedágio, 5 ou 6 eixos). Tudo pode ser corrigido na mão. Mostra a comissão do motorista (frete − pedágio) × % configurada, a reserva para volta vazia (% do combustível + pedágio da ida), a sobra da empresa e o frete mínimo. Não cria viagem e não mexe no financeiro.
- **Relatório pro Contador por período (v519):** além do mês, agora dá para escolher "Período" (de dia até dia). A tela, o PDF e os títulos ("no período", "Líquido do período") acompanham a escolha. A conta é a mesma do mês.
- **Relatório mensal em aba (v520):** "Relatório mensal" (menu Relatórios e atalho do Dashboard) deixou de abrir uma janela por cima e passou a abrir como aba (`view` "relatorio-mensal"), igual aos outros relatórios. Os modos Resumido/Detalhado/Comparativo, filtros e PDF continuam iguais.
- **Desconto de contrato no Dashboard Geral, Evolução mensal e Relatório pro Contador (v521):** os três não subtraíam o desconto de contrato. Agora entra como linha própria (só quando existe) no total de despesas e reduz o líquido; na tela e no PDF do contador. Não muda a comissão. Dashboard Geral/contador (caixa, com boletos pagos) e Dashboard de Viagens/relatório mensal (por viagem) continuam sendo contas diferentes por desenho.
- **Grupos incluídos nos boletos do Dashboard Geral (v522):** na lista "Boletos considerados nesse período" um botão ⓘ ao lado do título mostra os grupos (categorias das empresas) que entram na conta.
- **Arquivar empresa (v524):** em Gerenciar empresas, cada empresa tem "📦 Arquivar essa empresa" com campo de motivo. A arquivada vai para a seção "Arquivadas" (com o motivo e botão Reativar) e deixa de aparecer na escolha ao lançar/editar boleto; boletos e relatórios continuam iguais. Planilha Empresas ganhou colunas E (arquivada = "sim") e F (obsArquivo).
- **Arquivada = sem pendências (v525):** boletos EM ABERTO de empresa arquivada somem da lista/relatório de Boletos (totais, vencidos, a vencer), do alerta de boletos vencidos e do relatório de juros em aberto. Os já pagos continuam no histórico e no Dashboard Geral. A empresa arquivada também some do filtro "Empresas" (com busca) e das escolhas de empresa em óleo/serviços/juros. Reativar traz tudo de volta (nada é apagado).
- **PIX copia e cola no boleto (v526):** campo novo "💠 PIX copia e cola" no boleto (editar e por parcela no lançamento novo), com botão Copiar; marcador 💠 na lista. O leitor 2D "digita" o texto do QR no campo (quebras de linha são ignoradas). Planilha Boletos ganhou a coluna Z (pixCopiaCola). O sistema só guarda o código — o pagamento é feito no app do banco; alguns QR de PIX expiram.
- **Duas empresas no mesmo sistema: LL Campos e AGF (v527):** seletor de empresa no topo do menu lateral (no celular, na faixa de cima). Cada empresa tem a sua planilha do Google; a da AGF é cadastrada em "+ Adicionar AGF…" (cola o link de uma planilha nova e vazia, compartilhada com os mesmos e-mails). O código da planilha da AGF fica guardado na planilha da LL Campos (config `planilhaAGF`) e em cache no navegador de cada aparelho. Trocar de empresa remonta o App inteiro (nenhum dado de uma empresa fica na outra) e reaproveita o login do Google. Na AGF: logo/nome "AGF" nas telas e PDFs (logo provisória em texto) e pasta do Drive com sufixo " - AGF". As abas e colunas são criadas sozinhas na primeira abertura. Arquitetura: `PLANILHA_LL`, `SPREADSHEET_ID` (let), `ativarEmpresa()`, componente `Raiz` (export default) envolve o `App`.
- **Boletos pagos no Relatório pro Contador (v528):** a tela agora lista os boletos pagos do mês/período (Empresa, Categoria, Descrição, Vencimento, Pago em, Valor, com total), igual ao Dashboard Geral; o PDF também traz essa lista completa (cabeçalho repete a cada página, linha não quebra entre páginas). Botão novo "PDF só dos boletos pagos" imprime só a lista. Mesmos grupos do Dashboard Geral, pela data do pagamento.
- **Cadastrar cavalo e carreta (v529):** Frota > Cavalo e Frota > Carretas ganharam campo de placa + botão "+ Adicionar cavalo/carreta" (recusa placa repetida). Antes não havia como cadastrar veículo novo, o que travava a AGF (planilha vazia). Foto, modelo e documentos continuam sendo preenchidos clicando na placa.
- **Rotas do pedágio e preços por posto compartilhados (v530):** as chaves de Config `rotasPedagio`, `precosPostos` e `precosPostosRemovidos` têm como fonte única a planilha da LL Campos. A AGF lê essas três da LL ao abrir e, quando se altera isso estando na AGF, grava também na aba Config da LL (só as linhas que mudaram). Se a leitura/gravação na LL falhar, aparece um aviso. Estando na LL nada muda.
- **"Trocar planilha da AGF" movido para Configurações (v531):** saiu do menu lateral; agora é o cartão "Empresas do sistema (AGF)" em Configurações (só aparece na LL Campos), com link para abrir a planilha e botão cadastrar/trocar.
- **Troca de empresa mais rápida e tela de carregamento (v532):** os cabeçalhos das abas só são regravados quando falta aba ou o sistema muda de versão (antes eram ~25 gravações a cada abertura/troca). Tela de carregamento agora mostra a logo e a mensagem "Abrindo a empresa…".
- **Mostra o erro em vez de tela branca (v533):** se algo quebrar ao abrir, aparece uma tela com o motivo do erro e botão "Tentar de novo" (para diagnóstico).
- **Correção da tela em branco (v534):** erro de ordem de declaração em `vencimentoEfetivo` (usado nos boletos pagos do Dashboard Geral) derrubava a tela quando havia boleto pago no mês. A função foi movida para fora do App.
- **Faixa de alerta do limite de faturamento (v535):** faixa fixa no topo, piscando, quando o líquido do mês atual (mesma conta do Dashboard Geral) chega ao percentual de aviso do limite (padrão 250 mil e 80%); vermelha ao ultrapassar. Configurável em Configurações > Limite de faturamento (por empresa). Só lê dados, não altera lançamentos.
- **Comissões por motorista no relatório pro contador (v536):** tabela (motorista, viagens, total de comissão) por mês ou período, na tela e no PDF completo, e botão "PDF das comissões por motorista" só com essa lista. Base: comissão gerada pelas viagens do período (mesma da linha Comissões).
- **Explicação das contas no PDF do contador (v537):** no fim do PDF completo, texto "Como este relatório foi calculado". Rótulo do total abastecido na tela ficou "informativo: combustível já pago via boletos dos postos".
- **Logo da AGF (v538):** logo oficial (brasão, PNG transparente) no lugar do texto provisório — menu lateral, tela de login/carregamento e PDFs quando a AGF está aberta.
- **Juros de banco nas contas (v539):** juros avulsos (lançados em Juros pagos, sem boleto — cheque especial, rotativo) passam a ser despesa no Dashboard Geral (linha clicável com a lista), no Relatório pro Contador (tela e PDF), na evolução mensal e na faixa do limite de faturamento. Juros dentro de boleto já estavam no valor do boleto pago. Não entra no Dashboard por Viagens.
- **Explicação de como é calculado (v540):** caixa "Como esses valores são calculados" (abre/fecha) no Dashboard Viagens, Dashboard Geral e Relatório mensal; texto também no fim dos PDFs do Relatório mensal (resumido, detalhado e comparativo). Dashboards não têm PDF.
- **PDF do Dashboard Geral (v541):** botão "Gerar PDF" no Dashboard Geral: cartões do período, evolução mensal dos últimos 6 meses, detalhamento, a lista da linha que estiver aberta e o texto "Como este relatório foi calculado".
- **Gerar boleto dos abastecimentos (v542):** em Abastecimentos, cada posto ganha o botão "Gerar boleto dos N sem boleto" (pede vencimento e nota(s) fiscal(is) com data). Cria o boleto com o total e marca cada abastecimento com o id do boleto (linha verde, ✔). Filtro "Só os sem boleto". Se o boleto for apagado, os abastecimentos voltam a ficar sem boleto. Abastecimentos avulsos ganharam a coluna I (boletoId) na planilha.
- **Controle de saldo (v543):** Configurações → "Empresas com controle de saldo" (lista de nomes, guardada no Config, chave `empresasControleSaldo`). Nas viagens dessas empresas aparece "Previsão do saldo" (coluna AF `previsaoSaldo` em Viagens; preenchida à mão, sem cálculo automático). No 🔔 Alertas aparece "saldos na data de conferir se caiu" quando previsão <= hoje, saldo > 0 e "Data pagamento do saldo" vazia.
- **Filtro por empresa em "A receber"/"Recebido" (v544):** no cartão (lista que abre ao clicar) há um seletor "Todas as empresas"; a lista, o total e o PDF seguem a empresa escolhida (`receberEmpresaFiltro`, `pendingList`/`receivedList` filtradas a partir de `pendingListTodas`/`receivedListTodas`).
- **Sugestão de empresa na viagem (v545):** o campo "Empresa" (seção Financeiro da viagem) virou `CampoComSugestoes` com as empresas já usadas nas viagens (mais usadas primeiro, `empresasViagemList`), mais as das listas de controle de saldo e pedágio. Continua aceitando nome novo digitado.
- **Previsão do saldo em "A receber" (v546):** na lista e no PDF de viagens a receber, quando há saldo pendente e a viagem tem `previsaoSaldo`, mostra "📅 previsto para dd/mm" (vermelho se hoje/passou).
- **Código de barras + empresa certa no "Gerar boleto" dos abastecimentos (v547/v548):** o modal tem "📷 Ler código de barras (opcional)" (reaproveita o leitor; grava `codigoBarras`/`linhaDigitavel` no boleto, avisa se o valor lido difere do total). A empresa do boleto agora é escolhida num seletor com o cadastro de Empresas (pré-seleciona por nome igual, sem a palavra "posto", ou único nome parecido); só cria nome novo se ela confirmar. O leitor de código de barras passou para z-index 1100 (ficava atrás de modais).
- **Descrição do boleto de abastecimentos (v549):** agora "Abastecimentos <posto> de dd/mm a dd/mm" (inclui o nome do posto).
- **PDF pelo celular (v550):** `imprimirComAviso` (modo app instalado) agora monta o relatório fora da tela com largura de folha A4 (1100px paisagem / 780px retrato) antes de fotografar; antes usava a largura do celular e as colunas se amassavam.
- **PIX no lançar boleto (v551):** a tela "Lançar boleto" (Boletos dessa nota) agora tem o campo "💠 PIX copia e cola" em cada boleto; antes só aparecia na revisão das parcelas divididas e na edição de um boleto existente.
- **Caminhão vendido some do dia a dia (v552):** `caminhaoVendido(tr)` = tem `dataVenda` <= hoje. Sai de: contagem do topo, painel de troca de óleo, alertas (óleo, documento, IPVA/licenciamento), lista da Frota (botão "Mostrar vendidos (N)") e da divisão da taxa de viagem. Nas listas de escolher caminhão (`opcoesCaminhao`) os vendidos ficam no fim, num grupo "Vendidos". Relatórios (mensal, detalhado, dashboard) usam `cavaloNoPeriodo`: o vendido continua nos períodos em que rodou ou teve lançamento (viagem, despesa, seguro, Sem Parar, troca de óleo, serviço, multa).
- **Taxa de viagem só entre quem viajou (v555):** `cavalosDoRateio(mes)` = cavalos com ao menos uma viagem no mês (vale pra tela, confirmação e lançamento do rateio); sem nenhum, avisa e não divide. **PIX no gerar boleto de abastecimentos (v554):** campo "💠 PIX" (copia e cola ou chave) no modal, gravado em `pixCopiaCola`.
- **Aviso de frota no Dashboard, Dashboard Geral e Relatório mensal (v556/v557):** `avisoFrotaPeriodo(inicio, fim)` mostra faixa azul "Frota neste período: N caminhões" e lista os vendidos (vendido dentro do período = aparece só até a data; vendido antes e sem lançamentos = não aparece).
- **PDF da ficha do veículo (v558):** botão "🖨️ Gerar PDF da ficha (compra e venda)" no bloco Compra/Venda de cada cavalo/carreta (`FichaVeiculoPdf`, renderizada por portal no body com classe `print-ficha` e impressa por `imprimirComAviso(".print-ficha")`): dados do veículo, compra, venda, formas de pagamento, tempo na frota, km rodados e venda − compra.
- **Financeiro Pessoal — alerta de vencimento hoje (v470):** lançamentos não pagos/recebidos que vencem hoje aparecem no sininho (👛, amarelo); os já vencidos continuam no alerta vermelho de antes. Tocar abre o Financeiro Pessoal filtrado em hoje/pendentes.
- **Boletos:** várias notas fiscais (cada uma com sua data) no mesmo lançamento (coluna `notasExtrasJSON`, ranges `A..U`); relatório de boletos com totais que seguem os filtros; contas de consumo/impostos (convênio) geram linha digitável de 48 dígitos pro banco aceitar; modal de código de barras não corta no iPad.
- **Viagens:** campo Seguro (coluna `seguro`, ranges `A..AC`) e novo arranjo de campos do Financeiro; excluir viagem; viagens da mesma data ordenadas por KM (maior KM primeiro na lista; relatório mensal segue KM crescente).
- **Troca de Óleo:** serviços clicáveis mostrando o valor de cada item.
- **Compra e Venda de Carros** (antes "Venda de Carros", continua isolado dos relatórios da transportadora):
  - submenu no menu lateral e abas no topo: Carros, Empréstimos, Troca de Cheque, Comparativo;
  - cada carro tem uma ou mais **origens do dinheiro** da compra (coluna `origemDinheiro` em `CarrosVenda`, range `A..N`, guardada como JSON `[{origem, valor, emprestimoId}]`; texto antigo continua valendo como uma origem só) e cada despesa tem a sua origem;
  - **Controle de Custo Financeiro** (guardado na aba `Config`, chaves `custoEmprestimos` e `custoTrocasCheque`; não entra em dashboard/relatórios): lançamento de empréstimos (banco, valor que entrou, total a pagar, nº de parcelas só informativo → juros) e de trocas de cheque (valor do cheque, valor recebido → perda);
  - ao escolher um empréstimo na origem de um carro, o juros proporcional entra sozinho como despesa "Juros empréstimo — Banco" (campo `auto: true`, recalculada a cada mudança);
  - **Comparativo:** lucro das vendas (antes dos juros) × juros de empréstimos × perda em troca de cheque, resultado depois dos juros e tabela por origem do dinheiro (carros clicáveis, compras, despesas, total gasto, lucro; origens com maiúscula/minúscula/acento diferentes somam juntas);
  - lista de carros ordenada pela data da compra, do mais antigo pro mais novo; botão que marca tudo sem origem como "Caixa da empresa".
- **iPad:** ao voltar de outro app, o cursor volta pro campo em que a pessoa estava digitando.

## Dependências / bibliotecas usadas

- **React 19** e **React DOM 19**.
- **Google Identity Services** (`https://accounts.google.com/gsi/client`) — carregado
  por um `<script>` direto no HTML final, não é um pacote instalado. É o que faz o
  login com Google funcionar.
- Nenhuma outra biblioteca externa.

Não existe um `package.json` nem uma pasta `node_modules` neste pacote — o projeto
não tem um "ambiente de projeto" tradicional configurado. Ele foi escrito e
empacotado manualmente.

## Como o `index.html` final é gerado

O arquivo publicado no GitHub Pages é o resultado de "empacotar" (bundle) os dois
arquivos `.jsx` num único arquivo JavaScript, usando **esbuild**, e depois colar esse
resultado dentro de um HTML simples. Se um desenvolvedor precisar refazer esse
processo no futuro, os passos são:

1. Instalar o [Node.js](https://nodejs.org)
2. Instalar as dependências:
   ```bash
   npm install react@19 react-dom@19
   npm install --save-dev esbuild
   ```
3. Colocar `entry-sheets.jsx` e `app-sheets-source.jsx` na mesma pasta, com React
   instalado em `node_modules` ao lado.
4. Rodar o empacotamento:
   ```bash
   npx esbuild entry-sheets.jsx --bundle --minify --format=iife \
     --platform=browser --loader:.jsx=jsx \
     --define:process.env.NODE_ENV='"production"' \
     --outfile=bundle.js
   ```
5. Colar o conteúdo de `bundle.js` dentro de um HTML assim:
   ```html
   <!DOCTYPE html>
   <html lang="pt-BR">
   <head>
     <meta charset="UTF-8">
     <meta name="viewport" content="width=device-width, initial-scale=1.0">
     <title>Controle de Viagens</title>
     <script src="https://accounts.google.com/gsi/client" async defer></script>
   </head>
   <body style="margin:0;">
     <div id="root"></div>
     <script>
       /* conteúdo de bundle.js colado aqui */
     </script>
   </body>
   </html>
   ```
6. Esse HTML final é o que sobe pro GitHub, sempre com o nome `index.html`, na raiz
   do repositório (não numa subpasta), pra o GitHub Pages conseguir publicar.

## Como o app se conecta com o Google Sheets

- O app usa o **Google Identity Services** pra pedir login (OAuth2) direto no
  navegador, sem precisar de servidor. O identificador do app nesse processo é o
  **Client ID**: `916443066549-qj84og3gajuru9734bgjgd207rfs3l6e.apps.googleusercontent.com`
  (não é secreto — é normal esse código aparecer no código-fonte de apps que rodam no navegador).
- Depois de logada, a pessoa recebe um "token" temporário (válido por ~1h, renovado
  automaticamente pelo app) que autoriza a leitura e escrita numa planilha específica,
  usando a **Google Sheets API (v4)** diretamente via `fetch`.
- A planilha usada é fixa no código, identificada pelo seu ID:
  `1-1H2_kpa624M7v7Sfs3e8F2488gjMrrJ1D898CTHa9U`.
- Cada "tipo de dado" do app fica numa **aba separada** dentro dessa planilha, com o
  mesmo nome: `Caminhoes, Viagens, Vales, Boletos, Empresas, Fechamentos,
  DespesasVeiculo, TaxasPool, Motoristas, Contas, TrocasOleo, ServicosVeiculo,
  SemParar, Seguro, SemPararOutros, Config`.
- Quando algo é salvo, o app identifica **só a aba que realmente mudou** e reescreve
  apenas ela (não a planilha toda) — isso foi uma correção importante feita depois de
  um incidente em que uma gravação parcial deixou abas vazias.
- Quem tem acesso aos dados é controlado pelo **compartilhamento da planilha no
  Google Drive**, não pelo Client ID.

## Onde guardar isso no GitHub

Sugestão: dentro do mesmo repositório `controle-viagens`, uma pasta chamada
`source/` com estes três arquivos. O `index.html` publicado continua sozinho na raiz
do repositório — o GitHub Pages só usa o que está na raiz.
