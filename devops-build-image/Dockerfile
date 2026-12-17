FROM debian:latest

RUN apt-get update

# Install base utils
	RUN apt-get install -y python3 python3-pip socat curl gettext-base \
    nmap bwm-ng htop links2 screen apt-file strace git nano\
    mc hexedit lsof sudo socat nethogs iotop zip iftop sshfs wget tree\
    rsync mailutils dnsutils tmux curl netcat-openbsd net-tools stress \
	systemd gpg lsb-release jq iputils-ping ca-certificates ssh \
	iproute2 tcpdump traceroute mtr-tiny gdb vim yq

# Install compilers
    RUN apt-get install -y golang gcc cmake rustc openjdk-21-jdk maven npm nodejs 

# install docker (source: https://docs.docker.com/engine/install/debian/#install-using-the-repository)
    RUN install -m 0755 -d /etc/apt/keyrings
    RUN curl -fsSL https://download.docker.com/linux/debian/gpg -o /etc/apt/keyrings/docker.asc
    RUN chmod a+r /etc/apt/keyrings/docker.asc
    RUN echo \
"deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] https://download.docker.com/linux/debian \
$(. /etc/os-release && echo "$VERSION_CODENAME") stable" | \
tee /etc/apt/sources.list.d/docker.list > /dev/null
    RUN apt-get update
    RUN apt-get install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin

# Install helm
    RUN curl -fsSL https://packages.buildkite.com/helm-linux/helm-debian/gpgkey | gpg --dearmor | sudo tee /usr/share/keyrings/helm.gpg > /dev/null
    RUN echo "deb [signed-by=/usr/share/keyrings/helm.gpg] https://packages.buildkite.com/helm-linux/helm-debian/any/ any main" | sudo tee /etc/apt/sources.list.d/helm-stable-debian.list
	RUN apt-get update
	RUN apt-get install -y helm

# Install terraform
	RUN wget -O- https://apt.releases.hashicorp.com/gpg | \
		gpg --dearmor | \
		tee /usr/share/keyrings/hashicorp-archive-keyring.gpg > /dev/null
	RUN echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/hashicorp-archive-keyring.gpg] https://apt.releases.hashicorp.com $(lsb_release -cs) main" | tee /etc/apt/sources.list.d/hashicorp.list
	RUN cat /etc/apt/sources.list.d/hashicorp.list && apt-get update
	RUN apt-get install -y terraform

# Install ansible and galaxy community
	RUN apt-get install -y ansible sshpass
	RUN ansible-galaxy collection install community.general

# Install kubectl
	RUN cd /bin && curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl" && chmod 755 kubectl

# Install python packages
	RUN pip install --break-system-packages jinja2-cli jinja-cli
