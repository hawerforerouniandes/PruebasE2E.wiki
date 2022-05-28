
# MONKEY-CYPRESS
## Pros
- Tiempo de ejecución (Para la aplicación ghost 14 segundos)
- Se detectan casos “raros” o no esperados (Ejemplo: trata de ejecutar un scroll (0, 0) en la vista móvil)


## Contras
- Alta tasa de eventos inválidos (Generaba clic a áreas que no tienen eventos)
- Bajo nivel de cobertura (No explora todas las funcionalidades, fue necesario realiza varias ejecuciones de la herramienta)
- Falta de expresividad (Los resultados no son del todo legibles y se debe analizar cada uno para verificar si es un caso de error valido)

# RIPuppet
## Pros
- Cobertura de código, Versátiles dependiendo de la heurística de exploración (El nivel de profundidad podemos explorar la mayoría de componentes)
- Generación de reportes con imágenes de la pantalla y la captura del estado en el momento de la ejecución



## Contras
- Generación más lenta (Para la ejecución de un nivel de profundidad 2 en ghost tardes alrededor de 30 minutos)

  
# CYPRESS
## Pros
- Documentación extensa
- Baja curva de aprendizaje
- Facil configuración
- Resultados con imágenes y videos
- Ejecución headless

## Contras
- Algunos problemas cuando se abren enlaces externos
- Lines de código extensas para un escenario

# KRAKEN
## Pros
- Lenguaje natural para la creación de los escenarios
- Alta reutilización de elementos

## Contras
- Muy poca documentación
- Curva de aprendizaje alta
- Configuración variante dependiendo los recursos de computo

# Resemble JS
## Pros
- Facil configuración
- Soporta diferentes navegadores
- Reportes html con comparación de imágenes
-Amplia documentación

## Contras
- Los Ingenieros QA automatizadores necesitan conocimientos a nivel intermedio en lenguaje de programación JS y manejo de files
- Actualmente se encuentra en modo de bajo mantenimiento

# Backstop JS
## Pros
- Baja programación para los ingenieros de qa
- Permite extraer información de la interfaz y realizar comparaciones visuales de forma practica
- Permite la generación de reportes


## Contras
- No tiene compatibilidad con versiones anteriores de Node y playwright
- Alto acoplamiento con la ejecución de los escenarios

