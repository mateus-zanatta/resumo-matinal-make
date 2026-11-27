# Explicação nó por nó

Guia para a arguição: o que cada módulo faz, por que ele existe e como ler cada fórmula.

## Conceitos do Make que aparecem em todo o cenário

- **Bundle:** cada "pacote" de dados que passa por um módulo. Um módulo roda uma vez por bundle que recebe.
- **`{{3.statusCode}}`:** "o campo `statusCode` da saída do módulo 3". O número antes do ponto é o ID do módulo.
- **`[1]`:** índice de lista, começando em **1** (`forecastday[1]` é o primeiro dia).
- **Funções:** argumentos separados por **ponto e vírgula**: `if(condição; se_verdadeiro; se_falso)`.
- **Operadores:** `=` compara textos, `>` e `>=` comparam números, `-` subtrai e `|` é o "ou" lógico.
- **Router:** divide o fluxo em rotas que rodam **uma depois da outra**. Uma rota não enxerga os módulos das outras, por isso os resultados vão para **variáveis** (`Set variables`) e a última rota lê com `Get variables`.
- **Filtro:** um "if" no caminho entre dois módulos. Se a condição for falsa, aquele caminho para ali, sem erro.
- **Error handler:** rota que só roda quando um módulo dá erro. Termina com uma diretiva: **Skip** (antigo *Ignore*) descarta e segue, **Retry** (antigo *Break*) guarda a execução e tenta de novo depois.

---

## 1 · ⚙️ Configuração — *Tools › Set multiple variables*

Concentra tudo que pode mudar: nome (usado na saudação "Bom dia, …!"), cidade, coordenadas, fuso, e-mail de destino, ID do calendário, limite de chuva e modo demo. É o primeiro módulo porque o agendamento ("todo dia às 07:00") fica nele.

**Por quê:** nenhum valor fica espalhado pelas fórmulas. Para trocar a cidade ou o limite de chuva, mexe-se num lugar só.

## 2 · 🔀 Router

Três rotas, executadas na ordem: **clima → agenda → envio**. As duas primeiras são independentes; se uma falhar, a outra continua, e a terceira monta o e-mail com o que deu certo.

---

## Rota 1 · Clima

### 3 · 🌦️ WeatherAPI — *HTTP › Make an API Key Auth request*

- `GET https://api.weatherapi.com/v1/forecast.json`
- Query string: `q` = coordenadas, `days=1`, `lang=pt` (condição em português), `aqi=no`, `alerts=no`.
- **Autenticação:** a chave vai no parâmetro `key` da query string, mas quem coloca é o **keychain** do Make. A chave não aparece no módulo nem no blueprint exportado (cap. 10: API key + gerenciamento seguro de credenciais).
- **Timeout:** 15 segundos.
- **"Evaluate all states as errors" = Não:** respostas 4xx/5xx **não** viram erro; o módulo devolve o `statusCode` e nós decidimos o que fazer (validação de `status_code`).
- **Error handler → Skip:** só dispara quando não há resposta utilizável (timeout, DNS, conexão recusada, corpo que não é JSON). A rota de clima termina e o e-mail sai com "⚠️ Não consegui obter a previsão".

### 4 · 📍 Guardar código HTTP — *Tools › Set variable*

`clima_status = {{3.statusCode}}`. Fica antes do filtro de propósito: mesmo quando a API responde 401 ou 503, o código vai para o e-mail no bloco de status.

### Filtro "Só segue se a API respondeu 200"

`{{3.statusCode}}` *Equal to* `200`. É o `if status_code == 200` do Python, só que visual.

### 5 · 🧮 Transformar dados do clima — *Tools › Set multiple variables*

Aqui está o "processamento explícito" do JSON (cap. 9):

