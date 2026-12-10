# Use the same base image you were using in devcontainer.json
FROM mcr.microsoft.com/devcontainers/jekyll:latest

# WORKAROUND: Fix the expired Yarn GPG key
# We simply remove the yarn repository list because it causes apt-get update to fail.
# If you explicitly need Yarn, you can re-install it later or update the key, 
# but usually removing this stale entry allows the build to proceed.
RUN rm -f /etc/apt/sources.list.d/yarn.list

# LaTeX toolchain for the CV in _cv/ (moderncv, fontawesome5, biblatex + biber, latexmk)
RUN apt-get update && export DEBIAN_FRONTEND=noninteractive \
    && apt-get install -y --no-install-recommends \
        latexmk \
        biber \
        texlive-latex-base \
        texlive-latex-recommended \
        texlive-latex-extra \
        texlive-fonts-recommended \
        texlive-fonts-extra \
        texlive-bibtex-extra \
    && apt-get clean && rm -rf /var/lib/apt/lists/*