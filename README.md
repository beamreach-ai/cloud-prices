# Cloud prices: AWS, Azure and Google Cloud

List prices, price changes and announced price increases on the three big clouds, as tables and as CSV and JSON files. A script reads price lists and pricing pages every 3 hours and VM prices once a day, and commits what changed, so the git history of this repository is a price history.

**Last checked: 1 January 2027.** Next announced change: 1 January 2027, AWS, Support plans.

Contents: [Announced price changes](#announced-price-changes) · [AWS GPU prices](#aws-gpu-capacity-blocks-price-per-gpu-hour) · [Same machine on three clouds](#same-machine-on-three-clouds) · [Same workload](#same-workload-on-three-clouds) · [Prices that changed](#prices-that-changed) · [2026 in numbers](#2026-in-numbers) · [Files](#files) · [Cite](#cite-and-reuse)

## Announced price changes

Not in effect yet. The text is the provider's own wording where the source is a pricing page.

| Date | Cloud | Service | What changes | Source |
| --- | --- | --- | --- | --- |
| 1 January 2027 | AWS | Support plans | Developer, Business and Enterprise On-Ramp plans end; Business Support+ replaces them | [details](https://beamreach.ai/docs/aws-aws-developer-business-and-enterprise-on-ramp-2026-12.html) |
| 1 January 2027 | Google Cloud | Gemini on Vertex AI | Gemini 3.8 Flash, Gemini 3.7 Flash, and CodeMender using these models are offered with introductory pricing of $0.75 / $3.75 per 1M tokens input / output through December 31, 2026. Starting January 1, 2027, standard pricing of $1.5 / $7.5 per 1M tokens input … | [pricing page](https://cloud.google.com/vertex-ai/generative-ai/pricing) |
| 7 January 2027 | AWS | EC2 Capacity Blocks | Effective January 7, 2027, hourly rates per accelerator for P6-B200 instances will be $15.629 in all available AWS Regions except Asia Pacific (Mumbai) and Asia Pacific (Hyderabad). | [pricing page](https://aws.amazon.com/ec2/capacityblocks/pricing/) |
| 7 January 2027 | AWS | SageMaker AI | Effective January 7, 2027, hourly rates per instance for ml.p6-b200.48xlarge will be $143.78749 in all available AWS Regions except Asia Pacific (Mumbai) and Asia Pacific (Hyderabad). | [pricing page](https://aws.amazon.com/sagemaker/ai/pricing/) |
| 25 January 2027 | Google Cloud | DNS | Outbound endpoint hourly charges are waived ($0.00) during Public Preview (Starting October 12th, 2026) and take effect at General Availability (Starting January 25th, 2027). | [pricing page](https://cloud.google.com/dns/pricing) |
| 1 February 2027 | AWS | AWS WAF | Web ACL, rule, rule group, capacity, body inspection, CAPTCHA, and Challenge charges are removed. Usage through January 31, 2027 is billed at current pricing. | [pricing page](https://aws.amazon.com/waf/pricing/) |
| 1 February 2027 | Azure | Reservations | New reservations for VMs, App Service and SQL Database can no longer be exchanged | [details](https://beamreach.ai/docs/azure-azure-ends-exchanges-for-new-reservations-on-2026-12.html) |
| 1 February 2027 | Azure | Virtual Machines and part of storage | +8% to +17% in seven Regions: Dublin +17%, France +11%, Amsterdam and Norway +9%, Singapore +8% | [details](https://beamreach.ai/docs/azure-price-increase-february-2027.html) |
| 1 March 2027 | AWS | Bedrock | GPT-6.2 Astra in Ultrafast mode is available at promotional pricing of 3x the Standard rate through February 28, 2027. Starting March 1, 2027, Ultrafast pricing moves to 6x the Standard rate. | [pricing page](https://aws.amazon.com/bedrock/pricing/) |
| 1 March 2027 | AWS | RDS Aurora | If you deploy in US East (Ohio), you will be charged $0.100 per vCPU-hr between March 1, 2025 to February 28, 2027. Starting March 1, 2027, you will be charged $0.200 per vCPU-hr. | [pricing page](https://aws.amazon.com/rds/aurora/pricing/) |
| 1 April 2027 | Google Cloud | Knowledge Catalog | Billing for Looker Core design-time lineage processing starts on April 1, 2027. | [pricing page](https://cloud.google.com/products/knowledge-catalog/pricing) |
| 1 September 2027 | Google Cloud | Cloud Monitoring | Starting no sooner than September 1, 2027, Cloud Monitoring will begin charging for alerting . | [pricing page](https://cloud.google.com/stackdriver/pricing) |
| 7 November 2027 | AWS | OpenSearch Service | Storage costs remain unchanged. Extended Support for Elasticsearch versions 6.8, 7.9, and 7.10, OpenSearch version 1.3, and OpenSearch versions 2.11– 2.17 and OpenSearch 2.19 (From November 7, 2027 onwards): For these versions, you will be charged the … | [pricing page](https://aws.amazon.com/opensearch-service/pricing/) |

Full page: [cloud price changes](https://beamreach.ai/docs/cloud-price-changes.html).

## AWS GPU Capacity Blocks: price per GPU-hour

Reserved GPU time on AWS, price per accelerator per hour in USD.

| Instance | Accelerator | Per instance | Price per GPU-hour | Regions |
| --- | --- | --- | --- | --- |
| `u-p7-verarubinx72` | Rubin | 72 | $28.930 | 1 |
| `u-p7n-verarubinx72` | Rubin | 72 | $28.930 | 1 |
| `p7-rubin.48xlarge` | Rubin | 8 | $25.834 | 1 |
| `u-p6e-gb200x72` | B200 | 72 | $10.582 | 1 |
| `u-p6e-gb200x36` | B200 | 36 | $10.582 | 1 |
| `p6-b300.48xlarge` | B300 | 8 | $16.146 to $16.819 | 10 |
| `p6-b200.48xlarge` | B200 | 8 | $14.208 to $14.801 | 10 |
| `p5.48xlarge` | H100 | 8 | $5.970 | 12 |
| `p5.4xlarge` | H100 | 1 | $5.970 | 8 |
| `p5e.48xlarge` | H200 | 8 | $6.866 | 11 |
| `p5en.48xlarge` | H200 | 8 | $7.895 | 12 |
| `p4d.24xlarge` | A100 | 8 | $1.696 | 3 |
| `p4de.24xlarge` | A100 | 8 | $2.546 | 2 |
| `trn1.32xlarge` | AWS Trainium | 16 | $0.596 | 7 |
| `trn2.48xlarge` | AWS Trainium2 | 16 | $2.235 | 2 |
| `trn2.3xlarge` | AWS Trainium2 | 1 | $2.235 | 3 |
| `u-trn3x64` | AWS Trainium3 | 64 | $4.470 | 2 |

AWS notice on the pricing page: "Amazon EC2 Capacity Blocks for ML reservation prices are updated monthly based on supply and demand. Effective January 7, 2027, hourly rates per accelerator for P6-B200 instances will be $15.629 in all available AWS Regions except Asia Pacific (Mumbai) and Asia Pacific (Hyderabad). All other EC2 Capacity Blocks prices, as well as prices on fixed pricing models like On-Demand and Savings Plans, remain unchanged."

Last 8 rate changes we recorded:

| First seen | Instance | Old | New | Change |
| --- | --- | --- | --- | --- |
| 10 October 2026 | `p4de.24xlarge` | $2.214 | $2.546 | +15.0% |
| 10 October 2026 | `p4d.24xlarge` | $1.475 | $1.696 | +15.0% |
| 10 October 2026 | `p5en.48xlarge` | $6.241 | $7.895 | +26.5% |
| 10 October 2026 | `p5e.48xlarge` | $5.970 | $6.866 | +15.0% |
| 10 October 2026 | `p5.4xlarge` | $4.720 | $5.970 | +26.5% |
| 10 October 2026 | `p5.48xlarge` | $4.720 | $5.970 | +26.5% |
| 10 October 2026 | `p6-b200.48xlarge` | $12.355 | $14.208 | +15.0% |
| 10 October 2026 | `p6-b300.48xlarge` | $14.040 | $16.146 | +15.0% |

Full page with every Region: [AWS Capacity Blocks pricing](https://beamreach.ai/docs/aws-capacity-blocks-pricing.html).

## Same machine on three clouds

On-demand Linux list price per hour in USD: AWS US East (N. Virginia), Azure East US, Google Cloud us-central1. Checked 26 December 2026.

| Shape | AWS | Azure | Google Cloud | Lowest |
| --- | --- | --- | --- | --- |
| General purpose, Intel, 4 vCPU, 16 GiB | $0.2117 (m8i.xlarge) | $0.2020 (D4s v6) | $0.1814 (n4-standard-4) | Google Cloud |
| General purpose, AMD, 4 vCPU, 16 GiB | $0.2434 (m8a.xlarge) | $0.1820 (D4as v6) | $0.1694 (n4d-standard-4) | Google Cloud |
| General purpose, Arm, 4 vCPU, 16 GiB | $0.1795 (m8g.xlarge) | $0.1400 (D4ps v6) | $0.1540 (n4a-standard-4) | Azure |
| Less memory, Intel, 4 vCPU, 8 GiB | $0.1874 (c8i.xlarge) | $0.1790 (D4ls v6) | $0.1531 (n4-highcpu-4) | Google Cloud |
| More memory, Intel, 4 vCPU, 32 GiB | $0.2778 (r8i.xlarge) | $0.2650 (E4s v6) | $0.2380 (n4-highmem-4) | Google Cloud |
| Low cost, limited CPU, 4 vCPU, 16 GiB | $0.1664 (t3.xlarge) | $0.1500 (B4as v2) | $0.1340 (e2-standard-4) | Google Cloud |
| 8 x NVIDIA H100, 8 GPUs | $55.04 (p5.48xlarge) | $98.32 (ND96isr H100 v5) | $88.49 (a3-highgpu-8g) | AWS |

## Same workload on three clouds

| Workload | AWS | Azure | Google Cloud | Lowest |
| --- | --- | --- | --- | --- |
| Web application: 3 Intel VMs (4 vCPU, 16 GiB), 300 GB disk, PostgreSQL with 100 GB, 1,000 GB object storage, 1,000 GB traffic out | $863 | $837 | $781 | Google Cloud |
| Kubernetes cluster: 10 Arm nodes (4 vCPU, 16 GiB), 100 GB disk each, cluster fee | $1,464 | $1,175 | $1,277 | Azure |
| AI training, one week: one server with 8 H100 GPUs for 168 hours | $9,247 | $16,518 | $14,866 | AWS |

The first two are per month. Charts and method: [AWS vs Azure vs Google Cloud pricing](https://beamreach.ai/docs/aws-vs-azure-vs-google-cloud-pricing.html).

## Prices that changed

The latest changes in the providers' price lists. The [full list](https://github.com/beamreach-ai/cloud-prices/blob/main/data/changes.csv) has 54, telephone rates included.

| Date | Cloud | Service | Item | Old | New | Per |
| --- | --- | --- | --- | --- | --- | --- |
| 1 January 2027 | Azure | SQL Managed Instance | `SQL Managed Instance General Purpose - Premium Series Compute, Zone Redundancy vCore` | $0.01 | $0.106 | 1 Hour |
| 1 January 2027 | Azure | Logic Apps | `Logic Apps, Automation Enterprise Connector Actions` | $0.001 | free | 1 |
| 1 January 2027 | Azure | Logic Apps | `Logic Apps, Automation Data Retention` | $0.12 | free | 1 GB/Month |
| 1 January 2027 | Azure | Logic Apps | `Logic Apps, Automation Azure Agent Credits` | $0.01 | free | 1 |
| 1 January 2027 | Azure | Foundry Models | `Azure OpenAI GPT5, 56sol ShCo Opt Fl Gl 1M Tokens` | $10.00 | $15.00 | 1M |
| 1 January 2027 | Azure | Foundry Models | `Azure OpenAI GPT5, 56sol ShCo Inp Fl Gl 1M Tokens` | $2.00 | $2.50 | 1M |
| 1 January 2027 | Azure | Foundry Models | `Azure OpenAI GPT5, 56sol ShCo Cd Wr Fl Gl 1M Tokens` | $2.50 | $3.125 | 1M |
| 1 January 2027 | Azure | Foundry Models | `Azure OpenAI GPT5, 56sol ShCo Cd Inp Fl Gl 1M Tokens` | $0.2 | $0.25 | 1M |
| 1 January 2027 | Azure | Foundry Models | `Azure OpenAI GPT5, 56sol LoCo Opt Fl Gl 1M Tokens` | $15.00 | $22.50 | 1M |
| 1 January 2027 | Azure | Foundry Models | `Azure OpenAI GPT5, 56sol LoCo Inp Fl Gl 1M Tokens` | $4.00 | $5.00 | 1M |
| 1 January 2027 | Azure | Foundry Models | `Azure OpenAI GPT5, 56sol LoCo Cd Wr Fl Gl 1M Tokens` | $5.00 | $6.25 | 1M |
| 1 January 2027 | Azure | Foundry Models | `Azure OpenAI GPT5, 56sol LoCo Cd Inp Fl Gl 1M Tokens` | $0.4 | $0.5 | 1M |
| 1 January 2027 | Azure | Foundry Models | `Azure OpenAI GPT5, 5.6 sol ShortCo Opt Std Gl 1M Tokens` | $20.00 | $30.00 | 1M |
| 1 January 2027 | Azure | Foundry Models | `Azure OpenAI GPT5, 5.6 sol ShortCo Opt Std DZ 1M Tokens` | $22.00 | $33.00 | 1M |
| 1 January 2027 | Azure | Foundry Models | `Azure OpenAI GPT5, 5.6 sol ShortCo Opt PP Gl 1M Tokens` | $40.00 | $60.00 | 1M |

## 2026 in numbers

Average change of on-demand VM list prices from January to December 2026. Every size in every Region counts once.

| Cloud | Prices compared | Went up | Went down | Average change |
| --- | --- | --- | --- | --- |
| AWS | 14,214 | 0 | 1 | 0.00% |
| Azure | 54,010 | 1,712 | 134 | +0.29% |
| Google Cloud | 7,800 | 564 | 120 | -0.08% |

AWS Capacity Blocks rose by 15% to 75% in the same year. Report, charts and PDF: [Cloud Cost Report 2026](https://beamreach.ai/docs/cloud-cost-report-2026.html).

## Files

| File | What is in it |
| --- | --- |
| [data/announced.json](https://github.com/beamreach-ai/cloud-prices/blob/main/data/announced.json) | announced price changes with date and source |
| [data/changes.csv](https://github.com/beamreach-ai/cloud-prices/blob/main/data/changes.csv) | every list price change we recorded |
| [data/capacity-blocks.csv](https://github.com/beamreach-ai/cloud-prices/blob/main/data/capacity-blocks.csv) | AWS Capacity Blocks, every instance type and Region |
| [data/capacity-blocks-history.csv](https://github.com/beamreach-ai/cloud-prices/blob/main/data/capacity-blocks-history.csv) | old and new Capacity Blocks rates |
| [data/cloud-comparison.csv](https://github.com/beamreach-ai/cloud-prices/blob/main/data/cloud-comparison.csv) | same machine, disk, database, traffic and workload on three clouds |
| [data/aws-ec2.csv](https://github.com/beamreach-ai/cloud-prices/blob/main/data/aws-ec2.csv) | 22,760 on-demand EC2 prices, all sizes and Regions |
| [data/azure-vm.csv](https://github.com/beamreach-ai/cloud-prices/blob/main/data/azure-vm.csv) | 67,146 pay-as-you-go Azure VM prices, all sizes and Regions |
| [data/azure-february-2027.csv](https://github.com/beamreach-ai/cloud-prices/blob/main/data/azure-february-2027.csv) | Azure VM prices before and after 1 February 2027, calculated |
| [data/2026-vm-price-changes.csv](https://github.com/beamreach-ai/cloud-prices/blob/main/data/2026-vm-price-changes.csv) | every VM price that changed in 2026 |

No key is needed. For a script or an agent:

```sh
curl -s https://raw.githubusercontent.com/beamreach-ai/cloud-prices/main/data/announced.json
curl -s https://raw.githubusercontent.com/beamreach-ai/cloud-prices/main/data/aws-ec2.csv | grep '^m8g.xlarge,'
```

There is also an [RSS feed of price changes](https://beamreach.ai/feeds/cloud-price-moves.xml).

## What is not covered

- AWS services other than EC2 are read in US East (N. Virginia) only. Azure services other than VMs are read in East US.
- Google Cloud is read from its public pricing pages, not from the full billing catalog.
- Spot prices, private discounts and notices sent only to customers are not included.

## Cite and reuse

Data and tables are free to use under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) with a credit to Beamreach:

> Beamreach, "Cloud prices: AWS, Azure and Google Cloud", checked 1 January 2027. https://beamreach.ai/docs/cloud-price-changes.html

The Google Cloud machine prices in the comparison come from the [open dataset by Nils Knieling](https://github.com/Cyclenerd/google-cloud-pricing-cost-calculator) (Apache 2.0).

Found a wrong price? Open an issue. Maintained by [Beamreach](https://beamreach.ai/docs/finops-watch.html). Not affiliated with AWS, Microsoft or Google; check the price in your console before you buy.
