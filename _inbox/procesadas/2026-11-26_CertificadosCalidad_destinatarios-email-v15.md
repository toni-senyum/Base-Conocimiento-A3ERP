# Destinatarios de documentos por email en a3ERP v15: reglas validadas contra el envío nativo
- Fecha: 2026-11-26 · Origen: chat Cowork / proyecto CertificadosCalidad · Autor: Toni
- Destino probable: `skills/a3rp-modelo-datos-sql/docs/esquema/clientes/DestinatariosDocumentos.md` (y `clientes/Clientes.md`)

Método: en una BD de pruebas (a3ERP v15) se configuraron varios casos en la ficha del cliente y del contacto, se lanzó el envío nativo de un albarán o una factura para ver qué destinatarios propone a3ERP y qué hace al enviar, y se comparó con una consulta SQL sobre las tablas de destinatarios. Cada caso se probó una vez (verificado en una sola prueba).

## Hallazgos
- [verificado] a3ERP **propone** los destinatarios configurados sin filtrar las casillas «Enviar por e-mail»; las casillas se comprueban **al enviar**. — prueba en a3ERP: con contactos desmarcados, la lista propuesta los incluye y el envío los descarta.
- [verificado] Contacto con «Enviar por e-mail» desmarcado: a3ERP no le envía y registra un acontecimiento: «No se ha realizado el envío al contacto [nombre] - [email] porque tiene indicado no "enviar email"». El resto de destinatarios sí recibe. — prueba en a3ERP.
- [verificado] Cliente con «Enviar documentos por email» (`__CLIENTES.ENVIARDOCEMAIL`) desmarcado: no se envía nada; acontecimiento «El Cliente no permite la recepción de correos electrónicos». — prueba en a3ERP.
- [verificado] Contactos con la relación o el contacto marcados como obsoletos **sí** se proponen y se puede enviar. No hay que filtrarlos. — prueba en a3ERP.
- [verificado] Email del destinatario: el de la relación contacto–cliente (`__CONTACTOSRELACION.EMAIL`) tiene prioridad sobre el de la ficha del contacto. — prueba en a3ERP con emails distintos en ambos sitios.
- [verificado] Cargos: el cargo es común a todos los contactos, pero solo se usan los contactos **del propio cliente** con ese cargo (un contacto de otro cliente con el mismo cargo no aparece). — prueba en a3ERP.
- [verificado] Varios destinatarios: todos en «Para», separados por `;`. — prueba en a3ERP.
- [verificado] Tipo de documento sin destinatarios configurados: se propone el «Email documentos» (`__CLIENTES.E_MAIL_DOCS`); el email general de la ficha no se usa. — prueba en a3ERP.
- [verificado] a3ERP no deja guardar un cliente con «Enviar documentos por email» marcado y el «Email documentos» o los formatos de envío vacíos: incidencia 22101 «Teniendo activada la opción de "Enviar documentos por email", los campos de formatos de envío y email no pueden estar vacíos». En datos antiguos o migrados puede haber fichas que no cumplan esto (no comprobado). — captura de a3ERP v15.
- [verificado] La pestaña «Correo electrónico» de la ficha de cliente (v15) tiene: «Enviar documentos por email», «Email documentos», «Permitir envío de publicidad», «Email publicidad», «Configuración de destinatarios para el envío de documentos» (Facturas, Albaranes, Depósitos, Pedidos, Ofertas) y «Formatos y plataformas de envío» («Formato envío otros doc.», «Formato envío facturas (venta)», cada uno con «Firmar digitalmente»). Columnas de los formatos no identificadas. — captura de a3ERP v15.
- [verificado] Consulta que reproduce la regla (coincidió con el envío nativo en todos los casos probados): casilla efectiva del contacto = `COALESCE(relación.ENVIAREMAIL, contacto.ENVIAREMAIL, 0)`; `ENVIARDOCEMAIL <> 'T'` excluye todos los destinatarios; sin configuración → `E_MAIL_DOCS`. — comparación SQL frente a a3ERP.
- [hipótesis] Configuración existente con **todos** los contactos excluidos por la casilla: no se sabe si a3ERP cae al «Email documentos» o no envía nada (no comprobado).
- [hipótesis] Cliente de facturación en facturas (`CABEFACV.CODCLIFAC` + `DATOSCONFIG.ENVIOSMAILFACTUSARCLIFAC`): sigue sin comprobar.

## Correcciones a lo existente
- `clientes/DestinatariosDocumentos.md`: la lista «No validado frente al envío nativo» queda resuelta salvo el cliente de facturación y el caso de todos los contactos excluidos. Lo correcto: cargos limitados al propio cliente; `E_MAIL_DOCS` solo cuando el tipo no tiene configuración; casillas aplicadas al enviar (contacto → se descarta ese destinatario; cliente → no se envía nada); obsoletos incluidos.
- `clientes/Clientes.md`: `E_MAIL_DOCS` dice «Se usa cuando no hay destinatarios configurados (no validado del todo)» → ya validado; añadir la incidencia 22101 y que el email general (`E_MAIL`) no interviene en el envío de documentos.
