# Wincash Web

Esta página reúne as alterações do **Wincash Web** e da **Gsoft API** (serviço local de integração).
A atualização é automática — não há download manual.

### 1.0.118 (21/12/2026)
**Wincash Web**
* ``PR 2459``: No relatório **Vendas de Produtos por Horário**, virtualiza a matriz para exibir as linhas visíveis e mantém a consulta aberta até a grade aparecer em telas menores.

### 1.0.116 / 110.6 (21/12/2026)
**Wincash Web**
* ``PR 2438``: Atualiza a interface para o design system Gsoft, com quatro temas Gsoft e migração das preferências antigas.
* ``PR 2439``: Na Central iFood, melhora a recuperação de eventos e notificações; pedidos aceitos podem gerar a venda automaticamente, sem duplicá-la, com integração à Gsoft API.
* ``PR 2452``: Novo relatório **Vendas de Produtos por Horário**, com filtros, curva por produto e exportação.
* ``PR 2455``: Exibe o andamento durante consultas de relatórios.
* ``PR 2456``: Corrige a abertura dos filtros em telas menores.

### Gsoft API 110.5 (15/12/2026)
**Gsoft API**
* ``PR 2423``: Permite enviar pedidos do Cardápio Digital com opções de complemento incluídas, mesmo sem grupo de complementos vinculado.
* ``PR 2428``: Corrige o cálculo de complementos com preço zero no Cardápio Digital.

### Gsoft API 110.2 (15/12/2026)
**Gsoft API**
* ``PR 2276``: Na API, passa a considerar o DIFAL do Simples Nacional na formação de preços e na entrada de notas fiscais.
* ``PR 2406``: Na emissão de NF-e, gera sempre os campos da Reforma Tributária, sem depender de uma opção do emitente.
* ``PR 2420``: A API passa a dar suporte ao modo garçom do Cardápio Digital, incluindo mesas, comandas e lançamento de pedidos.

### 1.0.115 / 109.8 (15/12/2026)
**Gsoft API**
* ``PR 2377``: Corrige o salvamento dos horários de disponibilidade de produtos do cardápio e a inclusão de complementos por grupos.

### 1.0.114 (15/12/2026)
**Wincash Web**
* ``PR 2376``: No arquivo JSON exportado pelo Balcão, inclui os percentuais médios de markup e margem de lucro calculados com os itens e a configuração atuais.
* ``PR 2381``: No Cardápio Digital, disponibiliza relatório com os QR codes das mesas e exportação da relação em PDF.

### 1.0.113 / 109.6 (08/12/2026)
**Wincash Web**
* ``PR 2368``: Inclui os percentuais de **Markup** e **Lucro** na impressão do Demonstrativo de Vendas.
* ``PR 2373``: Melhora a impressão pelo **Balcão** e a exportação de pedidos e orçamentos, com a prévia preparada antes da ação.

**Gsoft API**
* ``PR 2354``: Permite ativar a transmissão automática de devoluções de CF-e por configuração e evita consultas repetidas à fila quando o recurso está desligado.
* ``PR 2369``: Ordena as tabelas de preço exibidas na formação da nota fiscal de entrada.
* ``PR 2372``: Aceita vencimentos no formato ISO na geração de contas a pagar e informa qual dado da parcela precisa de correção.

### 1.0.112 / 109.5 (08/12/2026)
**Wincash Web**
* ``PR 2342``: Em **Contas a Receber**, padroniza os rótulos para **Receber** e **Vencimento**.
* ``PR 2358``: Permite exportar em JSON os detalhes de pedidos e orçamentos pelo **Balcão**.
* ``PR 2365``: Na reimpressão de pedidos e orçamentos, permite incluir as médias de markup e margem; ajusta também o painel de itens e as opções de exportação.

**Gsoft API**
* ``PR 2345``: Corrige a ordenação das tabelas de preço no cadastro de produtos.
* ``PR 2352``: Corrige o reajuste de mensalidades para atualizar os valores dos contratos e de seus itens.
* ``PR 2359``: Na integração com iFood, eventos antigos sem comprovação passam por revisão automática; a espera fica limitada aos pedidos afetados.

### 1.0.111 (08/12/2026)
**Wincash Web**
* ``PR 2244``: Recupera as telas de **Pedidos de Venda** e **Orçamentos**, com filtros, painel de operação e consulta/criação dos documentos.
* ``PR 2347``: Exibe o símbolo de percentual nos campos de **Markup** e **Margem de Lucro**.
* ``PR 2348``: Permite informar desconto percentual ou em reais por item nos contratos de assinatura e exibe o regime tributário do cliente.
* ``PR 2349``: Acrescenta às opções de impressão A4 da venda a inclusão das médias de lucro e markup.

### 1.0.110 / 109.3 (04/12/2026)
**Wincash Web**
* ``PR 1697``: Cadastro e configuração de **formas de pagamento**, condições, taxas de cartão e registro no caixa.
* ``PR 2324``: No **Demonstrativo de Vendas**, mostra o crédito usado na baixa de títulos quando houver valor.
* ``PR 2326``: Exibe a **chave de acesso** no grid de manifestos pendentes, com consulta da chave completa.
* ``PR 2331``: Na reimpressão A4 do **Balcão**, tenta carregar fotos localmente e usa a consulta externa como alternativa; falhas ou demora não impedem a impressão.

**Gsoft API**
* ``PR 2318``: No **Demonstrativo de Vendas**, calcula o crédito gerado por devoluções considerando a operação, a venda e o filtro de loja.
* ``PR 2336``: Registra na auditoria as movimentações de estoque feitas pela Gsoft API.

### 1.0.109 / 109.2 (02/12/2026)
**Wincash Web**
* `PR 2303`: No login, exibe mensagens claras para falhas de conexão com a empresa ou a API local.
* `PR 2305`: A exportação de **Contas a Receber Completo** inclui todos os registros filtrados, mesmo além das páginas exibidas na tela.
* `PR 2312`: Na nota de entrada, permite ajustar vencimentos e parcelar contas a pagar, com validações e confirmação integrada.

### Gsoft API 109.1 (02/12/2026)
**Gsoft API**
* `PR 2309`: As comandas do iFood passam a mostrar a quantidade de cada complemento, inclusive tamanho e sabor de pizza.

### 1.0.108 / 108.10 (29/11/2026)
**Wincash Web**
* ``PR 2269``: Novo relatório de **Produtos em Promoção**, com exportação e impressão.
* ``PR 2271``: Novo relatório de **Análise de Rentabilidade**, com filtros por classificação do produto, markup e margem, além de exportação e impressão.
* ``PR 2272``: Novo relatório de **Cashback**, com consulta, exportação e impressão.
* ``PR 2274``: Novo relatório de **Compras por Fornecedor**, com consulta e impressão.
* ``PR 2275``: Cadastro e consulta de **Locações**, com opção de gerar venda pelo fechamento normal do Balcão.
* ``PR 2283``: No **Balcão**, permite prosseguir com item sem estoque mediante autorização de supervisor ou gerente, com nova validação no fechamento.
* ``PR 2284``: Cadastro de **Transportadoras** e de configurações fiscais de **Impostos**, como ICMS, CFOP, CST, convênios e NCMs.
* ``PR 2288``: No **Balcão**, permite marcar orçamento aberto como perdido e informar o motivo.
* ``PR 2204``: A página inicial informa quando o servidor está indisponível e oferece nova tentativa de conexão.

**Gsoft API**
* ``PR 2292``: A baixa de contas a pagar deixa de depender da fila de aprovação, sem remover os privilégios de aprovação do cadastro.
### 1.0.107 / 108.8 (25/11/2026)
**Wincash Web**
* ``PR 2273``: A geração em lote de NF-e de devolução continua com os cupons válidos; cupons sem XML ou inelegíveis são informados, e os que não cabem na nota atual podem seguir para a próxima.
* ``PR 2277``: No **Balcão**, o campo de código de barras fica acima da tabela de itens, com a área de lançamento reorganizada.

### 1.0.106 / 108.7 (25/11/2026)
**Wincash Web**
* ``PR 2265``: Na operação de devolução de CF-e, a tela informa os limites da nota e permite excluir notas geradas que ainda não estão autorizadas nem em processamento.

