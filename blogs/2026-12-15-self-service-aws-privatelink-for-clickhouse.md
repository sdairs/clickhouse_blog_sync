---
title: "Self-service AWS PrivateLink for ClickHouse Managed Postgres"
date: "2026-12-15T12:46:21.911Z"
author: "Timur Solodovnikov"
category: "Product"
excerpt: "Set up AWS PrivateLink for ClickHouse Managed Postgres through the console, API, or Terraform to connect privately from your VPC."
---

# Self-service AWS PrivateLink for ClickHouse Managed Postgres

Today we're announcing [AWS PrivateLink for ClickHouse Managed Postgres](https://clickhouse.com/docs/products/managed-postgres/aws-privatelink). ClickHouse Cloud has had PrivateLink since 2023, but Managed Postgres is deployed differently, so we built it from scratch. Here's how it works.

## Why private connectivity matters {#why_private_connectivity_matters}

Secure connectivity is essential. Managed Postgres supported connectivity via public endpoints from day one, which remains secure since you can apply IP filters to block untrusted IP addresses. However, this model does not suit every customer for several reasons:

1. **Security requirements:** For some customers, connecting to Postgres through public endpoints is not acceptable

1. **No internet access:** VPCs deployed without internet access cannot reach public IP addresses, so they can’t reach Postgres instances on public IP addresses.

