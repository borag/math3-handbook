---
title: "Çözümler"
source: content/N15-several-complex-variables/02-hartogs-extension/solutions.md
source_hash: "9f7095ac"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:hart-opening
1. $z = w$ ya da $z = -w$ olan bütün noktalarda. Bunlar orijinden geçen iki doğrudur.
2. $a_0(z) = \frac{\sin z}{z}$'dir ve $f$, $w$'ye bağlı olmadığından $k \ge 1$ için $a_k = 0$'dır. $z \to 0$ için $a_0(z) \to 1$ elde ederiz.
3. $z = 0$ için integral, $f$'nin $z = 0$, $\lvert \zeta \rvert = \frac12$ çemberi üzerindeki değerlerini gerektirir. Bu çember çıkarılan doğrunun içindedir, dolayısıyla $f$'nin orada değeri yoktur. Aynısı bu doğrudaki öteki her çember için de doğrudur.
:::

::: answer chk:hart-figure
1. Eksik hacim $\pi^2 (1 - a^2) a^2$'dir. $t = a^2$ ile $t (1 - t)$ fonksiyonu $t = \frac12$'de en büyüktür. Demek ki $a = \frac{1}{\sqrt2}$'dir ve $\pi^2$ hacminin dörtte biri eksiktir.
2. Şekil, $b < \lvert w \rvert < 1$ olan $(\frac34, w)$ noktalarını da içerir. Fonksiyon orada holomorf değildir, dolayısıyla teorem onun hakkında hiçbir şey söylemez.
3. $\lvert w \rvert < c$ için $\frac{z}{\zeta (\zeta - w)}$'nin çember üzerindeki integrali 0'dır. $w \ne 0$ için 0'daki ve $w$'deki rezidüler $- \frac zw$ ve $\frac zw$'dir, $w = 0$ için ise $\frac{z}{\zeta^2}$ fonksiyonunun rezidüsü 0'dır. $\zeta^2$ kısmı $w^2$ verir. Demek ki integral $w^2$'dir. $f$'yi genişletmez, çünkü $z \ne 0$ için $\frac zw$ 0 değildir.
:::

::: answer chk:hart-reinhardt
1. Hayır. $(2, 0)$ noktası kümededir, $(-2, 0)$ değildir.
2. $c_{(-1, 0)} = 1$ ve $c_{(1, 1)} = 1$'dir, bütün ötekiler 0'dır. Bölge $z = 0$ olan bir nokta içermez.
3. Seri $\sum_k (zw)^k$'dir. Ancak ve ancak $\lvert zw \rvert < 1$ ise yakınsar ve bu küme açıktır. Demek ki $G = \{ \lvert zw \rvert < 1 \}$'dir ve $\log \lvert G \rvert$, $s + t < 0$ yarı düzlemidir.
:::

::: answer chk:hart-pompeiu
1. $\frac{\partial f}{\partial \bar\zeta} = \zeta$'dır. Birinci terim $\frac{1}{2\pi i} \int_{\lvert \zeta \rvert = 1} \frac{d\zeta}{\zeta} = 1$'dir. İkincisi $- \frac1\pi \int_\Delta 1 \, d\lambda = -1$'dir. Toplam $0 = f(0)$'dır.
2. $h$ bir tam fonksiyon olmak üzere, tam olarak $v = u + h$ fonksiyonları. $v - u$ farkının $\bar\partial$-türevi 0'dır ve fark $C^1$ sınıfındandır, dolayısıyla bir tam fonksiyondur.
3. $\varphi$ fonksiyonu bu $f$ için kompakt destekli bir çözümdür. Demek ki @cor:hart-moments bütün momentlerin 0 olduğunu söyler.
:::

