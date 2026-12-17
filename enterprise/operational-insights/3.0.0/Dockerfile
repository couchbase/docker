FROM ubuntu:24.04

LABEL maintainer="docker@couchbase.com"

ARG PKG_COMMAND="apt-get"
ARG UPDATE_COMMAND="apt-get update -y -q"
ARG CLEANUP_COMMAND="rm -rf /var/lib/apt/lists/* /tmp/* /var/tmp/*"

# Install dependencies:
#  runit: for container process management
#  wget: for downloading .deb
#  tzdata: timezone info used by some N1QL functions
# Additional dependencies for system commands used by cbcollect_info:
#  lsof: lsof
#  lshw: lshw
#  sysstat: iostat, sar, mpstat
#  net-tools: ifconfig, arp, netstat
#  numactl: numactl
RUN set -x \
    && ${UPDATE_COMMAND} \
    && ${PKG_COMMAND} install -y -q wget tzdata tzdata-legacy \
      lsof lshw sysstat net-tools numactl bzip2 \
    && ${CLEANUP_COMMAND}

# Add runit
RUN set -x \
    && apt-get update \
    && apt-get install -y gcc git make \
    && cd /usr/src \
    && git clone https://github.com/couchbasedeps/runit \
    && cd runit \
    && git checkout edb631449d89d5b452a5992c6ffaa1e384fea697 \
    && ./package/compile \
    && cp ./command/* /sbin/ \
    && apt-get purge -y --autoremove gcc git make \
    && apt-get clean \
    && rm -rf /var/lib/apt/lists/* /usr/src/runit

ARG CB_RELEASE_URL=https://packages.couchbase.com/releases/operational-insights/3.0.0
ARG CB_PACKAGE=operational-insights_3.0.0-linux_@@ARCH@@.deb
ENV PATH=$PATH:/opt/couchbase/bin:/opt/couchbase/bin/tools:/opt/couchbase/bin/install

# Create Couchbase user with UID 1000 (necessary to match default
# boot2docker UID)
RUN set -x \
    && if getent group 1000 >/dev/null; then \
          existing_group=$(getent group 1000 | cut -d: -f1); \
          groupmod --new-name couchbase "${existing_group}"; \
       else \
          groupadd -g 1000 couchbase; \
       fi \
    && if getent passwd 1000 >/dev/null; then \
          existing_user=$(getent passwd 1000 | cut -d: -f1); \
          usermod --login couchbase -d /home/couchbase -m -g couchbase -s /bin/sh "${existing_user}"; \
       else \
          useradd couchbase -u 1000 -g couchbase -M -s /bin/sh; \
       fi

# Install operational-insights
RUN \
    set -x \
    && ${UPDATE_COMMAND} \
    && export INSTALL_DONT_START_SERVER=1 \
    && dpkgArch="$(dpkg --print-architecture)" \
    && CB_PACKAGE=$(echo ${CB_PACKAGE} | sed -e "s/@@ARCH@@/${dpkgArch}/") \
    && wget -N --no-verbose $CB_RELEASE_URL/$CB_PACKAGE \
    && ${PKG_COMMAND} install -y ./$CB_PACKAGE \
    && rm -f ./$CB_PACKAGE \
    && ${CLEANUP_COMMAND} \
    && rm -rf /tmp/* /var/tmp/*

# Update VARIANT.txt to indicate we're running in our Docker image
RUN sed -i -e '1 s/$/\/docker/' /opt/couchbase/VARIANT.txt

# Add runit service script for operational-insights
COPY scripts/run /etc/service/operational-insights/run
RUN set -x \
    && mkdir -p /etc/service/operational-insights/supervise \
    && chown -R couchbase:couchbase \
                /etc/service \
                /etc/service/operational-insights/supervise

# Add dummy script for commands invoked by cbcollect_info that
# make no sense in a Docker container
COPY scripts/dummy.sh /usr/local/bin/
RUN set -x \
    && ln -s dummy.sh /usr/local/bin/iptables-save \
    && ln -s dummy.sh /usr/local/bin/lvdisplay \
    && ln -s dummy.sh /usr/local/bin/vgdisplay \
    && ln -s dummy.sh /usr/local/bin/pvdisplay

# Point the bundled Python certifi at the system CA bundle, as Debian does
# (python-pip debian/patches/certifi-debian-ca-certificates.patch)
RUN set -ex \
    && CA_CERTS=/etc/ssl/certs/ca-certificates.crt \
    && [ -s "${CA_CERTS}" ] \
    && cd /opt/couchbase/lib/python/interp/lib/python3.*/site-packages/certifi \
    && rm cacert.pem \
    && printf '%s\n' \
           '' \
           "SYS_CA_CERTS_PATH = '${CA_CERTS}'" \
           '' \
           'def where() -> str:' \
           '    return SYS_CA_CERTS_PATH' \
           '' \
           'def contents() -> str:' \
           '    with open(where(), encoding="ascii") as data:' \
           '        return data.read()' \
           >> core.py \
    && [ -z "$(find /opt/couchbase/lib/python/interp -type f -name cacert.pem)" ]

# Add bootstrap script
COPY scripts/entrypoint.sh /
ENTRYPOINT ["/entrypoint.sh"]
CMD ["operational-insights"]

# 8091: Cluster administration REST/HTTP traffic, including Web Console
# 8095: Operational Insights service REST/HTTP traffic
# 9123: Operational Insights prometheus
# 11207: Data Service (SSL)
# 11210: Data Service
# 11280: Data Service prometheus
# 18091: Cluster administration REST/HTTP traffic, including Web Console (SSL)
# 18095: Operational Insights service REST/HTTP traffic (SSL)
EXPOSE 8091 \
       8095 \
       9123 \
       11207 \
       11210 \
       11280 \
       18091 \
       18095

VOLUME /opt/couchbase/var
