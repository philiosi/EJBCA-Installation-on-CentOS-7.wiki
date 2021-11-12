(279) Centos 7 Wildfly 10 EJBCA 7.4 Installation Tutorial - YouTube


#Database
CREATE DATABASE ejbca CHARACTER SET utf8 COLLATE utf8_general_ci;
```
GRANT ALL PRIVILEGES ON ejbca.* TO 'ejbca'@'localhost' IDENTIFIED BY 'ejbca';
```

#Download wildfly-10.1.0.Final.zip

#add user/group
sudo groupadd -r wildfly
sudo useradd -r -g wildfly -d /opt/wildfly -s /sbin/nologin wildfly


#Unzip wildfly to "/opt/"
unzip /tmp/wildfly-10.1.0.Final.zip -d /opt/ 
ln -snf /opt/wildfly-10.1.0.Final /opt/wildfly

# sudo chown -R wildfly: /opt/wildfly-10.1.0.Final

sudo mkdir -p /etc/wildfly
sudo cp /opt/wildfly/docs/contrib/scripts/systemd/wildfly.conf /etc/wildfly
sudo cp /opt/wildfly/docs/contrib/scripts/systemd/launch.sh /opt/wildfly/bin
sudo sh -c 'chmod +x /opt/wildfly/bin/*.sh'
sudo cp /opt/wildfly/docs/contrib/scripts/systemd/wildfly.service /etc/systemd/system/

$ vi /opt/wildfly-10.1.0.Final/bin/standalone.conf
#JAVA_HOME="/usr/lib/jvm/java-1.8.0-openjdk-1.8.0.302.b08-0.el7_9.x86_64/"
#JBOSS_HOME="/opt/wildfly"

```
JAVA_OPTS="-Xms2048m -Xmx2048m -Djava.net.preferIPv4Stack=true"

```
---------------------------------------------------------------------------------------
[root@ca bin]# which javac
/bin/javac
[root@ca bin]# readlink -f /bin/javac
/usr/lib/jvm/java-1.8.0-openjdk-1.8.0.302.b08-0.el7_9.x86_64/bin/javac
-----------------------------------------------------------------------------------------

# service deamon
sudo systemctl daemon-reload
sudo systemctl enable wildfly
sudo systemctl start wildfly

# mariadb connector 
# sudo -u wildfly cp /tmp/mariadb-java-client-2.3.0.jar /opt/wildfly-10.1.0.Final/standalone/deployments/mariadb-java-client.jar
# ll /opt/wildfly-10.1.0.Final/standalone/deployments/mariadb-java-client.jar
-rw-r--r--. 1 wildfly wildfly 585828  9월  2 14:38 /opt/wildfly-10.1.0.Final/standalone/deployments/mariadb-java-client.jar

# Datasource 
[root@ca ~]# cd /opt/wildfly/bin
[root@ca bin]# ./jboss-cli.sh -c
[standalone@localhost:9990 /] data-source add --name=ejbcads --driver-name="mariadb-java-client.jar" --connection-url="jdbc:mysql://127.0.0.1:3306/ejbca" --jndi-name="java:/EjbcaDS" --use-ccm=true --driver-class="org.mariadb.jdbc.Driver" --user-name="ejbca" --password="ejbca" --validate-on-match=true --background-validation=false --prepared-statements-cache-size=50 --share-prepared-statements=true --min-pool-size=5 --max-pool-size=150 --pool-prefill=true --transaction-isolation=TRANSACTION_READ_COMMITTED --check-valid-connection-sql="select 1;"
[standalone@localhost:9990 /] :reload
{
    "outcome" => "success",
    "result" => undefined
}
[standalone@localhost:9990 /] quit
[root@ca bin]#


# wildfly add user
[root@ca bin]# ./add-user.sh                                                        
What type of user do you wish to add?                                                                                                                        
 a) Management User (mgmt-users.properties)                                                                                                                  
 b) Application User (application-users.properties)
(a): a

Enter the details of the new user to add.
Using realm 'ManagementRealm' as discovered from the existing property files.
Username : wildfly
Password recommendations are listed below. To modify these restrictions edit the add-user.properties configuration file.
 - The password should be different from the username
 - The password should not be one of the following restricted values {root, admin, administrator}
 - The password should contain at least 8 characters, 1 alphabetic character(s), 1 digit(s), 1 non-alphanumeric symbol(s)
