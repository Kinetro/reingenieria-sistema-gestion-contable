# Reingeniería de `SistemaGestionContable.jar`

Proyecto Java reconstruido a partir de `SistemaGestionContable.jar` mediante ingeniería inversa (JD-GUI 1.6.6) y corregido con reingeniería para solucionar los cinco errores de cálculo identificados.

## Errores corregidos

| Módulo | Clase y método | Error original | Corrección |
| :--- | :--- | :--- | :--- |
| Facturación | `contable.Facturacion.calcular` | Aplicaba IVA (15 %) sobre `subtotal` | Aplica IVA (15 %) sobre `baseImponible = subtotal - descuento` |
| Descuentos | `contable.Descuentos.calcular` | Sumaba el descuento (`+`) | Resta el descuento (`-`) |
| Nómina | `contable.Nomina.calcular` | Sumaba el aporte personal (`+`) | Resta el aporte personal (`-`) |
| Inventario | `contable.Inventario.calcular` | Sumaba las unidades vendidas (`+`) | Resta las unidades vendidas (`-`) |
| Utilidades | `contable.Utilidades.calcular` | Sumaba los gastos (`+`) | Resta los gastos (`-`) |

## Cómo abrir, compilar y ejecutar en Apache NetBeans

El proyecto usa la estructura estándar **Java with Maven** (compatible con Java 8+):

1. Abrir **Apache NetBeans**.
2. Seleccionar **File → Open Project...** y elegir la carpeta raíz del proyecto (contiene `pom.xml`).
3. Ejecutar **Clean and Build** para compilar y generar `target/SistemaGestionContable.jar`.
4. Ejecutar **Run Project (F6)** para abrir la aplicación (`contable.Main`).

## Compilación y ejecución desde consola

```bash
mvn clean package
java -jar dist/SistemaGestionContable.jar
```

## Resumen de pruebas

| Módulo | Entrada | Original | Corregido |
| :--- | :--- | ---: | ---: |
| Facturación | Subtotal `$500`, Desc. `$50` | `$525.00` | **`$517.50`** |
| Descuentos | Precio `$100`, Desc. `10 %` | `$110.00` | **`$90.00`** |
| Nómina | Sueldo `$600`, Aporte `$60` | `$660.00` | **`$540.00`** |
| Inventario | Stock `100`, Vendidas `20` | `120 unidades` | **`80 unidades`** |
| Utilidades | Ingresos `$1000`, Gastos `$400` | `$1400.00` | **`$600.00`** |
