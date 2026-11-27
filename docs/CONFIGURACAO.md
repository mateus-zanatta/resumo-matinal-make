# Configuração passo a passo

Tempo estimado: 20–30 minutos. Os nomes de botões estão em inglês porque a interface do Make é em inglês.

## 0. Antes de começar

- [ ] Conta no **Make** (o plano Free basta).
- [ ] Conta Google com o **Google Agenda** que você quer ler (eu uso a agenda pessoal, onde anoto provas e trabalhos).
- [ ] Conta grátis na **WeatherAPI.com**.
- [ ] Conta grátis no **Resend**, criada com o **mesmo e-mail que vai receber o resumo**. No modo de teste, o Resend só entrega para o e-mail da própria conta.

> **Dica para a agenda:** o e-mail destaca com 📝 e conta no aviso amarelo todo evento cujo título tenha "prova" ou "trabalho" (maiúsculas não importam). Ex.: "Prova de Redes", "Entrega do trabalho final".

## 1. Fuso horário do Make

Avatar → **Profile** → **Time zone** = `America/Sao_Paulo` (GMT-03:00). Se a sua organização também tiver fuso nas configurações, deixe igual. O agendamento das 07:00 usa esse fuso.

## 2. Chave da WeatherAPI

1. Crie a conta em weatherapi.com e confirme o e-mail.
2. No painel, copie o valor de **API Key**.

## 3. Chave do Resend

1. Crie a conta em resend.com **com o e-mail que vai receber o resumo**.
2. Menu **API Keys** → **Create API Key** → permissão **Sending access** → copie a chave (começa com `re_` e só aparece uma vez).

## 4. Importar o cenário

1. No Make: **Scenarios** → **Create a new scenario**.
2. Na barra de baixo do editor, clique em **⋯** → **Import Blueprint** → escolha `make/resumo-matinal.blueprint.json` → **Save**.
3. Clique em cada módulo uma vez e depois em **OK**, para o Make validar o que foi importado. Os módulos 3, 7 e 14 vão pedir credencial (passos 6 a 8).

## 5. Módulo 1 · ⚙️ Configuração

Troque `nome` (aparece em "Bom dia, …!") e `email_destino` pelo e-mail da sua conta no Resend. Se quiser, ajuste `cidade_nome`/`cidade_coord` (latitude,longitude). Deixe `modo_demo = nao` no dia a dia.

## 6. Módulo 3 · 🌦️ WeatherAPI (API key na query string)

Em **Credentials**, clique em **Add** e preencha:

| Campo | Valor |
|---|---|
| Name | `WeatherAPI` |
| Key | a chave copiada no passo 2 |
| API Key placement | **In the query string** |
| API Key parameter name | `key` |

**Save** → **OK**.

## 7. Módulo 7 · 📅 Google Agenda (OAuth 2.0)

Em **Connection**, clique em **Add** → **Sign in with Google** → entre com a conta que tem a agenda → **Permitir**. Depois **OK**.

## 8. Módulo 14 · ✉️ Resend (Bearer token no header)

Em **Credentials**, clique em **Add** e preencha:

| Campo | Valor |
|---|---|
| Name | `Resend` |
| Key | `Bearer re_...` (a palavra **Bearer**, um espaço e a sua chave) |
| API Key placement | **In the header** |
| API Key parameter name | `Authorization` |

**Save** → **OK**.

## 9. Testar

1. Clique em **Run once**.
2. Cada módulo ganha uma bolha com um número. Clique nela para ver a entrada e a saída (é daqui que saem os prints do README).
3. O e-mail deve chegar em até 1 minuto. Se cair em Spam/Promoções, marque como "não é spam".

Cada teste gasta cerca de 13 créditos (o Free tem 1.000/mês).

## 10. Agendar

1. Clique no relógio do módulo 1 → **Run scenario: Every day** → **Time: 07:00** → **OK**.
2. Ligue o cenário no botão **ON/OFF** (canto inferior esquerdo) e salve.

Confira também em **Scenario settings** (engrenagem) que **Allow storing of incomplete executions** está marcado. O blueprint já vem assim; é isso que permite o Retry do envio.

Por fim, em Avatar → **Profile** → **Email preferences**, deixe marcados **Errors**, **Warnings** e **Deactivation**. Quando um handler (Skip/Retry) é acionado, o Make registra um *warning*; com essa opção você recebe o aviso por e-mail.

## 11. Atualizar o blueprint no GitHub

Se você mudar o cenário: **⋯** → **Export Blueprint**, salve como `make/resumo-matinal.export.json` (esse nome é ignorado pelo Git) e, antes de publicar, troque o seu e-mail em `email_destino` por `seu_email@gmail.com` e o seu nome em `nome` por `Seu nome`. Os números em `auth` e `__IMTCONN__` são só IDs internos da sua conta, não são segredos (o blueprint deste repositório vem sem eles).

---

## Solução de problemas

| Sintoma | Causa provável | O que fazer |
|---|---|---|
| Módulo 3 ou 14 com erro "Missing value of required parameter" | Credencial não selecionada | Passos 6 e 8 |
| E-mail mostra **WeatherAPI ❌ 401** ou **403** | Chave errada, ou placement/nome do parâmetro errado | Placement **query string**, nome `key` |
| E-mail mostra **WeatherAPI ❌ 400** | Coordenada inválida | Confira `cidade_coord` (ex.: `-31.7654,-52.3376`) |
| Resend 403 "You can only send testing emails to your own email address" | `email_destino` diferente do e-mail da conta Resend | Use o mesmo e-mail |
| Resend 401 | Faltou `Bearer ` antes da chave, ou nome do header errado | Key = `Bearer re_...`, nome `Authorization` |
| Resend 422 | Corpo JSON inválido | Não edite os módulos 13/14 à mão; reimporte se preciso |
| Agenda sempre "⚠️ não consegui ler" | Conexão do Google expirada ou revogada | **Connections** → reautorizar |
| Agenda vazia, mas há eventos | Calendário errado, ou eventos do tipo "Fora do escritório"/"Local de trabalho" | Confira `calendario_id`; esses tipos são filtrados de propósito |
| Prova não aparece no aviso amarelo | O título não tem "prova" nem "trabalho" | Renomeie o evento (maiúsculas não importam) |
| "Horários com chuva: nenhum" mesmo com chance alta | A chance é do dia todo e nenhuma hora isolada passou do limiar da WeatherAPI | Normal; confira `hour[].will_it_rain` na saída do módulo 3 |
| Rodou no horário errado | Fuso do Make | Passo 1 |
