# RESPONSE: Chainguard Solutions Engineer Technical Challenge

In this technical challenge I will be ...

## Environment Setup

### 1. Clone the Repository

### 2. Spin up a Linux VM

I choose to run Docker Desktop on/in my macbook   

### 3. Install Container Engine

I install golang:1-bookworm as the app is written in Go and has the following Debian 12 plus Go SDK, compiler, necessary build tools, system libraries and other tools for managing Go dependencies

## Container Security Fundamentals

Working with the Go application located in the `/go` directory of this repository. 

### Requirements

**1. Containerization**
- Create a single-stage Dockerfile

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
Hello World!%                                                                                                                      ~/chainguard-technical-challenge/chainguard-technical-challenge 16:49 % curl localhost:8082
Hello World!%                                                                                                                      ~/chainguard-technical-challenge/chainguard-technical-challenge 16:49 % curl localhost:8083
Hello World!%
```

```
docker images hello-server
IMAGE                        ID             DISK USAGE   CONTENT SIZE   EXTRA
hello-server:chainguard-v1   cfdea92e84e7       18.8MB         6.53MB
hello-server:multi-v1        88781fab8367        154MB         34.6MB
hello-server:single-v1       9dcdc95aa64c       1.63GB          375MB
```

**2. Security Analysis**
- Scan both containers with a CVE scanner
- Document all vulnerabilities found
- Compare results between both approaches

**3. Remediation**
- Patch the Go application (and its dependencies)
- Update or optimize base images as needed
- Rescan and document improvements

**4. Deployment**
- Run as a standalone container
- Validate deployment is functional

### Deliverables
- All Dockerfiles
- Vulnerability scan reports (before/after)
- Documentation of findings and methodology

---

## Bonus Tasks (Optional)

If time permits, explore these advanced topics:

**Supply Chain Security**
- Generate SBOM for each container
- Sign container images
- Deploy a local container registry
- Push signed images to your registry

**Kubernetes Deployment**
- Deploy a local Kubernetes cluster
- Deploy the application to Kubernetes
- Create Kubernetes manifests
- Validate cluster deployment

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
