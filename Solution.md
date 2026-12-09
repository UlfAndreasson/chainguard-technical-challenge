# SOLUTION: Chainguard Solutions Engineer Technical Challenge

In this technical challenge I will be ...

## Environment Setup

### 1. Clone the Repository

### 2. Spin up a Linux VM
### 3. Install Container Engine

  I run Docker Desktop on/in my Macbook and focus on the task not infrasturcture 

  I chose to use Docker Desktop on my MacBook instead of setting up a separate Linux VM. Thsi allowes me to focus on container security and remediation rather than infrastructure setup.

  ### Tool selection
    
    | Tool | Purpose | Why I chose it | Alternatives considered |
    |---|---|---|---|
    | Docker Desktop (macOS) | Container engine | Runs containers in a lightweight Linux VM, which meets the Linux VM requirement without a separately managed VM. Includes Docker Scout and supports Kind. | Podman, Colima, Rancher Desktop |
    | Docker Scout | CVE scanning, SBOM | Built into the Docker CLI. One tool for both vulnerability scanning and SPDX SBOM generation. | Syft |
    | Trivy | CVE scanning | Open source and widely used in CI/CD pipelines. Reports OS and language findings separately, with JSON output for comparison. | Grype |
    | govulncheck | Go vulnerability analysis | The Go team's official tool, based on the Go vulnerability database. Its call-graph analysis shows which vulnerabilities the code can actually reach, which I used to prioritise remediation. | – |
    | Cosign | Image signing and verification | Sigstore project and de facto standard for signing OCI images. Signatures are stored in the registry next to the image, and both key-based and keyless signing are supported. | Notation (Notary v2) |
    | Distribution (registry:3) | Local OCI registry | Reference OCI registry implementation that runs as a single container. | Harbor, Zot |
    | Kind | Local Kubernetes cluster | Runs Kubernetes nodes as Docker containers. Lightweight, quick to create and remove, and easy to connect to a local registry. | minikube, k3d |
    
    Using two image scanners with different vulnerability databases was deliberate: the differences between their results are part of the analysis, not noise.

## Container Security Fundamentals

  Working with the Go application located in the `/go` directory of this repository. 

### Requirements

  I install golang:1-bookworm as the app is written in Go and has the following Debian plus SDK, build tools, system libraries and other tools for managing Go dependencies

**1. Containerization**
- Create a single-stage Dockerfile

  ```
  FROM golang:1-bookworm
  WORKDIR /app
  COPY go/go.mod go/go.sum ./
  RUN go mod download
  COPY go/main.go ./
  RUN CGO_ENABLED=0 go build -o hello-server .
  EXPOSE 8080
  ENTRYPOINT ["/app/hello-server"]
  ```

- Create a multi-stage Dockerfile

  ```
  FROM golang:1-bookworm AS builder
  WORKDIR /app
  COPY go/go.mod go/go.sum ./
  RUN go mod download
  COPY go/main.go ./
  RUN CGO_ENABLED=0 go build -o hello-server .
  FROM debian:bookworm-slim
  COPY --from=builder /app/hello-server /hello-server
  USER 65532:65532
  EXPOSE 8080
  ENTRYPOINT ["/hello-server"]
  ```

  ```
  ~/chainguard-technical-challenge/chainguard-technical-challenge 16:49 % curl localhost:8081
  Hello World!
  ~/chainguard-technical-challenge/chainguard-technical-challenge 16:49 % curl localhost:8082
  Hello World!
  ```

  ```
  docker images hello-server
  IMAGE                        ID             DISK USAGE   CONTENT SIZE   EXTRA
  hello-server:single-v1       9dcdc95aa64c       1.63GB          375MB
  hello-server:multi-v1        88781fab8367        154MB         34.6MB
  hello-server:chainguard-v1   cfdea92e84e7       18.8MB         6.53MB
  ```

