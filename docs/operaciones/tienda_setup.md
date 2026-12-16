# TIENDA SpA — SETUP Y OPERACIÓN `tienda.shaolinchile.cl`
## Guía completa para configuración, migración y operación día a día

**Versión:** 1.0  
**Fecha:** 2025-01-15  
**Responsable Setup:** Marco Andrés Rivas Molina (configuración inicial)  
**Responsable Operación:** Maxi (Director Comercial)  
**Plataforma:** Shopify Plan Basic ($29 USD/mes)  
**Dominio:** `tienda.shaolinchile.cl` (CNAME → shops.myshopify.com)

---

## 1. ARQUITECTURA TIENDA

```
┌─────────────────────────────────────────────────────────────────┐
│                    SHAOLIN GUAN MANAGEMENT SpA                  │
│                      tienda.shaolinchile.cl                     │
│                        (Shopify SaaS)                           │
└─────────────────────────────────────────────────────────────────┘
                              │
              ┌───────────────┼───────────────┐
              ▼               ▼               ▼
    ┌─────────────────┐ ┌──────────────┐ ┌──────────────────┐
    │   CANAL WEB     │ │  CANAL CLUB  │ │   CANAL B2B      │
    │   (100% SpA)    │ │ (Consignación│ │  (Colegios/Empr.)│
    │                 │ │  15% Fee)    │ │                  │
    │ • Shopify Admin │ │ • Stock en   │ │ • Precios lista  │
    │ • Transbank     │ │   recepción  │ │ • Factura SpA    │
    │ • Envíos        │ │ • Registro   │ │ • Descuento vol. │
    │ • Devoluciones  │ │   semanal    │ │ • Envío directo  │
    └─────────────────┘ └──────────────┘ └──────────────────┘
                              │
                              ▼
                    ┌─────────────────────────┐
                    │   MULTI-LOCATION STOCK  │
                    │  (Shopify Locations)    │
                    ├─────────────────────────┤
                    │ • Club Concepción       │
                    │ • Sede San Marcos       │
                    │ • Bodega Central SpA    │
                    │ • Futuras Sedes         │
                    └─────────────────────────┘
```

---

## 2. CHECKLIST SETUP INICIAL (2 SEMANAS)

### SEMANA 1: CONFIGURACIÓN CORE

| Día | Tarea | Responsable | Detalle / Comando | Estado |
|-----|-------|-------------|-------------------|--------|
| **Lunes** | Crear trial Shopify 14 días | Marco | `tienda-shaolin.myshopify.com` → Email gestion@shaolinguan.cl | ☐ |
| **Lunes** | Exportar CSV productos web actual | Dev | `scripts/export_products_csv.py` → `products_export_YYYYMMDD.csv` | ☐ |
| **Martes** | Importar CSV a Shopify | Marco | Admin → Products → Import → Revisar 100% fichas (fotos, SKU, variantes, pesos) | ☐ |
| **Martes** | Configurar Colecciones | Marco | Colecciones: "Indumentaria", "Equipamiento", "Accesorios", "Digital", "Packs" | ☐ |
| **Miércoles** | Configurar Transbank Webpay Plus | Marco + Contador | Apps → Transbank Webpay Plus → Credenciales SpA RUT + Certificado SSL | ☐ |
| **Miércoles** | Configurar Mercado Pago (puente) | Marco | Apps → Mercado Pago Checkout → Activar Webpay + Tarjetas + Efectivo | ☐ |
| **Jueves** | Configurar Envíos | Marco | Settings → Shipping → Starken/Chilexpress/Correos + **Local Pickup: Sede Concepción** | ☐ |
| **Jueves** | Configurar Impuestos | Marco | Settings → Taxes → Chile → IVA 19% incluido en precios | ☐ |
| **Viernes** | Tema Visual: Dawn + Branding | Marco + Dev | Theme → Dawn (gratis) → Customize: Colores #1a1a2e / #c9a84c, Logo, Tipografía | ☐ |
| **Sáb/Dom** | **QA COMPLETO** | Marco | Compra test $1 → Pago → Orden → Email → Envío test → Devolución → Checklist firmado | ☐ |

### SEMANA 2: LANZAMIENTO Y OPERACIÓN

