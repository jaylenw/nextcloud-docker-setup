# My Nextcloud Docker Setup

**Goal**: Support a Docker Compose environment for running Nextcloud with MariaDB, Redis, an OWASP ModSecurity Core Rule Set (CRS) web application firewall, and optional NFS storage for Nextcloud's `data` directory.

This project was inpired and references [Nextcloud Docker](https://github.com/nextcloud/docker).
The WAF setup uses the official [OWASP CRS Docker image](https://github.com/coreruleset/modsecurity-crs-docker), which combines NGINX, ModSecurity, and the OWASP Core Rule Set.

## System Requirements

**Docker Engine**: ^20.10.18

**Docker Compose**: ^2.10.2

You will also need an NFS server configured to support two environments, one for development testing and another for production use if you choose to use an NFS as
your  data storage for Nextcloud.

## Getting Started

1.) Make sure you have [Docker Engine](https://www.docker.com/) and [Docker Compose](https://docs.docker.com/compose/) installed.

2.) Clone this repository.

3.) Copy both the `.db-env.example` and `.nextcloud-env.example` files to have `.db-env` and `.nextcloud-env` files in your directory. Proceed to set the appropriate values in each of the files.

4.) Copy both the `docker-compose.nfs.dev.yml.example` and `docker-compose.nfs.prod.yml.example` files to have `docker-compose.nfs.dev.yml` and `docker-compose.nfs.prod.yml` files in your directory.

### Local Testing

To get started with this, it is best that you are able to get Nextcloud running locally first before deploying it to your deployment environment (ex. your server).
We will first get Nextcloud working without NFS to make sure all is well.

1.) Run `docker compose pull`.

2.) Run `docker compose up` and after all of the services initialize, open your browser to `http://localhost:8080/` and proceed to install Nextcloud. Port 8080 is served by the WAF, which proxies accepted requests to the private Nextcloud service.

3.) After Nextcloud is installed you can stop the services with Ctrl+C. Uncomment `NEXTCLOUD_INIT_HTACCESS` to enable the updating of the `.htacess` file(s).

4.) Restart the services with `docker compose up` and login with the admin user you created during installation.

Congrats, we've successfully got Nextcloud running with Docker Compose.

### Web Application Firewall

Traffic follows this path:

```text
client -> host NGINX/TLS -> OWASP CRS WAF on port 8080 -> Nextcloud
```

The WAF runs CRS in blocking mode at paranoia level 1. It explicitly allows the WebDAV and CalDAV methods Nextcloud needs, and its request-body limit matches the `512M` upload limit in `.nextcloud-env.example`. Nextcloud is no longer published directly on the host; only the WAF owns host port 8080.

The mounted `nginx/proxy_backend.conf.template` preserves the complete incoming `Host` header. This retains `:8080` in local Nextcloud redirects while continuing to pass the normal public hostname in production.

ModSecurity and CRS provide generic detection and blocking for many common web attack classes, including risks represented in the OWASP Top 10. They are defense in depth rather than a guarantee against every OWASP Top 10 risk, and they do not replace Nextcloud updates, secure configuration, TLS, authentication controls, or backups.

Monitor blocked requests and false positives after deployment:

```sh
docker compose logs -f waf
```

The `crs-plugins` directory contains the official [Nextcloud rule-exclusions plugin](https://github.com/coreruleset/nextcloud-rule-exclusions-plugin), pinned at version 1.6.0. Among its Nextcloud-specific rules, it permits DAV clients to send XML bodies labeled as `text/plain` and selects ModSecurity's XML body processor for those requests.

The mounted `REQUEST-900-EXCLUSION-RULES-BEFORE-CRS.conf` contains a narrow installer exception: for a `POST` to the root installer endpoint, only the `directory` argument is excluded from CRS rule `930120`. Other arguments, request paths, methods, and local-file-inclusion rules remain active.

Nextcloud exercises a large HTTP/WebDAV surface, and unsupported third-party apps may still need application-specific exclusions. Prefer narrow rule exclusions based on audit-log evidence. The WAF trusts Docker's default `172.16.0.0/12` bridge range when reading the host NGINX `X-Forwarded-For` header; change `SET_REAL_IP_FROM` if your Docker networks use another range. Also ensure `TRUSTED_PROXIES` and `OVERWRITEPROTOCOL=https` are configured appropriately in `.nextcloud-env` so Nextcloud trusts the added WAF proxy hop and generates HTTPS URLs correctly.

### Local Testing with a Dev NFS

**Caution:** When modifying the Docker volumes settings with Docker Compose, you may have to run `docker compose down -v` for the new
settings to take place. This will delete EVERYTHING in your volumes if you have something in there (ie. database, Nextcloud data). Please be
careful running the command, make sure you know what you are doing, and take backups!

1.) Make the necessary changes to the `docker-compose.nfs.dev.yml` file for `device` and `o` under `driver_opts`.

2.) Run `docker compose -f docker-compose.yml -f docker-compose.nfs.dev.yml up`.

3.) Refer to the applicable information in the section above.

### Running in production with a Prod NFS

1.) Run `docker compose -f docker-compose.yml -f docker-compose.nfs.prod.yml up` after making applicable changes to the `docker-compose.nfs.prod.yml` file.

2.) Configure the host NGINX to forward traffic to port 8080, where the WAF accepts and filters requests before proxying them to Nextcloud. If the existing host NGINX already targets this Compose project's port 8080, its upstream address and port do not need to change.

Below is an example of a reverse-proxy configuration to get you started using [NGNIX](https://www.nginx.com/).
*PLEASE CONFIGURE YOUR DEPLOYMENT WITH SSL. You can do so with [Certbot](https://certbot.eff.org/). It will take the configuration below
and modify it to support https.*

```
# configuration for nextcloud production environment
upstream nextcloud-prod-backend {
    # OWASP CRS WAF; it forwards accepted requests to the Nextcloud container
    server <localhost or whatever IP>:8080;
    keepalive 64;
}

server {
    # the virtual host name of this
    listen 80;
    server_name <your-domain-or-subdomain>;

    location / {
        proxy_pass http://nextcloud-prod-backend;
        proxy_set_header X-Forwarded-Host $host;
        proxy_set_header X-Forwarded-Server $host;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header Host $host;
        # set max upload size, should be the same size as PHP_UPLOAD_LIMIT
        client_max_body_size 512M;
        # HSTS policy, tell the browser that this domain must only be accessed using HTTPS, expire every 180 days
        add_header Strict-Transport-Security "max-age=15552000";
    }

    location /.well-known/carddav {
        return 301 $scheme://$host/remote.php/dav;
    }

    location /.well-known/caldav {
        return 301 $scheme://$host/remote.php/dav;
    }

}
```
3.) Access your application in the browser and check that all is well.

4.) Once you have confirmed that all is well, you can Ctrl-C Docker Compose and restart it with `docker compose -f docker-compose.yml -f docker-compose.nfs.prod.yml up -d` to have Nextcloud running the background on start on server boot up for example.

###  Running Nextcloud OCC Commands

Maker sure you have everything running with `docker compose up -d` and then run `docker compose exec --user www-data nextcloud php occ <occ-command>`.

----------------------------------------------------------------------------------------------------------
Made with ♥ in Los Angeles CA.