FROM mcr.microsoft.com/devcontainers/base:ubuntu-24.04

# Graphviz lays out the PlantUML diagrams that need `dot` (class, component, state...).
# The fonts are what PlantUML measures and draws the diagram text with.
RUN apt-get update \
    && apt-get install -y --no-install-recommends graphviz fontconfig fonts-dejavu \
    && rm -rf /var/lib/apt/lists/*