| Día | Tarea | Responsable | Detalle | Estado |
|-----|-------|-------------|---------|--------|
| **Lunes** | Configurar Dominio `tienda.shaolinchile.cl` | Dev | DNS: CNAME `tienda` → `shops.myshopify.com` → SSL automático | ☐ |
| **Martes** | Apps Clave | Marco | **Klaviyo** (email), **Judge.me** (reviews), **Stock Sync** (multi-sede), **B2B/Wholesale** (colegios) | ☐ |
| **Miércoles** | **Stock Consignado Club Concepción** | Maxi + Franco/Benja | Location "Club Concepción" → Asignar 20-30 und top-sellers (poleras, pantalones, guantes) | ☐ |
| **Miércoles** | **Configurar Location "Sede San Marcos" (Preparación)** | Maxi + Benjamín | Settings → Locations → Add "Sede San Marcos" → Stock 0 (se llena en Mes 2-3) | ☐ |
| **Miércoles** | Hoja Conciliación Semanal | Maxi | Google Sheet compartido: SKU, Cantidad, Precio, Total, Fecha, Responsable recepción, **Location** | ☐ |
| **Jueves** | **Desactivar Carrito Web Club** | Dev | Quitar botones "Comprar" → Banner "Tienda oficial: tienda.shaolinchile.cl" + Redirección 301 | ☐ |
| **Viernes** | **Comunicación Lanzamiento** | Maxi | Email + WhatsApp + Story IG + Anuncio clase: "Nueva tienda, mismos precios, mejor envío" | ☐ |
| **Sábado** | **Primera Factura Fee Merch 15%** | Maxi + Contador | Ventas Location "Club Concepción" → Reporte → Fee 15% → Factura Exenta Club | ☐ |

---

## 3. ESTRUCTURA PRODUCTOS (CSV TEMPLATE)

