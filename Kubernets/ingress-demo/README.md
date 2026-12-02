# EKS Ingress lab: two websites, one ALB

Recorded learning session: December 1–2, 2026. This README explains the configuration and checks performed during the session, not a continuously monitored deployment. AWS resources and example URLs may later change.

We built two independent static applications on EKS, each with a Deployment and internal ClusterIP Service. One Application Load Balancer (ALB) supports path-based routing, host-based routing, HTTPS, and a shared landing page.

- Cluster: `ingress-demo`, Mumbai (`ap-south-1`), Kubernetes 1.37 when created.
- Workers: two managed `t3.small` EC2 instances, each with a 20 GiB EBS root disk.
- Namespace: `websites`.
- Controller: AWS Load Balancer Controller v3.7.1, installed with Helm chart 3.7.0.
- ECR repositories: `website1` and `website2`.
- DNS provider and proxy: Cloudflare.
- TLS certificate: ACM certificate for `krishnasenportfolio.win` and `*.krishnasenportfolio.win`.

## Demonstration links

| Purpose | URL |
| --- | --- |
| Main entry; redirects to /home/ | https://krishnasenportfolio.win/ |
| Shared landing page | https://krishnasenportfolio.win/home/ |
| Path routing to Website 1 | https://krishnasenportfolio.win/path1 |
| Path routing to Website 2 | https://krishnasenportfolio.win/path2 |
| Host routing to Website 1 | https://website1.krishnasenportfolio.win/ |
| Host routing to Website 2 | https://website2.krishnasenportfolio.win/ |

The landing-page buttons use /path1 and /path2. The subdomains separately demonstrate host-based routing. All five main URLs were checked after the old-resource cleanup and returned the expected pages.

## Basic flow

~~~mermaid
flowchart TD
    B["Browser"] -->|"HTTPS: Cloudflare certificate"| CF["Cloudflare DNS and proxy"]
    CF -->|"HTTPS: ACM certificate"| ALB["One AWS Application Load Balancer"]
    ALB -->|"Main-domain /: 302 redirect"| HOME["Browser requests /home/"]
    HOME --> CF
    subgraph EKS["EKS ingress-demo: two EC2 workers"]
        CTRL["AWS Load Balancer Controller"]
        S1["website1 ClusterIP Service"]
        S2["website2 ClusterIP Service"]
        P1["Website 1 pod: NGINX and landing page"]
        P2["Website 2 pod: NGINX"]
        CM["Homepage ConfigMap"]
        S1 -.->|"Identifies pods"| P1
        S2 -.->|"Identifies pods"| P2
        CM -.->|"Mounted HTML"| P1
    end
    ALB -->|"/path1, /home/, or website1 hostname at /"| P1
    ALB -->|"/path2 or website2 hostname at /"| P2
    YAML["ingress.yaml"] -.->|"kubectl apply"| CTRL
    CTRL -.->|"Configures AWS resources"| ALB
~~~

Solid arrows show requests. Dotted arrows show configuration or resource relationships. With `target-type: ip`, traffic goes directly from the ALB to pod IPs; it does not traverse the ClusterIP address or controller pod. The Ingress still references Services so the controller can find the correct targets.

The ALB terminates HTTPS and forwards HTTP to pods on port 80. Browser-to-Cloudflare and Cloudflare-to-ALB TLS are separate connections with separate certificates. This is not TLS all the way into the application container.

## Files and where they came from

The working project was originally created at `/Users/Ayush/ingress-demo`, outside the Git repository. These 11 main project files were copied into `Kubernets/ingress-demo/` for version control.