### 1.0.105 / 108.6 (24/11/2026)
**Wincash Web**
* ``PR 2217``: Central iFood reorganizada para acompanhar pedidos, expedição e taxas; inclui resumo financeiro, edição de horários e acesso ao chat por widget.
* ``PR 2242``: No **Balcão Web**, permite buscar, carregar, salvar e consultar comandas durante o atendimento.
* ``PR 2243``: Filtro opcional por cliente no relatório de **Orçamentos Perdidos**.

**Gsoft API**
* ``PR 2262``: Compatibilidade na emissão de NF-e com a atualização do protocolo fiscal usado para montar o XML.

### 1.0.104 / 108.4 (24/11/2026)
**Wincash Web**
* ``PR 2162``: Novo relatório de **vendas canceladas**.
* ``PR 2120``: Nova análise diária de vendas por produto e classificação mercadológica.
* ``PR 2168``: Identificação do cliente no início do pedido.
* ``PR 2169``: Exibição do preço unitário anterior do produto para o cliente selecionado.
* ``PR 2170``: Permissão para limitar o desconto conforme a faixa da tabela de preços.
* ``PR 2171``: Aviso de cadastro do cliente no Balcão.
* ``PR 2172``: Distinção entre crédito de devolução e limite de crédito disponível.
* ``PR 2173``: Edição dos valores e vencimentos das parcelas no fechamento.
* ``PR 2174``: Limite do desconto geral conforme o máximo configurado para o vendedor.
* ``PR 2175``: Escolha da forma de entrega: retirada ou endereço cadastrado.
* ``PR 2178``: Preferências de impressão para NCM, CNPJ do emitente e desconto.
* ``PR 2176``: Mais dados no painel do orçamento: observação, motivo da perda, endereço, emitente e fotos.
* ``PR 2180``: Seleção do emitente no fechamento e manutenção dessa escolha na reimpressão.
* ``PR 2181``: Vendedor obrigatório para concluir a venda.
* ``PR 2119``: Nova operação fiscal para gerar **NF-e de devolução** a partir de cupom **NFC-e**.
* ``PR 2209``: Cliente e vendedor obrigatórios em venda, pedido e orçamento; confirmação antes de cancelar e limpar o rascunho.
* ``PR 2211``: Área de lançamento reorganizada, com total no card lateral, botão Finalizar e indicadores de markup/margem em faixa separada.
* ``PR 2212``: Navegação por teclado no fechamento.
* ``PR 2213``: Busca e detalhes de pedidos e orçamentos no painel lateral.
* ``PR 2214``: Ajustes de fluxo e layout na impressão de documentos.
* ``PR 2215``: Melhorias de carregamento e foco no cadastro de produtos, com exibição do último valor de venda.
* ``PR 2202``: Consulta mobile da classificação mercadológica dos produtos.
* ``PR 2199``: Consulta dos saldos atuais dos caixas abertos.
* ``PR 2195``: Novo relatório semanal de vendas.
* ``PR 2192``: Novo relatório de itens devolvidos.
* ``PR 2203``: Configuração de departamentos para impressão.
* ``PR 2193``: Novo relatório de vendas com desconto.
* ``PR 2196``: Novo relatório detalhado de movimentação de caixa.
* ``PR 2197``: Novo relatório de movimentações de caixa por categoria.
* ``PR 2201``: Novo resumo das movimentações de caixa.
* ``PR 2185``: Novo relatório de vendas com devoluções.
* ``PR 2221``: Atalho para consultar as vendas mais recentes e abrir seus detalhes.
* ``PR 2102``: Novo portal **Gsoft Cloud** com acesso ao **Wincash** e ao **Gsoft CRM**, incluindo uma área inicial de vendas para acompanhar leads, oportunidades, tarefas e o funil comercial.
* ``PR 2231``: Correção da recorrência diária em contas a pagar.
* ``PR 2233``: Ajustes na apuração do custo de vendas e nos detalhamentos hierárquicos da DRE.
* ``PR 2237``: Novo relatório de produtos vendidos por forma de pagamento.
* ``PR 2216``: Acesso ao chat iFood pela Central iFood; no WinCash Desktop 3033.4, as janelas de autorização do widget abrem no navegador padrão.
* ``PR 2241``: Destaque do subtotal após ajustes por item, botões Venda/Pedido/Orçamento sem cortes e melhor distribuição dos campos de cliente e vendedor.

**Gsoft API**
* ``PR 2191``: A API também exige vendedor ao alterar pedidos e orçamentos no Balcão.

### 1.0.103 (18/11/2026)
**Wincash Web**
* ``PR 2159``: Correção da ação **Inativar** no cadastro de produtos.

### 1.0.102 / 108.3 (18/11/2026)
**Wincash Web**
* ``PR 2154``: Novo relatório **Produtos Vendidos na Promoção**, com período, totais, impressão e exportação (Excel, CSV e outros), alinhado ao relatório do desktop.

### Gsoft API 108.2 (18/11/2026)
**Gsoft API**
* ``PR 2144``: Na emissão fiscal, o **protocolo de autorização** da nota passa a ser informado corretamente no acompanhamento da emissão.

### 1.0.101 / 108.1 (18/11/2026)
**Wincash Web**
* ``PR 2016``: Na **DRE**, a linha de **investimentos** deixa de aparecer e não reduz mais o lucro líquido; os investimentos continuam no **Fluxo de Caixa**.
* ``PR 2131``: Correção ao clicar em um valor da **DRE** para ver a lista de documentos — a consulta volta a abrir corretamente.
* ``PR 2126``: Melhoria no fluxo de pedidos **iFood** — configurações por loja para aceite automático, início de preparo e departamento padrão; impressão por departamento e comanda geral; logo opcional nos comprovantes; na Central iFood, resumo financeiro por responsável pelo desconto; no dashboard, vendas agrupadas por data.
* ``PR 2077``: Novo relatório de análise de **taxas iFood**.

### Gsoft API 107.9 (18/11/2026)
**Gsoft API**
* ``PR 2137``: Na emissão de **NFC-e**, o município de IBS deixa de ser enviado indevidamente; o retorno do **terminal** passa a incluir nome fantasia, CNPJ e telefone da empresa.

### 1.0.100 / 107.8 (17/11/2026)
**Wincash Web**
* ``PR 2115``: Na busca do **Balcão** (F7), a data de **emissão** passa a aparecer no formato brasileiro (dd/mm/aaaa).
* ``PR 2113``: No **histórico de estoque**, exibição do **saldo anterior** e do **saldo atual** em cada movimentação, com link para a origem quando disponível (venda, NF de entrada, transferência ou operação de estoque).
* ``PR 2117``: Na busca do **Balcão** (F7), ao digitar um **número**, a situação passa para **Todas** para encontrar o documento; ao limpar o número, o filtro anterior é restaurado.
* ``PR 2114``: No **Balcão**, possibilidade de **alterar** um orçamento pendente encontrado na busca (F7), com validação de privilégios.

### 1.0.99 / 107.7 (17/11/2026)
**Wincash Web**
* ``PR 2079``: No **Balcão**, a busca considera também as **aplicações** do produto; no cadastro, edição das aplicações e das **localizações** da loja e do depósito.

### 1.0.98 / 107.6 (13/11/2026)
**Wincash Web**
* ``PR 2001``: Em **Contas a Receber**, **Contas a Pagar** e na **DRE**, filtro de período em um único campo (intervalo de dias, meses ou anos).
* ``PR 2005``: Na integração **FGF**, o código de benefício fiscal vazio deixa de gravar valor inválido (evita rejeição na NFC-e); na lista de itens pendentes, seleção por checkbox e rolagem horizontal das colunas.
* ``PR 2013``: Na **DRE**, a receita (recorrente e não recorrente) detalha por **setor, grupo, subgrupo e produto**.
* ``PR 2043``: Em **Contas a Pagar**, o campo **Previsão de pagamento** volta a entrar na navegação por Tab/Enter.
* ``PR 2044``: Correção ao **cadastrar cliente novo** (incluindo pelo Balcão com F7); melhorias na lista e na ficha de clientes (filtros avançados, layout em colunas e colunas redimensionáveis).
* ``PR 2067``: Correção do modal de **baixa de estoque**, que ficava atrás de outras telas.
* ``PR 2070``: Correção do **markup e da margem** em pedidos com **tabela de preços**, e da validação de preço ao alterar o pedido.

