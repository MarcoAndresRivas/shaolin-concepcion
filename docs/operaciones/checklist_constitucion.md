# CHECKLIST CONSTITUCIÓN Y PUESTA EN MARCHA — SHAOLIN GUAN MANAGEMENT SpA
## Estado: {{ESTADO_GLOBAL}} | Responsable General: Marco Andrés Rivas Molina (GG)

---

### FASE 1: CONSTITUCIÓN LEGAL (Semanas 1-3)

| # | Tarea | Responsable | Plazo | Estado | Comentarios / Dependencias |
|---|-------|-------------|-------|--------|----------------------------|
| 1.1 | Definir nombre definitivo SpA (verificar disponibilidad) | Marco | Día 1 | ☐ | "Shaolin Guan Management SpA" / "Shaolin Guan Chile SpA" / Otro |
| 1.2 | Redactar Estatutos (basado en Doc 1) + Pacto Accionistas (Doc 2) | Marco + Abogado | Semana 1 | ☐ | Abogado revisa cláusulas veto, tag/drag, no competencia |
| 1.3 | Firmar Pacto de Accionistas (privado, previo notaría) | 4 Socios | Semana 1 | ☐ | Todos leen, entienden, firman. Testigos 2. |
| 1.4 | Constitución Notarial (Escritura Pública) | Abogado + 4 Socios | Semana 2 | ☐ | Requiere: Poderes si alguien no asiste, Certificado vigencia socios |
| 1.5 | Publicación Extracto Diario Oficial | Abogado | Semana 2 | ☐ | Dentro 60 días desde escritura. Costo ~$80.000 |
| 1.6 | Inscripción Conservador Bienes Raíces (CBR) | Abogado | Semana 2 | ☐ | Comercio de la comuna. Costo ~$30.000 |
| 1.7 | Obtención RUT SpA (SII) | Contador | Semana 2 | ☐ | Inicio actividades: "Gestión deportiva/cultural", "Comercio al por mayor/menor", "Servicios informáticos" |
| 1.8 | Opción Régimen Pro Pyme General (Art. 14 D) | Contador | Semana 2 | ☐ | Irrevocable. Ventaja: 25% impuesto (vs 27%), atributo tributario, contabilidad simplificada opcional |
| 1.9 | Apertura Cuenta Corriente Banco (SpA) | Marco + Contador | Semana 3 | ☐ | Requiere: RUT, Escritura, Poder GG, Certificado vigencia. Banco: {{BANCO_ELEGIDO}} |
| 1.10 | Contratar Contador (Part-time / Mensual) | Marco | Semana 3 | ☐ | Honorarios: $45-70k/mes. Debe conocer Pro Pyme, SpA, Clubes deportivos |
| 1.11 | Contratar Seguros: RC Profesional, D&O, Key-Man (Marco $200M) | Marco | Semana 3 | ☐ | Cotizar 3 corredoras. Costo estimado total: $1.5-2.5M/año |

---

### FASE 2: CONTRATOS BASE (Semanas 2-4)

| # | Tarea | Responsable | Plazo | Estado | Comentarios |
|---|-------|-------------|-------|--------|-------------|
| 2.1 | Contrato Marco Club ↔ SpA (Doc 3) — Firmar | Shifu José C. (Club) + Marco (SpA) | Semana 2 | ☐ | Fee base 38%, Fee eventos 18%, Fee merch 15%, Setup sede $4M, Royalty 8% |
| 2.2 | Contratos Laborales 4 Socios (Indefinidos, Full-time) | Marco + Contador | Semana 3 | ☐ | Sueldos base acordados, Variables definidas, Cotizaciones 1.7x, Cláusulas confidencialidad, no competencia, IP |
| 2.3 | Contratos Monitores (Boletas Club) | Shifu José C. + Marco | Semana 3 | ☐ | $12-18k/hr líquida, Por bloque horario, Sin subordinación |
| 2.4 | Contratos Proveedores Críticos (Audiovisual, Intérprete, Agencia China, Legal) | Franco/Benja/Maxi | Semana 4 | ☐ | Migrar de personas naturales a SpA. Factura exenta/boleta. |
| 2.5 | Licencia Marca "Shaolin Guan Chile" (Club ↔ SpA ↔ Franquiciados) | Abogado + Marco | Semana 4 | ☐ | Definir titularidad (recomendado: SpA). Registro INAPI clases 25, 28, 41, 43 |
| 2.6 | Cesión IP Plataforma/Software a SpA | Marco (como desarrollador/constructor) | Semana 3 | ☐ | Documento cesión derechos autor + marca "Shaolin Chile" |

