# Física atómica y molecular computacional
Este es un proyecto que funcionó como evaluación del curso de Introducción a Física Atómica y Molecular de la ESFM en el semestre 27-1. Se abordaron distintos problemas de visualización, simulación y aproximaciones numéricas, donde cada resultado numérico se validó contra algún resultado analítico o valor experimental.

![](figures/02_morse_eigenestados.png)

## Contenido

| # | Notebook | Problema | Método |
|---|----------|----------|--------|
| 1 | [Átomos hidrogenoides](notebooks/1_Atomos_hidrogenoides.ipynb) | Normalización, radio más probable y ⟨r⟩ | Regla de Simpson (Implementación propia, validada con la de SciPy) |
| 2 |[Potencial de Morse](notebooks/2_Potencial_Morse.ipynb)|Estados ligados vibracionales de la molécula de HCl y comparación con datos experimentales | Método de Numerov-Cooley |
| 3 | [Trampa lineal de Paul](notebooks/3_Trampa_Paul.ipynb) | Diagrama de estabilidad de la ecuación de Mathieu | Método de Runge-Kutta 4 con la matriz de monodromía vectorizada |
| 4 | [Melaza óptica](notebooks/4_Melaza_Optica_Doppler.ipynbipynb) | Rozamiento y límite de temperatura Doppler para $^{87} \mathrm{Rb}$ | Comparación del modelo exacto y la aproximación de campo débil |
| 5 | [Cavidad de Fabry-Pérot](notebooks/5_Cavidad_Fabry_Perot.ipynb) | Rango espectral libre, fineza y desplazamiento de resonancias por cambio de índice de refracción | Variación de la función de Airy |

## Resultados principales

| Notebook | Resultado numérico | Referencia | Diferencia |
|----------|-------------------|------------|------------|
| Átomos hidrogenoides | Normalización con Simpson propio | Valor analítico (1) | < 2×10⁻⁵ |
| Potencial de Morse | ωₑ = 2994.6 cm⁻¹ (HCl) | 2990.95 cm⁻¹ (NIST) | 0.1 % |
| Trampa de Paul | Diagrama de estabilidad: 0.52 s vectorizado | 59.2 s con ciclos | 114× más rápido |
| Trampa de Paul | Frecuencia secular numérica | Aproximación analítica | 0.19 % |
| Melaza óptica | T_D = 145.5 μK (⁸⁷Rb) | ħΓ/2k_B | Coincide con el valor teórico |
| Cavidad Fabry–Pérot | Desplazamiento/ancho de línea con Δn = 10⁻⁶ | R = 0.4 contra R = 0.99 | 0.10 contra 9.88 |

## Figuras

| | |
|---|---|
| ![](figures/01_densidad_radial.png) | ![](figures/03_diagrama_estabilidad.png) |
| ![](figures/05_funcion_airy.png) | ![](figures/05_desplazamiento_indice.png) |

## Como ejecutarlo 

```pip install numpy scipy matplotlib jupyter```

Cada notebook guarda sus imágenes en la carpeta `figures/`