### 1.0.97 (10/11/2026)
**Wincash Web**
* ``PR 1999``: No **histórico de estoque** do cadastro de produtos, a **transferência Depósito → Loja** abre corretamente (distinta da operação de estoque).
* ``PR 2003``: Na importação de **retorno CNAB**, é possível selecionar os títulos e baixar só os escolhidos, ou baixar todos com confirmação.

### 1.0.96 / 107.4 (05/11/2026)
**Wincash Web**
* ``PR 1984``: Na **DRE**, a receita passa a considerar as vendas emitidas (incluindo mensalidades sem espelho de NF-e).
* ``PR 1987``: Na **DRE**, receitas classificadas em **recorrentes** e **não recorrentes**; no cadastro de produto (serviço) e em Contas a Receber, indicação de recorrência.
* ``PR 1991``: Na tela de **DRE e Balanço**, a **DRE** abre como aba inicial, os filtros ficam salvos e o aviso informativo acima da árvore é removido.
* ``PR 1983``: Em **Contas a Receber**, título com vencimento em sábado, domingo ou feriado nacional só aparece como **vencido** a partir do próximo dia útil.
* ``PR 1988``: Em **Contas a Pagar**, coluna e filtro por data de **emissão** (além do lançamento).
* ``PR 1982``: No **Balcão**, privilégios separados para lançar, alterar e excluir **venda**, **pedido** e **orçamento**.
* ``PR 1993``: Correção na liberação de privilégios (**Ctrl+X**) — só confirma se a concessão realmente valeu para o usuário na loja.
* ``PR 1985``: Correção nos campos de **busca/lookup** — o clique abre a lista imediatamente (melhoria no Safari).

### 1.0.95 / 107.3 (04/11/2026)
**Wincash Web**
* ``PR 1945``: Cadastro de **departamentos de impressão** nas configurações, com seleção do departamento na aba **Atendimento** do produto.
* ``PR 1952``: Melhoria no fluxo de pedidos **iFood** — o aceite não depende mais da impressora; as comandas saem ao **iniciar o preparo**, por departamento; falha em um item não impede os demais; nova tentativa e impressão local só do que ficou pendente; reimpressão em pedidos concluídos; aviso de **troco** no pagamento em dinheiro; a venda gerada no ERP registra valor recebido, troco e taxas de entrega/serviço.
* ``PR 1970``: No **inventário**, após gravar o lançamento, a consulta de produtos fecha automaticamente e as ações da tela voltam a ficar disponíveis.
* ``PR 1962``: Correção no processamento do **inventário** para produtos **sem grade** — os itens passam a ser processados corretamente.
* ``PR 1969``: Correção do **inventário** em empresa sem multi-loja — o ajuste de estoque usa o saldo global certo.

### 1.0.93 / 107.1 (30/10/2026)
**Wincash Web**
* ``PR 1882``: No **balcão**, possibilidade de **alterar** uma requisição ou pedido encontrado na busca (F7), com cabeçalho e itens editáveis.
* ``PR 1879``: Na lista e no detalhe de **pedidos/requisições**, indicador de **baixa de estoque**.
* ``PR 1912``: Ao **excluir uma cor** vinculada a produtos, a confirmação lista os produtos afetados e só conclui se os vínculos não tiverem mudado; se mudarem, pede nova confirmação.
* ``PR 1936``: Na tela de **patrimônio**, a paginação passa a percorrer todos os bens cadastrados (não só a primeira página carregada).
* ``PR 1956``: Atualização automática do **Wincash Web** mais confiável — a nova versão carrega sem ficar presa em cache antigo.

### 1.0.92 / 106.7 (29/10/2026)
**Wincash Web**
* ``PR 1910``: Na **NF de entrada**, exibição do **lucro bruto potencial** nos indicadores, com detalhe dos totais usados e aviso quando algum item não tem dados válidos.
* ``PR 1880``: Na **Previsão de Compras**, novos filtros opcionais por **marca** e **código** do produto; coluna **Marca** fixa na listagem.
* ``PR 1900``: Geração de **código de barras EAN-13** no cadastro de produtos (como no desktop), com configuração por empresa em **Configurações → Código de barras**.
* ``PR 1876``: Impressão A4 de **pedido/orçamento** com dados fiscais e de contato da empresa e do cliente, endereço de entrega, pagamentos/parcelas e observações.
* ``PR 1904``: No **balcão**, o painel lateral de itens do pedido fica mais largo e não deixa a tela de fundo rolar por baixo.
* ``PR 1878``: Correção do tamanho do modal de lançamento/edição de produto no **balcão**, mantendo o layout em duas colunas.
* ``PR 1902``: No **inventário**, o lançamento da quantidade contada aceita formato brasileiro (ponto de milhar e vírgula decimal), sem máscara que atrapalhava a digitação.
* ``PR 1908``: Ao editar o **emitente**, campos não exibidos na tela (UF, país e emitente padrão) deixam de ser apagados.

### 1.0.91 / 106.6 (27/10/2026)
**Wincash Web**
* ``PR 1874``: No **inventário**, o lançamento atualiza a lista sem recarregar a tela inteira e mantém o foco para o próximo item.
* ``PR 1893``: Na busca de **Contas a Pagar**, a descrição passa a encontrar também por plano de contas, fornecedor, código do título e vencimento; títulos sem loja voltam a aparecer na empresa ativa.

### 1.0.90 / 106.5 (22/10/2026)
**Wincash Web**
* ``PR 1849``: Na **NF de entrada**, ao gerar **contas a pagar**, é possível confirmar as parcelas mesmo quando a soma difere do valor da nota; a diferença continua em destaque. Parcela sem valor ou sem vencimento continua impedida.
* ``PR 1859``: Nova tela **Etiquetas** (Produtos) para montar o modelo arrastando os campos, com várias etiquetas por linha e impressão. O modelo vale nesta sessão e ainda não fica gravado.
* ``PR 1862``: No **balcão**, a venda a prazo de cliente **bloqueado** ou acima do **limite de crediário** pode ser liberada pelo **fiscal de caixa**; o fechamento avisa quando a liberação ainda está pendente.

### 1.0.89 / 106.4 (20/10/2026)
**Wincash Web**
* ``PR 1850``: Correção ao gravar e alterar títulos de **Contas a Pagar** com **rateio**. Na **Movimentação bancária**, a faixa de cobertura do extrato **OFX** deixa de ser exibida.

### 1.0.88 / 106.3 (20/10/2026)
**Wincash Web**
* ``PR 1833``: No **Financeiro**, cadastro de **contas correntes** e **cedentes** por empresa; importação de **retorno de cobrança** (liquidação de títulos, sem baixar de novo o mesmo arquivo) e **conciliação do extrato OFX** (lançamento, vínculo a título ou transferência); rótulos mais claros em contas a pagar, a receber e movimentação; estorno de pagamento compartilhado de uma vez; melhorias nas listas e na edição de títulos a receber.
* ``PR 1836``: Possibilidade de ter **vários inventários em aberto** na mesma loja, com consulta dos inventários abertos, lançamento por inventário e exclusão com auditoria.
* ``PR 1835``: Ao enviar foto do produto para o **Cardápio Digital**, a imagem é **otimizada automaticamente** (tamanho reduzido), com aviso no cadastro.
* ``PR 1843``: Na **NF de entrada**, o **desconto** e o **ICMS em valor** do XML passam a ser preservados na formação de preço quando o percentual vem zerado.

### 1.0.87 / 106.2 (15/10/2026)
**Wincash Web**
* ``PR 1821``: Nova organização da tela de **NF de entrada** em colunas — lista de notas, nota aberta e uma terceira coluna para o fornecedor, o cadastro do produto ou as **contas a pagar**; abas **Dados**, **Produtos** e **Contas a pagar**; pendências da nota com indicação de como corrigir; pagamentos vencidos destacados em vermelho; o campo **Data fatura** passa a se chamar **Data de entrada**; a geração de contas a pagar é oferecida apenas para a nota carregada. Nas telas em edição, a barra de ações (salvar e cancelar) passa a flutuar no rodapé da tela.
* ``PR 1824``: **Pesquisas de satisfação** (NPS e avaliação do produto) exibidas ocasionalmente junto ao botão **Feedback**, com opção de responder depois; o Wincash Web passa a enviar à Gsoft informações de uso das telas para melhoria do produto, sem conteúdo de formulários nem dados comerciais ou fiscais.

