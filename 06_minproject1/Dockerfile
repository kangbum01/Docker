#교제 5장 - p55 miniproject
FROM quay.io/centos/centos:stream9

RUN yum -y -q install vsftpd && yum clean all

COPY vsftpd.conf.template /etc/vsftpd/vsftpd.conf

VOLUME /var/ftp/pub
COPY WelcomeToMyFTPServer.txt /var/ftp/pub

EXPOSE 21 20

ENTRYPOINT [ "/usr/sbin/vsftpd" ]

