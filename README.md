# 🏆 Taller Práctico: Data Analytics con DuckDB (Mundial 2026 Projections)

¡Bienvenidos al repositorio oficial del taller práctico del grupo **SalsaLizano** para el curso de Bases de Datos (CE3101)!

En este laboratorio demostramos cómo realizar flujos de **Data Analytics** de alto rendimiento en entornos locales utilizando tecnologías embebidas modernas.

---

## 📝 Descripción del Taller y Objetivos

El propósito de este taller es procesar y analizar de forma masiva variables estadísticas de las selecciones nacionales y jugadores clasificados al **Mundial 2026** para resolver tres grandes interrogantes estratégicas:

1. **Selección Potencial Ganadora:** Basado en rendimiento colectivo y efectividad de goles.
2. **Bota de Oro:** Proyección del máximo goleador del torneo.
3. **Guante de Oro:** Proyección del arquero menos batido (vallas invictas).

---

## 🛠️ Paso 1: Configuración del Entorno desde Cero

### 1. Inicializar el proyecto Node.js

Genera el archivo base de control de dependencias `package.json` en la raíz del repositorio:

```bash
npm init -y
```

### 2. Instalar el motor analítico y dependencias de desarrollo

Ejecuta el siguiente comando para instalar DuckDB, TypeScript y el entorno de ejecución:

```bash
npm install duckdb typescript ts-node
npm install --save-dev @types/node
```

### 3. Crear y configurar `tsconfig.json`

Primero, genera el archivo de configuración base ejecutando:

```bash
npx tsc --init
```

Luego, abre el archivo `tsconfig.json` generado en la raíz del proyecto, borra su contenido y pega lo siguiente:

```json
{
  "compilerOptions": {
    "module": "commonjs",
    "target": "es2020",
    "lib": ["es2020"],
    "types": ["node"],
    "sourceMap": true,
    "declaration": true,
    "declarationMap": true,
    "noUncheckedIndexedAccess": true,
    "exactOptionalPropertyTypes": true,
    "strict": true,
    "isolatedModules": true,
    "moduleDetection": "force",
    "skipLibCheck": true
  }
}
```

### 4. Verificar `package.json`

Asegurate de que tenga `"type": "commonjs"` y el script de arranque:

```json
{
  "name": "taller-duckdb",
  "version": "1.0.0",
  "type": "commonjs",
  "scripts": {
    "start": "ts-node app.ts"
  },
  "dependencies": {
    "duckdb": "^1.4.4",
    "ts-node": "^10.9.2",
    "typescript": "^6.0.3"
  },
  "devDependencies": {
    "@types/node": "^25.9.1"
  }
}
```

### 5. Estructura de carpetas esperada

```
taller-duckdb/
├── data/
│   ├── selecciones_mundial_2026.csv
│   └── jugadores_mundial_2026.csv
├── app.ts
├── package.json
└── tsconfig.json
```

---

## 📊 Paso 2: Definición de la Estructura e Ingesta Analítica (ETL)

Crea un archivo llamado `app.ts` en la raíz del proyecto. Este archivo contendrá todo el código de nuestra aplicación.

Abre app.ts y añade el siguiente bloque de código inicial para instanciar la base de datos `mundial2026.db` e importar de forma automática los archivos CSV:

```typescript
import { Database } from "duckdb";
import * as path from "path";

// 1. Inicialización e Instanciación de la Base de Datos Embebida
const db: Database = new Database("mundial2026.db");
const connection = db.connect();

console.log("================================================================");
console.log("📥 FASE 1: Iniciando Proceso de Ingesta Analítica (ETL)...");
console.log("================================================================");

const rutaSelecciones: string = path
  .join(__dirname, "data", "selecciones_mundial_2026.csv")
  .replace(/\\/g, "/");
const rutaJugadores: string = path
  .join(__dirname, "data", "jugadores_mundial_2026.csv")
  .replace(/\\/g, "/");

// PASO 1: DROP con callback — garantiza que termine antes de continuar
connection.run(`DROP TABLE IF EXISTS selecciones;`, (err1: Error | null) => {
  if (err1) {
    console.error("❌ Error DROP selecciones:", err1);
    return;
  }

  // PASO 2: DROP jugadores dentro del callback anterior
  connection.run(`DROP TABLE IF EXISTS jugadores;`, (err2: Error | null) => {
    if (err2) {
      console.error("❌ Error DROP jugadores:", err2);
      return;
    }

    // PASO 3: CREATE selecciones
    connection.run(
      `
            CREATE TABLE selecciones AS 
            SELECT * FROM read_csv_auto('${rutaSelecciones}', encoding='utf-8');
        `,
      (err3: Error | null) => {
        if (err3) {
          console.error("❌ Error ETL selecciones:", err3);
          return;
        }
        console.log(
          "✅ Tabla 'selecciones' estructurada e insertada con éxito.",
        );

        // PASO 4: CREATE jugadores dentro del callback anterior
        connection.run(
          `
                CREATE TABLE jugadores AS 
                SELECT * FROM read_csv_auto('${rutaJugadores}', encoding='utf-8');
            `,
          (err4: Error | null) => {
            if (err4) {
              console.error("❌ Error ETL jugadores:", err4);
              return;
            }
            console.log(
              "✅ Tabla 'jugadores' estructurada e insertada con éxito.",
            );

            ejecutarCRUDLimpieza();
          },
        );
      },
    );
  });
});
```