| File | Created/updated during | Purpose |
| --- | --- | --- |
| [website1/index.html](website1/index.html) | Initial page creation | Blue Website 1 page |
| [website2/index.html](website2/index.html) | Initial page creation | Green Website 2 page |
| [website1/Dockerfile](website1/Dockerfile) | Container packaging | Packages Website 1 with NGINX |
| [website2/Dockerfile](website2/Dockerfile) | Container packaging | Packages Website 2 with NGINX |
| [cluster.yaml](cluster.yaml) | Before cluster creation | EKS networking, OIDC and worker configuration |
| [iam_policy.json](iam_policy.json) | Before controller installation | Official controller v3.7.1 AWS permission policy |
| [website1.yaml](website1.yaml) | App deployment; later landing-page update | Website 1 Deployment, ConfigMap mount and ClusterIP Service |
| [website2.yaml](website2.yaml) | App deployment | Website 2 Deployment and ClusterIP Service |
| [ingress.yaml](ingress.yaml) | Routing; later hostname, HTTPS, homepage and redirect updates | One Ingress with all ALB rules |
| [homepage/index.html](homepage/index.html) | Landing-page addition | Source HTML with two navigation buttons |
| [homepage-configmap.yaml](homepage-configmap.yaml) | Landing-page addition | Copy of that HTML mounted into the Website 1 pod |

The README is additional documentation. The complete available session prompt record is in [../prompt.txt](../prompt.txt).

The working folder also contains `cluster-create.log`, `acm-certificate.json`, `routing-test-results.json`, `cleanup-2026-12-02.json`, and `*.before-*.yaml` backups. Those local reports/backups are not needed to deploy this lab and were not copied here. Saved reports describe the time of capture; for example, the certificate report was captured while validation was pending and is not current certificate status.

## 1. Create and preview the applications

We started with two folders and one HTML page per application:

~~~bash
mkdir -p ~/ingress-demo/website1 ~/ingress-demo/website2
cd ~/ingress-demo
python3 -m http.server 8080
~~~

`mkdir -p` creates directories; `cd` changes the working folder. Python temporarily served the folders at localhost:8080/website1/ and localhost:8080/website2/. Control+C stopped that foreground server without closing Terminal.

The HTML is checked in, so a fresh checkout can start here:

~~~bash
cd /path/to/web-resume/Kubernets/ingress-demo
~~~

## 2. Package and test with Docker

Both Dockerfiles contain:

~~~dockerfile
FROM nginx:stable-alpine
COPY index.html /usr/share/nginx/html/index.html
EXPOSE 80
~~~

`FROM` selects the base web server. `COPY` installs the page. `EXPOSE` documents the container port; it does not publish the website.

~~~bash
docker build -t website1:v1 ./website1
docker build -t website2:v1 ./website2

docker run -d --name website1 -p 127.0.0.1:8081:80 website1:v1
docker run -d --name website2 -p 127.0.0.1:8082:80 website2:v1
~~~

An image is the packaged application; a container is a running instance. `-t` names an image/tag, `-d` runs in the background, and `8081:80` maps the Mac port to the container port. Binding to 127.0.0.1 limits these test ports to the local computer.

We tested http://localhost:8081 and http://localhost:8082. These local containers are separate from the later AWS pods. Existing container names must be accounted for before repeating docker run.

## 3. Sign in to AWS and store images in ECR

These are recorded commands, not an instruction to recreate existing resources. The checked-in account IDs, VPC ID, certificate ARN, role names and domain are lab-specific. Replace them when using another account.

~~~bash
aws --version
aws sts get-caller-identity --region ap-south-1
aws login --region ap-south-1
~~~

STS shows the account and identity. `aws login` renews local CLI credentials through browser authentication. Signing into the AWS Console and authenticating the CLI are separate workflows.

~~~bash
aws ecr create-repository --repository-name website1 --image-tag-mutability IMMUTABLE --region ap-south-1
aws ecr create-repository --repository-name website2 --image-tag-mutability IMMUTABLE --region ap-south-1

aws ecr get-login-password --region ap-south-1 |
  docker login --username AWS --password-stdin 946935221576.dkr.ecr.ap-south-1.amazonaws.com
~~~

