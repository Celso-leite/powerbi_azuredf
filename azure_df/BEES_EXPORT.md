# Espelhamento para a BEES

O pipeline `pl_bees_export` copia subpastas de `fatos/`, `dimensoes/`, `metas/`,
`tarefas/`, `positivakc/` e `campanhas_extra/` do container `powerbi` da conta `datalakeokajimapbi` para o
container `bees-export` da conta `stokajimabees`. Preserva os nomes, as
subpastas e o conteúdo dos arquivos, sem filtrar linhas ou colunas. O job da
BEES no Databricks lê o destino.

## Recorte (11/12/2026)

O responsável definiu que a BEES recebe só as tabelas base para reproduzir os
indicadores de venda (pedido), faturamento, devolução, estoque e metas dos
relatórios da diretoria. A lista saiu das dependências das medidas do Modelo
Oficial e da Base Comercial Oficial.

| Grupo | Subpastas |
| --- | --- |
| Fatos | `fatos/fatopedidovenda_pbi`, `fatos/fatofaturamento_pbi`, `fatos/fatodevolucao_pbi`, `fatos/fatoestoqueatual_pbi` |
| Verbas | `fatos/relatorio_verbas/fatoverba_listagem_pbi`, `fatos/relatorio_verbas/fatoverba_resumo_pbi`, `fatos/relatorio_verbas/fatoverba_aplicacao_pbi`, `fatos/relatorio_verbas/fatoverba_recebimento_pbi`, `fatos/relatorio_verbas/fatoverba_aplicacao_sku_pbi` (desde a criação da view, migration `20261216_01`) |
| Dimensões | `dimensoes/dimproduto_pbi`, `dimensoes/dimfilial_pbi`, `dimensoes/dimrota_pbi`, `dimensoes/dimrotacobertura_pbi`, `dimensoes/dimtelevendas_pbi`, `dimensoes/dimperiodo`, `dimensoes/dimmotivodevolucao_pbi`, `dimensoes/dimcabecalhopedidovenda_pbi` |
| Metas | `metas/fatometarca_pbi`, `metas/fatometafornecedor_pbi`, `metas/fatometageral_pbi`, `metas/fatometageralfornec_pbi`, `metas/fatometaproduto_pbi` |
| Cancelamento, preço e promoções (14/12/2026) | `fatos/fatocancelamento_pbi`, `fatos/fatotabelapreco_pbi`, `dimensoes/dimregiaopreco_pbi`, `dimensoes/dimprecocliente_pbi`, `dimensoes/promos_bees_sv_rca`, `fatos/fatopromocaodesconto_pbi`, `fatos/fatopedidorebaixador_pbi` |
| Metas extras, PEX e previsões (14/12/2026) | `metas/fatometageralokj2026_pbi`, `metas/fatodesempenhoramoatividade_pbi`, `metas/fatometarcaextra_pbi`, `metas/fatometafornecedorextra_pbi`, `metas/fatometaprodutoextra_pbi`, `metas/fatometaclienteextra_pbi`, `metas/fatometafornecedorpex_pbi`, `metas/fatometaprodutopex_pbi`, `metas/fatometaclientepex_pbi`, `metas/fatometacliprodpex_pbi`, `metas/fatometabaseexpo_pbi`, `metas/fatometaprevsemanal_pbi`, `metas/fatometaprodutox_pbi`, `metas/fatometageralfornecddd_pbi`, `metas/fatometasemanapasta_pbi`, `metas/fatometasemanaregiao_pbi`, `metas/fatometaexpo_pbi` |
| Relatórios WinThor (14/12/2026) | `fatos/relatorios_winthor/OKJ_3315_WINTHOR`, `fatos/relatorios_winthor/OKJ_8325_WINTHOR`, `fatos/relatorios_winthor/OKJ_286_WINTHOR`, `fatos/relatorios_winthor/OKJ_105_WINTHOR` |
| Logística (14/12/2026) | `fatos/fatorotalog_pbi` |
| Campanhas e Hit (14/12/2026) | `dimensoes/okj_campanhasc`, `dimensoes/okj_campanhasi`, `fatos/fatohitkc_pbi`, `fatos/fatohitloreal_pbi`, `positivakc/positivakc_resultados`, `campanhas_extra/campanhaext_pbi`, `campanhas_extra/campanhaexti_pbi`, `campanhas_extra/campanhaext_apuracao_pbi`, `campanhas_extra/campanhaext_apuracao_pedido_pbi` |
| Execução em campo (14/12/2026) | `tarefas/dimtarefa_pbi.parquet`, `tarefas/fatotarefa_pbi.parquet`, `fatos/okj360_base_desdobrada_pbi`, `fatos/ok360_agenda`, `fatos/ok360_planos`, `fatos/ok360_carteira`, `fatos/ok360_participantes`, `fatos/ok360_metas_dia`, `fatos/ok360_motivos` |
| Eventos (14/12/2026) | `fatos/mechanics`, `fatos/mechanic_purchase_history_products`, `fatos/fatovendas_rn_pbi`, `fatos/fatovendas_super_norte_pbi` |

