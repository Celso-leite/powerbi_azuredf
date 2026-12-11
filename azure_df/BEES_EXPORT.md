# Espelhamento para a BEES

O pipeline `pl_bees_export` copia as subpastas base de `fatos/`, `dimensoes/`
e `metas/` do container `powerbi` da conta `datalakeokajimapbi` para o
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
| Verbas | `fatos/relatorio_verbas/fatoverba_listagem_pbi`, `fatos/relatorio_verbas/fatoverba_resumo_pbi`, `fatos/relatorio_verbas/fatoverba_aplicacao_pbi`, `fatos/relatorio_verbas/fatoverba_recebimento_pbi` |
| Dimensões | `dimensoes/dimcliente_pbi`, `dimensoes/dimproduto_pbi`, `dimensoes/dimfornecedor_pbi`, `dimensoes/dimfilial_pbi`, `dimensoes/dimrca_pbi`, `dimensoes/dimrota_pbi`, `dimensoes/dimrotacobertura_pbi`, `dimensoes/dimtelevendas_pbi`, `dimensoes/dimperiodo`, `dimensoes/dimmotivodevolucao_pbi`, `dimensoes/dimcabecalhopedidovenda_pbi` |
| Metas | `metas/fatometarca_pbi`, `metas/fatometafornecedor_pbi`, `metas/fatometageral_pbi`, `metas/fatometageralfornec_pbi`, `metas/fatometaproduto_pbi` |

As quatro fatos de verbas (`pl_relatorio_verbas_oracle_adls`, um Parquet por
tabela, regravado a cada execução do `Trigger_fatos`) entraram no recorte em
11/12/2026, a pedido do responsável.

Ficam de fora, entre outras: OK360, Hit KC/Loreal, relatórios WinThor,
comissões, campanhas e metas de campanha (PEX, extras), potencial,
cancelamento, rebaixador, preços, promoções, grupos, carregamento e rota
logística. Para acrescentar uma tabela, inclua o caminho completo
(`<pasta>/<subpasta>`) na lista e rode uma carga completa.

`dimensoes/dimperiodo` não tem gatilho de atualização no ADF: é copiada na
carga completa e de novo só quando o arquivo de origem mudar.

## Parâmetros

| Parâmetro | Padrão | Uso |
| --- | --- | --- |
| `pastas` | As 24 subpastas do recorte | Caminhos completos copiados com suas subpastas. Não use as pastas raiz (`fatos`, `dimensoes`, `metas`), que levariam tudo. |
| `carga_completa` | `false` | Use `true` para copiar os arquivos modificados desde 01/01/2000 UTC, sem aplicar a janela diária. |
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
   só depois que todas as cópias terminam com sucesso. Confira `carga_utc` e
   `run_id` para confirmar que o marcador é da execução esperada. O marcador de
   uma carga anterior pode continuar presente se a carga atual falhar.
4. `Trigger_bees` foi ativado em 11/12/2026. Ele está agendado para 03:00 todos os dias
   no fuso `E. South America Standard Time`. O horário fica na única janela sem
   cargas de origem no container `powerbi` (fatos às 00:42 e depois só às 04:42;
   dimensões e metas às 22:44/22:47 e depois às 04:44/04:47). Cópia durante uma
   carga de origem pode falhar ou levar um mês pela metade, porque as origens
   apagam e regravam os arquivos.

Arquivos apagados na origem continuam no destino. O mesmo vale para as pastas
que saíram do recorte: elas ficam paradas no `bees-export` até o responsável
apagá-las. Quando for necessário
limpar o espelho, o responsável apaga os arquivos do destino e refaz a carga
com `carga_completa = true`. Se uma interrupção deixar arquivos fora da
janela de 26 horas, use a carga completa ou amplie `horas_janela` para
cobrir o período perdido.
