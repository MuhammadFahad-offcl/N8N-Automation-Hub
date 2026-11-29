# n8n Automation Hub

Importable n8n workflows for real business problems: capturing leads, cleaning data and replying to customers on WhatsApp. Each folder holds one workflow with its own README, architecture notes and the exported workflow JSON.

## At a glance

```mermaid
flowchart LR
    Form[Website form] -->|POST /lead-intake| WH[n8n webhook]
    WH --> Clean[Clean and normalise data]
    Clean --> DB[(MySQL upsert, no duplicates)]
    DB --> WA[WhatsApp confirmation]
    WA --> Resp[HTTP 200 to the website]
```

The diagram shows workflow 01, the first one in the hub.

## Workflows

| # | Workflow | What it does | Stack |
| --- | --- | --- | --- |
| 01 | [Lead Intake & Qualification](01-lead-intake-pipeline) | Takes a website form submission, cleans the data, saves it to MySQL without duplicates, and sends the lead a WhatsApp confirmation in real time. | n8n · MySQL · WhatsApp Cloud API · JavaScript |

More workflows are added as I clean up client builds for public release.

## Use a workflow

1. Open your n8n instance and go to **Workflows, Import from File**.
2. Pick the `.json` file from the workflow's folder.
3. Add your own credentials (MySQL, WhatsApp Cloud API and so on). No real credentials are stored in this repo.
4. Read that folder's README for the expected input, setup and a test request.

## How each workflow is documented

- A README with the problem, the node-by-node flow, setup steps and a test request.
- An `architecture.md` with a diagram of the data flow.
- The exported workflow JSON, cleaned of instance IDs and credentials.
- Database workflows use query parameters instead of building SQL from user input.

## Repository layout

```
01-lead-intake-pipeline/
  README.md                              setup, SQL, test request
  architecture.md                        data-flow diagram
  Lead Intake & Qualification System.json    importable workflow
LICENSE
```

## Related work

- [WhatsApp Appointment Agent](https://github.com/MuhammadFahad-offcl/WhatsApp-Appointment-Agent-n8n): multimodal WhatsApp booking agent (text and voice) on n8n.
- [AI Contact Form Agent](https://github.com/MuhammadFahad-offcl/AI-Contact-Form-Agent-n8n): maps contact-form fields with an LLM, submits them and logs the results.
- [VoxFlow AI Solutions](https://voxflow.agency): the agency I run, building AI automation for businesses in Pakistan and the UAE.

## License

MIT. See [LICENSE](LICENSE).