As quatro fatos de verbas (`pl_relatorio_verbas_oracle_adls`, um Parquet por
tabela, regravado a cada execução do `Trigger_fatos`) entraram no recorte em
11/12/2026, a pedido do responsável. A quinta, `fatoverba_aplicacao_sku_pbi`
(verba por produto, view `OKJ_FATOVERBA_APLICACAO_SKU_PBI`), entra pelo mesmo
pipeline, em resposta ao item 2 da devolutiva da BEES. A view é criada pela
migration `20261216_01_criar_view_verba_aplicacao_sku` do repositório
`queries`: publique os pipelines só depois dela, senão a cópia falha.

Em 14/12/2026 entraram 51 subpastas que já existiam no container `powerbi`,
pedidas pela BEES na devolutiva de 11/12/2026 (assuntos 3.1 a 3.9 e os
relatórios WinThor citados no bloco 4). As pastas `tarefas/dimtarefa_pbi.parquet`,
`tarefas/fatotarefa_pbi.parquet`, `positivakc/positivakc_resultados`,
`metas/fatometageralokj2026_pbi` e `metas/fatodesempenhoramoatividade_pbi` não
são gravadas por pipelines deste repositório: os caminhos vêm das consultas dos
modelos, e o horário de atualização segue o processo que as grava.

Nas pastas particionadas por mês (`fatopromocaodesconto_pbi`,
`fatopedidorebaixador_pbi`), os modelos leem só os arquivos com sufixo
`_AAAAMM.parquet`; arquivos sem esse sufixo são sobras de cargas antigas.

Ficam de fora, entre outras: potencial, grupos, mapas e, por decisão da
gerência (14/12/2026), os pagamentos de comissão e de campanha
(`fatos/rca_extrato_pagamentos` e `fatos/comissoes`). As tabelas que existem
só nos modelos (regras de BU, faixas de DDE, metas manuais e outras) estão
descritas em `TABELAS_SO_POWER_BI.md`, no projeto BEES_Comercial do
repositório `queries`. Para acrescentar uma tabela, inclua o caminho completo
(`<pasta>/<subpasta>`) na lista e rode uma carga completa.

## Tabelas tratadas, sem dados pessoais (14/12/2026)

Por decisão do responsável, sete tabelas não são copiadas como arquivo: o
pipeline lê a origem com uma consulta de colunas explícitas e grava o Parquet
direto no `bees-export`, no mesmo caminho e nome de arquivo da origem. As
consultas ficam nos parâmetros `tabelas_tratadas_supabase` e
`tabelas_tratadas_oracle` e rodam completas. As 4 do Supabase rodam em toda
execução; as 3 do Oracle, só nas execuções com `copiar_tratadas_oracle = true`
(a das 03:00; ver "Agendamento").