| Variável | Fórmula | O que faz |
|---|---|---|
| `condicao` | `{{3.data.forecast.forecastday[1].day.condition.text}}` | Navega no JSON até o texto da condição ("Chuva moderada") |
| `temp_min` / `temp_max` / `temp_agora` | `{{round(...mintemp_c)}}` | Arredonda 11,2 → 11 |
| `chance_chuva` | `{{parseNumber(toString(...daily_chance_of_rain); ".")}}` | A API às vezes manda `"87"` (texto); converte para número antes de comparar |
| `horas_chuva` | `{{replace(join(map(...hour; "time"; "will_it_rain"; "1"); ", "); /\d\d\d\d-\d\d-\d\d (\d\d):\d\d/g; "$1h")}}` | Explicado abaixo |
| `emoji_clima` | `{{if(chance >= limite; "☔"; "☀️")}}` | Emoji do assunto e do cabeçalho |
| `dicas` | quatro `if` em sequência | Cada `if` devolve uma frase ou nada |

**`horas_chuva`, de dentro para fora:**

1. `map(lista_de_horas; "time"; "will_it_rain"; "1")` → de cada hora, pega o campo `time`, **só das horas em que `will_it_rain` vale 1**. Resultado: `["2026-11-27 15:00", "2026-11-27 16:00"]`.
2. `join(...; ", ")` → vira texto: `"2026-11-27 15:00, 2026-11-27 16:00"`.
3. `replace(...; /\d\d\d\d-\d\d-\d\d (\d\d):\d\d/g; "$1h")` → expressão regular: troca "data + hora:minuto" só pela hora capturada entre parênteses (`$1`) seguida de "h". Resultado: `"15h, 16h"`.

**`dicas`:** `if(chance >= limite)` → guarda-chuva; `if(mínima <= 12)` → casaco; `if(máxima >= 30)` → água; `if(UV >= 8)` → protetor. Os textos ficam lado a lado; os que não se aplicam devolvem vazio.

### 6 · 🧱 Montar bloco HTML do clima — *Tools › Set multiple variables*

`clima_html`: um pedaço de HTML com as variáveis do módulo 5, tudo centralizado:

- a temperatura atual grande (`{{5.temp_agora}}°C`) e a condição logo abaixo;
- três "pílulas" coloridas com mínima, máxima e chance de chuva;
- `Horários com chuva: {{ifempty(5.horas_chuva; "nenhum")}}` → mostra "nenhum" quando a lista vem vazia;
- uma caixa cinza com as dicas: `{{ifempty(5.dicas; "👍 Nada de especial para se preparar hoje.")}}`.

O HTML usa tabela e estilos dentro de cada tag; o módulo 12 explica o porquê.

---

## Rota 2 · Agenda

### 7 · 📅 Google Agenda — *Google Calendar › Make an API Call*

- `GET /v3/calendars/{{1.calendario_id}}/events` (API REST do Google Calendar). `primary` é a agenda principal da conta conectada.
- **Autenticação:** OAuth 2.0. O login com Google gerou um *access token* + *refresh token* que o Make guarda na conexão e renova sozinho. Nenhuma senha passa pelo cenário.
- Query string:
  - `timeMin` = `{{formatDate(now; "YYYY-MM-DD[T00:00:00]Z"; 1.fuso)}}` → `2026-11-27T00:00:00-03:00` (hoje, meia-noite). O texto entre colchetes sai literal e o `Z` vira o fuso `-03:00`.
  - `timeMax` = `{{formatDate(addDays(now; 7); "YYYY-MM-DD[T23:59:59]Z"; 1.fuso)}}` → `2026-12-04T23:59:59-03:00`. `addDays(now; 7)` soma 7 dias à data de agora, e o formato fixa o fim daquele dia. Resultado: hoje + os próximos 7 dias.
  - `singleEvents=true` → eventos que se repetem (ex.: uma aula toda semana) vêm como ocorrências separadas, uma por dia.
  - `orderBy=startTime` → em ordem de data e horário (só funciona junto com `singleEvents=true`).
  - `eventTypes=default` → tira "Local de trabalho", "Fora do escritório" e aniversários.
  - `timeZone` = `{{1.fuso}}` e `maxResults=50`.
- Usei *Make an API Call* (e não *Search Events*) porque ela devolve **um** bundle com o JSON completo (`body.items`), mesmo quando não há evento nenhum.
- **Error handler → Skip:** se a conexão expirar ou o Google cair, a rota termina e o e-mail avisa "⚠️ Não consegui ler a agenda".

### 8 · 🔁 Para cada evento — *Flow control › Iterator*

