# Hi, I'm Marcel 👋

```diff
$ tofu plan

data.human_mood.monday: Reading...
data.human_mood.monday: Still reading... [10s elapsed]
data.human_mood.monday: Read complete after 12s [id=needs-coffee]

# human_engineer.marcel will be created
+ resource "human_engineer" "marcel" {
+     role          = "Cloud Platform Engineer"
+     cloud         = ["Azure", "GCP", "Hetzner"]
+     platform      = ["Kubernetes", "Docker"]
+     iac           = ["OpenTofu", "Helm"]
+     ci_cd         = ["GitLab CI", "Argo CD", "Flux"]
+     observability = ["Datadog", "Grafana"]
+     languages     = ["HCL", "TypeScript", "Java"]
+ }

# energy_supply.caffeine will be created
+ resource "energy_supply" "caffeine" {
+     sources      = ["Coffee", "Monster Ultra White"]
+     cups_per_day = (known after apply)
+ }

Plan: 2 to add, 0 to change, 0 to destroy.

! Warning: Destroying energy_supply.caffeine may cause unexpected downtime.
```
