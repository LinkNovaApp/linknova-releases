# LinkNova - Lector de Códigos MyLinkPaste

<p align="center">
  <img src="https://img.shields.io/github/v/release/LinkNovaApp/linknova-releases?label=Versión" alt="Version">
  <img src="https://img.shields.io/github/downloads/LinkNovaApp/linknova-releases/total?label=Descargas" alt="Downloads">
  <img src="https://img.shields.io/badge/Android-5.0%2B-green" alt="Android">
  <img src="https://img.shields.io/badge/Licencia-Privada-red" alt="License">
</p>

LinkNova es una aplicación de propósito general para Android y Android TV destinada a la lectura, interpretación, organización y gestión de códigos MyLinkPaste generados por terceros independientes.

Estos códigos pueden contener referencias a páginas web, documentos, recursos multimedia y otros enlaces compatibles. LinkNova interpreta los códigos obtenidos por los usuarios y facilita la gestión y apertura de sus referencias. No constituye por sí misma un catálogo o proveedor de contenidos audiovisuales. La compatibilidad técnica de un recurso no implica su autorización ni aprobación por el desarrollador.

---

## 📥 Descarga

### Última Versión

**[⬇️ Descargar LinkNova (Latest Release)](https://github.com/LinkNovaApp/linknova-releases/releases/latest)**

**Requisitos:**
- Android 5.0 (Lollipop) o superior
- 60 MB de espacio libre
- Conexión a internet

---

## ✨ Características

### 🎯 Funcionalidad Principal
- Lector de códigos MyLinkPaste
- Organización por categorías y favoritos
- Historial de códigos cargados
- Compatible con distintos tipos de enlaces, según el dispositivo y las aplicaciones disponibles

### 📺 Optimizado para TV
- Interfaz adaptada para Android TV
- Navegación con control remoto (D-pad)
- Modo cine / Visualización optimizada
- Soporte para TV boxes

### 🎨 Personalización
- Tema oscuro / claro / AMOLED
- Interfaz Material Design 3
- Localización español / inglés
- Configuración avanzada

### 🔄 Actualizaciones
- Búsqueda de nuevas versiones desde Ajustes
- Descarga de actualizaciones e instalación mediante confirmación del usuario cuando corresponda
- Verificación SHA-256 de seguridad
- Changelog integrado

---

## 🚀 Instalación

### Primera Instalación

1. **Descargar APK**
   - Ir a [Releases](https://github.com/LinkNovaApp/linknova-releases/releases/latest)
   - Descargar `LinkNova-universal-vX.Y.Z.apk`

2. **Habilitar instalación de fuentes desconocidas**
   - Android: Settings → Security → Unknown sources
   - Android 8+: Settings → Apps → Install unknown apps → (tu navegador) → Allow

3. **Instalar APK**
   - Abrir archivo descargado
   - Confirmar instalación

4. **Listo**
   - Puedes buscar nuevas versiones en Ajustes

### Actualización

1. Abre **Ajustes → Buscar actualizaciones**.
2. Si hay una versión compatible, revisa las novedades y pulsa **Descargar e instalar**.
3. Confirma la instalación de Android. Si Android solicita permiso, concédelo y vuelve a intentar la actualización desde Ajustes.

---

## 🔐 Seguridad

### Verificación de Integridad

Cada release incluye un archivo `.sha256` para verificar la integridad del APK:

```bash
# En Windows (PowerShell)
Get-FileHash LinkNova-universal-v{VERSION}.apk -Algorithm SHA256

# En Linux/Mac
sha256sum LinkNova-universal-v{VERSION}.apk
```

Reemplaza `{VERSION}` con la versión descargada (ejemplo: 1.0.0).

Compara el hash con el contenido del archivo `.sha256` adjunto al release.

### APK Firmado

Todos los APKs están firmados digitalmente. Android verificará la firma antes de instalar:
- Primera instalación: acepta la firma
- Actualizaciones: solo si la firma coincide

**⚠️ Nunca instales APKs de fuentes no oficiales**

---

## 📋 Changelog

### Ver Notas de Versión

Cada release incluye notas detalladas de cambios:
- [Ver Changelog Completo](https://github.com/LinkNovaApp/linknova-releases/releases)

La app muestra las notas de la versión antes de descargar la actualización.

---

## 🐛 Reportar Problemas

¿Encontraste un bug o tienes una sugerencia?

1. Ve a [Issues](https://github.com/LinkNovaApp/linknova-releases/issues)
2. Busca si ya existe un reporte similar
3. Si no existe, crea un nuevo issue con:
   - Versión de LinkNova
   - Versión de Android
   - Descripción del problema
   - Pasos para reproducirlo
   - Screenshots (opcional)

**Los tiempos de respuesta dependen de la disponibilidad del mantenedor, sin perjuicio de los plazos legalmente exigibles.**

---

## ❓ Preguntas Frecuentes

### ¿Es gratis?

Sí. LinkNova se distribuye actualmente de forma gratuita para uso personal y no comercial conforme a su licencia propietaria. Las futuras versiones podrán incorporar funcionalidades de pago, suscripciones o un modelo de distribución diferente, respetando los derechos existentes y la legislación aplicable.

La gratuidad de la aplicación no implica la prestación gratuita de servicios profesionales, desarrollos personalizados o infraestructura adicional solicitada voluntariamente por terceros.

### ¿Es seguro?

Los APK oficiales están firmados digitalmente, incluyen un checksum SHA-256 verificable y se distribuyen a través del canal oficial del proyecto. Estas medidas ayudan a verificar la autenticidad e integridad de las versiones oficiales, pero no garantizan la ausencia de vulnerabilidades ni la seguridad de los recursos externos.

### ¿Necesita permisos root?

No requiere acceso root. Los permisos necesarios dependen de las funciones utilizadas y de la versión de Android.

### ¿Funciona sin internet?

LinkNova requiere internet para:
- Cargar códigos MyLinkPaste
- Acceder a enlaces contenidos en los códigos
- Verificar actualizaciones

Los favoritos y el historial se guardan localmente.

### ¿Qué contienen los códigos?

Los códigos MyLinkPaste son generados por terceros independientes y pueden contener referencias a páginas web, documentos, vídeos y otros recursos externos. LinkNova interpreta y presenta las referencias asociadas a los códigos introducidos por los usuarios. No certifica la legalidad, titularidad, disponibilidad ni autorización de los recursos externos.

### ¿Cómo obtengo códigos?

Los códigos se obtienen de fuentes independientes de LinkNova. El usuario debe disponer de las autorizaciones necesarias para acceder y utilizar los recursos correspondientes.

### ¿Dónde están mis datos?

- Códigos guardados: SQLite local
- Preferencias: SharedPreferences
- La aplicación no incorpora telemetría de uso ni seguimiento según el diseño descrito. Las conexiones necesarias para cargar códigos, abrir enlaces o comprobar actualizaciones pueden implicar el tratamiento de datos técnicos por los servicios participantes.
- Sin cuentas ni login

### ¿Puedo usar en múltiples dispositivos?

Sí, instala la app en cada dispositivo. Los datos NO se sincronizan automáticamente (cada instalación es independiente).

---

## 📱 Compatibilidad

### Dispositivos Soportados

✅ **Teléfonos Android**
- Android 5.0 (API 21) hasta Android 14+
- Mínimo 1GB RAM recomendado
- Pantallas desde 4.5" hasta tablets

✅ **Android TV / TV Boxes**
- Android TV 5.0+
- Navegación completa con control remoto
- Optimizado para pantallas grandes
- Soporte 1080p y 4K

✅ **Tablets Android**
- Interfaz adaptativa
- Modo landscape/portrait
- Optimizado para 7"-12"

❌ **NO Soportados**
- iOS / iPadOS

### Aplicaciones Externas

Los enlaces contenidos en los códigos pueden abrirse con aplicaciones externas instaladas en tu dispositivo Android. LinkNova delega la apertura de enlaces al sistema operativo, que los dirige a las aplicaciones que el usuario tenga instaladas y configuradas.

---

## 📊 Estadísticas

- **Primera versión:** Diciembre 2026
- **Última actualización:** Ver [Releases](https://github.com/LinkNovaApp/linknova-releases/releases/latest)
- **Tamaño APK:** ~50-60 MB
- **Idiomas:** Español, English
- **Descargas:** Ver badge arriba

---

## 🔗 Enlaces Útiles

- **Descargas:** [Releases](https://github.com/LinkNovaApp/linknova-releases/releases)
- **Reportar Bugs:** [Issues](https://github.com/LinkNovaApp/linknova-releases/issues)
- **Última Versión:** [Latest Release](https://github.com/LinkNovaApp/linknova-releases/releases/latest)

---

## 📄 Licencia y Código Fuente

LinkNova es **software privativo**. El código fuente no está disponible públicamente.

Este repositorio contiene únicamente las releases (binarios) para distribución pública.

**Términos de Uso:**

La aplicación se distribuye bajo licencia propietaria restrictiva. Ver [LICENSE](LICENSE) para términos completos.

**Resumen de restricciones:**
- ❌ Ingeniería inversa, descompilación y extracción de código propietario no autorizadas, salvo excepciones legales.
- ❌ Redistribución no autorizada, incluida la de versiones modificadas.
- ❌ Uso comercial sin autorización.

**Uso permitido:**
- ✅ Uso personal gratuito conforme a la licencia aplicable.
- ✅ Instalación en múltiples dispositivos propios.
- ✅ Reporte de bugs y sugerencias.
- ✅ Ejercicio de los derechos irrenunciables reconocidos por la legislación.

Los componentes de terceros están sujetos a sus respectivas licencias. La licencia propietaria no elimina los derechos reconocidos por dichas licencias ni por normas imperativas.

**Cambios en términos:**

El titular puede introducir nuevas versiones, funcionalidades premium, suscripciones o modalidades de distribución de pago. Los cambios contractuales se comunicarán y aceptarán cuando corresponda legalmente; la mera publicación de una licencia revisada no genera cargos retroactivos ni elimina derechos adquiridos.

Consulta la [licencia propietaria v2.1](LICENSE) para los términos completos.

---

## 👨‍💻 Desarrollador

Desarrollado por **LinkNova app**

- GitHub: [LinkNovaApp/linknova-releases](https://github.com/LinkNovaApp/linknova-releases)

---

## ⚠️ Naturaleza de la aplicación, responsabilidad y solicitudes de terceros

### Independencia tecnológica y responsabilidad

LinkNova interpreta códigos procedentes de terceros. Los recursos externos corresponden a sus respectivos creadores, titulares, administradores o proveedores. La compatibilidad de una referencia no otorga derechos sobre el recurso asociado ni implica su aprobación por el desarrollador.

Los usuarios deben respetar la propiedad intelectual, disponer de las autorizaciones necesarias y cumplir la legislación aplicable. La responsabilidad de cada participante se determina conforme a su intervención efectiva, capacidad de control y obligaciones legales.

### Ausencia de supervisión general

LinkNova no ofrece voluntariamente vigilancia, certificación jurídica ni supervisión permanente de todos los códigos y recursos externos. Cuando corresponda, se respetará el artículo 8 del Reglamento (UE) 2022/2065, sin perjuicio de las obligaciones específicas legalmente exigibles.

### Notificaciones relativas a derechos de terceros

Las personas o entidades podrán comunicar posibles infracciones mediante los [canales oficiales del proyecto](https://github.com/LinkNovaApp/linknova-releases/issues) u otro mecanismo legalmente apropiado. Las notificaciones deben aportar, según corresponda:

- Identificación precisa del código o recurso y su localización.
- Descripción y fundamento jurídico de la supuesta infracción.
- Identificación de los derechos afectados y acreditación razonable de la legitimación, cuando proceda.
- Datos de contacto e información necesaria para evaluar la solicitud, respetando las excepciones legales.

No publiques datos personales sensibles, credenciales ni documentación confidencial en Issues. Podrá solicitarse un canal de comunicación adecuado para entregarlos cuando sea necesario.

Se tramitarán las notificaciones y se actuará con la diligencia exigida por la normativa aplicable. La recepción de una notificación no implica por sí sola el reconocimiento de una infracción, responsabilidad ni aceptación de un encargo profesional.

### Proporcionalidad y viabilidad técnica

Cuando se soliciten medidas sobre códigos o recursos externos, se tendrán en cuenta, cuando legalmente proceda, la capacidad real de intervención, las alternativas eficaces menos restrictivas, el efecto sobre los usos legítimos, la complejidad técnica y los costes humanos, económicos y operativos iniciales y recurrentes.

Estos criterios se apoyan, en sus respectivos ámbitos de aplicación, en el artículo 3 de la Directiva 2004/48/CE, los artículos 8 y 9 del Reglamento (UE) 2022/2065, el artículo 138 de la Ley española de Propiedad Intelectual y la jurisprudencia europea Scarlet Extended (C-70/10), SABAM contra Netlog (C-360/10) y UPC Telekabel Wien (C-314/12).

### Servicios profesionales y desarrollos voluntarios

La distribución gratuita de LinkNova no constituye un compromiso de proporcionar gratuitamente servicios profesionales, programación personalizada, infraestructura adicional, sistemas de supervisión o mantenimiento solicitado por terceros.

Las solicitudes voluntarias que excedan las funcionalidades existentes y las obligaciones legales o contractuales podrán rechazarse o ser objeto de un acuerdo independiente. El presupuesto podrá comprender:

- Análisis, planificación, ingeniería y desarrollo.
- Ampliación, modificación o migración de infraestructura.
- Servicios externos y recursos operativos.
- Pruebas, validación, documentación y despliegue.
- Mantenimiento, soporte, verificación y adaptaciones futuras.
- Gestión administrativa y costes iniciales y recurrentes.

La ejecución y continuidad de estos servicios voluntarios podrán condicionarse a la aceptación del presupuesto y a la financiación y condiciones de pago acordadas, incluido el pago anticipado. Sin acuerdo no nace una obligación contractual de realizar dichos servicios.

### Cumplimiento legal e independencia operativa

Las obligaciones legales imperativas, procedimientos de notificación obligatorios y órdenes vinculantes de autoridades competentes no se condicionarán a pagos previos.

El desarrollador se reserva el derecho de solicitar, por las vías legales disponibles, la revisión de medidas innecesarias, desproporcionadas o técnicamente inviables, alternativas proporcionadas y, cuando proceda, la determinación o distribución de costes. La impugnación no suspende el cumplimiento salvo que la ley o una autoridad competente lo permita.

La gratuidad de LinkNova no implica un compromiso ilimitado de financiar, ampliar o mantener su arquitectura en beneficio de terceros independientes. El desarrollador conserva su autonomía técnica y económica, dentro de sus compromisos contractuales y obligaciones legales.

### Referencias legales oficiales

- [Directiva 2004/48/CE, artículo 3](https://eur-lex.europa.eu/eli/dir/2004/48/oj)
- [Reglamento (UE) 2022/2065, artículos 8, 9 y 16](https://eur-lex.europa.eu/eli/reg/2022/2065/oj)
- [Ley española de Propiedad Intelectual, artículo 138](https://www.boe.es/buscar/act.php?id=BOE-A-1996-8930#a138)
- [Ley 34/2002, artículo 17](https://www.boe.es/buscar/act.php?id=BOE-A-2002-13758#a17)
- [TJUE C-70/10](https://eur-lex.europa.eu/legal-content/ES/TXT/?uri=CELEX:62010CJ0070)
- [TJUE C-360/10](https://eur-lex.europa.eu/legal-content/ES/TXT/?uri=CELEX:62010CJ0360)
- [TJUE C-314/12](https://eur-lex.europa.eu/legal-content/ES/TXT/?uri=CELEX:62012CJ0314)

Consulta la [licencia completa](LICENSE). Ninguna disposición de este README sustituye la legislación imperativa aplicable.

---

<p align="center">
  <b>Hecho con ❤️ para la comunidad Android</b>
</p>

<p align="center">
  <a href="https://github.com/LinkNovaApp/linknova-releases/releases/latest">
    <img src="https://img.shields.io/badge/Download-Latest%20Release-blue?style=for-the-badge" alt="Download">
  </a>
</p>
