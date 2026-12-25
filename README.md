# MenaSIM

MenaSIM helps travellers find prepaid travel eSIM data for countries and regions worldwide. Ask in English or Arabic. The plugin uses the public MenaSIM Connect catalog to search destinations, compare published plans, explain fair use on unlimited packages, and return a checkout link on menasim.com.

## What it includes

- A remote MCP connector at `https://api.menaesim.com/connect/mcp/claude`
- A skill that tells Claude when to search, recommend, quote, and share the checkout link

No menaSIM account is required inside Claude. The connector does not place an order or charge a card. Checkout stays on the website.

## What Claude can do

- Search countries and regions, including aliases such as UAE and KSA
- Recommend a plan from trip length and usage
- Quote the current storefront price with a checkout link
- Summarize Good to Know facts such as plugs, emergency numbers, and travel alerts
- Explain app extras such as VPN, FUN Memories, translator, and flight tracking, without turning them on

## What it never does

- Place an order or charge a card
- Require a menaSIM login in Claude
- Expose wholesale cost, margin, or supplier names
- Upload or download user files

## Data

The plugin sends the traveller’s search details, such as destination, trip length, and currency, to the menaSIM catalog API. It reads published plan data and public Good to Know facts. It does not collect health data.

## Links

- Documentation: https://menasim.com/en/connect
- Privacy: https://menasim.com/en/privacy
- Support: support@menasim.com
- Website: https://menasim.com