Password : 4280@Wildfly!
Re-enter Password :
What groups do you want this user to belong to? (Please enter a comma separated list, or leave blank for none)[  ]:


# Remove existing TLS and HTTP configuration
/subsystem=undertow/server=default-server/http-listener=default:remove
{
    "outcome" => "success",
    "response-headers" => {
        "operation-requires-reload" => true,
        "process-state" => "reload-required"
    }
}
/subsystem=undertow/server=default-server/https-listener=https:remove
{
    "outcome" => "success",
    "response-headers" => {
        "operation-requires-reload" => true,
        "process-state" => "reload-required"
    }
}
/socket-binding-group=standard-sockets/socket-binding=http:remove
{
    "outcome" => "success",
    "response-headers" => {
        "operation-requires-reload" => true,
        "process-state" => "reload-required"
    }
}
/socket-binding-group=standard-sockets/socket-binding=https:remove
{
    "outcome" => "success",
    "response-headers" => {
        "operation-requires-reload" => true,
        "process-state" => "reload-required"
    }
}
:reload
{
    "outcome" => "success",
    "result" => undefined
}


# Configure wildfly remoting
/subsystem=remoting/http-connector=http-remoting-connector:remove
{"outcome" => "success"}
/subsystem=remoting/http-connector=http-remoting-connector:add(connector-ref="remoting",security-realm="ApplicationRealm")
{"outcome" => "success"}
/socket-binding-group=standard-sockets/socket-binding=remoting:add(port="4447")
{"outcome" => "success"}
/subsystem=undertow/server=default-server/http-listener=remoting:add(socket-binding=remoting)
{"outcome" => "success"}
:reload





# Configure TLS 
/interface=http:add(inet-address="0.0.0.0")
{"outcome" => "success"}
/interface=httpspub:add(inet-address="0.0.0.0")
{"outcome" => "success"}
/interface=httpspriv:add(inet-address="0.0.0.0")
{"outcome" => "success"}
/socket-binding-group=standard-sockets/socket-binding=http:add(port="8080",interface="http")
{"outcome" => "success"}
/subsystem=undertow/server=default-server/http-listener=http:add(socket-binding=http)
{"outcome" => "success"}
/subsystem=undertow/server=default-server/http-listener=http:write-attribute(name=redirect-socket, value="httpspriv")
{
    "outcome" => "success",
    "response-headers" => {
        "operation-requires-reload" => true,
        "process-state" => "reload-required"
    }
}
:reload
{
    "outcome" => "success",
    "result" => undefined
}

/core-service=management/security-realm=SSLRealm:add()
/core-service=management/security-realm=SSLRealm/server-identity=ssl:add(keystore-path="/opt/wildfly-10.1.0.Final/standalone/configuration/keystore/keystore.jks", keystore-password="tsPSbmj84pP7kZMthQnTGMU9atEH6wmpyZSmXMjC", alias="ca.gridcenter.or.kr")
/core-service=management/security-realm=SSLRealm/authentication=truststore:add(keystore-path="/opt/wildfly-10.1.0.Final/standalone/configuration/keystore/truststore.jks", keystore-password="UUn6r826gFzPyy3SHqPxZ6Ezpqsyzr35WZZXYDTR")
/socket-binding-group=standard-sockets/socket-binding=httpspriv:add(port="8443",interface="httpspriv")
/socket-binding-group=standard-sockets/socket-binding=httpspub:add(port="8442", interface="httpspub")

# email configuration
[remove resource]
- [root@ca bin] wildfly/bin/jboss-cli.sh -c
- [standalone@localhost:9990 /] /socket-binding-group=standard-sockets/remote-destination-outbound-socket-binding=ejbca-mail-smtp:remove
- [standalone@localhost:9990 /] /subsystem=mail/mail-session="java:/EjbcaMail":remove
- [standalone@localhost:9990 /] :reload
등을 삭제 후 reload

