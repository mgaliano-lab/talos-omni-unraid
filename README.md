# Talos Omni — Unraid Community Applications template

Plantilla de [Unraid Community Applications](https://forums.unraid.net/topic/38582-plug-in-community-applications/)
para desplegar **[Sidero Omni](https://www.siderolabs.com/)** self-hosted en Unraid.

Omni es el plano de administración de **Talos Linux**: administra e **importa** clusters
Kubernetes existentes vía **SideroLink** (túnel WireGuard). Esta plantilla lo corre como
contenedor en Unraid con IP propia.

> **Licencia de Omni (importante):** Omni usa **Business Source License 1.1**. Es **gratis
> para uso NO productivo / home-lab**; producción requiere licencia Enterprise de Sidero
> Labs. Esta plantilla NO redistribuye Omni: solo automatiza el `docker run`; la imagen se
> baja de `ghcr.io/siderolabs/omni`.

---

## ⚠️ Antes de instalar — requisitos

Omni self-hosted **no es plug-and-play**. Necesitás tener listo:

| # | Requisito | Detalle |
|---|-----------|---------|
| 1 | **Certificado TLS válido** | `omni.tu-dominio`. **Self-signed NO funciona.** Usá Let's Encrypt (DNS-01 si es interno). |
| 2 | **Clave GPG** (cifrado del etcd) | RSA4096, **sin passphrase**. Comando abajo. |
| 3 | **Proveedor de auth** | SAML o OIDC (Auth0, Keycloak, Authelia…). Se pasa por flags. |
| 4 | **IP fija para el contenedor** | Network = *Custom : br0* con una IP libre de tu LAN. |
| 5 | **DNS** | `omni.tu-dominio` → IP del contenedor (override interno si tenés split-horizon). |
| 6 | **WireGuard** en el kernel | Unraid ya lo trae. El contenedor usa `NET_ADMIN` + `/dev/net/tun`. |

### Generar la clave GPG
```bash
export GNUPGHOME=$(mktemp -d)
cat > key <<'EOF'
%no-protection
Key-Type: RSA
Key-Length: 4096
Key-Usage: cert
Subkey-Type: RSA
Subkey-Length: 4096
Subkey-Usage: encrypt
Name-Real: Omni etcd encryption
Name-Email: omni@tu-dominio
Expire-Date: 0
%commit
EOF
gpg --batch --gen-key key
FP=$(gpg --list-secret-keys --with-colons | awk -F: '/^fpr:/{print $10; exit}')
gpg --export-secret-key --armor "$FP" > omni.asc   # -> copiar a /mnt/user/appdata/omni/omni.asc
```

---

## Puertos

| Puerto | Proto | Uso |
|--------|-------|-----|
| 443 | TCP | API principal + WebUI |
| 8090 | TCP | SideroLink API (gRPC) |
| 8100 | TCP | Kubernetes proxy |
| 50180 | UDP | WireGuard (SideroLink) — los nodos Talos "llaman de vuelta" acá |

Con **IP propia (br0)** todos viven en la IP del contenedor: **no chocan** con el webUI
del host Unraid (:443) ni con ningún reverse-proxy/ingress que ya tengas.

> 💡 En Unraid preferí **ipvlan** sobre macvlan (Settings → Docker): macvlan puede causar
> *kernel panics*. ipvlan L2 evita ese bug.

---

## Instalación

1. **Colocá los secretos** en `/mnt/user/appdata/omni/`:
   - `tls.crt`, `tls.key` (tu certificado)
   - `omni.asc` (la clave GPG de arriba)
2. **Add Container** con esta plantilla (ver abajo cómo cargarla).
3. **Network Type = Custom : br0** y asigná una **IP fija** (ej. `192.168.1.160`).
4. Editá **Post Arguments** reemplazando los placeholders:
   - `REEMPLAZAR-UUID` → salida de `uuidgen` (¡fijo, no lo cambies nunca más!)
   - `omni.EXAMPLE.TLD` → tu dominio
   - `CONTAINER_IP` → la IP fija que asignaste
   - `sso.EXAMPLE.TLD/PATH/descriptor` → la URL de metadata de tu IdP SAML
   - `admin@EXAMPLE.TLD` → tu email admin inicial
5. **Apply** y entrá a `https://omni.tu-dominio/`.

### Importar tu cluster existente
Con Omni arriba y `omnictl` configurado:
```bash
omnictl cluster import --help
```
Requiere `os:admin` en tu `talosconfig`, nodos sanos y misma versión de Talos/K8s.
**No resetea los workloads.** Post-import, rotá los CA para sacar el label `tainted-by-importing`.

---

## Cómo agregar la plantilla a Community Applications

### Uso personal (ya mismo)
En Unraid: **Docker → Add Container**, y en el campo **Template** pegá la URL cruda:
```
https://raw.githubusercontent.com/mgaliano-lab/talos-omni-unraid/main/talos-omni.xml
```
(o agregá este repo en *Settings → Community Applications → Template Repositories* si tu
versión lo expone).

### Publicar en el App Center (moderado)
Para que aparezca en el buscador de **Community Applications** para todos, el repo debe
pasar por la moderación de CA:
1. El repo debe ser **público** ✅ y tener una **plantilla válida**, **icono** e **enlace de
   soporte** ✅ (todo presente acá).
2. Enviar el repositorio a los moderadores de CA vía el hilo oficial de Unraid Forums
   *"Add your repositories here"* / el proceso de submission de Community Applications.
3. Tras la revisión, queda indexado y buscable como **Talos-Omni**.

---

## Estado / soporte
Issues y mejoras: <https://github.com/mgaliano-lab/talos-omni-unraid/issues>

No afiliado a Sidero Labs. "Talos", "Omni" y "SideroLink" son de Sidero Labs, Inc.
