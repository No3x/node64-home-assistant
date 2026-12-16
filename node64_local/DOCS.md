# Node64

Dieses Add-on startet Node64 mit PROXY64, DNS64 und DynDNS64. Die Weboberfläche ist über **Weboberfläche öffnen** auf HTTPS-Port 8080 erreichbar und verwendet die Node64-Anmeldung.

## Netzwerk

Das Add-on verwendet das Host-Netzwerk. Die Ports 80 und 443 (TCP) dienen PROXY64, 53 (TCP und UDP) DNS64 im lokalen Netz. UDP 443 kann für HTTP/3 verwendet werden. Port 8080 darf nicht öffentlich freigegeben werden. DNS64 ebenfalls nur im lokalen Netz erreichbar machen. Konflikte mit anderen Diensten auf denselben Ports vermeiden.

Der Watchdog prüft `/api/health` über HTTP auf Port 8080. Node64 speichert seine Daten unter `/data`. Vor Updates ein Home-Assistant-Backup erstellen.

## Ingress

Ingress ist deaktiviert. Für eine sichere Integration müsste die Node64-Oberfläche wechselnde URL-Präfixe unterstützen. Ein separater Ingress-Zugang müsste ausschließlich den Supervisor akzeptieren.