Recebe a lista `{{7.body.items}}` e solta **um bundle por evento** (o "laço for" do cap. 5–6: de um para muitos).

### Filtro "Ignora eventos que eu recusei"

`{{join(map(8.attendees; "responseStatus"; "self"; "true"); ",")}}` *does not contain* `declined`.
Da lista de participantes, pega a resposta **só do participante que sou eu** (`self = true`). Se for `declined`, o evento não passa. Evento sem participantes (a maioria dos eventos pessoais) passa direto, porque o texto fica vazio.

### 9 · 🧾 Juntar eventos numa tabela HTML — *Tools › Text aggregator*

Junta todos os eventos de volta num texto só (o contrário do iterator), uma linha de tabela (`<tr>`) por evento. Cada linha tem uma etiqueta de data à esquerda e, à direita, o título e o horário.

**Qual é o dia do evento?** `ifempty(8.start.date; substring(8.start.dateTime; 0; 10))`

- evento de dia inteiro tem `start.date` (`2026-11-28`);
- evento com horário tem `start.dateTime` (`2026-11-27T19:00:00-03:00`), e `substring(...; 0; 10)` pega os 10 primeiros caracteres → `2026-11-27`.

**Etiqueta de data:** compara esse dia com hoje e com amanhã:

`if(dia = formatDate(now; "YYYY-MM-DD"; 1.fuso); "Hoje"; if(dia = formatDate(addDays(now; 1); "YYYY-MM-DD"; 1.fuso); "Amanhã"; formatDate(parseDate(dia; "YYYY-MM-DD"; 1.fuso); "DD/MM"; 1.fuso)))`

→ "Hoje", "Amanhã" ou a data (`03/12`). `parseDate` transforma o texto em data para o `formatDate` poder reformatar. A mesma comparação escolhe a cor da etiqueta: hoje em roxo forte com letra branca, os outros dias em lilás claro.

**É prova ou trabalho?** `if(contains(lower(ifempty(8.summary; "")); "prova") | contains(lower(ifempty(8.summary; "")); "trabalho"); "📝 "; "")`

- `ifempty(8.summary; "")` → evento sem título vira texto vazio (evita erro);
- `lower(...)` → tudo minúsculo, então "Prova", "PROVA" e "prova" valem igual;
- `contains(...; "prova")` → verdadeiro se o título tem a palavra;
- `|` → "ou": basta uma das duas.

**Título:** `if(1.modo_demo = "sim"; "🔒 Compromisso"; escapeHTML(ifempty(8.summary; "sem título")))` → no modo demo esconde o título; fora dele, `escapeHTML` impede que um título com `<` ou `&` quebre o HTML.

**Horário:** `if(8.start.date; "Dia todo"; formatDate(8.start.dateTime; "HH:mm"; 1.fuso))` e `formatDate(8.end.dateTime; "[ – ]HH:mm"; 1.fuso)` → "19:00 – 22:30" (o traço entre colchetes sai literal). `if(8.hangoutLink; " · 🎥 Meet"; "")` marca eventos com link do Meet.

Se não houver evento, o aggregator devolve texto vazio e o fluxo continua.

### 10 · 📌 Guardar agenda — *Tools › Set multiple variables*

- `agenda_ok = "sim"` → só chega aqui se a API respondeu; serve de "status" do Google Agenda.
- `agenda_itens = {{9.text}}`.
- `agenda_qtd = {{if(length(9.text) > 0; length(split(9.text; newline)); 0)}}` → conta as linhas (uma por evento).
- `agenda_hoje = {{if(length(9.text) > 0; length(split(9.text; ">Hoje</span>")) - 1; 0)}}` → quantos eventos são de hoje (vai no assunto).
- `provas_semana = {{if(length(9.text) > 0; length(split(9.text; "📝")) - 1; 0)}}` → quantas provas e trabalhos nos próximos 7 dias (vai no aviso amarelo).

**O truque do `split`:** cortar um texto em cada ocorrência de um marcador gera sempre *ocorrências + 1* pedaços. Ex.: `a📝b📝c` cortado em `📝` vira `["a", "b", "c"]` → 3 pedaços − 1 = 2 provas. O marcador `>Hoje</span>` é o fim da etiqueta "Hoje" do módulo 9, que só aparece nos eventos de hoje.

