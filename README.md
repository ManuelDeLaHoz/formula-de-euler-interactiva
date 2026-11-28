# Fórmula de Euler interactiva

Herramienta educativa e interactiva para visualizar la **fórmula de Euler** en el plano complejo:

$$
e^{j\theta} = \cos\theta + j\sin\theta
$$

Arrastra el vector sobre el círculo unitario (o usa los botones de valores típicos) y observa cómo cambian en tiempo real la parte real, cos θ, y la parte imaginaria, sin θ.

**▶ Demo en línea:** https://manueldelahoz.github.io/formula-de-euler-interactiva/

![Captura del simulador](docs/captura.png)

## Características

- **Círculo unitario interactivo:** arrastra con el mouse o con el dedo para cambiar θ. La proyección sobre el eje real (azul) es cos θ, y la proyección sobre el eje imaginario (rojo) es sin θ.
- **Cálculo paso a paso** con MathJax: $e^{j\theta} = \cos\theta + j\sin\theta$, el valor numérico y el resultado final.
- **Valores típicos de π** con un clic: 0, π/2, π, 3π/2, 2π y sus negativos.
- **Guía de referencia** con los casos críticos: $e^{j0} = 1$, $e^{j\pi/2} = j$, $e^{j\pi} = -1$, $e^{j3\pi/2} = -j$.
- **Tema claro y oscuro** con un botón. La elección se recuerda.
- **Adaptable** a computador, tablet y celular.

## Cómo usarlo

### En línea
Abre la [demo en GitHub Pages](https://manueldelahoz.github.io/formula-de-euler-interactiva/).

### En local
```bash
git clone https://github.com/ManuelDeLaHoz/formula-de-euler-interactiva.git
cd formula-de-euler-interactiva
# Abre index.html con doble clic, o sirve la carpeta:
python -m http.server 8000   # y visita http://localhost:8000
```

Las fórmulas se dibujan con MathJax desde un CDN, así que la primera carga necesita conexión a internet.

### Publicar en GitHub Pages
1. En el repositorio, ve a **Settings → Pages**.
2. En *Build and deployment*, elige **Source: Deploy from a branch**, la rama `main` y la carpeta `/ (root)`, y pulsa **Save**.
3. Tras uno o dos minutos el sitio queda disponible en la URL de la demo.

## Otros simuladores

- [Euler: síntesis de sinusoides](https://manueldelahoz.github.io/euler-sintesis-de-sinusoides/): una sinusoide real como suma de dos exponenciales complejas conjugadas, con espectro bilateral.
- [Emisión estimulada interactiva](https://manueldelahoz.github.io/emision-estimulada-interactiva/): sistema láser de tres niveles con absorción, emisión espontánea y estimulada, inversión de población y umbral láser.
- [Índice de modulación AM](https://manueldelahoz.github.io/Indice-de-modulacion/): señal AM, detector de envolvente y espectro según el índice de modulación μ.

## Licencia

Distribuido bajo la licencia MIT. Consulta [`LICENSE`](LICENSE).
