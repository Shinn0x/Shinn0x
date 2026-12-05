<!-- Palette from the Agex site: black #1a1a1a, grey #57534e, white, orange #ff5f1f -->
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/header-dark.svg">
  <img alt="Naing Shin Thant Zaw. Junior Cloud / DevOps Engineer, AWS Certified, Singapore" src="assets/header-light.svg" width="100%">
</picture>

<a href="https://localhostshinn.xyz"><img alt="Portfolio: localhostshinn.xyz" src="https://img.shields.io/badge/Portfolio-localhostshinn.xyz-57534e?style=flat-square&labelColor=1a1a1a"></a>
<a href="https://www.linkedin.com/in/naing-shin-thant-zaw/"><img alt="LinkedIn: naing-shin-thant-zaw" src="https://img.shields.io/badge/LinkedIn-naing--shin--thant--zaw-57534e?style=flat-square&labelColor=1a1a1a"></a>
<a href="mailto:naingshinthantzaw04@gmail.com"><img alt="Email: naingshinthantzaw31@gmail.com" src="https://img.shields.io/badge/Email-naingshinthantzaw04%40gmail.com-57534e?style=flat-square&labelColor=1a1a1a"></a>
<a href="https://www.credly.com/badges/6e871609-0c99-4973-b61a-cd750183e8a6"><img alt="AWS Certified Solutions Architect – Associate, verify on Credly" src="https://img.shields.io/badge/AWS_Certified-Solutions_Architect_%E2%80%93_Associate-57534e?style=flat-square&labelColor=1a1a1a"></a>
<img alt="Open to junior Cloud and DevOps roles" src="https://img.shields.io/badge/Status-open_to_work-ff5f1f?style=flat-square&labelColor=1a1a1a">

```text
role        Junior Cloud / DevOps Engineer
based       Singapore
certified   AWS Certified Solutions Architect – Associate, September 2026
education   Diploma in Information Technology, Singapore Polytechnic
internship  Tuas Power Generation — 3 production systems in 11 months
focus       AWS infrastructure, automation, troubleshooting
approach    build it, codify it, automate it, document it
```

<br>

### <img src="assets/mark.svg" width="10" height="10" alt=""> Current Projects

<table>
  <tr>
    <td width="50%" valign="top">
      <b>AWS Deployment Pipeline</b><br>
      <sub>Terraform → Ansible over SSM → health check</sub>
      <p>A push to main builds the VPC, EC2, IAM and Route 53 with Terraform, then Ansible configures nginx over Systems Manager. No SSH key, no AWS keys in GitHub, and a second deploy changes nothing.</p>
      <p>dev and prod each have their own GitHub environment, IAM role and state bucket. nginx logs go to CloudWatch with a 5xx email alarm.</p>
      <code>Terraform</code> <code>Ansible</code> <code>GitHub Actions</code> <code>OIDC</code> <code>EC2</code> <code>SSM</code> <code>CloudWatch</code><br><br>
      <a href="https://agex.ops31.tech"><img alt="View the live site" src="https://img.shields.io/badge/LIVE_%E2%86%97-ff5f1f?style=flat-square"></a>
      <a href="https://github.com/Shinn0x/aws-terraform-ansible-deployment-automation"><img alt="View the source code" src="https://img.shields.io/badge/SOURCE_%E2%86%97-1a1a1a?style=flat-square"></a>
      <a href="https://www.linkedin.com/feed/update/urn:li:activity:7534807930307706880/"><img alt="Read the LinkedIn post" src="https://img.shields.io/badge/POST_%E2%86%97-1a1a1a?style=flat-square"></a>
    </td>
    <td width="50%" valign="top">
      <b>aws-bootstrap</b><br>
      <sub>One-time AWS setup for CI</sub>
      <p>Gives each environment of a GitHub repository its own Terraform state bucket and CI role before the first deploy. Each role trusts only its own GitHub environment on main.</p>
      <p>Bash and Terraform. Safe to run again, and every step shows its plan before changing anything.</p>
      <code>Bash</code> <code>Terraform</code> <code>IAM</code> <code>OIDC</code> <code>S3</code><br><br>
      <a href="https://github.com/Shinn0x/aws-bootstrap"><img alt="View the source code" src="https://img.shields.io/badge/SOURCE_%E2%86%97-1a1a1a?style=flat-square"></a>
      <a href="https://www.linkedin.com/feed/update/urn:li:activity:7533963064933629952/"><img alt="Read the LinkedIn post" src="https://img.shields.io/badge/POST_%E2%86%97-1a1a1a?style=flat-square"></a>
    </td>
  </tr>