::: answer chk:hart-compact
1. Evet, çünkü $\varphi$ yalnızca $w$'ye bağlıdır ve $d\bar w \wedge d\bar w = 0$'dır. $\varphi(w)$ katsayısı $z$'ye bağlı değildir. Demek ki $\varphi \ne 0$ için form $\mathbb{C}^2$ üzerinde kompakt destekli değildir.
2. $j < n$ için $\bar\partial_j f_n = \bar\partial_n f_j$ adımı. Koşul olmadan $u$ yine $C^k$ sınıfındandır, $\bar\partial_n u = f_n$'dir ve büyük $\lvert z' \rvert$ için $u(z', \cdot) = 0$'dır. Ama öteki denklemler yanlış olabilir.
3. Evet. @ex:hart-shell-form içinde $\lvert (z, w) \rvert < 1$ deliği $u = \chi$'nin desteğinin içindedir, $f$'nin desteğinin içinde değildir. İspat, $u$'nun desteğinin en çok, tümleyeninin sınırlı bileşenleriyle birlikte $\operatorname{supp} f$ olduğunu gösterir.
:::

::: answer chk:hart-extension
1. Evet. $w \ne 0$ olan bütün noktalar bağlantılı bir küme oluşturur ve $\frac12 < \lvert z \rvert < 1$ olan her $(z, 0)$ noktası bu kümeye $w$ yönünde kısa bir doğru parçasıyla bağlanır. $\frac1w$ fonksiyonu $\Omega \setminus K$ üzerinde holomorf değildir, çünkü bu küme $w = 0$ olan noktalar içerir. Demek ki çelişki yoktur.
2. “$f$'yi genişletir” parçasının sonunda: $F = f$ eşitliği yalnızca $V \cap \Omega$ üzerinde bilinir ve özdeşlik teoremi onu bütün $\Omega \setminus K$'ye taşır. Bağlantılılık, $\Omega$'nın bağlantılı olduğunu göstermek için yeniden kullanılır.
3. O zaman $\Omega$ üzerinde $F = f$'dir, çünkü genişleme tek türlü belirlidir. @eq:hart-correction gereğince $\Omega$ üzerinde $u = f - (1 - \chi) f = \chi f$'dir.
:::

::: answer chk:hart-removable
1. Evet, $B_2$ bölgesi üzerinde $g = zw$ ile @cor:hart-connected gereğince.
2. Evet. Sürekli bir fonksiyon her noktanın yakınında sınırlıdır, dolayısıyla @thm:hart-riemann, $f$'nin $\Omega \setminus Z$'den bir $F \in \mathcal{O}(\Omega)$ genişlemesini verir. $F$ ve $f$ fonksiyonları $\Omega$ üzerinde süreklidir ve yoğun $\Omega \setminus Z$ kümesi üzerinde uyuşur. Demek ki $f = F$'dir.
3. $\operatorname{Im} z > 0$ için $f = 1$ ve $\operatorname{Im} z < 0$ için $f = 0$ alın. Küme, holomorf bir fonksiyonun sıfır kümesi değildir. Geçersiz olan adım çemberdir: kümenin içinde olmayan bir doğrudaki $a$ merkezli her küçük çember kümeyle kesişir.
:::

::: answer chk:hart-dolbeault
1. Tip, $q + 1 \le 1$ ile $(p, q + 1)$'dir. Demek ki $q = 0$'dır ve $p = 0$ ya da $p = 1$'dir. $f = g \, d\bar z$ ya da $f = g \, d\bar z \wedge dz$ yazın ve $G$, bir $\psi$ kesme fonksiyonuyla $\psi g$'nin @eq:hart-transform Cauchy dönüşümü olsun. O zaman $u = G$ ya da $u = G \, dz$ denklemi çözer.
2. Son diferansiyel $d\bar w$'dir ve $f = d\bar w \wedge (- \bar w \, d\bar z)$'dir, dolayısıyla $g = - \bar w \, d\bar z$ ve $h = 0$'dır. Katsayı için $\frac{\partial G}{\partial \bar w} = - \bar w$ olan bir $G$ gerekir. $u = - \frac12 \bar w^2 \, d\bar z$ alın. O zaman $\bar\partial u = - \bar w \, d\bar w \wedge d\bar z = \bar w \, d\bar z \wedge d\bar w = f$'dir. Cauchy dönüşümü başka bir $G$ verirdi; bu, $w$'ye göre holomorf olan bir fonksiyon kadar farklıdır.
3. Her $v_m$ pek çok çözümden biridir. Bunlardan ikisi, $\bar\partial$'si 0'a eşit olan bir form kadar farklıdır ve bu form büyük olabilir. Demek ki $v_m$'ler yakınsamak zorunda değildir.
:::

::: answer chk:hart-punctured
1. $(1, 0)$'da $f = d\bar w$, $(0, 1)$'de $f = - d\bar z$'dir.
2. İkisi de tamdır. @eq:hart-first gereğince $zf = \bar\partial (\bar w / N)$'dir. $zw$ fonksiyonu holomorftur, dolayısıyla $z^2 w f = \bar\partial (z w \bar w / N)$'dir.
3. Evet. Bu küme üzerinde $z \ne 0$'dır, dolayısıyla $u = \frac{\bar w}{zN}$, @eq:hart-first gereğince bir çözümdür.
:::

## Alıştırmalar

::: solution exr:hart-four-sets
$s = \log \lvert z \rvert$ ve $t = \log \lvert w \rvert$ olsun.

1. Resim bir üçgendir. Logaritmaların kümesi $e^s + e^t < 1$'dir. $e^s + e^t$ fonksiyonu dışbükeydir, dolayısıyla küme dışbükeydir.
2. Logaritmaların kümesi $e^{s/2} + e^{t/2} < 1$'dir ve aynı nedenle dışbükeydir. $\lvert z \rvert$ ve $\lvert w \rvert$ düzlemindeki resim dışbükey değildir: sınır eğrisi orijine doğru bükülür.
3. Küme $s < t < 0$'dır. Dışbükeydir.
4. Küme $s, t < 0$ ile ve $s < - \log 2$ ya da $t < - \log 2$ ile verilir. $(-0.1, -1)$ ve $(-1, -0.1)$'i içerir, ama $\log 2 > 0.69$ olduğundan $(-0.55, -0.55)$ orta noktasını içermez. Demek ki dışbükey değildir.

1, 2 ve 3 numaralı kümeler logaritmik dışbükeydir, 4 numaralı küme değildir.
:::

::: solution exr:hart-double-power
Seri $\sum_k (z w^2)^k$'dir. Ancak ve ancak $\lvert z \rvert \lvert w \rvert^2 < 1$ ise yakınsar. Bu küme açıktır, dolayısıyla yakınsaklık bölgesidir. Logaritmalar düzleminde bu, $s + 2t < 0$ yarı düzlemidir.

Toplam $\frac{1}{1 - z w^2}$'dir. Bir sınır noktasında $\lvert z w^2 \rvert = 1$'dir. $z w^2 \ne 1$ ise formül noktanın yakınında holomorf bir fonksiyon tanımlar ve genişleme budur. $z w^2 = 1$ ise toplam noktanın yakınında sınırlı değildir ve genişleme yoktur.
:::

::: solution exr:hart-segment
*Madde 1.* $p$ ve $q$, $B \setminus K$'nin iki noktası olsun ve $K$, $L$ gerçek doğrusu üzerinde bulunsun. $p$'den bir $m$ noktasına giden doğru parçası $K$ ile kesişiyorsa $m$, $p$ ve $L$'den geçen gerçek düzlemdedir ($p \in L$ ise $L$ üzerindedir). Aynısı $q$ için de doğrudur. Yuvar, gerçek boyutu $2n \ge 4$ olan bir açık kümedir, dolayısıyla iki düzlem onu örtmez. İkisinin de dışında bir $m \in B$ seçin. $p$'den $m$'ye ve $m$'den $q$'ya giden iki doğru parçası $B$ içindedir ve $K$'den kaçınır. Demek ki $B \setminus K$ bağlantılıdır. $K$ doğru parçası kompakttır ve @thm:hart-extension genişlemeyi verir.

*Madde 2.* $K$ kümesi $B_2$ içinde kapalıdır ve boş küme dışında hiçbir açık küme içermez. Demek ki $f$'yi her $a = (0, x) \in K$ noktasının yakınında genişletmek yeter: komşuluklardan ikisinin kesiştiği yerde genişlemeler yoğun bir küme üzerinde uyuşur.

$P = \{ \lvert z \rvert < \delta , \lvert w - x \rvert < \delta \}$ bidiski $B_2$ içinde olacak biçimde $\delta > 0$ seçin. Şimdi diskteki değişken $z$'dir ve $z'$'nün yerini $w$ alır. $D = \{ \lvert w - x \rvert < \delta \}$ olsun, $D_0$, $D$'nin $\operatorname{Im} w \ne 0$ olan kısmı olsun ve $b = 0$, $R = \delta$ olsun. @thm:hart-figure teoreminin $H$ kümesi, $P$'nin $\operatorname{Im} w \ne 0$ ya da $z \ne 0$ olan bütün noktalarından oluşur. Bu, $P \setminus K$'dir. Demek ki $f$, $P$'ye genişler.
:::

::: solution exr:hart-radial
$z \ne 0$ olsun. $\zeta = s e^{i\theta}$ kutupsal koordinatlarıyla (@thm:cvar-polar)
$$ u(z) = \frac1\pi \int_0^\infty \varphi(s) \, s \int_0^{2\pi} \frac{d\theta}{z - s e^{i\theta}} \, ds . $$
$s < \lvert z \rvert$ ise $\zeta \mapsto \frac{1}{z - \zeta}$, $\lvert \zeta \rvert \le s$ diskinin yakınında holomorftur. @prop:cif-mean-value gereğince içteki integral $\frac{2\pi}{z}$'dir. $s > \lvert z \rvert$ ise, $\lvert \zeta \rvert = s$ üzerinde düzgün olarak,
$$ \frac{1}{z - \zeta} = - \sum_{k \ge 0} \frac{z^k}{\zeta^{k+1}} $$
açılımı geçerlidir. $e^{-i(k+1)\theta}$'nın integrali her $k \ge 0$ için 0'dır, dolayısıyla içteki integral 0'dır. Tek bir $s = \lvert z \rvert$ değeri önemli değildir. Bu, $u(z) = \frac2z \int_0^{\lvert z \rvert} \varphi(s) \, s \, ds$ verir.

Hesap yalnızca $\varphi$'nin sınırlı ve ölçülebilir olmasını gerektirir, dolayısıyla $[0, 1)$ üzerinde $\varphi = 1$ ve ondan sonra 0 için de doğrudur. $\lvert z \rvert \le 1$ için $\frac2z \cdot \frac{\lvert z \rvert^2}{2} = \bar z$, $\lvert z \rvert > 1$ için $\frac2z \cdot \frac12 = \frac1z$ verir. Bu, @ex:hart-disc örneğidir.
:::

::: solution exr:hart-zeros-compact
$Z$'nin kompakt olduğunu varsayın. O zaman $Z \ne \mathbb{C}^n$'dir, dolayısıyla $f$ özdeş olarak 0 değildir ve @cor:hart-connected gereğince $\mathbb{C}^n \setminus Z$ bağlantılıdır. $\frac1f$ fonksiyonu onun üzerinde holomorftur. $\Omega = \mathbb{C}^n$ ve $K = Z$ ile @thm:hart-extension gereğince bir $F \in \mathcal{O}(\mathbb{C}^n)$ genişlemesi vardır. $\mathbb{C}^n \setminus Z$ üzerinde, @thm:hsev-identity gereğince de $\mathbb{C}^n$ üzerinde $F f = 1$'dir. Ama $Z$'nin bir noktasında çarpım 0'dır. Demek ki $Z$ kompakt değildir.
:::

::: solution exr:hart-root-bound
$zf$ fonksiyonu $z \ne 0$ için holomorftur ve $\lvert zf \rvert \le \lvert z \rvert^{1/2} \le 1$'dir. @thm:hart-riemann gereğince bir $h \in \mathcal{O}(\Delta^2)$ genişlemesi vardır. $\lvert h(z, w) \rvert \le \lvert z \rvert^{1/2}$'den bütün $w$'ler için $h(0, w) = 0$ elde ederiz.

$h = \sum c_{jk} z^j w^k$, $\Delta^2$ üzerindeki Taylor serisi olsun. O zaman bütün $k$'ler için $c_{0k} = 0$'dır. $\sum_{j \ge 1} c_{jk} z^{j-1} w^k$ serisi $\Delta^2$'nin $z \ne 0$ olan her noktasında mutlak yakınsar, dolayısıyla @lem:hart-abel gereğince bütün $\Delta^2$ üzerinde holomorf bir $F$ fonksiyonuna yakınsar. $z \ne 0$ için $F = \frac hz = f$'dir.

$w \in \Delta$ ve $0 < r < 1$'i sabitleyin. $\lvert z \rvert \le r$ üzerinde $F(\cdot, w)$ için maksimum ilkesi gereğince, $\lvert z \rvert \le r$ için $\lvert F(z, w) \rvert \le r^{-1/2}$'dir. $r \to 1$ alın. Bu, $\Delta^2$ üzerinde $\lvert F \rvert \le 1$ verir.
:::

::: solution exr:hart-values
$S$ üzerinde $F = f$ olduğundan $f$'nin her değeri $F$'nin bir değeridir. $c$, $f$'nin $S$ üzerinde almadığı bir sayı olsun. O zaman $\frac{1}{f - c} \in \mathcal{O}(S)$'dir ve @cor:hart-isolated gereğince bir $g \in \mathcal{O}(B(0, R))$ genişlemesi vardır. $S$ üzerinde, @thm:hsev-identity gereğince de yuvar üzerinde $g \cdot (F - c) = 1$'dir. Demek ki $F$ de $c$ değerini almaz.

$n = 1$ için $r < \lvert z \rvert < R$ dairesel halkası üzerinde $f(z) = z$ olsun. $F(z) = z$ genişlemesi 0 değerini alır, $f$ almaz.
:::

::: solution exr:hart-triangle
$\lvert T \rvert$ kümesi $0 \le \rho_1 < \rho_2 < 1$ ile verilir ve dışbükeydir. Demek ki $T$ bağlantılıdır ve bir Reinhardt bölgesidir.

1. Ancak ve ancak $j < 0$ ise. $T$ bölgesi $z = 0$ olan noktalar içerir, dolayısıyla @thm:hart-laurent teoreminin 2 numaralı maddesi gereğince $j < 0$ için $c_{jk} = 0$'dır. $j \ge 0$ ve her $k \in \mathbb{Z}$ için $z^j w^k$ fonksiyonu, orada $w \ne 0$ olduğundan, $T$ üzerinde holomorftur ve katsayısı 1'dir.
2. $\lvert f \rvert \le M$ olsun. $j \ge 0$ için @eq:hart-laurent formülünü, $0 < \rho < 1$ olmak üzere, $\frac{\rho}{2}$ ve $\rho$ yarıçaplarıyla alın. Şunu elde ederiz:
$$ \lvert c_{jk} \rvert \le M \Bigl( \frac\rho2 \Bigr)^{-j} \rho^{-k} = 2^j M \rho^{-(j + k)} . $$
$j + k < 0$ için sağ yan $\rho \to 0$ limitinde 0'a gider. Demek ki $c_{jk} = 0$'dır.
3. $T$ üzerinde $\lvert \frac{z^2}{w} \rvert = \lvert z \rvert \frac{\lvert z \rvert}{\lvert w \rvert} \le \lvert z \rvert$'dir. Demek ki fonksiyon 1 ile sınırlıdır ve orijinde 0'a gider. Bir $F \in \mathcal{O}(\Delta^2)$ genişlemesinin olduğunu varsayın. $F$'nin Taylor serisi her $T_\rho \subset T$ simidi üzerinde normal yakınsar, dolayısıyla @thm:hart-laurent teoreminin 4 numaralı maddesi gereğince $T$ üzerindeki Laurent serisidir. Ama bu seri tek bir $z^2 w^{-1}$ teriminden oluşur ve bir Taylor serisi değildir. Demek ki genişleme yoktur.
:::

::: solution exr:hart-three
$\log 2$ birimiyle üç çeyrek düzlemin köşeleri $(0, 3)$, $(2, 2)$ ve $(3, 0)$'dır. Ortadaki köşe, öteki ikisinden geçen $s + t = 3$ doğrusunun üstündedir. Demek ki örtünün iki eğik kenarı vardır: ilk iki köşeden geçen $s + 2t = 6$ doğrusu ve son iki köşeden geçen $2s + t = 6$ doğrusu. Bu şunu verir:
$$ \hat\Omega = \{ \lvert z \rvert < 8 , \ \lvert w \rvert < 8 , \ \lvert z \rvert \lvert w \rvert^2 < 64 , \ \lvert z \rvert^2 \lvert w \rvert < 64 \} . $$
$m(\rho)$, $\lvert z \rvert = \rho$ iken $\lvert w \rvert$'nin üst sınırı olsun. @eq:hsev-volume gereğince hacim $2\pi^2 \int \rho \, m(\rho)^2 \, d\rho$'dur.

$\Omega$ için bu sınır $\rho = 1$'e kadar 8, sonra $\rho = 4$'e kadar 4, sonra $\rho = 8$'e kadar 1'dir. Demek ki
$$ \lambda(\Omega) = 2\pi^2 \Bigl( \frac{64}{2} + 16 \cdot \frac{15}{2} + \frac{48}{2} \Bigr) = 2\pi^2 \cdot 176 = 352 \pi^2 . $$
$\hat\Omega$ için bu sınır $\rho = 1$'e kadar 8, sonra $\rho = 4$'e kadar $\frac{8}{\sqrt\rho}$, sonra $\rho = 8$'e kadar $\frac{64}{\rho^2}$'dir. Demek ki
$$ \lambda(\hat\Omega) = 2\pi^2 \Bigl( 32 + \int_1^4 64 \, d\rho + \int_4^8 \frac{4096}{\rho^3} \, d\rho \Bigr) = 2\pi^2 (32 + 192 + 96) = 640 \pi^2 . $$

$(2, 2)$ ile ortadaki köşe $(1, 1)$'dir ve $s + t = 3$ doğrusunun altındadır. Demek ki örtüye hiçbir şey eklemez ve $\hat\Omega = \{ \lvert z \rvert < 8, \lvert w \rvert < 8, \lvert zw \rvert < 8 \}$'dir. Hacimler şunlardır:
$$ \lambda(\Omega) = 2\pi^2 \Bigl( 32 + 4 \cdot \frac32 + \frac{60}{2} \Bigr) = 136 \pi^2 , \qquad \lambda(\hat\Omega) = 2\pi^2 \Bigl( 32 + \int_1^8 \frac{64}{\rho} \, d\rho \Bigr) = 64 \pi^2 (1 + 6 \log 2) \approx 330.17 \, \pi^2 . $$
:::

::: solution exr:hart-moment-bumps
*Madde 1.* Kutupsal koordinatlarla
$$ m_j(f_k) = \int_0^\infty s^{j + k + 1} \varphi(s) \, ds \int_0^{2\pi} e^{i(j - k)\theta} \, d\theta . $$
Bu, $j \ne k$ için 0'dır. $j = k$ için $\mu_k = 2\pi \int_0^\infty s^{2k+1} \varphi(s) \, ds$'dir ve $\varphi \ge 0$ sürekli olduğundan ve özdeş olarak 0 olmadığından $\mu_k > 0$'dır.

*Madde 2.* $0 \le k \le N$ için $c_k = \frac{m_k}{\mu_k}$ koyun. $f - \sum c_k f_k$ fonksiyonu $C^1_c(\mathbb{C})$ içindedir. Momentleri $j \le N$ için $m_j - c_j \mu_j = 0$, $j > N$ için $m_j = 0$'dır. @cor:hart-moments gereğince kompakt destekli bir çözüm vardır.

*Madde 3.* $f(\zeta) = \varphi(\zeta - 1)$ olsun. O zaman
$$ m_j = \int_{\mathbb{C}} (\zeta + 1)^j \varphi(\zeta) \, d\lambda(\zeta) = \mu_0 , $$
çünkü $k = 0$ ile madde 1 gereğince $(\zeta + 1)^j$'nin yalnızca $\zeta^0$ terimi bir katkı verir. Demek ki bütün $m_j$'ler $\mu_0 > 0$'dır. Sonlu bir $\sum c_k f_k$ toplamının 0 olmayan yalnızca sonlu sayıda momenti vardır, dolayısıyla farkın 0 olmayan momentleri vardır. @cor:hart-moments gereğince kompakt destekli çözümü yoktur.
:::

::: solution exr:hart-submanifold
$k \ge 1$ olduğunu varsayın. Bir $z_j$ koordinatını sabitleyin. $p$, $M$'nin bir noktası olsun. @def:hsev-submanifold gereğince $p$'nin $M$ içindeki bir $M_p$ komşuluğu, $\mathbb{C}^k$ içindeki bir yuvarın, $G(0) = p$ olan birebir bir $G$ holomorf dönüşümü altındaki görüntüsüdür. $z_j \circ G$ fonksiyonu yuvar üzerinde holomorftur. $\lvert z_j(p) \rvert$, $\lvert z_j \rvert$'nin $M_p$ üzerindeki maksimumuysa @thm:hsev-maximum gereğince $z_j$, $M_p$ üzerinde sabittir.

$C$, $M$'nin bir bileşeni olsun. $M$ içinde kapalıdır, dolayısıyla kompakttır. Her $M_p$ bağlantılıdır, dolayısıyla $C$, her $p \in C$ için $M_p$'yi içerir. $p \in C$, $\lvert z_j \rvert$'nin $C$ üzerindeki maksimumunu aldığı bir nokta olsun ve $A$, $z_j(q) = z_j(p)$ olan bütün $q \in C$'lerin kümesi olsun. $C$ içinde kapalıdır ve boş değildir. $q \in A$ ise $\lvert z_j \rvert$, $C$ üzerindeki maksimumunu $q$'da da alır, dolayısıyla $z_j$, $M_q$ üzerinde sabittir ve $M_q \subseteq A$'dır. Demek ki $A$, $C$ içinde açıktır. $C$ bağlantılı olduğundan $A = C$'dir ve $z_j$, $C$ üzerinde sabittir.

Bu her $j$ için doğrudur, dolayısıyla $C$ tek bir noktadır. Ama $C$ bir $M_p$ içerir ve bu küme $k \ge 1$ için sonsuzdur. Demek ki $k = 0$'dır. O zaman $M$'nin her noktasının, $M$'nin başka hiçbir noktasını içermeyen bir komşuluğu vardır. Bu komşuluklardan sonlu sayıda olanı kompakt $M$ kümesini örter, dolayısıyla $M$ sonludur.
:::

::: solution exr:hart-l2
$\Omega = \Delta^2 \setminus \{ z = 0 \}$ kümesi bir Reinhardt bölgesidir. $\sum c_{jk} z^j w^k$, $f$'nin Laurent serisi olsun. Burada $k \ge 0$'dır, çünkü $\Omega$, $w = 0$ olan noktalar içerir. $0 < \rho_1, \rho_2 < 1$ için @eq:hart-laurent formülünü açılarla yazın ve Cauchy-Schwarz eşitsizliğini kullanın:
$$ \lvert c_{jk} \rvert^2 \rho_1^{2j} \rho_2^{2k} \le \frac{1}{(2\pi)^2} \int_0^{2\pi} \int_0^{2\pi} \lvert f(\rho_1 e^{i\theta_1}, \rho_2 e^{i\theta_2}) \rvert^2 \, d\theta_1 \, d\theta_2 . $$
$\rho_1 \rho_2$ ile çarpın ve $0 < \rho_1, \rho_2 < 1$ üzerinden integral alın:
$$ \lvert c_{jk} \rvert^2 \int_0^1 \rho_1^{2j + 1} \, d\rho_1 \int_0^1 \rho_2^{2k + 1} \, d\rho_2 \le \frac{1}{(2\pi)^2} \int \lvert f \rvert^2 \, d\lambda < \infty . $$
$j \le -1$ için sol yandaki birinci integral sonsuzdur, ikincisi pozitiftir. Demek ki $j < 0$ için $c_{jk} = 0$'dır. Seri, $\Omega$'nın her noktasında yakınsayan bir kuvvet serisidir. @lem:hart-abel gereğince $\Delta^2$ üzerinde yakınsar ve toplamı genişlemedir.

Birinci kuvvet için bu yetmez. $\frac1z$ fonksiyonu genişlemez ve @eq:hsev-volume gereğince $\int \frac{1}{\lvert z \rvert} \, d\lambda = 4\pi^2 \int_0^1 d\rho_1 \int_0^1 \rho_2 \, d\rho_2 = 2\pi^2$'dir.
:::

::: solution exr:hart-points
1. Bu bölümün `Extend` fonksiyonu şu hataları verir:

| $N$ | $c = 0.6$ | $c = 0.7$ |
|---|---|---|
| 8 | $1.69 \cdot 10^{-2}$ | $4.10 \cdot 10^{-2}$ |
| 16 | $6.58 \cdot 10^{-5}$ | $5.24 \cdot 10^{-4}$ |
| 32 | $1.00 \cdot 10^{-9}$ | $9.38 \cdot 10^{-8}$ |

2. $\frac{0.3}{c}$ oranı azalır, $\frac{c}{1.2}$ artar. Demek ki büyük olanı, ikisinin eşit olduğu yerde, yani $c^2 = 0.36$ ve $c = 0.6$ için en küçüktür. O zaman iki oran da $\frac12$'dir. $c = 0.7$ için büyük oran $\frac{0.7}{1.2} \approx 0.583$'tür. 8'den 16 noktaya geçerken $2^{-8} \approx 0.0039$ ve $0.583^8 \approx 0.0134$ çarpanlarını bekleriz. Tablo 0.0039 ve 0.0128 çarpanlarını verir.
:::

::: solution exr:hart-zero-q
Tümevarım parametreler gerektirdiğinden, $q$ üzerinden tümevarımla daha güçlü bir ifade ispatlarız.

*İddia.* $1 \le q < n$ olsun ve $m \ge 0$ ile $T \subseteq \mathbb{C}^m$ açık olsun. $f$, $z \in \mathbb{C}^n$ değişkeninde $(0, q)$ tipinde, katsayıları $(z, t) \in \mathbb{C}^n \times T$'nin pürüzsüz fonksiyonları olan, $t$'ye göre holomorf olan ve $\lvert z \rvert > R$ için 0 olan bir form olsun. Her $t$ için, $z$ değişkenlerinde $\bar\partial f = 0$ olsun. O zaman bir $R_1$ sayısı ve $(0, q - 1)$ tipinde, $\bar\partial u = f$ olan, katsayıları $(z, t)$'ye göre pürüzsüz, $t$'ye göre holomorf ve $\lvert z \rvert > R_1$ için 0 olan bir $u$ formu vardır.

Alıştırma, parametrenin olmadığı $m = 0$ durumudur.

*$q = 1$ durumu.* $u$, $f_n$'nin $z_n$'ye göre Cauchy dönüşümü olsun. @prop:hart-transform gereğince $(z, t)$'ye göre pürüzsüz ve $t$'ye göre holomorftur. Her $t$ için @thm:hart-compact ispatındaki fonksiyondur. Demek ki $\bar\partial u = f$'dir ve $\lvert z \rvert > R$ için $u = 0$'dır.

*$q \ge 2$ için Cauchy dönüşümü.* İddia $q - 1$ ve bütün boyutlar için doğru olsun. $w = z_n$ ile $z = (z', w)$ yazın ve $\bar\partial'$, $z'$ değişkenlerindeki $\bar\partial$ operatörü olsun. $g$ ve $h$, $d\bar w$ içermemek üzere, $f = d\bar w \wedge g + h$ yazın. $G$, katsayıları $g$'nin katsayılarının $w$'ye göre Cauchy dönüşümleri olan form olsun. Tipi $(0, q - 1)$'dir; $(z, t)$'ye göre pürüzsüz, $t$'ye göre holomorftur ve $\lvert z' \rvert > R$ için 0'dır. Şunlar geçerlidir:
$$ \bar\partial G = d\bar w \wedge g + \bar\partial' G , \qquad f - \bar\partial G = h - \bar\partial' G . $$
$k = h - \bar\partial' G$ olsun. Bu form $\bar\partial$-kapalıdır ve $d\bar w$ içermez. $\bar\partial k$'nin $d\bar w$ içeren terimleri, $k$'nin katsayılarının bütün $w \in \mathbb{C}$ için $w$'ye göre holomorf olduğunu gösterir. Sabit $z'$ ve $t$ için bunlar $\lvert w \rvert \to \infty$ limitinde 0'a gider. Orada $h$ formu 0'dır. $\bar\partial' G$'nin katsayıları, @prop:hart-transform önermesinin 2 numaralı maddesi gereğince, kompakt destekli fonksiyonların Cauchy dönüşümlerinin toplamlarıdır. Liouville teoremi gereğince $k = 0$'dır. Demek ki $\bar\partial G = f$'dir.

*Destek.* $G$ formu büyük $\lvert w \rvert$ için 0 olmak zorunda değildir. $\lvert w \rvert > R$ için $g = 0$ ve $h = 0$'dır. Demek ki $G$ orada $w$'ye göre holomorftur ve $\bar\partial' G = h - k = 0$'dır. Şimdi $q - 1$ için iddiayı $z' \in \mathbb{C}^{n-1}$ değişkenlerinde, $\{ \lvert w \rvert > R \} \times T$ içindeki $(w, t)$ parametreleriyle kullanın. $1 \le q - 1 < n - 1$ olduğundan buna izin vardır. Bir $R_1$ ve, $\lvert w \rvert > R$ için, $z'$ değişkeninde $(0, q - 2)$ tipinde, $\bar\partial' V = G$ olan bir $V$ formu elde ederiz. $w$ ve $t$'ye göre holomorftur ve $\lvert z' \rvert > R_1$ için 0'dır. Demek ki $\bar\partial V = G$ de geçerlidir.

$\chi$, $\mathbb{C}$ üzerinde $\lvert w \rvert \le R + 1$ için $\chi(w) = 0$ ve $\lvert w \rvert \ge R + 2$ için $\chi(w) = 1$ olan pürüzsüz bir fonksiyon olsun. 0 ile devam ettirilen $\chi V$ formu $\mathbb{C}^n \times T$ üzerinde pürüzsüzdür. Şunu koyun:
$$ u = G - \bar\partial (\chi V) . $$
O zaman $\bar\partial u = \bar\partial G = f$'dir ve $u$, $t$'ye göre holomorftur. $\lvert w \rvert > R + 2$ için $u = G - \bar\partial V = 0$'dır. $\lvert z' \rvert > \max(R, R_1)$ için $G = 0$ ve $V = 0$'dır, dolayısıyla $u = 0$'dır. Demek ki $u$, bir sayıdan büyük bütün $\lvert z \rvert$'ler için 0'dır ve iddia ispatlanmıştır.

*$q = n$ durumu.* $\varphi \in C^\infty_c(\mathbb{C}^n)$ ve $\int \varphi \, d\lambda \ne 0$ ile $f = \varphi \, d\bar z_1 \wedge \cdots \wedge d\bar z_n$ olsun. O zaman $(0, n + 1)$ tipinde form olmadığından $\bar\partial f = 0$'dır. $u$, $(0, n - 1)$ tipinde, kompakt destekli ve $\bar\partial u = f$ olan pürüzsüz bir form olsun. $u$'nun her katsayısı bir $j$'ye, eksik olan $d\bar z_j$ diferansiyeline, aittir. $u_j$ bu katsayıysa $\varphi = \sum_j \pm \bar\partial_j u_j$'dir. $\bar\partial_j u_j$'nin $\mathbb{C}^n$ üzerinden integrali 0'dır: önce $z_j$'nin iki gerçek koordinatına göre integral alın (@thm:fub-fubini). Demek ki $\int \varphi \, d\lambda = 0$'dır ve bu yanlıştır. Demek ki böyle bir $u$ yoktur.
:::

::: solution exr:hart-meromorphic
*Madde 1.* $z \in D_0$'ı sabitleyin. $b < \lvert w \rvert < 1$ için $q_z(w) f(z, w) = \sum_i \sum_l q_i a_l(z) w^{l + i}$'dir. $w^{-k}$'nin katsayısı $\sum_i q_i a_{-k-i}(z)$'dir. Bu fonksiyon $\Delta$ üzerinde holomorf bir fonksiyona genişler, dolayısıyla @prop:laur-uniqueness gereğince $k \ge 1$ olan bütün katsayılar 0'dır.

*Madde 2.* @thm:hart-figure ispatındaki gibi her $a_l(z) = \frac{1}{2\pi i} \int_{\lvert \zeta \rvert = c} f(z, \zeta) \zeta^{-l-1} \, d\zeta$, $D$ üzerinde holomorftur. $A(z)$, satırları $k = 1, 2, 3, \ldots$, sütunları $i = 0, \ldots, m$ ve elemanları $a_{-k-i}(z)$ olan matris olsun. Madde 1 gereğince $z \in D_0$ için $A(z)$'nin sütunları doğrusal bağımlıdır. Demek ki $A$'nın $m + 1$ satırının her determinantı $D_0$ üzerinde 0'dır. $D$ üzerinde holomorftur, dolayısıyla @thm:cif-identity gereğince $D$ üzerinde 0'dır.

$A$'nın bütün elemanları $D$ üzerinde 0 ise $q_0 = 1$ ve $i \ge 1$ için $q_i = 0$ alın. Değilse $r$, $A$'nın $r$ satırından ve $r$ sütunundan oluşan bir determinantın $D$ üzerinde özdeş olarak 0 olmadığı en büyük sayı olsun. O zaman $1 \le r \le m$'dir. Böyle $k_1, \ldots, k_r$ satırlarını ve $I$ sütunlarını, ayrıca bir $i_0 \notin I$ sütununu sabitleyin. Her $k \ge 1$ için, sütunları $I \cup \{i_0\}$, satırları $k_1, \ldots, k_r$ ve son satırı $k$ olan $r + 1$ boyutlu determinantı düşünün. $D$ üzerinde 0'dır: $k$, $k_j$'lerden biriyse iki satır eşittir, değilse $r$ en büyük sayıdır. Onu son satır boyunca açın. Bu şunu verir:
$$ \sum_{i \in I \cup \{i_0\}} q_i(z) \, a_{-k-i}(z) = 0 \qquad \text{bütün şu değerler için: } k \ge 1 \text{ ve } z \in D , $$
burada $q_i$, $k_1, \ldots, k_r$ satırlarından oluşan $r$ boyutlu, bir işaretle alınan bir determinanttır. $k$'ye bağlı değildir ve $D$ üzerinde holomorftur. $q_{i_0}$ fonksiyonu, işaret farkıyla, sabitlediğimiz determinanttır, dolayısıyla özdeş olarak 0 değildir. Öteki $i$'ler için $q_i = 0$ koyun.

$Q = \sum_i q_i(z) w^i$ olsun. Her $z \in D$ için $Q f$'nin $w$'ye göre Laurent serisinde negatif kuvvet yoktur. $G$'yi, $f$ yerine $Qf$ ile @eq:hart-integral integraliyle tanımlayın. @thm:hart-figure ispatının ilk iki adımı gereğince $G \in \mathcal{O}(D \times \Delta)$'dır. Sabit $z$ için $(Q f)(z, \cdot)$ fonksiyonu $\Delta$ üzerinde holomorf bir fonksiyona genişler, dolayısıyla Cauchy formülü $b < \lvert w \rvert < 1$ için $G = Q f$ verir.

*Madde 3.* $z_0 \in D_0$ ve $b < c < 1$'i sabitleyin. $h(z, \cdot)$ fonksiyonunun $\lvert w \rvert = c$ çemberi üzerinde sıfırı yoktur. @thm:argp-argument-principle gereğince $\lvert w \rvert < c$ içindeki, mertebeleriyle sayılan sıfırlarının sayısı şudur:
$$ m(z) = \frac{1}{2\pi i} \int_{\lvert w \rvert = c} \frac{1}{h(z, w)} \, \frac{\partial h}{\partial w}(z, w) \, dw . $$
@thm:mct-parameter-continuity gereğince $z$'ye göre süreklidir. Bir tam sayıdır, dolayısıyla $z_0$ merkezli küçük bir $D_0'$ diski üzerinde sabittir. $m$ bu sayı olsun. $z \in D_0'$ için $w_1, \ldots, w_m$, $h(z, \cdot)$'nin sıfırları ve $q_z(w) = \prod_i (w - w_i)$ olsun. Bu, derecesi $m$ olan ve 0 olmayan bir polinomdur. $h(z, \cdot)$'nin $\Delta$ içindeki bütün sıfırları için $\lvert w \rvert \le b$'dir, dolayısıyla bunlar $w_i$'ler arasındadır. Demek ki $\frac{q_z(w)}{h(z, w)}$, $w \in \Delta$'nın holomorf bir fonksiyonuna genişler ve $q_z(w) f(z, w)$ de öyle.
:::

::: solution exr:hart-bochner
$\omega_j = (-1)^{j-1} \, d\bar z_1 \wedge \cdots \wedge \widehat{d\bar z_j} \wedge \cdots \wedge d\bar z_n$ ve $\omega = d\bar z_1 \wedge \cdots \wedge d\bar z_n$ yazın. O zaman $d\bar z_j \wedge \omega_j = \omega$'dır ve $i \ne j$ için $d\bar z_i \wedge \omega_j = 0$'dır. Demek ki $f = \lvert z \rvert^{-2n} \sum_j \bar z_j \omega_j$'dir.

*Madde 1.* $n = 2$ için $\omega_1 = d\bar z_2$ ve $\omega_2 = - d\bar z_1$'dir. Demek ki $f = (\bar z_1 \, d\bar z_2 - \bar z_2 \, d\bar z_1) / \lvert z \rvert^4$'tür ve bu, @eq:hart-form formudur. Genel olarak $\bar\partial \lvert z \rvert^2 = \sum_i z_i \, d\bar z_i$'dir, dolayısıyla
$$ \bar\partial f = \frac{n \omega}{\lvert z \rvert^{2n}} - \frac{n}{\lvert z \rvert^{2n + 2}} \sum_i z_i \, d\bar z_i \wedge \sum_j \bar z_j \omega_j = \frac{n \omega}{\lvert z \rvert^{2n}} - \frac{n \lvert z \rvert^2 \omega}{\lvert z \rvert^{2n + 2}} = 0 . $$

*Madde 2.* $\bar\partial \lvert z \rvert = \frac{1}{2 \lvert z \rvert} \sum_i z_i \, d\bar z_i$'dir, dolayısıyla
$$ \bar\partial \varphi \wedge f = \frac{\chi'(\lvert z \rvert)}{2 \lvert z \rvert} \cdot \frac{\lvert z \rvert^2}{\lvert z \rvert^{2n}} \, \omega = \frac{\chi'(\lvert z \rvert)}{2 \lvert z \rvert^{2n - 1}} \, \omega . $$
$\sigma > 0$, $\mathbb{R}^{2n}$ içindeki birim kürenin yüzey ölçüsü olsun. Kutupsal koordinatlarla (@thm:cvar-polar) katsayının integrali şudur:
$$ \sigma \int_0^\infty \frac{\chi'(s)}{2 s^{2n-1}} \, s^{2n - 1} \, ds = \frac\sigma2 \bigl( \lim_{s \to \infty} \chi(s) - \chi(0) \bigr) = - \frac\sigma2 . $$

*Madde 3.* $u$'nun $\Omega$ üzerinde $(0, n - 2)$ tipinde, $\bar\partial u = f$ olan pürüzsüz bir form olduğunu varsayın. $\bar\partial \varphi$ formu $\lvert z \rvert < 1$ ve $\lvert z \rvert > 2$ için 0'dır. Demek ki orijine 0 ile devam ettirilen $v = \bar\partial \varphi \wedge u$, $\mathbb{C}^n$ üzerinde kompakt destekli pürüzsüz bir formdur. Şu geçerlidir:
$$ \bar\partial v = - \bar\partial \varphi \wedge \bar\partial u = - \bar\partial \varphi \wedge f . $$
Madde 2 gereğince sağ yanın katsayısının integrali $\frac\sigma2 \ne 0$'dır. Ama $\bar\partial v$'nin katsayısı, kompakt destekli pürüzsüz $v_j$ fonksiyonlarıyla $\pm \bar\partial_j v_j$ terimlerinin bir toplamıdır ve @thm:fub-fubini gereğince her birinin integrali 0'dır. Bu bir çelişkidir.
:::

::: solution exr:hart-lines
Bu alıştırmanın adımları bize aittir. [@maneelon2015] makalesi $E(F)$ kümelerini genel olarak inceler ve daha eski sonuçları anar.

*Madde 1.* Burada $P_k(z, w) = k! \prod_{i=1}^k (w - t_i z)$'dir ve bu, $k$. dereceden homojendir. Demek ki $P_k(1, t) = k! \prod_{i \le k} (t - t_i)$'dir. $k \ge j$ için bu, $t = t_j$'de 0'dır. $\sum_k P_k(1, t_j) z^k$ serisinin yalnızca sonlu sayıda terimi vardır, dolayısıyla her yerde yakınsar.

*Madde 2.* $F$ içinde $w^k$'nin katsayısı $k!$'dir. $F$ 0 merkezli bir yuvar üzerinde yakınsasaydı $\sum_k k! \, w^k$ bir $w \ne 0$ için yakınsardı. Ama terimleri 0'a gitmez. $B(0, \varepsilon)$ üzerinde holomorf bir fonksiyonun Taylor serisi $F$ olsaydı @thm:hsev-taylor gereğince $F$ bir polidisk üzerinde yakınsardı. Bu aynı çelişkidir.

*Madde 3.* $m \ge 1$ için $E_m$, bütün $k \ge 1$'ler için $\lvert P_k(1, t) \rvert \le m^k$ olan bütün $t \in \mathbb{C}$'lerin kümesi olsun. $P_k(1, \cdot)$ fonksiyonları polinomdur, dolayısıyla $E_m$ kapalıdır. $\sum_k P_k(1, t) z^k$ serisinin yakınsaklık yarıçapı, ancak ve ancak bütün $k \ge 1$'ler için $\lvert P_k(1, t) \rvert \le m^k$ olan bir $m$ sayısı varsa pozitiftir. Demek ki $E(F) = \bigcup_m E_m$'dir.

$E(F)$ bir disk içersin. O zaman kapalı bir $\overline{D}$ diski içerir ve bu, tam bir metrik uzaydır. Kapalı $E_m \cap \overline{D}$ kümelerinin birleşimidir. @thm:baire-category gereğince bunlardan biri, $\rho > 0$ olan bir $D(t_0, \rho)$ diski içerir. Demek ki $\lvert t - t_0 \rvert < \rho$ ve bütün $k \ge 1$'ler için $\lvert P_k(1, t) \rvert \le m^k$'dir.

$P_k(1, t)$ polinomunun derecesi en çok $k$'dir. Onu $\sum_{l=0}^k b_l (t - t_0)^l$ olarak yazın. Cauchy kestirimleri gereğince $\lvert b_l \rvert \le m^k \rho^{-l}$'dir. $B = \max \bigl( 1, \frac{1 + \lvert t_0 \rvert}{\rho} \bigr)$ olsun. $\lvert t \rvert \le 1$ için
$$ \lvert P_k(1, t) \rvert \le \sum_{l=0}^k m^k \Bigl( \frac{1 + \lvert t_0 \rvert}{\rho} \Bigr)^l \le (k + 1) (m B)^k \le (2 m B)^k . $$
$P_k(1, t) = \sum_{i + j = k} c_{ij} t^j$'dir. Birim çember üzerindeki Cauchy kestirimleri, $A = 2mB$ ile, $i + j \ge 1$ için $\lvert c_{ij} \rvert \le A^{i + j}$ verir. $\rho_1 = \rho_2 = \frac1A$ ile @lem:hart-abel gereğince $F$ serisi $P(0, (\frac1A, \frac1A))$ bidiski üzerinde yakınsar ve bu bidisk $B(0, \frac1A)$ yuvarını içerir.

*Madde 4.* Kapalı $E_m$ kümeleriyle $E(F) = \bigcup_m E_m$'dir. Bir $E_m$'nin iç noktası olsaydı $E(F)$ bir disk içerirdi ve madde 3 gereğince seri bir yuvar üzerinde yakınsardı. Demek ki hiçbir $E_m$'nin iç noktası yoktur.
:::

::: solution exr:hart-lean
```lean
import Mathlib.Analysis.Calculus.ParametricIntervalIntegral
import Mathlib.Analysis.Complex.CauchyIntegral

open Metric Set MeasureTheory

theorem cauchy_holomorphic_right {g : ℂ → ℂ} {c : ℝ} (hc : 0 < c)
    (hg : ContinuousOn g (sphere 0 c)) :
    DifferentiableOn ℂ (fun w => ∮ ζ in C(0, c), (ζ - w)⁻¹ * g ζ) (ball 0 c) := by
  have hint : CircleIntegrable g 0 c := hg.circleIntegrable hc.le
  lift c to NNReal using hc.le
  have h := (hasFPowerSeriesOn_cauchy_integral hint (mod_cast hc)).differentiableOn
  rw [Metric.eball_coe] at h
  refine (h.const_mul (2 * Real.pi * Complex.I : ℂ)).congr fun w _ => ?_
  simp only [smul_eq_mul]
  rw [mul_inv_cancel_left₀ Complex.two_pi_I_ne_zero]

theorem integral_holomorphic {U S : Set ℂ} (hU : IsOpen U) {γ k : ℝ → ℂ}
    (hγ : Continuous γ) (hS : ∀ θ, γ θ ∈ S) (hk : Continuous k) (b : ℝ)
    {f f' : ℂ → ℂ → ℂ}
    (hf : ContinuousOn (fun p : ℂ × ℂ => f p.1 p.2) (U ×ˢ S))
    (hf' : ContinuousOn (fun p : ℂ × ℂ => f' p.1 p.2) (U ×ˢ S))
    (hd : ∀ z ∈ U, ∀ ζ ∈ S, HasDerivAt (fun z => f z ζ) (f' z ζ) z) :
    DifferentiableOn ℂ (fun z => ∫ θ in (0 : ℝ)..b, k θ * f z (γ θ)) U := by
  have hcont : ∀ F : ℂ → ℂ → ℂ,
      ContinuousOn (fun p : ℂ × ℂ => F p.1 p.2) (U ×ˢ S) →
      ContinuousOn (fun p : ℂ × ℝ => k p.2 * F p.1 (γ p.2)) (U ×ˢ univ) := by
    intro F hF
    have h1 : ContinuousOn (fun p : ℂ × ℝ => (p.1, γ p.2)) (U ×ˢ univ) := by fun_prop
    exact (hk.comp continuous_snd).continuousOn.mul (hF.comp h1 fun p hp => ⟨hp.1, hS p.2⟩)
  have hslice : ∀ F : ℂ → ℂ → ℂ,
      ContinuousOn (fun p : ℂ × ℂ => F p.1 p.2) (U ×ˢ S) →
      ∀ z ∈ U, Continuous fun θ => k θ * F z (γ θ) := by
    intro F hF z hz
    have h1 : Continuous fun θ : ℝ => (z, θ) := by fun_prop
    exact (hcont F hF).comp_continuous h1 fun θ => ⟨hz, trivial⟩
  intro z₀ hz₀
  obtain ⟨r, hr, hrU⟩ := nhds_basis_closedBall.mem_iff.1 (hU.mem_nhds hz₀)
  obtain ⟨M, hM⟩ := ((isCompact_closedBall z₀ r).prod
    (isCompact_uIcc (a := 0) (b := b))).exists_bound_of_continuousOn
    ((hcont f' hf').mono (prod_mono hrU (subset_univ _)))
  have key := (intervalIntegral.hasDerivAt_integral_of_dominated_loc_of_deriv_le
    (μ := volume) (a := 0) (b := b) (x₀ := z₀) (bound := fun _ => M)
    (F := fun z θ => k θ * f z (γ θ)) (F' := fun z θ => k θ * f' z (γ θ))
    (closedBall_mem_nhds z₀ hr)
    (by
      filter_upwards [closedBall_mem_nhds z₀ hr] with z hz
      exact (hslice f hf z (hrU hz)).aestronglyMeasurable)
    ((hslice f hf z₀ hz₀).intervalIntegrable _ _)
    (hslice f' hf' z₀ hz₀).aestronglyMeasurable
    (.of_forall fun θ hθ z hz => hM (z, θ) ⟨hz, uIoc_subset_uIcc hθ⟩)
    intervalIntegrable_const
    (.of_forall fun θ _ z hz => (hd z (hrU hz) _ (hS θ)).const_mul (k θ))).2
  exact key.differentiableAt.differentiableWithinAt

theorem cauchy_holomorphic_left {U : Set ℂ} (hU : IsOpen U) {c : ℝ} (hc : 0 < c)
    {f f' : ℂ → ℂ → ℂ}
    (hf : ContinuousOn (fun p : ℂ × ℂ => f p.1 p.2) (U ×ˢ sphere 0 c))
    (hf' : ContinuousOn (fun p : ℂ × ℂ => f' p.1 p.2) (U ×ˢ sphere 0 c))
    (hd : ∀ z ∈ U, ∀ ζ ∈ sphere (0 : ℂ) c, HasDerivAt (fun z => f z ζ) (f' z ζ) z)
    {w : ℂ} (hw : w ∈ ball 0 c) :
    DifferentiableOn ℂ (fun z => ∮ ζ in C(0, c), (ζ - w)⁻¹ * f z ζ) U := by
  have hk : Continuous fun θ => deriv (circleMap 0 c) θ * (circleMap 0 c θ - w)⁻¹ := by
    simp only [deriv_circleMap]
    exact ((continuous_circleMap 0 c).mul continuous_const).mul
      (((continuous_circleMap 0 c).sub continuous_const).inv₀ fun θ h =>
        circleMap_ne_mem_ball hw θ (sub_eq_zero.1 h))
  have h := integral_holomorphic hU (continuous_circleMap 0 c)
    (circleMap_mem_sphere 0 hc.le) hk (2 * Real.pi) hf hf' hd
  simpa only [circleIntegral, smul_eq_mul, mul_assoc] using h
```

Birinci ispat Cauchy integralinin kuvvet serisini kullanır. Mathlib onu $\frac{1}{2 \pi i}$ çarpanıyla ifade eder, dolayısıyla ispat $2 \pi i$ ile çarpar.

İkinci teorem, bir çember için @thm:mct-parameter-derivative teoremidir. Yardımcı `integral_holomorphic`, sürekli herhangi bir $\gamma$ ve $k$ için bir $\int_0^b k(\theta) f(z, \gamma(\theta)) \, d\theta$ integralini ele alır. $z_0$ etrafındaki küçük bir kapalı diskin $[0, b]$ ile çarpımı kompakttır, dolayısıyla integrandın türevinin orada bir $M$ sınırı vardır. Bu, `hM` adımıdır ve $M$ sabiti, türev üzerine teoremin gerektirdiği integrallenebilir sınırdır. Son teorem $\gamma$ olarak çemberi alır.
:::