ECR stores images; it does not run them. IMMUTABLE prevents overwriting an existing tag. The pipe passes a temporary login token directly to Docker; no token belongs in this repository.

~~~bash
docker buildx build --platform linux/amd64,linux/arm64 \
  -t 946935221576.dkr.ecr.ap-south-1.amazonaws.com/website1:v1 \
  --push ./website1
docker buildx build --platform linux/amd64,linux/arm64 \
  -t 946935221576.dkr.ecr.ap-south-1.amazonaws.com/website2:v1 \
  --push ./website2
~~~

The Mac used ARM; the workers use amd64. A multi-platform image supports both. `--push` uploads it. To publish changes later, use a new tag such as v2 and update the Deployment image references; the existing v1 tags are immutable.

## 4. Install eksctl and Helm

kubectl was already installed. Homebrew failed because its installation belonged to another macOS user, so the tools were installed into the current user's ~/.local/bin instead of changing that user's Homebrew ownership.

~~~bash
mkdir -p "$HOME/.local/bin"
eksctl_tmp=$(mktemp -d)
curl -fL https://github.com/eksctl-io/eksctl/releases/latest/download/eksctl_Darwin_arm64.tar.gz -o "$eksctl_tmp/eksctl.tar.gz"
tar -xzf "$eksctl_tmp/eksctl.tar.gz" -C "$HOME/.local/bin" eksctl

helm_tmp=$(mktemp -d)
curl -fL https://get.helm.sh/helm-v4.3.2-darwin-arm64.tar.gz -o "$helm_tmp/helm.tar.gz"
tar -xzf "$helm_tmp/helm.tar.gz" -C "$helm_tmp"
install -m 755 "$helm_tmp/darwin-arm64/helm" "$HOME/.local/bin/helm"
export PATH="$HOME/.local/bin:$PATH"

eksctl version
helm version --short
~~~

`curl -fL` downloads and follows redirects while failing on HTTP errors. `tar` extracts archives. `mktemp` creates a temporary directory. `install -m 755` copies an executable. PATH lets the shell find it in this terminal session.

eksctl creates EKS infrastructure; kubectl manages Kubernetes resources; Helm installs Kubernetes packages. Helm is not compulsory, but we chose it to simplify controller installation and maintenance. The NGINX inside each website image is a web server, not an NGINX Ingress Controller.

## 5. Create the cluster from cluster.yaml

Important settings in the checked-in file:

| Setting | Meaning |
| --- | --- |
| metadata.name: ingress-demo | Cluster name |
| region: ap-south-1 | Mumbai |
| autoModeConfig.enabled: false | Use managed workers and install our controller ourselves |
| iam.withOIDC: true | Enable IAM roles for Kubernetes service accounts |
| vpc.nat.gateway: Disable | No NAT gateway |
| publicAccess/privateAccess: true | Public and private Kubernetes API endpoints |
| desiredCapacity: 2 | Initial two workers |
| minSize: 1 / maxSize: 2 | Node group bounds; not an installed pod-demand autoscaler |
| volumeSize: 20 | Each worker gets a 20 GiB disk |
| privateNetworking: false | Workers use public subnets |
| ssh.allow: false | No SSH access enabled by this configuration |

~~~bash
eksctl create cluster --config-file cluster.yaml --dry-run
eksctl create cluster --config-file cluster.yaml 2>&1 | tee cluster-create.log
~~~

The dry run validates configuration without creating infrastructure. The second command creates billable AWS resources. `2>&1` combines standard output and errors; `tee` displays and saves the output.

The cluster was created with Kubernetes 1.37; cluster.yaml does not pin a version, so a later eksctl invocation could select another default. AWS CloudFormation managed the cluster, worker and add-on role stacks. Each EC2 worker runs pods and uses its own EBS root disk.

kubectl uses ~/.kube/config to choose a cluster. To target this lab explicitly:

~~~bash
kubectl config use-context user1@ingress-demo.ap-south-1.eksctl.io
kubectl get nodes -o wide
~~~

