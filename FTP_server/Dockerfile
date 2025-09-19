FROM quay.io/centos/centos:stream9

RUN dnf -y install vsftpd ftp && dnf clean all

EXPOSE 21/tcp

COPY vsftpd.conf.template /etc/vsftpd/vsftpd.conf

CMD ["/usr/sbin/vsftpd", "/etc/vsftpd/vsftpd.conf"]

