# Contador de Recesso — ANDRITZ Brasil

## O que é este repositório
Uma página estática única: `index.html`. Contador regressivo até **18/12/2026 17:25 (horário de Brasília, UTC-3)**,
com tema dia/noite alternando a cada 15 s, fogos de artifício, luzes de Natal e cenário de praia.

`index.html` é um **arquivo compilado e autocontido** (~555 KB, todo o CSS/JS embutido, sem dependências externas
além de fontes do Google). Não reformate, não minifique, não divida em arquivos e não "limpe" o código.
Para mudanças de conteúdo, use apenas edições pontuais por busca-e-substituição (ver abaixo).

## Tarefa: publicar no GitHub Pages
1. `git init` (se necessário), commit de todos os arquivos desta pasta.
2. Criar repositório público no GitHub (sugestão de nome: `contador-recesso`) via `gh repo create`.
3. `git push` para a branch `main`.
4. Habilitar GitHub Pages: `gh api -X POST repos/{owner}/{repo}/pages -f source[branch]=main -f source[path]=/`
   (ou instruir o usuário: Settings → Pages → Deploy from a branch → `main` → `/ (root)`).
5. Confirmar a URL final `https://<owner>.github.io/<repo>/` e reportá-la ao usuário.

O arquivo `.nojekyll` já está incluído — mantenha-o.

## Edições comuns (busca-e-substituição literal em index.html)
- **Data/hora alvo**: trocar todas as ocorrências de `2026-12-18T17:25:00-03:00` pela nova data ISO com fuso `-03:00`.
- **Texto da data no subtítulo**: `17h25 de 18 de dezembro`.
- **Anúncio de entrada**: removido em 08/12/2026, a pedido do usuário (o bloco do template foi apagado; sobrou só a lógica `anuncio`/`fecharAnuncio`, inativa). Não recriar.
- **Título**: `Recesso de<br />fim de ano 2026` (aparece como `Recesso de<br/>fim de ano 2026` após compilação — busque por `fim de ano`).
- **Horas por dia** do contador de jornada: valor padrão `8.5`.
- **Intervalo do ciclo dia/noite**: `15` segundos (`cicloTema`).

## Eventos da reta final (08 a 18/12/2026)
Um evento por dia, de "faltam 10" até "é hoje", num bloco **independente do contador**: `<style id="ev-estilo">` +
`<script id="ev-script">` no fim do template (antes de `</body>`, dentro do JSON do `__bundler/template`, com aspas
escapadas e toda barra de fechamento `</` escrita com o escape JSON de "/", u002F). Mostra um botão dourado grande
"Evento do dia". **Enquanto o evento do dia não foi aberto**, ele flutua fixo no centro da tela, com selo NOVO
(classe `ev-flutua`). Depois de aberto: no computador, no meio da página, na mesma linha da frase abaixo do
contador (o script acha essa linha a partir do rótulo "dias úteis"; se não achar, o botão fica fixo no canto superior
esquerdo); no celular (≤ 640 px), fixo no rodapé da tela. Mostra também um efeito na cena que se repete (avião com faixa, caranguejo, balões, picolé, Zzz, notas, bolas de bingo,
envelopes, presentes de paraquedas, confete) e, ao clicar, um cartão com a brincadeira do dia e o calendário das 11
portas (dias passados reabrem, futuros ficam trancados). Fora de 08–18/12 nada aparece antes; depois do dia 18 o botão
vira "Reviva os 11 dias".
- Dia = data de Brasília (UTC-3). O que o visitante faz fica no `localStorage`, chave `recesso-eventos`.
- **Prévia de qualquer dia:** `index.html?dia=2026-12-14&abrir=1` (com `dia`, o botão do dia 18 já vem liberado).
- Textos e brincadeiras ficam no array `EVENTOS` do `ev-script`; edite por busca-e-substituição como o resto.
- Respeita "reduzir movimento" do sistema (sem efeitos de cena).

Feriados considerados no contador de horas úteis: nacionais + Paraná (19/12) + Curitiba (08/09 e Corpus Christi),
mais os móveis calculados pela Páscoa. Para adicionar um feriado, inclua a string `'MM-DD'` na lista de `fixos`.

## Não fazer
- Não adicionar build tools, package.json, framework ou CI.
- Não alterar textos, cores ou layout sem pedido explícito do usuário.
- Não remover o easter egg (3 cliques no sol revelam "Patrocinado pelo Claudio").
