FROM debian:bullseye

RUN apt-get update && apt-get install -y \
    texlive-latex-base \
    texlive-latex-extra \
    texlive-lang-european \
    texlive-fonts-extra \
    texlive-xetex \
    texlive-bibtex-extra \
    biber \
    latexmk \
    python3 \
    python3-pygments \
    && rm -rf /var/lib/apt/lists/* \
    && ln -s /usr/bin/python3 /usr/bin/python

COPY fonts/ /usr/share/fonts/opentype

RUN fc-cache -f -v