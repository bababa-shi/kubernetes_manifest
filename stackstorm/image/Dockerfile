# Custom st2actionrunner image for this cluster.
# Base version must match the deployed StackStorm version.
# Includes tools required by postStart/hooks and my-workflows actions:
# - git/curl/ca-certificates/jq: pack checkout + API checks
# - kubectl: workflows exec into ansible svc (see ../stackstorm_workflow)
FROM stackstorm/st2actionrunner:3.8.1

ARG KUBECTL_VERSION=v1.33.4
ARG TARGETARCH=amd64

USER root
RUN apt-get update \
 && apt-get install -y --no-install-recommends \
      ca-certificates \
      curl \
      git \
      jq \
 && curl -fsSL -o /usr/local/bin/kubectl \
      "https://dl.k8s.io/release/${KUBECTL_VERSION}/bin/linux/${TARGETARCH}/kubectl" \
 && chmod +x /usr/local/bin/kubectl \
 && rm -rf /var/lib/apt/lists/*

# Keep the base image's default user/entrypoint/cmd.