```csv
Handle,Title,Body (HTML),Vendor,Product Category,Type,Tags,Published,Option1 Name,Option1 Value,Option2 Name,Option2 Value,Option3 Name,Option3 Value,Variant SKU,Variant Grams,Variant Inventory Tracker,Variant Inventory Qty,Variant Inventory Policy,Variant Fulfillment Service,Variant Price,Variant Compare At Price,Variant Requires Shipping,Variant Taxable,Variant Barcode,Image Src,Image Position,Image Alt Text,Gift Card,SEO Title,SEO Description,Google Shopping / Google Product Category,Google Shopping / Gender,Google Shopping / Age Group,Google Shopping / MPN,Google Shopping / AdWords Grouping,Google Shopping / AdWords Labels,Google Shopping / Condition,Google Shopping / Custom Product,Google Shopping / Custom Label 0,Google Shopping / Custom Label 1,Google Shopping / Custom Label 2,Google Shopping / Custom Label 3,Google Shopping / Custom Label 4,Variant Image,Variant Weight Unit,Variant Tax Code,Cost per item,Included / United States,Price / United States,Compare At Price / United States,Included / International,Price / International,Compare At Price / International
polera-negra,Polera Entrenamiento Negra,"<p>Polera oficial Shaolin Guan Chile. 100% algodón, corte deportivo.</p>",Shaolin Guan Chile,Apparel & Accessories > Clothing > Shirts & Tops,Indumentaria,"entrenamiento,oficial,algodon",TRUE,Talla,S,Color,Negro,,,POL-NEG-S,200,shopify,20,deny,manual,24990,,TRUE,TRUE,,https://cdn.shopify.com/s/files/1/.../polera-negra.jpg,1,Polera negra entrenamiento,FALSE,Polera Entrenamiento Negra - Shaolin Guan Chile,Polera oficial de entrenamiento Shaolin Guan Chile. 100% algodón.,Apparel & Accessories > Clothing > Shirts & Tops,Unisex,Adult,,,,,new,,,,,,kg,,8000,TRUE,,FALSE,,
polera-negra,Polera Entrenamiento Negra,,,,,,,,Talla,M,Color,Negro,,,POL-NEG-M,220,shopify,25,deny,manual,24990,,TRUE,TRUE,,https://cdn.shopify.com/s/files/1/.../polera-negra.jpg,1,,FALSE,,,,,,,,,,,,,,,kg,,8000,TRUE,,FALSE,,
polera-negra,Polera Entrenamiento Negra,,,,,,,,Talla,L,Color,Negro,,,POL-NEG-L,240,shopify,20,deny,manual,24990,,TRUE,TRUE,,https://cdn.shopify.com/s/files/1/.../polera-negra.jpg,1,,FALSE,,,,,,,,,,,,,,,kg,,8000,TRUE,,FALSE,,
pantalon-negro,Pantalón Entrenamiento Negro,"<p>Pantalón oficial. Tela stretch, cintura elástica, bolsillos laterales.</p>",Shaolin Guan Chile,Apparel & Accessories > Clothing > Pants,Indumentaria,"entrenamiento,oficial,stretch",TRUE,Talla,S,Color,Negro,,,PANT-NEG-S,300,shopify,15,deny,manual,32990,,TRUE,TRUE,,https://cdn.shopify.com/s/files/1/.../pantalon-negro.jpg,1,Pantalón negro entrenamiento,FALSE,Pantalón Entrenamiento Negro - Shaolin Guan Chile,Pantalón oficial de entrenamiento Shaolin Guan Chile. Tela stretch.,Apparel & Accessories > Clothing > Pants,Unisex,Adult,,,,,new,,,,,,kg,,12000,TRUE,,FALSE,,
guantes-entrenamiento,Guantes Entrenamiento (Par),"<p>Guantes de cuero sintético, relleno EVA, cierre velcro. Talla única.</p>",Shaolin Guan Chile,Sports & Outdoors > Martial Arts > Boxing Gloves,Equipamiento,"entrenamiento,guantes,sanda",TRUE,,,,GUANT-ENT-UNI,400,shopify,30,deny,manual,18990,,TRUE,TRUE,,https://cdn.shopify.com/s/files/1/.../guantes.jpg,1,Guantes entrenamiento,FALSE,Guantes Entrenamiento - Shaolin Guan Chile,Guantes de entrenamiento para Sanda/Kung Fu. Cuero sintético, relleno EVA.,Sports & Outdoors > Martial Arts > Boxing Gloves,Unisex,Adult,,,,,new,,,,,,kg,,7000,TRUE,,FALSE,,
vendas-boxeo,Vendas Boxeo 4.5m (Par),"<p>Vendas elásticas 4.5m, cierre velcro, color negro/blanco/rojo.</p>",Shaolin Guan Chile,Sports & Outdoors > Martial Arts > Hand Wraps,Accesorios,"entrenamiento,vendas,boxeo,sanda",TRUE,Color,Negro,,,VEND-NEG-450,100,shopify,50,deny,manual,5990,,TRUE,TRUE,,https://cdn.shopify.com/s/files/1/.../vendas.jpg,1,Vendas negras,FALSE,Vendas Boxeo 4.5m - Shaolin Guan Chile,Vendas elásticas 4.5m para protección manos y muñecas.,Sports & Outdoors > Martial Arts > Hand Wraps,Unisex,Adult,,,,,new,,,,,,kg,,2000,TRUE,,FALSE,,
botella-termica,Botella Térmica Shaolin 750ml,"<p>Botella acero inoxidable, doble pared, mantiene frío 24h / calor 12h. Logo grabado láser.</p>",Shaolin Guan Chile,Home & Garden > Kitchen & Dining > Drinkware,Accesorios,"accesorios,botella,termica,logo",TRUE,Color,Negro,,,BOT-TER-NEG,350,shopify,25,deny,manual,14990,,TRUE,TRUE,,https://cdn.shopify.com/s/files/1/.../botella.jpg,1,Botella térmica negra,FALSE,Botella Térmica Shaolin 750ml,Botella térmica oficial Shaolin Guan Chile. Acero inoxidable, logo láser.,Home & Garden > Kitchen & Dining > Drinkware,Unisex,Adult,,,,,new,,,,,,kg,,5000,TRUE,,FALSE,,
```

> **Campos clave:** `Handle` (URL única), `Variant SKU` (código interno), `Variant Grams` (peso para envío), `Variant Inventory Qty` (stock), `Variant Price` (CLP sin decimales), `Image Src` (URL foto).

---

## 4. SKUs CONSIGNADOS CLUB (INICIAL — 20-30 Unidades por Sede)

### Club Concepción (Semana 2)
| SKU | Producto | Tallas/Variantes | Cantidad Inicial | Precio Venta | COGS Estimado | Margen |
|-----|----------|------------------|------------------|--------------|---------------|--------|
| POL-NEG-S/M/L/XL | Polera Negra | S, M, L, XL | 5 c/u (20 total) | $24.990 | $10.000 | 60% |
| POL-BLA-S/M/L/XL | Polera Blanca | S, M, L, XL | 3 c/u (12 total) | $24.990 | $10.000 | 60% |
| PANT-NEG-S/M/L | Pantalón Negro | S, M, L | 4 c/u (12 total) | $32.990 | $13.000 | 60% |
| GUANT-ENT-UNI | Guantes Entrenamiento | Única | 10 pares | $18.990 | $7.500 | 60% |
| VEND-NEG/ROJ/BLA-450 | Vendas 4.5m | Negro, Rojo, Blanco | 10 c/u (30 total) | $5.990 | $2.000 | 66% |
| BOT-TER-NEG | Botella Térmica 750ml | Negro | 8 und | $14.990 | $5.500 | 63% |
| **TOTAL CONCEPCIÓN** | | | **~92 unidades** | | **Inversión COGS ~$650k** | |

