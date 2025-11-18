# Equipos reacondicionados – Solución E2E TELCO

## Resumen ejecutivo
Proyecto para diseñar e implementar una solución sistémica de punta a punta (E2E) para la modalidad de equipos reacondicionados en TELCO, asegurando consistencia desde la provisión hasta la información reflejada en la boleta.

## Contexto
- Empresa: TELCO (anonimizada)
- Dominio: equipos reacondicionados (venta/arriendo)
- Sistemas involucrados (referenciales): RA (BSCS), FrontEnd de ventas, eBS, provisión/logística.

## Objetivo
Habilitar la modalidad de equipos reacondicionados mediante una solución E2E que:
- Homologue y clasifique correctamente los equipos.
- Permita su gestión comercial bajo condiciones específicas.
- Asegure que las boletas reflejen correctamente los cargos asociados.

## Alcance
- Definición de reglas de negocio para equipos reacondicionados.
- Ajustes y automatización en sistemas core (RA/BSCS y relacionados).
- Validaciones integrales E2E (provisión → facturación).

## 📚 Artefactos incluidos

📁 `/diagrams`  
- [`arquitectura-equipos-reacondicionados.mmd`](./diagrams/arquitectura-equipos-reacondicionados.mmd): arquitectura E2E (provisión → RA/BSCS → MAC/eBS → facturación).  
- [`flujo-equipos-reacondicionados.mmd`](./diagrams/flujo-equipos-reacondicionados.mmd): flujo funcional completo (clasificación → reglas comerciales → actualización sistémica → boleta).

📁 `/docs`  
- [`kpis.md`](./docs/kpis.md): definiciones TTGL/TTV y KPIs de procesamiento E2E.  
- [`guia-express.md`](./docs/guia-express.md): narrativa ejecutiva del caso reacondicionados.

📁 `/uat`  
- [`plan-uat.md`](./uat/plan-uat.md): escenarios críticos y validación E2E (provisión → boleta).  
- [`checklist-go-no-go.md`](./uat/checklist-go-no-go.md): criterios mínimos para liberar la modalidad reacondicionados.

*(No se incluyen bitácoras internas ni datos sensibles; caso adaptado para portafolio profesional.)*

## Nota de confidencialidad
Este repositorio forma parte de un portafolio profesional. Los nombres de la empresa y sistemas han sido anonimizados bajo el alias **TELCO** y no contiene información sensible ni datos reales de clientes.