As três tabelas do Oracle passam por duas etapas (14/12/2026). A conexão do
Oracle roda no runtime de integração do servidor da Okajima
(`integrationRuntimeOkajimaWINT`), e o firewall do `stokajimabees` não aceita
esse servidor: a primeira execução falhou com `AuthorizationFailure`. Por isso,
`Copiar_tabela_oracle` grava o Parquet em
`datalakeokajimapbi/powerbi/bees_passagem/<pasta>/` (dataset
`ds_adls_dynamic_okj`, o mesmo do `pl_relatorios_winthor_oracle_adls`), e
`Enviar_tabela_oracle`, no runtime da Azure, copia o arquivo para o
`bees-export`, no mesmo caminho e nome. A segunda etapa só roda se a primeira
terminar com sucesso. Cada execução sobrescreve os arquivos da passagem, que
já estão sem os dados pessoais.

| Tabela | Origem | Sai | Só para empresa (documento com 14 dígitos) |
| --- | --- | --- | --- |
| `dimensoes/dimcliente_pbi` | Supabase (mesma consulta do `pl_dimensoes`) | `emailcliente` | `cpf_cnpj`, `cep`, `endereco`, `latitude`, `longitude` |
| `dimensoes/dimrca_pbi` | Supabase | `cpf`, `emailrca`, `emailsupervisor`, `emailgerente`, `telefonerca`, `telefonesupervisor`, `tamanho_camisa` | — |
| `dimensoes/dimfornecedor_pbi` | Supabase | `email_fornecedor`, `telefone_comercial`, `contato_comercial`, `email_comprador`, `celular_comprador` | `cnpj_cpf_fornecedor`, `inscricao_estadual`, `cep_fornecedor` |
| `dimensoes/dimcarregamento_pbi` | Supabase | `motorista`, `placaveiculo` | — |
| `fatos/relatorios_winthor/OKJ_8101_WINTHOR` | Oracle | `CNPJ_AUX`, `OBSERVACAO` | `CNPJ`, `CEP` |
| `fatos/relatorios_winthor/OKJ_8154_WINTHOR` | Oracle | `CNPJ_AUX`, `EMAIL`, `TELEFONE`, `OBSERVACAO_CLIENTE`, `OBSERVACAO_RCA` | `CPF_CNPJ`, `ENDERECO` |
| `fatos/relatorios_winthor/OKJ_8202_WINTHOR` | Oracle | `OBSERVACAO`, `EMAIL`, `INSTAGRAM`, `RG`, `CPF`, `CNPJ`, `DATA_NASCIMENTO`, `CIDADE`, `BAIRRO`, `CEP`, `TELEFONE`, `TAMANHO_CAMISA`, `RAZAO_SOCIAL` | — |

Na coluna "Só para empresa", o valor vem vazio quando o CPF/CNPJ não tem 14
dígitos (pessoa física). Nomes e razões sociais continuam. Uma coluna nova na
origem não chega à BEES até ser incluída na consulta. Até 11/12/2026,
`dimcliente_pbi`, `dimrca_pbi` e `dimfornecedor_pbi` eram copiadas completas;
a primeira execução tratada sobrescreve esses arquivos no destino.

`dimensoes/dimperiodo` não tem gatilho de atualização no ADF: é copiada na
carga completa e de novo só quando o arquivo de origem mudar.

## Parâmetros

| Parâmetro | Padrão | Uso |
| --- | --- | --- |
| `pastas` | As 73 subpastas copiadas como arquivo | Caminhos completos copiados com suas subpastas. Não use as pastas raiz (`fatos`, `dimensoes`, `metas` e as demais), que levariam tudo. Uma subpasta inexistente faz a cópia falhar e impede o `_pronto.json`. |
| `tabelas_tratadas_supabase`, `tabelas_tratadas_oracle` | As 4 e as 3 tabelas tratadas | Pasta, arquivo e consulta de cada tabela gravada sem dados pessoais. |
| `carga_completa` | `false` | Use `true` para copiar os arquivos modificados desde 01/01/2000 UTC, sem aplicar a janela diária. |
| `copiar_tratadas_oracle` | `true` | Com `false`, pula as 3 tabelas tratadas do Oracle. Usado na execução por hora, para não consultar o Oracle de produção a cada hora. As 4 do Supabase rodam sempre. |
| `horas_janela` | `26` | Na carga incremental, seleciona arquivos pela última modificação na origem, em UTC. |

