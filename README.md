# Form & Chance — A Sculptural Atlas of Bivariate Distributions

An interactive 3D WebGL visual atlas exploring **10 classical and modern bivariate probability distributions** (continuous, copula, circular, and discrete). Built with Three.js, HTML5 Canvas, SVG, and MathJax 3, this project turns joint densities, conditional slices, and Monte Carlo simulations into museum-grade, interactive sculptures.

**Author:** Devika A Prabhu

1st Year M.Sc. Statistics with Data Science

Rajagiri College of Social Sciences, Kochi

[LinkedIn](https://www.linkedin.com/in/devika-a-prabhu-640179293/)

## ✨ Features

* **3 Interactive Views:**

  * **Studio:** Full 3D surface or beveled prism inspection with three rendering styles (*Strata*, *Clay*, *Draft*), live parameter sliders, Monte Carlo sample drops (*Drop 600* / *Stream*), and dual translucent glass slice planes.

  * **Exhibition:** A curated gallery view showcasing all 10 distributions side by side as 2D Risograph contour prints.

  * **Duel:** Side-by-side 3D comparison of any two distributions with independent parameter controls and shared rendering modes.

* **Linked 2D & 3D Mathematics:** Scrubbing $(x_0, y_0)$ on the 2D Risograph contour plot dynamically moves both 3D slice planes, updates both marginal distributions, recomputes conditional curves $f_{Y\vert{}X}(y \mid x_0)$ and $f_{X\vert{}Y}(x \mid y_0)$, and displays the live joint CDF $F(x_0, y_0)$.

* Live Demo: https://github.com/devikaaprabhu/Form-and-Chance-atlas

* **Complete Statistical Reference (4 Tabs per Plate):**

  * **Formula:** Joint PDF/PMF, Joint CDF, Marginals, Conditionals, Moment Generating Function (MGF), Characteristic Function (CF), and structural identities rendered via MathJax.

  * **Anatomy:** Live dynamically updated table of Means, Variances, Covariance, and Correlation $\rho$, plus parameter effect explanations.

  * **In the Wild:** Real-world applications across reliability engineering, actuarial science, hydrology, bioinformatics, and finance.

  * **Lineage & References:** Historical context and primary academic citations.

* **Day & Night Modes:** Toggle between *Gallery Day* (warm archival paper) and *Gallery Night* (obsidian dark mode).

## 📊 Distributions Included

| Plate | Distribution | Type | Support | 
| ----- | ----- | ----- | ----- | 
| 01 | **Bivariate Burr Type XII** (Takahasi, 1965) | Continuous | $(0, \infty)^2$ | 
| 02 | **Bivariate Dirichlet** | Continuous | 2-Simplex $\Delta_2$ | 
| 03 | **Bivariate von Mises (Sine Model)** | Continuous (Circular) | $[-\pi, \pi]^2$ | 
| 04 | **Farlie–Gumbel–Morgenstern (FGM) Copula** | Copula | $[0, 1]^2$ | 
| 05 | **Clayton Copula** | Copula (Archimedean) | $(0, 1)^2$ | 
| 06 | **Gumbel–Hougaard Copula** | Copula (Extreme Value) | $(0, 1)^2$ | 
| 07 | **Bivariate Pareto (Mardia Type II)** | Continuous | $(0, \infty)^2$ | 
| 08 | **Gumbel Type I Bivariate Exponential** | Continuous | $[0, \infty)^2$ | 
| 09 | **Bivariate Poisson (Common Shock)** | Discrete | $\mathbb{Z}_{\ge 0}^2$ | 
| 10 | **Bivariate Hypergeometric** | Discrete | Finite Urn Polygon | 

## 🚀 How to Run

No build tools or local server required.

1. **Live Demo (GitHub Pages):** Open the deployed GitHub Pages link for this repository (if enabled under *Settings → Pages*).

2. **Run Locally:** Download the main `.html` file (`index.html`) and open it directly in any modern web browser (Chrome, Edge, Firefox, Safari).

*Note: An active internet connection is recommended on first load to fetch Three.js, MathJax 3, and Google Fonts (Fraunces, DM Sans, IBM Plex Mono).*

## 🛠️ Tech Stack

* **HTML5 / CSS3 / Vanilla JavaScript** (single self-contained file)

* **Three.js (r128)** with custom damped spherical orbit controls & `InstancedMesh` physics drops

* **MathJax 3 (SVG)** for crisp mathematical typesetting

* **Custom 2D Canvas Marching Squares** for Risograph contour generation

* **Inline SVG** for real-time marginal and conditional density plots

## 📚 References

* Kotz, S., Balakrishnan, N., & Johnson, N. L. (2000). *Continuous Multivariate Distributions, Vol. 1: Models and Applications* (2nd ed.). Wiley.

* Johnson, N. L., Kotz, S., & Balakrishnan, N. (1997). *Discrete Multivariate Distributions*. Wiley.

* Nelsen, R. B. (2006). *An Introduction to Copulas* (2nd ed.). Springer.

*Built as an interactive statistics visualization project exploring the geometry of bivariate probability.*
