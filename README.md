# Vigia

Stack de monitoreo y alertas para dispositivos de red. Detecta cuándo una cámara deja de responder y avisa por Telegram.

Las cámaras están simuladas con contenedores de nginx, así que se puede levantar y probar todo en una sola máquina con Docker Compose.

## Cómo funciona

```mermaid
flowchart LR
    P[Prometheus] -->|pide un sondeo cada 15 s| B[Blackbox exporter]
    B -->|conexión TCP| C1[camara-1]
    B -->|conexión TCP| C2[camara-2]
    G[Grafana] -->|consulta métricas| P
    P -->|alertas activas| A[Alertmanager]
    A -->|notificación| T[Telegram]
```

1. Prometheus le pide a Blackbox exporter que intente abrir una conexión TCP con cada cámara.
2. Blackbox devuelve `probe_success`: `1` si la cámara respondió y `0` si no.
3. Prometheus guarda el resultado y evalúa las reglas de alerta.
4. Alertmanager agrupa las alertas y las envía a Telegram, también cuando el problema se resuelve.

## Tecnologías

| Servicio | Versión | Puerto | Función |
|---|---|---|---|
| Prometheus | 3.5.0 | 9090 | Métricas y reglas de alerta |
| Blackbox exporter | 0.25.0 | 9115 | Sondas TCP |
| Alertmanager | 0.27.0 | 9093 | Agrupamiento y envío de alertas |
| Grafana | 11.6.0 | 3000 | Visualización |
| nginx | 1.27 | interno | Cámaras simuladas |

## Alertas

| Alerta | Condición | Severidad |
|---|---|---|
| `CamaraCaida` | Una cámara no responde durante más de 2 minutos | critical |
| `BlackboxCaido` | Blackbox exporter no responde durante más de 1 minuto | critical |

`BlackboxCaido` existe porque, si se cae la sonda, no se puede saber el estado de ninguna cámara.

## Cómo levantarlo

Se necesita Docker con Docker Compose y un bot de Telegram (se crea con [@BotFather](https://t.me/BotFather)).

```bash
git clone https://github.com/LautaroLam24/Vigia.git
cd Vigia/monitoring
cp .env.example .env
mkdir -p secrets
```

Antes de iniciar los servicios:

1. Cambiar la contraseña de Grafana en `.env`.
2. Guardar el token del bot en `secrets/telegram_token`, sin espacios ni líneas extra.
3. Reemplazar `chat_id` en `alertmanager/alertmanager.yml` por el del chat que va a recibir las alertas.
4. Enviarle un mensaje al bot, para que pueda escribir en ese chat.

```bash
docker compose up -d
```

- Prometheus: http://localhost:9090
- Alertmanager: http://localhost:9093
- Grafana: http://localhost:3000 (usuario `admin`)

El dashboard de Grafana no está incluido en el repositorio. Para ver el estado de las cámaras, agregar Prometheus como fuente de datos con la URL `http://prometheus:9090` y crear un panel con esta consulta:

```promql
probe_success{job="camaras"}
```

## Probar una alerta

```bash
docker compose stop camara-1
```

Después de unos 2 minutos, `CamaraCaida` pasa a estado *firing* en http://localhost:9090/alerts y, poco después, llega el aviso a Telegram. Para resolverla:

```bash
docker compose start camara-1
```

## Decisiones de diseño

- **Sondas TCP:** alcanzan para saber si el dispositivo acepta conexiones, sin depender de lo que devuelva cada servicio.
- **Relabeling en Prometheus:** la dirección de cada cámara se pasa como parámetro a Blackbox y se conserva en la etiqueta `instance`, así la alerta indica qué cámara falló.
- **Espera de 2 minutos:** evita avisos por cortes breves.
- **Secretos fuera del repositorio:** el token de Telegram se monta como archivo de solo lectura y `secrets/` está en `.gitignore`.

## Próximos pasos

- Incluir en el repositorio la fuente de datos y el dashboard de Grafana.
- Usar los módulos ICMP y HTTP, que ya están definidos en Blackbox pero todavía no se usan.

## Autor

Lautaro Lamaita · [LinkedIn](https://www.linkedin.com/in/lautarolamaita) · [GitHub](https://github.com/LautaroLam24)