---

## Rota 3 · Montar e enviar

### 11 · 📥 Recuperar resultados — *Tools › Get multiple variables*

Lê as variáveis das rotas 1 e 2. As que não foram criadas (porque a rota falhou) chegam vazias.

### 12 · 🧱 Montar e-mail — *Tools › Set multiple variables*

- **Assunto:** `{{ifempty(11.emoji_clima; "🌤️")}} Resumo de {{switch(formatDate(now; "E"; 1.fuso); "1"; "seg"; ...; "dom")}}, {{formatDate(now; "DD/MM"; 1.fuso)}} · {{if(11.agenda_ok = "sim"; 11.agenda_hoje; "?")}} compromisso(s) hoje` → ex.: "☔ Resumo de sex, 27/11 · 1 compromisso(s) hoje". O `switch` traduz o dia da semana (1 = segunda … 7 = domingo); se a agenda falhou, a contagem vira "?".
- **HTML**, de cima para baixo:
  - fundo cinza-azulado e um cartão branco de no máximo 600 px, centralizado (a largura padrão de e-mail);
  - cabeçalho com degradê azul → roxo, o emoji do clima, **"Bom dia, {{1.nome}}!"** e a data por extenso;
  - cada seção com um rótulo pequeno em maiúsculas ("PREVISÃO DO TEMPO") e um título ("🌦️ Clima em Pelotas"), tudo centralizado;
  - clima: `if(toString(11.clima_status) = "200"; 11.clima_html; "...⚠️ Não consegui obter a previsão do tempo agora...")`;
  - aviso amarelo de provas, só quando `ifempty(11.provas_semana; 0) > 0` (o `ifempty` troca vazio por 0 quando a agenda falhou, para a comparação não dar erro);
  - agenda: `if(11.agenda_ok = "sim"; ifempty(11.agenda_itens; "...Nada na agenda nos próximos 7 dias 🎯..."); "...⚠️ Não consegui ler a agenda...")`;
  - status das integrações: selos verdes (✅) ou vermelhos (❌); o da WeatherAPI mostra o código HTTP ou "sem resposta";
  - rodapé com `{{executionId}}`, para achar a execução no histórico do Make.

**Por que tabelas e estilo dentro de cada tag?** Gmail e Outlook ignoram boa parte do CSS de sites (bloco `<style>`, flexbox, grid). Tabelas com `align='center'` e estilos inline são o jeito padrão de centralizar e manter o mesmo visual em qualquer programa de e-mail. O degradê tem uma cor de reserva (`background:#3730a3`): no Outlook de computador, que não mostra degradê, o cabeçalho fica roxo liso.

**Por que aspas simples no HTML?** O HTML mora dentro de fórmulas do Make, que usam aspas duplas nos textos. Com aspas simples nos atributos (`style='...'`), uma não atrapalha a outra.

### 13 · 🔐 Escapar o HTML para JSON — *JSON › Transform to JSON*

O corpo do POST é JSON, e o HTML tem aspas, emojis e quebras de linha. Colar o HTML direto quebraria o JSON. O *Transform to JSON* devolve o HTML como uma string JSON válida, já com as aspas escapadas.

### 14 · ✉️ Resend — *HTTP › Make an API Key Auth request*

- `POST https://api.resend.com/emails`, `Content-Type: application/json`.
- Corpo: `{"from": "...", "to": ["{{1.email_destino}}"], "subject": "{{12.assunto}}", "html": {{13.json}} }`. `html` vai **sem aspas** em volta porque o módulo 13 já devolve a string com aspas.
- **Autenticação:** `Authorization: Bearer re_...` colocado pelo keychain (igual ao `bearer.py` da aula, sem a chave no código).
- **Timeout:** 20 segundos.
- **"Evaluate all states as errors" = Sim** + **Retry** (3 tentativas, a cada 15 min): se o Resend responder 429/5xx ou cair, a execução fica guardada como *incomplete execution* e o Make tenta de novo. Se esgotar, o Make me avisa por e-mail.

---

## Perguntas prováveis

