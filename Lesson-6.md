
***
# Configure OpenVPN Server and Client Config on Mikrotik
##  OpenVPN Server Configuration in MikroTik Router 
The first step is to configure the Server side of OpenVPN. This involves creating TLS Certs, enabling and configuring The server and then creating the OpenVPN users. This will be broken down into the following three steps.

### Creating TLS Certs for CA, Server and Client

### CA Cert
* Navigate to the systems menu on the left hand side, and select the "Certificates" menu.
* Select add new certificate (this may be a + sign in some versions)
* Create the CA cert this will be for your certificate authority.
 * Fill out the fields in general being sure to accurately fill in the information about country,State,Locality,Organization and unit. This information will need to match in all of your certs. The Name and common name will be what the certificate is saved as.
 * In the Key Usage tab ensure that only the CRL sign and key cert sign are selected.
 * Once those setting are completed select the sign button and emsure the the CA is selected in the Certificate drop down and the CA CRL host is set to the address of the Mikrotik routers public address.
 * Select the Start button to sign the cert with your CA
* You should now be able to see your CA Cert in the Certificate tab

### Server Cert
* To create the Server Certificate add a new cert form the same menu used for the CA cert.
* Name this cert Server and ensure all of the information matches the CA cert.
* In the Key Usage tab ensure that only the Digital signature, Key enciphement and the TLS server options are selected.
* Select the Sign button and ensure that Server is selected in the Certificate drop down, CA should be selected in the CA tab and no address should be in the CA CRL host menu.
* Select the start button to sign the server Cert.
* You should now be able to see your Server Cert in the Certificate tab

### Client Cert
* To create the Client Certificate add a new cert form the same menu used for the other certs.
* Name this cert Client and fill out the information to match the other certs.
* In the Key Usage tab ensure that only TLS client is selected.
* Select the Sign button and ensure that Client is selected in the Certificate drop down, CA should be selected in the CA tab and no address should be in the CA CRL host menu.
* Select the start button to sign the server Cert.
* You should now be able to see your Client Cert in the Certificate tab

### Exporting Certs

* To export the certs you need to open each cert and select export.
* The exported certs can now be found in the file section located on the left menu select. 
* From here you want to download the cert_export_CA.crt, cert_export_Client.crt and cert_export_Client.key

## Enabling and configuring OpenVPN

## Setting up OpenVPN Users