### Sede San Marcos (Mes 2-3 — Post Apertura)
| SKU | Producto | Tallas/Variantes | Cantidad Inicial | Precio Venta | COGS Estimado | Margen |
|-----|----------|------------------|------------------|--------------|---------------|--------|
| POL-NEG-S/M/L/XL | Polera Negra | S, M, L, XL | 3 c/u (12 total) | $24.990 | $10.000 | 60% |
| POL-BLA-S/M/L/XL | Polera Blanca | S, M, L, XL | 2 c/u (8 total) | $24.990 | $10.000 | 60% |
| PANT-NEG-S/M/L | Pantalón Negro | S, M, L | 3 c/u (9 total) | $32.990 | $13.000 | 60% |
| GUANT-ENT-UNI | Guantes Entrenamiento | Única | 6 pares | $18.990 | $7.500 | 60% |
| VEND-NEG/ROJ/BLA-450 | Vendas 4.5m | Negro, Rojo, Blanco | 6 c/u (18 total) | $5.990 | $2.000 | 66% |
| BOT-TER-NEG | Botella Térmica 750ml | Negro | 5 und | $14.990 | $5.500 | 63% |
| **TOTAL SAN MARCOS** | | | **~58 unidades** | | **Inversión COGS ~$400k** | |

> **Reposición:** Jueves semanal. Maxi revisa ventas por Location → Franco/Benja reponen desde bodega SpA. Transferencias entre Locations via Shopify Admin.

---

## 5. POLÍTICAS COMERCIALES

| Política | Definición | Excepción |
|----------|------------|-----------|
| **Lista Precios Única** | Web = Recepción Club = B2B (sin descuento) | Packs/Bundles definidos por Maxi |
| **Descuentos Permitidos** | 1) Pack Bienvenida (Polera+Pantalón -10%) 2) Alumno >1 año (5%) 3) Black Friday/Aniversario (15-20%) 4) B2B Volumen (>20 und 15%) | Club NO da descuentos no autorizados |
| **Envíos** | Starken/Chilexpress por pagar / Retiro Sede (gratis) | Envío gratis Web sobre $50.000 |
| **Devoluciones** | 30 días, sin uso, etiquetas puestas → Cambio talla o nota crédito | No reembolso efectivo (salvo falla) |
| **Facturación** | Boleta automática Web / Factura B2B (RUT empresa) | Club emite boleta solo si alumno paga en recepción |
| **IVA** | Incluido en precio final (19%) | SpA declara IVA mensual F29 |

---

## 6. CONCILIACIÓN SEMANAL CANAL CLUB (Proceso Multi-Location)

**Cuándo:** Viernes 12:00 — **Quién:** Maxi + Recepción Club (cada sede)  
**Herramienta:** Google Sheet `Conciliación_Merch_Club_YYYY_WW.xlsx` (pestañas por Location)

| Paso | Acción | Responsable |
|------|--------|-------------|
| 1 | Recepción cada sede envía: SKU, Cantidad Vendida, Precio Unitario, Total, Fecha, Vendedor, **Location** | Recepción (Concepción / San Marcos) |
| 2 | Maxi verifica vs Location correspondiente en Shopify (stock actual vs anterior) | Maxi |
| 3 | Si diferencia >0: Anotar como "Pérdida/Regalo/Error" → Sede paga COGS si pérdida | Maxi |
| 4 | Maxi calcula por Location: **Ventas Netas = Total Bruto - Devoluciones** | Maxi |
| 5 | **Fee Club 15% = Ventas Netas × 0.15** (por Location) | Maxi |
| 6 | Maxi genera reporte PDF consolidado + por Location → envía a Contador SpA + Club | Maxi |
| 7 | Contador SpA emite **Factura Exenta** a Club: "Fee Merch Canal Club 15% - Semana WW" (detalle por sede) | Contador |
| 8 | Club paga en 10 días corridos (transferencia Cuenta SpA) | Club |
| 9 | Franco/Benja reponen stock según ventas por Location (jueves siguiente) | Franco/Benja |
| 10 | **Transferencias entre Locations** (Bodega Central → Sedes) via Shopify Admin → Inventory → Transfers | Franco/Benja |

