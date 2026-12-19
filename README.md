# Prueba2

API mínima en Flask, sin base de datos, cuya configuración de CORS y de clave de API se comprueba con pruebas unitarias.

| | |
|---|---|
| Trabajo de grado | Detección de vulnerabilidades de la configuración de seguridad en aplicaciones Flask mediante el uso de pruebas de mutación |
| Autores | Harold Andrés Montaño Hurtado y Juan Steban Veloza Guevara |
| Director | Carlos Andrés Delgado Saavedra |
| Universidad y programa | Universidad del Valle, sede Tuluá. Ingeniería de Sistemas |
| Año | 2025 |
| Repositorios del trabajo | [cors_cfg_security](https://github.com/cardel-trabajos-de-grado/C23-cors_cfg_security) (generador de mutantes), [Prueba2](https://github.com/cardel-trabajos-de-grado/C23-Prueba2) (caso de estudio que cita el documento), [DemoTG](https://github.com/cardel-trabajos-de-grado/C23-DemoTG) (aplicación Flask con base de datos), [EJ_FlaskAPP](https://github.com/cardel-trabajos-de-grado/C23-EJ_FlaskAPP) (ejemplo de Flask), [MutPy_ej](https://github.com/cardel-trabajos-de-grado/C23-MutPy_ej) y [MutPy_SimpleTests](https://github.com/cardel-trabajos-de-grado/C23-MutPy_SimpleTests) (ejemplos con MutPy), [Pdf_TG](https://github.com/cardel-trabajos-de-grado/C23-Pdf_TG) (comparación de metodologías) |
| Repositorio original | [Juan0419/Prueba2](https://github.com/Juan0419/Prueba2) |
| Versión en línea | https://cardel-trabajos-de-grado.github.io/C23-configuracion-web/ |

## De qué trata

El trabajo aplica pruebas de mutación a la configuración de seguridad de aplicaciones Flask. Prueba2 es el caso de estudio que cita el documento, con un archivo de configuración y una prueba por cada valor. Sus valores de CORS son los mismos que cors_cfg_security toma como punto de partida para generar mutantes.

## Cómo funciona

`config.py` define `CORSConfig` (orígenes, métodos, cabeceras, credenciales y otros cuatro atributos) y `AppConfig` (clave de API). `App.py` lee esas clases y las pasa a Flask-Cors.

| Método y ruta | Qué hace |
|---|---|
| `GET /` | Mensaje de bienvenida |
| `POST /add` | Suma `num1` y `num2`. Responde 400 si falta alguno |
| `GET /health` | Estado del servicio |
| `GET /secure-data` | Exige la cabecera `API-Key`. Responde 403 si no coincide |

`tests/test_config.py` tiene nueve pruebas, ocho para CORS y una para la clave. Cada una compara un atributo con su valor esperado, de modo que cambiar cualquiera de ellos en `config.py` hace fallar la suya.

## Tecnologías

Python, Flask 2.3.2, Flask-Cors 3.0.10 y unittest.

## Cómo ejecutarlo

Los pasos salen del código y no se volvieron a probar.

```bash
pip install -r requirements.txt
python App.py
python -m unittest tests/test_config.py
```

## Resultados

El documento del trabajo (tablas 6.5 a 6.12) reporta como aprobadas las ocho pruebas de CORS. No informa cuántos mutantes se evaluaron ni la tasa de mutación.

## Limitaciones

- Las pruebas revisan los valores escritos en `config.py`. No hacen peticiones a la API ni verifican las cabeceras de CORS en las respuestas.
- El documento dice que la aplicación se detiene si alguien cambia la configuración. `App.py` no hace esa verificación.
- El documento menciona MySQL y Flask 3.0.2 para el caso de estudio. Este repositorio no usa base de datos y declara Flask 2.3.2.
- El repositorio no trae reportes de mutación.

## Licencia

El repositorio no declara licencia.
