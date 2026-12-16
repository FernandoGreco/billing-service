# Billing Service — Oficina Mecânica (Tech Challenge Fase 4)

Microsserviço responsável pela geração e aprovação de orçamentos, processamento e confirmação de pagamentos via integração com **Mercado Pago** e comunicação com o fluxo transacional distribuído (**Saga Pattern**).

## Responsabilidades
* Geração e envio de orçamentos vinculados às Ordens de Serviço;
* Registro de aprovação ou recusa pelo cliente;
* Integração com **Mercado Pago** para cobrança e verificação de status de pagamento;
* Emissão de eventos de confirmação ou compensação (rollback) para atualização da OS.

## Stack Tecnológica (Planejada)
* **Linguagem / Framework:** Node.js / TypeScript (NestJS)
* **Banco de Dados:** Relacional (PostgreSQL / RDS)
* **Integração Externa:** API Mercado Pago (Pagamentos / Webhooks)
* **Comunicação:** Mensageria assíncrona (SQS / RabbitMQ) e REST
* **Infraestrutura & Observabilidade:** Docker, Kubernetes, Terraform, Datadog / OpenTelemetry
* **Qualidade & CI/CD:** GitHub Actions, Jest (cobertura mínima 80%), BDD e análise estática

## Fluxo de Branches e Contribuição
* `main`: Branch de produção (protegida — deploy automatizado via Pull Request).
* `homolog`: Branch de homologação (protegida — integração e validação via Pull Request).
* `feat/*` e `fix/*`: Branches de desenvolvimento criadas a partir de `homolog`.
