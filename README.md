# Motyv MCP server: Ukrainian court decisions and legislation

[![Motyv MCP connector](https://glama.ai/mcp/connectors/ai.motyv/motyv/badges/score.svg)](https://glama.ai/mcp/connectors/ai.motyv/motyv)

Motyv is a remote MCP server for Ukrainian law. It connects Claude, ChatGPT, Codex, Cursor and other MCP clients to Supreme Court positions with verbatim quotes, decisions of all Ukrainian courts from the state register (EDRSR, ЄДРСР), legislation from the Verkhovna Rada database (zakon.rada.gov.ua), judge statistics and company checks. You can ask in English or Ukrainian.

```
https://mcp.motyv.ai/mcp
```

[Українською](#українською) · [Website](https://motyv.ai/en/mcp/) · [Сайт українською](https://motyv.ai/mcp-dlya-yurystiv/)

This repository describes the server and how to connect it. The server is a hosted service, and its source code is not published here.

## Connect

**Claude and ChatGPT.** Open Motyv in the official directory from the [connection page](https://motyv.ai/en/mcp/), press Connect, sign in to Motyv and allow access.

**Claude Code**

```bash
claude mcp add --transport http --scope user motyv https://mcp.motyv.ai/mcp
```

**Cursor** (`.cursor/mcp.json`)

```json
{
  "mcpServers": {
    "motyv": { "url": "https://mcp.motyv.ai/mcp" }
  }
}
```

**Other clients.** Add the address above as a remote MCP server (Streamable HTTP) and sign in with OAuth. There is no API key.

## What it covers

| Area | What the assistant can do |
|---|---|
| Supreme Court of Ukraine | Search over a million legal positions, each with a quote, case number and date. Positions the Court has departed from are flagged |
| Appellate courts | Search over six million positions of courts of appeal |
| All courts | Find decisions in the Unified State Register of Court Decisions (EDRSR) by case number or text, and read them |
| Legislation | Search codes, laws, government resolutions and ministry orders, read an article, and get the main codes as of a given date |
| Judges | See how a judge decides a category of cases, with examples |
| Companies | Check the state register, owners, debts, bankruptcy, sanctions, public contracts and court cases |
| ECHR | Search judgments of the European Court of Human Rights against Ukraine |

The server rates each search of positions as strong, weak or empty, so the assistant can say that nothing was found instead of guessing.

## Example questions

- Find Supreme Court of Ukraine positions on force majeure during martial law, with case numbers.
- Show Article 625 of the Civil Code of Ukraine and the Supreme Court practice that cites it.
- Which version of Article 41 of the Labour Code was in force on 1 March 2024?
- Check a Ukrainian company by its EDRPOU code: owners, debts, sanctions, court cases.

## Server details

- **Endpoint:** `https://mcp.motyv.ai/mcp`
- **Transport:** Streamable HTTP
- **Authentication:** OAuth with a Motyv account
- **Official MCP Registry name:** `ai.motyv/motyv`
- **Changes to your data:** only saved items and alerts in your own Motyv account. All other tools search and read
- **Access:** a paid service with a free trial, no card needed. See [current plans](https://motyv.ai/en/#pricing)

## Українською

Motyv — MCP-сервер для юристів, який підключає Claude, ChatGPT, Codex, Cursor та інші застосунки до законів України і судової практики:

- правові позиції Верховного Суду й апеляції з дослівними цитатами, номером справи й датою;
- рішення всіх судів з Єдиного державного реєстру судових рішень (ЄДРСР);
- законодавство з бази Верховної Ради (zakon.rada.gov.ua), ключові кодекси на потрібну дату;
- практика суддів, рішення ЄСПЛ проти України, перевірка контрагентів.

**Як підключити.** Для Claude і ChatGPT відкрийте Motyv в офіційному каталозі зі [сторінки підключення](https://motyv.ai/mcp-dlya-yurystiv/). В інших застосунках додайте адресу `https://mcp.motyv.ai/mcp` і увійдіть своїм акаунтом Motyv. API-ключ не потрібен.

Питання: [бот підтримки в Telegram](https://t.me/motyv_supportbot) або hello@motyv.ai.
