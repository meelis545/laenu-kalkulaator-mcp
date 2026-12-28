<p align="center"><img src="icon.png" width="120" height="120" alt="Laenu-kalkulaator.ee logo"></p>

[![Laenu-kalkulaator.ee MCP connector](https://glama.ai/mcp/connectors/ee.laenu-kalkulaator/mcp-server/badges/score.svg)](https://glama.ai/mcp/connectors/ee.laenu-kalkulaator/mcp-server)

# Laenu-kalkulaator.ee MCP Server

What does the notary charge when you buy an apartment in Estonia for €120,000? Is a loan at 11% with a €150 contract fee cheaper than one at 14% without it?

Laenu-kalkulaator.ee gives your AI assistant the calculators of an Estonian loan calculator site. Notary fees follow the table in the Estonian Notary Fees Act, and the answer names the version of the act it used. Loan figures come from the same formulas as the calculators on the site.

Explanations are in Estonian or Russian. No account or API key is required. This repository contains connection settings and documentation for the hosted service.

- **Server URL:** `https://laenu-kalkulaator.ee/mcp`
- **Transport:** Streamable HTTP
- **Authentication:** none
- **Registry name:** `ee.laenu-kalkulaator/mcp-server`
- **Documentation:** [laenu-kalkulaator.ee/mcp-server](https://laenu-kalkulaator.ee/mcp-server/) (in Estonian), also [in Russian](https://laenu-kalkulaator.ee/ru/mcp-server/)

**What you can calculate**

- The notary fee with VAT for selling or giving away real estate, for a mortgage, or for another transaction.
- Which of 2–5 loan offers costs least, counting interest and fees.
- The monthly payment, total cost and annual percentage rate of charge (KKM) of one loan.
- How much sooner and cheaper a loan ends with an extra monthly payment.
- The loan amount that a monthly payment covers.

**Try it**

1. Ostan korteri 120 000 euroga. Kui suur on Laenu-kalkulaator.ee järgi müügilepingu notari tasu?
2. Mul on kaks pakkumist: 5000 € 36 kuuks intressiga 14%, või 11% ja lepingutasu 150 €. Võrdle neid Laenu-kalkulaator.ee abil.
3. Кредит 5000 € на три года под 12%. Рассчитайте через Laenu-kalkulaator.ee, что изменится, если платить каждый месяц на 50 € больше.

**What the results do not tell you**

The server knows no lenders and recommends none. It cannot say whether you would get a loan or can afford one. The loan amount behind a monthly payment is arithmetic; a lender also looks at income, obligations and credit history.

A notary fee from the server does not include state fees or the cost of copies. If the sale and the mortgage are in one deed, the fee is calculated differently, so ask the notary for the combined fee.

## Tools

| Tool | What it does |
|---|---|
| `calculate_notary_fee` | Calculates the notary fee with VAT from the type and value of the transaction. Names the act and its version. |
| `compare_loans` | Compares 2–5 offers and shows which has the lowest cost, monthly payment and KKM. Warns when amounts or terms differ. |
| `calculate_loan` | Calculates one loan. Can add the effect of an extra payment and a schedule by year. |
| `calculate_max_loan` | Finds the loan amount that a monthly payment covers, and what that loan costs. |

All four tools only calculate. Each takes an optional `language`: `et` (default) or `ru`.

### Reading a response

- `cost_of_credit` is interest and fees together. `total_repayment` also includes the loan amount.
- `apr_percent` is the annual percentage rate of charge (KKM), calculated with the EU consumer credit formula. It is `null` when it is over 10,000%, which only happens with very short and expensive loans.
- `lowest` in a comparison lists offer numbers. Several numbers mean a tie.
- `notes` holds the assumptions behind the answer. Read them before you use the figures.
- Loans have equal monthly payments, a fixed rate and months of equal length. A lender that counts days or charges other fees can publish slightly different figures.

## Connect

In your MCP client, add a remote server using the URL above. Choose Streamable HTTP and no authentication. Start a new conversation and ask the assistant for the notary fee of an apartment that costs €120,000.

Copy the server URL exactly as shown. Use HTTPS, leave out www and do not add a trailing slash after /mcp. The documentation page is for your browser. Paste the server URL into your MCP client.

### Claude Code

```bash
claude mcp add --transport http laenu-kalkulaator https://laenu-kalkulaator.ee/mcp
```

### Codex CLI

```bash
codex mcp add laenu-kalkulaator --url https://laenu-kalkulaator.ee/mcp
```

### Project file

Claude Code also reads [`.mcp.json`](.mcp.json) from the project folder:

```json
{
  "mcpServers": {
    "laenu-kalkulaator": {
      "type": "http",
      "url": "https://laenu-kalkulaator.ee/mcp"
    }
  }
}
```

The server was tested with the official MCP SDK client. Other clients that support Streamable HTTP can use the same URL.

### Plugin

This repository also has the files of a Claude Code plugin with the server settings and a short skill:

```
/plugin marketplace add meelis545/laenu-kalkulaator-mcp
/plugin install laenu-kalkulaator@laenu-kalkulaator
```

## Troubleshooting

| Response | Meaning |
|---|---|
| 301 or 404 | The URL has a trailing slash, `www` or a typo. Use `https://laenu-kalkulaator.ee/mcp`. |
| 403 | A browser app called the server from an origin that is not allowed, or the website's security service blocked your network. |
| 405 | The address was opened in a browser. The server only answers `POST`. |
| 406 | The client must accept both `application/json` and `text/event-stream`. |
| 429 | A limit was reached: about 60 requests a minute per address, or the daily limit of the service. Wait for the time in `Retry-After`. |
| `isError` with a code | An argument is invalid. The message says which one and what to use instead. |

## Privacy and support

The tools only need amounts, terms, rates and fees. Leave out names, personal codes and account details, and keep them out of public GitHub issues too.

The server does not store the figures or the questions. It keeps daily totals of calls per tool, result type and response time range. Cloudflare hosts the server and uses the IP address for a one-minute rate limit. Details are in the [data section of the documentation](https://laenu-kalkulaator.ee/mcp-server/#andmed).

Laenu-kalkulaator.ee is run by Credit Season OÜ, which is not a lender. It may earn referral fees from lenders shown on the site. The server's answers contain no lenders and no referral links.

If a figure looks wrong, send it with the inputs you used to [kalkulaator@creditseason.com](mailto:kalkulaator@creditseason.com).
