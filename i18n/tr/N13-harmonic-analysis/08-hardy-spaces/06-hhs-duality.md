---
title: "Dual uzay"
source: content/N13-harmonic-analysis/08-hardy-spaces/06-hhs-duality.md
source_hash: "a8b3d865"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir $b \in L^\infty$ fonksiyonu $L^1$ üzerinde $f \mapsto \int fb$ fonksiyonelini verir. Daha küçük olan $H^1$ uzayı üzerinde daha çok $b$ fonksiyonu sınırlı fonksiyoneller verir. $a$, $Q$ üzerinde bir atomsa $\int a = 0$'dır ve $b \in \mathrm{BMO}$ için
$$ \Big| \int a b \, dx \Big| = \Big| \int_Q a (b - b_Q) \, dx \Big| \le \frac{1}{|Q|} \int_Q |b - b_Q| \, dx \le \lVert b \rVert_{\mathrm{BMO}} . $$ {#eq:hhs-atom-pairing}
Demek ki bütün atomlar için ortak bir sınır geçerlidir. Kısım 8.3'teki gibi, bu henüz $H^1$ üzerinde bir fonksiyonel vermez. Ayrıca $f \in H^1$ için $fb$'nin integrallenebilir olması gerekmez.

::: example ex:hhs-divergent (İntegrallenebilir olmayan bir çarpım)
Doğru üzerinde $b(x) = \log |x|$, $r_j = e^{-2^j}$ ve $j \ge 1$ için $a_j = \frac{1}{2 r_j} \operatorname{sgn}(x) \, 1_{\{|x| < r_j\}}$ olsun. $a_j$'ler atomdur ve $f = \sum_j 2^{-j} a_j$, $H^1$'dedir. Her $x$'te bütün $a_j$'lerin işareti aynıdır ve $|b|$'nin $(-r_j, r_j)$ üzerindeki ortalaması $1 + 2^j$'dir. Demek ki $\int |f b| \, dx = \sum_j 2^{-j} (1 + 2^j) = \infty$'dur. Ama her $j$ için $\int a_j b = 0$'dır, çünkü $a_j$ tek fonksiyon, $b$ çift fonksiyondur. Demek ki fonksiyonelin $f$'deki değeri $0$ olmalıdır.
:::

::: theorem thm:hhs-duality ($H^1$ ile BMO'nun dualitesi) {lean="none: new; Mathlib has no BMO and no Hardy spaces of functions on the space"}
1. Her $b \in \mathrm{BMO}(\mathbb{R}^n)$ için $H^1(\mathbb{R}^n)$ üzerinde, atomların katlarının bütün sonlu $f$ toplamları için $\ell_b(f) = \int f b \, dx$ olan yalnız bir sınırlı doğrusal $\ell_b$ fonksiyoneli vardır. Normu en çok $2 \lVert b \rVert_{\mathrm{BMO}}$'dur. Her $f = \sum_j c_j a_j$ atomik ayrışımı için
$$ \ell_b(f) = \sum_{j=1}^\infty c_j \int a_j b \, dx . $$ {#eq:hhs-pairing}
$f \in H^1$ ve $fb \in L^1$ ise $\ell_b(f) = \int fb \, dx$'tir.
2. $H^1(\mathbb{R}^n)$ üzerindeki her sınırlı doğrusal $\ell$ fonksiyoneli, bir $b \in \mathrm{BMO}$ için $\ell_b$'dir. $b$ fonksiyonu bir sabit farkıyla biriciktir ve $\lVert b \rVert_{\mathrm{BMO}} \le 12 \cdot 2^n \lVert \ell \rVert$'dir.
:::

Buna **$H^1$ ile BMO'nun dualitesi** (duality of $H^1$ and BMO) denir. $b = 1$ sabitinin fonksiyoneli $0$'dır, çünkü $f \in H^1$ için $\int f = 0$'dır.

@eq:hhs-pairing eşitliğinin sağ tarafı ayrışıma bağlı olabilir mi? Sınırlı $b$ için bağlı değildir, çünkü o zaman $\int fb$'dir. Bu yüzden $b$'yi sınırlı bir fonksiyona keseriz ve kesimin yüksekliğine bağlı olmayan bir sınıra ihtiyacımız vardır.

::: proof
*Madde 1, sınırlı $b$.* $b \in L^\infty$ ve $f \in H^1$ olsun. Her atomik ayrışım için seri $L^1$'de $f$'ye yakınsar. Demek ki $\int fb = \sum_j c_j \int a_j b$'dir ve @eq:hhs-atom-pairing gereğince $|\int fb| \le \lVert b \rVert_{\mathrm{BMO}} \sum_j |c_j|$'dir. Ayrışımlar üzerinden infimum şunu verir:
$$ \Big| \int f b \, dx \Big| \le \lVert b \rVert_{\mathrm{BMO}} \, \lVert f \rVert_{H^1} \qquad (b \in L^\infty, \; f \in H^1) . $$ {#eq:hhs-bounded-pairing}

*Madde 1, bütün $b$'ler.* $N > 0$ için, $|w| \le N$ ise $\varphi_N(w) = w$, $|w| > N$ ise $\varphi_N(w) = N \frac{w}{|w|}$ olsun. Bu, $\mathbb{C}$'nin bir disk üzerine izdüşümüdür, dolayısıyla $|\varphi_N(w) - \varphi_N(w')| \le |w - w'|$'dür. $b_N = \varphi_N \circ b$ olsun. @eq:hbm-lipschitz gereğince $\lVert b_N \rVert_{\mathrm{BMO}} \le 2 \lVert b \rVert_{\mathrm{BMO}}$'dur ve $|b_N| \le \min(N, |b|)$'dir. $fb \in L^1$ olan bir $f \in H^1$ alın. O zaman baskın yakınsaklık gereğince $\int f b_N \to \int fb$'dir ve $b_N$ için @eq:hhs-bounded-pairing şunu verir:
$$ \Big| \int f b \, dx \Big| \le 2 \lVert b \rVert_{\mathrm{BMO}} \, \lVert f \rVert_{H^1} \qquad (f \in H^1, \; fb \in L^1) . $$ {#eq:hhs-general-pairing}
Atomların katlarının sonlu bir $f$ toplamı sınırlı ve kompakt desteklidir ve $b \in L^1_{\mathrm{loc}}$'dur. Demek ki $fb \in L^1$'dir. $f \mapsto \int fb$ dönüşümü bu $f$'lerin uzayı üzerinde doğrusaldır ve yalnızca $f$ fonksiyonuna bağlıdır. @prop:hhs-complete gereğince bu uzay $H^1$'de yoğundur. Demek ki @eq:hhs-general-pairing ve @thm:cmpl-extension gereğince yalnız bir sınırlı $\ell_b$ genişlemesi vardır. $\sum_j c_j a_j$ serisi $H^1$'de yakınsadığından ve $\ell_b$ sürekli olduğundan her ayrışım için @eq:hhs-pairing eşitliğini elde ederiz.

Şimdi $fb \in L^1$ olan bir $f \in H^1$ alın. @eq:hhs-bounded-pairing gereğince $\ell_{b_N}$ fonksiyonellerinin normları en çok $2 \lVert b \rVert_{\mathrm{BMO}}$'dur. Her $a$ atomu için $\ell_{b_N}(a) = \int a b_N \to \int ab = \ell_b(a)$'dır ve atomların katlarının sonlu toplamları yoğundur. Demek ki $\ell_{b_N}(f) \to \ell_b(f)$'dir. Ama $\ell_{b_N}(f) = \int f b_N$, $\int fb$'ye yakınsar.

*Madde 2, tek bir küp.* Bir $Q$ küpü için $X_Q$, $Q$'nun dışında $f = 0$ ve $\int f = 0$ olan $f \in L^2(\mathbb{R}^n)$'lerin kapalı alt uzayı olsun. $f \in X_Q$ ve $\lVert f \rVert_2 = |Q|^{-1/2}$ ise $f$ bir $L^2$ atomudur. Demek ki @prop:hhs-l2-atoms gereğince
$$ |\ell(f)| \le \lVert \ell \rVert \, \lVert f \rVert_{H^1} \le 12 \cdot 2^n \, |Q|^{1/2} \, \lVert \ell \rVert \, \lVert f \rVert_2 \qquad (f \in X_Q) . $$
Buradan $\ell$, $X_Q$ Hilbert uzayı üzerinde sınırlıdır. @thm:hilb-riesz-frechet gereğince $f \in X_Q$ için $\ell(f) = \int f \beta_Q$ olan yalnız bir $\beta_Q \in X_Q$ vardır ve $\lVert \beta_Q \rVert_2 \le 12 \cdot 2^n |Q|^{1/2} \lVert \ell \rVert$'dir.

*Madde 2, tek bir fonksiyon.* $Q \subseteq R$ küpler olsun. $m$, $\beta_R$'nin $Q$ üzerindeki ortalaması olsun. O zaman $(\beta_R - m) 1_Q$, $X_Q$'dadır ve $f \in X_Q$ için $\int f (\beta_R - m) = \int f \beta_R = \ell(f)$'dir. Biriciklik gereğince $Q$ üzerinde $\beta_R - m = \beta_Q$'dur. Demek ki $\beta_R$ ile $\beta_Q$'nun $Q$ üzerindeki farkı bir sabittir. @thm:hbm-singular teoreminin ispatındaki gibi, $R_i = [-i, i]^n$ küplerini ve $R_1$ üzerinde $\beta_{R_i} - m_i = \beta_{R_1}$ olacak biçimde $m_i$ sabitlerini alırız. $\beta_{R_i} - m_i$ fonksiyonları tanımlı oldukları yerde çakışır ve tek bir $b \in L^2_{\mathrm{loc}}(\mathbb{R}^n)$ fonksiyonu verir. Her $Q$ küpü bir $R_i$'nin içindedir, dolayısıyla $b - \beta_Q$, $Q$ üzerinde sabittir. $\beta_Q$'nun ortalaması $0$ olduğundan bu, $Q$ üzerinde $b - b_Q = \beta_Q$ verir. $|b - b_Q|$'nun $Q$ üzerindeki ortalaması en çok $|Q|^{-1/2} \lVert \beta_Q \rVert_2 \le 12 \cdot 2^n \lVert \ell \rVert$'dir. Demek ki $b \in \mathrm{BMO}$'dur. $Q$ üzerindeki bir $a$ atomu $X_Q$'dadır ve $\ell(a) = \int a \beta_Q = \int ab$'dir. $\ell$ ve $\ell_b$ fonksiyonelleri atomlar üzerinde çakışır, dolayısıyla 1. madde gereğince eşittir. $\ell_b = \ell_{b'}$ ise her sınırlı $f \in X_Q$ ve her $Q$ küpü için $\int f (b - b') = 0$'dır. Demek ki $b - b'$ her küp üzerinde sabittir.
:::

Teorem $H^1$'deki normlar için alt sınırlar verir. $f_N = 1_{[0, 1]} - 1_{[N, N+1]}$ ve $b = \log |x|$ için $\int_0^1 \log x \, dx = -1$ ve $\int_N^{N+1} \log x \, dx \ge \log N$'dir. Demek ki $|\ell_b(f_N)| \ge 1 + \log N$'dir. @ex:hhs-telescoping ile birlikte, $N = 2^m - 1$, $m \ge 1$ için $\lVert f_N \rVert_{H^1}$, $1 + \log N$'nin iki sabit katı arasındadır. $H^1$ uzayı refleksif değildir (@exr:hhs-not-reflexive).

::: check chk:hhs-duality
1. $b = \operatorname{sgn}$ ve $f = 1_{[0, 1]} - 1_{[-3, -2]}$ için $\ell_b(f)$'yi bulun.
2. İspattaki $b_N$'lerle, her $f \in H^1$ için $\ell_b(f) = \lim_{N \to \infty} \int f b_N \, dx$ olduğunu gösterin. @ex:hhs-divergent örneğinde iki tarafı hesaplayın.
3. 2\. madde $L^2$ atomlarını nerede kullanır ve $H^1$ atomları orada neden uygun değildir?
:::
