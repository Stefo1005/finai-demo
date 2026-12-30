# FinAI: demo para validar

**Abrir la demo:** https://stefo1005.github.io/finai-demo/

App de finanzas personales para Perú. Lee los avisos que el BCP y Yape mandan por correo y responde tres preguntas: ¿cuánto tengo?, ¿cuánto puedo gastar al día? y ¿qué plata falta explicar?

> Todos los datos son inventados. La demo no se conecta a ningún banco ni correo, y lo que escribas se borra al recargar. FinAI no es un producto oficial del BCP ni de Yape.

![Inicio en modo normal, Inicio con letra grande y Mi plan](inicio.png)

## Qué se puede probar

- Inicio en modo normal y con letra grande
- Anotar saldo e ingresos
- Movimientos, filtros y categorías; marcar una transferencia como gasto
- [Últimos 12 meses](https://stefo1005.github.io/finai-demo/#ano): gasto por mes, por categoría y patrones que se repiten
- Día de cobro, pagos fijos y objetivo de ahorro
- "¿Puedo comprar algo?": simula una compra
- Enséñale a FinAI: ordenar todos los gastos de un comercio de una vez
- [Primera vez, sin datos](https://stefo1005.github.io/finai-demo/#vacio)

## Cómo se calcula

- **Saldo estimado** = último saldo anotado + entradas − salidas avisadas
- **Podrías gastar al día** = (saldo estimado − pagos fijos antes de cobrar − ahorro para el objetivo − reserva) ÷ días que faltan
- **Reserva** = promedio propio de plata por explicar, desde el último saldo hasta el próximo cobro. Necesita 14 días de historial
- **Plata por explicar** = saldo anterior + entradas − salidas avisadas − saldo nuevo

El saldo estimado es un máximo, porque no todos los pagos generan un aviso.

## Qué falta

IA conversacional, notificaciones, cuentas separadas por persona y uso en el celular con datos reales. El prototipo que sí lee correos funciona hoy solo en una PC y su código no está en este repositorio.