# Gmail test  (앱 비번 mmvjzdpjwaeekxht)
[Add resource on CLI, port 465]
/socket-binding-group=standard-sockets/remote-destination-outbound-socket-binding=ejbca-mail-smtp:add(port="465", host="smtp.gmail.com")
{"outcome" => "success"}
/subsystem=mail/mail-session="java:/EjbcaMail":add(jndi-name=java:/EjbcaMail, from=johanshna@gmail.com)
{"outcome" => "success"}
/subsystem=mail/mail-session="java:/EjbcaMail"/server=smtp:add(outbound-socket-binding-ref=ejbca-mail-smtp, ssl=true, username=johanshna, password="1835@Goo!")
{
    "outcome" => "success",
    "response-headers" => {
        "operation-requires-reload" => true,
        "process-state" => "reload-required"
    }
}
[standalone@localhost:9990 /] :reload
{
    "outcome" => "success",
    "result" => undefined
}




# ejbca configuration

sudo chown -R wildfly: /opt/ejbca_ce_7_4_3_2
sudo -u wildfly ant -q clean deployear
sudo -u wildfly ant -q runinstall

systemctl restart wildfly

/subsystem=undertow/server=default-server/https-listener=httpspriv:add(socket-binding=httpspriv,  security-realm="SSLRealm", verify-client=REQUIRED)
/subsystem=undertow/server=default-server/https-listener=httpspriv:write-attribute(name=max-parameters, value="2048")
/subsystem=undertow/server=default-server/https-listener=httpspub:add(socket-binding=httpspub, security-realm="SSLRealm")
/subsystem=undertow/server=default-server/https-listener=httpspub:write-attribute(name=max-parameters, value="2048")
:reload

sudo -u wildfly ant -q clean deployear
sudo -u wildfly ant -q clean runinstall


[root@ca ejbca]# sudo -u wildfly ant -q runinstall
     [echo] No custom changes to merge.
     [echo] To set httpsserver.hostname you need to configure conf/web.properties. See sample config file conf/web.properties.sample.
     [echo]
     [echo] Common Name (CN) of httpsserver dn is by default taken from the httpsserver.hostname.
     [echo]
     [echo] ------------------- CA Properties ----------------
     [echo] ca.name                : MgmtKISTICA
     [echo] ca.dn                  : CN=MgmtKISTICA,O=KISTI,C=KR
     [echo] ca.tokentype           : org.cesecore.keys.token.PKCS11CryptoToken
     [echo] ca.keytype             : RSA
     [echo] ca.keyspec             : 4096
     [echo] ca.signaturealgorithm  : SHA256WithRSA
     [echo] ca.validity            : 7300
     [echo] ca.policy              : 2.5.29.32.0
     [echo] ca.tokenproperties     : /opt/ejbca/conf/catoken.properties
     [echo] httpsserver.hostname   : ca.gridcenter.or.kr
     [echo] httpsserver.dn         : CN=ca.gridcenter.or.kr,O=KISTI,C=KR
     [echo] superadmin.cn          : KISTICAAdmin
     [echo] superadmin.dn          : CN=KISTICAAdmin
     [echo] superadmin.batch       : true
     [echo] appserver.home         : /opt/wildfly
     [echo]
     [echo] Initializing CA with 'MgmtKISTICA' 'CN=MgmtKISTICA,O=KISTI,C=KR' 'org.cesecore.keys.token.PKCS11CryptoToken' '<ca.tokenpassword hidden>' '4096' 'RSA' '7300' '2.5.29.32.0' 'SHA256WithRSA' --tokenprop "/opt/ejbca/conf/catoken.properties"  -superadmincn 'KISTICAAdmin'...

BUILD FAILED
/opt/ejbca_ce_7_4_3_2/build.xml:75: The following error occurred while executing this line:
/opt/ejbca_ce_7_4_3_2/bin/cli.xml:97: The following error occurred while executing this line:
/opt/ejbca_ce_7_4_3_2/bin/cli.xml:114: The following error occurred while executing this line:
/opt/ejbca_ce_7_4_3_2/bin/cli.xml:496: Java returned: 1

Total time: 1 second

/core-service=management/security-realm=SSLRealm:add()
/core-service=management/security-realm=SSLRealm/server-identity=ssl:add(keystore-path="/opt/wildfly/standalone/configuration/keystore/keystore.jks", keystore-password="tsPSbmj84pP7kZMthQnTGMU9atEH6wmpyZSmXMjC", alias="ca.gridcenter.or.kr")
/core-service=management/security-realm=SSLRealm/authentication=truststore:add(keystore-path="/opt/wildfly/standalone/configuration/keystore/truststore.jks", keystore-password="UUn6r826gFzPyy3SHqPxZ6Ezpqsyzr35WZZXYDTR")
/socket-binding-group=standard-sockets/socket-binding=httpspriv:add(port="8443",interface="httpspriv")
/socket-binding-group=standard-sockets/socket-binding=httpspub:add(port="8442", interface="httpspub")