---

## 7. APPS SHOPIFY RECOMENDADAS

| App | Plan | Costo Mensual | Función |
|-----|------|---------------|---------|
| **Transbank Webpay Plus** | Oficial | $0 (fee 2.5% + IVA por transacción) | Pagos tarjeta débito/crédito Chile |
| **Mercado Pago Checkout** | Gratis | Fee 3.5% + IVA | Puente mientras Transbank se activa |
| **Klaviyo** | Free (hasta 250 contactos) | $0 → $20+ | Email marketing automatizado |
| **Judge.me** | Free | $0 | Reviews productos (importa confianza) |
| **Stock Sync** | Basic | $15 USD | Sincroniza stock multi-location (futuro) |
| **B2B/Wholesale** | B2B | $25 USD | Precios lista, net 30, factura automática |
| **Order Printer Pro** | Free | $0 | Packing slips, facturas PDF personalizadas |
| **ShipStation / Shipit** | Según vol. | ~$15-30 USD | Automatiza etiquetas Starken/Chilexpress |

---

## 8. PRESUPUESTO TIENDA (Año 1)

| Concepto | Inicial (Setup) | Mensual Recurrente | Anual |
|----------|-----------------|-------------------|-------|
| Shopify Plan Basic | $0 (trial 14d) | $29 USD (~$27.000) | $324.000 |
| Tema Premium (Impulse/Prestige) | $180-350 USD (~$170k-$330k) | $0 | $250.000 |
| Apps mensuales (Klaviyo, Judge.me, Stock Sync, B2B) | $0 | ~$50 USD (~$46.000) | $550.000 |
| Configuración Transbank (dev 6h) | $150.000 | $0 | $150.000 |
| Migración datos + QA + DNS + SSL (dev 8h) | $200.000 | $0 | $200.000 |
| Fotografía productos (si faltan) | $300.000 | $0 | $300.000 |
| Stock inicial consignado (COGS) | $650.000 | Reposición continua | $2.000.000 |
| Marketing lanzamiento (Ads Meta/IG) | $500.000 | $300.000/mes | $4.100.000 |
| **TOTAL** | **~$2.0M - $2.5M** | **~$370.000/mes** | **~$7.9M** |

> **ROI Esperado:** Break-even mes 3-4. EBITDA Merch Year 1: ~$4.8M (ver Proyección Financiera).

---

## 9. DEPENDENCIA CRÍTICA: RUT SpA PARA TRANSBANK

> **No se puede activar Webpay Plus sin RUT SpA vigente.**
> - Transbank requiere: Escritura constitución + RUT + Inicio actividades SII + Certificado vigencia + Poder Gerente General.
> - **Plazo real: 2-3 semanas post-constitución notarial.**

**Plan Puente (Semanas 1-3 post-constitución):**
1. **Mercado Pago Checkout Transparente** → Se activa en 24-48h con RUT SpA + cuenta bancaria.
2. Acepta: Webpay (tarjetas) + Tarjetas crédito/débito + Efectivo (Sencillito/Khipu).
3. Fee: ~3.5% + IVA (vs 2.5% Transbank directo).
4. **Migración a Transbank directo** cuando RUT esté listo → Desactivar Mercado Pago.

---

## 10. COMUNICACIÓN LANZAMIENTO (Templates)

### Email Alumnos (Asunto: "🥋 Nueva Tienda Oficial Shaolin Guan Chile — Mismos precios, mejor experiencia")

> **Hola [Nombre],**
> 
> Tenemos una gran noticia: **lanzamos nuestra tienda oficial online** en `tienda.shaolinchile.cl`.
> 
> **¿Qué cambia para ti?**
> - ✅ Mismos productos, **mismos precios** (poleras, pantalones, guantes, vendas, botellas)
> - ✅ Compra 24/7 desde tu celular, pago con tarjeta o transferencia
> - ✅ Envío a todo Chile (Starken/Chilexpress) o **retiro gratis en la sede**
> - ✅ Factura/boleta automática al email
> - ✅ Cambios de talla fáciles (30 días)
> 
> **La recepción de la sede sigue vendiendo** los productos top (poleras, pantalones, guantes) si prefieres pagar en persona.
> 
> [Botón: VISITAR TIENDA → `tienda.shaolinchile.cl`]
> 
> Cualquier duda, responde este email o escríbenos por WhatsApp.
> 
> **Equipo Shaolin Guan Chile**