### 1.0.86 / 106.1 (12/10/2026)
**Wincash Web**
* ``PR 1813`` / ``PR 1820``: O Wincash Web pode ser **instalado como aplicativo** no computador ou no celular, com aviso de instalação na página inicial e notificação quando houver nova versão.
* ``PR 1793``: Novo botão **Feedback** para enviar sugestões ou relatar problemas ao suporte, com captura da tela (com marcações, setas e destaques), gravação de tela e anexos de até 10 MB.
* ``PR 1789``: Nova tela de **DRE e Balanço Patrimonial** (menu Financeiro), com abas **Balanço Patrimonial**, **DRE** (modelos gerencial e contábil, com EBITDA e lucro líquido) e **Visual** (gráficos de ativos e passivos e histórico de lucro e receita); detalhamento **trimestral** na DRE e no Fluxo de Caixa; passivos destacados em vermelho.
* ``PR 1786``: Novo relatório **Mapa de Vendas** (Relatórios), por ano, mês ou dia, com gráficos, detalhamento por setor e produto, exportação para Excel (F12) e impressão (F8).
* ``PR 1705``: Novo **Relatório Geral de Requisições** (Vendas > Relatórios > Requisições), com filtros, impressão e exportação para Excel.
* ``PR 1729``: Nova tela **Vendas > Pedidos** para consultar pedidos por número, cliente, vendedor e situação, com visualização dos itens e **reimpressão (F3)**.
* ``PR 1706``: Novo relatório **Contas a Receber Completo** (Financeiro > Relatórios), com situação a receber, recebidas, inadimplentes ou todas e visões detalhada, resumida e por grupo/rota; exportação para Excel e PDF.
* ``PR 1790``: Novo relatório de **Produtos Compostos** (Produtos > Relatórios > Compostos), com os componentes de cada produto, indicação de compostos desativados, impressão (F8) e Excel (F12).
* ``PR 1805``: Nova tela de **Auditoria de Produtos** (Análises > Auditoria > Produtos), com abas de dados cadastrais, classificação, impostos e formação de preço; produtos já analisados aparecem em vermelho e o Enter ou duplo clique abre o cadastro do produto.
* ``PR 1782``: Cadastro de **classificação mercadológica** (setor, grupo, subgrupo e linha), com as mesmas regras do Wincash desktop — bloqueio de exclusão quando a classificação está em uso e atualização do markup do setor.
* ``PR 1803``: Melhorias no **GAF** — exportação do ZIP com barra de progresso e opção de cancelar; planilha com notas, resumo por CFOP e numeração faltante; filtro de **números faltantes**; duplo clique ou Enter na nota abre o **cupom NFC-e** ou a **DANFE** da NF-e.
* ``PR 1815``: Na **NF de entrada**, exibição lado a lado do **total dos itens** e do **total da nota no XML**.
* ``PR 1809``: O processamento do **inventário** passa a ser feito em segundo plano, com acompanhamento do progresso; inventários processados aparecem em lista e os itens são consultados em janela.
* ``PR 1811``: No lançamento do **inventário**, é possível alterar o **código de barras** e a **data de validade** do produto, inclusive com leitura pela câmera do celular.
* ``PR 1796``: O lançamento do **inventário** passa a aceitar quantidade **zero** (prateleira vazia).
* ``PR 1799``: Ajustes no **inventário** e na **consulta de produtos** para celular, com leitura do código de barras pela câmera; o **histórico de estoque** no cadastro de produto passa a exibir as movimentações mais recentes, como no Wincash desktop.
* ``PR 1794``: Coluna de **foto** na lista de produtos (exibir/ocultar em Adaptar filtros) e filtro **Com foto / Sem foto**; clicar na miniatura amplia a imagem.
* ``PR 1800``: Na lista de **produtos** e de **fornecedores**, o cadastro abre em colunas ao lado da lista, que se ajustam à largura da tela; listas com 150 itens por página.
* ``PR 1795``: O cadastro de **produtos** aberto a partir da lista passa a ocupar a tela inteira, com botão para fechar.
* ``PR 1810`` / ``PR 1817``: Lista e cadastro de **produtos** adaptados para **celular**, com ações em uma barra inferior; no celular, o menu de áreas passa a abrir em um painel lateral.
* ``PR 1784``: Possibilidade de **redimensionar as colunas** das tabelas (duplo clique volta ao padrão); a coluna de ações fica sempre visível ao rolar para o lado.
* ``PR 1781``: Correção das **tabelas** que passavam a ser exibidas no formato de celular em telas de computador.
* ``PR 1812``: Correção na edição de **datas** — apagar e digitar parte da data não desloca mais os números.
* ``PR 1818``: Correção da tela em branco ou erro ao **atualizar a página** (F5) no acesso remoto pelo **túnel Gsoft**.

### 1.0.85 / 105.10 (06/10/2026)
**Wincash Web**
* ``PR 1775``: Novo **menu do usuário** no topo da tela, com opção de escolher a **cor do avatar** (fica salva na conta); as **Configurações** passam a abrir em uma única janela, com as seções **Conta**, **Aparência** (prévia do tema ao vivo, desfeita ao cancelar) e as configurações da empresa (protegidas pela senha do dia).
* ``PR 1772``: Ajustes no **Fluxo de Caixa** — a tela passa para o menu **Financeiro**, junto com o **DRE** (ambos com atalho em Análises); escolha do detalhamento diário, semanal, mensal ou anual nos filtros; o modelo escolhido fica salvo nas visões do usuário; período sem limite de um ano; movimentações classificadas por origem (fechamento de caixa, sangrias do PDV por terminal, recebimento de títulos e transferências para contas internas, como cartão e PIX).
* ``PR 1776``: Correção nas **consultas** com mais de uma palavra ao acessar o Wincash Web remotamente pelo **túnel Gsoft**.

### 1.0.80 / 105.9 (05/10/2026)
**Wincash Web**
* ``PR 1754``: No **balcão**, escolha do **tipo de documento** (Venda, Pedido ou Orçamento) já no início do pedido, com atalhos **F10**, **F11** e **F12**; bloqueio do pedido para **clientes bloqueados**; avaliação financeira do cliente no fechamento; segundo campo de **observação**; nova janela para editar e lançar o produto; reorganização da tela de fechamento.
* ``PR 1755``: Na consulta de produtos do **balcão**, exibição da **localização** do produto (geral e da loja).
* ``PR 1757``: No fechamento do **balcão**, melhoria na seleção da **condição de pagamento** e no posicionamento do cursor nos campos de valor.
* ``PR 1770``: No **balcão**, seleção da **tabela de preço** em lista, respeitando os limites de preço e desconto da tabela; é possível clicar nas etapas do fechamento para navegar entre elas.
* ``PR 1756``: O cadastro de **produtos** passa a abrir em janela sobre a lista, que é atualizada ao concluir.
* ``PR 1723``: Exibição da **foto do produto** a partir da pasta local de imagens (cadastro, pedido de compras e balcão), com busca na base online quando não houver foto local; rankings da página inicial movidos para **Indicadores**; ajuste das colunas na consulta de produtos.
* ``PR 1764`` / ``PR 1766`` / ``PR 1768`` / ``PR 1769``: Nova tela de **Fluxo de Caixa** (menu Relatórios) — realizado e projetado (contas a pagar, vendas a prazo, cartões e cheques), categorias por mês e comparativo entre realizado e projeção; três modelos de visão: por atividade conforme o **plano de contas**, visão diária/mensal e **saldos bancários**; colunas redimensionáveis e destaque do dia atual.
* ``PR 1750``: Lançamento manual de **NF de entrada** sem XML, com número da nota, fornecedor e CFOP obrigatórios.
* ``PR 1753``: Ordenação da lista de **Contas a Pagar** por código, descrição, vencimento e outros campos.
* ``PR 1724``: No relatório de **Prazo Médio de Pagamento**, o rodapé exibe o prazo médio total, ponderado pela quantidade de compras.
* ``PR 1710``: Exportação das tabelas para **Excel**, **CSV** e **PDF**.
* ``PR 1715``: As **consultas** passam a carregar os dados ao abrir a tela, com paginação padronizada de 150 itens (a escolha fica salva).
* ``PR 1711`` / ``PR 1713``: Na **Base de Produtos FGF**, a lista volta a paginar (50, 100 ou 500 itens) e o **Enviar tudo** envia todo o filtro em lotes; correção ao **salvar a configuração** do FGF, que gravava as credenciais em branco.
* ``PR 1759``: O Wincash Web passa a se adaptar a **celulares e tablets** — menus, listas, abas e fichas de cadastro se ajustam a telas menores.

