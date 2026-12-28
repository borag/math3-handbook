---
title: "$1 < p < \\infty$ için $L^p$ uzayının duali"
source: content/N7-functional-analysis/06-lp-duals-reflexivity/02-refl-lp-dual.md
source_hash: "2628646a"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

N3, $L^1[a, b]$'nin tam olduğunu ifade etti (@thm:leb-l1-complete) ve N6 bunu bütün $L^p(\mu)$ uzayları için ispatladı. Bu kısım onların duallerini bulur. N6, bir durumu @exr:lsp-riesz-dual alıştırmasında yaptı: $[0, 1]$ üzerinde $1 < p \le 2$ için fonksiyoneller, Riesz'in 1910 tarihli makalesindeki [@riesz1910] gibi, Riesz-Fréchet teoremi yoluyla $L^2$'den gelir. Burada bütün $p$'ler ve bütün ölçüler için Radon-Nikodym teoremini kullanırız.

::: theorem thm:refl-lp-dual ($L^p$ uzayının duali)
$\mu$ bir ölçü ve $1 < p < \infty$ olsun. Her $\varphi \in L^p(\mu)^*$ için $\varphi = \varphi_g$ olan tek bir $g \in L^q(\mu)$ vardır ve $\lVert g \rVert_q = \lVert \varphi \rVert$ olur. Demek ki $g \mapsto \varphi_g$, $L^q(\mu)$'den $L^p(\mu)^*$ üzerine bir izometrik izomorfizmadır.
:::

::: lean thm:refl-lp-dual
:::

Düşünce, $\varphi$'yi gösterge fonksiyonlarında değerlendirmektir. $\nu(A) = \varphi(\mathbf{1}_A)$ küme fonksiyonu işaretli bir ölçüdür ve $\mu$'ye göre yoğunluğu $g$ fonksiyonudur. @ex:refl-volterra-density bir fonksiyonel için bu adımları izler.

::: proof
@prop:refl-holder-norm gereğince $g \mapsto \varphi_g$ normları korur, dolayısıyla $g$ varsa tektir. $g$'yi üç adımda buluruz.

*Adım 1: $\mu$ sonludur.* O zaman her $A \in \mathcal{A}$ için $\mathbf{1}_A \in L^p$ olur ve $\nu(A) = \varphi(\mathbf{1}_A)$ deriz. $\varphi$ doğrusal olduğundan $\nu$ sonlu toplamsaldır ve $\nu(\varnothing) = 0$'dır. $A$, ayrık $A_1, A_2, \ldots$ kümelerinin birleşimi ve $B_n = A_1 \cup \dots \cup A_n$ olsun. O zaman $p < \infty$ olduğundan şu geçerlidir:
$$ \lVert \mathbf{1}_A - \mathbf{1}_{B_n} \rVert_p = \mu(A \setminus B_n)^{1/p} \to 0 , $$
dolayısıyla $\nu(B_n) \to \nu(A)$ olur. $A_k$ kümelerinin birleşimi her sıralamada $A$'dır, dolayısıyla $\sum_k \nu(A_k)$ serisi her sıralamada $\nu(A)$'ya yakınsar. Riemann'ın yeniden düzenleme teoremi gereğince, her sıralamada yakınsayan bir gerçek sayı serisi mutlak yakınsar. Demek ki $\nu$ işaretli bir ölçüdür. $\mu(A) = 0$ ise $L^p$ içinde $\mathbf{1}_A = 0$, dolayısıyla $\nu(A) = 0$ olur ve $\nu \ll \mu$'dür. @thm:radn-radon-nikodym gereğince integrallenebilir öyle bir $g$ vardır ki her $A$ için $\varphi(\mathbf{1}_A) = \int_A g \, d\mu$ olur. Doğrusallık gereğince her $s$ basit fonksiyonu için $\varphi(s) = \int s g \, d\mu$ olur.

$f$ sınırlı ve ölçülebilir olsun. $|s_k| \le |f|$ olan ve $f$'ye düzgün yakınsayan $s_k$ basit fonksiyonları vardır. $\mu$ sonlu olduğundan $L^p$ içinde $s_k \to f$, dolayısıyla $\varphi(s_k) \to \varphi(f)$ olur. Ayrıca $\lVert f \rVert_\infty |g|$ sınırıyla, baskın yakınsaklık gereğince $\int s_k g \to \int f g$ olur. Demek ki her sınırlı $f$ için $\varphi(f) = \int f g \, d\mu$'dür.