Both workers became Ready. The initial VPC CNI OIDC warning occurred before the later OIDC/role setup stage; eksctl subsequently created the CNI role, updated the add-on and completed successfully.

## 6. Create the controller's IAM identity

~~~bash
curl -fL https://raw.githubusercontent.com/kubernetes-sigs/aws-load-balancer-controller/v3.7.1/docs/install/iam_policy.json -o iam_policy.json
aws iam create-policy --policy-name IngressDemoLoadBalancerControllerPolicy --policy-document file://iam_policy.json

eksctl create iamserviceaccount \
  --cluster ingress-demo --region ap-south-1 \
  --namespace kube-system --name aws-load-balancer-controller \
  --role-name IngressDemoLoadBalancerControllerRole \
  --attach-policy-arn arn:aws:iam::946935221576:policy/IngressDemoLoadBalancerControllerPolicy \
  --approve
~~~

Policy = allowed AWS actions. IAM role = AWS identity with those permissions. Kubernetes service account = controller identity in the cluster. OIDC and the role trust policy bind that exact service account to the IAM role. `--approve` creates the resources.

## 7. Install the AWS Load Balancer Controller with Helm

~~~bash
helm repo add eks https://aws.github.io/eks-charts
helm repo update eks
helm install aws-load-balancer-controller eks/aws-load-balancer-controller \
  --version 3.7.0 --namespace kube-system \
  --kube-context user1@ingress-demo.ap-south-1.eksctl.io \
  --set image.tag=v3.7.1 \
  --set clusterName=ingress-demo \
  --set serviceAccount.create=false \
  --set serviceAccount.name=aws-load-balancer-controller \
  --set region=ap-south-1 --set vpcId=vpc-05caa4d4f219a5f0b \
  --wait --timeout 5m
~~~

The Helm chart version and controller image version are different fields. We reuse the previously created service account. Explicit region/VPC settings avoid depending on container access to EC2 instance metadata. `--wait` waits for readiness.

Installing the controller alone did not create the ALB. It watches Ingress resources, then configures AWS resources. Two controller replicas were verified Ready.

## 8. Deploy applications and internal Services

Historical sequence: first website1.yaml, then website2.yaml, each with a Deployment and ClusterIP Service. Later we added the landing-page ConfigMap mount to Website 1.

For the FINAL checked-in configuration, create the ConfigMap before Website 1:

~~~bash
kubectl create namespace websites
kubectl apply -f homepage-configmap.yaml
kubectl apply -f website1.yaml
kubectl apply -f website2.yaml
kubectl get deployments,pods,services -n websites -o wide
~~~

If the namespace already exists, skip its creation.

A Deployment maintains the requested pod replica count. A pod runs the container. The image field selects the ECR image. A ClusterIP Service provides a stable internal address. Matching `app: website1` or `app: website2` labels select each application's pods.

Each application has one replica. Both can be scheduled on the same worker; two workers do not mean one application is permanently assigned to each.

There are no application PVCs in this lab. The landing-page volume comes from a ConfigMap, not EBS. Worker EBS disks store the worker operating system and container runtime data.

## 9. Apply path-based and host-based Ingress rules

~~~bash
kubectl apply -f ingress.yaml
kubectl describe ingress websites-ingress -n websites
~~~

There is ONE Ingress, `websites-ingress`, in namespace websites, managing ONE ALB named ingress-demo-alb.

| Ingress field/annotation | Meaning |
| --- | --- |
| apiVersion / kind | Kubernetes Ingress resource type |
| metadata.name / namespace | Resource name and logical scope |
| ingressClassName: alb | Handled by the AWS controller |
| scheme: internet-facing | Public-facing ALB |
| target-type: ip | Target pod IPs |
| healthcheck-path: / | Check application responses at / |
| listen-ports | HTTP 80 and HTTPS 443 |
| certificate-arn | ACM certificate used on HTTPS listener |
| transforms.website1 / website2 | Strip /path1 or /path2 before forwarding |
| actions.root-home | Custom redirect action |
| backend.service | Select application Service/port, or named annotation action |

