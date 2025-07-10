Introduction

Quick installation guide for this blackboard authentication module.

NOTE This authentication module DOES NOT create accounts! Accounts must exist in the BB database or login will not succeed!

Details

1. Copy BlackboardCasFallback.jar to $LEARN_HOME/systemlib and chown to bbuser:root
1. Copy [cas-client-core-3.1.10.jar](http://downloads.jasig.org/cas-clients/cas-client-3.1.10-release.zip) to $LEARN_HOME/systemlib and chown to bbuser:root
1. Copy BlackboardCasFallback.classpath to $LEARN_HOME/config/tomcat/classpath/ and and chown to bbuser:root
1. Add and update configuration in authentication.properties AND authentication.properties.template so the config survives PushConfigUpdates.sh
1. Edit $LEARN_HOME/config/bb-config.properties, set bbconfig.auth.type=BlackboardCasFallback
1. Edit $LEARN_HOME/system/build/bin/launch-tool.sh and $LEARN_HOME/system/build/bin/launch-app.sh add the following lines after all the other THIRD_PARTY_CP vars THIRD_PARTY_CP=$THIRD_PARTY_CP:BlackboardCasFallback.jar THIRD_PARTY_CP=$THIRD_PARTY_CP:cas-client-core-3.1.10.jar
1. Modify apps/collab-server/config/wrapper.conf AND apps/collab-server/config/wrapper.conf.bb. Add the following: wrapper.java.classpath.38=/usr/local/blackboard/systemlib/BlackboardCasFallback.jar wrapper.java.classpath.39=/usr/local/blackboard/systemlib/cas-client-core-3.1.10.jar
1. Modify $LEARN_HOME/apps/content-exchange/bin/content-exchange.sh AND $LEARN_HOME/apps/content-exchange/bin/content-exchange.sh.bb. Add CP=$CP:$BBLIB/cas-client-core-3.1.10.jar CP=$CP:$BBLIB/BlackboardCasFallback.jar
1. Modify $LEARN_HOME/apps/snapshot/config/env.sh AND $LEARN_HOME/apps/snapshot/config/env.sh.bb. Add CP=$CP:$BBLIB/BlackboardCasFallback.jar CP=$CP:$BBLIB/cas-client-core-3.1.10.jar
1. Run $LEARN_HOME/tools/admin/PushConfigUpdates.sh
1. Check to see if CAS is working. Goto http://yourbbinstall/?casRedirect=true
1. Check to see if you can login using a LDAP account
1. Check to see if you can login using a Local account
1. After you test everything, update your LoginPage to send users to CAS.