Şimdi $g \in L^q$ olduğunu gösterelim. $E_n = \{ |g| \le n \}$ ve $f_n = |g|^{q - 1} \operatorname{sgn} g \, \mathbf{1}_{E_n}$ olsun; bu sınırlı bir fonksiyondur. $(q - 1) p = q$ olduğundan şu geçerlidir:
$$ \int_{E_n} |g|^q \, d\mu = \varphi(f_n) \le \lVert \varphi \rVert \lVert f_n \rVert_p = \lVert \varphi \rVert \Big( \int_{E_n} |g|^q \, d\mu \Big)^{1/p} . $$
Soldaki integral sonludur. Onun $1/p$ kuvvetine böleriz ve $\big( \int_{E_n} |g|^q \big)^{1/q} \le \lVert \varphi \rVert$ elde ederiz. Monoton yakınsaklık gereğince $\lVert g \rVert_q \le \lVert \varphi \rVert$ olur. $\varphi$ ve $\varphi_g$ fonksiyonelleri sınırlıdır ve basit fonksiyonlar üzerinde çakışır. Bunlar @thm:lsp-dense gereğince $L^p$ içinde yoğundur, dolayısıyla $\varphi = \varphi_g$ olur.

*Adım 2: $\mu$ $\sigma$-sonludur.* $\Omega_1 \subseteq \Omega_2 \subseteq \cdots$, ölçüsü sonlu olan ve birleşimi $\Omega$ olan kümeler olsun. $L^p$'nin, $\Omega_n$ dışında sıfır olan fonksiyonları $L^p(\Omega_n)$'nin bir kopyasını oluşturur. Adım 1, $\Omega_n$ üzerinde, bu $f$'ler için $\varphi(f) = \int f g_n$ olan ve $\lVert g_n \rVert_q \le \lVert \varphi \rVert$ koşulunu sağlayan bir $g_n$ verir. Teklik gereğince $\Omega_n$ üzerinde hemen her yerde $g_{n + 1} = g_n$ olur. Demek ki her $\Omega_n$ üzerinde $g = g_n$ olan ortak bir $g$ vardır ve monoton yakınsaklık gereğince $\lVert g \rVert_q \le \lVert \varphi \rVert$ olur. $f \in L^p$ için, baskın yakınsaklık gereğince $L^p$ içinde $f \mathbf{1}_{\Omega_n} \to f$ olur. Demek ki $\varphi(f) = \lim \int_{\Omega_n} f g = \int f g$'dir.

*Adım 3: $\mu$ keyfîdir.* Bir $E \in \mathcal{A}$ kümesi, sonlu ölçülü kümelerin sayılabilir bir birleşimi ise ona $\sigma$-sonlu deyin. Böyle bir $E$ için Adım 2, $E$ üzerinde, $E$ dışında sıfır olan her $f$ için $\varphi(f) = \int f g_E$ olan bir $g_E$ verir. $E \subseteq F$ ise $E$ üzerinde hemen her yerde $g_F = g_E$ olur. $s \le \lVert \varphi \rVert^q$, $\sigma$-sonlu $E$ kümeleri üzerinden $\lVert g_E \rVert_q^q$'nun supremumu olsun. $\lVert g_{E_n} \rVert_q^q \to s$ olan $E_n$ kümeleri seçin ve $E$ bunların birleşimi olsun. O zaman $E$ $\sigma$-sonludur ve $E$ her $E_n$'yi içerdiğinden $\lVert g_E \rVert_q^q = s$ olur. $E$ üzerinde $g = g_E$ ve $E$ dışında $g = 0$ olsun.

$\sigma$-sonlu bir $F \supseteq E$ için $\lVert g_F \rVert_q^q = s + \int_{F \setminus E} |g_F|^q \le s$ olur, dolayısıyla $F \setminus E$ üzerinde hemen her yerde $g_F = 0$'dır. Şimdi $f \in L^p$ olsun. $\mu\{|f| > 1/k\} \le k^p \lVert f \rVert_p^p$ olduğundan her $\{ |f| > 1/k \}$ kümesinin ölçüsü sonludur. Demek ki $F = E \cup \{ f \ne 0 \}$ $\sigma$-sonludur ve $\varphi(f) = \int f g_F = \int f g$ olur.
:::

