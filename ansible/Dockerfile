# This Dockerfile sets up an Alpine-based container with Ansible and necessary tools for deployments.
FROM alpine:latest

RUN apk update \
    # Upgrade existing packages
    && apk upgrade --no-cache \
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

# Install the Ansible collections the apk package lacks (from GitHub, not Ansible Galaxy)
COPY ./requirements.yml /tmp/requirements.yml
RUN ansible-galaxy install -v -r /tmp/requirements.yml \
    && rm /tmp/requirements.yml

CMD ["/bin/bash"]
