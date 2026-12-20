# The Self-hosted Service: samples

Every code sample of the documentation topics behind this skill, complete and in the order of the topic.

## Run the Winnovative PDF Next Self-hosted Service with Docker

Topic: https://www.winnovative-software.com/help/winnovative-pdf-next-dotnet/html/run-the-service-with-docker.htm

### Start the Container

```bash
docker run -d --name winnovative \
    -p 127.0.0.1:8460:8460 \
    -e WINNOVATIVE_LICENSE_KEY=your-license-key \
    winnovative/winnovative-next-service:21.4.1
```

```bash
curl http://127.0.0.1:8460/version
```

### Serve Other Machines

```bash
docker run --rm winnovative/winnovative-next-service:21.4.1 genkey

docker run -d --name winnovative \
    -p 8460:8460 \
    -e WINNOVATIVE_LICENSE_KEY=your-license-key \
    -e WINNOVATIVE_API_KEYS=your-api-key \
    winnovative/winnovative-next-service:21.4.1
```

### Use Docker Compose

```yaml
services:
  winnovative:
    image: winnovative/winnovative-next-service:21.4.1
    environment:
      WINNOVATIVE_LICENSE_KEY: your-license-key

  app:
    build: .
    depends_on:
      - winnovative
```

## Install the Winnovative PDF Next Self-hosted Service on Windows

Topic: https://www.winnovative-software.com/help/winnovative-pdf-next-dotnet/html/install-the-service-on-windows.htm

### Try the Service Without Installing It

```powershell
.\manage.ps1 run
```

### Install the Service to Start with the System

```powershell
.\manage.ps1 install -Mode server
```

### Install the Service for Your Account

```powershell
.\manage.ps1 install -Mode user
```

### Start, Stop and Check the Service

```powershell
.\manage.ps1 status
.\manage.ps1 stop
.\manage.ps1 start
.\manage.ps1 list
```

### Install a Newer Version

```powershell
.\manage.ps1 stop -All
.\manage.ps1 start -All
```

### Uninstall the Service

```powershell
.\manage.ps1 uninstall
.\manage.ps1 uninstall -Purge
```

### Several Services on One Machine

```powershell
.\manage.ps1 install -Mode server -Instance reports -Port 8461
.\manage.ps1 status -Instance reports
.\manage.ps1 stop -Instance reports
.\manage.ps1 uninstall -Instance reports
```

### When Windows Refuses the Script

```powershell
powershell -ExecutionPolicy Bypass -File .\manage.ps1 install -Mode server
```

## Install the Winnovative PDF Next Self-hosted Service on Linux

Topic: https://www.winnovative-software.com/help/winnovative-pdf-next-dotnet/html/install-the-service-on-linux.htm

### Try the Service Without Installing It

```bash
./manage.sh run
```

### Install the Service to Start with the System

```bash
sudo ./manage.sh install --mode=server
```

### Install the Service for Your Account

```bash
./manage.sh install --mode=user
```

### Start, Stop and Check the Service

```bash
./manage.sh status
./manage.sh stop
./manage.sh start
./manage.sh list
```

### Install a Newer Version

```bash
./manage.sh stop --all
./manage.sh start --all
```

### Uninstall the Service

```bash
./manage.sh uninstall
./manage.sh uninstall --purge
```

### Several Services on One Machine

```bash
sudo ./manage.sh install --mode=server --instance=reports --port=8461
./manage.sh status --instance=reports
sudo ./manage.sh stop --instance=reports
sudo ./manage.sh uninstall --instance=reports
```

## Install the Winnovative PDF Next Self-hosted Service on macOS

Topic: https://www.winnovative-software.com/help/winnovative-pdf-next-dotnet/html/install-the-service-on-macos.htm

### Try the Service Without Installing It

```bash
./manage.sh run
```

### Install the Service to Start with the System

```bash
sudo ./manage.sh install --mode=server
```

### Install the Service for Your Account

```bash
./manage.sh install --mode=user
```

### Start, Stop and Check the Service

```bash
./manage.sh status
./manage.sh stop
./manage.sh start
./manage.sh list
```

### Install a Newer Version

```bash
./manage.sh stop --all
./manage.sh start --all
```

### Uninstall the Service

```bash
./manage.sh uninstall
./manage.sh uninstall --purge
```

### Several Services on One Machine

```bash
sudo ./manage.sh install --mode=server --instance=reports --port=8461
./manage.sh status --instance=reports
sudo ./manage.sh stop --instance=reports
sudo ./manage.sh uninstall --instance=reports
```

## Settings of the Winnovative PDF Next Self-hosted Service

Topic: https://www.winnovative-software.com/help/winnovative-pdf-next-dotnet/html/service-settings.htm

### How a Setting Is Given

```bash
docker run -d -p 127.0.0.1:8460:8460 \
    -e WINNOVATIVE_LICENSE_KEY=your-license-key \
    -e WINNOVATIVE_CONVERSION__ALLOWLOCALHOSTACCESS=true \
    winnovative/winnovative-next-service:21.4.1
```

This sample suits a service that other machines call and that converts pages hosted on its own machine too. Without such a need, omit `Network:Host` and `Conversion:AllowLocalhostAccess`; a service listening beyond 127.0.0.1 should always have an API key.

```json
{
  "Network": { "Host": "0.0.0.0", "Port": 8460 },
  "Auth": { "ApiKeys": "your-api-key" },
  "Conversion": { "AllowLocalhostAccess": true }
}
```

### API Keys

```bash
docker run --rm winnovative/winnovative-next-service:21.4.1 genkey

# from the folder of an installed service
./winnovative-next-service genkey
```

### HTTP API

```bash
curl -X POST http://127.0.0.1:8460/convert/html \
  -H "Content-Type: application/json" \
  -d '{"html":"<h1>Hello World</h1>"}' \
  -o hello.pdf
```
