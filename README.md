# ydjs-env-gcp

Prepared deployment workspace for reusable **Google Cloud Platform** (**GCP**)
infrastructure templates, container pipelines, data-service configurations, and
operational guides.

## Planned Scope

- **Compute and Containers** -- Reusable Compute Engine, Cloud Run serverless
  container, and GKE deployment templates.
- **Networking and Security** -- Standardized VPC, IAM, Artifact Registry, and
  Secret Manager bootstrap configurations.
- **Data and AI Workloads** -- Environment configurations for Cloud Storage,
  Cloud SQL, Spanner, BigQuery, and Vertex AI endpoints.
- **Secret Hygiene** -- All credentials and project identifiers remain isolated
  in gitignored local `.env` files or Secret Manager, never committed to Git.

## License

See [LICENSE](./LICENSE).

## Cloud Provider Profile

Peer environments -- [AWS][env-aws] | [Azure][env-azure] | **GCP** | [OCI][env-oci]

- **Key Products** -- Compute Engine, Cloud Storage, VPC, Cloud Run, BigQuery,
  Cloud SQL, Spanner, GKE, Vertex AI (TPUs).
- **Strengths and Best Fit** -- Leading managed Kubernetes (GKE), serverless
  containers (Cloud Run), large-scale analytics (BigQuery), custom AI silicon
  (Ironwood TPU7x in designated AI zones), and private global fiber (43
  regions, 130 zones, 200+ network edge locations). Best fit for data
  pipelines, container-first teams, and AI/ML training or inference.
- **Key Trade-Offs** -- Narrower legacy enterprise adoption than AWS or Azure,
  and specialized AI accelerators such as Ironwood TPUs are deployed selectively
  in designated AI zones rather than universally across all 130 zones.

### Quarterly Benchmark Log

| Quarter | Share | YoY Growth (Scope) | Footprint | Pricing Note | Notable Shift |
| --- | --- | --- | --- | --- | --- |
| Q3 2026 | 16% | +103% (`$30.7B` GCP) | 43 Regions, 130 Zones | `$0.020/GB` US GCS | +3 pts share, Wiz + Ironwood |

Sources -- Synergy Research Group (global share) and official Alphabet earnings
and Google Cloud locations documentation.

[env-aws]: https://github.com/YundaeLeeSong/ydjs-env-aws#cloud-provider-profile
[env-azure]: https://github.com/YundaeLeeSong/ydjs-env-azure#cloud-provider-profile
[env-oci]: https://github.com/YundaeLeeSong/ydjs-env-oci#cloud-provider-profile
