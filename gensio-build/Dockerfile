ARG arch="amd64"

FROM ${arch}/debian:bookworm-slim

ARG gosrc

# Install curl and bash required for nvm
RUN apt-get update && apt-get install -y curl wget bash gcc g++ git swig python3-dev libssl-dev pkg-config \
    libavahi-client-dev avahi-daemon libtool autoconf automake make \
    libsctp-dev libpam-dev libwrap0-dev libglib2.0-dev tcl-dev \
    libasound2-dev libudev-dev libsoapysdr-dev

RUN groupadd node && useradd -m -g node -s /bin/bash -m node

USER node

# Install go
WORKDIR /home/node
ENV PATH=/home/node/go/bin:/bin:/usr/bin
RUN wget -O - -q ${gosrc} | tar xzf -
RUN echo 'export PATH="$HOME/go/bin:/bin:/usr/bin"' >> ~/.bash_profile
RUN git clone https://github.com/cminyard/wl2k-go.git && cd wl2k-go && git checkout gensio-work
RUN git clone https://github.com/cminyard/pat.git
WORKDIR /home/node/pat
RUN bash make.bash libax25
RUN bash make.bash gensio
RUN bash make.bash

# Set entrypoint to login shell which sources ~/.bash_profile
ENTRYPOINT ["/bin/bash", "--login"]