`Prefix` matches a path and its path segments below it. `Exact` matches only that path. The initial unhosted path rules match any hostname; the hostname rules handle the corresponding hostname's root. These are not isolated host-specific application URL spaces: path rules can take precedence for cross-path requests such as website1-host/path2.

Path rewrite example: /path1 becomes / inside Website 1; /path1/example becomes /example. This changes the forwarded request, not the browser URL, and does not create missing application pages.

Before DNS changes we tested host rules directly:

~~~bash
curl -H "Host: website1.krishnasenportfolio.win" http://ingress-demo-alb-508672035.ap-south-1.elb.amazonaws.com/
curl -H "Host: website2.krishnasenportfolio.win" http://ingress-demo-alb-508672035.ap-south-1.elb.amazonaws.com/
~~~

`-H` supplies an HTTP request header. It lets the ALB select the hostname rule without requiring that hostname to resolve in DNS yet.

## 10. Connect Cloudflare DNS

All three website records point to:

~~~text
ingress-demo-alb-508672035.ap-south-1.elb.amazonaws.com
~~~

| CNAME name | Purpose | Proxy status |
| --- | --- | --- |
| @ | Main domain | Proxied |
| website1 | Website 1 subdomain | Proxied |
| website2 | Website 2 subdomain | Proxied |
| _1809d936a88faa84a3d5591c6bc7ad8c | ACM domain validation | DNS only |

The validation record's target is `_f2f6c08aefbfaaa668fa2e22c8761752.wzccmgtwzk.acm-validations.aws`. This is a public validation record, not an AWS credential. Leave it in place for renewal while using the certificate.

A CNAME contains a hostname, not https:// or a URL path. Cloudflare flattens the main-domain CNAME. DNS finds the destination; it does not route /path1 versus /path2. Cloudflare proxying is separate from DNS resolution and remains enabled for all website hostnames.

## 11. Request and attach an ACM certificate

~~~bash
aws acm request-certificate \
  --domain-name krishnasenportfolio.win \
  --subject-alternative-names '*.krishnasenportfolio.win' \
  --validation-method DNS --idempotency-token ingressdemohttps \
  --tags Key=Project,Value=ingress-demo --region ap-south-1

aws acm describe-certificate \
  --certificate-arn arn:aws:acm:ap-south-1:946935221576:certificate/e8efffe5-719b-427b-a7d3-1861b8b1451e \
  --region ap-south-1
~~~

The certificate is in the ALB's Mumbai region. The main domain and wildcard cover the domain and immediate subdomains. We added the DNS-only validation CNAME, waited for ISSUED, then applied the certificate ARN and HTTPS listener in ingress.yaml.

~~~bash
kubectl apply -f ingress.yaml
~~~

A listener accepts traffic on a port. HTTPS uses 443 and the certificate; HTTP uses 80. Both remain configured. Only the main-domain exact root rule explicitly redirects to HTTPS /home/; we did not configure a universal HTTP-to-HTTPS redirect.

## 12. Add the shared landing page and root redirect

homepage-configmap.yaml supplies the same HTML as homepage/index.html. Website 1 mounts that ConfigMap at `/usr/share/nginx/html/home`. NGINX serves it at /home/. Edit both copies together when changing the landing page.

~~~bash
kubectl apply -f homepage-configmap.yaml
kubectl apply -f website1.yaml
kubectl apply -f ingress.yaml
kubectl rollout status deployment/website1 -n websites
~~~

The main-domain exact / rule references `root-home` with port name `use-annotation`. That is a redirect action, not a third Service. The ALB returns HTTP 302, asking the browser to request https://krishnasenportfolio.win/home/. Other application paths and hostname roots keep their existing rules.

## Troubleshooting we actually encountered

