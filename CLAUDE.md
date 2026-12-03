# Reservas SENAI Alto Vale — Instruções do Projeto

PWA de página única, estático, publicado no GitHub Pages em
`https://gelvazio.github.io/reservas-senai`. Mostra as reservas de **carros** e de **salas** da unidade
SENAI Alto Vale, lidas de uma planilha Google Sheets. Sem framework, sem build, sem backend:
HTML + CSS + JavaScript vanilla num único arquivo.

## Arquivos

| Arquivo | Papel |
|---|---|
| `index.html` | Todo o app (HTML, CSS e JS inline, ~27 KB). É a página servida em `/reservas-senai/`. |
| `reservas.html` | **Cópia idêntica** de `index.html`. Qualquer alteração deve ir nos dois arquivos (conferir com `diff -q index.html reservas.html`). |
| `favicon.svg` | Ícone do app (aba do navegador e PWA): quadrado azul `#0b4f9c` com a palavra SENAI. Não é o arquivo oficial da marca; trocar por ele se houver. |
| `manifest.json` | Manifesto PWA (`standalone`, tema `#0b4f9c`), com `favicon.svg` como ícone. |
| `sw.js` | Service worker. Cache `reservas-v28`, estratégia network-first com fallback para o cache. |

`index.html` e `reservas.html` precisam ficar iguais. Se o service worker listar arquivos novos, ou se o
comportamento de cache mudar, incremente a versão em `const C="reservas-vNN"` para invalidar o cache antigo.

## Como funciona

**Fonte de dados.** A planilha tem o ID em `const ID` no início do script. Cada aba da planilha é lida
no navegador do visitante:

1. `discover()` descobre a lista de abas buscando `.../htmlview` e interpretando o HTML (`parseTabList`).
   Se falhar, usa a lista guardada em `localStorage` (`reservas_tablist_*`) Sem nenhuma das duas, a atualização falha.
2. `load2()` baixa cada aba em CSV por `.../export?format=csv&gid=...`, com `gviz/tq?tqx=out:csv` como
   alternativa. Se qualquer aba falhar, a atualização inteira é descartada e o app segue com o que já tem.
3. `setData()` faz o parse (`parseTab`) e redesenha. Se o CSV não mudou desde a última vez (`SIG`), não redesenha.

**Dados de reserva (do mais novo ao mais antigo):** planilha ao vivo → cache em `localStorage`
(`reservas_v3_*`, com o `ts` da última carga). **Não há snapshot embutido** (removido em 2026-12-03, LGPD):
na primeira visita sem rede, a lista de semanas mostra "Sem conexão com a planilha e sem dados salvos neste
aparelho"; enquanto a primeira carga não termina, mostra "⏳ Carregando reservas da planilha…" (`LAST=0`).

**Atualização.** Automática a cada 10 minutos (`setInterval`, só com a aba visível), ao voltar para a aba e
pelo botão "🔄 Atualizar agora". A query `?offline` desliga a busca automática (usa só o cache local).

**Classificação de abas** (`classify`, pelo nome da aba, sem acento e em maiúsculas):
`CARRO` → carros · `MAPA` ou `SALA` → salas · `CONTATO` → contatos (`flat`) · demais abas são ignoradas.
Abas de tempo de deslocamento são ignoradas. O formato esperado do nome é, por exemplo,
`CARROS DE 05/10 A 10/10` e `MAPAS SALAS DE 05/10 A 10/10`.

**Formato das abas (o parser depende disso, não alterar a planilha sem ajustar `parseTab`):**
- *Carros:* linha de cabeçalho com `DATA` na 1ª coluna; colunas `DATA, COLABORADOR, CARRO, LOCAL/DESTINO,
  HORÁRIO RESERVA, CARONA`. A data aparece só na primeira linha do dia, como `05/10/2026 (Segunda-feira)`;
  as linhas seguintes do mesmo dia têm a coluna de data vazia.
- *Salas:* linhas de seção com o padrão `CURSO - TURNO - DD/MM`, seguidas de linhas com curso, turma, UC,
  docente e ambiente. Horários são extraídos por regex (`HH:MM às HH:MM`).
- *Contatos:* a primeira linha é o cabeçalho; a coluna `Nome` identifica a pessoa.

**Interface.** Navegação por hash (`#/carros`, `#/salas`, `#/carros/t/<aba>/d/<dia>`), três níveis:
seção → período (aba) → dia. Há busca de texto livre (`#q`) que atravessa todas as abas da seção atual.

