# AgendaTurnos - Portal Web CI/CD

Aplicación web estática servida con Nginx y Docker, con pipeline CI/CD en GitHub Actions.

## Ejecución local

```bash
docker compose up -d --build
docker compose ps
```

- **Principal:** http://localhost:8080
- **Verificación:** http://localhost:8080/verificacion.html

## Detener entorno

```bash
docker compose down
```

- Prueba de Pull Request para validar build y test.