/subsystem=undertow/server=default-server/https-listener=httpspriv:add(socket-binding=httpspriv, security-realm="SSLRealm", verify-client=REQUIRED)
/subsystem=undertow/server=default-server/https-listener=httpspriv:write-attribute(name=max-parameters, value="2048")
/subsystem=undertow/server=default-server/https-listener=httpspub:add(socket-binding=httpspub, security-realm="SSLRealm")
/subsystem=undertow/server=default-server/https-listener=httpspub:write-attribute(name=max-parameters, value="2048")
:reload


- variables
	- keystore_password=tsPSbmj84pP7kZMthQnTGMU9atEH6wmpyZSmXMjC
	- truststore_pass=UUn6r826gFzPyy3SHqPxZ6Ezpqsyzr35WZZXYDTR455a901193dc231fc
	- web_hostname=ca.gridecenter.or.kr
- Add interfaces, using 0.0.0.0 to make it available for the world:
	- /interface=http:add(inet-address="0.0.0.0")
	- /interface=httpspub:add(inet-address="0.0.0.0")
	- /interface=httpspriv:add(inet-address="0.0.0.0")
	- /socket-binding-group=standard-sockets/socket-binding=http:add(port="8080",interface="http")
	- /subsystem=undertow/server=default-server/http-listener=http:add(socket-binding=http)
	- /subsystem=undertow/server=default-server/http-listener=http:write-attribute(name=redirect-socket, value="httpspriv")
	- :reload
- Wait for reload to complete by checking the server log or the result of ":read-attribute(name=server-state)" before continuing.
- Configure identities and socket bindings:
	- /core-service=management/security-realm=SSLRealm:add()
	- /core-service=management/security-realm=SSLRealm/server-identity=ssl:add(keystore-path="/home/kistica/EJBCA/wildfly/standalone/configuration/keystore/keystore.jks", keystore-password="tsPSbmj84pP7kZMthQnTGMU9atEH6wmpyZSmXMjC", alias="ca.gridcenter.or.kr")
	- /core-service=management/security-realm=SSLRealm/authentication=truststore:add(keystore-path="/home/kistica/EJBCA/wildfly/standalone/configuration/keystore/truststore.jks", keystore-password="UUn6r826gFzPyy3SHqPxZ6Ezpqsyzr35WZZXYDTR455a901193dc231fc")
	- /socket-binding-group=standard-sockets/socket-binding=httpspriv:add(port="8443",interface="httpspriv")
	- /socket-binding-group=standard-sockets/socket-binding=httpspub:add(port="8442", interface="httpspub")
- Restart the application server completely. Wait for it to finish start up by checking the server log or the result of ":read-attribute(name=server-state)" before continuing.
	- /subsystem=undertow/server=default-server/https-listener=httpspriv:add(socket-binding=httpspriv, security-realm="SSLRealm", verify-client=REQUIRED)
	- /subsystem=undertow/server=default-server/https-listener=httpspriv:write-attribute(name=max-parameters, value="2048")
	- /subsystem=undertow/server=default-server/https-listener=httpspub:add(socket-binding=httpspub, security-realm="SSLRealm")
	- /subsystem=undertow/server=default-server/https-listener=httpspub:write-attribute(name=max-parameters, value="2048")
	- :reload
- Finalize the Wildfly configuration with the following important items:
	- /system-property=org.apache.tomcat.util.buf.UDecoder.ALLOW_ENCODED_SLASH:add(value=true)
	- /system-property=org.apache.catalina.connector.CoyoteAdapter.ALLOW_BACKSLASH:add(value=true)
	- /system-property=org.apache.catalina.connector.URI_ENCODING:add(value="UTF-8")
	- /system-property=org.apache.catalina.connector.USE_BODY_ENCODING_FOR_QUERY_STRING:add(value=true)
	- /subsystem=webservices:write-attribute(name=wsdl-host, value=jbossws.undefined.host)
	- /subsystem=webservices:write-attribute(name=modify-wsdl-address, value=true)
	- :reload


EJBCA

