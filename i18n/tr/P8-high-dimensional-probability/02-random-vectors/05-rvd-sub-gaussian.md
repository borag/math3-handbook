---
title: Alt Gauss vektörleri
source: content/P8-high-dimensional-probability/02-random-vectors/05-rvd-sub-gaussian.md
source_hash: "35565f72"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

İzotropluk her izdüşümün ikinci momentini denetler. Şimdi kuyrukların da denetlenmesini istiyoruz.

::: definition def:rvd-sub-gaussian (Alt Gauss vektörü) {lean="none: the sub-Gaussian norm is not in Mathlib"}
$\mathbb{R}^n$ içindeki bir $X$ rastgele vektörünün alt Gauss normu şudur:
$$ \lVert X \rVert_{\psi_2} = \sup_{\lvert x \rvert = 1} \big\lVert \langle X, x \rangle \big\rVert_{\psi_2} . $$ {#eq:rvd-psi2}
Bu norm sonluysa $X$ vektörüne **alt Gauss vektörü** (sub-Gaussian vector) denir.
:::

Homojenlik gereğince her $x$ için $\lVert \langle X, x \rangle \rVert_{\psi_2} \le \lVert X \rVert_{\psi_2} \lvert x \rvert$ olur. Her koordinat, normu en çok $K$ olan bir alt Gauss değişkeniyse, üçgen eşitsizliği (@prop:sgv-norm) ve Cauchy-Schwarz eşitsizliği şunu verir:
$$ \big\lVert \langle X, x \rangle \big\rVert_{\psi_2} \le \sum_{i=1}^n \lvert x_i \rvert \, \lVert X_i \rVert_{\psi_2} \le K \sqrt n \qquad (\lvert x \rvert = 1) , $$ {#eq:rvd-crude}
dolayısıyla her sınırlı vektör alt Gauss'tur. Soru, normun $n$ ile nasıl büyüdüğüdür. Gauss vektörü için norm büyümez: her $x$ birim vektörü için $\langle g, x \rangle$ değişkeninin dağılımı $N(0, 1)$'dir, dolayısıyla her boyutta $\lVert g \rVert_{\psi_2} = \sqrt{8/3}$ olur. Genel durumda $\sqrt n$ çarpanını bağımsızlık ortadan kaldırır.

::: proposition prop:rvd-product (Bağımsız koordinatlar) {lean="none: the sub-Gaussian norm is not in Mathlib"}
$X_1, \ldots, X_n$ bağımsız, alt Gauss ve ortalaması $0$ olan değişkenler olsun. O zaman şu geçerlidir:
$$ \max_i \lVert X_i \rVert_{\psi_2} \le \lVert (X_1, \ldots, X_n) \rVert_{\psi_2} \le C \max_i \lVert X_i \rVert_{\psi_2} . $$
:::

::: proof
Alt sınır için $x = e_i$ birim vektörleri kullanılır. Üst sınır için $K$ maksimum olsun ve $\lvert x \rvert = 1$ olsun. $x_i X_i$ değişkenleri bağımsızdır ve ortalamaları $0$'dır, dolayısıyla @prop:sgv-sum şunu verir: $\lVert \sum x_i X_i \rVert_{\psi_2}^2 \le \frac{16}{3} \sum x_i^2 \lVert X_i \rVert_{\psi_2}^2 \le \frac{16}{3} K^2$. Demek ki $C = 4/\sqrt3$ yeterlidir.
:::

İşaretler küpü için $\lVert \varepsilon_i \rVert_{\psi_2} = 1/\sqrt{\log 2}$ olur, dolayısıyla küpün normu en çok $2.78$'dir. Kürenin bir noktasının koordinatları bağımsız değildir, çünkü karelerinin toplamı $1$'dir. Burada Gauss dağılımı yardımcı olur. @lem:rvd-direction gereğince $g$'nin uzunluğu yönden bağımsızdır ve uzunluk üzerinden alınan bir ortalama, üstel bir momenti yalnızca artırabilir.

::: theorem thm:rvd-sphere (Küre alt Gauss'tur) {lean="none: the sub-Gaussian norm is not in Mathlib"}
$\theta$, $S^{n-1}$ üzerinde düzgün dağılımlı olsun. O zaman $\lVert \sqrt n \, \theta \rVert_{\psi_2} \le C$ olur. Standart bir Gauss vektörünün normu olan $C = \sqrt{8/3}$ sabiti her $n$ için yeterlidir. Dolayısıyla her $x$ birim vektörü ve her $t \ge 0$ için şu geçerlidir:
$$ \mathbb{P}\big( \lvert \langle \theta, x \rangle \rvert \ge t \big) \le 2 e^{-3 n t^2 / 8} . $$ {#eq:rvd-sphere-tail}
:::

::: proof
$x$ bir birim vektör olsun. $r = \lvert g \rvert$ ve $\theta = g / \lvert g \rvert$ olsun. @lem:rvd-direction gereğince $\theta$ küre üzerinde düzgün dağılımlıdır ve $r$'den bağımsızdır. $s^2 = 8/3$ diyelim. $\langle g, x \rangle = r \langle \theta, x \rangle$ değişkeninin dağılımı $N(0, 1)$, normu $s$'dir, dolayısıyla @eq:sgv-attained ve Tonelli teoremi gereğince şu geçerlidir:
$$ 2 \ge \mathbb{E} \exp\Big( \frac{r^2 \langle \theta, x \rangle^2}{s^2} \Big) = \int_{S^{n-1}} \mathbb{E} \exp\Big( \frac{r^2 \langle \xi, x \rangle^2}{s^2} \Big) \, d\sigma_{n-1}(\xi) . $$
$\xi$'yi sabit tutalım; $u \mapsto \exp(u \langle \xi, x \rangle^2 / s^2)$ fonksiyonu dışbükeydir. $u = r^2$ ve $\mathbb{E}[r^2] = n$ ile Jensen eşitsizliği (@prop:lsp-jensen), içteki ortalamayı alttan $\exp(n \langle \xi, x \rangle^2 / s^2)$ ile sınırlar. Dolayısıyla şu elde edilir:
$$ 2 \ge \int_{S^{n-1}} \exp\Big( \frac{n \langle \xi, x \rangle^2}{s^2} \Big) \, d\sigma_{n-1}(\xi) = \mathbb{E} \exp\Big( \frac{\langle \sqrt n \, \theta, x \rangle^2}{s^2} \Big) , $$
bu da $\lVert \langle \sqrt n \, \theta, x \rangle \rVert_{\psi_2} \le s$ demektir. Markov eşitsizliği @eq:rvd-sphere-tail eşitsizliğini verir.
:::

Sabit, bütün $n$ değerleri için aynı anda daha küçük olamaz. @thm:rvd-maxwell gereğince $Y_n = \langle \sqrt n \, \theta, x \rangle$ değişkeni, dağılımı $N(0, 1)$ olan bir $Z$ değişkenine dağılımda yakınsar. Bütün $n$ değerleri için $\lVert Y_n \rVert_{\psi_2} \le s$ olduğunu varsayalım. Her $m$ için $\min(e^{y^2/s^2}, m)$ fonksiyonu sınırlı ve süreklidir, dolayısıyla $Z$ için ortalaması, $Y_n$ için ortalamalarının limitidir ve en çok $2$'dir. $m \to \infty$ iken monoton yakınsaklık (@thm:mct-monotone) $\mathbb{E} \, e^{Z^2/s^2} \le 2$ verir, dolayısıyla $s \ge \lVert Z \rVert_{\psi_2} = \sqrt{8/3}$ olur.

Galerideki dördüncü dağılım başka türlü davranır.

::: example ex:rvd-basis (Tabanın rastgele bir vektörü)
$X = \sqrt n \, e_J$ olsun. $x = e_1$ için $\langle X, x \rangle$ değişkeni $\sqrt n$ değerini $\frac1n$ olasılıkla alır, diğer durumlarda $0$'dır. $\exp(\langle X, x \rangle^2 / s^2)$ ifadesinin ortalaması $1 + \frac1n (e^{n/s^2} - 1)$ olur ve bu ortalama $2$'ye $e^{n/s^2} = n + 1$ için eşittir. Dolayısıyla şu geçerlidir:
$$ \lVert X \rVert_{\psi_2} \ge \sqrt{\frac{n}{\log(n + 1)}} , $$ {#eq:rvd-basis-norm}
ve @exr:rvd-basis-norm bunun bir eşitlik olduğunu gösterir. $n = 10\,000$ için norm $33.0$'dır. Uzunluğu $\sqrt n$ olan hiçbir vektörün normu $\sqrt{n/\log 2} = 120$'den büyük değildir.
:::

Bunun nedeni, tabanın az sayıda noktasının olmasıdır. $X$ izotrop ve $N$ nokta üzerinde düzgün dağılımlı olsun; bu noktalar $\mathbb{R}^n$ içinde olsun ve $K = \lVert X \rVert_{\psi_2}$ olsun. $\mathbb{E} \lvert X \rvert^2 = n$ olduğundan, noktalardan biri olan $a$ için $\lvert a \rvert \ge \sqrt n$ olur. $a$'nın yönü üzerine izdüşüm $2 \ge \frac1N e^{\lvert a \rvert^2/K^2} \ge \frac1N e^{n/K^2}$ verir, dolayısıyla şu geçerlidir:
$$ N \ge \tfrac12 \, e^{n/K^2} . $$ {#eq:rvd-few-points}
Demek ki sınırlı bir norm için üstel olarak çok sayıda nokta gerekir.

::: check chk:rvd-sub-gaussian
1. $X = (X_1, X_1, \ldots, X_1)$ olsun; burada $X_1$ rastgele bir işarettir. $\lVert X \rVert_{\psi_2}$ kaçtır?
2. $1000$ boyutta @eq:rvd-sphere-tail eşitsizliği hangi $t$ değerleri için en çok $10^{-6}$ olan bir olasılık verir?
3. @ex:rvd-mixture içindeki $\xi g$ vektörü, normu $n$'ye bağlı olmayan bir alt Gauss vektörü müdür?
:::
