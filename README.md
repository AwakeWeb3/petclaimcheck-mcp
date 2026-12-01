# PetClaimCheck MCP server

A remote MCP server with the rules pet insurers publish, for owners whose claim was denied (declined, in Australia). It covers 15 US and 9 Australian insurers.

Every fact comes from the insurer's own published wording or a regulator's page and carries the source URL and the date it was read. All tools are read-only and need no account.

- **Endpoint:** `https://checkmypetclaim.com/api/mcp` (streamable HTTP, no auth)
- **Website:** https://checkmypetclaim.com
- **Docs for agents:** https://checkmypetclaim.com/llms.txt
- **Official MCP Registry:** `io.github.AwakeWeb3/petclaimcheck`

This repository only describes the hosted server. The server's source code is not public.

## Connect

Claude (custom connector), ChatGPT (developer mode) and other clients that take a remote URL: add `https://checkmypetclaim.com/api/mcp`.

Clients that use a JSON config:

```json
{
  "mcpServers": {
    "petclaimcheck": {
      "url": "https://checkmypetclaim.com/api/mcp"
    }
  }
}
```

## Tools

| Tool | What it returns |
|---|---|
| `list_insurers` | The insurers covered in a market, with each one's underwriter, guide URL and free-check URL |
| `get_insurer_rules` | One insurer's rules: pre-existing definition, cured or temporary conditions, bilateral conditions, waiting periods, review route |
| `compare_insurers` | Every covered insurer in a market side by side on one rule |
| `get_escalation_path` | Steps to dispute a denial: state department of insurance in the US, IDR then AFCA in Australia, with sourced time limits |
| `get_documents_needed` | What to gather before a check or appeal, with a ready request for the vet clinic |
| `get_glossary` | Terms from denial letters and policies, defined |
| `get_guide` | One plain-English guide or news explainer |
| `get_faq` | PetClaimCheck's FAQ |
| `get_product_info` | What PetClaimCheck does, what it costs and its limits |

Every tool takes a `market` of `us` or `au`.

## Limits

PetClaimCheck gives general information, not legal or veterinary advice. It never predicts whether a claim will be paid and never contacts an insurer for anyone.

## Contact

hello@checkmypetclaim.com · https://checkmypetclaim.com/about
