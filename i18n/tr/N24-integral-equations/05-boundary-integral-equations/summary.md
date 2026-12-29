---
title: Özet
source: content/N24-integral-equations/05-boundary-integral-equations/summary.md
source_hash: "7e4566ed"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bütün ifadelerde $\Gamma$, düzlemde $C^2$ sınıfından bir kapalı eğri, $n$ onun $\Omega$ iç bölgesinden dışarı bakan normali, $\Omega'$ ise dış bölgedir.

- $\Omega$'da harmonik olan ve içeriden bir normal türevi olan bir fonksiyon $\Omega$'da $u = S_0(\partial_n u) - D(u|_\Gamma)$'dır ve sağ taraf $\Omega'$'da 0'dır (@thm:layr-representation).
- $\frac{\partial \Phi(x - y)}{\partial n(y)}$'nin $y \in \Gamma$ üzerinden integrali içeride $-1$, $\Gamma$ üzerinde $-\frac12$ ve dışarıda 0'dır (@lem:layr-gauss). Demek ki $K1 = -\frac12$'dir.
- $K$'nin $k(x, y)$ çekirdeği $\Gamma \times \Gamma$ üzerinde süreklidir ve köşegen üzerindeki değeri $-\frac{\kappa(x)}{4\pi}$'dir (@lem:layr-kernel). Demek ki $K$ kompakttır.
- $\varphi, \psi \in C(\Gamma)$ için $\Gamma$'daki limitler, $D\varphi$ için içeriden $K\varphi - \frac12\varphi$, dışarıdan $K\varphi + \frac12\varphi$'dir (@thm:layr-double-jump). $S_0\psi$'nin normal türevi için $K'\psi + \frac12\psi$ ve $K'\psi - \frac12\psi$'dir; $S_0\psi$'nin kendisi süreklidir (@thm:layr-single-jump).
- $(K - \frac12)\varphi = f$ denkleminin her $f \in C(\Gamma)$ için tam olarak bir çözümü vardır ve $D\varphi$, $\Omega$'daki Dirichlet problemini çözer (@thm:layr-dirichlet). $N$ düğümle bir doğrusal sisteme dönüşür (@alg:layr-dirichlet).
- $(K' + \frac12)\psi = g$ denkleminin ancak ve ancak $\int_\Gamma g \, ds = 0$ ise bir çözümü vardır ve $S_0\psi$ Neumann problemini çözer (@thm:layr-neumann).
- Dış Dirichlet probleminin sınırlı çözümü $D\varphi + \int_\Gamma \varphi \, ds$'dir; burada $(K + \frac12)\varphi + \int_\Gamma \varphi \, ds = f$'dir (@thm:layr-exterior). Dış Neumann probleminin ancak ve ancak $\int_\Gamma g \, ds = 0$ ise sınırlı bir çözümü vardır (@prop:layr-outer-neumann).
- Toplam yükü 1 olan ve $\Gamma$ üzerindeki potansiyeli sabit bir $V = \frac{1}{2\pi} \log \frac{1}{c(\Gamma)}$ olan bir $\psi_0$ yoğunluğu vardır ve pozitiftir. $\Gamma$ üzerinde $S_0\psi = 0$ denkleminin yalnızca 0 çözümü olması için ancak ve ancak $c(\Gamma) \ne 1$ olmalıdır (@thm:layr-equilibrium). Bir çember için $c(\Gamma) = r$, bir elips için $c(\Gamma) = \frac{a + b}{2}$'dir (@ex:layr-capacity-ellipse).
- $S_0K' = KS_0$'dır ve $K'$, integrali 0 olan yoğunluklar üzerinde $\int_\Gamma \varphi \, \overline{S_0\psi} \, ds$ iç çarpımı için simetriktir (@thm:layr-symmetrization).
- $K$'nin özdeğerleri gerçektir ve $[-\frac12, \frac12)$'dedir; $-\frac12$ basittir (@thm:layr-spectrum). Bir elips için bunlar $-\frac12$ ve $n \ge 1$ için $\pm\frac12 \big( \frac{a - b}{a + b} \big)^n$'dir; $a = b$ için ayrıca 0'dır (@prop:layr-ellipse).
- $m(f) = \int_\Gamma f\psi_0 \, ds$ ile çözüm $\varphi = -m(f) - 2\sum_{j \ge 0} (2K)^j (f - m(f))$'dir ve seri bir geometrik seri gibi yakınsar (@thm:layr-neumann-series).
- $\mathbb{R}^3$'te $C^2$ sınıfından bir kapalı yüzey üzerinde aynı denklemler $\frac{1}{4\pi|x|}$ ile geçerlidir ve kapasite için bir ayrık durum yoktur (@thm:layr-surface). Bir eğrinin köşesinde $K$ kompakt değildir, ama bir kare için $\frac12 - \widetilde K$ hâlâ bir Fredholm operatörüdür ve tersinirdir (@prop:layr-square).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\Gamma$, $\Omega$, $\Omega'$ | $\gamma$ eğrisi, iç bölgesi ve dış bölgesi | @sec:layr-green |
| $n$, $T$, $\kappa$ | $\Gamma$'nın dış birim normali, birim teğet vektörü ve eğriliği | @sec:layr-green |
| $\Gamma_s$, $\Omega_s$ | $\lvert s \rvert$ uzaklığındaki paralel eğri ve iç bölgesi | @sec:layr-green |
| $\Phi$ | temel çözüm; düzlemde $\frac{1}{2\pi} \log \frac{1}{\lvert x \rvert}$, uzayda $\frac{1}{4\pi \lvert x \rvert}$ | @sec:layr-green |
| $\partial_n^{\mathrm{in}} v$, $\partial_n^{\mathrm{ex}} v$ | $v$'nin $\Gamma$ üzerinde içeriden ve dışarıdan normal türevi | @sec:layr-green |
| $D\varphi$ | yoğunluğu $\varphi$ olan çift tabaka potansiyeli | @sec:layr-double |
| $k$, $K$ | $\Gamma$ üzerindeki $\frac{(x - y) \cdot n(y)}{2\pi \lvert x - y \rvert^2}$ çekirdeği ve operatörü | @sec:layr-double |
| $S_0\psi$ | yoğunluğu $\psi$ olan tek tabaka potansiyeli, düzlemde ve $\Gamma$ üzerinde | @sec:layr-single |
| $K'$ | çekirdeği $k(y, x)$ olan operatör | @sec:layr-single |
| $\psi_0$, $V$ | denge yoğunluğu ve $\Gamma$ üzerindeki potansiyeli | @sec:layr-capacity |
| $c(\Gamma)$ | logaritmik kapasite $e^{-2\pi V}$ | @sec:layr-capacity |
| $\langle \varphi, \psi \rangle$ | integrali 0 olan yoğunlukların $\int_\Gamma \varphi \, \overline{S_0\psi} \, ds$ iç çarpımı | @sec:layr-neumann-poincare |
| $m(f)$ | $\int_\Gamma f \psi_0 \, ds$ ortalaması, dışarıdaki sınırlı çözümün sonsuzdaki değeri | @sec:layr-neumann-poincare |
| $q_\Gamma$ | $K$'nin $\lambda \ne -\frac12$ özdeğerleri üzerinden $2 \lvert \lambda \rvert$'nın en büyük değeri | @sec:layr-neumann-poincare |
| $\widetilde K$ | köşelerdeki değeri değiştirilmiş $K$ operatörü | @sec:layr-surfaces |
