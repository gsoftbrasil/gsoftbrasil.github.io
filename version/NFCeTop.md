# NFCeTop 350 / NFCeMonitor
[Download NFCeTop](https://servidor.gsoft.com.br/NFCeTop/350/NFCeTop.exe) · NFCeTop e NFCeMonitor são documentados juntos nesta linha de versão.

### 350.1 (21/12/2026)
**NFCeTop**
* ``PR 1801``: Protege a numeração da NFC-e contra saltos inesperados e evita que números isolados avancem a sequência.
* ``PR 1830``: Avisa sobre emitentes com CNPJ ou inscrição estadual duplicados e impede salvar o cadastro duplicado.

### 336.2 (15/12/2026)
**NFCeTop**
* ``PR 2417``: Completa o endereço do destinatário a partir de consulta à ReceitaWS quando os dados cadastrados não estão disponíveis.

### 336.1 (15/12/2026)
**NFCeTop**
* ``PR 2405``: Gera os campos da Reforma Tributária na NFC-e sem depender da opção específica do emitente.
* ``PR 2415``: Usa o endereço cadastrado do destinatário identificado pelo CNPJ ao preencher os dados da NFC-e.

### 335.2 (04/12/2026)
**NFCeTop**
* ``PR 2320``: Reconhece o regime contábil do **MEI** no cadastro do emitente e na emissão da NFC-e.

___

# NFCeTop 330 / NFCeMonitor
[Download NFCeTop](https://servidor.gsoft.com.br/NFCeTop/330/NFCeTop.exe) · NFCeTop e NFCeMonitor são documentados juntos nesta linha de versão.

A numeração do NFCeTop passou da linha **322** para a **330** (não há versões 323 a 329 publicadas nas releases).

### 330.1 (02/09/2026)
**NFCeTop**
* ``PR 1308``: Correção no **somatório da base de cálculo do ICMS** (CST 20) — arredondamento em 2 casas, evitando rejeição do cupom na Sefaz.

___

# NFCeTop 322 / NFCeMonitor
[Download NFCeTop](https://servidor.gsoft.com.br/NFCeTop/322/NFCeTop.exe) · NFCeTop e NFCeMonitor são documentados juntos nesta linha de versão.

### 322.2 (27/04/2026)
**NFCeTop**
* ``PR 741``: Correção do **NCM** — só zera o NCM quando ele já estiver vazio ou zerado (evita limpar NCM válido).

### 322.1 (06/04/2026)
**NFCeTop**
* ``PR 658``: Informação adicional ao Fisco (LC 214/2025) quando algum item possui CST de PIS/COFINS **06**.

___

# NFCeTop 321 / NFCeMonitor
[Download NFCeTop](https://servidor.gsoft.com.br/NFCeTop/321/NFCeTop.exe) · NFCeTop e NFCeMonitor são documentados juntos nesta linha de versão.

### 321.3 (02/04/2026)
**NFCeTop**
* ``PR 655``: Correção na totalização de **IBS e CBS** quando o valor do produto é menor que 1 centavo.

### 321.2 (02/04/2026)
**NFCeTop**
* ``PR 653``: Correção ao salvar totais da **reforma tributária (RTC)**.
* ``PR 654``: Correção na geração das **tags da reforma tributária** (posição correta do dataset antes de emitir a NFC-e).

___

# NFCeTop 305 / NFCeMonitor
[Download NFCeTop](https://servidor.gsoft.com.br/NFCeTop/305/NFCeTop.exe) · NFCeTop e NFCeMonitor são documentados juntos nesta linha de versão.

### 305.7 (17/02/2026)
**NFCeTop**
* ``PR 523``: Correção relacionada à placa de rede.

### NFCeMonitor (01/02/2026)
* ``PR 503``: Timer para minimizar o monitor em 2 segundos; processamento automático passa a executar o botão filtrar; validação apenas de notas modelo 65; migração da chave ATIVAR_AUTOMATICAMENTE para clientes que ainda usavam a key antiga.

### 305.6 (29/01/2026 e 10/02/2026)
**NFCeTop**
* ``PR 517``: Ajuste na senha do dia na tela de configuração.
**NFCeMonitor**
* ``PR 495``: Correção de encoding em arquivos.
* ``PR 496``: Ajustes em contingência e cupons rejeitados.

### 305.5 (30/12/2025)
* ``PR 428``: Hotfix para erro HTTP.

### 305.4 (26/12/2025)
* ``PR 425``: Hotfix para erro 503.

### 305.3 (11/12/2025)
* ``PR 415``: Correção no cupom gerado.

### 305.1 (11/12/2025)
* Lançamento da linha 305 do NFCeTop e do NFCeMonitor (incluída na release Wincash 3005.1).

___

# NFCeTop 302 / NFCeMonitor
[Download](https://servidor.gsoft.com.br/NFCeTop/302/NFCeTop.exe)

### 302.2 (11/11/2025)
**NFCeTop e NFCeMonitor**
* ``PR 361``: Novos logs para monitoramento e ajuste na interface.
* ``PR 363``: Exibição da data de validade do certificado ao buscar.
* ``PR 364``: Correção de caractere inválido na ordenação (inutilização por números faltantes).

### 302.1 (05/11/2025)
* O log do sistema agora é obrigatório.
* Criados mais logs de monitoramento.
* Corrigido erro de duplicidade ao emitir cupom que não teve retorno da Sefaz.
* **NFCeMonitor:** aprimorada inutilização por números faltantes.

___

# NFCeTop 301
[Download](https://servidor.gsoft.com.br/NFCeTop/301/NFCeTop.exe)

### 301.5 (22/10/2025)
* Corrigido erro onde o sistema reservava numeração de cupom não transmitido.

### 301.4 (22/10/2025)
* O sistema agora lê a alíquota de ICMS direto do cadastro do produto e não mais da tabela de ICMS.

### 301.3 (16/10/2025)
* Criada senha do dia para tela de configuração.
* Criada configuração para encerrar automaticamente se o Wincash não estiver aberto.

### 301.2 (09/10/2025)
* ``Ticket 9374``: Criado parâmetro para fechar o NFCeTop automaticamente quando não houver uma instância do Wincash ativa.
* ``Ticket 287``: Aprimoramento do modo contingência.
* ``PR 288``: Corrigido filtro de notas pendentes ao excluir registros não utilizados na retransmissão do cupom.

___

# NFCeTop 300
[Download](https://servidor.gsoft.com.br/NFCeTop/300/NFCeTop.exe)

### 300.3 (17/09/2025)
* ``PR 257``: O sistema não entra mais em modo de contingência em mensagens de erro.

### 300.2 (03/09/2025)
- Inutilização de números em massa no NFCeTop.

___

# NFCeTop 106
[Download](https://servidor.gsoft.com.br/NFCeTop/106/NFCeTop.exe)

### 106.2 (21/08/2025)
- Criada configuração para não permitir que o NFCeTop vá para a bandeja do Windows.

### 106.1 (23/07/2025)

``Ticket 9260``
- Agora, ao finalizar uma venda, os seguintes dados essenciais serão copiados para uma nova tabela chamada NFe_Titulos
  - Codigo, CodTitulo, CodVenda, CodCliente, Emissao, Vencimento, Valor, ValorRecebido, Recebimento, Desconto, NumDocto, CodFormaPagto e FormaPagto.
  - O objetivo é preservar os dados originais da venda, evitando inconsistências durante a emissão do cupom fiscal. Anteriormente, em casos de recebimentos parciais, ocorria o erro "Ausência de troco na emissão do cupom", pois eram gerados múltiplos títulos com valores diferentes do valor original da venda. Com essa nova abordagem, os dados são fixados no momento do fechamento da venda, garantindo maior integridade e consistência na geração do cupom.
