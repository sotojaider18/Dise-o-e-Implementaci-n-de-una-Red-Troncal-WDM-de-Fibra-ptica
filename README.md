# Red troncal WDM de fibra óptica

Diseño y simulación en OptiSystem de una red de 800 km que conecta siete nodos urbanos. Cuatro portadoras comparten una fibra monomodo. Cada una transporta 10 Gb/s y está separada de la siguiente por 100 GHz. El objetivo del proyecto fue evaluar si la señal recibida en el nodo más distante cumplía el requisito de tasa de error de bit (BER).

**[Modelo de OptiSystem](modelo/Troncal_WDM_800km.osd)** · **[Informe de diseño y validación](docs/Diseno_y_validacion_red_WDM.pdf)**

## Diseño del enlace

| Parámetro | Configuración del modelo |
|---|---|
| Canales | 193,5 · 193,6 · 193,7 · 193,8 THz |
| Transmisión | 10 Gb/s por canal, modulación NRZ |
| Fibra | Corning SMF-28 Ultra, vanos de 100 km |
| Pérdidas y dispersión | Amplificadores EDFA y compensación de dispersión cromática |
| Distribución | Extracción de señal en nodos intermedios mediante divisores ópticos |

Para configurar los transmisores se tomaron como referencia la potencia y la frecuencia de un láser caracterizado en el laboratorio. El informe documenta la elección de componentes comerciales, el presupuesto de potencia y la compensación de dispersión por vano.

## Resultado del nodo terminal

Para el canal más crítico de la ciudad 7, el informe reporta un factor Q de **16,75** y una **BER estimada de 2,78 × 10⁻⁶³**, frente a un objetivo de BER ≤ 10⁻⁹. La BER corresponde a la estimación del analizador de la simulación.

## Cómo revisar el proyecto

1. Consulta los parámetros de diseño y el esquema de la red en las primeras páginas del informe.
2. Descarga el archivo `.osd` y ábrelo en OptiSystem para inspeccionar la cadena óptica y los analizadores.
3. Usa la sección 9 del informe para consultar la configuración de la simulación y la sección 10 para contrastar los resultados.

## Autoría

Jaider Alejandro Soto Ovalle, Tatiana Carolina Valbuena Garzón y Juan Jose Sandoval Guarnizo. Proyecto final de Telecomunicaciones I, Universidad Distrital Francisco José de Caldas, Bogotá, 2026.
