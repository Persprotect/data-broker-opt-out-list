# Data Broker Opt-Out List (Open Data)

A free, open dataset of **499 U.S. data brokers and people-search sites** with their
official opt-out links — maintained by [PersProtect](https://persprotect.com).

If a stranger can buy your home address, phone number and family ties for a few
dollars, it's because of companies like these. This list exists so anyone — privacy
researchers, journalists, developers, or people just trying to disappear from the
internet — can find and use the opt-out links in one place.

> 👉 Want this done for you across all of them automatically? See
> [PersProtect data-broker removal](https://persprotect.com/data-broker-opt-out).

## What's in the dataset

| File | Format |
|------|--------|
| [`data-brokers.json`](./data-brokers.json) | JSON array, one object per broker |
| [`data-brokers.csv`](./data-brokers.csv) | CSV, same fields |

### Fields

| Field | Description |
|-------|-------------|
| `company` | Broker / site name |
| `domain` | Primary domain |
| `optOutUrl` | Official opt-out / suppression URL |
| `optOutEmail` | Opt-out email, where the broker uses one |
| `difficulty` | `Easy` / `Moderate` / `Hard` — how much friction the opt-out has *(enriched subset)* |
| `dataExposed` | The personal-data classes the broker's listings expose *(enriched subset)* |
| `optOutMethod` | How the opt-out works (web form, email, account, etc.) *(enriched subset)* |
| `guide` | Link to a step-by-step opt-out guide for that broker on PersProtect *(enriched subset)* |

**499 brokers** have a company, domain and opt-out URL. **143** of them are
additionally enriched with difficulty, exposed-data and a step-by-step
[opt-out guide](https://persprotect.com/data-broker-opt-out).

## Methodology & caveats

- Compiled from public sources and PersProtect's own opt-out documentation.
- Data brokers change their opt-out flows often — **verify the link before relying
  on it**, and expect to repeat removals, because brokers re-list people from fresh
  public records.
- This is information, not legal advice.

## Using it

```bash
# JSON
curl -L https://raw.githubusercontent.com/Persprotect/data-broker-opt-out-list/main/data-brokers.json

# or just download the CSV and open it in a spreadsheet
```

## License

Released under [Creative Commons Attribution 4.0 (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/).
You're free to share and adapt it, including commercially — just credit
**PersProtect** with a link to <https://persprotect.com>.

## Contributing

Found a broker that's missing, a dead opt-out link, or a new one? Open a pull
request or an issue. Please include the broker's name, domain and official opt-out URL.

## Related research

- [The Data Broker Exposure Report](https://persprotect.com/research/data-broker-exposure-report) — what 190 brokers expose and how hard each opt-out is
- [Your data privacy rights by state](https://persprotect.com/privacy-rights)
- [What is a data broker?](https://persprotect.com/what-is-a-data-broker)

---

Maintained by [PersProtect](https://persprotect.com) — we find your personal data
across data brokers and breaches, remove it, and keep it gone.
