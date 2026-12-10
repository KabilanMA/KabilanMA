# Use the same base image you were using in devcontainer.json
FROM mcr.microsoft.com/devcontainers/jekyll:latest

# WORKAROUND: Fix the expired Yarn GPG key
# We simply remove the yarn repository list because it causes apt-get update to fail.
# If you explicitly need Yarn, you can re-install it later or update the key, 
# but usually removing this stale entry allows the build to proceed.
RUN rm -f /etc/apt/sources.list.d/yarn.list

# LaTeX toolchain for the CV in _cv/.
# Installed from upstream TeX Live (not Debian's older texlive packages) so it matches the
# TeX Live release that .github/workflows/cv.yml builds with. Bump both together.
ARG TL_YEAR=2026
ARG TL_REPO=https://ctan.math.illinois.edu/systems/texlive/tlnet
RUN set -eux; \
    tmp="$(mktemp -d)"; cd "$tmp"; \
    printf '%s\n' \
        "selected_scheme scheme-basic" \
        "TEXDIR /usr/local/texlive/${TL_YEAR}" \
        "TEXMFLOCAL /usr/local/texlive/texmf-local" \
        "TEXMFSYSCONFIG /usr/local/texlive/${TL_YEAR}/texmf-config" \
        "TEXMFSYSVAR /usr/local/texlive/${TL_YEAR}/texmf-var" \
        "instopt_adjustpath 1" \
        "instopt_letter 0" \
        "tlpdbopt_install_docfiles 0" \
        "tlpdbopt_install_srcfiles 0" \
        "tlpdbopt_autobackup 0" > texlive.profile; \
    curl -fsSL "${TL_REPO}/install-tl-unx.tar.gz" | tar -xz --strip-components=1; \
    perl ./install-tl --profile=texlive.profile --repository="${TL_REPO}"; \
    tlmgr --repository "${TL_REPO}" install \
        collection-latexrecommended collection-latexextra collection-fontsrecommended \
        collection-bibtexextra biber latexmk fontawesome5 fontawesome6 academicons; \
    tlmgr path add; \
    cd /; rm -rf "$tmp"; \
    latexmk -v | head -1; pdflatex -version | head -1