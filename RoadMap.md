## ¡Hola! Bienvenidos a la wiki oficial de `go-siat` 👋

# 🚀 Cobertura de Servicios SIAT

¡Excelentes noticias! Con la llegada de la versión **v0.6.0**, nuestro SDK ha alcanzado un nivel de madurez profesional. Hemos consolidado el motor central, estandarizado la arquitectura al inglés para mayor compatibilidad internacional, y verificado técnicamente los **35 sectores regulatorios** del SIAT. 🛡️

Ya contamos con soporte completo para:
- **Facturación Electrónica en Línea** (Con firma digital XMLDSig).
- **Facturación Computarizada en Línea** (Basada en Hash / Código de Control).
- **Soporte Multisectorial Verificado**: Hoteles, Hospitales, Exportaciones, Hidrocarburos, Energía, y muchos más.

---

## 🗺️ Nuestro Mapa de Ruta (Roadmap)

### ✅ v0.4.0 & v0.5.0: El gran salto a la estabilidad (Completado)
Logramos dar soporte a la modalidad **Computarizada** y desbloqueamos los más de 30 sectores comerciales. Reutilizamos el potente motor de Firma Digital y ajustamos los esquemas XSD para cumplir estrictamente con los requisitos de Impuestos.

### 🚀 v0.6.0: Refactorización y Estabilización (Versión Actual)
Nuestra meta en esta fase es la limpieza y la excelencia técnica.
- [x] Estandarización de carpetas a inglés (`invoices`, `documents`, `services`).
- [x] Corrección de errores críticos de esquema (Sector 12, 16, 31, 43, 50).
- [x] Estabilización de tests de integración contra el ambiente Piloto real.
- [x] Documentación bilingüe mejorada.

### ⚖️ v0.7.0: Cumplimiento Contable Total (Documentos de Ajuste)
Esta fase es vital para poder integrarnos orgánicamente con cualquier ERP o sistema contable. Nos permitirá manejar devoluciones, descuentos y correcciones sin fricciones.
- [ ] Conectarnos con el `ServicioFacturacionDocumentoAjuste`.
- [ ] Implementar *Builders* para Notas de Crédito y Débito.
- [ ] Implementar *Builders* para Notas de Conciliación.

### 🏢 v0.8.0: Nivel Enterprise (Servicios Específicos)
Daremos soporte oficial a las grandes corporaciones que requieren WSDLs dedicados y muy específicos para su operación a gran escala.
- [ ] Telecomunicaciones: `ServicioFacturacionTelecomunicaciones`.
- [ ] Servicios Básicos: `ServicioFacturacionServicioBasico`.
- [ ] Entidades Financieras: `ServicioFacturacionEntidadFinanciera`.
- [ ] Boletos Aéreos: `ServicioFacturacionBoletoAereo`.

### 📥 v0.9.0: Ecosistema Completo (Recepción de Compras)
Con esta meta, cerraremos el ciclo contable de las empresas facilitando el registro automatizado de compras para el RC-IVA / LCV.
- [ ] Conectarnos con el `ServicioRecepcionCompras`.
- [ ] Implementar endpoints para la confirmación y el registro automático de las facturas que se reciben.

### 🏆 v1.0.0: Release Candidate (¡Nuestra versión Estable!)
- [ ] Lograr un **100% de cobertura** de la totalidad de los servicios SOAP.
- [ ] Tener una herramienta CLI totalmente pulida y lista para producción.
- [ ] Completar nuestra documentación técnica y ejemplos prácticos para cada sector.

---

## 🤝 ¿Te animas a contribuir?

¡Toda ayuda es súper bienvenida! Si quieres sumarte a esta iniciativa *open source*, aquí tienes algunos consejos:

1. **Elige una tarea a tu medida:** Si en tu empresa necesitan un servicio particular de la v0.7.0... ¡estupendo, empieza por ahí! 🛠️
2. **Revisa siempre el WSDL:** Recuerda que esta es nuestra única fuente de verdad técnica para los esquemas que estrictamente exige Impuestos.
3. **Usa los nuevos Builders:** Toma como base los ejemplos en `pkg/models/invoices/`, que ya siguen el estándar actual de la arquitectura.
4. **Envía tu PR con confianza:** Estaré muy contento de recibirlo. Haremos la validación técnica y pruebas en el ambiente piloto real antes del *merge*.

> [!TIP]
> ¿Tienes dudas sobre la arquitectura, el código o cómo empezar a implementar algo? ¡Déjala con toda confianza en los **Discussions** o abre un **Issue**!
> **¡Muchísimas gracias por ayudarnos a construir el estándar de facturación en Go para Bolivia!** ✨
