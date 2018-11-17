Welcome to the go-quic wiki!

Cloudflare detailed the QUIC protocol here https://blog.cloudflare.com/the-road-to-quic/.

# Using Litespeed

We will use Litespeed as it supports QUIC by default.
QUIC is automatically enabling given a listener on port 443 is configured and a SSL certificate is provided.

Docker Hub is https://hub.docker.com/r/litespeedtech/openlitespeed/.

# Generate a self signed SSL certificate

According to https://stackoverflow.com/questions/10175812/how-to-create-a-self-signed-certificate-with-openssl:
```
openssl req -x509 -newkey rsa:4096 -keyout key.pem -out cert.pem -days 365 -nodes -subj '/CN=localhost'
```

# Prepare the Litespeed configuration

# Run the docker image

Run the docker image:
```
docker run -i -t -p 8088:80 -p 8443:443 -p 7080:7080 \
  -v $(pwd)/httpd_config.conf:/usr/local/lsws/conf/httpd_config.conf \
  -v $(pwd)/cert.pem:/usr/local/lsws/conf/ssl/cert.pem \
  -v $(pwd)/key.pem:/usr/local/lsws/conf/ssl/key.pem \
  -d litespeedtech/openlitespeed:latest
```


# Activate QUIC on Chromium

# Verify QUIC is operational
