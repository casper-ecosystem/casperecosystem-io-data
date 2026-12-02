--- 
Name: "Pico", 
Website: "https://casper.picomicropay.nl", 
Twitter: "https://x.com/picocspr", 
Architecture: "Infrastructure",
Segment: "Infrastructure",
Category: "Payment Integration",
Application-Category: "",
Tags: "Payments, Micropayments, x402, AI Agents, API",
Contact: "",
Project-Status: "Live - Active",
Contract-Hashes-Main: "",
Contract-Hashes-Test: "b4b5d701e5bd635b8e49ae2b8dbc8a8169870a9c673479b8f2461d63efa0608c",
--- 
<!--lang:en--> 
Pico turns any link into a paid link. A creator or data business sets a price; a person unlocks it with one tap of Casper Wallet, and an AI agent unlocks the same link by paying from its own wallet over the x402 HTTP 402 flow — no account, no card and no signup on either side. Settlement is in native CSPR, and the PicoRouter contract splits every payment 95% to the seller and 5% to the protocol, enforced on-chain rather than by trust.

Pico also fronts APIs: give it an endpoint and a price, and it serves the payment quote, verifies payment on-chain and forwards the call, so an agent can buy a single API response rather than a subscription. Cross-project payments have been settled with other Casper teams, and a published MCP server (`npx -y pico-casper-mcp`, listed in the official Model Context Protocol registry) lets any MCP-capable agent discover and buy from Pico directly.

Currently live on Casper testnet. Built in Casper Forward Cohort 1.