</table>

<br>

### <img src="assets/mark.svg" width="10" height="10" alt=""> Selected Work

<sub>Self-directed projects built, deployed and documented on personal AWS accounts.</sub>

<table>
  <tr>
    <td width="50%" valign="top">
      <b>Self-Healing AWS Web Tier</b><br>
      <sub>ALB · Auto Scaling · three AZs</sub>
      <p>One ALB routes three paths to independent Auto Scaling groups across three Availability Zones. Each scales at 60% CPU and replaces instances that fail health checks.</p>
      <p>HTTPS with ACM and Route 53, HTTP redirected, and failure testing documented.</p>
      <code>EC2</code> <code>ALB</code> <code>Auto Scaling</code> <code>VPC</code> <code>Route 53</code> <code>ACM</code><br><br>
      <a href="https://localhostshinn.xyz/blog/self-healing-auto-scaling-web-tier"><img alt="Read the write-up" src="https://img.shields.io/badge/WRITE--UP_%E2%86%97-1a1a1a?style=flat-square"></a>
    </td>
    <td width="50%" valign="top">
      <b>Private Static Hosting with Terraform</b><br>
      <sub>S3 · CloudFront · OAC</sub>
      <p>Terraform modules for S3, CloudFront, ACM and Route 53, with a private S3 origin reached only through CloudFront Origin Access Control.</p>
      <p>Traced persistent HTTP 403 errors to a stale CloudFront origin path that prefixed S3 object keys.</p>
      <code>Terraform</code> <code>S3</code> <code>CloudFront</code> <code>OAC</code> <code>Route 53</code> <code>ACM</code><br><br>
      <a href="https://mini.shinn.life/"><img alt="View the live site" src="https://img.shields.io/badge/LIVE_%E2%86%97-ff5f1f?style=flat-square"></a>
      <a href="https://localhostshinn.xyz/blog/s3-cloudfront-oac"><img alt="Read the write-up" src="https://img.shields.io/badge/WRITE--UP_%E2%86%97-1a1a1a?style=flat-square"></a>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <b>Containerised Portfolio</b><br>
      <sub>Docker · ECS Fargate · CI/CD</sub>
      <p>A React portfolio in Docker on ECS Fargate, behind an HTTPS Application Load Balancer and deployed with GitHub Actions.</p>
      <p>Before that, a Jenkins pipeline deployed it to EC2.</p>
      <code>Docker</code> <code>ECS Fargate</code> <code>ALB</code> <code>GitHub Actions</code> <code>Jenkins</code><br><br>
      <a href="https://localhostshinn.xyz"><img alt="View the portfolio" src="https://img.shields.io/badge/LIVE_%E2%86%97-ff5f1f?style=flat-square"></a>
    </td>
    <td width="50%" valign="top">
      <b>Seventy-Eight</b><br>
      <sub>Serverless AI app on Bedrock</sub>
      <p>A React and Python tarot app on API Gateway, Lambda, DynamoDB and Amazon Bedrock. Cards render first, and the slower AI reading follows.</p>
      <p>Throttling, daily quotas and conditional writes stop duplicate model calls. KMS protects sensitive fields, and 13 unit tests cover the draw logic.</p>
      <code>Python</code> <code>React</code> <code>Lambda</code> <code>DynamoDB</code> <code>Bedrock</code> <code>KMS</code><br><br>
      <a href="https://seventy-eight.localhostshinn.xyz/"><img alt="Try Seventy-Eight" src="https://img.shields.io/badge/LIVE_%E2%86%97-ff5f1f?style=flat-square"></a>
      <a href="https://localhostshinn.xyz/blog/seventy-eight-serverless-tarot"><img alt="Read the write-up" src="https://img.shields.io/badge/WRITE--UP_%E2%86%97-1a1a1a?style=flat-square"></a>
    </td>
  </tr>
