# elastic-web-scanner-triage

A detection-to-response demo built in Elastic Security. A simulated web scanner hits a site, an ES|QL rule catches it, and an Elastic Workflow written in YAML enriches the alert, opens a case and sends an email.

## What it does

```
simulated scanner (_bulk)
  -> ES|QL detection rule
  -> alert
  -> Elastic Workflow (YAML)
       1. look up the source IP on AbuseIPDB
       2. open a case with the enrichment in the description
       3. attach the alert to the case
       4. if the AbuseIPDB score is 50 or higher: raise the case to High, tag it known-bad
       5. email a summary
```

## Repo layout

| Path | What it is |
|---|---|
| `simulator/01-ingest-pipeline.http` | Ingest pipeline that stamps each simulated event with the current time |
| `simulator/02-scanner-burst.http` | `_bulk` request: 25 failed requests from one IP |
| `detection/web-scanner-rule.esql` | The ES|QL detection rule and its settings |
| `workflow/web-scanner-triage.yaml` | The response workflow |

## Design decisions

**Always open a case. Reputation sets severity, it does not decide whether the alert counts.**
A new attacker with no reputation history would be missed if a case only opened for known-bad IPs. The behavior in our own logs (high request rate, nearly all failures) is the strongest evidence, so every alert gets a Medium case and AbuseIPDB can escalate it to High.

**Rate plus failure ratio, not count alone.**
Many users can sit behind one IP, so a high request count can be legitimate. The rule requires more than 20 failures and more than 80% of requests failing.

**Least privilege.**
The AbuseIPDB connector only has the check IP action enabled. Reporting an IP to AbuseIPDB is a public accusation and should follow human confirmation, not an automated alert that could be a false positive.

**Secrets stay in connectors.**
The AbuseIPDB key lives in an encrypted Kibana connector. The workflow references it by connector ID, so no key appears in this repo.

**Create the case once, then escalate.**
One create step and a conditional update, instead of two near-identical create steps in an if and an else. One place to change, nothing to drift apart.

**Handle missing data.**
Lookups can return empty fields (a reserved IP has no ISP). Liquid `default` filters print `unknown` instead of leaving gaps an analyst might read as a failed lookup.

## Setup

Built on an Elastic Cloud Serverless Security project (trial).

1. **Sample data.** Load Kibana's "Sample web logs". It creates the `kibana_sample_data_logs` data stream.
2. **Pipeline.** Run `simulator/01-ingest-pipeline.http` in Dev Tools.
3. **AbuseIPDB connector.** Admin and settings, Connectors, create an AbuseIPDB connector named `abuseipdb` with your API key. Enable only the check IP action.
4. **Detection rule.** Create an ES|QL rule with the query and settings in `detection/web-scanner-rule.esql`.
5. **Workflow.** Create a workflow from `workflow/web-scanner-triage.yaml`. Replace `<your-email>` with your address. Then edit the rule, open Actions, and attach the workflow. An alert trigger in the YAML alone does not connect it.

## Run it

1. Run `simulator/02-scanner-burst.http` in Dev Tools.
2. Within 5 minutes the rule raises an alert and the workflow runs.
3. Check Cases for `Web scanner: 203.0.113.50` (Medium, alert attached) and your inbox for the summary.
4. To test escalation, replace `203.0.113.50` in the simulator with an IP AbuseIPDB scores 50 or higher. The case should come out High with the `known-bad` tag.

`203.0.113.50` is from TEST-NET-3, a range reserved for documentation, so it belongs to no one.

## Notes

- The editor warns that `event.alerts[0].clientip` cannot be validated. That field is created by the rule's `STATS ... BY clientip`, so the editor's schema does not know it. It resolves at runtime.
- The sample data includes events dated in the future. A time filter needs both ends (`> NOW() - 1 hour AND <= NOW()`) or future-dated events slip through.
- Detection rules ignore events dated in the future, which is a blind spot worth watching for when a source has a bad clock.