## Permissões

Atribua estas permissões à identidade gerenciada do sistema do `adf-okajima`.

- **Leitor de Dados do Blob de Armazenamento** no container `powerbi`.
- **Colaborador de Dados do Blob de Armazenamento** no container `bees-export`.

Em cada conta com firewall, habilite a exceção de acesso para serviços
confiáveis da Microsoft. A gravação do marcador também depende da conexão
existente `PostgreSupabase` (uma consulta sem tabela gera a linha do JSON). Se o
Supabase estiver fora, as cópias terminam mas o marcador não é atualizado e a
BEES não lê: rode de novo quando ele voltar.

## Primeira carga e conferência

1. No ADF Studio, abra `pl_bees_export` e execute em **Debug** com
   `carga_completa = true`.
2. Confira o `filesCopied` na saída de cada atividade `Copiar_pasta`,
   identificada pela propriedade `Pasta`.
3. Confira o sucesso de `Gravar_pronto`, que sobrescreve `bees-export/_pronto.json`
   só depois que todas as cópias (`Copiar_pasta`, `Copiar_tabela_supabase`,
   `Copiar_tabela_oracle` e `Enviar_tabela_oracle`) terminam com sucesso. Confira `carga_utc` e
   `run_id` para confirmar que o marcador é da execução esperada. O marcador de
   uma carga anterior pode continuar presente se a carga atual falhar.
4. Confira o agendamento na seção seguinte.

## Agendamento (18/12/2026)

A pedido da BEES, a cópia passou a rodar a cada hora. São dois gatilhos, ambos
no fuso `E. South America Standard Time`:

| Gatilho | Horário | Parâmetros | O que copia |
| --- | --- | --- | --- |
| `Trigger_bees` | 03:00 | `copiar_tratadas_oracle = true`, `horas_janela = 26` | As 73 pastas e as 7 tabelas tratadas. A janela de 26 horas recupera o que uma execução por hora tenha perdido. |
| `Trigger_bees_hora` | :55 de 00h e de 04h a 23h | `copiar_tratadas_oracle = false`, `horas_janela = 3` | Os arquivos das 73 pastas alterados nas últimas 3 horas e as 4 tabelas tratadas do Supabase (cliente, RCA, fornecedor e carregamento). |

As origens do container `powerbi` apagam e regravam os arquivos, e cópia
durante uma carga pode falhar ou levar um mês pela metade. O minuto 55 fica
depois das cargas de origem: fatos às :42, dimensões e relatórios WinThor às
:44 e metas às :47. Entre 16/12 13:42 e 18/12 10:47 (1.000 execuções), a última
terminou às :49:27 e a mais longa foi o `pl_dimensoes_incremental`, com 4,7
minutos. De 01h a 03h não há carga de origem, e a das 03:00 fica sozinha. Os
dias 1 e 2 do mês (`Trigger_mensal`, 06:44 e 11:44) não estavam na amostra.
O pipeline tem concorrência 1: se uma execução atrasar, a seguinte espera.

As 4 dimensões do Supabase vão a cada hora, para que cliente, RCA,
fornecedor e carregamento novos acompanhem os pedidos. As 3 tabelas do Oracle
(`OKJ_8101`, `OKJ_8154` e `OKJ_8202`) ficam com a foto das 03:00 até o dia
seguinte. Cada
execução bem-sucedida, por hora ou diária, regrava o `_pronto.json` com o seu
`run_id`. Uma leitura da BEES que coincida com uma cópia pode pegar arquivos
novos e antigos misturados: o job deles confere que o `run_id` não mudou entre
o início e o fim da leitura.

Arquivos apagados na origem continuam no destino. O mesmo vale para as pastas
que saíram do recorte: elas ficam paradas no `bees-export` até o responsável
apagá-las. Quando for necessário
limpar o espelho, o responsável apaga os arquivos do destino e refaz a carga
com `carga_completa = true`. Se uma interrupção deixar arquivos fora da
janela de 26 horas, use a carga completa ou amplie `horas_janela` para
cobrir o período perdido.