</table>

<br>

### <img src="assets/mark.svg" width="10" height="10" alt=""> Experience

**Web Developer Intern** · Tuas Power Generation · <sub>April 2025 – February 2026</sub>

Delivered three internal systems into production, working with finance stakeholders from requirements through deployment and handover.

- **Document AI.** An ASP.NET service with custom Azure Document Intelligence models, processing several hundred invoices a month and returning structured JSON to internal systems.
- **Approval workflows.** An ASP.NET and SQL Server application with role-based access, sequential CFO and CEO sign-off, pending queues and stored procedures.
- **Data automation.** A C# Excel-to-SQL Server batch tool that rejected malformed filenames and rows before they reached downstream reports.

<br>

### <img src="assets/mark.svg" width="10" height="10" alt=""> Certifications

**AWS Certified Solutions Architect – Associate** · Amazon Web Services · <sub>September 2026</sub>&nbsp;
<a href="https://www.credly.com/badges/6e871609-0c99-4973-b61a-cd750183e8a6"><img alt="Verify on Credly" src="https://img.shields.io/badge/VERIFY_%E2%86%97-1a1a1a?style=flat-square"></a>

**Google IT Automation with Python Professional Certificate** · Google&nbsp;
<a href="https://www.credly.com/badges/b2e80abf-1a06-4397-94cc-128459f81465/linked_in?t=tojy1y"><img alt="Verify on Credly" src="https://img.shields.io/badge/VERIFY_%E2%86%97-1a1a1a?style=flat-square"></a>

<br>

### <img src="assets/mark.svg" width="10" height="10" alt=""> Stack

<p><img alt="AWS" src="https://img.shields.io/badge/AWS-ff5f1f?style=flat-square"> <img alt="Terraform" src="https://img.shields.io/badge/Terraform-1a1a1a?style=flat-square&logo=terraform&logoColor=white"> <img alt="Ansible" src="https://img.shields.io/badge/Ansible-1a1a1a?style=flat-square&logo=ansible&logoColor=white"> <img alt="Docker" src="https://img.shields.io/badge/Docker-1a1a1a?style=flat-square&logo=docker&logoColor=white"> <img alt="GitHub Actions" src="https://img.shields.io/badge/GitHub_Actions-1a1a1a?style=flat-square&logo=githubactions&logoColor=white"> <img alt="Linux" src="https://img.shields.io/badge/Linux-1a1a1a?style=flat-square&logo=linux&logoColor=white"> <img alt="Git" src="https://img.shields.io/badge/Git-1a1a1a?style=flat-square&logo=git&logoColor=white"> <img alt="Python" src="https://img.shields.io/badge/Python-1a1a1a?style=flat-square&logo=python&logoColor=white"> <img alt="Bash" src="https://img.shields.io/badge/Bash-1a1a1a?style=flat-square&logo=gnubash&logoColor=white"></p>

<sub><b>Infrastructure</b> &nbsp; EC2 · VPC · ALB · Auto Scaling · ECS Fargate · S3 · CloudFront · Route 53 · ACM · Systems Manager</sub><br>
<sub><b>Serverless &amp; security</b> &nbsp; Lambda · API Gateway · DynamoDB · Bedrock · IAM · KMS · CloudWatch</sub><br>
<sub><b>Delivery</b> &nbsp; Terraform · Ansible · Docker · Docker Compose · GitHub Actions · Jenkins · Linux · Python · Bash</sub>

<br>

### <img src="assets/mark.svg" width="10" height="10" alt=""> Now

- Open to **Junior Cloud / DevOps Engineer** roles in Singapore
- Designing a **zero-NAT VPC** that reaches AWS services through VPC endpoints
- Sharing builds and troubleshooting notes on [my portfolio](https://localhostshinn.xyz)

<br>

<sub>every repo is a checkpoint.</sub>
