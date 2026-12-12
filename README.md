# LinkNova - Lector de Códigos MyLinkPaste

<p align="center">
  <img src="https://img.shields.io/github/v/release/LinkNovaApp/linknova-releases?label=Versión" alt="Versión publicada">
  <img src="https://img.shields.io/github/downloads/LinkNovaApp/linknova-releases/total?label=Descargas" alt="Descargas">
  <img src="https://img.shields.io/badge/Android-7.0%2B-green" alt="Android 7.0 o posterior">
  <img src="https://img.shields.io/badge/Licencia-Privada-red" alt="Licencia">
</p>

LinkNova es una aplicación de propósito general para Android y Android TV destinada a la lectura, interpretación, organización y gestión de códigos MyLinkPaste generados por terceros independientes.

Estos códigos pueden contener referencias a páginas web, documentos, recursos multimedia y otros enlaces compatibles. LinkNova interpreta los códigos obtenidos por los usuarios y facilita la gestión y apertura de sus referencias. No constituye por sí misma un catálogo o proveedor de contenidos audiovisuales. La compatibilidad técnica de un recurso no implica su autorización ni aprobación por el desarrollador.

---

## 📥 Descarga

### Última versión

**[⬇️ Descargar la última versión de LinkNova](https://github.com/LinkNovaApp/linknova-releases/releases/latest)**

La [publicación de LinkNova 1.0.6](https://github.com/LinkNovaApp/linknova-releases/releases/tag/v1.0.6) incluye cuatro paquetes y su archivo `.sha256` correspondiente:

| Variante | Uso |
| --- | --- |
| Universal | Primera instalación si no sabes qué arquitectura usa tu dispositivo |
| ARMv7 (`armeabi-v7a`) | Android ARM de 32 bits |
| ARM64 (`arm64-v8a`) | Android ARM de 64 bits |
| x86_64 | Android x86 de 64 bits |

Si actualizas manualmente, elige la misma variante que tienes instalada. Consulta las [novedades de la 1.0.6](CHANGELOG-v1.0.6.md).

**Requisitos:**
- Android 7.0 (nivel de API 24) o superior
- 60 MB de espacio libre
- Conexión a internet

---

## ✨ Características

### 🎯 Funcionalidad principal
- Lector de códigos MyLinkPaste
- Organización por categorías y favoritos
- Historial de enlaces abiertos
- Compatible con distintos tipos de enlaces, según el dispositivo y las aplicaciones disponibles

### 📺 Optimizado para TV
- Interfaz adaptada para Android TV
- Navegación con mando a distancia
- Listas y botones adaptados a pantallas grandes
- Compatible con dispositivos de televisión Android

### 🎨 Personalización
- Tema oscuro / claro / AMOLED
- Interfaz Material 3
- Localización español / inglés
- Configuración avanzada

### 🔄 Actualizaciones
- Búsqueda de nuevas versiones desde Ajustes
- Descarga de actualizaciones e instalación mediante confirmación del usuario cuando corresponda
- Verificación SHA-256 de seguridad
- Notas de versión integradas

---

## 🚀 Instalación

### Primera instalación

1. **Descargar APK**
   - Ir a [publicaciones](https://github.com/LinkNovaApp/linknova-releases/releases/latest)
   - Descargar `LinkNova-universal-vX.Y.Z.apk`

2. **Habilitar instalación de fuentes desconocidas**
   - En los ajustes de Android, permite la instalación desde la aplicación con la que abriste el APK.

3. **Instalar APK**
   - Abrir archivo descargado
   - Confirmar instalación

4. **Listo**
   - Puedes buscar nuevas versiones en Ajustes

### Actualización

1. LinkNova consulta las versiones al abrirse. También puedes usar **Ajustes → Buscar actualizaciones**.
2. Si existe una versión nueva, revisa las novedades y pulsa **Instalar actualización**.
3. Confirma la instalación en Android. Desde Android 8, el sistema puede pedir permiso para instalar desde LinkNova y la app permite volver a intentarlo. Android 7 y 7.1 usan el ajuste global del dispositivo y el instalador del sistema.

---

## 🔐 Seguridad

### Verificación de integridad

Cada publicación incluye un archivo `.sha256` para verificar la integridad del APK:

```bash
# En Windows (PowerShell)
Get-FileHash LinkNova-universal-v{VERSION}.apk -Algorithm SHA256

# En Linux/Mac
sha256sum LinkNova-universal-v{VERSION}.apk
```

Sustituye `{VERSION}` por la versión descargada (por ejemplo, 1.0.4).

Compara la suma con el contenido del archivo `.sha256` adjunto a la publicación.

### APK firmado

Todos los APKs están firmados digitalmente. Android verificará la firma antes de instalar:
- Primera instalación: acepta la firma
- Actualizaciones: solo si la firma coincide

**⚠️ Nunca instales APKs de fuentes no oficiales**

---

## 📋 Historial de cambios

### Ver notas de versión

Cada publicación incluye notas de sus cambios:
- [Ver el historial de publicaciones](https://github.com/LinkNovaApp/linknova-releases/releases)

La app muestra las notas de la versión antes de descargar la actualización.

---

## 🐛 Comunicar problemas

¿Encontraste un fallo o tienes una sugerencia?

1. Ve a [incidencias](https://github.com/LinkNovaApp/linknova-releases/issues)
2. Busca si ya existe un reporte similar
3. Si no existe, crea una incidencia con:
   - Versión de LinkNova
   - Versión de Android
   - Descripción del problema
   - Pasos para reproducirlo
   - Capturas de pantalla (opcional)

**Los tiempos de respuesta dependen de la disponibilidad del mantenedor, sin perjuicio de los plazos legalmente exigibles.**

---

## ❓ Preguntas Frecuentes

### ¿Es gratis?

Sí. LinkNova se distribuye actualmente de forma gratuita para uso personal y no comercial conforme a su licencia propietaria. Las futuras versiones podrán incorporar funcionalidades de pago, suscripciones o un modelo de distribución diferente, respetando los derechos existentes y la legislación aplicable.

La gratuidad de la aplicación no implica la prestación gratuita de servicios profesionales, desarrollos personalizados o infraestructura adicional solicitada voluntariamente por terceros.

### ¿Es seguro?

Los APK oficiales están firmados digitalmente, incluyen una suma SHA-256 verificable y se distribuyen a través del canal oficial del proyecto. Estas medidas ayudan a verificar la autenticidad e integridad de las versiones oficiales, pero no garantizan la ausencia de vulnerabilidades ni la seguridad de los recursos externos.

### ¿Necesita acceso de administrador?

No requiere acceso de administrador. Los permisos necesarios dependen de las funciones utilizadas y de la versión de Android.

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
- Sin cuentas ni inicio de sesión

### ¿Puedo usar en múltiples dispositivos?

Sí, instala la app en cada dispositivo. Los datos NO se sincronizan automáticamente (cada instalación es independiente).

---

## 📱 Compatibilidad

### Dispositivos compatibles

✅ **Teléfonos Android**
- Android 7.0 (nivel de API 24) o posterior
- Se recomienda al menos 1 GB de memoria
- Pantallas de teléfonos y tabletas

✅ **Android TV y dispositivos de televisión Android**
- Android 7.0 o posterior
- Navegación completa con mando a distancia
- Optimizado para pantallas grandes
- Soporte 1080p y 4K

✅ **Tabletas Android**
- Interfaz adaptativa
- Admite orientación horizontal y vertical
- Optimizado para 7"-12"

❌ **Dispositivos incompatibles**
- iOS / iPadOS

### Aplicaciones Externas

Los enlaces contenidos en los códigos pueden abrirse con aplicaciones externas instaladas en tu dispositivo Android. LinkNova delega la apertura de enlaces al sistema operativo, que los dirige a las aplicaciones que el usuario tenga instaladas y configuradas.

---

## 📊 Estadísticas

- **Primera versión:** Diciembre 2026
- **Última actualización:** Ver [publicaciones](https://github.com/LinkNovaApp/linknova-releases/releases/latest)
- **Tamaño APK:** entre 17 y 53 MB, según la arquitectura
- **Idiomas:** Español e inglés
- **Descargas:** Ver el indicador superior

---

## 🔗 Enlaces útiles

- **Descargas:** [Publicaciones](https://github.com/LinkNovaApp/linknova-releases/releases)
- **Comunicar fallos:** [Incidencias](https://github.com/LinkNovaApp/linknova-releases/issues)
- **Última versión:** [Descarga más reciente](https://github.com/LinkNovaApp/linknova-releases/releases/latest)

---

## 📄 Licencia y Código Fuente

LinkNova es **software privativo**. El código fuente no está disponible públicamente.

Este repositorio contiene las publicaciones y los archivos para su distribución pública.

**Términos de Uso:**

La aplicación se distribuye bajo licencia propietaria restrictiva. Ver [LICENSE](LICENSE) para términos completos.

**Resumen de restricciones:**
- ❌ Ingeniería inversa, descompilación y extracción de código propietario no autorizadas, salvo excepciones legales.
- ❌ Redistribución no autorizada, incluida la de versiones modificadas.
- ❌ Uso comercial sin autorización.

**Uso permitido:**
- ✅ Uso personal gratuito conforme a la licencia aplicable.
- ✅ Instalación en múltiples dispositivos propios.
- ✅ Comunicación de fallos y sugerencias.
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

No publiques datos personales sensibles, credenciales ni documentación confidencial en las incidencias públicas. Podrá solicitarse un canal de comunicación adecuado para entregarlos cuando sea necesario.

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
    <img src="https://img.shields.io/badge/Descargar-Última%20versión-blue?style=for-the-badge" alt="Descargar">
  </a>
</p>
