# Auditoría y depuración CSS — Ejercicio 5

**Entrega:** `index.html`, `estilos.css` corregido, captura de pantalla y este resumen.

---

## Errores detectados y soluciones

1. **Variable mal referenciada (`header`):**  
   Faltaba el doble guion en `padding: var(espaciado);`, por lo que el navegador ignoraba el relleno. Se corrigió a `var(--espaciado)` y se aplicó en el resto de bloques para mantener coherencia.

2. **Modelo de cajas y alineación (`.tarjeta`):**  
   Con `box-sizing: content-box`, el `padding` y el `border` se sumaban al `30%` de ancho y descolocaban las tarjetas. Se cambió a `box-sizing: border-box` y se ajustaron anchos y espacios para alinear las tres en una fila.

3. **Cascada de estilos (`.precio`):**  
   Había una regla duplicada al final con `color: green;` que sobrescribía `var(--color-secundario)` por orden de aparición. Se eliminó esa regla sin usar `!important`.

4. **Validación W3C:**  
   Tras corregir la sintaxis de `var(--espaciado)` y limpiar las reglas repetidas, se validó la hoja de estilos sin errores.