**Onde está a chave da API?** No keychain do Make. O módulo só guarda a referência da credencial, e o blueprint publicado não guarda nem isso; o `.env.example` documenta o que precisa ser cadastrado. Equivale ao `os.getenv("API_TOKEN")` do `cliente.py`.

**O que acontece se a WeatherAPI cair?** Se não responder em 15 s, o handler Skip encerra só a rota do clima. Se responder com erro (401, 503…), o código é guardado, o filtro barra a transformação e o e-mail sai com o aviso e o código. Nos dois casos a agenda chega normalmente.

**E se o e-mail não sair?** O Retry guarda a execução em *Incomplete executions* e tenta de novo 3 vezes, a cada 15 minutos. Erro tratado por handler aparece como *warning* no histórico, e os avisos de warnings por e-mail ficam ligados no perfil do Make. Erro **não** tratado gera e-mail automático, e depois de 3 erros seguidos (`maxErrors = 3`) o Make desliga o agendamento. Nenhum desses casos passa em silêncio.

**Como o e-mail sabe o que é prova?** Pelo título do evento: se tiver "prova" ou "trabalho" (maiúscula ou minúscula), ganha o 📝 no módulo 9 e entra na contagem do aviso amarelo no módulo 10.

**Router, filtro e handler gastam crédito?** Não. Só os módulos de ação contam.

**Por que três rotas em vez de uma linha reta?** Para isolar falhas: clima e agenda não dependem um do outro. A rota de envio sempre roda.

**Por que o iterator e depois o aggregator?** A API devolve uma lista. O iterator transforma em um bundle por evento para aplicar o filtro e formatar cada linha; o aggregator junta de volta num texto só para caber em um e-mail.

**Quanto custa?** ~13 créditos por execução → ~390 por mês, dentro dos 1.000 do Free.

**Por que não Gmail direto?** Conta Gmail pessoal no Make exige criar um cliente OAuth no Google Cloud. O Resend é uma API REST simples com Bearer token, que é justamente o conteúdo da disciplina.

**E a privacidade da agenda?** O e-mail leva só data, horário e título; descrição, participantes e links ficam de fora. O modo demo esconde os títulos.

---

## Roteiro da live demo (2 min)

1. Se não quiser mostrar a sua agenda para a turma, ponha `modo_demo = sim` no módulo 1 antes de apresentar.
2. Abra o cenário e mostre as 3 rotas (15 s).
3. **Run once** e clique nas bolhas do módulo 3 (JSON da WeatherAPI) e do 9 (linhas montadas) (45 s).
4. Mostre o e-mail chegando (20 s).
5. **Falha controlada:** no módulo 1, troque `cidade_coord` por `cidadequenaoexiste` → **Run once** → a WeatherAPI responde 400 ("No matching location found"), o filtro barra a transformação e o e-mail chega mesmo assim, com o aviso no clima e o selo "❌ WeatherAPI · 400" no status. Volte a coordenada (40 s).

## Ajustes que o professor pode pedir ao vivo

| Pedido | Onde mexer |
|---|---|
| Trocar a cidade | Módulo 1: `cidade_nome` e `cidade_coord` |
| Mudar o nome da saudação | Módulo 1: `nome` |
| Mudar o horário | Relógio do módulo 1 |
| Sugerir guarda-chuva a partir de 30% | Módulo 1: `limite_chuva = 30` |
| Mostrar só os próximos 3 dias | Módulo 7: `addDays(now; 3)` no `timeMax` (e os textos que falam em "7 dias" no módulo 12) |
| Nova dica (ex.: vento) | Módulo 5, variável `dicas`: `{{if(3.data.forecast.forecastday[1].day.maxwind_kph >= 40; "💨 Ventania. "; "")}}` |
| Destacar "seminário" como prova | Módulo 9: dentro do `if` do 📝, acrescentar `\| contains(lower(ifempty(8.summary; "")); "seminário")` |
| Mostrar o local do evento | Módulo 9: logo depois de `{{if(8.hangoutLink; " · 🎥 Meet"; "")}}`, acrescentar `{{if(8.location; " · 📍 "; "")}}{{escapeHTML(8.location)}}` |
| Esconder os títulos | Módulo 1: `modo_demo = sim` |
