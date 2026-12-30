# FinAI: demo para validar

**Abrir la demo:** https://stefo1005.github.io/finai-demo/

App de finanzas personales para Perú. Lee los avisos que el BCP y Yape mandan por correo y responde tres preguntas: ¿cuánto tengo?, ¿cuánto puedo gastar al día? y ¿qué plata falta explicar?

> Todos los datos son inventados. La demo no se conecta a ningún banco ni correo, y lo que escribas se borra al recargar. FinAI no es un producto oficial del BCP ni de Yape.

![Inicio en modo normal y simple](inicio.png)

## Qué se puede probar

- Inicio en modo normal y con letra grande
- Anotar saldo e ingresos
- Movimientos, filtros y categorías; marcar una transferencia como gasto
- Día de cobro y pagos fijos
- [Primera vez, sin datos](https://stefo1005.github.io/finai-demo/#vacio)

## Cómo se calcula

- **Saldo estimado** = último saldo anotado + entradas − salidas avisadas
- **Puedes gastar al día** = (saldo estimado − pagos fijos antes de cobrar) ÷ días que faltan
- **Plata por explicar** = saldo anterior + entradas − salidas avisadas − saldo nuevo

El saldo estimado es un máximo, porque no todos los pagos generan un aviso.

## Qué falta

IA, metas, alertas, resumen semanal, cuentas separadas por persona y uso en el celular con datos reales. El prototipo que sí lee correos funciona hoy solo en una PC y su código no está en este repositorio.
