# ArgonCakeCalc

[English](README.md) · [Русский](README.ru.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Norsk bokmål](README.nb.md) · [Español](README.es.md) · [Italiano](README.it.md) · [简体中文](README.zh.md) · [日本語](README.ja.md)

**Conoce el coste real antes de comunicar un precio al cliente.**

> **Demo en línea:** [ArgonCakeCalc](https://argonstudio.github.io/ArgonCakeCalc/)
> **Pago de la licencia:** [Lava.top](https://app.lava.top/products/fb5da3ad-1643-4d75-94ee-6698831ec056)

ArgonCakeCalc es una herramienta de cálculo de costes para profesionales de la repostería. Permite crear recetas, mantener listas de ingredientes y suministros, montar productos terminados —incluidas tartas de varios pisos con visualización— y calcular costes y beneficios. Las recetas y los productos se pueden exportar a PDF.

Tú decides el importe de la licencia. El precio mínimo de una licencia perpetua es de **5 USD**. Puedes descargar y probar gratis la aplicación completa antes de pagar. Consulta la sección [Licencia, prueba y pago](#licencia-prueba-y-pago).

No necesitas registrarte, contratar una suscripción ni usar una base de datos en la nube. Tus recetas y precios permanecen en el navegador de tu dispositivo. La aplicación funciona localmente, sin instalación y sin conexión a Internet.

## Inicio rápido

La aplicación consta de un único archivo HTML. No hace falta instalar nada.

1. Abre el [repositorio de ArgonCakeCalc en GitHub](https://github.com/Argonstudio/ArgonCakeCalc) y entra en [`ArgonCakeCalc.html`](ArgonCakeCalc.html).
2. En la página del archivo, pulsa el icono de descarga (**Download raw file**) y guarda el archivo en una carpeta donde vaya a permanecer.
3. Abre el archivo guardado con un navegador moderno en tu ordenador, tableta o teléfono.

El archivo contiene la aplicación, todas las traducciones de la interfaz, los estilos y las fuentes para generar PDF. Después de descargarlo, puede funcionar sin conexión a Internet.

¿Prefieres no descargar nada? Abre el [sitio web de ArgonCakeCalc](https://argonstudio.github.io/ArgonCakeCalc/shop/). Con una dirección HTTPS estable, la aplicación también puede prepararse para funcionar sin conexión después de la primera carga.

La interfaz se abre en inglés. Dentro de la aplicación puedes cambiar a ruso, francés, alemán, noruego bokmål, español, italiano, chino simplificado o japonés.

Para desarrolladores: el programa se puede modificar y volver a compilar. Consulta [DEVELOPMENT.md](DEVELOPMENT.md) (solo en inglés). Un asistente de programación con IA puede ayudarte a explorar el código y realizar cambios.

> [!WARNING]
> **Los datos se guardan en el navegador, no dentro del archivo HTML.** Si mueves o cambias el nombre del archivo, cambias de navegador, borras los datos del navegador o utilizas el modo privado, puedes perder el acceso a tus recetas y precios. Mantén el archivo en un mismo lugar, ábrelo siempre con el mismo navegador y exporta periódicamente una copia de seguridad JSON.

## Funciones de la aplicación

- **Materiales.** Gestiona un catálogo de ingredientes, decoraciones, envases y consumibles. Indica el precio y la cantidad del envase, la unidad, la categoría y, cuando sea necesario, la densidad. Se admiten gramos, kilogramos, mililitros y litros. La conversión entre masa y volumen solo se realiza cuando se conoce la densidad; las unidades no se convierten automáticamente en peso.
- **Recetas y componentes.** Crea recetas con rendimiento, pérdidas, instrucciones e ingredientes. Un componente puede ser un material u otra receta. Las recetas anidadas se desglosan en materiales originales y los componentes repetidos se agrupan en una lista de compra. Los productos y recetas dependientes se recalculan cuando cambia el precio de un material.
- **Constructor de productos.** Monta productos con bizcochos, rellenos, cremas, almíbares, coberturas, decoraciones y envases. Guarda productos, duplícalos como plantillas y compara precios de venta.
- **Coste total.** Añade mano de obra, electricidad, entrega, envases, otros gastos y una reserva por pérdidas. Define el margen sobre coste, el margen objetivo y, si hace falta, un beneficio mínimo. En el coste solo se contabiliza la parte del envase que se utiliza realmente.
- **Escalado.** Recalcula una receta para un rendimiento objetivo o para el diámetro y la altura de una tarta redonda. Cada ingrediente puede escalarse proporcionalmente, según la superficie, mantenerse fijo o redondearse a unidades enteras. La geometría es una estimación auxiliar, no un cálculo técnico de resistencia ni de seguridad alimentaria.
- **PDF, lista de compra y copia de seguridad.** Exporta un PDF con ingredientes, materias primas, instrucciones, coste, precio recomendado y dimensiones. Descarga una lista de compra y guarda una copia JSON completa.

## Tu primer cálculo

En el primer inicio puedes comenzar con un espacio de trabajo vacío o cargar una demostración ficticia. Los precios de la demo son ejemplos y no representan los precios reales del mercado.

1. Añade los precios de compra que pagas realmente.
2. Crea una receta e indica su rendimiento y las pérdidas.
3. Monta un producto y define sus dimensiones o el número de porciones.
4. Añade mano de obra, electricidad, envases y otros gastos.
5. Compara el precio de venta calculado mediante margen sobre coste y mediante margen objetivo.
6. Exporta un PDF y una lista de compra; después, guarda una copia JSON.

## Cómo se calculan los precios

- Rendimiento después de pérdidas = rendimiento introducido × porcentaje restante después de las pérdidas.
- Precio con margen sobre coste = coste total × (1 + margen % ÷ 100).
- Precio con margen objetivo = coste total ÷ (1 − margen % ÷ 100).
- El precio recomendado se redondea hacia arriba según la precisión de la moneda seleccionada.
- Los resultados intermedios no se redondean por adelantado.
- Las recetas anidadas se desglosan en las cantidades de los materiales originales.
- En la lista de compra, los envases se redondean hacia arriba; en el coste solo se contabiliza la fracción realmente utilizada.
- Elegir una moneda solo cambia su símbolo y su precisión. No se realiza ninguna conversión según el tipo de cambio.

Las fórmulas y las hipótesis se describen en las [reglas de cálculo](docs/CALCULATIONS.md).

## Tus datos y copias de seguridad

Los materiales, las recetas, los productos y los ajustes se guardan en IndexedDB del navegador, por separado para cada dirección del sitio o ubicación del archivo. El idioma de la interfaz se guarda en un pequeño ajuste local. No hay cuentas, analítica, sincronización oculta en la nube ni una base de datos de recetas en un servidor. No se envía nada sin que tú realices una acción.

Exporta copias JSON con regularidad y hazlo siempre antes de mover o cambiar el nombre del archivo HTML. Borrar los datos del navegador, utilizar la navegación privada, cambiar la dirección del sitio, mover el archivo o perder el dispositivo puede dejar inaccesible la base de datos local. Para un uso habitual, una dirección HTTPS estable es más fiable. El almacenamiento persistente del navegador no sustituye a las copias de seguridad.

## Limitaciones

Los PDF se generan en tu dispositivo, sin abrir el diálogo de impresión ni enviar datos a un servidor. Se admiten caracteres latinos, cirílicos, chinos y japoneses. Las fuentes para chino y japonés aumentan el tamaño del archivo. Los emoji no compatibles y los caracteres poco frecuentes pueden aparecer como `?` en los PDF.

La aplicación no incluye gestión de inventario, módulo fiscal, conversión de divisas, gestión de pedidos, cuentas en la nube, sincronización entre dispositivos ni cálculos técnicos de seguridad estructural de tartas. Comprueba los resultados por tu cuenta antes de utilizarlos en producción o de comunicar un precio a un cliente.

## Licencia, prueba y pago

ArgonCakeCalc se distribuye bajo la **ArgonCakeCalc Commercial Source-Available License, versión 1.1**. El código fuente está disponible públicamente para su consulta, pero esa visibilidad no concede permiso para redistribuir, transferir o publicar versiones modificadas para terceros. Puedes modificar el programa para uso personal.

Antes de pagar, puedes descargar y utilizar gratuitamente la aplicación completa durante **un (1) mes** para evaluar sus funciones y comprobar si se adapta a tus necesidades. La aplicación está disponible de inmediato; no se necesita una clave de activación ni confirmar una cuenta.

Tras completarse el pago, se considera que la licencia no exclusiva se ha concedido inmediatamente. Tú eliges el importe de la licencia, desde **5 USD**. El proveedor de pagos puede mostrar el importe en otra moneda; comprueba el importe que aparece antes de confirmar el pago.

El importe elegido se considera intencional y no se reembolsa únicamente porque cambies de opinión o dejes de utilizar el programa. Una vez concedida la licencia, solo se estudiará un reembolso en caso de un cargo duplicado, un error técnico del sistema de pago u otro supuesto expresamente previsto por la legislación aplicable. Envía la solicitud a `voit.ne@gmail.com` e incluye la fecha del pago, el importe, el correo electrónico del pagador y la referencia de pago proporcionada por Lava.top.

El programa se proporciona **«TAL CUAL» (AS IS)**. El desarrollador no garantiza que satisfaga expectativas concretas, procesos empresariales o el propósito previsto por el usuario y, en la máxima medida permitida por la ley, no será responsable de daños a la actividad, los ingresos, los beneficios, los datos, la reputación o las operaciones. El usuario es responsable de comprobar el programa y decidir si es adecuado para sus necesidades.

Lee [LICENSE](LICENSE), [NOTICE](NOTICE), [ADDITIONAL_TERMS.md](ADDITIONAL_TERMS.md) y las [licencias de los componentes de terceros](THIRD_PARTY.md).

## Vendedor y asistencia

- **Vendedor / titular de los derechos:** Ivan Voitkov
- **Producto de software:** ArgonCakeCalc
- **Concepto del pago:** concesión de un derecho no exclusivo de uso del programa bajo una licencia comercial
- **Asistencia y consultas:** `voit.ne@gmail.com`
- **Página de pago:** [Lava.top](https://app.lava.top/products/fb5da3ad-1643-4d75-94ee-6698831ec056)
- **Sitio web del servicio:** https://argonstudio.github.io/ArgonCakeCalc/shop/

El pago es una tarifa de licencia, no una donación. La página de pago está alojada en Lava.top; las condiciones completas figuran en [LICENSE](LICENSE).

## Autor

**Ivan Voitkov** · [sitio web del autor](https://argon-studio.ru/) · [GitHub](https://github.com/Argonstudio) · [repositorio del proyecto](https://github.com/Argonstudio/ArgonCakeCalc)

ChatGPT (OpenAI) es coautor. Gracias a los desarrolladores de esta magnífica herramienta.
