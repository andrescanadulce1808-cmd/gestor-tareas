# Gestor de tareas con Python, MySQL y React

Aplicación web que lista tareas y registra nuevas desde un formulario. FastAPI recibe y valida los datos, MySQL los guarda y React consulta la API y actualiza la pantalla.

## Requisitos

- Python 3.10 o superior
- MySQL Server 8 en ejecución
- Node.js (compatible con tu versión de Vite) y npm
- MySQL Workbench o el cliente `mysql`

## 1. Configurar MySQL

Con una cuenta administradora, ejecuta `backend/schema.sql` (en Workbench o con `mysql -u root -p`). Luego crea la cuenta de la aplicación:

```sql
CREATE USER 'gestor_app'@'127.0.0.1' IDENTIFIED BY 'TU_CLAVE';
GRANT SELECT, INSERT ON gestor_tareas.tareas TO 'gestor_app'@'127.0.0.1';
```

## 2. Configurar variables de entorno

Copia `backend/.env.example` a `backend/.env` y escribe tu contraseña en `DB_PASSWORD`.

## 3. Levantar el backend

Desde la carpeta `backend`:

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1      # macOS/Linux: source .venv/bin/activate
python -m pip install -r requirements.txt
python -m uvicorn app.main:app --reload --port 8000
```

La API queda en http://127.0.0.1:8000 y su documentación en `/docs`.

## 4. Levantar el frontend

En otra terminal, desde la carpeta `frontend`:

```powershell
npm install
npm run dev
```

Abre la dirección que indique Vite (normalmente http://localhost:5173).

## Evidencias de persistencia

Interfaz después de reiniciar FastAPI:

![Interfaz tras reiniciar FastAPI](docs/persistencia-interfaz.png)

Fila correspondiente en MySQL:

![Fila en MySQL](docs/fila-mysql.png)

## Autor

Tu Nombre