---

### FASE 3: OPERACIÓN Y TECNOLOGÍA (Semanas 3-6)

| # | Tarea | Responsable | Plazo | Estado | Comentarios |
|---|-------|-------------|-------|--------|-------------|
| 3.1 | Multi-tenancy Backend (sede_id en todas las tablas) | Dev (Marco/Equipo) | Semana 4 | ☐ | Migración BD, Tests, Deploy staging |
| 3.2 | Portal Super-Admin SpA (Vista consolidada multi-sede) | Dev | Semana 5 | ☐ | KPIs consolidados, Gestión sedes, Facturación automática Fee Base |
| 3.3 | Automatización Facturación Fee Base (Mensual Días 1-5) | Dev + Contador | Semana 5 | ☐ | Cálculo Ingresos Netos Club → Factura SpA → Email + Registro contable |
| 3.4 | Dashboard KPIs Consolidado (Club + SpA) | Marco + Dev | Semana 5 | ☐ | Métricas Doc 5, Alertas automáticas, Acceso Consejo |
| 3.5 | Kit Despliegue Nueva Sede (Script BD, Config, Onboarding) | Dev + Franco/Benja | Semana 6 | ☐ | Checklist: Sede, Disciplinas, Horarios, Instructores, Alumnos, Pagos, Web |
| 3.6 | Documentación API Franquiciados (Sandbox + Docs) | Dev | Semana 6 | ☐ | Solo lectura horarios, Escritura reservas, Auth JWT, Rate limiting |

---

### FASE 4: EXPANSIÓN Y ESCALADA (Mes 1-6)

| # | Tarea | Responsable | Plazo | Estado | Comentarios |
|---|-------|-------------|-------|--------|-------------|
| 4.1 | Reunión HQ Argentina (Validar modelo, Obtener manuales, Kits marca) | Marco + Shifu José C. | Mes 1 | ☐ | Agenda: Programa técnico, Exámenes, Seminarios, Viajes, Franquicias, Marca |
| **4.2** | **Scouting Sede San Marcos (Concepción Norte/Sur)** | **Benjamín + Maxi** | **Mes 1** | ☐ | **Criterios: Densidad población, Competencia, Arriendo <$1.5M/m², Transporte, 200m²+** |
| **4.3** | **LOI Sede San Marcos Firmado + Fee Setup Pagado** | **Benjamín + Marco** | **Mes 1** | ☐ | **Fee Setup $4M + Royalty 8% 3 años. Contrato tipo sede propia listo.** |
| 4.4 | Scouting Sedes: Santiago, Viña del Mar, Talca, Concepción Norte | Maxi + Franco/Benja | Mes 1-2 | ☐ | Criterios: Densidad población, Competencia, Arriendo <$1.5M/m², Acceso transporte |
| 4.5 | LOI Primera Franquicia / Sede Licenciada (Santiago objetivo) | Maxi + Marco | Mes 2 | ☐ | Fee Setup $4M + Royalty 8% 3 años. Contrato tipo franquicia listo. |
| **4.6** | **Sede San Marcos — Fit-out Completo (Tatami, Equip, Tech, Branding)** | **Benjamín (Lead) + Franco** | **Mes 2** | ☐ | **Obras, tatami 100m², equipamiento, red, cámaras, POS, señalética, inauguración** |
| 4.7 | Lanzamiento E-commerce Merch (SpA 100%) | Maxi + Dev | Mes 2 | ☐ | Shopify/WooCommerce integrado plataforma. Stock inicial $2M. |
| **4.8** | **Sede San Marcos — Apertura + Primeros Alumnos (20+)** | **Benjamín (Leader)** | **Mes 3** | ☐ | **Clases activas, horarios definidos, instructor jefe (Benjamín), marketing local** |
| 4.9 | Primer Seminario "Estilo China" Q2 2027 (Producción SpA) | Franco/Benja + Maxi | Mes 3 | ☐ | Presupuesto $3M, Meta 30 asistentes, Margen >25%. Grabación para producto digital. |
| 4.10 | Sistema Grados/Exámenes 2027 (Calendario + Certificación Duanpin) | Shifu José C. + Marco | Mes 1 | ☐ | 3 exámenes/año. Fee examen 30% Shifu / 20% Benja (según manual gobernanza). |
| **4.11** | **Sede San Marcos — Break-even Mes 6 (Transición 100% SpA)** | **Benjamín + Marco + Contador** | **Mes 6-9** | ☐ | **Ingresos netos >$8M/mes x3 meses → Autonomía operativa total SpA** |

