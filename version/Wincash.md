# Wincash 3050
[Download](https://servidor.gsoft.com.br/wincash/3050/Wincash.exe)

### 3050.4 (21/12/2026)
* ``PR 2480``: Na atualização tributária em lote, processa os produtos em blocos e permite retomar a partir do bloco com falha; apresenta a relação de produtos ignorados.

### 3050.3 (21/12/2026)
* ``PR 2475``: Corrige o recálculo do custo de venda na aba de precificação externa.

### 3050.2 (21/12/2026)
* ``PR 2470``: Preserva a origem e os valores da formação de preço antiga ao reabrir o cadastro, evitando que a configuração fique inválida.

### 3050.1 (21/12/2026)
* ``PR 2412``: Atualiza para FortesReport a impressão do DANFE usado na NF-e Net, Nova Fatura e Formação de Preço — Lucro Real; a regressão de alguns fluxos de impressão ainda aguarda homologação.
* ``PR 2414``: Remove a importação local de XML da tela Nota Fiscal de Serviços; a consulta e as ações sobre notas já cadastradas continuam disponíveis.
* ``PR 2413``: Nova formação de preço no cadastro de produtos e na entrada de notas, habilitada por empresa; o fluxo anterior continua disponível.
* ``PR 2434``: Conciliação manual do estoque em lote, com escolha de data de corte e retomada após interrupção.

___

# Wincash 3033
[Download](https://servidor.gsoft.com.br/wincash/3033/Wincash.exe)

### 3034.1 (21/12/2026)
* Publicação da versão **3034.1** do Wincash.

### 3033.15 (21/12/2026)
* ``PR 2447``: Na formação de preço, consolida o custo por caixa e unidade e evita aplicar o mesmo desconto duas vezes.
* ``PR 2450``: Na baixa de requisições e reservas, corrige a conciliação de estoque e permite escolher uma data de corte até o último checkpoint.

### 3033.14 (15/12/2026)
* ``PR 2391``: Ao abrir o menu, usa o título em cache ou um padrão enquanto consulta o título online; atualiza quando recebe a resposta.
* ``PR 2390``: Atualiza o cálculo do custo no Balcão e na entrada de notas para considerar o desconto e a quantidade por caixa, evitando o uso de custo unitário desatualizado.

### 3033.12 (15/12/2026)
* ``PR 2388``: Corrige erros ao excluir ou alterar requisições e ao faturá-las, mantendo os itens acessíveis durante a baixa e o estorno.
* ``PR 2383``: Na entrada de notas, calcula o custo por caixa e por unidade com base nas quantidades informadas; ao transferir itens com desconto para uma requisição, preserva os valores bruto e líquido da linha selecionada.

### 3033.10 (15/12/2026)
* ``PR 2385``: Na baixa de estoque de requisições e na atualização de produtos da nota de entrada, evita erros ao processar os itens.

### 3033.9 (04/12/2026)
* ``PR 2329``: Na emissão de NFC-e pelo Wincash, prepara os títulos fiscais antes de gerar os dados de pagamento.
* ``PR 2330``: Registra a versão do executável no histórico e na auditoria de estoque.
* ``PR 2333``: Registra cada movimentação de estoque junto com a atualização do saldo, em uma única operação.

### 3033.8 (04/12/2026)
* ``PR 2053``: Corrige a atualização dos produtos durante a importação da NF de entrada e mantém o registro de falhas do processo.
* ``PR 2317``: Na recorrência diária de contas a pagar, evita títulos duplicados e repõe os vencimentos após as baixas.

### 3033.7 (02/12/2026)
* `PR 2307`: No **Ajuste de Preços**, corrige os reajustes em massa após filtros por setor, grupo ou fornecedor e alinha a atualização das tabelas de preço.
* `PR 2304`: Na importação de uma requisição aberta, mantém os produtos já incluídos mesmo se forem inativados depois; novos produtos continuam sujeitos à validação de atividade.

### 3033.6 (29/11/2026)
* ``PR 2239``: Na carga da balança, identifica produtos e dados inválidos antes de gerar os arquivos e informa como corrigir cada item.
* ``PR 2294``: Nova conciliação manual do histórico de estoque, com prévia, escolha da data de corte e retomada após interrupção.

### 3033.5 (29/11/2026)
* ``PR 2286``: O cancelamento de venda conclui o estorno mesmo quando o estoque permanece negativo; saídas que deixariam o saldo negativo continuam bloqueadas.
### 3033.4 (25/11/2026)
* ``PR 2267``: A autorização do supervisor para estoque negativo vale só para a venda atual; se a baixa falhar, o sistema interrompe o fluxo e alerta o usuário.

### 3033.3 (21/11/2026)
* ``PR 2218``: Na consulta de produtos (F9), o grid continua visível ao abrir o ajuste de estoque, facilitando conferir o produto selecionado.

### 3033.2 (18/11/2026)
* ``PR 2160``: No **Dashboard de Vendas**, as vendas passam a ser agrupadas por dia.

### 3033.1 (18/11/2026)
* ``PR 2124``: Correção nos relatórios de vendas.

___

# Wincash 3032
[Download](https://servidor.gsoft.com.br/wincash/3032/Wincash.exe)

### 3032.10 (17/11/2026)
* ``PR 2116``: No relatório **Vendas Detalhado** (Demonstrativo de Vendas), exibe a legenda **Emitido em:** com data e hora completa da emissão.

### 3032.9 (13/11/2026)
Não há alterações de usuário documentadas na **3032.8** (apenas build).

* ``PR 2074``: Correção no fechamento com **parcelas** — quando o valor restante é zero e as parcelas já estão corretas, o sistema não tenta gerar parcelas de novo nem exibe divergência enganosa.

### 3032.7 (10/11/2026)
Não há alterações de usuário documentadas na **3032.6** (build intermediário na mesma release).

* ``PR 2010``: Correção na **Geração de Boletos Bancários** — o filtro (F9) deixa de falhar quando o cedente ainda não tem configuração de boleto cadastrada.
* ``PR 2008``: Na **NF de entrada**, ao associar o item e abrir a consulta de produtos (Ctrl+F6), o código de barras pré-preenchido prioriza o **cEAN** e, se necessário, usa o **cEANTrib**.
* ``PR 2026``: Correção na conversão de **quantidades decimais** no **histórico de estoque**.

### 3032.5 (10/11/2026)
* ``PR 1997``: Correção na impressão do **orçamento** (modelo personalizado sem foto) — evita páginas quase vazias no meio da lista de itens.

### 3032.4 (05/11/2026)
* ``PR 1986``: Ao **gerar mensalidades**, o sistema cria a venda de competência (1º dia do mês de referência) e vincula o título, para a receita aparecer corretamente na **DRE**.

### 3032.3 (04/11/2026)
* ``PR 1966``: No **histórico de estoque**, a opção de ordenar (mais recente ou mais antigo primeiro) inverte só as linhas da página atual — a paginação continua sempre do movimento mais novo para o mais antigo.

### 3032.2 (30/10/2026)
* ``PR 1949``: No **histórico de estoque**, opção de ordenar do mais recente ou do mais antigo primeiro (a preferência fica salva).

### 3032.1 (29/10/2026)
* ``PR 1737``: Novo motor de **estoque** — saldo por loja e grade; na transferência **Depósito → Loja**, escolha da grade da loja do terminal; os movimentos passam a ser registrados pelo novo motor.
* ``PR 1905``: Correção no **ajuste em massa de custo** no cadastro de produtos — lista filtrada por setor/grupo e opções de manter margem ou preço voltam a funcionar corretamente.
* ``PR 1906``: Correção no **ajuste em massa de impostos** (ICMS, IPI, Frete, S.T. e Outros) no cadastro de produtos — recálculo de custo e preço alinhado ao cadastro individual.

___

# Wincash 3031
[Download](https://servidor.gsoft.com.br/wincash/3031/Wincash.exe)

### 3031.12 (27/10/2026)
* ``PR 1894``: Correção no modal de **faturas lançadas** — filtrar ou excluir itens da nota não interfere mais na atualização de produtos e estoque.

### 3031.11 (27/10/2026)
* ``PR 1888``: No **PDV**, volta a ser possível **alterar requisição (F2)** mesmo quando o estoque já estava reservado — ao fechar como venda, a reserva é estornada e a baixa ocorre na venda, como no Balcão Express.

### 3031.10 (23/10/2026)
Não há builds **3031.8** e **3031.9** nas releases (salto **3031.7 → 3031.10**).

* ``PR 1855``: Na emissão da **NFSe**, quando o portal está indisponível, o sistema exibe uma mensagem clara de serviço indisponível.
* ``PR 1853``: No **histórico de estoque**, a consulta pode ser **Por produto** ou **Geral** (filtro livre por descrição, com coluna **Produto**); nova coluna **Qtd. Mov.**, listagem do mais antigo para o mais recente e total das quantidades do período na barra de status.
* ``PR 1857``: Correção do **TEF crédito parcelado** no Balcão Express — todas as parcelas são geradas, com NSU, controle e autorização apenas na primeira; o fechamento com **TEF PIX** volta a gerar as parcelas. No **PDV**, o **Resumo de Caixa** fica no menu **Opções** (Ctrl+R) e imprime o movimento do caixa atual. No **Filtro Especial** da busca de vendas, o filtro por data e hora volta a encontrar as vendas. No fechamento com **cashback** ou crédito, a escolha do cliente não fica presa ao vendedor vinculado.

### 3031.7 (15/10/2026)
* ``PR 1748``: **Locação** separada por emitente (CNPJ) — ao incluir (F2), o usuário escolhe o emitente (automático quando há apenas um ativo) e cada emitente tem numeração própria de locações; a consulta (F3) ganha filtro e colunas de **Nº** e **Emitente**; a impressão traz os dados do emitente escolhido; a tela de locação fica oculta durante o fechamento (F9). Locações já existentes continuam sem emitente vinculado.
* ``PR 1823``: Na **Geração de Boletos Bancários**, ao gerar PDF (F4) com **Boletos Individuais**, uma mensagem informa a pasta onde os boletos foram salvos.

### 3031.6 (06/10/2026)
* ``PR 1751``: Correção do **estoque** no Balcão Express ao alterar uma requisição (F2) e gravar novamente (F9) — ao gravar como requisição, a reserva é refeita apenas para os itens atuais; ao fechar como venda, a baixa ocorre só na venda; ao gravar como orçamento, não há nova reserva.
* ``PR 1730``: Na **Movimentação Bancária**, a **transferência** (F4) de um crédito mantém a descrição original do lançamento, acrescida da conta de destino/origem, e já traz o valor preenchido; ao retransferir para outra conta, a descrição não se acumula; nova legenda no rodapé da tela (**G** - Grupo/plano de contas, **M** - Marcação, **T** - Pagamento, **R** - Baixa).
* ``PR 1733``: Correção na impressão do **orçamento** com **observação** muito longa — o texto é quebrado na largura do campo, a validade aparece logo abaixo e a moldura dos totais é exibida corretamente.
* ``PR 1736``: Em **Contas a Pagar**, novo filtro para contas **sem NF**.

### 3031.5 (02/10/2026)
* ``PR 1746``: Correção na consulta de **emitentes** por loja — passam a ser considerados apenas os emitentes **ativos**.

### 3031.4 (30/09/2026)
* ``PR 1741``: Melhorias no **Balcão Express** ao alterar requisição ou orçamento (F2) — ao fechar como venda, o estoque não é baixado em duplicidade e a requisição fica vinculada à venda; o orçamento alterado mantém o mesmo número; o F2 na aba **Orçamento** carrega os itens corretamente; o próximo orçamento não reaproveita o número já faturado; correção de acentuação nas mensagens.

### 3031.3 (30/09/2026)
Não há build **3031.2** nas releases (salto **3031.1 → 3031.3**).

* ``PR 1721``: Na geração de **mensalidades** com várias lojas, o usuário escolhe a **loja** dos títulos antes de gerar (cancelar interrompe a geração).
* ``PR 1717``: Correção de **faturamento duplicado de requisição** — falhas ao finalizar a requisição passam a ser informadas ao usuário.

### 3031.1 (28/09/2026)
* Publicação da linha **3031** do Wincash.

___

# Wincash 3030
[Download](https://servidor.gsoft.com.br/wincash/3030/Wincash.exe)

A numeração do Wincash passou da linha **3026** para a **3030** (não há versões 3027 a 3029 publicadas nas releases).

### 3030.10 (25/09/2026)
* ``PR 1704``: Correção de erro na **verificação de atualizações do banco de dados** ao abrir o Wincash.

### 3030.9 (23/09/2026)
* ``PR 1624``: **Cashback** com prazo de validade (dias) nas configurações; o saldo do cliente considera só créditos válidos, com expiração e estorno corretos.
* ``PR 1695``: Correção na **baixa de estoque** ao finalizar venda no Balcão Express a partir de requisição que já havia baixado estoque.

### 3030.8 (22/09/2026)
* ``PR 1670``: Correção do **número da requisição** no Balcão Express ao alterar orçamento com vários clientes.

### 3030.7 (21/09/2026)
* ``PR 1655``: Correção ao **alterar orçamento** no Balcão Express — os itens da requisição importada não desaparecem mais.

### 3030.6 (17/09/2026)
* ``PR 1635``: Exige **motivo ao cancelar item** no PDV (F5); novo relatório de **itens cancelados** em Dem. Vendas (com filtro por data/hora).

### 3030.5 (14/09/2026)
* ``PR 1625``: Na impressão A4 personalizada com **Não exibir desconto**, os totais ficam alinhados à direita sem o box de desconto; opção de ordenar os itens por descrição em ordem alfabética.

### 3030.4 (08/09/2026)
* ``PR 1578``: Correção no filtro por **marcas** na consulta de produtos.
* ``PR 1529``: Correção na exportação **Excel resumida** de Contas a Pagar com filtro por loja.

### 3030.3 (04/09/2026)
Não há build **3030.2** nas releases (salto **3030.1 → 3030.3**).

* ``PR 1515``: Correção no **DRE** — evita formas de pagamento duplicadas (TEF) quando a mesma forma existe com códigos distintos.

### 3030.1 (02/09/2026)
* ``PR 1458``: Correção na exibição da **classificação mercadológica** (setor/grupo/subgrupo) ao navegar entre produtos no cadastro.

___

# Wincash 3026
[Download](https://servidor.gsoft.com.br/wincash/3026/Wincash.exe)

### 3026.15 (28/08/2026)
Não há builds **3026.5** a **3026.14** nas releases (salto **3026.4 → 3026.15**).

* ``PR 1435``: Na impressão A4 personalizada (venda, orçamento, foto e requisição), oculta a coluna e o box de **desconto** quando a opção **Não exibir desconto** está ativa.

### 3026.4 (25/08/2026)
Não há builds **3026.2** e **3026.3** nas releases (salto **3026.1 → 3026.4**).

* ``PR 1388``: Na **NF de entrada**, ao replicar a formação de preço para itens da mesma linha, atualiza também as **tabelas de preço** (A–E) de todos os itens.
* ``PR 1359``: Correção ao gravar **informação nutricional** e informações extras no cadastro de produtos (aba Balança).
* ``PR 1343``: Mensagem clara ao faltar permissão para **emitir NFS-e** (deixa de parecer recusa de relatório).

### 3026.1 (20/08/2026)
* ``PR 1341``: Correção na emissão de **NFSe** — envia a loja correta (primeira loja cadastrada) quando o terminal está sem loja.
* ``PR 1261``: Aviso no **Balcão** quando a consulta por código de barras não encontra o produto.

___

# Wincash 3025
[Download](https://servidor.gsoft.com.br/wincash/3025/Wincash.exe)

### 3025.4 (14/08/2026)
* ``PR 1175``: Cadastro de **categorias de patrimônio** e ampliação da foto do bem ao clicar.
* ``PR 1173``: Correção na **impressão de departamentos** no Delivery — evita falha na impressão formatada; marca como impresso somente após sucesso.

### 3025.3 (13/08/2026)
* ``PR 1168``: Correção na aba de **configuração de boletos** no cadastro de cedente — grava ou atualiza conforme já existir configuração; seleção de pastas de remessa e retorno.
* ``PR 1155``: Correção na **Curva ABC de vendas** quando há custo ou totais zerados (evita erro de divisão por zero).

### 3025.1 (05/08/2026)
* ``PR 1099``: Correção na **comunicação com a Gsoft API** (porta, URL pública e encoding); campos **cTribNac** e **NCM/NBS** no formulário de NFSe.
* ``PR 1051``: Suporte a **CNPJ alfanumérico** no cadastro e na validação de documentos.

___

# Wincash 3024
[Download](https://servidor.gsoft.com.br/wincash/3024/Wincash.exe)

### 3024.4 (24/07/2026)
* ``PR 1026``: Melhorias no **manifesto e nota fiscal de entrada** — exige seleção da nota antes de baixar o XML; evita reimportar notas já inseridas; avisos para XML inválido ou incompleto.
* ``PR 967``: **Central de Pedidos iFood** — gestão de pedidos (confirmar, cancelar, despachar) pelo Wincash (**Ctrl+I**) ou portal web, com integração à Gsoft API.
* ``PR 1032``: Correção na **configuração de boletos por cedente** — impede configurações duplicadas e ajusta o tratamento de protesto/negativação.

### 3024.2 (20/07/2026)
* ``PR 1025``: Correção da **impressão duplicada** da promissória em bobina.

### 3024.1 (20/07/2026)
* ``PR 1016``: Correção do campo **Complemento do cardápio**, que estava marcado como obrigatório indevidamente.

___

# Wincash 3023
[Download](https://servidor.gsoft.com.br/wincash/3023/Wincash.exe)

### 3023.21 (17/07/2026)
* ``PR 1014``: Correções na **negociação de condição de pagamento** — validação de valores, parcelas e fluxo de fechamento da venda.

### 3023.20 (16/07/2026)
* ``PR 997``: Nova aba **Atendimento** no cadastro de produtos, com classificação para o cardápio digital e inclusão, alteração ou remoção da foto do produto.
* ``PR 1003``: Validação na geração de **remessas bancárias** — bloqueia boletos que já tiveram remessa gerada e registra gerações, bloqueios e erros para auditoria.

### 3023.19 (10/07/2026)
* ``PR 996``: Correção no **DRE** no modo caixa por pagamento — filtros e agrupamentos passam a usar **DataPagamento** em vez de data de emissão.

### 3023.18 (08/07/2026)
* ``PR 991``: Correção no **processamento de inventário** — leitura correta da quantidade atual com grade, fallback para estoque do cadastro e cálculo do ajuste.
* ``PR 969``: Correções no **Atualizador WC** — sincronização apenas quando ativo; tratamento de erros sem encerrar o sistema; corrige Access Violation e comparação de versão quando o atualizador está desativado.

### 3023.16 (02/07/2026)
* ``PR 968``: Correção na **atualização do banco** — o sistema não encerra mais automaticamente quando a migration falha (permite verificar o log e tentar novamente).

### 3023.15 (30/06/2026)
* ``PR 952``: Melhorias no **processamento de inventário** — barra de progresso com status, bloqueio ao fechar durante processamento, carregamento otimizado de lançamentos e recálculo de estoque por produto.

### 3023.14 (26/06/2026)
* ``PR 920``: **NFSe multi-emitente** — seleção do emitente ao emitir NFSe quando há mais de um cadastro; configuração **NFSe_Config** por emitente; DANFSe, e-mail e WhatsApp usam o emitente do título.
* ``PR 922``: Atualização da **cor do produto por validade** — opção em configurações, faixas de prazo (**DiasPrazo**) nas cores do produto e processamento automático de produtos vencidos.
<img height="600" alt="Produto vencimento" src="https://github.com/user-attachments/assets/e1a2bb8a-17b1-476b-8557-70e5196a8f36" />

* ``PR 923``: Correção na atualização de cor por validade quando a **cor manual** do produto está nula.

### 3023.13 (24/06/2026)
* ``PR 910``: Impressão do **DANFSe** (Documento Auxiliar da NFSe).
* ``PR 914``: Envio de **NFSe por e-mail e WhatsApp**.
* ``PR 916``: Integração do botão WhatsApp com a Gsoft API (remoção do fallback de impressão).
* ``PR 902``: Correção na geração de boleto em **Buscar Vendas** (lista vazia; referência do campo celular).

### 3023.12 (19/06/2026)
* ``PR 841``: Integração com **NFSe Nacional** — envio do payload para emissão via Gsoft API.
* ``PR 864``: Visualização e salvamento em PDF da **NFSe Nacional**.
* ``PR 873``: Cadastro de **terminal fiscal** (CodEmitente, série CF-e, função TOTEM).
* ``PR 874``: Correção do rótulo do **número de série** do terminal.
* ``PR 886``: Correção no **inventário mobile** (consulta ativa e tipo do parâmetro de itens).

### 3023.11 (12/06/2026)
* ``PR 858``: Correção na **carga MGV6** — atualização para o padrão oficial do ACBr (removida cópia desatualizada).

### 3023.10 (11/06/2026)
* ``PR 855``: Correção de **privilégio de tesouraria** no menu de suprimento.

### 3023.9 (10/06/2026)
* ``PR 846``: Correções em **saídas de caixa e contas a pagar** — remove integração do suprimento com contas a pagar; melhora impressão e auditoria.

### 3023.8 (10/06/2026)
* ``PR 831``: Melhorias no **relatório de ordem de serviço** — formatação de datas opcionais e exportação para Excel (por produtos/serviços e por etapa).
* ``PR 830``: Correção no **relatório de venda com itens** — evita duplicidade quando a venda possui mais de um registro na NFe_Cab.

### 3023.7 (03/06/2026)
* ``PR 833``: Correção no **inventário mobile** — estado da memória no FormCreate e fechamento da tela com ESC.

### 3023.6 (25/05/2026)
* ``PR 808``: Campo **Usuário de cadastro** no cadastro de clientes (CodUsuarioCadastro), exibindo quem cadastrou o cliente.
* ``PR 809``: Correção no **relatório de histórico de estoque** quando o código do produto é negativo.

### 3023.4 (22/05/2026)
* ``PR 805``: Atualização do **NumNF nos títulos** ao transmitir, cancelar ou excluir NF-e; mantém NumNF na baixa parcial; melhoria de performance no auditor.

### 3023.3 (15/05/2026)
* ``PR 777``: Correção no **DRE anual** (lógica SQL com data de emissão em CaixaPagamento e filtro por data de atualização; melhor tratamento multiloja).
* ``PR 783``: Integração de emissão de **NFC-e via Gsoft API**.
* ``PR 800``: Correção no **relatório de ordem de serviço** — conversão de data no filtro (evita erro "valor fora do intervalo" quando o dia é 13 ou superior).

### 3023.2 (06/05/2026)
* Revertida a melhoria na busca de requisição (``PR 772``).

### 3023.1 (05/05/2026)
* ``PR 759``: Correção na importação de inventário mobile.
* ``PR 762``: Correção de encoding no inventário.
* ``PR 763``: Login integrado com a Gsoft API.
* ``PR 771``: Impressão na bobina do **resumo detalhado do fechamento de caixa** (vendas, recebimentos e ajustes por operação).
* ``PR 773``: Correção no relatório Lista Geral de Produtos.

___

# Wincash 3022
[Download](https://servidor.gsoft.com.br/wincash/3022/Wincash.exe)

### 3022.8 (27/04/2026)
* ``PR 718``: Correção no relatório de produtos vendidos por classificação.
* ``PR 730`` / ``PR 731``: **Resumo de caixa** com detalhamento (fechamento de caixa).
* ``PR 745``: Cadastro de emitente ativo para NFC-e.
* ``PR 743``: Correção na devolução de consumidor final na saída.
* ``PR 751`` / ``PR 752``: Correções no cliente da Gsoft API (estabilidade e Access Violation).
* ``PR 753`` / ``PR 754``: Correções de **encoding** em Busca de Vendas e Reimpressão.
* ``PR 686``: Correção na impressão em bobina (nome da impressora).
* ``PR 690``: Correção na exportação MGV6.

### 3022.6 (10/04/2026)
* ``PR 677``: Correção de UF e município.
* ``PR 684``: Correção em migrations.

### 3022.4 (08/04/2026)
* ``PR 671``: Suporte a transações no banco.
* ``PR 673``: Correção quando grupo não está cadastrado.
* ``PR 675``: Correção na nota promissória.
* ``PR 676``: Correção na data de entrada.

### 3022.1 (06/04/2026)
* ``PR 661``: Correção na tela de senha (erro ao criar form / recurso DFM).
* ``PR 662``: Correção em migrations e ExecutaScripts.
* ``PR 663``: Correção na consulta e atualização de NCM.
* ``PR 423``: Permissão para **peso manual no PDV** (configuração por usuário).

___

# Wincash 3020
[Download](https://servidor.gsoft.com.br/wincash/3020/Wincash.exe)

### 3020.2 (25/03/2026)
* ``PR 616`` / ``PR 635``: Ajustes em ExecutaScripts.
* ``PR 632``: Impressão de carta com NCM e CST.
* ``PR 614``: Relatório de vendas detalhado por item passa a exibir número da NF-e da NFe_Cab quando não houver na venda.
* ``PR 574``: Destaque visual de **produtos vencidos** em requisição, orçamento e balcão express (Configurações > Produtos > Geral > Destacar produtos vencidos na busca de Req/Orc).
* ``PR 636``: Ajuste de layout na tela de encomenda.
* ``PR 633``: Ao alterar data de vencimento do lote, a cor do item volta ao padrão.

### 3020.1 (16/03/2026)
* ``PR 596``: Com "Não usar o gerenciador de impressão do Windows" ativo, promissória protestável **restante** imprime direto na bobina.
* ``PR 599``: Correção no relatório de histórico de estoque.
* ``PR 600``: Lançamento de operação de estoque pelo PDV.
* ``PR 586``: Permissão para **negociar condição** de pagamento.
* ``PR 581``: Parâmetro **açúcar adicionado** (PDV).
* ``PR 598``: Tratamento quando campo celular não é encontrado.
* ``PR 604``: Correção em migrations.
* ``PR 605``: Correção na consulta de produtos por código de barras.
* ``PR 601``: Correção no transmissor de NFSe.
* ``PR 589``: Relatório de nota de entrada com coluna de data de entrada e exportação para Excel.

___

# Wincash 3010
[Download](https://servidor.gsoft.com.br/wincash/3010/Wincash.exe)

### 3010.18 (05/03/2026)
* ``PR 587``: Correção de erro na abertura do cadastro de funcionários.
* ``PR 588``: Correção na impressão de saídas em bobina.

### 3010.16 (27/02/2026)
* ``PR 575``: Correção na consulta de **CEST** (tabela atualizada).
* ``PR 579``: Atualização do **ACBr** (compatibilidade com novos valores de CST e reforma tributária).

### 3010.15 (25/02/2026)
* ``PR 545`` / ``PR 546``: Adição do campo **Cargo** do funcionário (diferente do campo Função, que é controlado pelo sistema).
* ``PR 547``: Contas recorrentes passam a exibir e considerar **CodLoja** e **NomeLoja** (suporte multiloja).
* ``PR 550``: Ajuste nas contas a pagar no modo multiempresa.
* ``PR 560``: Inclusão dos campos de forma de pagamento **PIX, TRF, DBT e OUT** na nota fiscal de entrada (Contas a pagar).
* ``PR 549``: Correção do erro ao reimprimir cupom fiscal.
* ``PR 548``: Na **Dashboard > Orçamento/Requisição**, adicionada a coluna Código e possibilidade de exportar para Excel.
* ``PR 544``: Corrigida a sobreposição da descrição do item na OS: ao salvar pelo disquete, a descrição passa a aparecer corretamente no PDF.
* ``PR 567``: Correção no filtro de regras de tributação.

### 3010.13 (17/02/2026)
* ``PR 522``: Correção no envio de boleto via WhatsApp.
* ``PR 537``: Implementação das **vendas multiloja** (contas a pagar multiloja e DRE mensal multiloja).


### 3010.12 (10/02/2026)
* ``PR 520``: O campo **Observação do kit** foi ampliado de 120 para **1500 caracteres**.

### 3010.11 (10/02/2026)
* ``PR 504``: Na Ordem de Serviço, é possível definir um **funcionário responsável** por etapa.
* ``PR 508``: Quando "Exibir desconto da tabela de preço" está ativo, a impressão de requisição, orçamento e venda deixa de exibir acréscimo negativo; em caso de acréscimo no item, o valor cheio é exibido.
* ``PR 518``: Consulta **NCM e CEST** passa a exibir a descrição completa (melhoria visual para descrições longas).

### 3010.10 (06/02/2026)
* ``PR 512``: Correção relacionada a produtos com fotos (hotfix 3010.10).

### 3010.9 (01/02/2026)
* Correções de **encoding** na tela de fechamento do balcão express.

### 3010.8 (29/01/2026)
* ``PR 464``: Antes de emitir o cupom fiscal, o sistema verifica se o NFCeTop está em execução e, se não estiver, inicia o executável automaticamente.
* ``PR 497``: No cadastro de clientes, a aba **Histórico de Compras** passou a usar o número do cupom fiscal (NumCOO) correto, em vez de NumCF.
* ``PR 499``: O sistema passa a respeitar o parâmetro que define o limite de caracteres do código do produto (EAN-13 ou EAN-8) lido no PDV.

### 3010.5 (23/01/2026)
* ``PR 458``: Correção no campo observação (observação 2).
* ``PR 460``: No relatório Lista Geral de Produtos, é possível filtrar por produtos **Ativos**, **Inativos** ou **Todos**; o rótulo do checkbox foi ajustado para "Exibir Forn. Inativos".
* ``PR 441``: No balcão express, é possível **arrastar a janela** para outro monitor e **expandir com duplo clique**.
* ``PR 436``: Filtro por **centro de custo** no relatório Demonstrativo de Vendas > Vendas detalhado.
* ``PR 459``: Ajuste de altura dos componentes do menu.
* ``PR 422``: Dashboard de **Contas a Pagar e Contas a Receber** com filtro por período e emissão de relatórios; nova configuração no Financeiro para uso de Centro de Custo (obrigatório na finalização da venda quando ativo).
* ``PR 467``: Correção no acréscimo no fechamento da venda.
* ``PR 471``: Controle de **data de validade** do produto.
* ``PR 466``: Correção de tipo do campo (exibição do plano de contas na descrição da movimentação bancária).
* ``PR 473``: Ajuste na impressão da requisição (validação do tamanho do texto no band, evitando quebra indevida).
* ``PR 465``: Correção da lógica de seleção de loja no relatório (retorno ao comportamento correto).

### 3010.4 (16/01/2026)
* ``PR 458``: Correção no campo observação 2.
* ``PR 460``: Relatório Lista Geral — filtro por produtos Ativos/Inativos/Todos e rótulo "Exibir Forn. Inativos".
* ``PR 441``: Balcão express — arrastar janela para outro monitor e expandir com duplo clique.
* ``PR 436``: Filtro por centro de custo no Demonstrativo de Vendas > Vendas detalhado.
* ``PR 459``: Ajuste de altura dos componentes do menu.
* ``PR 422``: Dashboard Contas a Pagar/Receber com filtro por período, relatórios e opção de Centro de Custo no Financeiro.

### 3010.3 (14/01/2026)
* ``PR 455``: Correção no **relatório de caixa**.

### 3010.2 (13/01/2026)
* ``PR 449`` : Observação do kit agora sai na impressão : formulario inteiro (segunda opção). 
  
### 3010.1 (12/01/2026)
* ``PR 447`` : Implementação de um utilitário para melhorar a visão dos parâmetros de conexão do Wincash com o SQL Server. Como verificar: Abra o Wincash > Aba Wincash > 2 cliques em uma área vazia.
  <img width="1850" src="https://github.com/user-attachments/assets/0cc28447-7eab-4313-8035-7e0e068b1b86" />

  


# Wincash 3006
[Download](https://servidor.gsoft.com.br/wincash/3006/Wincash.exe)

### 3006.3 (05/01/2026)
* ``PR 442`` : Correção de conexao que ficou ativa na tbTabPrecos.

* ``PR 443``: Foi adicionado a ExecutaScripts 3006

### 3006.1 (02/01/2026)
* ``PR 439`` : Build para nova versão 3006.1

# Wincash 3005
[Download](https://servidor.gsoft.com.br/wincash/3005/Wincash.exe)

### 3005.4 (30/12/2025)
* ``PR 431 ``: Foi adicionado uma validação se a balança no PDV está ativada antes de setar o campo EdQtd para o mesmo valor de EPeso

### 3005.3 (26/12/2025)
* ``PR 421``: Foi feita uma correção ao exportar os dados da Curva ABC de Vendas. Agora no arquivo excel reflete exatamente os campos que aparecem no relatório.

### 3005.2 (11/12/2025)
* ``PR 418``: Criado uma opção para não agrupar os itens no cupom de venda. Para utilizar basta ativar a opção em Configurações do Sistema > PDV > Não agrupar itens do cupom de venda

  <img width="622" alt="image" src="https://github.com/user-attachments/assets/38353940-daba-4b79-bc20-deb6948a43b5" />
  
### 3005.1 (11/12/2025)
* ``Ticket 9443``: Agora é possível visualizar no auditor do sistema quando uma operação de estoque é inserida, processada, desprocessada e excluída.
  <img width="1540" alt="image" src="https://github.com/user-attachments/assets/40c8bf05-f441-4836-bc57-738708074887" />

* ``Ticket 9442``: Agora é possível adicionar ou editar observações nos Kits. Para isso, siga estes passos: Selecionar o Kit e pressione o Enter > Clique em Alterar para Incluir uma nova observação ou editar existencia. > Após ajustar o texto, cliquem e Gravar para salvar alterações.
  <img width="1073"  alt="image" src="https://github.com/user-attachments/assets/19a57867-e06d-49d0-ae7f-a768570d8132" />

* ``Ticket 9440`` : Corrigida divergência no relatório “Análise de Motivo de Perdas”, que apresentava valores diferentes do relatório “Volume de Itens Perdidos”.

* ``PR 403`` : Relatório de Vendas Sem Cupom. Como acessar: Aba Relatorios > Fiscal > Vendas sem Cupom.
  <img width="1032"  alt="image" src="https://github.com/user-attachments/assets/477cb176-a6f6-4885-9426-c82aa99c595e" />

* ``Ticket 9420``: Corrigido o cálculo de ICMS na formação de preço externa, garantindo que os produtos e suas tabelas de preço sejam atualizados com os valores corretos.
  <img width="1037" alt="image" src="https://github.com/user-attachments/assets/2ff3cd05-7350-4e71-a667-b6f2c657b539" />

* ``PR 393`` : Corrigido a performance do LogTracer para evitar erros e padronizar o modelo de escrita dos logs.


# Wincash 3004
[Download](https://servidor.gsoft.com.br/wincash/3004/Wincash.exe)

### 3004.1 (28/11/2025)
* ``PR 389``: Correção da tela de fluxo de orçamentos que não abria caso não tivesse nenhum fluxo criado ainda.

*  ``PR 390``: Agora no fluxo de orçamentos, o sistema busca o vendedor pelo campo correto, garantindo que nome e informações exibidas estejam consistentes com o cadastro. 
  
* ``PR 394``: removido filtro de paginação no fluxo de orçamentos.
  
* ``Ticket 9435``: Agora, no relatório de estoque, o sistema aceita busca parcial, permitindo localizar resultados mesmo com parte do texto.
Antes, o filtro exigia que a operação fosse digitada exatamente como registrada.
  
* ``Ticket 9433``: Agora é possível filtrar por data no relatório de Cashback, caso nenhuma data seja informada, o sistema trará todos os registros.
  
  <img width="830" alt="image" src="https://github.com/user-attachments/assets/96b69c62-7e6e-4a31-907a-8e5764b837ee" />

* ``Ticket 9436``: Agora o sistema permite definir um limite específico de paginação nas configurações do sistema em: Produtos > Geral > Limite paginação histórico estoque.
  Esse valor é utilizado na paginação do Histórico de Estoque, garantindo mais controle sobre a performance e a quantidade de registros exibidos por vez. Por padrão, o sistema já vem configurado com o limite de 50 registros, mas você pode ajustar esse número conforme a sua necessidade diretamente nas configurações.
  
* ``PR 400``: Removido um cursor que executava rotinas de banco ao iniciar o sistema. A mudança melhora o desempenho e evita operações não necessárias.

### 3003.8 (19/11/2025)
* ``PR 386``: Corrigida arquivo INI da Api. A seção utilizada no arquivo INI mudou de REDE para INTEGRACAO.

### 3003.7 (18/11/2025)
* ``Ticket 9423``: Curva ABC agora contempla novo filtro, para trazer apenas os produtos com vinculo ao devlivery.
  
  <img width="1061" alt="image" src="https://github.com/user-attachments/assets/f4521c6d-c759-47bb-976d-4fcc430f56db" />
 
* ``Ticket 9427``: Agora o sistema valida o nome e a razão social do cliente para não permitir '\'.
Feito para evitar erros na geração de boleto de :
Erro ao gerar Boleto!, Cannot create file "C:\GSOFT\Wincash\Boletos FA EQUIPAMENTOS E MATERIAIS DE SEGURANCA LTDA\FA EQUIPAM - CONSORCIO EDECONSIL\JCGONTIJO - 12 - 2025 - 1201.pdf". O sistema não pode encontrar o caminho especifico.
  
* ``Ticket 9430``: Os valores do relatório de vendas semanal em: Relatórios > Dem. de Vendas > Relatórios de vendas semanal. Agora refletem exatamente o total vendido em cada dia da semana, mesmo em períodos longos. Relatório mais confiável para análise e tomada de decisão.

* ``Ticket 9421``: Agora é possível filtrar os produtos com ou sem classificação fiscal a fim de facilitar a manutenabilidade através do relatório por Excel.
Para utilizar a funcionalidade é necessário ativar nas permissões do usuário em Relatórios > Produtos > Por Classificação Fiscal.
O Relatório se encontra na aba: Relatórios > Produtos > Produtos - Classificação Fiscal.

  <img width="990"  alt="image" src="https://github.com/user-attachments/assets/e56a4887-400e-4781-b493-8d8b9eb95dbe" />

* ``PR 382``: Criada permissão de usuário na aba de vendas para permitir acesso ao fluxo de orçamentos

### 3003.6 (14/11/2025)
* ``PR 376``: Corrigida lógica da promissória para não exibir mensagem se o recurso não estiver habilitado.

### 3003.5 (12/11/2025)
* ``PR 368``: Agora o 'OK' da tela de aviso da licença funciona corretamente fechando a tela.
* ``PR 368``: Adicionado logs no manifesto.
* ``Ticket 9393``: Agora, ao desfazer uma nota de entrada como uso e consumo, o estoque não será ajustado. Lembre-se que para funcionar corretamente é necessário ativar o parâmetro nas configurações:

  <img width="474" alt="image" src="https://github.com/user-attachments/assets/f090c054-ff8b-4953-a881-451ff979444a" />


### 3003.4 (05/11/2025)
* ``Ticket 9411``: Corrigido erro de estouro aritmético ao imprimir orçamentos, ajustando os campos e cálculos do DataSet para garantir maior estabilidade e precisão nos valores.
* ``PR 351``: Log no NFCeTop passa a ser obrigatório para maior controle.
* ``PR 352``: Adicionado log para exclusão de cupons e reorganização do script, garantindo melhor rastreabilidade e manutenção do código.
* ``PR 338``: Adicionada integração com ActiveX para a thread de inutilização e implementação do salvamento automático do XML de inutilização no log, além de melhorias de limpeza de memória e organização do código para maior estabilidade.
* ``PR 348``: Refatoração do módulo Orçamentos Fluxo, com inclusão de interfaces e classes, para acesso a dados, aprimoramento do serviço e atualização dos registros de dependência.
* ``PR 353``: Criada config para definir se o apiClient está ativo ou não
* ``PR 355``: Implementadas melhorias na emissão da NFC-e, incluindo checagem automática na SEFAZ para evitar duplicidades, exclusão protegida apenas para cupons rejeitados, mensagens mais claras de erro de NCM e maior estabilidade em falhas de retorno, além da correção de acentuação em relatórios e telas.

### 3003.3 (04/11/2025)
* ``PR 349``: Correção Access Violation ao abrir o sistema.

### 3003.2 (03/11/2025)
* ``PR 344``: Correções e melhorias no módulo de orçamentos, incluindo ajuste no campo ApenasDiasUteis, busca filtrada apenas por orçamentos, centralização de threads e reprocessamento automático ao sair da tela de fluxo.
* ``PR 345``: correções em buscas e threads, ajustes nos campos de configuração da API e melhoria no reprocessamento automático ao sair da tela de fluxo.

### 3003.1 (03/11/2025)
* ``PR 336``: Correção do erro que fazia alguns itens ficarem com valores zerados durante o fechamento no balcão express.
  
### ``Ticket 9376``: Fluxo de Orçamentos : Agora você consegue controlar melhor o ciclo de vida dos seus orçamentos.
- Ao abrir um orçamento, ele entra automaticamente na **etapa de prioridade 1**.  
- Conforme os dias passam, o sistema **move o orçamento para as próximas etapas**, de acordo com a quantidade de dias definida em cada card.  
- Assim, você visualiza facilmente o que está em aberto, em contato, em negociação, SAC etc.
<img src="https://github.com/user-attachments/assets/c10180cf-8d13-45bb-99a3-c485525fc86b" width="700" />

---

## Como configurar o Fluxo de Orçamentos

1. Acesse:  
   **Buscar Requisição / Orçamentos > Orçamento > Opções > Gerenciar Fluxo de Orçamentos**
2. Crie as **etapas (cards)**.
3. Defina a **quantidade de dias** que cada orçamento pode permanecer em cada etapa.
4. Salve.  
   A partir disso, o sistema organizará automaticamente os orçamentos nessas colunas.

---

## Configuração da Gsoft API (obrigatória)

No sistema:

1. Vá em **Configuração do Sistema > Integração > Geral > Gsoft API**.
2. Configure:

   - **Path do executável**  
     Caminho completo do `GsoftApiGUI.exe`.

     Estrutura recomendada da pasta da API:
     - `C:\GSOFT\GsoftApi\GsoftApiGUI.exe`
     - `C:\GSOFT\GsoftApi\WebView\` (arquivos da interface)
     - `C:\GSOFT\GsoftApi\Logs\`
     - `C:\GSOFT\GsoftApi\config.ini`

   - **Porta**  
     Sugestão: `12100` (ou outra porta livre).

   - **Host**  
     Normalmente: `localhost`.

Após configurado, o **GsoftApiGUI.exe é iniciado junto com o sistema principal** e permanece **na bandeja do Windows**, garantindo a integração necessária para o Fluxo de Orçamentos.

<img src="https://github.com/user-attachments/assets/94a7e5b5-fa00-4f5c-9ded-f3ace402ffd8" width="700" />

---

## Relatório de Fluxo de Orçamentos

Para acompanhar os resultados:

1. Acesse:  
   **Relatórios > Dem. de Vendas > Orçamentos - Etapas**
2. Filtre por **período** e **etapa**.
3. Visualize:
   - Quantidade de orçamentos
   - Soma total
   - Ticket médio
   - Lista detalhada por código, emissão, cliente, vendedor, etapa e valor
4. Exporte os dados em **CSV** ou **PDF** quando necessário.
 
<img src="https://github.com/user-attachments/assets/f06778d5-0d50-4ed4-880a-c0dccf24428b" width="700"/>

---

* ``Ticket 9407``: Agora quando houver falha no envio será criada uma lista de transmissão com os números que não foram enviados com sucesso.
Além disso foi implementado o botão de excluir na lista de transmissão.
<img width="1280" height="408" alt="image" src="https://github.com/user-attachments/assets/8fa6b9e4-8e86-4893-8747-8406615a899a" />
<img width="1017" height="266" alt="image" src="https://github.com/user-attachments/assets/3b4e89b4-d42e-4c7d-ab4d-a9b93d2dfdbf" />

* ``PR 335``: Ajuste manual de estoque com proteção a números exorbitantes.
* ``PR 341``: integração da chamada da API na abertura do balcão e ajustes gerais de estabilidade e validação nas telas do sistema.

### 3002.12 (29/10/2025)
* ``PR 328``: Adicionado SIGEM ao projeto de desenvolvimento.
* ``Ticket 9399``: Agora é possível consultar OS através do modelo.
  <img width="767" height="422" alt="image" src="https://github.com/user-attachments/assets/ad590c0e-de82-4dc6-8c8c-2700ef18dada" />

* ``Ticket 9402``: Criado parâmetro para não permitir a busca do produto por Código de barras na NFe de Entrada.
  <img width="632" height="795" alt="image" src="https://github.com/user-attachments/assets/cbf48cb4-9649-46ed-96c4-97c96bcb2da1" />

* ``PR 331``: Ajuste do campo PrecoVenda de Float para Decimal(18,2).

### 3002.11 (27/10/2025)
* ``PR 321``: Correção no cálculo do PIS e da COFINS, ajustando as alíquotas para serem divididas por 100 (ex.: 3% → 0,03 e 0,65% → 0,0065), garantindo compatibilidade com o cálculo feito pelo SAT.

### ``Ticket 9387``: Desmembramento de Produtos: Este recurso permite realizar o **desmembramento de produtos** diretamente no módulo de **Operações de Estoque**, possibilitando dividir um produto principal em produtos derivados, controlando **quantidade**, **perda**, **aproveitamento** e **rendimento**.  

A funcionalidade também mantém um **histórico detalhado** de todas as operações realizadas, permitindo auditoria completa dos desmembramentos efetuados no sistema.  

---

#### ⚙️ Localização no Sistema  

**Caminho:**  
```
Estoque → Operações de Estoque → Desmembramento de Produto
```

A tela principal é dividida em **duas abas**:

- 🧾 **Desmembramento** — utilizada para cadastrar, alterar e processar os desmembramentos ativos.  
- 📜 **Histórico** — utilizada para consultar operações já processadas e desprocessar quando necessário.  

---

#### 🪶 Aba: Desmembramento  

Nesta aba, o usuário pode **incluir, editar e processar** o desmembramento de produtos.

### 🔢 Campos Principais  

| Campo | Descrição |
|-------|------------|
| **Margem de quebra** | Percentual de perda esperada |
| **Peso Final** | Quantidade resultante após a margem |
| **Produto a desmembrar** | Produto principal que será dividido |
| **Produto desmembrado** | Itens derivados após o desmembramento |
| **Tipo Quant.** | Define se a quantidade é percentual (%) ou absoluta |
| **Perda** | Indica se o item é perda no processo |
| **Botão “Processar”** | Finaliza e grava o desmembramento lançando no histórico do estoque de cada item |
| **Data** | Data da operação |

---

#### 📜 Aba: Histórico  

Permite visualizar todos os desmembramentos já processados e desprocessados.
Desmembramentos desprocessados ficam sem a flag no campo Ativo

##### 🔍 Recursos Disponíveis  

- **Filtro por período** (data inicial e final)  
- **Listagem de operações:**  
  - Código  
  - Ativo
  - Produto  
  - Descrição  
  - Unidade  
  - Data  
  - Quantidade e perda  
- **Itens vinculados:** exibe os produtos gerados no desmembramento  
- **Desprocessar:** reverte o desmembramento e restaura o produto original  

---

#### ✅ Regras e Validações  

- Impede cadastrar **mais de um desmembramento ativo** para o mesmo produto (`Ativo = 1`).  
- Bloqueia a gravação caso a **soma das quantidades dos itens** ultrapasse o **peso final**.  
- Recalcula automaticamente as **quantidades e percentuais** quando a margem ou o peso são alterados.  
- O campo **Perda** é utilizado no cálculo de rendimento e aproveitamento.  

---

#### 🔄 Processamento Automático  

Durante o processamento do desmembramento:  

1. O sistema calcula o **peso final** com base na margem de quebra.  
2. Os **itens derivados** têm suas quantidades e percentuais recalculados automaticamente.  
3. O **histórico é atualizado** com o registro completo da operação.

---

* ``PR 317``: Legenda com o significado das siglas no grid.
 <img width="1055" height="757" alt="image" src="https://github.com/user-attachments/assets/481a917a-217b-4089-bc8e-539cfdb70219" />

* ``PR 320``: Criada a classe uExcel para permitir exportar os relatórios do NFeTop para Excel. 
* ``Ticket 9384``: Validação no campo de quantidade no balcão express para não permitir valores incoerentes.
<img width="800" alt="image" src="https://github.com/user-attachments/assets/954701f4-331c-4ce9-9eea-fdeccb524cc8" />

* ``PR 323``: Ajustada validação no campo qtde no ajuste manual do estoque.

### 3002.10 (22/10/2025)
* ``Ticket 9386``: Ajustada a validação da alíquota de ICMS para permitir o uso de alíquotas diferentes da alíquota interna.
*  ``Ticket 9389``: Durante a emissão do cupom, se acontecer algum erro, o sistema marca automaticamente a operação como “Erro”. Assim, o cupom é salvo apenas como “Gerado” e não é vinculado à venda.
*  ``Ticket 9272``: Adicionado botão para apagar o NumCOO com validação de cupons transmitidos e senha do dia, além do aumento no tamanho dos campos nProt e NumCOO.
  <img width="1031" height="320" alt="image" src="https://github.com/user-attachments/assets/a65eb1f6-b6f7-4663-a343-2525b7586c03" />


### 3002.9 (21/10/2025)
* ``Ticket 9386``: Removida a mensagem “Alíquota de ICMS inválida!” que impedia o cadastro de produtos com alíquota de 12%, mesmo quando já existia uma alíquota de 18% configurada para a UF da empresa.

### 3002.8 (17/10/2025)
* ``Ticket 9382``: Removida a conversão de texto UTF8 para ANSI no método de resposta, evitando erros de tipo (“invalid typecast”). Ajustado validação de licença na API para maior estabilidade.
* ``PR 312``: Melhoria e correções gerais na integração com a plataforma NAU.

### 3002.7 (16/10/2025)
* ``Ticket 9381``: DRE - Otimização: removida uma junção desnecessária na consulta de vendas, melhorando o desempenho. Adicionado indicador de atividade e otimizada a impressão de vendas, tornando o processo mais claro e rápido.

* ``Ticket 9380``: Tela de inicialização (splash) agora esconde corretamente durante o carregamento.

* ``Ticket 9378``: Agora no relatório de contas a receber é possível filtrar por notas com e sem NFe.
  <img width="1033" height="748" alt="image" src="https://github.com/user-attachments/assets/d2949e56-35ad-4175-9a2c-69e2b65aa2a1" />

* ``Ticket 9377``: Campo de desconto e acréscimo da forma de pagamento funciona corretamente no fechamento da venda.

* ``PR 304``: NFCeTop verifica a cada 2 minutos se existe uma instância do NFCeTo rodando, caso não encontre o sistema é encerrado automaticamente. Além disso, foi implementado a tela de senha do dia ao clicar na aba Configuração.
* ``Ticket 9373``: Atualizado o campo da formação de preço de 'ICMS sobre Vendas %' para 'DAS %'. Padronização de acordo com o cadastro dos produtos.

### 3002.6 (13/10/2025)
* ``PR 296``: Implementação de funcionalidades do lucro real - multitributação no produto, regras cst 10 e 70, entrada de notas com vinculo correto às regras tributárias, cadastro fiscal mais seguro, correções de estabilidade em geral.  

### 3002.5 (10/10/2025)
* Agora é possível realizar o filtro do relatório de contas a pagar por NFe ou NF(nota não fiscal).
<img height="250" alt="image" src="https://github.com/user-attachments/assets/d822ae2d-b02f-49d3-831d-56b71da4d011" />

### 3002.4 (09/10/2025)
* ``Ticket 9373``: Multi Loja - A lógica de filtragem por loja na tela de vendas foi simplificada, tornando o carregamento das informações mais rápido e estável.
* ``Ticket 9305``: Ao vincular um produto novo a um produto já existente no cadastro durante o lançamento da nota fiscal de entrada, a barra de busca é preenchida automaticamento com codigo de barras da nota fiscal.

### 3002.3 (07/10/2025)
* ``PR 282``: Ajuste de classe ACBr.
* ``PR 283``: Ajustada a forma como o sistema busca as informações dos títulos da nota fiscal, deixando o processo mais rápido e estável e atualização ACBr.

___

# Wincash 3001
[Download](https://servidor.gsoft.com.br/wincash/3001/Wincash.exe)

### 3001.12 (07/10/2025)
* ``PR 271``: Filtro de títulos recebidos considera flag para filtrar os inativos. O padrão traz apenas os ativos.
  
* ``Ticket 9357``: Movimentação bancária agora registra o detalhe da forma de pagamento baixada ou da venda realizada.
 <img width="1030" height="377" alt="image" src="https://github.com/user-attachments/assets/5223db1a-ffdd-44ac-84c8-ef1f482704f5" />


* ``Ticket 9363``: Adicionado campo previsão na OS.
 <img width="750" height="343" alt="image" src="https://github.com/user-attachments/assets/178a6d1f-60f7-45df-b39f-cd52ecb5234b" />


* ``PR 275``: Relatório de NFe agora permite a busca de numerações inutilizadas.
 <img width="1033" height="418" alt="image" src="https://github.com/user-attachments/assets/73c045fc-559b-42a2-ae39-a8e280b43a82" />


* ``Ticket 9371``: Melhora na inserção de títulos na NFe, evitando duplicatas ao adicionar registros já existentes.
* ``Ticket 9370``: Relatório de contas a receber geral agora exibe a coluna destino, em que mostra qual banco foi realizada a baixa.
   <img width="1034" height="742" alt="image" src="https://github.com/user-attachments/assets/03019c79-2a65-4579-a1d0-e0f0939f7b10" />

### 3001.11 (25/09/2025)
* ``PR 267``: Implementação da lista de transmissão, adição dos contatos dos dependentes do cliente.
* ``PR 269/270`` Correções visuais na central do Whatsapp.

### 3001.10 (19/09/2025) 
* Correção importante nos parâmetros da Nota Promissória
  * **Emite nota promissória na venda a prazo**: Imprime a nota promissória padrão do sistema **sem validade jurídica**.
    * O comportamento do sistema muda caso o usuário selecione o Formato de Impressão **Bobina** ou **Carta**.
  * **Promissória protestável (restante) - bobina**: Imprime os títulos restantes a serem pagos na impressora de bobina.
  * **Promissória protestável (por título) - carta**: Imprime os títulos em formato de impressão A4.
<img width="975" height="360" alt="image" src="https://github.com/user-attachments/assets/87443e80-7b6c-4210-be6c-79b26f6dea63" />

### 3001.9 (19/09/2025)
* Nota Promissória agora imprime novamente direto na bobina.

### 3001.8 (17/09/2025)
* Download automático das dependências necessárias para o Wincash (WebView2Loader.dll e dll-papel-parede.zip).
* Locação: Correção no salvamento de observação.
* Corrigido erro na baixa de títulos por grupo

### 3001.7 (15/09/2025)
* Correção no avanço para a próxima página na impressão de requisição.
* Foi criado um relatório de Cashback disponível em: Relatórios > Clientes > Cashback
* Criado ralatório diário de vendas por produto e classificação mercadológica disponível em: Relatórios > Dem. de Vendas > Análise Diária de Vendas por Produto.

### 3001.6 (12/09/2025)
- Corrigido a busca de produtos por Código de Barras no PDV.

### 3001.5 (10/09/2025)
- Adicionado na locação o campo de Retenção que faz o calculo automático baseado na porcentagem informada.

### 3001.4 (10/09/2025)
- Remoção do parâmetro CodLoja ao buscar clientes.
- Na descrição no produto agora é possível manter caracteres especiais. 
  Para utilizar basta ativar a configuração em: Produtos > Geral > "Manter caractere especial". 

- Ao lançar um inventário o valor do estoque será baseado na tabela mc_produtoslojas de acordo com o terminal em que o usuário estiver logado.
- Descontinuado o padrão antigo de impressão da promissória.
  - Quando “Emitir nota promissória na venda a prazo” estiver ativado → imprime A4, 1 promissória por parcela.
  - Quando “Promissória protestável – bobina” estiver ativado → imprime bobina, 1 promissória única com valor total. 

- Agora é possível visualizar os caixas fechados por loja, quando o modo multi empresa está ativado. 

### 3001.3 (08/09/2025)
- Agora é realizado o lançamento na NFe_Titulos ao faturar uma requisição.

### 3001.2 (06/09/2025)
- Correção consulta de clientes quando Multi Lojas.

### 3001.1 (03/09/2025)
- Removido verificação do executável Notificacao_Wincash.
- Correção das requisições que vinham com ValorBruto = 0 e que ao serem importados no PDV geravam um acréscimo no fechamento da venda.
- Novo relatório de Análise de Rentabilidade. O recurso encontra-se em: Relatórios > Produtos > Análise de Rentabilidade.
- Novo filtro por empresa na nota fiscal de entrada.
- Adicionado campo para visualizar o ticket médio no relatório de venda bruta.
- Agora os itens da Dashboard de Produtos a vencer trará apenas os itens com data de validade válida.
- Corrigido relatório de Venda Bruta por Período, removido multi-lojas.
- Config para possibilitar exportação de relatórios em Excel no formato XLS.  
  Recurso econtra-se nas configurações do sistema na aba: Outros > 'Excel - exportar em formato XLS'.

- Corrigido a concatenação do slogan na impressão de vendas.
- Atualização nas criações de campos (GExcScripts).
- Nova configuração para não manter o desconto ao alterar uma requisição.
  O parâmetro encontra-se nas configurações do sistema em: Balcão Express > Não manter desconto ao alterar a requisição (3ª coluna).

- Papel de parede do balcão express agora é personalizável.
- Filtro do relatório Demonstrativo de Venda na opção por forma de pagamento ajustado.
- Agora é possível realizar a impressão do extrato de vale compras e também a impressão de crédito antecipado.
O recurso se encontra em Clientes > Histórico de Crédito > Vale-Compras.
  
  Modelo EXTRATO DE VALE COMPRAS:

  <img height="300" alt="image" src="https://github.com/user-attachments/assets/58b390cf-bf1a-43bb-a41c-68a6584c1a49" />

  Modelo CRÉDITO ANTECIPADO:
  
  <img height="300" alt="image" src="https://github.com/user-attachments/assets/25585256-7466-428f-8705-9c3bf624011c" />
 
  Para utilizar a impressão de Crédito Antecipado basta ir na aba Vendas > Vale-Compras. Aqui é possível realizar ambas impressões.
  <img height="300" alt="image" src="https://github.com/user-attachments/assets/cd3d9af3-6aec-4f12-9303-5bf8794f70b8" />

- Correção do erro no contas a receber de insert vazio quando clica no campo NumNFe e sai do campo com erro quando não tem nenhum registro de título aberto.

___

# Wincash 3000
[Download](https://servidor.gsoft.com.br/wincash/3000/Wincash.exe)

### 3000.17 (29/08/2025)
- Ajusta filtro de multi empresas na consulta de contas recorrentes

### 3000.16 (28/08/2025)
- Impressão da requisição voltou a imprimir todas as folhas do documento sem a necessidade de ação do usuário.

### 3000.15 (26/08/2025)
- Exibir a cor dos produtos na nova exportação via Excel.
- Correção na alteração de requisição marcada como perdida.
- Criada configuração "Não consultar lote ao buscar produto".
- Agora o sistema não exibe mais a janela de lote se não houver estoque.
- Correção no erro "Access violation" ao salvar produto pelo atalho F7 quando o mesmo possui tabela de preços.
- Correção do erro ao salvar nota no manifesto pelo botão "Efetuar Entrada - F2" sem manifestar antes.
- Correção na mudança automática do relógio no sistema virtualizado.

### 3000.14 (25/08/2025)
- Alteração do rótulo ICMS para DAS quando a empresa é do Simples Nacional.
- Correção na formatação da impressão de Requisição.
- Criado parâmetro para habilitar o módulo Pet (em desenvolvimento).
- Correção no sistema novo de chave.
- Correção visual na Observação Personalizada.
- Adicionada funcionalidade da configuração "Exibir Desconto da Tabela de Preços" para a impressão da Requisição.
- Correção visual na impressão do orçamento.

### 3000.13 (21/08/2025)
- Novo recurso de para manter o Frete e/ou Substituição Tributária predefinidas no cadastro do produto ao invés de puxar os dados da nota do fornecedor.
- Refatoração na tela de lançamento de Observação Personalizada.
- Criado parâmetro para permitir que o usuário opte por utilizar a versão antiga da exportação para Excel.
- Correção de mensagem de erro na abertura do sistema.
- Correção no posicionamente dos dados do cliente ao enviar Orçamento via Whatsapp.
- Correção na impressão da nota promissória com validade jurídica.

### 3000.11 (19/08/2025)

**Adaptações para o modo Multi Empresa:**
- Relatório de Venda Bruta
- Relatório de Clientes

**Demais alterações:**
- Refatoração da impressão de nota promissória com validade jurídica.

### 3000.10 (19/08/2025)
- Novo relatório de Análise de Rentabilidade.
- Novo recurso de Observação Personalizada no Balcão Express.

### 3000.9 (15/08/2025)

**Adaptações para o modo Multi Empresa:**
- Filtro de cedente e remessa
- Contas a Pagar por Recorrência
- Vínculo entre formas de pagamento e contas bancárias

**Demais alterações:**
- Refatoração do Filtro Especial na tela de Busca de Vendas.
- Refatoração da Central de Comunicação (Whatsapp).

### 3000.8 (15/08/2025)

**Adaptações para o modo Multi Empresa:**
- Parcelamento de Contas a Pagar
- Histórico do estoque agora só exibe o da loja vinculada ao terminal do usuário.
- Nota Fiscal de Entrada: lançamento no estoque com o clique do botão direito do mouse.

### 3000.7 (14/08/2025)
- Correção no filtro de vendas permitindo que apareçam vendas com código negativo.
- Correção no lançamento de contas a pagar do modo Multi Empresa.
- Nova impressão de cupom ao gerar crédito de devolução.
- Locação: agora é possível selecionar o emitente para o cabeçalho da impressão.
- Ordem de serviço: o sistema agora permite o lançamento de itens com valor zerado.

### 3000.6 (13/08/2025)
- No modo Multi Empresa quando o usuário cria um cadastro de cliente puxando os dados a partir do CNPJ, agora o sistema vincula automaticamente o primeiro grupo da empresa que o usuário está logado.

### 3000.5 (13/08/2025)
- Ajustes visuais no Contas a Pagar por recorrência.
- Criada configuração "Exibir Desconto da Tabela de Preços" para que seja possível visualizar o desconto aplicado no Orçamento mesmo utilizando a configuração de Tabela de Preços.
- No módulo de Ordem de Serviço agora é possível alterar os campos Modelo e Identificação.
- Filtro de funcionários por empresa no modo Multi Empresa.

### 3000.4 (13/08/2025)

**Adaptações para o modo Multi Empresa:**
- Refatoração da tela de seleção de empresa
- Grupo de clientes
- Contas a pagar
- Nota Fiscal de entrada
- Relatório Demonstrativo de Vendas > Vendas Detalhado
- Tela de reimpressão de venda
- Contas bancárias
- Usuários

### 3000.3 (07/08/2025)
- Exportação de Excel para XLS, melhorando o desempenho e retirandoa a necessidade do cliente possuir uma licença do pacote Office.

**Demais alterações:**
- Configuração para o caminho padrão de salvamento do arquivo do Excel.

### 3000.2 (05/08/2025)
- Adaptações para sistema virtualizado.
