---
title: Başka uzaylar
source: content/P8-high-dimensional-probability/03-concentration/06-cms-spaces.md
source_hash: "1f7f4201"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

İki başka yöntem daha çok uzay için yoğunlaşma verir: bağımsızlık ve Gauss uzayından çıkan Lipschitz dönüşümleri.

## İşaretler küpü

$\{-1, 1\}^n$ üzerinde $d_H(x, y)$ Hamming uzaklığı, $x$ ile $y$'nin farklı olduğu koordinatların sayısıdır. $X = (\varepsilon_1, \ldots, \varepsilon_n)$ bağımsız rastgele işaretlerden oluşan bir vektör, yani küpün düzgün dağılımlı rastgele bir noktası olsun.

::: proposition prop:cms-cube (Hamming uzaklığı ile küp) {lean="none: Mathlib has the Hamming distance, but not this bound"}
$f : \{-1, 1\}^n \to \mathbb{R}$ fonksiyonu $d_H$ için $1$-Lipschitz olsun. O zaman bütün $s \ge 0$ için şu geçerlidir:
$$ \mathbb{P}\big( f(X) - \mathbb{E} f(X) \ge s \big) \le e^{-s^2/(2n)} . $$ {#eq:cms-cube}
$A \subseteq \{-1, 1\}^n$ kümesi noktaların en az yarısını içeriyorsa şu geçerlidir:
$$ \mathbb{P}\big( d_H(X, A) \ge s \big) \le \exp\Big( -\frac{(s - \sqrt{2n\log2})^2}{2n} \Big) \qquad (s \ge \sqrt{2n\log2}) . $$ {#eq:cms-cube-sets}
:::

::: proof
$x$ ile $y$ yalnızca $k$ koordinatında farklıysa $\lvert f(x) - f(y) \rvert \le 1$ olur. Bu yüzden @eq:cms-cube eşitsizliği, $s > 0$ için @prop:mart-azuma önermesinin $c_k = 1$ ile alınan 2. maddesidir ve $s = 0$ için aşikârdır. Kümeler için @sec:cms-isoperimetry kısmındaki gibi $f(x) = d_H(x, A)$ ve $\kappa = \mathbb{E} f(X)$ alın. Alt kuyruk $\frac12 \le \mathbb{P}(f(X) - \kappa \le -\kappa) \le e^{-\kappa^2/(2n)}$ verir, dolayısıyla $\kappa \le \sqrt{2n\log2}$ olur. Üst kuyruk @eq:cms-cube-sets eşitsizliğini verir.
:::

İki tipik noktanın uzaklığı $\frac n2$'ye yakındır. Ama noktaların hemen hemen hepsi, noktaların yarısını içeren herhangi bir kümeye $\sqrt n$ mertebesinde bir uzaklık içindedir. $f(x) = \frac12 \sum x_i$ fonksiyonunun standart sapması $\frac12 \sqrt n$'dir, dolayısıyla mertebe doğrudur. @exr:mart-mcdiarmid üssü $2s^2/n$ olarak iyileştirir.

Küp üzerinde Öklid uzaklığı $\lvert x - y \rvert = 2 \sqrt{d_H(x, y)}$ ile verilir. Bu uzaklık için $1$-Lipschitz olan bir fonksiyon $d_H$ için $2$-Lipschitz'dir, dolayısıyla @eq:cms-cube eşitsizliği $\sqrt n$ mertebesinde dalgalanmalara izin verir. Gauss uzayında ise dalgalanmalar sınırlıdır. Bölüm 4, bunların küp üzerinde ne zaman sınırlı olduğunu bulur.

## Gauss uzayının görüntüleri

Bir Lipschitz dönüşümü yoğunlaşmayı yok edemez, çünkü yakın noktaları yakın noktalara gönderir.

::: proposition prop:cms-lipschitz-image (Lipschitz görüntüleri) {lean="none: it uses the concentration function"}
1. $(T, d, \mu)$ ve $(T', d', \mu')$ olasılık ölçüleriyle donatılmış metrik uzaylar olsun, $F : T \to T'$ dönüşümü $L > 0$ olmak üzere $L$-Lipschitz olsun ve $\mu'$, $\mu$'nün $F$ altındaki görüntüsü olsun. O zaman yoğunlaşma fonksiyonları $\alpha'(t) \le \alpha(t/L)$ eşitsizliğini sağlar.
2. $[0, 1]^n$ üzerindeki düzgün dağılım, $\gamma^n$'nin $\frac1{\sqrt{2\pi}}$-Lipschitz bir dönüşüm altındaki görüntüsüdür. $U$'nun dağılımı bu ise ve $f : [0, 1]^n \to \mathbb{R}$ $1$-Lipschitz ise $t \ge 0$ için $\mathbb{P}(f(U) - \mathbb{E} f(U) \ge t) \le e^{-4t^2/\pi}$ olur.
3. $\mathbb{R}^n$'nin birim yuvarı üzerindeki düzgün dağılım, $\gamma^n$'nin $\sqrt{e/n}$-Lipschitz bir dönüşüm altındaki görüntüsüdür. $U$'nun dağılımı bu ise ve $f$ yuvar üzerinde $1$-Lipschitz ise $t \ge 0$ için $\mathbb{P}(f(U) - \mathbb{E} f(U) \ge t) \le \exp\big( -\frac{2nt^2}{e\pi^2} \big)$ olur.
:::

::: proof
1. $\mu'(A) \ge \frac12$ ve $D = F^{-1}(A)$ olsun, dolayısıyla $\mu(D) \ge \frac12$ olur. $x \in D_{t/L}$ ise $d(x, y) < t/L$ olan bir $y \in D$ vardır. O zaman $d'(F(x), F(y)) < t$, dolayısıyla $F(x) \in A_t$ olur. Buna göre $\mu'(A_t) \ge \mu(D_{t/L}) \ge 1 - \alpha(t/L)$ elde edilir.

2. $g_i$'nin dağılımı $N(0, 1)$ ise $\Phi(g_i)$, $[0, 1]$ üzerinde düzgün dağılımlıdır, çünkü $\Phi$ sürekli ve artandır. $F(x) = (\Phi(x_1), \ldots, \Phi(x_n))$ dönüşümü $\gamma^n$'yi düzgün dağılıma gönderir. $\Phi' \le \frac1{\sqrt{2\pi}}$ olduğundan $\lvert F(x) - F(y) \rvert^2 = \sum (\Phi(x_i) - \Phi(y_i))^2 \le \frac1{2\pi} \lvert x - y \rvert^2$ olur. Şimdi @thm:cms-gauss teoremini $f \circ F$ fonksiyonuna $L^2 = \frac1{2\pi}$ ile uygulayın.

3. Her ışını, uzunluğun dağılımı doğru olacak şekilde uzatırız. $w(r) = \mathbb{P}(\lvert g \rvert \le r)^{1/n}$ ve $x \ne 0$ için $F(x) = w(\lvert x \rvert) \frac{x}{\lvert x \rvert}$ olsun, ayrıca $F(0) = 0$ olsun. O zaman $0 \le \rho < 1$ için $\mathbb{P}(w(\lvert g \rvert) \le \rho) = \rho^n$ olur ve $F(g)$'nin yönü düzgün dağılımlıdır ve uzunluktan bağımsızdır. Bu yüzden $F(g)$, @alg:rvd-sphere algoritmasındaki gibi, yuvarda düzgün dağılımlıdır. @exr:cms-extension-constant alıştırmasının 4. maddesi $F$'nin $\sqrt{e/n}$-Lipschitz olduğunu ispatlar. @thm:cms-gauss teoremini $L^2 = \frac en$ ile uygulayın.
:::

$[0, 1]^n$ küpünün çapı $\sqrt n$'dir ve küpün Lipschitz fonksiyonlarının dalgalanmaları sınırlıdır. Yuvarın çapı $2$'dir ve orada dalgalanmalar, küredeki gibi, $1/\sqrt n$ mertebesindedir.

::: remark rem:cms-orthogonal (Ortogonal grup)
$SO(n)$, determinantı $1$ olan ortogonal $n \times n$ matrislerin grubu olsun; uzaklık $\lvert U - V \rvert = \big( \sum_{i,j} (u_{ij} - v_{ij})^2 \big)^{1/2}$ olarak alınsın. Bu grup kompakttır, dolayısıyla toplam kütlesi $1$ olan biricik bir Haar ölçüsü vardır (@thm:rmk-haar). $U$'nun dağılımı bu ise ve $f : SO(n) \to \mathbb{R}$ $1$-Lipschitz ise bütün $t \ge 0$ için $\mathbb{P}(\lvert f(U) - \mathbb{E} f(U) \rvert \ge t) \le 2e^{-cnt^2}$ olur. İspat grubun eğriliğini kullanır ve şu kaynaktadır: [@ledoux2001, Bölüm 2]; ayrıca bakınız [@vershynin2018, Kısım 5.2]. Önerme $O(n)$ grubunun tamamı için doğru değildir: determinant orada $1$-Lipschitz'dir ve $1$ ile $-1$ değerlerinin her birini $\frac12$ olasılıkla alır.
:::

::: check chk:cms-spaces
1. @prop:cms-lipschitz-image, $[0, a]^n$ üzerindeki düzgün dağılım için hangi sınırı verir?
2. $[0, 1]^n$ küpü için sınırın, sabit tutulan küçük bir $t$ için $n \to \infty$ iken $0$'a yakınsayamayacağını gösteren bir fonksiyon bulun.
3. $U, V \in O(n)$ matrislerinin determinantları sırasıyla $1$ ve $-1$ olsun. $\lvert U - V \rvert \ge 2$ olduğunu ispatlayın. Determinant $O(n)$ üzerinde neden $1$-Lipschitz'dir?
:::
