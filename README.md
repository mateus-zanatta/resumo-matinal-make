# ☀️ Resumo Matinal — automação no Make

Todo dia às 7h chega no meu e-mail um resumo com **o clima do dia**, **a minha agenda de hoje e dos próximos 7 dias** (com provas e trabalhos em destaque) e **o status das integrações**, já com dicas práticas ("leve guarda-chuva", "manhã fria"). Sem abrir nenhum app de manhã.

> Projeto final da disciplina **Automação e Programabilidade em Redes**, UniSenac Pelotas, Prof. Me. Wagner Loch.
> Feito por [@mateus-zanatta](https://github.com/mateus-zanatta).

---

## 1. Sobre o projeto e problema resolvido

✏️

Toda manhã eu repetir o mesmo ritual: abrir o app do tempo para decidir casaco e guarda-chuva (em Pelotas o clima muda muito ao longo do dia) e abrir o Google Agenda, onde eu anoto as provas e os trabalhos da faculdade, rolando a semana para ver o que vinha pela frente. Era manual, repetitivo, e uma entrega podia passar batido.

O **Resumo Matinal** junta tudo numa mensagem só, que chega sozinha às 7h:

- previsão do dia, com horários de chuva e dicas automáticas;
- compromissos de hoje e dos próximos 7 dias da minha agenda pessoal, com provas e trabalhos marcados com 📝 e contados num aviso no topo da agenda;
- um bloco de status mostrando se cada integração respondeu.

**Ganho prático:** não dependo mais de lembrar de abrir a agenda e o app do tempo. Todo dia às 7h a informação chega sozinha, cada prova ou trabalho aparece com uma semana de antecedência, e se alguma integração falhar o próprio e-mail avisa.

## 2. Arquitetura e fluxo de funcionamento

**Gatilho → Processamento → Saída**

```mermaid
flowchart LR
    T([⏰ Agendamento<br/>todo dia 07:00]) --> C[⚙️ 1 · Configuração]
    C --> R{🔀 2 · Router}

    R -->|rota 1 · clima| W[🌦️ 3 · WeatherAPI<br/>API key] --> S[📍 4 · guarda código HTTP]
    S --> F{{filtro: HTTP 200?}} --> P[🧮 5 · transforma JSON<br/>if · map · replace] --> H[🧱 6 · HTML do clima]

    R -->|rota 2 · agenda| G[📅 7 · Google Agenda API<br/>OAuth 2.0 · hoje + 7 dias] --> I[🔁 8 · iterator]
    I --> X{{filtro: recusei?}} --> A[🧾 9 · text aggregator] --> V[📌 10 · guarda agenda<br/>e contagens]

    R -->|rota 3 · envio| GV[📥 11 · recupera variáveis] --> M[🧱 12 · monta e-mail]
    M --> J[🔐 13 · Transform to JSON] --> E[✉️ 14 · Resend<br/>Bearer token]

    W -. timeout / erro .-> K1[[Skip]]
    G -. erro .-> K2[[Skip]]
    E -. erro .-> K3[[Retry 3× / 15 min]]
```

![Cenário no Make](docs/img/cenario-make.png)
✏️ *Adicione aqui o print do cenário no editor do Make.*

**Como os dados trafegam**

1. **Gatilho:** o agendamento do Make dispara o cenário todo dia às 07:00 (America/Sao_Paulo).
2. **Configuração (módulo 1):** nome (para a saudação), cidade, fuso, e-mail de destino, calendário, limite de chuva e "modo demo" ficam num único lugar.
3. **Router (módulo 2):** divide o trabalho em 3 rotas, que rodam em sequência. Como uma rota não enxerga a outra, cada uma guarda seu resultado em **variáveis** e a última rota recupera tudo.
4. **Rota clima (3 → 6):** `GET` na WeatherAPI (HTTPS + API key). O código HTTP é guardado; se for `200`, o JSON é transformado: arredonda temperaturas, converte a chance de chuva para número, filtra as horas com `will_it_rain = 1` e gera dicas com `if`.
5. **Rota agenda (7 → 10):** `GET /v3/calendars/primary/events` na API do Google Agenda (OAuth 2.0), de hoje à meia-noite até o fim do 7º dia. O iterator percorre os eventos, um **filtro** descarta os que eu recusei e o aggregator junta tudo em linhas de uma tabela HTML, cada uma com a etiqueta de data (Hoje, Amanhã ou dd/mm) e um 📝 quando o título fala em prova ou trabalho. O módulo 10 conta os compromissos de hoje e as provas e trabalhos da semana.
6. **Rota envio (11 → 14):** recupera as variáveis, monta o assunto e o HTML (saudação, clima, agenda, aviso de provas e selos de status, com fallback para cada parte que falhou), escapa o HTML para JSON e faz `POST https://api.resend.com/emails` com **Bearer token**.

## 3. Tecnologias e APIs utilizadas

| Item | Uso | Protocolo / autenticação |
|---|---|---|
| **Make** (plano Free) | Motor de automação (equivalente ao n8n, aprovado pelo professor) | — |
| **WeatherAPI.com** | Previsão do dia e por hora, em português (`lang=pt`) | REST/HTTPS · **API key** na query string (keychain do Make) |
| **Google Calendar API v3** | Eventos de hoje e dos próximos 7 dias da agenda pessoal | REST/HTTPS · **OAuth 2.0** (conexão do Make) |
| **Resend** | Envio do e-mail em HTML | REST/HTTPS · **Bearer token** no header (keychain do Make) |
| **JSON** | Respostas das APIs, corpo do POST, blueprint exportado | `Transform to JSON` para escapar o HTML |
| **HTML + CSS inline** | Layout do e-mail em tabelas, que funciona no Gmail e no Outlook | — |
| Funções do Make (IML) | `if`, `ifempty`, `switch`, `map`, `join`, `split`, `length`, `replace` (regex), `contains`, `lower`, `substring`, `formatDate`, `parseDate`, `addDays`, `parseNumber`, `round`, `escapeHTML` | — |

### Como cada requisito do trabalho é atendido

| # | Requisito | Onde está no projeto |
|---|---|---|
| 1 | Motor de automação | Cenário no Make, blueprint em [`make/`](make/) |
| 2 | ≥ 2 serviços via rede | WeatherAPI + Google Calendar API + Resend (3 APIs REST/HTTPS) |
| 3 | Dados estruturados com lógica | Parse do JSON da WeatherAPI e do Google, `map` com filtro, `if`/`switch`, filtro de eventos recusados, detecção de provas e trabalhos, contagens, agregação em tabela, geração do JSON do POST |
| 4 | Autenticação sem segredo exposto | API key (WeatherAPI) e Bearer (Resend) no **keychain** do Make; OAuth 2.0 (Google) em **conexão** do Make. O blueprint publicado não traz nenhuma credencial, e o [`.env.example`](.env.example) lista o que precisa ser cadastrado |
| 5 | Gatilho + saída concreta | Agendamento diário → e-mail formatado na caixa de entrada |
| 6 | Tratamento de erros | Timeout de 15 s/20 s; código HTTP validado por filtro; **Skip** nas rotas de clima e agenda (o e-mail sai mesmo assim, com aviso); **Retry** 3× a cada 15 min no envio; execuções incompletas guardadas; avisos por e-mail do Make para erros e warnings |

## 4. Pré-requisitos e como executar

**Você vai precisar de:** conta no [Make](https://www.make.com) (Free serve), conta Google com Google Agenda, conta grátis na [WeatherAPI.com](https://www.weatherapi.com) e conta grátis no [Resend](https://resend.com) criada com o e-mail que vai receber o resumo.

```bash
git clone https://github.com/mateus-zanatta/resumo-matinal-make.git
```

1. Crie as chaves da WeatherAPI e do Resend (veja os nomes em [`.env.example`](.env.example)).
2. No Make: **Create a new scenario → ⋯ → Import Blueprint** e escolha `make/resumo-matinal.blueprint.json`.
3. No módulo **⚙️ Configuração**, troque `nome` e `email_destino` (e a cidade, se quiser).
4. Selecione as credenciais nos módulos **3** (WeatherAPI), **7** (Google Agenda) e **14** (Resend).
5. Clique em **Run once** para testar e depois ligue o agendamento (**todo dia às 07:00**).
6. Para o aviso de provas funcionar, use "prova" ou "trabalho" no título dos eventos da agenda.

O passo a passo completo, com solução de problemas, está em [`docs/CONFIGURACAO.md`](docs/CONFIGURACAO.md). A explicação de cada módulo e fórmula está em [`docs/NO-POR-NO.md`](docs/NO-POR-NO.md).

**Custo:** cerca de 13 créditos por execução → ~390 créditos/mês, dentro dos 1.000 do plano Free.

## 5. Demonstração (resultados)

✏️ *Substitua pelos prints reais.*

| E-mail recebido | Execução no Make |
|---|---|
| ![E-mail recebido](docs/img/email-recebido.png) | ![Execução](docs/img/execucao-make.png) |

Exemplo de falha controlada (localização inválida → WeatherAPI responde `400`): o e-mail continua chegando, com o aviso "⚠️ Não consegui obter a previsão do tempo agora" e o selo "❌ WeatherAPI · 400" no bloco de status.

## 6. Melhorias futuras (roadmap)

- [ ] **Tarefas do dia (Google Tasks):** incluir os "a fazeres" junto com os compromissos (exige projeto no Google Cloud com a Tasks API).
- [ ] **Status oficial do Google Workspace:** consultar o feed JSON do painel de status e avisar quando houver incidente no Google Agenda.
- [ ] **Remetente com domínio próprio:** verificar um domínio no Resend para enviar de um endereço próprio em vez do `onboarding@resend.dev`.

---

### Segurança e privacidade

- Nenhuma chave aparece no blueprint: as credenciais ficam só no Make, e a versão publicada aqui não traz nem os IDs delas.
- O e-mail leva **apenas** data, horário e título dos eventos (sem descrição, participantes ou links).
- `modo_demo = "sim"` troca os títulos por "🔒 Compromisso", para apresentações e prints públicos.
- Antes de publicar um blueprint novo, troque `email_destino` e `nome` por exemplos.