### WhatsApp Broadcast (Corto)

> 🥋 **¡Ya está lista nuestra tienda online!**  
> `tienda.shaolinchile.cl`  
> Mismos productos, mismos precios, envío a todo Chile o retiro en sede.  
> ¿Necesitas polera, pantalón, guantes o vendas? Pídelo en 2 clicks.  
> [Link directo]

### Story Instagram (Secuencia 3 stories)

1. **Portada:** Logo + "NUEVA TIENDA ONLINE 🛍️" + `tienda.shaolinchile.cl`
2. **Productos:** Carrusel 4 fotos (Polera, Pantalón, Guantes, Botella) + "Mismos precios 💰"
3. **CTA:** "Toca el link en bio / Desliza arriba" + "Retiro gratis en sede 📍"

---

## 11. MÉTRICAS SEGUIMIENTO TIENDA (Dashboard Maxi)

| KPI | Meta Mes 1 | Meta Mes 3 | Meta Mes 6 | Fuente |
|-----|------------|------------|------------|--------|
| **Sesiones Web** | 500 | 2.000 | 5.000 | Shopify Analytics / GA4 |
| **Conversión** | 1.5% | 2.5% | 3.0% | Shopify Analytics |
| **AOV (Ticket Promedio)** | $35.000 | $40.000 | $45.000 | Shopify Analytics |
| **Pedidos Mes** | 30 | 100 | 250 | Shopify Admin |
| **Ingresos Web** | $1.0M | $4.0M | $10.0M | Shopify + Contador |
| **Ingresos Canal Club** | $300k | $500k | $800k | Conciliación Semanal |
| **Fee Club 15%** | $45k | $75k | $120k | Factura Exenta |
| **CAC Tienda** | <$25k | <$20k | <$15k | Ads Spend / Nuevos Clientes |
| **Tasa Devolución** | <5% | <3% | <2% | Shopify Admin |
| **Stock Quiebres** | 0 | 0 | 0 | Stock Sync / Alertas |

---

## 12. ESCALABILIDAD FUTURA (Franquicias + Sedes Propias)

| Fase | Acción | Responsable |
|------|--------|-------------|
| **Fase 1 (Actual)** | Single store `tienda.shaolinchile.cl` + Locations: "Club Concepción", "Sede San Marcos", "Bodega Central SpA" | Maxi |
| **Fase 2 (Sede 3+)** | Agregar Locations por nueva sede → Stock compartido / Transferencias entre locations / Reglas reposición automáticas | Maxi + Franco/Benja |
| **Fase 3 (Franquicias)** | Shopify **Markets** o **Multi-store** (subdominios `santiago.tienda.shaolinchile.cl`) → Cada franquiciado gestiona su stock/pedidos, SpA ve consolidado | Marco + Dev |
| **Fase 4 (B2B Masivo)** | **Shopify Plus** + **B2B Wholesale Channel** → Portal mayoristas colegios/empresas con precios net 30, catálogo exclusivo | Maxi + Dev |

> **Regla:** Cada sede propia = 1 Location en Shopify. Franquiciados = sub-cuenta o store separado con sync automático a SpA master.

---

## 13. CHECKLIST GO/NO-GO LANZAMIENTO (Viernes Semana 2)

| Item | Verificación | OK/NO | Comentario |
|------|--------------|-------|------------|
| Dominio `tienda.shaolinchile.cl` resuelve + SSL | ☐ | | |
| Transbank/Mercado Pago procesan pago test $1 | ☐ | | |
| Email confirmación pedido llega a inbox (no spam) | ☐ | | |
| Stock Location "Club Concepción" sincronizado | ☐ | | |
| Hoja conciliación semanal compartida con Club | ☐ | | |
| Carrito web Club desactivado + redirección 301 | ☐ | | |
| Tema visual on-brand (colores, logo, tipografía) | ☐ | | |
| Políticas visibles: Envíos, Devoluciones, Términos | ☐ | | |
| Klaviyo: Welcome flow + Abandoned cart activo | ☐ | | |
| Judge.me: Reviews importadas / widget visible | ☐ | | |
| Comunicación lanzamiento programada (Email + WA + IG) | ☐ | | |
| **DECISIÓN FINAL: LANZAR / POSPONER** | **Marco** | | |

---
**VERSIÓN:** 1.0 — {{FECHA_TIENDA}}  
**PRÓXIMA REVISIÓN:** Post-lanzamiento (Semanal Mes 1, Quincenal Mes 2-3, Mensual después)