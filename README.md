# MusicCloud 🎵

<img width="1796" height="871" alt="image" src="https://github.com/user-attachments/assets/8e5d0bc9-dc72-4862-9d91-abcfe3203254" />

Servidor personal de **música en streaming** (self-hosted) construido con **Flask / Python**. Descarga audio de YouTube (yt-dlp), lo organiza en una biblioteca por usuario y lo reproduce vía web, con cuentas de usuario, panel de administración y **acceso con Google (OAuth 2.0)**.

## ✨ Características
- Streaming de audio con *HTTP range requests*
- Biblioteca independiente por usuario, con portadas extraídas de las etiquetas (mutagen)
- Descargas desde YouTube con **yt-dlp**
- Autenticación local **+ SSO con Google**
- Panel de administración de usuarios
- Página de login moderna (fondo animado, responsive)

## 🧱 Stack
Flask · MariaDB/MySQL · yt-dlp · ffmpeg · mutagen · gunicorn (detrás de un proxy/túnel inverso)

## ⚙️ Configuración (variables de entorno)
Este repositorio **no contiene secretos**. Define antes de arrancar:
- `SECRET_KEY` — clave para firmar las sesiones de Flask
- `DB_PASSWORD` — contraseña del usuario de la base de datos

Para el **SSO de Google**, coloca un fichero `~/.google_oauth.json` (no incluido) con:
```json
{ "client_id": "TU_CLIENT_ID", "client_secret": "TU_CLIENT_SECRET" }
```
y añade el redirect URI `https://TU_DOMINIO/api/auth/google/callback` en Google Cloud Console.

## 🚀 Puesta en marcha
```bash
python3 -m venv .venv && . .venv/bin/activate
pip install -r requeriments.txt flask-cors mysql-connector-python bcrypt mutagen gunicorn
python setup_db.py                      # crea base de datos y tablas
export SECRET_KEY="..." DB_PASSWORD="..."
gunicorn --workers 1 --threads 8 --bind 127.0.0.1:5000 app:app
```

## ⚠️ Aviso
Herramienta de **uso personal**. Respeta los derechos de autor del contenido que descargues y las condiciones de los servicios de origen.
