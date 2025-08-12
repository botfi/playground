FROM ubuntu:22.04 AS base

ENV LANG=C.UTF-8 DEBIAN_FRONTEND=noninteractive
# Install asdf dependencies
RUN apt-get update -qq && apt-get install -y \
    git curl wget gawk gnupg dirmngr build-essential \
    libssl-dev zlib1g-dev libbz2-dev libreadline-dev libsqlite3-dev \
    llvm libncurses5-dev libncursesw5-dev \
    xz-utils tk-dev libffi-dev liblzma-dev \
    autoconf bison libyaml-dev libreadline6-dev libgdbm-dev \
    ffmpeg \
    vim \
    && rm -rf /var/lib/apt/lists/* \
    && curl -sS https://starship.rs/install.sh | sh -s -- --yes

# Install asdf
ENV HOME=/root
RUN git clone https://github.com/asdf-vm/asdf.git ${HOME}/.asdf --branch v0.14.1
ENV PATH="${HOME}/.asdf/bin:${HOME}/.asdf/shims:${PATH}" ASDF_DIR=${HOME}/.asdf

# Install plugins
RUN . ${HOME}/.asdf/asdf.sh && \
    asdf plugin-add ruby https://github.com/asdf-vm/asdf-ruby.git && \
    asdf plugin-add nodejs https://github.com/asdf-vm/asdf-nodejs.git && \
    asdf plugin-add python

# Install languages
RUN . ${HOME}/.asdf/asdf.sh && \
    asdf install ruby 3.3.8 && \
    asdf install nodejs 22.18.0 && \
    asdf install python 3.12.11

# Set global versions
RUN . ${HOME}/.asdf/asdf.sh && \
    asdf global ruby 3.3.8 && \
    asdf global nodejs 22.18.0 && \
    asdf global python 3.12.11

FROM base AS runner

RUN \
  echo "PS1='🐳  \[\033[1;36m\][\$(hostname)] \[\033[1;34m\]\W\[\033[0;35m\] \[\033[1;36m\]\[\033[0m\]'" >> ~/.bashrc; \
  echo "alias ls='ls --color=auto'" >> ~/.bashrc; \
  echo "alias grep='grep --color=auto'" >> ~/.bashrc; \
  echo 'eval "$(starship init bash)"' >> ~/.bashrc

WORKDIR /workspace
ENV EDITOR=vim
ENV STARSHIP_CONFIG /workspace/.devcontainer/starship.toml

CMD ["/bin/sh"]