**Gsoft API**
* ``PR 1734``: No relatório de **Previsão de Compras**, itens com sugestão zero voltam a aparecer, como no Wincash desktop.
* ``PR 1760``: Melhoria de desempenho na **consulta de preços** do balcão em buscas amplas.

### 1.0.79 / 105.8 (25/09/2026)
**Wincash Web**
* ``PR 1702``: Nas **consultas**, o botão **Buscar** passa a exibir o atalho **F9**.
* ``PR 1703``: Reformulação dos **Indicadores** — categorias em abas e widgets financeiros mais legíveis (ranking TOP 10, comparativos mensal, semanal e anual, horário de pico e formas de pagamento); o comparativo mensal de faturamento passa a mostrar os últimos 13 meses.
* ``PR 1707``: Na **Base de Produtos FGF**, a busca carrega todo o catálogo filtrado; novos botões **Enviar tudo** e **Enviar selecionados**, com envio em lotes, barra de progresso, cancelamento e retomada apenas dos itens pendentes.

**Gsoft API**
* ``PR 1701``: O **histórico de estoque** passa a considerar a empresa ativa e a respeitar o privilégio de acesso ao estoque do produto.

### 1.0.78 / 105.5 (23/09/2026)
**Wincash Web**
* ``PR 1679``: **Designer de temas** — personalização visual por empresa (cores, logo e fundo).
* ``PR 1682``: Correção na **troca de tema** — evita travar a tela ao alternar entre temas.
* ``PR 1693`` / ``PR 1698``: Nas **consultas**, a busca passa a usar o botão **Buscar** (F9); correção na busca com mais de uma palavra.
* ``PR 1689``: Possibilidade de **alterar o número da NF** vinculado ao título em Contas a Receber.

### 1.0.77 / 105.4 (22/09/2026)
**Wincash Web**
* ``PR 1664``: Padronização das páginas — cabeçalho, filtros, **visões** salvas por usuário e trilha de navegação.
* ``PR 1673``: Correção do filtro por **setor/grupo/subgrupo** na Curva ABC de vendas (funciona com código ou texto).
* ``PR 1672``: Cadastro de **tipos de operação de estoque**.
* ``PR 1674``: Exportação para **Excel** nas listas de clientes e fornecedores.
* ``PR 1675``: Melhoria no card de **preço iFood** (preço base, adicional e promoção); correção de filtros com espaços na Curva ABC.

### 1.0.76 / 105.3 (21/09/2026)
**Wincash Web**
* ``PR 1638``: O **balcão** e o ajuste de estoque passam a respeitar a configuração **Permitir estoque negativo**.
* ``PR 1640``: Exibição de **markup e margem** no balcão, com os custos da formação de preço.
* ``PR 1641``: Melhorias na interface do **balcão** — rodapé, total no tema escuro e busca (F7) com painel de itens.
* ``PR 1577``: Relatório de **vendas por horário**.
* ``PR 1617``: Módulo de **operações de estoque** — transferências entre lojas e movimento simples.
* ``PR 1576``: Relatório de **vendas por rota**.
* ``PR 1643``: Relatório de **giro de estoque**.
* ``PR 1650``: Atualização visual do **design system** das telas.
* ``PR 1645``: Relatório de **inventário — diferença**.
* ``PR 1649``: Na **Curva ABC de vendas**, filtro por subgrupo e consulta de fornecedor.
* ``PR 1651``: Correção na **NF de entrada** — aviso claro quando o serviço fiscal está indisponível; melhor tratamento do NCM.
* ``PR 1653``: Relatório de **inventário — histórico de estoque**.
**Gsoft API**
* ``PR 1654``: Correção na emissão de **NFC-e** — evita loop e melhora a mensagem de rejeição da Sefaz.

### Gsoft API 105.2 (21/09/2026)
**Gsoft API**
* ``PR 1639``: Correção na atualização em segundo plano do **código da loja** — evita travar a API na inicialização.

### 1.0.75 / 105.1 (15/09/2026)
**Wincash Web**
* ``PR 1631``: Relatório de produtos **sem giro**.
* ``PR 1618``: Módulo **Lançar Perdas** — registro e processamento de perdas de estoque.
* ``PR 1634``: Correção no **Inventário** — as consultas voltam a funcionar corretamente.

### 1.0.73 / 103.1 (14/09/2026)
**Wincash Web**
* ``PR 1594``: Relatório de **orçamentos perdidos**.
* ``PR 1595``: Relatório **anual de vendas por classificação**.
* ``PR 1605``: Relatório de **compras por produto**.
* ``PR 1609``: Relatório de clientes que **não compraram no período**.
* ``PR 1612``: Relatório de **vendas por cliente e fornecedor**.
* ``PR 1555``: Relatório de produtos **abaixo do estoque mínimo**.
* ``PR 1553``: Relatório de **vendas detalhado com itens**.
* ``PR 1616``: Cards e relatórios no menu passam a respeitar corretamente os **privilégios** do usuário.
* ``PR 1559``: **Painel de Metas** no módulo de Vendas.
* ``PR 1575``: Consulta do **Auditor do Sistema** nas configurações.
* ``PR 1619``: Correção do **logo do banco** na emissão de boletos.

### 1.0.72 / 102.1 (10/09/2026)
**Wincash Web**
* ``PR 1599``: Exibição da **cor do produto** no relatório de Previsão de Compras.
* ``PR 1601``: Seleção de **centro de custo** nas contas a pagar geradas pela NF de entrada.
* ``PR 1602``: Possibilidade de **inativar produtos** diretamente na lista de produtos.
* ``PR 1606``: Correção do **XML da NFS-e** que era gravado incompleto; suporte à geração do **DANFSe**.
* ``PR 1607``: Correção do **código do cliente** na emissão de NFS-e — usa o cliente do título quando necessário.
* ``PR 1610``: Textos longos truncados passam a exibir o conteúdo completo ao passar o mouse.
**Gsoft API**
* ``PR 1603``: Correção na baixa de Contas a Pagar de **recorrência** (loja do título).
* ``PR 1604``: Correção na **consulta de produtos** do Pedido de Compras com filtro por fornecedor.

### 1.0.71 / 101.2 (10/09/2026)
**Wincash Web**
* ``PR 1580``: Relatório de **produtos ajustados**.
* ``PR 1581``: Relatório **Lista Geral de clientes**.
**Gsoft API**
* ``PR 1593``: Correção na emissão fiscal e nos erros do **manifesto** DF-e.

### 1.0.70 / 100.1 (09/09/2026)
**Wincash Web**
* ``PR 1519`` / ``PR 1520``: **Inventário** no Wincash Web — lançamento e consulta com paridade ao desktop.
* ``PR 1522``: Gestão de **boletos** na Cobrança — abas, remessa em lote e alteração de títulos.
* ``PR 1523``: Atualização visual do **design system** das telas.
* ``PR 1524``: Correção da tela em branco na **Cobrança**.
* ``PR 1528``: Ajuste na organização dos **indicadores** e comunicados na página inicial.
* ``PR 1533``: Organização dos **custos de compra e de venda** na formação de preço da NF de entrada.
* ``PR 1536``: Consulta de **histórico de preços** no cadastro de produtos.
* ``PR 1537``: Transferência de produtos **entre departamentos da mesma loja**.
* ``PR 1543``: Relatório **Lista Geral** de produtos.
* ``PR 1544``: Relatório de produtos por **validade**.
* ``PR 1545``: Ajustes visuais em telas do Wincash Web.
* ``PR 1546``: Relatório de **produtos vendidos**.
* ``PR 1547``: Previsão do **tempo** na página inicial.
* ``PR 1550``: Integração com **balança** no cadastro de produtos.
* ``PR 1552``: Foto do produto no **Balcão Web** (grade e impressão).
* ``PR 1554``: Novo módulo **GAF** no Wincash Web.
* ``PR 1561``: Relatório **DRE** (Demonstrativo de Resultado) no Wincash Web.
* ``PR 1565``: Coluna de **recebimento** em Contas a Receber.
* ``PR 1566``: Correção da **recorrência** em Contas a Pagar por loja.
* ``PR 1568``: Relatório de produtos **por cor**.
* ``PR 1569``: Relatório de produtos **alterados**.
* ``PR 1573``: Relatório de **lançamento de perdas**.
* ``PR 1582``: Correção do relatório de **Prazo Médio de Pagamento** no escopo por empresa.
* ``PR 1583``: Correção de acesso e filtros no relatório **Curva ABC de Compras**.
* ``PR 1584``: Total geral na tela de **NF de entrada**.
**Gsoft API**
* ``PR 1564``: Correção na transferência de produtos **entre empresas**.

