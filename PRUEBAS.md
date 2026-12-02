# Informe de pruebas

Todas las órdenes se ejecutan en mi equipo, en el directorio `ansible/` del
repositorio, después de levantar el escenario (`tofu apply` y
`ansible-playbook site.yaml`) y de añadir en `/etc/hosts` la IP NAT de `web`
con el nombre `www.albertobernal.org`. Las órdenes `ansible` usan el
inventario que genera OpenTofu, que ya llega a las máquinas de la red de datos
saltando por `web`.

## Modificación 1: `bd` solo en la red de datos y `web` como router/NAT

Qué demuestra: `bd` sale a internet a través de `web`, pero desde fuera del
escenario no se puede llegar a ella.

### 1.1. `bd` sale a internet a través de `web`

* Dónde: en mi equipo, en el directorio `ansible/`
* Orden:

  ```
  ansible bd -a "ip route show default"
  ansible bd -a "ping -c 2 -W 2 1.1.1.1"
  ```

* Resultado esperado: la ruta por defecto es
  `default via 10.10.10.10 dev ens3 proto static` (la IP de `web` en la red de
  datos) y el ping termina con `2 packets transmitted, 2 received, 0% packet loss`.

### 1.2. Desde fuera del escenario no se llega a `bd`

* Dónde: en mi equipo, en el directorio `ansible/`
* Orden:

  ```
  ansible bd -a "ip -br -4 a"
  ping -c 2 -W 1 10.10.10.20
  ```

* Resultado esperado: `bd` solo tiene `lo` (`127.0.0.1/8`) y `ens3` con
  `10.10.10.20/24`, ninguna IP de la red NAT (`192.168.140.x`). El ping desde
  mi equipo termina con `2 packets transmitted, 0 received, 100% packet loss`.

## Modificación 2: copias de seguridad de la base de datos en `backup`

Qué demuestra: `backup` hace copias de la base de datos y, si se pierde la
tabla de mensajes, la aplicación se recupera restaurando la copia.

### 2.1. `backup` hace una copia de la base de datos

* Dónde: en mi equipo, en el directorio `ansible/`
* Orden:

  ```
  ansible backup -b -a "systemctl start copia-bd"
  ansible backup -b -a "ls -t /var/backups/guestbook"
  ```

* Resultado esperado: la primera línea (la copia más reciente) es
  `guestbook-AAAAMMDD-HHMMSS.sql.gz`, con la fecha y la hora de la prueba.

### 2.2. Si se borra la tabla de mensajes, se recupera con la copia

* Dónde: en mi equipo, en el directorio `ansible/` (se ejecuta después de la 2.1)
* Orden:

  ```
  ansible bd -b -a "mariadb guestbook -e 'DROP TABLE messages'"
  curl -s -o /dev/null -w "%{http_code}\n" http://www.albertobernal.org
  ansible backup -b -a "restaurar-bd"
  curl -s -o /dev/null -w "%{http_code}\n" http://www.albertobernal.org
  ```

* Resultado esperado: con la tabla borrada, la aplicación responde `500`.
  `restaurar-bd` muestra `Restaurando /var/backups/guestbook/guestbook-AAAAMMDD-HHMMSS.sql.gz`
  (la copia de la 2.1) y `Restauración terminada`. Después la aplicación
  vuelve a responder `200`.

## Modificación 3: dos servidores web con HAProxy

Qué demuestra: HAProxy reparte las peticiones entre `web` y `web2`, y la
aplicación sigue funcionando aunque se caiga uno de los dos.

### 3.1. HAProxy reparte entre las dos webs

* Dónde: en mi equipo, en el directorio `ansible/`
* Orden:

  ```
  for i in 1 2 3 4; do curl -sI http://www.albertobernal.org | grep -i x-servidor; done
  ```

* Resultado esperado: las respuestas alternan entre `x-servidor: web` y
  `x-servidor: web2` (dos de cada).

### 3.2. Si se cae `web2`, la aplicación sigue

* Dónde: en mi equipo, en el directorio `ansible/`
* Orden:

  ```
  ansible web2 -b -a "systemctl stop apache2"
  for i in 1 2 3 4; do curl -sI http://www.albertobernal.org | grep -i -E "^HTTP|x-servidor"; done
  ansible web2 -b -a "systemctl start apache2"
  ```

* Resultado esperado: las cuatro respuestas son `HTTP/1.1 200 OK` con
  `x-servidor: web`; ninguna es un `502` ni un `503`. La última orden deja
  `web2` funcionando otra vez.
