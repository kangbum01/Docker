#### MAIL SERVER Dockerfile ####
FROM quay.io/centos/centos:stream9

RUN dnf -y install postfix s-nail rsyslog dovecot shadow-utils && dnf clean all
EXPOSE 25/tcp

COPY main.cf.template /etc/postfix/main.cf
COPY dovecot.conf.template /etc/dovecot/dovecot.conf
COPY 10-mail.conf.template /etc/dovecot/conf.d/10-mail.conf
COPY 10-ssl.conf.template /etc/dovecot/conf.d/10-ssl.conf

RUN /usr/sbin/postfix start-fg && rsyslogd -n &