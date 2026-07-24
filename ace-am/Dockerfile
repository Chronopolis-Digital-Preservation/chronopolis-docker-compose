FROM tomcat:9.0-jdk8
#FROM tomcat:8.5.51-jdk8

ENV ACE_V=1.15.0
ENV ACE_AUDIT_TAR=ace-am-1.15.0-RELEASE MYSQL_JCONNECT_V=5.1.48 MYSQL_JCONNECT=mysql-connector-java-5.1.48

COPY ace-dist-1.15.0-RELEASE-bin.tar.gz /opt/

RUN \
    cd /opt && \
    curl -kL https://dev.mysql.com/get/Downloads/Connector-J/mysql-connector-java-$MYSQL_JCONNECT_V.tar.gz | tar xz && \
    cp $MYSQL_JCONNECT/$MYSQL_JCONNECT-bin.jar $CATALINA_HOME/lib && \
    tar xzf ace-dist-1.15.0-RELEASE-bin.tar.gz && \
    mkdir -p $CATALINA_HOME/conf/Catalina/localhost && \
    mkdir -p /opt/ace-am && \
    mkdir /opt/initdb.d && \
    cp $ACE_AUDIT_TAR/ace-am.sql /opt/initdb.d && \
    sed -i -e "s|MyISAM|InnoDB|g" /opt/initdb.d/ace-am.sql

COPY docker/* /opt/ace-am/

VOLUME ["/opt/initdb.d"]

CMD [ -d "$CATALINA_HOME/webapps/ace-am" ] && catalina.sh run || ( /opt/ace-am/setup.sh && catalina.sh run)
