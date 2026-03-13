# Cubaclick — Control de Pedidos y Comprobantes (App local)

Esta es una mini-app que funciona **sin internet** en tu navegador (Chrome / Safari).
Guarda tus datos en el dispositivo usando LocalStorage.

## Cómo usarla
1. Abre `index.html` (doble click).
2. Ve a **📦 Productos** y registra tus productos con precios.
3. Ve a **🧾 Nuevo pedido**:
   - Fecha, número de pedido, cliente, entregar a
   - Agrega productos y cantidades
   - Marca si **tiene** o **no** comprobante
4. Si pones **No**, el pedido se va a **🚫 Comprobante ausente** (en rojo).
   Cuando tengas el comprobante, entra al pedido y pulsa **Poner SÍ**.

## Resumen por día
En **📊 Resumen** eliges la fecha y verás:
- Lista: #pedido = total (sí/no)
- Total del día
- Total de comprobantes ausentes

## Respaldo
En **⬇️ Respaldo** puedes:
- Exportar a JSON (para guardar copia o mover a otro teléfono/PC)
- Importar un JSON (reemplaza todo)
- Borrar todo (reset)

> Si quieres que esto sea una app instalable tipo icono en el teléfono (PWA) también te lo preparo.
