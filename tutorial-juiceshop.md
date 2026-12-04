# Tutorial: tu primer laboratorio de pentesting con OWASP Juice Shop

**Nivel:** principiante. Necesitas manejar la terminal y saber qué es una IP y un puerto. No necesitas saber Docker.

**Versión usada:** Juice Shop **v20.5.0**. Nombres de retos, rutas, código y comportamiento pueden cambiar en otras versiones.

> ⚠️ **Regla número uno:** practica solo contra sistemas tuyos o para los que tengas autorización **por escrito**. Las técnicas de este tutorial, usadas contra terceros sin permiso, son delito.

---

## 1. Qué es Juice Shop y por qué practicar con él

[OWASP Juice Shop](https://owasp.org/www-project-juice-shop/) es una tienda online de zumos **vulnerable a propósito**. Parece una aplicación moderna real (Angular en el navegador, Node.js en el servidor, base de datos SQLite) y esconde más de cien retos de seguridad.

Se usa para aprender porque:

- Puedes atacarla legalmente: es tuya y corre en tu equipo.
- Cada reto resuelto se detecta solo y muestra un aviso.
- Los retos van de 1 a 6 estrellas de dificultad.
- Varios incluyen un *coding challenge*: localizar la línea vulnerable y elegir la corrección.

### Relación con el OWASP Top 10

El [OWASP Top 10](https://owasp.org/Top10/2025/es/) es la lista de referencia de los riesgos más importantes en aplicaciones web. Edición 2025:

| Código | Categoría |
|---|---|
| A01 | Pérdida de control de acceso (*Broken Access Control*) |
| A02 | Configuración de seguridad incorrecta (*Security Misconfiguration*) |
| A03 | Fallos en la cadena de suministro de software (*Software Supply Chain Failures*) |
| A04 | Fallos criptográficos (*Cryptographic Failures*) |
| A05 | Inyección (*Injection*), **incluye SQL Injection y XSS** |
| A06 | Diseño inseguro (*Insecure Design*) |
| A07 | Fallos de autenticación (*Authentication Failures*) |
| A08 | Fallos de integridad de software o datos (*Software or Data Integrity Failures*) |
| A09 | Fallos de registro y alertas de seguridad (*Security Logging and Alerting Failures*) |
| A10 | Manejo incorrecto de condiciones excepcionales (*Mishandling of Exceptional Conditions*) |

Las categorías que muestra Juice Shop (XSS, Injection, etc.) son propias y no coinciden una a una con esta tabla.

---

## 2. Requisitos previos e instalación de Docker

**Docker** ejecuta aplicaciones en **contenedores**: procesos aislados que traen todo lo que necesitan. Tres conceptos:

- **Imagen:** la plantilla (aquí, `bkimminich/juice-shop:v20.5.0`).
- **Contenedor:** una copia en ejecución de esa imagen.
- **Docker Compose:** describe en un archivo (`docker-compose.yml`) cómo arrancar el contenedor.

**Necesitas:** un equipo de 64 bits, unos 8 GB de RAM (recomendado con Docker Desktop), algún GB libre en disco, un navegador e internet para la descarga inicial. Usa **Docker Engine 28 o superior** (ver la sección 5).

### 2.1 Linux (Ubuntu)

Para otras distribuciones sigue la [guía oficial](https://docs.docker.com/engine/install/).

```bash
sudo apt update
sudo apt install -y ca-certificates curl
sudo install -m 0755 -d /etc/apt/keyrings
sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc
sudo chmod a+r /etc/apt/keyrings/docker.asc

sudo tee /etc/apt/sources.list.d/docker.sources <<EOF
Types: deb
URIs: https://download.docker.com/linux/ubuntu
Suites: $(. /etc/os-release && echo "${UBUNTU_CODENAME:-$VERSION_CODENAME}")
Components: stable
Architectures: $(dpkg --print-architecture)
Signed-By: /etc/apt/keyrings/docker.asc
EOF

sudo apt update
sudo apt install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
```

Para usar Docker sin `sudo`:

```bash
sudo usermod -aG docker $USER
newgrp docker
```

> ⚠️ Pertenecer al grupo `docker` equivale en la práctica a ser **root**. Hazlo solo en tu máquina de laboratorio.

### 2.2 Windows 10/11

1. Abre PowerShell **como administrador** e instala WSL 2 (el subsistema Linux que usa Docker):

```powershell
wsl --install
```

2. Reinicia el equipo.
3. Instala Docker Desktop:

```powershell
winget install -e --id Docker.DockerDesktop
```

4. Abre Docker Desktop y espera a que indique que está en ejecución.

Si falla, revisa que la virtualización esté activada en la BIOS/UEFI y los [requisitos oficiales](https://docs.docker.com/desktop/setup/install/windows-install/).

### 2.3 macOS (Intel o Apple Silicon)

Con [Homebrew](https://brew.sh):

```bash
brew install --cask docker-desktop
open -a Docker
```

También puedes descargar el instalador desde la [guía oficial](https://docs.docker.com/desktop/setup/install/mac-install/).

### 2.4 Comprobar la instalación

```bash
docker --version
docker compose version
docker run --rm hello-world
```

Si `hello-world` muestra un saludo, todo está listo. Fíjate en que el comando es `docker compose` (con espacio); el antiguo `docker-compose` está obsoleto.

---

## 3. Levantar, verificar, detener y reiniciar

Crea una carpeta, copia en ella el archivo `docker-compose.yml` de este material y entra:

```bash
mkdir juiceshop-lab
cd juiceshop-lab
```

**Todos los comandos `docker compose` se ejecutan desde esa carpeta.**

### 3.1 Validar y levantar

```bash
docker compose config --quiet
docker compose up -d
```

- `config --quiet` revisa el archivo; si no imprime nada, es válido.
- `up -d` descarga la imagen (solo la primera vez) y arranca en segundo plano (`-d`).

### 3.2 Verificar

```bash
docker compose ps
```

En la columna `STATUS` verás primero `health: starting` y, en menos de un minuto normalmente, `healthy`. En `PORTS` debe aparecer `127.0.0.1:3000->3000/tcp`. Si ves `0.0.0.0:3000`, **detén el laboratorio**: está expuesto a la red.

```bash
docker compose logs --tail 40
```

Busca la línea `Server listening on port 3000`. Es **normal** ver avisos sobre `ALCHEMY_API_KEY` y `localhost:11434`: afectan a retos opcionales de Web3 y del chatbot con IA (propios de las versiones recientes), no a este tutorial.

Para seguir los logs en directo (sales con `Ctrl+C`, el contenedor sigue funcionando):

```bash
docker compose logs -f
```

Comprueba que responde (en PowerShell usa `curl.exe`):

```bash
curl http://127.0.0.1:3000/rest/admin/application-version
```

Respuesta esperada: `{"version":"20.5.0"}`. Ahora abre <http://127.0.0.1:3000> en el navegador.

### 3.3 Detener, reiniciar y eliminar

| Quiero… | Comando |
|---|---|
| Pausar el laboratorio | `docker compose stop` |
| Volver a arrancarlo | `docker compose start` |
| Reiniciarlo | `docker compose restart` |
| Eliminar contenedor y red | `docker compose down` |
| Crearlo de nuevo | `docker compose up -d` |

```bash
docker compose down
```

### 3.4 ¿Qué pasa con mi progreso?

Juice Shop **reinicia su base de datos cada vez que arranca**, incluso con `stop`/`start`. El progreso se guarda además en una cookie del navegador (`continueCode`): al recargar la página con el mismo navegador, los retos resueltos se restauran (comprobado en v20.5.0 con `docker restart`). Si borras las cookies o cambias de navegador, empiezas de cero.

---

## 4. Primer recorrido: tres retos

Herramienta principal: las **herramientas de desarrollador** del navegador (`F12`, o `Cmd+Opción+I` en macOS).

Intenta cada reto por tu cuenta antes de leer la solución.

### Reto 1: encontrar el Score Board (★)

El **Score Board** es el panel con todos los retos. No hay ningún enlace visible: tienes que descubrirlo.

**Pista:** una aplicación Angular envía al navegador la lista de todas sus rutas.

<details>
<summary>Solución</summary>

1. Abre las herramientas de desarrollador.
2. Ve a **Sources** (Chrome/Edge) o **Depurador** (Firefox) y abre `main.js`.
3. Pulsa el botón `{}` para formatear el código.
4. Busca (`Ctrl+F` / `Cmd+F`) el texto `score-board`.
5. Visita:

```text
http://127.0.0.1:3000/#/score-board
```

</details>

**La vulnerabilidad:** *seguridad por oscuridad*. Ocultar un enlace no protege una página: todo lo que llega al navegador lo puede leer el usuario.

**Cómo se corrige:** las funciones sensibles deben exigir autenticación y autorización **en el servidor**. Ocultarlas en la interfaz no es un control de acceso (relacionado con A01).

En el Score Board puedes filtrar por dificultad. Verás un aviso de que **algunos retos no están disponibles en Docker** (18 en v20.5.0) por seguridad.

### Reto 2: XSS en el buscador (DOM XSS, ★)

**Cross-Site Scripting (XSS)** consiste en lograr que el navegador ejecute código del atacante dentro de la página.

**Pista:** busca cualquier palabra y observa que aparece escrita en la página. ¿Qué pasa si esa "palabra" es HTML?

<details>
<summary>Solución</summary>

1. Pulsa la lupa de la barra superior.
2. Primero prueba con `<b>hola</b>`: si sale en negrita, el HTML se está interpretando.
3. Introduce este texto exacto (con las comillas invertidas) y pulsa Enter:

```html
<iframe src="javascript:alert(`xss`)">
```

Aparece una ventana de alerta con `xss`.

</details>

**La vulnerabilidad:** el término de búsqueda (parámetro `q` de la URL) se inserta como HTML. El código del navegador desactiva a propósito la protección de Angular. Simplificado:

```typescript
// Vulnerable
this.searchValue = this.sanitizer.bypassSecurityTrustHtml(queryParam)
```

```html
<span [innerHTML]="searchValue"></span>
```

Un atacante podría enviar a la víctima un enlace con el código en la URL y, por ejemplo, robar su token de sesión, que aquí es accesible desde JavaScript.

**Cómo se corrige:**

```typescript
// Corregido: se guarda como texto, sin saltarse el saneado
this.searchValue = queryParam
```

```html
<!-- La interpolación escapa el HTML: se muestra, no se ejecuta -->
<span>{{ searchValue }}</span>
```

Como defensa adicional: política CSP (*Content-Security-Policy*) estricta y cookies de sesión `HttpOnly`.

#### ¿Y el XSS reflejado?

En el **XSS reflejado**, el texto malicioso viaja al **servidor**, que lo devuelve en la respuesta. En el **DOM XSS**, el fallo está en el JavaScript del **navegador**.

Juice Shop tiene un reto *Reflected XSS* (en el seguimiento de pedidos), pero en v20.5.0 está **deshabilitado en Docker**: el servidor elimina del identificador todo lo que no sea letras, números, `_` o `-`. Por eso aquí no se puede reproducir. Ese saneado es, además, un ejemplo de mitigación (lista de caracteres permitidos):

```javascript
const id = String(req.params.id).replace(/[^\w-]+/g, '')
```

Pruébalo: pide `<b>hola</b>` y observa qué devuelve el servidor.

```bash
curl "http://127.0.0.1:3000/rest/track-order/%3Cb%3Ehola%3C%2Fb%3E"
```

Responde con `"orderId":"bholab"`: los caracteres peligrosos han desaparecido. **No desactives el modo seguro** para forzar estos retos: algunos de los bloqueados permiten ejecutar código o tumbar el servidor.

### Reto 3: inyección SQL en el login (Login Admin, ★★)

La **inyección SQL** ocurre cuando lo que escribe el usuario se interpreta como parte de la consulta a la base de datos.

**Pista:** escribe una comilla simple `'` como email, cualquier contraseña, y observa el error (mira también la pestaña **Network**).

<details>
<summary>Solución</summary>

Ve a **Account → Login** y escribe:

- **Email:**

```sql
' OR 1=1--
```

- **Password:** cualquier cosa, por ejemplo `x`.

Entrarás como `admin@juice-sh.op`.

</details>

**La vulnerabilidad:** el servidor construye la consulta pegando texto (`routes/login`, simplificado):

```javascript
// Vulnerable
models.sequelize.query(
  `SELECT * FROM Users WHERE email = '${req.body.email}' AND password = '${security.hash(req.body.password)}' AND deletedAt IS NULL`,
  { model: UserModel, plain: true }
)
```

Con el payload, la consulta queda así:

```sql
SELECT * FROM Users WHERE email = '' OR 1=1--' AND password = '...' AND deletedAt IS NULL
```

- `'` cierra el texto del email.
- `OR 1=1` hace que la condición sea siempre cierta.
- `--` convierte el resto en comentario, incluida la comprobación de contraseña.

La base de datos devuelve el primer usuario, que es el administrador.

**Cómo se corrige:** consultas **parametrizadas**, donde los datos viajan separados del código SQL:

```javascript
// Corregido
models.sequelize.query(
  'SELECT * FROM Users WHERE email = $email AND password = $password AND deletedAt IS NULL',
  {
    bind: { email: req.body.email, password: security.hash(req.body.password) },
    model: UserModel,
    plain: true
  }
)
```

Además: validar la entrada, no mostrar errores internos al usuario, usar un hash de contraseñas adecuado (Argon2 o bcrypt; Juice Shop usa MD5, un fallo criptográfico, A04) y activar un segundo factor para administradores.

### Para seguir

- Pulsa **Jump to related coding challenge** en el aviso de reto resuelto, cuando aparezca.
- Prueba otros retos de 1 estrella: *Confidential Document*, *Error Handling*, *Zero Stars*.
- Anota en cada uno: qué probaste, qué observaste, impacto y corrección. Así se empieza a redactar un informe de pentest.

---

## 5. Buenas prácticas y limpieza

- **Solo localhost.** Mantén `127.0.0.1:3000:3000`. Escribir `3000:3000` publica la aplicación en todas las interfaces.
- **Docker Engine 28 o superior.** En versiones anteriores, equipos de la misma red local podían llegar a puertos publicados en localhost ([documentación](https://docs.docker.com/engine/network/port-publishing/)).
- **Nada de túneles ni redirecciones:** ni ngrok, ni port forwarding en el router, ni despliegues en la nube.
- **Aislamiento:** publicar en localhost limita quién entra, pero el contenedor **sí puede salir a internet**. Para más aislamiento, usa una máquina virtual dedicada.
- **Sin datos reales:** no uses contraseñas ni correos que utilices en otros sitios.
- **Apaga al terminar:** con `restart: unless-stopped` el laboratorio vuelve a arrancar con Docker si no lo detienes.

### Limpiar

```bash
docker compose down -v
```

`down` elimina el contenedor y la red; `-v` borra también los volúmenes declarados. Este laboratorio **no usa volúmenes**, así que aquí `-v` no borra nada más, pero es útil conocerlo. Para olvidar el progreso, borra además las cookies y datos del sitio `127.0.0.1` en el navegador.

Para borrar también la imagen descargada:

```bash
docker compose down -v --rmi all
```

---

## 6. Solución de problemas

Empieza siempre por aquí:

```bash
docker compose ps -a
docker compose logs --tail 50
```

### Puerto 3000 ocupado

Error típico: `Bind for 127.0.0.1:3000 failed: port is already allocated` (o `address already in use`).

Averigua quién lo usa en Linux o macOS:

```bash
lsof -nP -iTCP:3000 -sTCP:LISTEN
docker ps --filter publish=3000
```

En Windows:

```powershell
Get-NetTCPConnection -LocalPort 3000 | Select-Object LocalAddress, State, OwningProcess
```

Cierra ese programa o cambia **solo el puerto del host** en `docker-compose.yml`:

```yaml
    ports:
      - "127.0.0.1:3001:3000"
```

Aplica el cambio con `docker compose up -d` y abre <http://127.0.0.1:3001>.

### Permiso denegado (Linux)

Error: `permission denied while trying to connect to the Docker daemon socket`.

```bash
sudo usermod -aG docker $USER
```

Cierra sesión y vuelve a entrar. No lo "arregles" con `chmod 666` sobre el socket de Docker.

### Docker no está en ejecución

Error: `Cannot connect to the Docker daemon`.

- Windows/macOS: abre Docker Desktop y espera a que arranque.
- Linux:

```bash
sudo systemctl enable --now docker
```

### El contenedor no arranca, se reinicia o queda `unhealthy`

1. Lee los logs: `docker compose logs --tail 100`.
2. Mira el resultado del healthcheck:

```bash
docker inspect --format '{{json .State.Health}}' juice-shop
```

3. Recrea el contenedor:

```bash
docker compose down
docker compose pull
docker compose up -d --force-recreate
```

Ten en cuenta que:

- Un contenedor `unhealthy` **no se reinicia solo**: `restart` actúa cuando el proceso termina.
- No intentes entrar con `docker exec ... sh`: la imagen no tiene shell.
- Si el error menciona `start_interval`, actualiza Docker.
- `Conflict. The container name "/juice-shop" is already in use`: tienes otro contenedor con ese nombre. Si es una práctica antigua que no necesitas, elimínalo con `docker rm -f juice-shop`.
- Revisa que Docker tenga memoria y disco libres (`docker system df`).

### La alerta del XSS no aparece

Copia el payload exacto: las comillas de `` `xss` `` son **invertidas**. Comprueba que tu editor no haya cambiado las comillas por otras tipográficas.

---

## Recursos

- [Página del proyecto](https://owasp.org/www-project-juice-shop/)
- [Guía oficial *Pwning OWASP Juice Shop*](https://pwning.owasp-juice.shop)
- [Código fuente](https://github.com/juice-shop/juice-shop)
- [OWASP Top 10:2025](https://owasp.org/Top10/2025/es/)
- [Cheat Sheet: prevención de inyección SQL](https://cheatsheetseries.owasp.org/cheatsheets/SQL_Injection_Prevention_Cheat_Sheet.html)
- [Cheat Sheet: prevención de DOM XSS](https://cheatsheetseries.owasp.org/cheatsheets/DOM_based_XSS_Prevention_Cheat_Sheet.html)
- [Documentación de Docker Compose](https://docs.docker.com/compose/)
