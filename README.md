# Hi, I'm Dinesh Kumar N

**DevOps Engineer · AI Engineer · Forward Deployed Engineer · Certified Kubernetes Administrator**

I build and run production AI platforms for startups, from Terraform and Kubernetes to the agents
on top, working directly with the people who use them.

## AI engineering

- **MCP server for a data platform's assistant**: exposed a data platform's AI assistant to Claude and
  Cursor over MCP, with OAuth 2.1 sign-in and token-based authorization, human approval before
  destructive actions, and live progress over Server-Sent Events.
- **Multi-agent assistant**: a root agent on Google ADK and Vertex AI that routes to specialist
  agents, with tools for connections, secrets, environments, SQL, files, notebooks, diagrams and
  deployments; RAG over the product docs; live notebook editing through Jupyter's real-time
  collaboration; review and auto modes with a diff of every change.
- **AI voice and chat receptionist**: a phone agent on LiveKit with Gemini and Cartesia speech, and a
  WhatsApp and website chat agent sharing the same tools. Caller identity is enforced by the server,
  not the prompt.
- **Model serving**: GPU inference on KServe and Knative that scales to zero, cutting GPU costs by
  ~80%, with MLflow for experiment tracking and model versioning.

## Platform and DevOps

- **GCP to AWS with near-zero downtime**: moved a live music-education platform, GKE to EKS,
  Pub/Sub to SQS, GCS to S3 and the database to RDS with a blue/green swap.
- **Five clouds, one release pipeline**: Terraform and Helm for AWS, GCP, Azure, OVHcloud and IONOS,
  with a GitHub Actions release pipeline that removed ~90% of manual deployments.
- **Faster pods**: startup latency down 75%, and pod initialization down 60% by moving Python
  environments from NFS to SquashFS.

## Tools

**AI:** MCP · Google ADK · Vertex AI · Gemini · LiteLLM · LangGraph · RAG · LiveKit · KServe · MLflow<br>
**Cloud:** AWS · GCP · Azure · OVHcloud · IONOS<br>
**Platform:** Kubernetes · Helm · Terraform · Ansible · Karpenter · KEDA · GitHub Actions · ArgoCD<br>
**Observability and security:** Grafana · Loki · Prometheus · Trivy · SOPS<br>
**Code:** Python · TypeScript · Go · FastAPI · React · PostgreSQL

Most of my work lives in private company and client repositories.

## Contact

[LinkedIn](https://www.linkedin.com/in/dinesh-kumar-n-346583241/)

Open to DevOps, AI and Forward Deployed roles: remote, hybrid or onsite.
