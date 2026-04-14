FROM fedora:latest

# Create dummy xdg-open to prevent programs that would like to open applications from crashing
RUN printf '#!/bin/sh\nexit 0\n' > /usr/local/bin/xdg-open && chmod +x /usr/local/bin/xdg-open

# Install system dependencies
RUN dnf upgrade -y
RUN dnf install -y \
    ca-certificates \
    curl \
    gcc \
    git \
    libatomic \
    openssl-devel

# Install GitHub CLI
RUN dnf install -y dnf5-plugins
RUN dnf config-manager addrepo --from-repofile=https://cli.github.com/packages/rpm/gh-cli.repo
RUN dnf install -y gh --repo gh-cli

# Install project dependencies
RUN dnf install -y \
    liberation-fonts \
    make \
    perl \
    pkgconf-pkg-config

# Install Rust
RUN curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh -s -- -y --default-toolchain stable
ENV CARGO_HOME="/root/.cargo"
ENV CARGO_TARGET="/workspace/target"
ENV PATH="$CARGO_HOME/bin:$PATH"

# Install Typst
RUN cargo install typst-cli --locked
RUN cargo install hayagriva --features cli