---

### FASE 5: GOBERNANZA Y REPORTING (Continuo)

| # | Tarea | Responsable | Frecuencia | Estado | Comentarios |
|---|-------|-------------|------------|--------|-------------|
| 5.1 | Cierre Mensual Club + SpA (Días 1-5) | Marco + Contador | Mensual | ☐ | Conciliación, Fee Base, Facturación, KPIs, Dashboard actualizado |
| 5.2 | Junta Consejo Operativo (Día 10) | Marco, Franco, Benja, Maxi, Shifu José C. | Mensual | ☐ | Revisión Dashboard, Decisiones, OKRs, Riesgos |
| 5.3 | Consejo Superior (Trimestral) | Consejo + Marco | Trimestral | ☐ | Estrategia, Presupuesto, Expansión, Linaje |
| 5.4 | Asamblea Socios SpA (Anual + Extraordinarias) | 4 Socios | Anual | ☐ | Aprobación balances, Dividendos, Modificaciones pacto |
| 5.5 | Auditoría Externa Anual | Auditor + Contador | Anual | ☐ | Requerido para Pro Pyme si ingresos > UF 50.000 |
| 5.6 | Revisión y Actualización Pacto Accionistas | 4 Socios + Abogado | Anual / Evento material | ☐ | Cambios % participación, nuevos socios, salida, estrategia |
| 5.7 | Renovación Seguros y Pólizas | Marco | Anual | ☐ | RC Profesional, D&O, Key-Man, Sede, Eventos |
| 5.8 | Declaración Jurada Anual (SII, CMF si aplica) | Contador | Anual (Abril) | ☐ | F22, F29, Balances, Atributos tributarios |
| 5.9 | Backup y Test Recuperación Datos (Plataforma + Contabilidad) | Benjamín + Contador | Trimestral | ☐ | RTO < 4h, RPO < 1h. Documentar prueba. |
| 5.10 | Capacitación Equipo (Primeros auxilios, RGPD, Prevención lavado activos, Metodología) | Franco/Benja + Shifu José C. | Semestral | ☐ | Certificados vigentes. Registro asistencia. |

---

### FASE 6: HITOS CLAVE 2027 (MILESTONES)

