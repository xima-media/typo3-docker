# This Dockerfile sets up an Alpine-based container with Ansible and necessary tools for deployments.
FROM alpine:latest

# Upgrade existing packages
RUN apk upgrade --no-cache \
    # Install packages
    && apk add --no-cache \
        # Additional tools
        bind-tools \
        git \
        curl \
        wget \
        gnupg \
        unzip \
        jq \
        yq \
        yamllint \
        gettext-envsubst \
        check-jsonschema \
        bash \
        shellcheck \
        openssh \
        rsync \
        cloud-init \
        # Ansible
        ansible ansible-lint sshpass py3-passlib py3-netaddr

CMD ["/bin/bash"]
