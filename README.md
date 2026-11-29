**Español** · [English](README.en.md)

![FinanzaDos. Una visión clara del dinero en casa. Resumen mensual en ordenador y gastos compartidos en móvil.](portada.png)

Desarrollé **FinanzaDos** para que dos personas puedan gestionar un presupuesto común y conservar la privacidad de sus cuentas personales. La aplicación permite saber cuánto queda para el resto del mes, qué pagos se acercan y si alguien ha adelantado dinero para el hogar.

[Ver el stack y la arquitectura](#cómo-construí-finanzados)

## Dos pantallas del día a día

### Resumen mensual

El panel reúne el presupuesto, los gastos confirmados y los pagos pendientes. También permite consultar el saldo conjunto y el dinero reservado para objetivos de ahorro, cada uno con su propio importe.

![Resumen mensual con presupuesto, cuenta conjunta, ahorro y evolución de gastos](resumen-mensual.png)

### Gastos compartidos

**Un ejemplo.** Álex adelanta **26,40 €** por unas entradas de cine desde su cuenta personal. Las dos personas pueden ver ese gasto común y quién lo adelantó. El saldo y los demás movimientos personales de Álex siguen siendo privados. El importe adelantado puede llevarse al registro de reembolsos o compensarse con una aportación al hogar.

<details>
<summary>Ver la captura completa en móvil</summary>

<img src="gastos-compartidos.png" width="320" alt="Vista móvil con gastos compartidos, un recibo pendiente y un gasto adelantado por la segunda persona">

</details>

## Del movimiento al cierre del mes

- **Registrar y revisar.** Cada movimiento se clasifica como personal, compartido o mixto. Las compras pueden introducirse a mano o revisarse a partir de un extracto CSV o XLSX antes de incorporarlas.
- **Planificar y repartir.** El presupuesto compara lo previsto con lo que se va gastando. Las aportaciones se pueden repartir al 50/50, proporcionalmente a los ingresos compartidos de forma voluntaria o a partir de una base ajustada que ambas personas aceptan.
- **Ahorrar y cerrar.** Las metas permiten reservar dinero para objetivos concretos. Al cierre, los informes reúnen los movimientos del periodo y el cierre común requiere la aprobación de ambas personas.

## Cómo construí FinanzaDos

Organicé la aplicación como un **monolito modular**. Una sola API reúne los módulos de identidad, movimientos, presupuesto, aportaciones, ahorro e informes. Dentro de la API, las rutas reciben las peticiones, los casos de uso coordinan el trabajo y las reglas financieras viven en el dominio. Los repositorios se encargan de leer y escribir en la base de datos. Esta separación mantiene el despliegue sencillo y permite probar las reglas de dinero y reparto por separado.

### Stack

| Capa | Tecnología | Función en FinanzaDos |
| --- | --- | --- |
| Interfaz | React · TypeScript · Vite | Pantallas y formularios de la PWA. Vite compila la interfaz para servirla como archivos estáticos. |
| Consultas | TanStack Query | Gestiona las lecturas de la API y vuelve a consultar los datos afectados después de guardar un cambio. |
| API | Python · FastAPI · Pydantic | Valida las peticiones, identifica al usuario y ejecuta los casos de uso con los permisos del hogar. |
| Persistencia | PostgreSQL · SQLAlchemy asíncrono · Alembic | PostgreSQL guarda los movimientos y su historial. SQLAlchemy conecta los repositorios con la base y Alembic versiona los cambios de esquema. |
| Despliegue | Docker Compose · Nginx | Compose organiza los servicios. Nginx sirve la interfaz y dirige las peticiones a la API desde el mismo origen. |
| PWA | Workbox | Prepara la caché de archivos públicos y el aviso sin conexión. Los datos financieros quedan fuera de esa caché. |

### Cómo se conectan las piezas

El navegador accede por HTTPS. Nginx sirve la interfaz y reenvía las peticiones de datos a FastAPI. La API aplica las reglas del hogar y consulta PostgreSQL por la red interna del despliegue. Las cifras que recibe cada persona dependen de sus permisos, también en los informes y las exportaciones.

```mermaid
flowchart TD
  UI["Navegador · PWA en React"] -->|HTTPS| ENTRY["Entrada privada"]
  ENTRY --> WEB["Nginx · Web y proxy"]
  WEB -->|Peticiones de la aplicación| API["FastAPI · Monolito modular"]
  API -->|SQLAlchemy| DB[("PostgreSQL")]
```

### Qué ocurre al registrar un gasto

1. React recoge la cuenta, el importe y el desglose personal o compartido, y los envía a FastAPI.
2. El backend comprueba la sesión, el acceso a la cuenta y que el desglose cuadre. Una clave de idempotencia permite reconocer el reintento de la misma petición y evitar un gasto duplicado en el registro.
3. PostgreSQL guarda el movimiento, sus apuntes, su desglose y el registro de auditoría en una sola transacción. El dominio calcula los importes con `Decimal` y la base los guarda como `NUMERIC` para conservar la precisión de los céntimos.
4. Al completarse el guardado, TanStack Query vuelve a consultar las vistas afectadas. A la otra persona, la API le devuelve únicamente la parte compartida del gasto que puede ver.

Las capturas y el ejemplo de esta ficha utilizan **datos ficticios**.

**FinanzaDos es de uso privado. Esta ficha es una presentación del proyecto.**
