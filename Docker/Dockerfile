# docker/Dockerfile
FROM ubuntu:22.04

ENV DEBIAN_FRONTEND=noninteractive \
    PYTHONDONTWRITEBYTECODE=1 \
    PIP_DISABLE_PIP_VERSION_CHECK=1 \
    PIP_NO_CACHE_DIR=1

# Mises à jour + install SSH, Python, outils utiles
RUN apt-get update && \
    apt-get install -y --no-install-recommends \
      openssh-server git curl ca-certificates \
      python3 python3-venv python3-pip \
      build-essential procps && \
    # Dossier runtime SSH
    mkdir -p /var/run/sshd && \
    # Config SSH (exercice uniquement — pas pour la prod)
    sed -i 's/#\?PasswordAuthentication .*/PasswordAuthentication yes/' /etc/ssh/sshd_config && \
    sed -i 's/#\?PermitRootLogin .*/PermitRootLogin yes/' /etc/ssh/sshd_config && \
    echo 'ClientAliveInterval 60' >> /etc/ssh/sshd_config && \
    echo 'root:root' | chpasswd && \
    # Alias "python" -> python3 et "pip" -> pip3 (pratique)
    update-alternatives --install /usr/bin/python python /usr/bin/python3 1 && \
    update-alternatives --install /usr/bin/pip pip /usr/bin/pip3 1 && \
    # Nettoyage
    apt-get clean && rm -rf /var/lib/apt/lists/*

# Ports: 22 (SSH) et 5000 (ton app Python via gunicorn)
EXPOSE 22 5000

# Démarrer sshd en avant-plan (logs sur stderr)
CMD ["/usr/sbin/sshd","-D","-e"]