**2. Security Analysis**
- Scan both containers with a CVE scanner

    I used both Docker Scout and Trivy to identify container and application vulnerabilities, complemented by Govulncheck to analyse Go specific vulnerabilities.
  
    #### Vulnerability Assessment – Before Remediation (Scout and Trivy)
  
    | Severity | Single Scout | Single Trivy | Multi Scout | Multi Trivy |
    |---|---:|---:|---:|---:|
    | Critical | 10 | 5 | 10 | 1 |
    | High | 54 | 267 | 35 | 56 |
    | Medium | 67 | 1,048 | 36 | 143 |
    | Low | 172 | 1,038 | 45 | 99 |
    | Unspecified / Unknown | 12 | 44 | 1 | 21 |
    | **Total findings** | **315** | **2,402** | **127** | **320** |
  
    The differences between different scanners are to highlight the importance of understanding scanner coverage, vulnerability databases and severity classifications.
  
    Also, both scanners show a significant reduction in reported vulnerabilities when moving from a single-stage to a multi-stage build. This demonstrates that optimising the container build reduces the attack surface but does not necessarily address vulnerabilities per se.
  
    #### Application Vulnerability Reachability Analysis (Govulncheck)
  
    To complement Docker Scout and Trivy, I used Govulncheck to perform a deeper analysis of the Go application and its dependencies. Since both containers use the same source code and application dependencies, the analysis is relevant to both images. This is also supported by Trivy identifying the same 65 Go-related findings in both images.
    
    Govulncheck identified:
    
    - 11 vulnerabilities in functions reachable from the application.
    - 8 additional vulnerabilities in imported packages.
    - 43 additional vulnerabilities in required modules.
    
    All 11 reachable vulnerabilities originate from golang.org/x/net.
    
    This provides an additional dimension to vulnerability management by distinguishing between vulnerable components being present and vulnerable functions being reachable from the application. While all identified vulnerabilities should be evaluated, reachability analysis helps prioritise remediation based on potential exposure rather than vulnerability counts alone.