| Hito | Fecha Límite | Responsable | Criterio de Éxito | Estado |
|------|--------------|-------------|-------------------|--------|
| **H0: Constitución SpA + Pacto Firmado** | Semana 3 | Marco + Abogado | RUT vigente, Cuenta banco, Estatutos protocolizados | ☐ |
| **H1: Contrato Club↔SpA Firmado + Fee Base Activo** | Semana 4 | Marco + Shifu José C. | Primera factura Fee Base emitida Mes 1 | ☐ |
| **H2: Multi-tenancy + Super-Admin Live** | Semana 6 | Dev | 2+ sedes operando en plataforma, Dashboard consolidado | ☐ |
| **H3: Reunión HQ Argentina Completada** | Mes 1 | Marco + Shifu José C. | Manuales técnicos, Kit marca, Calendario 2027 acordados | ☐ |
| **H4: Tienda SpA Live `tienda.shaolinchile.cl`** | Mes 2 | Marco (configura) → Maxi (opera) | Shopify + Transbank + Stock consignado + Primeras ventas | ☐ |
| **H5: Primera Franquicia / Sede Licenciada LOI Firmado** | Mes 2 | Maxi + Marco | LOI vinculante, Fee Setup pagado, Onboarding iniciado | ☐ |
| **H6: Primer Seminario "Estilo China" Ejecutado** | Mes 3 | Franco/Benja + Maxi | 30+ asistentes, Margen >25%, Contenido grabado | ☐ |
| **H7: Break-even SpA (EBITDA ≥ 0)** | Mes 6-9 | Marco + Contador | 3 meses consecutivos EBITDA positivo | ☐ |
| **H8: Sede San Marcos — Scouting + LOI Firmado** | Mes 1 | Benjamín + Maxi | Ubicación confirmada, LOI firmado, Fee Setup pagado | ☐ |
| **H9: Sede San Marcos — Fit-out Completado** | Mes 2 | Benjamín (Lead) + Franco | Tatami, equipamiento, tech, branding listo para apertura | ☐ |
| **H10: Sede San Marcos — Apertura + Primeros Alumnos** | Mes 3 | Benjamín (Leader) | Clases activas, 20+ alumnos, horarios definidos | ☐ |
| **H11: Sede San Marcos — Break-even Mes 6** | Mes 6-9 | Benjamín + Marco + Contador | Ingresos netos >$8M/mes x3 meses → Transición 100% SpA | ☐ |
| **H12: 200 Alumnos Totales Ecosistema (Todas Sedes)** | Dic 2027 | Todo el equipo | Activos, pagando, NPS >50 | ☐ |
| **H13: Pipeline Expansión 2028: 3+ LOIs / 2 Sedes Confirmadas** | Dic 2027 | Maxi + Marco | Contratos tipo listos, Capital reservado | ☐ |

---

### PRESUPUESTO SETUP INICIAL (Estimado CLP)

| Concepto | Monto | Fuente Financiamiento |
|----------|-------|----------------------|
| Constitución notarial + publicación + CBR | $300.000 | Aportes socios / Cuenta corriente |
| Capital trabajo 3 meses (sueldos 4 + overhead) | $18M - $22M | Aportes socios / Préstamo Club sin interés |
| Setup tech multi-sede (dev, hosting, dominio) | $2M - $3M | Aportes socios |
| Marketing lanzamiento / kit marca | $1.5M - $2M | Aportes socios |
| Setup tienda Shopify (tema, apps, Transbank, migración) | $2.2M - $2.7M | Capital SpA |
| Stock inicial consignado Club | $800k - $1.2M | SpA financia (COGS ~40% PVP) |
| **TOTAL** | **~$25M - $31M** | **Ver estructura aportes abajo** |

---

### ESTRUCTURA APORTES SOCIOS (Según % Participación)

| Socio | % | Aporte Estimado (si $27M total) |
|-------|---|----------------------------------|
| Marco | 40% | $10.8M |
| Franco | 20% | $5.4M |
| Benjamín | 20% | $5.4M |
| Maxi | 20% | $5.4M |

> **Alternativa recomendada:** SpA nace con **capital mínimo ($1.000)** y los socios **prestan dinero (cuenta corriente socios)** con interés mercado. Más flexible tributariamente. Decide con contador.

---

### VARIABLES CRÍTICAS PARA DEFINIR ESTA SEMANA

| Variable | Decisión Requerida | Dónde Se Usa |
|----------|-------------------|--------------|
| Nombre SpA definitivo | Verificar disponibilidad + registrar | Estatutos, Pacto, Contratos, Banco, SII |
| RUTs 4 socios | Completar en todos los docs | Estatutos, Pacto, Contratos Laborales |
| Sueldos base 4 socios | Acordar + firmar anexo pacto | Pacto, Contratos Laborales, Presupuesto |
| Abogado societario | Mandato + honorarios | Constitución, Pacto, Contratos, Marca |
| Contador | Mandato + honorarios | RUT, Pro Pyme, Contabilidad, Sueldos |
| Banco | Cuenta corriente empresa | Operación SpA |
| Titularidad Marca | SpA vs Club | INAPI, Contrato Club↔SpA, Anexo Merch |
| Fecha inicio operaciones | Para contratos y fee base | Contrato Marco, Facturación |

---
**VERSIÓN:** 1.0 — {{FECHA_CHECKLIST}}  
**PRÓXIMA REVISIÓN:** Daily Standup / Consejo Operativo