### 1.0.64 / 50.5 (02/09/2026)
**Wincash Web**
* ``PR 1509``: Melhorias em Contas a Pagar/Receber — filtros que persistem ao voltar; situação e totais de recebimento.
**Gsoft API**
* ``PR 1513``: Preenchimento automático de **loja** em registros sem loja na inicialização da API.

### 1.0.63 / 50.3 (02/09/2026)
**Wincash Web**
* ``PR 1506``: Correção do filtro por **loja** em Contas a Pagar e Contas a Receber.

### 1.0.62 / 50.2 (02/09/2026)
**Wincash Web**
* ``PR 1430``: Relatório **Curva ABC de Vendas**.
* ``PR 1431``: Relatório **Curva ABC de Clientes** (grupo/rota e inadimplência).
* ``PR 1432``: Relatório **Curva ABC de Vendedores**.
* ``PR 1433``: Relatório **Curva ABC de Perdas**.
* ``PR 1457``: Cadastro de **fornecedores** (incluindo CNPJ alfanumérico).
* ``PR 1461`` / ``PR 1466``: Continuação da **NF de entrada** — atualização de produtos, lançamento/exclusão de item manual e exclusão de nota em conferência.
* ``PR 1468``: **Consulta de produtos** paginada (busca e ordenação no servidor).
* ``PR 1469``: Continuação da **NF de entrada** — atualização de produtos, lançamento/exclusão de item manual e exclusão de nota em conferência.
* ``PR 1470``: Continuação do **Balcão Web** — navegação por teclado no fechamento, busca de pedidos/requisições e estoque da loja no resumo.
* ``PR 1476`` / ``PR 1477`` / ``PR 1478`` / ``PR 1479`` / ``PR 1480`` / ``PR 1481`` / ``PR 1482`` / ``PR 1483`` / ``PR 1484`` / ``PR 1485``: **Multiempresa** — escopo por loja/empresa em Contas a Pagar/Receber, movimentação bancária, cobrança, consulta consolidada, dashboard e grupos de empresas.
* ``PR 1486``: Continuação do **Balcão Web** — navegação por teclado no fechamento, busca de pedidos/requisições e estoque da loja no resumo.
* ``PR 1489`` / ``PR 1490`` / ``PR 1492`` / ``PR 1501`` / ``PR 1502``: Ajustes de **escopo multiempresa**, privilégios na interface e ativação do recurso.
* ``PR 1503``: Continuação do **Balcão Web** — navegação por teclado no fechamento, busca de pedidos/requisições e estoque da loja no resumo.
* ``PR 1504``: Relatório **Previsão de Compras**.

### 1.0.60 / 47.1 (28/08/2026)
**Wincash Web**
* ``PR 1429``: Continuação da **NF de entrada** — abas, formação de preço/custo e desfazer entrada com progresso.
* ``PR 1439``: Consulta de **plano de contas** em Contas a Pagar — inclui contas pai e botão Buscar (paridade com o desktop).
* ``PR 1440``: Correção no **estorno** de Contas a Pagar e na exclusão na movimentação bancária (vínculos corretos).
* ``PR 1441``: Continuação da **NF de entrada** — abas, formação de preço/custo e desfazer entrada com progresso.
* ``PR 1442``: Indicador **Top produtos comprados** alinhado às notas lançadas no desktop.
* ``PR 1446``: Relatório **Balanço de estoque** — filtros, totais, Excel e impressão.
* ``PR 1453``: Continuação da **NF de entrada** — abas, formação de preço/custo e desfazer entrada com progresso.
**Gsoft API**
* ``PR 1436``: Sincronização automática do **manifesto DF-e** (a cada 3 horas, fora da madrugada).
* ``PR 1444``: Correção no **parcelamento** de Contas a Pagar gerado a partir da NF de entrada.

### 1.0.58 / 46.1 (27/08/2026)
**Wincash Web**
* ``PR 1363``: Melhoria de desempenho nas fotos do **Patrimônio** — miniatura na lista e imagem completa só no zoom.
* ``PR 1365``: Fotos do **Patrimônio** gravadas em disco, com melhor desempenho.
* ``PR 1371``: Filtros por **categoria** e **departamento** na listagem de bens do Patrimônio.
* ``PR 1379`` / ``PR 1380``: Novo **Balcão Web** — lançamento de itens, fechamento (F9), formas e condições de pagamento, lookup de cliente e comprovante.
* ``PR 1383``: **Home** com launchpad de indicadores e comunicados.
* ``PR 1385``: Continuação do **Balcão Web** (fase P1) — crédito/cashback, acréscimo, entrega, tabela de preço, cadastro rápido de cliente e fechamento em etapas.
* ``PR 1386``: Correção de lentidão e travamentos em formulários.
* ``PR 1387`` / ``PR 1389``: Continuação do **Balcão Web** (fase P1) — crédito/cashback, acréscimo, entrega, tabela de preço, cadastro rápido de cliente e fechamento em etapas.
* ``PR 1394``: Intervalo do carrossel de comunicados ajustado para 12 segundos.
* ``PR 1395``: Imagem do comunicado sem corte na home.
* ``PR 1405``: Total de **crédito de devolução** no Demonstrativo de Vendas alinhado ao desktop.
* ``PR 1415``: Continuação do **Balcão Web** (fase P2) — baixa de estoque, desconto/acréscimo no F9 e finalização do pagamento.
* ``PR 1420``: Campo **tipo de ambiente** (produção/homologação) no cadastro de emitente de NF-e.
* ``PR 1421``: Reformulação da **NF de entrada** — preview, filtros, manifesto e formação de preço.

### Gsoft API 45.1 (25/08/2026)
**Gsoft API**
* ``PR 1375``: Cálculo de **IBS e CBS** na emissão de NF-e e NFC-e pela API.
* ``PR 1398``: Ordem manual de **produtos e complementos** no cardápio digital.

### 1.0.57 / 42.3 (21/08/2026)
**Wincash Web**
* ``PR 1354``: **Recorrência** em Contas a Pagar — geração e reposição do título ao pagar.
* ``PR 1356``: Destino **PDV/Banco** em Contas a Pagar alinhado ao desktop; correção no lookup sem código órfão.
* ``PR 1358``: Módulos **Patrimônio** e **iFood** passam a ser opcionais (contratáveis); ajustes em Contas a Pagar e menu Fiscal.
* ``PR 1360``: Relatório de **Prazo Médio de Pagamento** — valor a vencer, filtro por tipo de data e detalhe dos títulos da nota.

### 1.0.56 / 42.2 (20/08/2026)
**Wincash Web**
* ``PR 1347``: Correção na pré-visualização do **XML de NF de entrada** via túnel.

### 1.0.55 / 42.1 (20/08/2026)
**Wincash Web**
* ``PR 1326``: Cadastro de **lojas** nas configurações do Wincash Web.
* ``PR 1329``: Melhorias em **Consultar Vendas** — período na barra e listagem somente após buscar; reorganização dos cards de relatórios.
* ``PR 1345``: Cadastro de **emitentes de NF-e** e certificado no Wincash Web (evita pedir o arquivo a cada nota).

### Gsoft API 40.3 (20/08/2026)
**Gsoft API**
* ``PR 1330``: Impede duas instâncias do **túnel Gsoft** na mesma origem.
* ``PR 1335``: Impede uma segunda instância da **Gsoft API** na mesma pasta.