- Document all vulnerabilities found

    All identified vulnerabilities, regardless of severity, are in the following reports:
    - [Single-stage – Docker Scout](reports/before/single-scout.md)
    - [Multi-stage – Docker Scout](reports/before/multi-scout.md)
    - [Single-stage – Trivy](reports/before/single-v1.txt)
    - [Multi-stage – Trivy](reports/before/multi-v1.txt)
    - [Go Application – Govulncheck](https://github.com/UlfAndreasson/chainguard-technical-challenge/blob/solution/reports/before/govulncheck.txt)

- Compare results between both approaches

    Both images report 10 critical vulnerabilities, demonstrating that a multi-stage build alone is not sufficient. Further analysis and dependency remediation are required.

    | Metric | Single-stage | Multi-stage | Reduction |
    |---|---:|---:|---:|
    | Disk usage | 1,627 MB | 154 MB | 90.5% |
    | Content size | 375 MB | 34.6 MB | 90.8% |
    | Detected packages (Scout) | 306 | 143 | 53.3% |
    | **Docker Scout** | | | |
    | Critical | 10 | 10 | 0.0% |
    | High | 54 | 35 | 35.2% |
    | Medium | 67 | 36 | 46.3% |
    | Low | 172 | 45 | 73.8% |
    | Unspecified | 12 | 1 | 91.7% |
    | **Total Scout findings** | **315** | **127** | **59.7%** |
    | **Trivy** | | | |
    | Critical | 5 | 1 | 80.0% |
    | High | 267 | 56 | 79.0% |
    | Medium | 1,048 | 143 | 86.4% |
    | Low | 1,038 | 99 | 90.5% |
    | Unknown | 44 | 21 | 52.3% |
    | **Total Trivy findings** | **2,402** | **320** | **86.7%** |
    | **Vulnerability origin (Trivy)** | | | |
    | OS findings | 2,337 | 255 | 89.1% |
    | Go findings | 65 | 65 | 0.0% |
  
    **Container architecture**
    
    The multi-stage build reduces image size by approximately 90% and the number of detected packages by 53%. Docker Scout reports a 59.7% reduction in vulnerability findings, while Trivy reports a reduction of 86.7%. The main reason for this reduction is the removal of unnecessary build tools, development libraries and other packages from the runtime image.
    
    **OS vs. application vulnerabilities**
    
    Trivy reports a reduction in OS-related findings from 2,337 to 255. However, the same 65 Go-related findings remain in both images. In the single-stage image, packages such as linux-libc-dev, binutils and curl-related libraries account for approximately 66% of the OS-related findings. Within the application, golang.org/x/net and golang.org/x/crypto account for 56 of the 65 reported findings.
    
    This demonstrates that reducing the container attack surface and patching application dependencies are two separate but complementary activities.
    
    **Scanner comparison**
    
    Docker Scout and Trivy report significantly different vulnerability counts, even when scanning the same container images. These differences can be attributed to vulnerability databases, package identification, reporting granularity and severity classification. For example, CVE-2024-45337 is classified as Critical by Docker Scout but High by Trivy. This highlights the importance of understanding how scanners identify and classify vulnerabilities rather than relying solely on the total number of reported findings.
    
    **Remediation priorities**
    
    Based on the findings, the next steps are to:
    
    - Analyse the reachability of vulnerable Go functions.
    - Update vulnerable application dependencies.
    - Evaluate alternative or more secure base images.
    - Rebuild and rescan both container images.
    - Validate that the application remains functional.
    
    The objective is to reduce both the attack surface and the actual security risk, rather than simply achieving a lower CVE count.


**3. Remediation**
- Patch the Go application (and its dependencies)

    Based on the initial assessment, I identified six vulnerable Go modules accounting for 65 vulnerability findings. Govulncheck also identified 11 reachable vulnerabilities in `golang.org/x/net`. I used Go's native dependency management tools within the existing single-stage container, keeping the build environment and compiler unchanged.
        
    - `go list` and `go mod why` to understand existing dependencies.
    - `go get` to upgrade vulnerable modules.
    - `go mod tidy` and `go mod verify` to manage and verify dependencies.
    - `go test` and `go build` to validate compilation.
    - `go version -m` to verify the dependencies included in the compiled binary.
    
    I then rebuilt both container images without changing the base image selections, allowing me to measure the impact of application remediation separately.
        
    **Dependency updates**
    
    | Dependency | Before | After |
    |---|---|---|
    | Gin Framework | v1.8.1 | v1.12.0 |
    | golang.org/x/net | 2021-02-26 | v0.65.0 |
    | golang.org/x/crypto | 2021-07-11 | v0.61.0 |
    | golang.org/x/sys | 2021-08-06 | v0.51.0 |
    | golang.org/x/text | v0.3.6 | v0.45.0 |
    | Google Protobuf | v1.28.0 | v1.36.12 |
    | Minimum Go requirement | 1.18 | 1.26.0 |
    | Go compiler | 1.27.5 | 1.27.5 |
        
    However, the dependency upgrades introduced new transitive dependencies. During the subsequent vulnerability scan, a new vulnerability (CVE-2026-40898 / GO-2026-5676) was identified in `github.com/quic-go/quic-go`.
    
    A targeted upgrade from v0.59.0 to v0.59.1 was performed, followed by another build and vulnerability assessment.
    
    | Scanner / Metric | v1 | v2 | v2.1 |
    |---|---:|---:|---:|
    | Docker Scout – Single-stage | 65 | 1 | 0 |
    | Docker Scout – Multi-stage | 65 | 1 | 0 |
    | Trivy – Single-stage | 65 | 1 | 0 |
    | Trivy – Multi-stage | 65 | 1 | 0 |
    | Govulncheck – Reachable | 11 | 1 | 0 |
    | Govulncheck – Other findings | 51 | 0 | 0 |
    
    All three scanners now report zero known application vulnerabilities within their respective scanning scope.
    
    This demonstrates the importance of iterative remediation and continuous vulnerability scanning, as dependency upgrades can introduce new vulnerabilities while resolving existing ones.
    
    No changes were made to the application source code or base image selections during this phase.
    
    **Final application vulnerability reports (v2.1)**
    
    - [Single-stage – Docker Scout](reports/after/single-scout-app-v2.1.md)
    - [Multi-stage – Docker Scout](reports/after/multi-scout-app-v2.1.md)
    - [Single-stage – Trivy](reports/after/single-trivy-app-v2.1.json)
    - [Multi-stage – Trivy](reports/after/multi-trivy-app-v2.1.json)
    - [Go Application – Govulncheck](reports/after/govulncheck-app-v2.1.txt)
      
- Update or optimize base images as needed

    After addressing the application vulnerabilities, I focused on reducing the remaining OS-related vulnerabilities.
    I evaluated three different approaches:
    
    | Approach | Base image | Dockerfile |
    |---|---|---|
    | Traditional OS patching | Debian | [Single-stage](Dockerfile.single-v3) |
    | Traditional OS patching | Debian Slim | [Multi-stage](Dockerfile.multi-v3) |
    | Minimal runtime | Scratch | [Scratch](Dockerfile.scratch) |
    | Hardened runtime | Chainguard Static | [Chainguard](Dockerfile.chainguard) |
    
    **Traditional OS patching**
    
    I used Debian's native package management tools to install available security updates:
    
    - `apt-get update` – Update package information.
    - `apt-get upgrade -y` – Install available updates.
    - `rm -rf /var/lib/apt/lists/*` – Remove unnecessary package metadata.
    
    An initial attempt to patch the multi-stage image showed no improvement because the updates were applied to the builder rather than the runtime stage. This was corrected in v3.1.
    
    **Minimal runtime – Scratch**
    
    Since the Go application is statically compiled, it can run without a traditional Linux distribution.
    
    Scratch removes all unnecessary OS packages but requires additional components, such as CA certificates, to be managed manually when needed.
    
    **Hardened runtime – Chainguard**
    
    Chainguard Static provides a minimal, maintained runtime based on Wolfi, including CA certificates and a non-root user.
    
    All approaches use the same patched application dependencies, allowing me to evaluate the impact of base image optimisation separately.
        
- Rescan and document improvements
  
    All final container images were rescanned using Docker Scout and Trivy, including both OS and application vulnerabilities.
    
    | Image | Docker Scout | Trivy OS | Trivy Go | Trivy Total |
    |---|---:|---:|---:|---:|
    | Single v1 – Original | 315 | 2,337 | 65 | 2,402 |
    | Single v2.1 – App patched | 250 | 2,337 | 0 | 2,337 |
    | Single v3 – OS patched | 237 | 2,278 | 0 | 2,278 |
    | Multi v1 – Original | 127 | 255 | 65 | 320 |
    | Multi v2.1 – App patched | 62 | 255 | 0 | 255 |
    | Multi v3.1 – OS patched | 49 | 204 | 0 | 204 |
    | **Scratch v3** | **0** | **0** | **0** | **0** |
    | **Chainguard v3** | **0** | **0** | **0** | **0** |
    
    **Traditional OS patching results**
    
    | Metric | Single-stage | Multi-stage |
    |---|---:|---:|
    | Docker Scout findings reduction | 5.2% | 21.0% |
    | Trivy findings reduction | 2.5% | 20.0% |
    | Trivy findings with available fixes before patching | 59 | 51 |
    | Trivy findings with available fixes after patching | 0 | 0 |
    | Remaining Trivy Critical findings | 5 | 1 |
    
    Although all findings with available fixes identified by Trivy were resolved, a significant number of vulnerabilities remain.
    This demonstrates a limitation of traditional OS patching: security teams depend on upstream maintainers to provide fixes, even when vulnerable packages are not required by the application.
    
    **Scratch vs. Chainguard**
    
    | Metric | Scratch | Chainguard Static |
    |---|---:|---:|
    | Disk usage | 30.5 MB | 31.1 MB |
    | Content size | 10.5 MB | 10.6 MB |
    | Detected packages (Scout) | 21 | 26 |
    | OS packages (Trivy) | 0 | 2 |
    | Go components (Trivy) | 21 | 21 |
    | Docker Scout findings | 0 | 0 |
    | Trivy findings | 0 | 0 |
    | CA certificates | No | Yes |
    | Maintained OS base | No | Yes |
    | Shell | No | No |
    | Non-root user | Yes | Yes |
    
    Both Scratch and Chainguard achieve zero reported vulnerabilities within the scope of the scanners. However, Chainguard provides a maintained minimal runtime with only a small increase in image size compared to Scratch.

    **Final container vulnerability reports (v3 / v3.1)**
    - [Single-stage – Docker Scout](https://github.com/UlfAndreasson/chainguard-technical-challenge/blob/solution/reports/after/single-scout-full-v3.md)
    - [Multi-stage – Docker Scout](https://github.com/UlfAndreasson/chainguard-technical-challenge/blob/solution/reports/after/multi-scout-full-v3.1.md)
    - [Single-stage – Trivy](https://github.com/UlfAndreasson/chainguard-technical-challenge/blob/solution/reports/after/single-trivy-full-v3.json)
    - [Multi-stage – Trivy](https://github.com/UlfAndreasson/chainguard-technical-challenge/blob/solution/reports/after/multi-trivy-full-v3.1.json)
    - [Scratch – Docker Scout](https://github.com/UlfAndreasson/chainguard-technical-challenge/blob/solution/reports/after/scratch-scout-full-v3.md)
    - [Scratch – Trivy](https://github.com/UlfAndreasson/chainguard-technical-challenge/blob/solution/reports/after/scratch-trivy-full-v3.json)
    - [Chainguard – Docker Scout](https://github.com/UlfAndreasson/chainguard-technical-challenge/blob/solution/reports/after/chainguard-scout-full-v3.md)
    - [Chainguard – Trivy](https://github.com/UlfAndreasson/chainguard-technical-challenge/blob/solution/reports/after/chainguard-trivy-full-v3.json)
 
    **Key findings and conclusions**
    
    - Multi-stage builds significantly reduce image size and the container attack surface.
    - Application dependency remediation and OS remediation are separate but complementary activities.
    - Dependency upgrades can introduce new vulnerabilities, requiring iterative scanning and remediation.
    - Traditional OS patching is limited by the availability of upstream security fixes.
    - Minimal runtime images reduce unnecessary dependencies and the associated maintenance effort.
    - Chainguard provides a maintained minimal runtime with almost the same image size as Scratch.
    
    Zero reported vulnerabilities does not guarantee that an image is secure. Continuous scanning, regular rebuilding and secure deployment practices remain necessary.

**4. Deployment**
- Run as a standalone container and validate deployment is functional

    All four final container images were deployed as standalone containers using Docker. Each container was exposed on a separate local port to validate functionality independently.
    
    I used:
    - `docker run` to deploy the containers.
    - `docker ps` to verify container status.
    - `curl` to validate HTTP response and application functionality.
    - `docker inspect` to verify runtime user configuration.
    
    | Validation | Single v3 | Multi v3.1 | Scratch v3 | Chainguard v3 |
    |---|---|---|---|---|
    | Host port | 8091 | 8092 | 8093 | 8094 |
    | Container status | Running | Running | Running | Running |
    | HTTP status | 200 OK | 200 OK | 200 OK | 200 OK |
    | Application response | Pass | Pass | Pass | Pass |
    | Runtime user | Root | 65532 | 65532 | 65532 |
    | Docker Scout findings | 237 | 49 | 0 | 0 |
    | Trivy findings | 2,278 | 204 | 0 | 0 |
    
    All four deployments returned the expected "Hello World!" response, confirming that the application remains functional after dependency remediation and base image optimisation.
    
    The multi-stage, Scratch and Chainguard containers also run as non-root users, providing an additional security improvement.
  
    - [Deployment validation report](reports/after/deployment-validation.txt)


### Deliverables
- All Dockerfiles
- Vulnerability scan reports (before/after)
- Documentation of findings and methodology

All deliverables are available in the solution branch.

- Dockerfiles
  - [Single-stage](Dockerfile.single)
  - [Multi-stage](Dockerfile.multi)
  - [Single-stage – OS patched](Dockerfile.single-v3)
  - [Multi-stage – OS patched](Dockerfile.multi-v3)
  - [Scratch](Dockerfile.scratch)
  - [Chainguard](Dockerfile.chainguard)

- Vulnerability scan reports
  - [Before remediation](reports/before/)
  - [After remediation](reports/after/)

- [Deployment validation report](reports/after/deployment-validation.txt)

---

## Bonus Tasks (Optional)

I completed the bonus tasks using the final single-stage (v3) and multi-stage (v3.1) container images.

### Supply Chain Security
- Generate SBOM for each container
- Sign container images
- Deploy a local container registry
- Push signed images to your registry

**Generate SBOM for each container**

I used Docker Scout to generate Software Bills of Materials (SBOMs) in the SPDX 2.3 standard format.

| Metric | Single v3 | Multi v3.1 | Reduction |
|---|---:|---:|---:|
| Indexed packages | 311 | 147 | 52.7% |
| SPDX package entries | 439 | 192 | 56.3% |
| Docker Scout findings | 237 | 49 | 79.3% |

The SBOM provides visibility into software components, dependencies and versions, supporting vulnerability management and software supply chain security.

**Deploy a local container registry**

I deployed a local OCI registry using Distribution (registry:3), accessible through localhost:5001. Both final container images were tagged and pushed to the registry using Docker.

**Sign container images and verify signatures**

I used Cosign v3.1.6 to generate a signing key pair, sign both container images and verify their signatures. Both images were signed using their SHA256 digests rather than mutable image tags.

| Validation | Single v3 | Multi v3.1 |
|---|---|---|
| Pushed to registry | Pass | Pass |
| Signed by digest | Pass | Pass |
| Signature verification | Pass | Pass |

For this local lab, I used key-based signing without requiring public transparency log verification. The private key is stored outside the repository. Only the public key and verification results are shared.

**Supply Chain Security deliverables**

- [Single-stage SBOM](reports/after/single-sbom-v3.spdx.json)
- [Multi-stage SBOM](reports/after/multi-sbom-v3.1.spdx.json)
- [Single-stage signature verification](reports/after/single-signature-verification.json)
- [Multi-stage signature verification](reports/after/multi-signature-verification.json)
- [Cosign public key](reports/after/cosign.pub)

### Kubernetes Deployment
- Deploy a local Kubernetes cluster
- Deploy the application to Kubernetes
- Create Kubernetes manifests
- Validate cluster deployment

**Deploy a local Kubernetes cluster**

I used Kind to deploy a local Kubernetes v1.37.0 cluster within Docker Desktop. The local registry was connected to the Kind network, allowing Kubernetes to retrieve images directly from the registry.

**Create Kubernetes manifests and deploy the application**

I created two Deployments and two ClusterIP Services using declarative YAML manifests. Both deployments reference the previously signed and verified image digests. The multi-stage deployment also enforces non-root execution and disables privilege escalation. HTTP readiness probes were configured for both deployments.

**Validate cluster deployment**

I used kubectl to verify deployment status, pod readiness and services, followed by HTTP validation using curl through local port forwarding.

| Validation | Single v3 | Multi v3.1 |
|---|---|---|
| Deployment rollout | Successful | Successful |
| Pods ready | 1/1 | 1/1 |
| Pod status | Running | Running |
| Restarts | 0 | 0 |
| Local port | 8101 | 8102 |
| HTTP status | 200 OK | 200 OK |
| Application response | Pass | Pass |

Both applications returned the expected "Hello World!" response.

**Kubernetes deliverables**

- [Kubernetes manifests](kubernetes.yaml)
- [Kubernetes validation report](reports/after/kubernetes-validation.txt)

**Production considerations**

This lab demonstrates image signing, manual signature verification and deployment using immutable image digests.

In a production environment, I would also implement registry authentication, TLS, secure key management, automated signature verification and Kubernetes admission policies to enforce trusted images.





### Use of AI

As part of this challenge, I used AI tools (chatGPT & Claude), to support my research, explore different technical approaches, troubleshoot issues and assist with documentation.

I see AI as a valuable tool in modern Solutions Engineering, helping accelerate learning, problem-solving and technical validation. However, it does not replace the need to understand the underlying technologies, evaluate the results and make informed technical decisions.


---

## Presentation & Interview

Prepare a 30-45 minute technical presentation covering:

**Environment & Architecture (5-10 min)**
- Setup decisions and rationale
- Tool selection justification

**Deep Dive (10-15 min)**
- Dockerfile design choices
- Security findings and remediation approach
- Production challenges for traditional container builds
- Bonus tasks (if completed)

**Q&A (5-10 min)**
- Security best practices
- Supply chain considerations
- Operational challenges

Prepare to walk live through your setup, Dockerfiles, and results of your findings (results can be presented using a slide deck).

## Evaluation Criteria

Your presentation will be assessed on:
- Problem-solving approach and technical reasoning
- Security awareness and analysis depth
- Quality of work completed (over quantity)
- Code quality and documentation (where needed)
- Communication and presentation skills
- Ability to articulate challenges and tradeoffs

---



