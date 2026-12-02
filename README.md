# PlanilhaON

Visualizador de planilhas em uma única página HTML. Abra um arquivo **CSV** ou **XLSX**, pesquise, filtre como no Excel, ordene, imprima e exporte o resultado, tudo direto no navegador.

Não precisa de instalação, servidor, banco de dados nem bibliotecas externas. É só um arquivo `.html`, e os dados **não saem do seu computador**.

## Recursos

- **CSV e XLSX**: abre arquivos `.csv` (separador `;`) e `.xlsx`/`.xlsm`. A leitura do XLSX é feita pela própria página, sem biblioteca, então funciona até offline.
- **Pesquisa geral**: procura o texto digitado em todas as colunas.
- **Filtro por coluna, estilo Excel**: lista de valores com caixas de seleção e busca, e também filtro personalizado:
  - texto: contém, não contém, começa com, termina com, igual, diferente;
  - número: igual, maior, maior ou igual, menor, menor ou igual, entre;
  - data: igual, anterior, posterior, entre.
- **Ordenação**: clique no título da coluna ou use o menu ▼.
- **Duplo clique no fornecedor**: filtra a tabela pelo fornecedor clicado (coluna `FORNECEDOR`).
- **Paginação**: 100, 250, 500 ou 1000 registros por página, para abrir arquivos grandes sem travar.
- **Imprimir exibidos**: imprime todos os registros filtrados, não só a página atual.
- **Exportar resultado**: baixa o resultado filtrado em CSV (`resultado_filtrado.csv`), pronto para abrir no Excel.
- **Detecção automática de tipo**: a página reconhece colunas de data, número e texto e mostra os filtros certos para cada uma.
- **Responsivo**: funciona em telas grandes e pequenas, com cabeçalho e primeira coluna fixos ao rolar.

## Como usar

1. Baixe o arquivo `gerencial_1_1.html` (ou o nome que você deu a ele).
2. Abra no navegador com duplo clique.
3. Clique em **📂 Arquivo local (CSV/XLSX)** e escolha a planilha.

Também dá para publicar no **GitHub Pages** e acessar por link.

### Formato dos arquivos

| Formato | Observações |
|---|---|
| `.csv` | Separador `;`. Aceita textos entre aspas e UTF-8 com ou sem BOM. |
| `.xlsx` / `.xlsm` | Lê apenas a **primeira aba**. Datas viram `dd/mm/aaaa` e números usam vírgula decimal. |
| `.xls` (antigo) | Não suportado. Abra no Excel e salve como `.xlsx` ou `.csv`. |

A primeira linha da planilha pode ser uma linha `CLASSIFICACAO: ...`. Ela é ignorada e a linha seguinte é usada como cabeçalho.

## Configuração

No começo do `<script>` há três ajustes:

```js
const CSV_URL = '';                       // CSV carregado automaticamente ao abrir a página
const PAGE_SIZES = [100, 250, 500, 1000]; // opções de registros por página
const HIDDEN_COLUMNS = new Set([ ... ]);  // colunas do arquivo que não aparecem na tela
```

- **`CSV_URL`**: caminho de um CSV que fica ao lado do HTML (por exemplo `'./dados.csv'`). Quando preenchido, a página carrega esse arquivo ao abrir e o botão **⟳ Atualizar CSV** o recarrega. Para esse recurso, a página precisa ser aberta por um servidor web (como o GitHub Pages), porque navegadores costumam bloquear a leitura automática de arquivos locais. Se você usa só o botão de arquivo local, não precisa mexer nisso.
- **`HIDDEN_COLUMNS`**: nomes exatos das colunas a esconder. Para mostrar uma coluna, apague o nome da lista.
- **Cores e visual**: ficam nas variáveis do `:root`, no começo do CSS (`--green`, `--green-dark`, `--orange`, `--th-bg`, `--logo-w`). Apesar dos nomes, hoje elas guardam as cores azul e âmbar. O logo do cabeçalho é a tag `<img class="brand-logo">`.

## Compatibilidade

Funciona nas versões atuais do Chrome, Edge, Firefox e Safari. A leitura de `.xlsx` usa `DecompressionStream`, disponível a partir do Chrome/Edge 80, Firefox 113 e Safari 16.4. Em navegadores mais antigos, salve a planilha como CSV.

## Estrutura do código

Tudo está em um único arquivo, com comentários em português:

| Seção | O que faz |
|---|---|
| CSS | Visual, tabela, menu de filtro, responsivo e impressão |
| Configuração e estado | `CSV_URL`, colunas escondidas, filtros, ordenação e página atual |
| Leitura do CSV / XLSX | `parseCSV`, `loadTable`, `readXlsx` (descompacta o zip e lê os XMLs) |
| Filtros e ordenação | `apply`, `matchTyped`, `toNumber`, `toDate` |
| Tabela e menus | `render`, `openMenu`, `openAdvancedFilter` |
| Barra de ferramentas | Pesquisa, limpar filtros, imprimir e exportar |

## Limitações

- Lê só a primeira aba de arquivos `.xlsx`.
- Fórmulas do Excel aparecem com o último valor calculado salvo no arquivo.
- O CSV precisa usar `;` como separador, e células com quebra de linha dentro de aspas não são suportadas.