### 1.0.54 / 40.2 (19/08/2026)
**Wincash Web**
* ``PR 1324``: Correção na configuração financeira com envio correto da **loja**.
* ``PR 1325``: Correção do **crédito de devolução** no Demonstrativo de Vendas; lista só vendedores ativos.
**Gsoft API**
* ``PR 1322``: Encerramento controlado da API com identificação da origem.
* ``PR 1323``: Correção na listagem de **NF de entrada** quando a loja está nula ou zerada.

### 1.0.53 / 40.1 (19/08/2026)
**Wincash Web**
* ``PR 1274``: Relatório **Demonstrativo de Vendas** no Wincash Web (valores, CMV, markup, lucro e crédito).
* ``PR 1282``: Correção na atualização de privilégios do **Demonstrativo de Vendas**.
* ``PR 1285``: Correção no lançamento de **movimentação bancária** (privilégios e loja).
* ``PR 1290``: Correção de mensagem truncada e rolagem no **lançamento bancário** (plano de contas).
* ``PR 1291``: Correções na **movimentação bancária**.
* ``PR 1292``: Total do filtro no **rodapé** de Contas a Receber e Contas a Pagar (todos os títulos, não só a página).
* ``PR 1294``: Total do filtro no **rodapé** de Contas a Receber e Contas a Pagar (todos os títulos, não só a página).
* ``PR 1302``: Autenticação do **túnel Gsoft** por CNPJ e MAC.
* ``PR 1319``: Correção de **datas** e lookup de **vendedor** no Demonstrativo de Vendas.
* ``PR 1320``: Ações de produto (**Definir cor**, **Alterar preço**, **Inserir código de barras**) ocultas sem privilégio de edição.
**Gsoft API**
* ``PR 1293``: Suporte ao relatório de **Prazo Médio de Pagamento** na API.

### 1.0.51 (16/08/2026)
**Wincash Web**
* ``PR 1271``: **Privilégios por loja** — controle de acesso separado por unidade.

### 1.0.50 (14/08/2026)
**Wincash Web**
* ``PR 1128``: Melhorias no módulo **Patrimônio** — cadastro de departamentos, código sequencial único e ajustes em transferências e movimentações.
* ``PR 1129``: Melhorias em **Contas a Pagar** — consulta de contas/fornecedor, confirmações por diálogo e data de pagamento somente leitura.
* ``PR 1130``: Correção do **saldo anterior** na movimentação bancária.
* ``PR 1160``: Correção na **data de pagamento** em Contas a Pagar (grava somente a data, sem hora).
* ``PR 1161``: Tipos de documento em **Contas a Pagar** alinhados ao desktop (DNH, BOL, CRT, DBT, NOT e OUT).
* ``PR 1162``: Filtros de data com **mês corrente** por padrão e memória do período escolhido (Contas a Receber/Pagar, movimentação bancária e pedido de compras).
* ``PR 1163``: Padronização do **Pedido de Compras** — alinhado ao desktop (tempo de entrega, sugestão, peso e consulta de produtos).
* ``PR 1166``: Integração **FGF Tributária** — módulo contratável com base de produtos e sincronização com o parceiro.
* ``PR 1170``: Processamento automático da **FGF Tributária** — sincronização periódica e registro do último envio e da última aplicação.
* ``PR 1177``: **Auditoria** das alterações no Wincash Web (cadastros e financeiro) e **senha do dia** para acessar as configurações.

### 1.0.30 (07/08/2026)
**Wincash Web**
* ``PR 1121``: Novo módulo **Patrimônio** — cadastro de bens com foto, movimentações e histórico (comodato, empréstimo, transferência, manutenção, ajuste e baixa).

### 1.0.30 (06/08/2026)
**Wincash Web**
* ``PR 1107``: Padronização de **datas**; correções de saldo bancário, competência e centro de custos em Contas a Pagar.

### 1.0.28 / 21.1 (06/08/2026)
**Wincash Web**
* ``PR 1096``: Melhorias no **lançamento de Contas a Pagar** — formulário com tipo/número da NF, usuário, data e centro de custo; descrição alinhada ao plano de contas; coluna Plano de contas com tooltip.
* ``PR 1103``: Correção na **barra de seleção** das listagens.
* ``PR 1106``: Acesso local ao **Wincash Web** via **túnel Gsoft** — a interface passa a ser servida pelo próprio túnel.
**Gsoft API**
* ``PR 1104``: Correção de **referência repetida** na API.

### 1.0.25 / 20.1 (05/08/2026)
**Wincash Web**
* ``PR 1080``: Ampliação dos filtros avançados em **Contas a Receber** (região, categoria, forma de pagamento, cedente e período de recebimento); melhorias na listagem de clientes.
* ``PR 1090``: Módulo de **Cobrança** — consulta e geração de boletos, remessa e retorno CNAB, envio por e-mail e WhatsApp.
* ``PR 1091``: Melhorias no módulo **NFSe** — filtro por período, alíquota de ISS do emitente e correção do status cancelada indevido.
* ``PR 1093``: Correção no tratamento de **datas** na emissão de NFSe.
* ``PR 1094``: Padronização dos filtros de **data** em Contas a Receber e Contas a Pagar; novos filtros em Contas a Pagar; busca por observação, valor e documento.
* ``PR 1097``: **Calendário** de vencimentos em Contas a Receber.
**Gsoft API**
* ``PR 1084``: Registro da **versão da Gsoft API** na inicialização, para acompanhamento de atualizações.

### 1.0.17 / 16.1 (03/08/2026)
**Wincash Web**
* ``PR 1066``: Melhorias visuais e de filtros em **Contas a Receber** — período por intervalo de datas, filtros situacionais e seleção de cliente.
* ``PR 1067``: **Segmentação e privilégios** de usuário — controle de acesso por módulo e configurações.
* ``PR 1069``: Cadastro de **Plano de Contas**, com hierarquia em cascata.
* ``PR 1070``: Reestruturação do **menu principal** — acesso por módulos (Financeiro, Produtos, Clientes, Vendas, Fiscal e Dashboard) e favoritos.
* ``PR 1075``: Novo módulo **Dashboard** com indicadores e analytics.

### 1.0.8 / 11.1 (31/07/2026)
**Wincash Web**
* ``PR 1054``: Melhoria na **pesquisa do menu** do Wincash Web.
* ``PR 1057``: Relatório de **Saídas por Conta**, com resumo e detalhamento.
* ``PR 1062``: Melhorias no módulo de **NFSe** — seleção de itens de serviço, ações de SEFIN/configuração, registro de chave e exclusão de registros locais.
**Gsoft API**
* ``PR 1059`` / ``PR 1063``: Upload e correção de **fotos do cardápio digital** na API.

### 1.0.7 / 10.1 (28/07/2026)
**Wincash Web**
* ``PR 1038``: Módulo de **NFSe** (padrão nacional) em Vendas — listagem, detalhe, emissão, cancelamento e DANFSe/PDF.
* ``PR 1041``: Correção na sincronização de **tabelas de preço** no cadastro de produtos (custo e margem).
* ``PR 1042``: Relatório **Curva ABC de Compras**, com gráficos e exportação para Excel/PDF.
* ``PR 1044``: Melhoria na sincronização de **tabelas de preço** — inclusão de margem e margem de lucro.
* ``PR 1045``: Melhorias no **cadastro de produtos** — natureza do produto, classificação mercadológica e ajustes de layout e campos.
* ``PR 1048``: Relatório de **Prazo Médio de Compras**, com gráficos e exportação para Excel/PDF.
**Gsoft API**
* ``PR 1031``: Cancelamento e consulta de **NFSe** no Portal Nacional.
* ``PR 1039``: Acesso remoto via **túnel Gsoft** para integração com o Wincash Web.

### 1.0.6 (25/07/2026)
**Wincash Web**
* ``PR 1028``: Listagem de produtos com **cor do produto** na linha; ordenação das tabelas de preço por descrição.
* ``PR 1029``: **Contas a pagar recorrentes** — cadastro e gestão de recorrências na tela de Contas a Pagar.
* ``PR 1033``: Ajustes visuais e de navegação — atalhos, campos de data, cadastro de clientes (**Grupos**/regiões); remoção de itens de menu não utilizados.

