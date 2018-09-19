# SSL

Java is not very smart so if you are behind a firewall you add the trusted certificate to the key-store manually:

    keytool -importcert -file Zscaler.crt -alias Zscaler -keystore $JAVA_HOME/lib/security/cacerts -storepass changeit