**Foco no dia de hoje.** Ao entrar em Carros ou Salas (`#/carros`, `#/salas`) o app abre direto o período (aba)
que contém a data de hoje (fuso `America/Sao_Paulo`, funções `HOJE()` e `isHoje()`), via `location.replace`.
Na grade de dias a **ordem original dos dias é mantida** (seg, ter, qua…). O card de hoje continua no lugar dele,
ocupa 100% da largura (`.ptile.hoje`) e tem o selo "HOJE". Ao carregar, `focusHoje()` rola a página até ele,
descontando só as barras fixas (`header` e `#tabs`) que de fato cobrirem o topo (mede `position:sticky`), e
acrescenta espaço no fim de `#m` se a página for curta demais para rolar até ali. Assim, deslizar para cima leva
ao dia **seguinte**, e não ao anterior. Não rola nas atualizações automáticas (`route(false)`).
Se hoje não está em nenhuma aba, mostra a lista de semanas normal.
O botão ← volta para a lista de semanas em `#/<secao>/w` (sem esse sufixo o redirecionamento criaria um loop).

**Estatísticas (GoatCounter).** O script `gelvaziocamargo.goatcounter.com` (fim do `index.html`) conta visitas por
dia, sem cookies. Além disso `gcFav()` envia um evento `favorito/<Nome>` com o professor favorito escolhido, **no
máximo uma vez por dia por aparelho** (chave `reservas_gc_fav` no `localStorage`) e só quando existe favorito.
O aviso `#fn`, abaixo do seletor, informa isso ao usuário e **não deve ser removido**: o nome é dado pessoal.
O painel está em `https://gelvaziocamargo.goatcounter.com`. No GoatCounter é preciso permitir o domínio
`gelvazio.github.io` nas configurações, senão as contagens são recusadas. Em `localhost` ele não conta.

**Favorito.** O usuário escolhe um docente (`#fav`, guardado em `localStorage` na chave `reservas_fav`).
Reservas dele aparecem destacadas com ⭐, e também as em que ele está de carona: o campo `CARONA` é
texto livre, e `parts()`/`same()`/`inPool()` tentam casar nomes por heurística (palavras de parada em `STOP`,
nomes de lugares em `PLACES`). É heurístico: pode errar com apelidos, abreviações ou nomes repetidos.

## Modo PUBLIC e dados sensíveis

`const PUBLIC=true` é o modo da versão publicada. Nele:
- abas `CONTATO*` são ignoradas;
- qualquer aba cujo CSV case com a regex `SENS` (e-mail ou telefone) é **descartada por inteiro** antes de exibir.

⚠️ **Esse filtro só protege a exibição.** O repositório é público. O snapshot `SNAP`, que embutia no HTML
nomes completos de colaboradores, placas de veículos, destinos e horários, foi removido em 2026-12-03.
Regras:
- **Nunca** colocar dados da planilha (nomes, placas, e-mails, telefones, CPF, documentos) em arquivo do
  repositório: os dados só chegam ao navegador do visitante, lidos da planilha ao vivo.
- O snapshot antigo **continua no histórico do git** (commits até `db26872`); limpar o histórico é decisão
  separada.

## Convenções de código

- JavaScript vanilla, sem dependências e sem build. Manter tudo inline em `index.html`.
- Escapar todo texto vindo da planilha com `esc()` antes de colocar em `innerHTML` (a planilha é entrada
  não confiável). Não concatenar valores da planilha direto em HTML.
- Layout mobile-first (uso principal é no celular): alvos de toque ≥ 44 px, sem rolagem horizontal.
- Idioma da interface e dos comentários: português do Brasil. Fuso de exibição: `America/Sao_Paulo`.

## Como testar

Não há suíte de testes. Servir a pasta e abrir no navegador:

```bash
python3 -m http.server 8000   # depois abrir http://localhost:8000/
```

- O app lê a planilha real. Em redes que bloqueiam `docs.google.com` ele usa o cache local (se houver) e
  mostra "offline (sem conexão com a planilha)".
- `?offline` não acessa a planilha e usa só o cache local: abrir uma vez sem a query para encher o cache.
- Depois de mexer no `sw.js` ou no HTML, recarregar com o cache limpo (DevTools → Application → Clear storage),
  porque o service worker mantém a versão anterior.

## Ao finalizar uma tarefa

1. Se alterou `index.html`, copiar para `reservas.html` e confirmar com `diff -q`.
2. Se alterou o comportamento de cache, incrementar a versão em `sw.js`.
3. Atualizar este `CLAUDE.md` se mudou estrutura, formato de dados ou regras acima.
4. Commit em português com mensagem descritiva e push.

<!-- rules-local:inicio -->
## Regras globais (rules-local)

No início da sessão, antes do primeiro pedido, rode na raiz do projeto:

```
node rules-local/sessao.mjs
```

Leia as linhas que começam com `rules-local:`:

- `versão igual`, `sem acesso`, `nuvem inconsistente` ou `outra sessão`: siga o pedido.
- `DISPARAR A SINCRONIZAÇÃO DE TASKS`: faça a sincronização de tasks antes do pedido, como manda
  `rules-local/regras/rules-local.md`.

Não edite a pasta `rules-local/` à mão. Ela é gerada pelo script.
<!-- rules-local:fim -->
