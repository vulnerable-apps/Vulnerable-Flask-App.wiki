Welcome to the Vulnerable-Flask-App wiki!

```bash
docker build -t insecureapps/vulnerable-flask-app:latest .
docker push insecureapps/vulnerable-flask-app:latest
```

Then use this docker compose so you don't have to build it every time:

```yaml
services:
  vulnerable-flask:
    image: insecure-apps/vulnerable-flask-app:latest
    container_name: vulnerable-flask
    ports:
      - "5050:5050"
    restart: always
```