### 1.0.4 / 9.1 (20/07/2026)
**Wincash Web**
* ``PR 577``: Opções **salvar e descartar** em formulários do Wincash Web.
* ``PR 646``: Indicador de **carregamento** nas telas do Wincash Web.
* ``PR 647``: Atualização da interface do **Wincash Web**.
* ``PR 713``: Melhorias no cabeçalho e botões do **cadastro de produtos**.
* ``PR 742``: **Transferência de produtos** entre lojas.
* ``PR 760``: Histórico de **estoque**.
* ``PR 765``: Melhorias na interface do **Wincash Web**.
* ``PR 651``: Correção do título e do logo na aba do navegador.
* ``PR 664``: **Cadastro de produtos** no Wincash Web.
* ``PR 672``: Sessão expirada redireciona corretamente para o **login**.
* ``PR 679``: Submenus no menu **Compras**.
* ``PR 681``: Correções visuais e de usabilidade no **cadastro de produtos**.
* ``PR 689``: Filtro de produtos por **fornecedor** no pedido de compras.
* ``PR 692``: **Cadastro de produtos**.
* ``PR 694`` / ``PR 695`` / ``PR 696`` / ``PR 697``: Menu reorganizado e mais intuitivo.
* ``PR 699``: Melhorias no **menu principal**.
* ``PR 706``: Ordem de serviços realocada para a aba **Vendas**.
* ``PR 707``: Melhorias no **menu principal**.
* ``PR 710``: Correção na abertura do Wincash Web.
* ``PR 711``: Menu reorganizado e mais intuitivo.
* ``PR 724``: Tela de **Contas a Pagar** com filtros.
* ``PR 725``: Novo layout de **contas a receber**.
* ``PR 726``: Botão **nova conta a receber**.
* ``PR 728``: Novo layout de **pedidos de compra**.
* ``PR 729``: Pedidos de compra — layout interno, calendário nas datas, busca aprimorada e fases do pedido.
* ``PR 734``: Mini tabela de estoque no cadastro de produtos — destaque por **quantidade**.
* ``PR 738``: Correções de interface no **pedido de compras** (layout e campos).
* ``PR 740``: Títulos e filtros de colunas mais claros nas listagens.
* ``PR 747``: Mini tabela de estoque no cadastro de produtos — destaque por **quantidade** (em vez de locais).
* ``PR 764``: Fluxo de **orçamentos** no Wincash Web.
* ``PR 778``: Renovação automática da sessão e melhor carregamento de empresas após o login.
* ``PR 781``: Validação de sessão e melhorias no login.
* ``PR 792``: Menos ruído visual no histórico de movimentação.
* ``PR 793``: Melhor contraste dos atalhos no **cabeçalho** das páginas.
* ``PR 794``: Melhoria na verificação de **autorização** de acesso.
* ``PR 795``: Reorganização da ordem dos itens do **menu** (incluindo Fluxo de Orçamentos em Vendas e Relatórios).
* ``PR 824``: Módulo de **nota de entrada** no Wincash Web.
* ``PR 848``: Melhorias em **contas a receber**.
* ``PR 850``: Tela de **movimentação bancária**.
* ``PR 852``: Unidade de importação e sugestões de formação de preços na **nota fiscal de entrada**.
* ``PR 856``: Campo **data de entrada** na nota fiscal de entrada.
* ``PR 857``: Layout mais consistente nas listagens de Contas a Pagar, Contas a Receber e correlatas.
* ``PR 867``: Tela de **cadastro de clientes** no Wincash Web.
* ``PR 921``: Botão **consultar vendas** na aba Vendas.
* ``PR 944``: Melhorias de **filtro e pesquisa** em Contas a Pagar.
* ``PR 945``: Melhorias na **baixa de títulos** em Contas a Pagar.
* ``PR 949``: Aba de **calendário** em Contas a Pagar — títulos por data e totais.
* ``PR 951``: Simplificação da configuração de privilégios em **Contas a Pagar**.
* ``PR 953``: Seleção de múltiplas linhas e filtros de situação em **Contas a Receber**.
* ``PR 955``: Novos filtros na página de **Contas a Receber**.
* ``PR 956``: Baixa de títulos em Contas a Receber com juros e descontos; seleção de múltiplos títulos.
* ``PR 957``: Novos filtros na listagem de **baixas** em Contas a Receber.
* ``PR 976``: Status de sincronização do **manifesto** e funções relacionadas.
* ``PR 985``: Suporte a **multi-emitente** no Wincash Web.
* ``PR 999``: Campos do cadastro de clientes em **caixa alta**; correção no campo de CNPJ.
* ``PR 1000``: Melhorias no **cadastro de produtos** — formação de preço, ajuste de estoque, código de barras e histórico de estoque.
* ``PR 1002``: Cadastro de produtos no fluxo de **nota fiscal de entrada**, com validação de código de barras e categorias.
* ``PR 1005``: Melhorias na listagem de **notas do manifesto** (busca e filtro por data).
* ``PR 1007``: Melhorias no processamento de **notas fiscais e manifesto** — associação de produtos, validação de eventos e atualização de cache.
* ``PR 1009``: Persistência do rascunho de **formação de preços** na nota fiscal de entrada.
* ``PR 1010``: Ampliação do **cadastro de produtos** — opções de tipo, tabelas de preço, estoque mínimo/máximo, exibição no PDV e formação de preços.
* ``PR 1011``: Formação de preços com **iFood** na nota fiscal de entrada.
* ``PR 1018``: Melhorias visuais na tela de **nota fiscal de entrada** e manifesto (layout e responsividade).
* ``PR 1019``: Tela **Sobre** com versão do aplicativo e status da API.
* ``PR 1020``: Ajustes visuais na **listagem de produtos** (busca e layout).
* ``PR 1021``: Melhorias nas **listagens** de clientes e produtos — filtros de status, busca e layout dos filtros.
**Gsoft API**
* ``PR 915``: Integração com **WhatsApp** na Gsoft API.
* ``PR 995``: Suporte a **fotos de produtos** na API.

### Gsoft API 8.1 (24/06/2026)
**Gsoft API**
* ``PR 838``: Correção na emissão de **NF-e** — evita reprocessar nota já existente.
* ``PR 839``: Exibição mais clara das **mensagens de erro**.
* ``PR 840``: Estrutura inicial de emissão de **NFS-e** na API.
* ``PR 843``: Maior estabilidade na emissão de **NFC-e** (conexão com a SEFAZ e novas tentativas em falha).
* ``PR 853``: Melhorias na integração com **WhatsApp**.
* ``PR 862``: Estrutura inicial de emissão de **NFS-e** na API.
* ``PR 879``: Melhoria na emissão de **NF-e** — limpeza de reservas temporárias e melhor tratamento de erros e respostas da SEFAZ.
* ``PR 911``: Correção no salvamento de **XML de NFSe**.
* ``PR 913``: Salvamento de **XML de DF-e** na Gsoft API.

### Gsoft API 6.7 (03/06/2026)
**Wincash Web**
* ``PR 515``: Busca de **CEP** (ViaCEP).
* ``PR 552`` / ``PR 553``: Busca e menu horizontal do **usuário** (favoritos).
* ``PR 554``: Atalhos de usuário no **painel** (favoritos e atalhos personalizados).
* ``PR 582``: Indicador de **carregamento** nas telas do Wincash Web.
* ``PR 583``: Cadastro de **usuários, funcionários, entregadores e contador**.
**Gsoft API**
* ``PR 493``: Melhoria na validação de **certificado digital** na API.
* ``PR 782``: Validação de sessão na API.
* ``PR 783``: Validação de sessão e seleção de **ambiente** (produção/homologação) na emissão de NF-e.
* ``PR 799``: Seleção de **ambiente** (produção/homologação) na emissão de NF-e.
* ``PR 823``: Integração da API com o Wincash Web.
* ``PR 828``: Melhoria na conexão em tempo real com o Wincash Web — maior estabilidade e reconexão automática.

### Gsoft API 6.5 (22/05/2026)
**Gsoft API**
* ``PR 542``: Conexão em tempo real entre Wincash Web e Gsoft API.
* ``PR 584``: Cadastro de **usuários, funcionários, entregadores e contador** na API.
* ``PR 585``: Reconexão automática quando a empresa perde o vínculo na conexão.
* ``PR 595``: Melhorias de estabilidade na conexão em tempo real com o Wincash Web.
* ``PR 775``: Correção do redirecionamento para as páginas web.
* ``PR 776``: Preparação do fluxo de **cancelamento de NFC-e**.
* ``PR 779``: CNPJ da empresa incluído na sessão de autenticação.