| Symptom | What we found / did |
| --- | --- |
| Could not find project files in WEB_RESUME | The working lab was under ~/ingress-demo, not the open repo. The source is now copied here. |
| Homebrew permission denied | Installed tools in ~/.local/bin; did not take ownership of another user's Homebrew. |
| AWS session expired | Reauthenticated the CLI using aws login; Console authentication is separate. |
| Cloudflare 1016 after old infrastructure shutdown | Old DNS still pointed at a deleted ALB. Updated it to the new ALB. |
| HTTPS timeout / Cloudflare 522 | At inspection the new ALB only had HTTP port 80. Issued ACM certificate and added HTTPS 443; then verified requests succeeded. |
| Main domain returned 404 | No root rule existed; added exact-root redirect to /home/. |
| Host tests worked but browser subdomains did not | Host headers worked before DNS; later added both subdomain CNAMEs. |
| Ingress backups looked like extra resources | The before-* files were local backups. kubectl get ingress -A showed one deployed Ingress. |

An error code alone is not proof of a universal cause; these explanations refer to our inspected lab state.

## Verification commands

Choose the right context before commands that change a cluster:

~~~bash
kubectl config current-context
kubectl --context user1@ingress-demo.ap-south-1.eksctl.io get nodes
kubectl --context user1@ingress-demo.ap-south-1.eksctl.io get pods -A
kubectl --context user1@ingress-demo.ap-south-1.eksctl.io get svc -n websites
kubectl --context user1@ingress-demo.ap-south-1.eksctl.io get ingress -A
kubectl --context user1@ingress-demo.ap-south-1.eksctl.io describe ingress websites-ingress -n websites

curl -fsSL https://krishnasenportfolio.win/
curl -fsS https://krishnasenportfolio.win/path1
curl -fsS https://krishnasenportfolio.win/path2
curl -fsS https://website1.krishnasenportfolio.win/
curl -fsS https://website2.krishnasenportfolio.win/
~~~

`get` lists status, `describe` includes details/events, `-n` selects a namespace, `-A` means all namespaces. curl `-f` fails on HTTP errors, `-sS` keeps normal output quiet but shows errors, and `-L` follows redirects. To inspect response headers use `curl -I URL`.

## Resource cleanup and remaining study

On December 2, after checking dependencies and testing all five main URLs, we removed the OLD deployment's two stopped t3.micro instances, their two 8 GiB disks, two detached 1 GiB data disks, old AMI/snapshot, krishna-database-web ECR repository, zero-capacity Auto Scaling group and four old alarms.

We kept ingress-demo, both t3.small workers and their two 20 GiB disks, the ALB and managed public IPs, website1/website2 images, ACM certificate and current CloudFormation/IAM resources. Both workers remained Ready and the five URLs passed after cleanup.

This cleanup did not shut down the current billable deployment. Do not stop/delete the current workers or ALB to save money while expecting these links to stay online. Deleting a managed worker directly can also trigger its replacement.

The deployment portion of the instructor's task was completed and tested. A detailed comparison of Istio, Traefik and NGINX Ingress versus the AWS controller remains a separate study item; this repository does not claim those alternatives were installed.

## Official references

- [EKS and AWS Load Balancer Controller installation](https://docs.aws.amazon.com/eks/latest/userguide/lbc-helm.html)
- [Controller Ingress annotations](https://kubernetes-sigs.github.io/aws-load-balancer-controller/latest/guide/ingress/annotations/)
- [Kubernetes Ingress](https://kubernetes.io/docs/concepts/services-networking/ingress/)
- [eksctl VPC configuration](https://docs.aws.amazon.com/eks/latest/eksctl/vpc-configuration.html)
- [ACM DNS validation](https://docs.aws.amazon.com/acm/latest/userguide/dns-validation.html)
- [Cloudflare DNS records](https://developers.cloudflare.com/dns/manage-dns-records/how-to/create-dns-records/)
