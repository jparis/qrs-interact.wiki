_NOTE: Copying the client certificates can cause a security concern, depending where they end up, so obviously proceed at your own risk._

If you want to use qrs-interact against a Qlik Repository Service running on another machine, you will first need to get the client certificates from that server. You can do that by navigating to:
`C:\ProgramData\Qlik\Sense\Repository\Exported Certificates\.Local Certificates\`

and copy both `client.pem` and `client_key.pem`.

