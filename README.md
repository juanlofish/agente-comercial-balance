# Agente Comercial Balance

Agente interno de análisis comercial para la operación de venta en Mercado Libre de la cuenta BALANCEHOME. Uso propio, una sola cuenta, sin conexión de terceros.

## Qué hace

Automatiza el análisis diario que hoy se hace a mano: lee los datos de la operación con la API de Mercado Libre, calcula la rentabilidad real por producto y avisa cuándo algo necesita atención.

- Ingesta diaria de publicaciones, ventas y comisiones, visitas, conversión, stock en Full y métricas de publicidad como ACOS y ROAS.
- Rentabilidad real por producto: calcula el Recibís neto después de comisiones, costo fijo y envío, y lo compara contra el costo real.
- Optimización de precios y promociones: detecta contribución negativa y oportunidades de ajuste.
- Alertas y reportes diarios y mensuales al dueño por Telegram.

## Arquitectura

Mercado Libre API -> Ingesta en Python -> Supabase y PostgreSQL -> Lógica de reglas y cálculo -> Alertas por Telegram

Corre como tarea programada diaria en Oracle Cloud, en una instancia ARM Ampere A1. Autenticación OAuth 2.0 con la API de Mercado Libre.

## Alcance

Herramienta interna de un único vendedor para su propia cuenta. No gestiona cuentas de terceros ni expone datos a otros usuarios.

## Stack

Python, Supabase y PostgreSQL, Telegram Bot API, Oracle Cloud, Mercado Libre API.