---

## 🧹 Paso 3: Operaciones CRUD Analíticas (Saneamiento de Datos)

En los flujos de Data Analytics, los datos crudos extraídos de fuentes externas suelen contener inconsistencias que alteran las proyecciones estadísticas. En este paso aplicamos `UPDATE` y `DELETE` para limpiar el dataset antes de las agregaciones.

A diferencia de los motores OLTP orientados a filas, DuckDB aísla únicamente los vectores de las columnas afectadas, acelerando la depuración masiva.

> ⚠️ **Uso de `exec()` para DML:** En el binding Node.js de DuckDB, `connection.run()` está diseñado para DDL y queries que retornan datos. Para sentencias DML (`UPDATE`, `DELETE`, `INSERT`) se debe usar `connection.exec()`. Usar `run()` en un `UPDATE` produce un `Binder Error` aunque la columna exista.

Agrega la siguiente función `ejecutarCRUDLimpieza` al final de tu archivo `app.ts` para corregir datos nulos o inconsistentes en el dataset:

```typescript
// 2. Operaciones CRUD Analíticas
function ejecutarCRUDLimpieza(): void {
  console.log(
    "\n================================================================",
  );
  console.log(
    "🧹 FASE 2: Ejecutando Limpieza y Saneamiento (CRUD Analítico)...",
  );
  console.log(
    "================================================================",
  );

  // UPDATE con exec() — corrige el nombre sin tilde usando jugador_id como filtro
  connection.exec(
    `
        UPDATE jugadores 
        SET nombre = 'Kylian Mbappe' 
        WHERE jugador_id = 1 AND pais = 'Francia';
    `,
    (errUpd: Error | null) => {
      if (errUpd) {
        console.error("❌ Error en operación UPDATE:", errUpd);
        return;
      }
      console.log(
        "✅ Operación UPDATE completada con éxito sobre la columna 'nombre'.",
      );

      // DELETE dentro del callback del UPDATE para garantizar orden de ejecución
      connection.exec(
        `
            DELETE FROM jugadores 
            WHERE goles_clasificatoria IS NULL OR posicion = 'N/A';
        `,
        (errDel: Error | null) => {
          if (errDel) {
            console.error("❌ Error en operación DELETE analítica:", errDel);
            return;
          }
          console.log(
            "✅ Operación DELETE de depuración completada con éxito.",
          );

          ejecutarConsultasAnaliticas();
        },
      );
    },
  );
}
```

---

## 🏆 Paso 4: Consultas Analíticas (Proyecciones Estadísticas en Tiempo Real)

El núcleo estratégico del taller consiste en ejecutar consultas complejas con `ORDER BY`, `CAST` y `LIMIT` para responder en milisegundos las tres interrogantes de investigación, aprovechando el procesamiento vectorial de DuckDB.

Para finalizar la lógica de la aplicación, agrega la función `ejecutarConsultasAnaliticas` al final de tu archivo `app.ts`. Este bloque procesa los datos mediante ordenamientos y filtros para extraer las métricas clave:

```typescript
// 3. Consultas Analíticas
function ejecutarConsultasAnaliticas(): void {
  console.log(
    "\n================================================================",
  );
  console.log(
    "🏆 FASE 3: Ejecutando Consultas Complejas y Proyecciones OLAP...",
  );
  console.log(
    "================================================================",
  );

  // Query 1: Selección Potencial Ganadora — efectividad por ranking FIFA
  connection.all(
    `
        SELECT pais, confederacion, ranking_fifa_abril2026 AS ranking, goles_favor, 
               CAST((partidos_ganados * 100 / partidos_jugados_clasificatoria) AS INTEGER) AS efectividad
        FROM selecciones
        WHERE partidos_jugados_clasificatoria > 0
        ORDER BY ranking_fifa_abril2026 ASC
        LIMIT 5;
    `,
    (err: Error | null, rows: any[]) => {
      if (err) console.error("❌ Error en Consulta Analítica 1:", err);
      else
        console.log("⚽ Resultados de Proyección Colectiva (Top 5):\n", rows);
    },
  );

  // Query 2: Bota de Oro — máximo goleador entre delanteros
  connection.all(
    `
        SELECT nombre, pais, posicion, goles_clasificatoria 
        FROM jugadores
        WHERE posicion = 'Delantero'
        ORDER BY goles_clasificatoria DESC
        LIMIT 3;
    `,
    (err: Error | null, rows: any[]) => {
      if (err) console.error("❌ Error en Consulta Analítica 2:", err);
      else
        console.log(
          "\n🥇 Resultados de Proyección Bota de Oro (Top 3):\n",
          rows,
        );
    },
  );

  // Query 3: Guante de Oro — porteros con más vallas invictas y paradas
  connection.all(
    `
        SELECT nombre, pais, partidos_invicto, goles_recibidos_portero, paradas_portero
        FROM jugadores
        WHERE posicion = 'Portero'
        ORDER BY partidos_invicto DESC, paradas_portero DESC
        LIMIT 3;
    `,
    (err: Error | null, rows: any[]) => {
      if (err) console.error("❌ Error en Consulta Analítica 3:", err);
      else {
        console.log(
          "\n🧤 Resultados de Proyección Guante de Oro (Top 3):\n",
          rows,
        );
        console.log(
          "\n================================================================",
        );
        console.log(
          "✅ Taller evaluado con éxito. Infraestructura OLAP completada.",
        );
        console.log(
          "================================================================",
        );
      }
    },
  );
}
```

---

## ▶️ Ejecución

Con los CSV en la carpeta `data/` y el entorno configurado, ejecuta:

```bash
npx ts-node app.ts
```

La salida esperada en consola es la siguiente:

```
================================================================
📥 FASE 1: Iniciando Proceso de Ingesta Analítica (ETL)...
================================================================
✅ Tabla 'selecciones' estructurada e insertada con éxito.
✅ Tabla 'jugadores' estructurada e insertada con éxito.

================================================================
🧹 FASE 2: Ejecutando Limpieza y Saneamiento (CRUD Analítico)...
================================================================
✅ Operación UPDATE completada con éxito sobre la columna 'nombre'.
✅ Operación DELETE de depuración completada con éxito.

================================================================
🏆 FASE 3: Ejecutando Consultas Complejas y Proyecciones OLAP...
================================================================
⚽ Resultados de Proyección Colectiva (Top 5):
 [
   { pais: 'Francia',    confederacion: 'UEFA',     ranking: 1, goles_favor: 20, efectividad: 83 },
   { pais: 'España',     confederacion: 'UEFA',     ranking: 2, goles_favor: 17, efectividad: 83 },
   { pais: 'Argentina',  confederacion: 'CONMEBOL', ranking: 3, goles_favor: 31, efectividad: 67 },
   { pais: 'Inglaterra', confederacion: 'UEFA',     ranking: 4, goles_favor: 18, efectividad: 83 },
   { pais: 'Portugal',   confederacion: 'UEFA',     ranking: 5, goles_favor: 19, efectividad: 83 }
 ]

🥇 Resultados de Proyección Bota de Oro (Top 3):
 [
   { nombre: 'Erling Haaland',    pais: 'Noruega',        posicion: 'Delantero', goles_clasificatoria: 16 },
   { nombre: 'Lautaro Martínez',  pais: 'Argentina',      posicion: 'Delantero', goles_clasificatoria: 9  },
   { nombre: 'Chris Wood',        pais: 'Nueva Zelanda',  posicion: 'Delantero', goles_clasificatoria: 9  }
 ]

🧤 Resultados de Proyección Guante de Oro (Top 3):
 [
   { nombre: 'Antony Silva',      pais: 'Paraguay',   partidos_invicto: 10, goles_recibidos_portero: 12, paradas_portero: 34 },
   { nombre: 'Sergio Rochet',     pais: 'Uruguay',    partidos_invicto: 10, goles_recibidos_portero: 10, paradas_portero: 26 },
   { nombre: 'Emiliano Martínez', pais: 'Argentina',  partidos_invicto: 9,  goles_recibidos_portero: 10, paradas_portero: 42 }
 ]

================================================================
✅ Taller evaluado con éxito. Infraestructura OLAP completada.
================================================================
```
