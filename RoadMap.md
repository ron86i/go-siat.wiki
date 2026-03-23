## ¡Hola! Bienvenidos a la wiki oficial de `go-siat` 👋

# 🚀 Cobertura de Servicios SIAT

¡Excelentes noticias! Con la llegada de la versión **v0.3.0**, nuestro SDK tiene ahora un motor central mucho más robusto (Sincronización, Códigos, Operaciones). Además, ya contamos con soporte completo para la **Facturación Compra-Venta (Electrónica en Línea)**, todo construido sobre una arquitectura hexagonal sólida y segura en memoria. 🛡️

Nuestro siguiente gran paso es crear nuevos clientes SOAP y *Builders* para los XML que requiere cada sector y modalidad específica.

---

## 🗺️ Nuestro Mapa de Ruta (Roadmap)

### 🎯 v0.4.0: El gran salto a las PyMEs (Modalidad Computarizada)
Queremos dar soporte a la inmensa mayoría de negocios en Bolivia que facturan sin firma digital, utilizando el clásico esquema de Hash / Código de Control.
- [ ] Conectarnos con el `ServicioFacturacionComputarizada`.
- [ ] Implementar *Builders* ligeros y limpios, sin el nodo `<ds:Signature>`.
- [ ] Desarrollar la generación precisa de Hash y Código de Control.
- [ ] Validar la recepción tanto unitaria como masiva para esta modalidad.

### 🚀 v0.5.0: Expansión Multisectorial (Electrónica General)
Aquí desbloquearemos más de 30 sectores comerciales. ¡Lo mejor es que reutilizaremos el potente motor de Firma Digital (`XMLDSig`) que ya vive en el núcleo de nuestro SDK!
- [ ] Conectarnos con el `ServicioFacturacionElectronica`.
- [ ] Crear *Builders* para: Hoteles, Hospitales, Exportación, Seguros, Alquileres, Colegios, Zona Franca, ¡y muchos más!

### ⚖️ v0.6.0: Cumplimiento Contable Total (Documentos de Ajuste)
Esta fase es vital para poder integrarnos orgánicamente con cualquier ERP o sistema contable. Nos permitirá manejar devoluciones, descuentos y correcciones sin fricciones.
- [ ] Conectarnos con el `ServicioFacturacionDocumentoAjuste`.
- [ ] Implementar *Builders* para Notas de Crédito y Débito.
- [ ] Implementar *Builders* para Notas de Conciliación.

### 🏢 v0.7.0: Nivel Enterprise (Sectores Especiales)
Daremos soporte oficial a las grandes corporaciones que requieren WSDLs dedicados y muy específicos para su operación.
- [ ] Telecomunicaciones: `ServicioFacturacionTelecomunicaciones`
- [ ] Hidrocarburos: `ServicioFacturacionHidrocarburos`
- [ ] Servicios Básicos: `ServicioFacturacionServicioBasico`
- [ ] Entidades Financieras: `ServicioFacturacionEntidadFinanciera`
- [ ] Boletos Aéreos: `ServicioFacturacionBoletoAereo`

### 📥 v0.8.0: Ecosistema Completo (Recepción de Compras)
Con esta meta, cerraremos el ciclo contable de las empresas facilitando el registro automatizado de compras para el RC-IVA / LCV.
- [ ] Conectarnos con el `ServicioRecepcionCompras`.
- [ ] Implementar endpoints para la confirmación y el registro automático de las facturas que se reciben.

### 🏆 v1.0.0: Release Candidate (¡Nuestra versión Estable!)
- [ ] Lograr un **100% de cobertura** de la totalidad de los servicios SOAP.
- [ ] Tener una herramienta CLI totalmente pulida y lista para producción.
- [ ] Completar nuestra documentación, siempre incluyendo ejemplos claros para cada sector.

---

## 🤝 ¿Te animas a contribuir?

¡Toda ayuda es súper bienvenida! Si quieres sumarte a esta iniciativa *open source*, aquí tienes algunos consejos:

1. **Elige una tarea a tu medida:** No te preocupes por abarcar toda una versión mayor en un solo *Pull Request*. Si en tu empresa necesitan un servicio particular de la v0.6.0... ¡estupendo, empieza por ahí! 🛠️
2. **Revisa siempre el WSDL:** Recuerda que esta es nuestra única fuente de verdad técnica para los esquemas que estrictamente exige Impuestos.
3. **Reutiliza nuestra Interfaz:** Toma como base e inspiración el `SiatCompraVentaService`, que podrás encontrar con facilidad dentro la ruta `internal/core/domain/siat/compra_venta/`.
4. **Envía tu PR con confianza:** Estaré muy contento de recibirlo. Yo me encargaré personalmente de hacer la validación final y pruebas en el ambiente piloto real antes de integrarlo (*merge*) al repositorio principal.

> [!TIP]
> ¿Tienes dudas sobre la arquitectura, el código o cómo empezar a implementar algo? ¡Déjala con toda confianza en los comentarios de este hilo! 
> **¡Muchísimas gracias por ayudarnos a construir el estándar de facturación en Go para Bolivia!**✨