1. **Cost considerations:** To reach public endpoints, a VPC needs a [NAT Gateway](https://docs.aws.amazon.com/vpc/latest/userguide/vpc-nat-gateway.html) to translate private IP addresses to public ones. Running a NAT gateway can be significantly more expensive than routing traffic via PrivateLink.

Keeping database traffic inside your own VPC avoids these issues: Postgres is never reached through a public endpoint, VPCs without internet access can still connect, and you don't need a NAT Gateway to reach it. AWS PrivateLink makes this possible by letting you connect to your Managed Postgres instance from your AWS VPC without exposing traffic to the public internet. Each instance gets its own endpoint service, and every connection must be explicitly approved by you before it can reach Postgres.

## The old support-ticket flow compared with self-service model {#the_old_support-ticket_flow_compared_with_self-service_model}

Until now, setting up AWS PrivateLink for Managed Postgres required opening a support ticket. Customers provided their Organization ID, Instance ID, and AWS Account IDs, waited for manual provisioning, and then completed the setup in AWS. While this process worked for a single database, it scaled poorly when provisioning instances via deployment pipelines, managing infrastructure as code, or needing immediate connectivity. Additionally, API or Terraform configuration was not feasible under this manual workflow.

To address the problems rooted in manual Private Link provisioning, we decided to build Private Link provisioning into our control plane. The Private Link reconcile process is a core part of our control plane, so ClickHouse Cloud users get full control of private connectivity through the UI, API and Terraform. This feature significantly improves the user experience and reduces the load on our Support team. Now you set it up yourself, without a support ticket: create the endpoint service of your instance in the ClickHouse Cloud console, with the API or with Terraform, and get its service name in about 5 to 10 minutes. Then create a VPC endpoint in your AWS account and add its endpoint ID to the allowlist of your instance.

## How it works {#how_it_works}

[AWS PrivateLink](https://docs.aws.amazon.com/vpc/latest/privatelink/privatelink-access-aws-services.html#interface-endpoint-overview) lets you connect your VPC to services running in other VPCs or AWS accounts, without sending traffic over the public internet. You create an interface VPC endpoint in your own VPC, which gets private IP addresses there. All traffic stays inside the AWS network, which makes the connection more secure and easier to manage, with no need for internet gateways, VPC peering, or public IPs.

> The ClickHouse Managed Postgres Team worked closely with our partners at [Ubicloud](https://www.ubicloud.com/), an open-source cloud company, and implemented PrivateLink in the open-source Ubicloud [codebase](https://github.com/ubicloud/ubicloud).

When PrivateLink is created, ClickHouse Postgres control plane provisions a few required infrastructure items:

- [**Network Load Balancer**](https://docs.aws.amazon.com/elasticloadbalancing/latest/network/introduction.html) **(NLB)**:  We create an NLB in each availability zone (AZ). AWS PrivateLink does not support cross-AZ connectivity, so to offer connectivity in every available zone, we provision an NLB in all AZs.

- [**Endpoint Service**](https://docs.aws.amazon.com/vpc/latest/privatelink/create-endpoint-service.html#create-endpoint-service-nlb): the endpoint service is an infrastructure piece that powers AWS Private Link. It exposes applications behind NLB to Private Link customers.

PrivateLink reconcile process is hooked into the Postgres failover logic, so the NLB always points to the current Postgres primary server. Every connection must be explicitly approved by customers, only after approval clients can establish connection to Postgres server. This guarantees that connections come only from authorized VPCs.

Here is what happens when a client connects. Your application connects to the interface VPC endpoint in your own VPC, using the private hostname of your instance or the DNS names AWS creates for the endpoint. AWS PrivateLink carries that traffic to the endpoint service of your instance without going over the public internet. The endpoint service always points to the current Postgres primary, so connections keep working after a failover. It forwards port 5432 for direct connections and 6432 for PgBouncer. Traffic only flows once you have added the endpoint ID to the allow list of your instance.

The diagram below shows the architecture described earlier. Traffic from customer VPCs is forwarded only after the connection is approved, and the NLB always follows the primary Postgres server.

<video autoplay="1" muted="1" loop="1" controls="1">
  <source src="https://clickhouse.com/uploads/privatelink_dec2026_image1_cea913d17c.mp4" type="video/mp4" />
</video>

Here are a few key design choices worth highlighting:

- **Explicit Approval:** Every PrivateLink connection requires explicit approval. A new endpoint connection remains in a *Pending acceptance* state until you add its VPC Endpoint ID to the allowlist for your Postgres instance.

- **Direct and PgBouncer Connections:** The endpoint service forwards port 5432 for direct Postgres connections and port 6432 for [PgBouncer](https://clickhouse.com/docs/products/managed-postgres/connection#pgbouncer).

- **Built for Failover:** The endpoint service continuously targets the current primary for of your instance, ensuring the same hostname remains functional after a failover.

- **Ingress only:** PrivateLink for Managed Postgres only handles connections initiated from your VPC. It cannot be used to route outbound connections from Managed Postgres to services in your VPC.

- **Dual-Stack Support:** PrivateLink for Managed Postgres supports both IPv4 and IPv6 addressing.

## Getting started {#getting_started}

In general, Private Link configuration is a three-step process:

1. Create the AWS endpoint service for Managed Postgres in ClickHouse Cloud.

1. Create a VPC endpoint in your AWS account.

1. Add the VPC endpoint ID to the allowlist of your instance.

PrivateLink can be configured via the ClickHouse Cloud console, Terraform, or API. Each option is detailed below.

### ClickHouse Cloud console

The ClickHouse Cloud console allows you to configure PrivateLink and enable private DNS integration. It requires a bunch of steps, but worry not, you can automate the process using Terraform or the API.

#### 1. Create the AWS endpoint service for Managed Postgres

This step provisions PrivateLink infrastructure for Postgres instance. It takes a few minutes and is a one time process. Once the step is done, the form will show “Service name” that should be used in next steps.

<video autoplay="1" muted="1" loop="1" controls="1">
  <source src="https://clickhouse.com/uploads/privatelink_dec2026_image2_d37f3372ae.mp4" type="video/mp4" />
</video>

#### 2. Create a VPC endpoint in your AWS account

Use the Service name from the previous step to create an [Interface endpoint](https://docs.aws.amazon.com/vpc/latest/privatelink/create-interface-endpoint.html) in your AWS account (in the AWS console: VPC → Endpoints → Create endpoint, with the endpoint type "Endpoint services that use NLBs and GWLBs"). Leave the "Enable private DNS name" checkbox unchecked for now; we will enable it after the endpoint is approved. Once the endpoint is created, you should use Endpoint ID in the next step.

<video autoplay="1" muted="1" loop="1" controls="1">
  <source src="https://clickhouse.com/uploads/privatelink_dec2026_image3_5e6d8406cd.mp4" type="video/mp4" />
</video>

#### 3. Add the VPC endpoint ID to the allowlist of your instance

Add the Endpoint ID from “Step 2” to the allowlist. The endpoint status will transition from *Pending acceptance* to *Pending*, and eventually to *Available*. Note that even after moving to the *Available* state, initial connections may briefly time out while the AWS control plane reconciles the network setup.

<video autoplay="1" muted="1" loop="1" controls="1">
  <source src="https://clickhouse.com/uploads/privatelink_dec2026_image4_596dcb04b9.mp4" type="video/mp4" />
</video>

#### 4. Enable private DNS name

This step is optional. Once "Create the AWS endpoint service for Managed Postgres" is completed, the connection dialog will show an additional option: "Private link". This option uses a private DNS hostname that is not published to public DNS records. AWS PrivateLink supports automatic DNS configuration to seamlessly manage this hostname. Enabling this setting automatically injects a DNS record into your VPC that points the private DNS hostname to the VPC endpoint. Note that domain ownership verification on the ClickHouse control plane may take 5-10 minutes after completing Step 1. If you try to enable Private link before verification completes, AWS will return an error. In this case, wait 5-10 minutes and try again.

<video autoplay="1" muted="1" loop="1" controls="1">
  <source src="https://clickhouse.com/uploads/privatelink_dec2026_image5_a8a0075608.mp4" type="video/mp4" />
</video>

#### 5. Remove VPC endpoint from allow list

Removing a VPC Endpoint ID from the allowlist triggers the ClickHouse control plane to reject the connection, immediately blocking traffic from that endpoint to the Postgres instance.

<video autoplay="1" muted="1" loop="1" controls="1">
  <source src="https://clickhouse.com/uploads/privatelink_dec2026_image6_cb8a1df2b0.mp4" type="video/mp4" />
</video>

### Terraform

Private Link resources require [ClickHouse Terraform provider](https://registry.terraform.io/providers/ClickHouse/clickhouse/latest/docs) v3.45.0 or later. They’re in beta, and their behavior may change in future versions. See the provider [releases](https://github.com/ClickHouse/terraform-provider-clickhouse/releases) and the [resource examples](https://registry.terraform.io/providers/ClickHouse/clickhouse/3.45.0/docs/resources/postgres_private_endpoint#example-usage) for details.

The example below creates ClickHouse Managed Postgres instance, Private Endpoint  and adds 2 VPC Endpoint IDs to allow list.

```hcl
# Install ClickHouse Terraform provider
terraform {
  required_providers {
    clickhouse = {
      source  = "ClickHouse/clickhouse"
      version = ">= 3.45.0"
    }
  }
}

# Credentials are read from the environment:
# CLICKHOUSE_ORG_ID, CLICKHOUSE_TOKEN_KEY, CLICKHOUSE_TOKEN_SECRET
provider "clickhouse" {}

variable "region" {
  description = "AWS region for the Postgres service"
  type        = string
  default     = "us-east-1"
}

variable "postgres_password" {
  description = "Password for the Postgres service"
  type        = string
  sensitive   = true
}

# Create "pg-privatelink-demo" Postgres resource
resource "clickhouse_postgres_service" "pg" {
  name           = "pg-privatelink-demo"
  cloud_provider = "aws"
  region         = var.region
  size           = "m6gd.large"
  password       = var.postgres_password
}

# Exposes the Postgres service through AWS PrivateLink
resource "clickhouse_postgres_private_endpoint" "pg" {
  postgres_id = clickhouse_postgres_service.pg.id
}

# Allowlist of VPC endpoints that may connect - replace with your own IDs
resource "clickhouse_postgres_private_endpoint_attachment" "pg" {
  postgres_id = clickhouse_postgres_private_endpoint.pg.postgres_id
  allowed_vpc_endpoints = {
    "vpce-0123456789abcdef0" = { description = "app VPC" }
    "vpce-0fedcba9876543210" = { description = "analytics VPC" }
  }
}

# Use this service name when creating the VPC endpoint on the AWS side
output "endpoint_service_name" {
  value = clickhouse_postgres_private_endpoint.pg.endpoint_service_name
}

# Connect to Postgres through this hostname from inside the VPC
output "private_hostname" {
  value = clickhouse_postgres_private_endpoint.pg.private_hostname
}
```

### API

Please refer to [OpenAPI documentation for Managed Postgres](https://clickhouse.com/docs/products/cloud/api-reference/postgres/postgres-private-endpoint-get), which covers operations such as [creating an endpoint service](https://clickhouse.com/docs/products/cloud/api-reference/postgres/postgres-private-endpoint-post) and [managing connections allowlists](https://clickhouse.com/docs/products/cloud/api-reference/postgres/postgres-private-endpoint-patch). The steps are similar: first you need to create an endpoint service using [privateEndpoint POST](https://clickhouse.com/docs/products/cloud/api-reference/postgres/postgres-private-endpoint-post) call and later add the VPC endpoint ID to the allowlist of your instance using [privateEndpoint PATCH](http://privateEndpoint) call.

## DNS {#dns}

DNS plays a crucial role in Private Link for Managed Postgres, especially for TLS. While ClickHouse is not responsible for DNS setup and we cannot cover all edge-cases in our documents, I want to cover some possible setups.

### Private DNS names

The [Private DNS names](https://aws.amazon.com/about-aws/whats-new/2020/01/aws-privatelink-supports-private-dns-names-internal-3rd-party-services/) feature is the simplest way to configure DNS for Private Link; we covered it in **Getting started / ClickHouse Cloud console**. The  private.* hostname part of the certificate we issue for Managed Postgres allows you to connect to Postgres with `sslmode=verify-full`:

<pre><code type='click-ui' language='bash'>
$ psql "host=&lt;hostname&gt; user=&lt;user&gt; sslmode=verify-full"
</code></pre>

Just enable Private DNS names, wait for a couple of minutes, and AWS will take care of DNS for you.

### Endpoint DNS names

When you create an Interface endpoint, AWS creates a publicly available DNS record that resolves to the IP addresses of your endpoint. It also creates zonal DNS records:


![](https://clickhouse.com/uploads/privatelink_dec2026_image7_bbb7668db4.png)

You can use the “DNS names” for connectivity, but be aware that this FQDN is not a Postgres certificate, which means sslmode=verify-full will not work, resulting in errors such as:

```shell
$ psql "host=vpce-0c6b0a1c883b7b856-gwniczt3.vpce-svc-0141e752249896803.us-east-1.vpce.amazonaws.com port=5432 user=postgres dbname=postgres sslmode=verify-full sslrootcert=cert.pem"
psql: error: connection to server at "vpce-0c6b0a1c883b7b856-gwniczt3.vpce-svc-0141e752249896803.us-east-1.vpce.amazonaws.com" (10.0.2.5), port 5432 failed: server certificate for "pgp5gcdvwpka3myf5ae56yh63z.c0.us-east-1.aws.pg.clickhouse.cloud" (and 2 other names) does not match host name "vpce-0c6b0a1c883b7b856-gwniczt3.vpce-svc-0141e752249896803.us-east-1.vpce.amazonaws.com"
```

If you want to use AWS-generated DNS names with TLS, use `sslmode=verify-ca` or `sslmode=require`. This option might be useful if you architect your applications to use zonal DNS to avoid cross-az traffic.

### Hosted private DNS zone

This option is useful when you can't use Private DNS names or rely on third-party DNS servers in AWS. The idea is to create a private DNS zone for your Postgres domain, associate it with your VPC, and add a CNAME record that points to the endpoint DNS name I covered previously. Postgres clients keep connecting to the familiar clickhouse.cloud hostname, and the VPC resolver sends them to the endpoint's private IPs, so traffic stays on PrivateLink:

<video autoplay="1" muted="1" loop="1" controls="1">
  <source src="https://clickhouse.com/uploads/privatelink_dec2026_image8_273904f902.mp4" type="video/mp4" />
</video>

## Conclusion {#conclusion}

PrivateLink for Managed Postgres is now fully self-service. You can set it up from the ClickHouse Cloud console, the API or Terraform, without opening a support ticket. Every connection needs your explicit approval, and the endpoint keeps working after a failover. To get started, follow the [step-by-step guide in our docs](https://clickhouse.com/docs/products/managed-postgres/aws-privatelink).

*Thanks to my colleagues David Wheeler and Gülçin Yıldırım Jelinek for their review of this post.*

---

## Get started with ClickHouse Managed Postgres today

Interested in seeing how ClickHouse Managed Postgres works on your data? Get started with ClickHouse Cloud in minutes and receive $300 in free credits.

[Sign up](https://console.clickhouse.cloud/signUp?intent=pg&loc=blog-cta-3388-get-started-with-clickhouse-managed-postgres-today-sign-up&utm_blogctaid=3388)

---