İspat, $p < \infty$ koşulunu $\nu$'nün sayılabilir toplamsallığı için kullanır. $p = \infty$ için, $\mu(A \setminus B_n) > 0$ olduğunda $\lVert \mathbf{1}_A - \mathbf{1}_{B_n} \rVert_\infty = 1$ olur, dolayısıyla $\nu$ sayılabilir toplamsal olmak zorunda değildir ve Kısım 6.3 teoremin bozulduğunu gösterir. Adım 3, $p < \infty$ koşulunu $\mu\{ |f| > 1/k \} \le k^p \lVert f \rVert_p^p$ sınırında yeniden kullanır. @exr:refl-lp-dual-convex, düzgün dışbükeylikle ve Radon-Nikodym teoremi olmadan ikinci bir ispat verir. $\mathbb{N}$ üzerindeki sayma ölçüsü için bu, @thm:bop-dual-ellp teoremidir.

## Bir fonksiyonel ve yoğunluğu

::: example ex:refl-volterra-density (Ardışık bir integralin yoğunluğu)
$1 < p < \infty$ olsun ve şunu tanımlayın:
$$ \varphi(f) = \int_0^1 \Big( \int_0^t f(s) \, ds \Big) dt \qquad (f \in L^p[0, 1]) . $$
$\big| \int_0^t f \big| \le \lVert f \rVert_1 \le \lVert f \rVert_p$ olduğundan $\varphi$ sınırlıdır. @thm:refl-lp-dual teoreminin ispatı $\varphi$'yi gösterge fonksiyonlarında değerlendirir. $A = [0, x]$ için şu olur:
$$ F(x) = \nu([0, x]) = \int_0^1 \min(t, x) \, dt = x - \tfrac12 x^2 . $$
@thm:ldiff-ftc gereğince yoğunluk $g = F'$, dolayısıyla $g(s) = 1 - s$'dir. $s$ noktası, $t \in [s, 1]$ için $[0, t]$ içinde olduğundan, Fubini teoremi $\varphi(f) = \int_0^1 f(s) (1 - s) \, ds$ olduğunu doğrular. @prop:refl-holder-norm gereğince şu geçerlidir:
$$ \lVert \varphi \rVert = \lVert 1 - s \rVert_q = (q + 1)^{-1/q} . $$
$p = 2$ için bu $3^{-1/2} \approx 0.577$'dir.
:::

@fig:refl-density içindeki resim $F$ fonksiyonunu ve $F$'nin, uzunluğu $\frac14$ ve $\frac18$ olan aralıklar üzerindeki fark bölümlerini gösteriyor. $[a, a + h]$ üzerinde fark bölümü $1 - a - \frac{h}{2}$, yani $g$'nin orta noktadaki değeridir. $h$ azaldıkça basamak fonksiyonları $g$'ye yaklaşır.

::: figure fig:refl-density {fig=n7-refl-density width=0.95}
Solda: @ex:refl-volterra-density örneğindeki fonksiyonel için $F(x) = \nu([0, x]) = x - \frac12 x^2$ ve uzunluğu $\frac14$ olan dört aralık üzerindeki kirişler. Sağda: $g(s) = 1 - s$ yoğunluğu ve uzunluğu $\frac14$ ve $\frac18$ olan aralıklar üzerindeki kirişlerin eğimleri, basamak fonksiyonları olarak.
:::

::: check chk:refl-lp-dual
1. $L^3[0, 1]$ üzerinde $\varphi(f) = \int_0^{1/2} f - 2 \int_{1/2}^1 f$ olsun. @thm:refl-lp-dual teoreminin $g$ fonksiyonunu ve $\varphi$'nin normunu bulun.
2. Adım 1'de ispat $\mu$'nün sonlu olduğunu nerede kullanır?
3. $L^3[0, 1]$ üzerinde $\varphi(f) = \int_0^{1/2} \big( \int_0^t f(s) \, ds \big) dt$ olsun. @ex:refl-volterra-density örneğindeki gibi $\varphi$'nin $g$ yoğunluğunu ve $\lVert \varphi \rVert$ değerini bulun.
:::
