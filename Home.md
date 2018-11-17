Welcome to the go-quic wiki!

Cloudflare detailed the QUIC protocol here https://blog.cloudflare.com/the-road-to-quic/.

# Using Litespeed

We will use Litespeed as it supports QUIC by default.
QUIC is automatically enabling given a listener on port 443 is configured and a SSL certificate is provided.

Docker Hub is https://hub.docker.com/r/litespeedtech/openlitespeed/.

# Generate an SSL certificate

# Prepare the Litespeed configuration

# Run the docker image

Run the docker image:
```
docker run -i -t -p 8088:80 -p 7080:7080 -d litespeedtech/openlitespeed:latest
```

# Activate QUIC on Chromium

# Verify QUIC is operational
