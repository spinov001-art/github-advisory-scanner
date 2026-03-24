# 🛡️ GitHub Advisory Scanner

> Scan your dependencies against GitHub Advisory Database. Free, no auth needed.

## Quick Start

```python
import requests

def scan_advisories(package, ecosystem="npm"):
    """Check any package for known CVEs."""
    resp = requests.get("https://api.github.com/advisories",
                       params={"ecosystem": ecosystem, "package": package})
    advisories = resp.json()
    if not isinstance(advisories, list): return []
    return [{"id": a["ghsa_id"], "severity": a["severity"], 
             "summary": a["summary"][:80]} for a in advisories]

# Scan npm packages
for pkg in ["express", "lodash", "axios"]:
    results = scan_advisories(pkg)
    print(f"\n{pkg}: {len(results)} advisories")
    for r in results[:3]:
        print(f"  [{r['severity']}] {r['summary']}")
```

## Ecosystems Supported
npm, PyPI, Go, Maven, RubyGems, Rust, NuGet, Erlang, Swift, Pub, Actions

## Related
- [npm-security-scanner](https://github.com/spinov001-art/npm-security-scanner)
- [pypi-supply-chain-checker](https://github.com/spinov001-art/pypi-supply-chain-checker)
- [python-security-tools](https://github.com/spinov001-art/python-security-tools)

📫 **Spinov001@gmail.com** | [spinov001-art.github.io](https://spinov001-art.github.io)
