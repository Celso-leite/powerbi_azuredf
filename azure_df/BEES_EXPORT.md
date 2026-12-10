# Espelhamento para a BEES

O pipeline `pl_bees_export` copia `fatos/`, `dimensoes/` e `metas/` do
container `powerbi` da conta `datalakeokajimapbi` para o container
`bees-export` da conta `stokajimabees`. Preserva os nomes, as subpastas e
o conteúdo dos arquivos, sem filtrar linhas ou colunas. O job da BEES no
Databricks lê o destino.

## Parâmetros

| Parâmetro | Padrão | Uso |
| --- | --- | --- |
| `pastas` | `["fatos", "dimensoes", "metas"]` | Pastas copiadas com suas subpastas. |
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
4. Depois de publicar e conferir a primeira carga, o responsável pode ativar
   `Trigger_bees`. Ele vem parado e está agendado para 03:00 todos os dias
   no fuso `E. South America Standard Time`. O horário fica na única janela sem
   cargas de origem no container `powerbi` (fatos às 00:42 e depois só às 04:42;
   dimensões e metas às 22:44/22:47 e depois às 04:44/04:47). Cópia durante uma
   carga de origem pode falhar ou levar um mês pela metade, porque as origens
   apagam e regravam os arquivos.

Arquivos apagados na origem continuam no destino. Quando for necessário
limpar o espelho, o responsável apaga os arquivos do destino e refaz a carga
com `carga_completa = true`. Se uma interrupção deixar arquivos fora da
janela de 26 horas, use a carga completa ou amplie `horas_janela` para
cobrir o período perdido.
