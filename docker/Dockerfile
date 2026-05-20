FROM ubuntu:22.04

RUN apt-get update && \
apt-get install -y openssh-server sudo python3 && \
mkdir -p /var/run/sshd

RUN useradd -m ansible && \
echo "ansible:ansible" | chpasswd && \
echo "ansible ALL=(ALL) NOPASSWD:ALL" > /etc/sudoers.d/ansible && \
chmod 440 /etc/sudoers.d/ansible

RUN echo "PasswordAuthentication yes" >> /etc/ssh/sshd_config && \
echo "PermitRootLogin no" >> /etc/ssh/sshd_config

EXPOSE 22
CMD ["/usr/sbin/sshd", "-D"]
