# Virologia_Criptografia_UPIICSA

Proyectos de la materia **Virología y Criptografía** (UPIICSA–IPN), semestre 2027-1.

> **Estado: archivado.** El desarrollo terminó en noviembre de 2026. Este repositorio se conserva como referencia y no recibe cambios. Las instrucciones de abajo se verificaron el 16 de diciembre de 2026; consulta [Estado al archivar](#estado-al-archivar).

Contiene dos proyectos del 2.º parcial. Cada uno es independiente: tiene su propia solución .NET, su app Android, sus pruebas, su despliegue y su documentación.

| Carpeta | Proyecto | Enunciado | Resumen |
|---|---|---|---|
| [`Examen_Prisma/`](Examen_Prisma/README.md) | **ABCO** (antes PRISMA-L) | «César + esteganografía + algoritmo propio» | Cifrador propio «César matricial» (Hill 2×2 mod 256 + César dinámico por LCG + encadenamiento XOR), oculto en un PNG con un recorrido Fisher–Yates y protegido con HMAC. Incluye un 2FA opcional con imagen-llave, una API ASP.NET Core 10 con SQLite, un cliente web y una app Android en Kotlin. |
| [`Examen_SignalTrace/`](Examen_SignalTrace/README.md) | **SignalTrace** | «Inventar un algoritmo de encriptación» | Rastreo de sensores con telemetría cifrada. Combina el cifrador propio Yael Crypto March1 (YCM1) con AES-256-GCM o ChaCha20-Poly1305, ECDH P-256 + HKDF, ECDSA, PBKDF2 y HMAC. Incluye un servidor .NET 10 con SignalR y MQTT, un cliente web/PWA, una app Android en Kotlin y un simulador. |

> Los cifradores propios (ABCO y YCM1) son **didácticos**. Ambos se rompen con ataques de texto claro conocido, y cada proyecto documenta y demuestra ese ataque. No los uses para proteger datos reales.

## Estructura

Los dos proyectos siguen la misma organización:

```
Virologia_Criptografia_UPIICSA/
├── README.md                  este archivo
├── LICENSE                    GPL-3.0
├── .gitignore                 reglas comunes: builds, node_modules, Android, llaves, bases SQLite, .env
├── Examen_Prisma/             ABCO
└── Examen_SignalTrace/        SignalTrace

<Proyecto>/
├── README.md                  descripción, ejecución, pruebas y límites
├── *.slnx, global.json        solución .NET y versión del SDK fijada
├── src/                       núcleo criptográfico (*.Core) y servidor ASP.NET Core (wwwroot = cliente web)
├── tests/                     pruebas xUnit (y node --test en SignalTrace)
├── android/                   app Kotlin + Jetpack Compose, con su propio README.md
├── deploy/                    Dockerfile, docker-compose.yml (prueba local), compose.yml (producción),
│                              .env.example (plantilla) y DEPLOY.md
├── docs/                      documentación, diagramas (Graphviz → PNG), capturas y generador del Word
└── tools/ | reference/        prototipos en Python, vectores de prueba y utilidades
```

Diferencias que quedan entre los dos proyectos:

| Aspecto | `Examen_Prisma` | `Examen_SignalTrace` |
|---|---|---|
| Prototipo y vectores de prueba | `tools/prototipo/` (Python) | `reference/` (Python + JS, con `verify.mjs`) |
| Utilidades extra | `tools/Prisma.Metrics/` (métricas de estegoanálisis) | `src/SignalTrace.Simulator/`, `docs/tools/capturas.mjs` |
| Documentación | `docs/API.md`, `docs/metricas.md` | 11 capítulos `docs/00-…10-*.md` (índice en `docs/README.md`) |
| Generador del Word | `docs/word/` (con su `package.json`) | `docs/word/` (`package.json` en `docs/`) |
| Paquetes NuGet | versiones en cada `.csproj` | centralizadas en `Directory.Packages.props` |

## Requisitos

| Herramienta | Versión | Para qué |
|---|---|---|
| .NET SDK | 10.0.402 o superior (fijado en cada `global.json`) | Servidores, núcleo, pruebas, simulador |
| Node.js | 20 o superior | Pruebas JS de SignalTrace, verificación de vectores, generadores del Word |
| Python 3 | con `cryptography` (solo SignalTrace) | Regenerar los vectores de prueba (opcional) |
| JDK | 17 o superior | Compilar las apps Android |
| Android SDK | plataforma 37, build-tools 36.0.0 | Compilar las apps Android |
| Docker | Compose v2 | Despliegue (opcional) |

## Inicio rápido

```bash
# ABCO
cd Examen_Prisma
dotnet test Prisma.slnx
dotnet run --project src/Prisma.Api --launch-profile http          # http://localhost:5080

# SignalTrace
cd Examen_SignalTrace
dotnet test SignalTrace.slnx
node --test 'tests/web/*.test.mjs'
node reference/verify.mjs
dotnet run --project src/SignalTrace.Server --launch-profile http  # http://localhost:5090
```

Las credenciales de demostración, las opciones de configuración y el uso de cada pantalla están en el README de cada proyecto.

## Entregables

Los entregables generados **no se guardan en Git**: el `.gitignore` excluye los `.docx`, `.pdf`, las APK y las llaves de firma. Para regenerarlos:

| Entregable | Comando |
|---|---|
| Word de ABCO | `cd Examen_Prisma && npm ci --prefix docs/word && node docs/word/generar_documento.js Documentacion_Sistema_ABCO.docx` |
| Word de SignalTrace | `cd Examen_SignalTrace/docs && npm ci && node word/generar_documento.js Documentacion_Sistema_SignalTrace.docx` |
| APK de ABCO | `cd Examen_Prisma/android && ./gradlew :app:assembleRelease [-PserverUrl=https://…]` |
| APK de SignalTrace | `cd Examen_SignalTrace/android && ./gradlew :app:assembleRelease [-PserverUrl=https://…]` |

Las APK release solo salen firmadas si existen `android/keystore.properties` y `android/keystore/`, que nunca se subieron al repositorio. Sin ellos, la APK sale sin firmar. Consulta el `android/README.md` de cada proyecto.

## Estado al archivar

Verificado el 2026-12-16 con .NET SDK 10.0.405, Node.js 22 y JDK 17:

| Comprobación | Resultado |
|---|---|
| `Examen_Prisma`: `dotnet test` | 29/29 pruebas correctas |
| `Examen_SignalTrace`: `dotnet test` | 19/19 (Core) + 32/32 (Server) pruebas correctas |
| `Examen_SignalTrace`: `node --test` | 9/9 pruebas correctas |
| `Examen_SignalTrace`: `reference/verify.mjs` | Todos los vectores verificados |
| Generadores del Word (ambos) | Generan el `.docx` sin errores |
| Apps Android | No se recompilaron al archivar |

### Notas de seguridad

- **Secreto expuesto.** El commit «Deploy prepare» (2026-10-26) subió `Examen_Prisma/deploy/.env.example` con un `JWT_KEY` y un `ADMIN_PASSWORD` reales. Al archivar se borraron del historial, pero estuvieron publicados en GitHub y pueden seguir en clones, forks o cachés, así que deben considerarse comprometidos. Cualquier despliegue que todavía los use debe cambiarlos o darse de baja.
- **Contraseñas de demostración.** Los README, los `appsettings*.json` y las pruebas incluyen contraseñas de demostración (`Admin#Prisma2026`, `SignalTrace2026!`, etc.). Son intencionales y solo sirven para desarrollo local. Cualquier despliegue debe definir `Admin__Password` y `Jwt__Key` propios.
- **Datos personales.** El árbol actual no contiene correos, números de boleta, grupo, nombre del docente ni dominios propios. Las portadas del Word dejan en blanco alumno, grupo y docente para llenarlos a mano. Las capturas solo muestran usuarios de prueba (`admin`, `alice`, `profesor`…) y sus metadatos solo guardan fechas. Al archivar se reescribió el historial de Git: los commits usan el correo *noreply* de GitHub, y el código de grupo, el nombre del docente y el dominio del despliegue se reemplazaron también en las versiones anteriores de los archivos.
- **Datos que nunca entran al repositorio.** Las bases SQLite, las llaves JWT y ECDSA, el certificado TLS de la LAN (`*.pfx`), los archivos `.env` y las llaves de firma de Android viven en `src/*/data/`, `deploy/.env` y `android/keystore/`, y el `.gitignore` los excluye.

### Lista de verificación para archivar

- [x] README raíz con el contenido, la estructura, los requisitos y el estado verificado
- [x] Estructura homogénea entre proyectos (`global.json`, `deploy/.env.example`, sin `compose.yml` duplicado)
- [x] Plantillas `.env.example` sin secretos
- [x] Datos personales retirados del árbol actual (grupo, docente, dominio)
- [x] Pruebas en verde con el SDK actual
- [x] Historial de Git limpio de datos personales y secretos (`git filter-repo`)
- [ ] Cambiar o revocar los secretos que se expusieron (`JWT_KEY` y contraseña del admin de ABCO)
- [ ] Dar de baja los despliegues que sigan activos (túneles de Cloudflare, contenedores y dominios de ABCO y SignalTrace)
- [ ] Guardar fuera del repositorio las llaves de firma de Android, si se quieren conservar
- [ ] Marcar el repositorio como *Archived* en GitHub (Settings → General → Danger Zone → Archive this repository)

## Licencia

[GNU GPL v3.0](LICENSE).
