---
title: Kompakt genişlemeler
source: content/N16-ergodic-theory/11-multiple-recurrence/07-fmr-compact-extensions.md
source_hash: "01b78178"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Kompakt durumda $f$'nin yörüngesi sonlu sayıda fonksiyonun yakınında kalır. Bir çarpana göre bunu her lif üzerinde isteriz; sonlu liste bütün lifler için aynıdır. Önceki gibi $\mu_x$, değişmez $\mathcal{Y}$ σ-cebirinin koşullu ölçüleridir. $f$'nin $L^2(\mu_x)$'teki normu için $\lVert f \rVert_x$ yazarız. @eq:edc-fiber-norm gereğince, hemen hemen her $x$ için
$$ \lVert U^n f \rVert_x = \lVert f \rVert_{T^n x} \qquad \text{şu değerlerin her biri için: } n \in \mathbb{Z} . $$ {#eq:fmr-move-fiber}

::: definition def:fmr-compact-extension (Kompakt genişleme)
1. $f$ sınırlı ölçülebilir bir fonksiyon olsun. Her $\varepsilon > 0$ için sınırlı $g_1, \dots, g_r$ fonksiyonları bulunabiliyor ve bunlarla, hemen hemen her $x$ için, aşağıdaki koşul sağlanıyorsa $f$'ye $\mathcal{Y}$ üzerinde bir **koşullu hemen hemen periyodik fonksiyon** (conditionally almost periodic function) denir:
$$ \min_{1 \le i \le r} \lVert U^n f - g_i \rVert_x < \varepsilon \qquad \text{şu değerlerin her biri için: } n \in \mathbb{Z} . $$ {#eq:fmr-cap}
2. $\mathcal{Y} \subseteq \mathcal{Z}$ olan değişmez bir $\mathcal{Z}$ σ-cebiri alalım. $L^2(X, \mathcal{Z}, \mu)$'deki koşullu hemen hemen periyodik fonksiyonlar bu uzayda yoğunsa $\mathcal{Z}$'ye $\mathcal{Y}$'nin bir **kompakt genişleme**si (compact extension) denir.
:::

$g_1, \dots, g_r$ listesi, $f$ için hatası $\varepsilon$ olan bir ağdır. Liste $x$'e ya da $n$'ye bağlı değildir, ama en yakın $g_i$'nin indisi bağlıdır. Aşikâr $\mathcal{Y}$ için koşul, $f$'nin yörüngesinin tümüyle sınırlı olduğunu söyler. @lem:edc-constant içindeki madde 1 gereğince, $f$'nin sıfır ölçülü bir küme üzerinde değiştirilmesi hiçbir şeyi değiştirmez.

::: example ex:fmr-skew-net (Çarpık çarpım için bir ağ)
$F(x, y) = (x + \alpha, y + x)$ olsun, $\mathcal{Y}$ birinci koordinatın σ-cebiri olsun ve $f(x, y) = e^{2\pi i y}$ olsun. $\mu_x$ ölçüsü, $x$ üzerindeki çemberde düzgün ölçüdür. @eq:fmr-skew-powers gereğince, $z = e^{2\pi i (nx + n(n-1)\alpha/2)}$ ile $U^n f = z \, e^{2\pi i y}$'dir ve $z$ bu çember üzerinde sabittir. $r$ tane $g_i = e^{2\pi i \cdot i/r} \, e^{2\pi i y}$ fonksiyonunu alın. O zaman $\lVert U^n f - g_i \rVert_x = \lvert z - e^{2\pi i \cdot i/r} \rvert$'dir. Bir $i$ bunu en çok $2 \sin \frac{\pi}{2r}$ yapar. $r = 7$ için bu $0.445\ldots$'tir, dolayısıyla yedi fonksiyon, hatası $\frac12$ olan bir ağdır. $L^2(\mu)$'de ise $f$'nin yörüngesinin sonlu bir ağı yoktur, çünkü $U^n f$ fonksiyonları birbirine ortogonaldir.
:::

::: lemma lem:fmr-ap-algebra (Bir cebir)
$\mathcal{Y}$ üzerinde koşullu hemen hemen periyodik fonksiyonlar, bütün sınırlı $\mathcal{Y}$-ölçülebilir fonksiyonları içeren bir vektör uzayı oluşturur. Bu uzay $f$ ve $f'$ ile birlikte $f f'$, $\overline{f}$, $U f$ ve $U^{-1} f$'yi de içerir.
:::

::: proof
*Çarpanın fonksiyonları.* $h$, $\lvert h \rvert \le c$ olan $\mathcal{Y}$-ölçülebilir bir fonksiyon olsun. Hemen hemen her $x$ ve bütün $n \in \mathbb{Z}$ için $U^n h$ fonksiyonu $\mu_x$ için hemen her yerde sabittir (@lem:edc-constant) ve bu sabit, $c$ yarıçaplı disktedir. Bu diskin sonlu sayıda sayısı, sabit fonksiyonlar olarak, $h$ için bir ağdır.

*Toplamlar, eşlenikler ve kaydırmalar.* İki ağın fonksiyonlarının toplamları $f + f'$ için bir ağdır ve hatalar toplanır. Bir ağın bir katı, $f$'nin aynı katı için bir ağdır. Bir ağın eşlenikleri $\overline{f}$ için bir ağdır. $f$ için bir ağ, $Uf$ ve $U^{-1}f$ için de bir ağdır, çünkü @eq:fmr-cap bütün $n \in \mathbb{Z}$ için sağlanır.

*Çarpımlar.* $\lvert f \rvert \le c$ ve $\lvert f' \rvert \le c'$ olsun. $g_1, \dots, g_r$, $f$ için bir ağ olsun. $g_i$'nin her değerinin yerine $c$ yarıçaplı diskin ona en yakın noktasını koyun. Bu, diskin bir noktasına olan hiçbir uzaklığı büyütmez, dolayısıyla yeni fonksiyonlar aynı hatayla yine bir ağdır. Böylece $\lvert g_i \rvert \le c$ olduğunu varsayabiliriz. $g'_1, \dots, g'_s$, $f'$ için bir ağ olsun. O zaman
$$ \lVert U^n f \, U^n f' - g_i g'_j \rVert_x \le c' \, \lVert U^n f - g_i \rVert_x + c \, \lVert U^n f' - g'_j \rVert_x . $$
Demek ki $g_i g'_j$ çarpımları, hatası istediğimiz kadar küçük olmak üzere, $f f'$ için bir ağdır.
:::

$L^2(X, \mathcal{Z}, \mu)$'deki bir gösterge fonksiyonu, koşullu hemen hemen periyodik fonksiyonlara yalnızca yakındır. Bazı lifleri çıkarırsak kendisi böyle bir fonksiyon olur.

::: lemma lem:fmr-smaller-set (Daha küçük bir küme)
$\mathcal{Z}$, $\mathcal{Y}$'nin kompakt bir genişlemesi olsun ve $\mu(A) > 0$ olan bir $A \in \mathcal{Z}$ alalım. Öyle bir $D \in \mathcal{Y}$ kümesi vardır ki $A' = A \setminus D$ kümesinin ölçüsü $\mu(A') \ge \frac12 \mu(A)$'dır ve $1_{A'}$, $\mathcal{Y}$ üzerinde koşullu hemen hemen periyodiktir.
:::

::: proof
*Küme.* Her $l \ge 1$ için, $\lVert 1_A - f_l \rVert^2 \le \frac{\mu(A)}{l^2 2^{l+1}}$ olan koşullu hemen hemen periyodik bir $f_l$ seçelim. $q_l = \mathbb{E}[\lvert 1_A - f_l \rvert^2 \mid \mathcal{Y}]$ ve $D_l = \{ q_l \ge \frac{1}{l^2} \}$ olsun. Markov eşitsizliği gereğince $\mu(D_l) \le l^2 \int q_l \, d\mu \le 2^{-l-1} \mu(A)$'dır. $D_l$ kümelerinin $D$ birleşimi $\mathcal{Y}$'dedir ve $\mu(D) \le \frac12 \mu(A)$'dır.

*Ağ.* $\varepsilon > 0$ olsun ve $\frac2l \le \varepsilon$ olan bir $l$ alalım. $g_1, \dots, g_r$, $f_l$ için hatası $\frac1l$ olan bir ağ olsun. $0, g_1, \dots, g_r$'nin $1_{A'}$ için hatası $\varepsilon$ olan bir ağ olduğunu gösteriyoruz. Aşağıdakiler hemen hemen her $x$ ve bütün $n \in \mathbb{Z}$ için doğrudur. @eq:fmr-move-fiber gereğince $U^n(\,\cdot\,)$'nun $\mu_x$ için normunu $T^n x$'in lifi üzerinde hesaplayabiliriz. $1_D$ fonksiyonu orada sabittir.

- $T^n x \in D$ ise $\mu_{T^n x}$ için hemen her yerde $1_{A'} = 0$'dır. Demek ki $\lVert U^n 1_{A'} - 0 \rVert_x = 0$'dır.
- $T^n x \notin D$ ise $\mu_{T^n x}$ için hemen her yerde $1_{A'} = 1_A$'dır. Demek ki $\lVert U^n 1_{A'} - U^n f_l \rVert_x^2 = \lVert 1_A - f_l \rVert_{T^n x}^2 = q_l(T^n x) < \frac{1}{l^2}$'dir. Bir $i$ için $\lVert U^n f_l - g_i \rVert_x < \frac1l$'dir ve o zaman $\lVert U^n 1_{A'} - g_i \rVert_x < \frac2l \le \varepsilon$'dur.
:::

Şimdi bir $x$ noktasını sabit tutalım. $j = 0, 1, 2, \dots$ olmak üzere $T^{-jn}A$ kümeleri, $x$'in lifi üzerinde sonlu sayıda fonksiyona yakındır. Bu yüzden $j$ sayısını en yakın fonksiyonla boyarız. Aynı renkteki iki sayı, lif üzerinde hemen hemen eşit olan kümeler verir ve van der Waerden teoremi tek renkli bir aritmetik dizi bulur (@fig:fmr-compact-extension).

::: figure fig:fmr-compact-extension {fig=n16-fmr-compact-extension width=0.95}
@ex:fmr-skew-net içindeki ağ, $\alpha = \sqrt2 - 1$, $x = 0$ ve $n = 1$ için bir lif üzerinde. $U^j f$'nin açısı, $1$ modülünde $j(j-1)\alpha/2$'dir. $j$'nin rengi, eşit aralıklı $7$ açıdan en yakın olanıdır. Çember içine alınan noktalar, üç terimli tek renkli ilk aritmetik dizidir.
:::

::: theorem thm:fmr-compact-extension (Kompakt genişlemeler)
$(X, \mathcal{B}, \mu, T)$ standart, tersinir ve ergodik olsun. $\mathcal{Z}$, $\mathcal{Y}$'nin kompakt bir genişlemesi olsun. $\mathcal{Y}$ SZ ise $\mathcal{Z}$ SZ'dir.
:::

::: proof
$\mu(A) > 0$ olan bir $A \in \mathcal{Z}$ alalım ve $k \ge 2$ olsun. $k = 1$ için ispatlanacak bir şey yoktur. Daha küçük bir küme alırsak @eq:fmr-positive içindeki ortalamalar büyümez. Demek ki @lem:fmr-smaller-set gereğince $1_A$'nın koşullu hemen hemen periyodik olduğunu varsayabiliriz.

*Seçimler.* $\delta = \mu(A)$ olsun ve $16(k-1)\varepsilon^2 \le \delta$ olan bir $\varepsilon > 0$ seçelim. $g_1, \dots, g_r$, $1_A$ için hatası $\varepsilon$ olan bir ağ olsun. $K = W(r, k)$, van der Waerden sayısı olsun (@cor:prc-vdw-finite): $\{0, 1, \dots, K - 1\}$ kümesinin $r$ renkle her boyaması için öyle $a \ge 0$ ve $d \ge 1$ vardır ki $a, a + d, \dots, a + (k-1)d$ sayıları $K$'den küçüktür ve aynı renktedir. $B = \{ \mathbb{E}[1_A \mid \mathcal{Y}] > \frac\delta2 \}$ olsun. Bu, $\mathcal{Y}$'nin bir kümesidir. $\delta = \int \mathbb{E}[1_A \mid \mathcal{Y}] \, d\mu \le \mu(B) + \frac\delta2$ olduğundan $\mu(B) > 0$'dır.

*Tek lif.* $n \ge 1$ ve $V_n = B \cap T^{-n}B \cap \dots \cap T^{-(K-1)n}B$ olsun. Hemen hemen her $x \in V_n$ ve bütün $j < K$ için $\mu_x(T^{-jn}A) = \mu_{T^{jn}x}(A) > \frac\delta2$'dir. $i$, $\lVert U^{jn} 1_A - g_i \rVert_x < \varepsilon$ olan en küçük indisse $j$'ye $i$ rengini verelim. $a, a + d, \dots, a + (k-1)d$ tek renkli bir aritmetik dizi olsun. O zaman $s < k$ için
$$ \mu_x\big( T^{-an}A \mathbin{\triangle} T^{-(a+sd)n}A \big) = \lVert U^{an} 1_A - U^{(a+sd)n} 1_A \rVert_x^2 < 4\varepsilon^2 . $$
$T^{-an}A$'dan, öbür $k - 1$ kümenin en az birinde bulunmayan noktaları çıkarırız. Bu şunu verir:
$$ \mu_x\Big( \bigcap_{s<k} T^{-(a+sd)n}A \Big) \ge \frac\delta2 - 4(k-1)\varepsilon^2 \ge \frac\delta4 . $$ {#eq:fmr-one-fiber}

*Bütün lifler.* $(a, d)$ ikilisi $x$'e bağlıdır. Bu yüzden, $a \ge 0$, $d \ge 1$ ve $a + (k-1)d < K$ olan bütün ikililer üzerinden toplam alırız. Hemen hemen her $x \in V_n$ için @eq:fmr-one-fiber eşitsizliğinin sol taraflarının toplamı en az $\frac\delta4$'tür. $V_n$ üzerinde integral alırız. $p(m) = \mu(A \cap T^{-m}A \cap \dots \cap T^{-(k-1)m}A)$ olsun. $T^{an}$, $\mu$'yü koruduğundan $(a, d)$ teriminin integrali en çok $p(dn)$'dir. Her $d$ için en çok $K$ tane $a$ sayısı vardır, dolayısıyla
$$ K \sum_{d=1}^{K-1} p(dn) \ge \frac\delta4 \, \mu(V_n) . $$ {#eq:fmr-all-fibers}

*Ortalamalar.* Bunu $n = 1, \dots, N$ için toplayalım. Her $m \le KN$ tam sayısı, $d < K$ olan en çok $K$ tane $(d, n)$ ikilisi için $dn$ biçimindedir. Demek ki
$$ \frac{1}{KN} \sum_{m=1}^{KN} p(m) \ge \frac{\delta}{4K^3} \cdot \frac1N \sum_{n=1}^{N} \mu(V_n) . $$ {#eq:fmr-compact-bound}
$\mathcal{Y}$ SZ ve $\mu(B) > 0$ olduğundan sağ tarafın alt limiti pozitiftir: $B$ ve $K$ uzunluğu için @eq:fmr-positive koşulunu kullanın. $p$'nin $KN$'den başka sayılara kadar alınan ortalamaları bunlardan, $1$'e yakınsayan bir çarpanla farklıdır. Demek ki $p(n)$'nin ortalamalarının alt limiti pozitiftir.
:::

$\mathcal{Z}$'deki $k$ terimli aritmetik diziler için $\mathcal{Y}$'deki $W(r, k)$ terimli aritmetik dizileri kullandık. Bir SZ σ-cebirinin tanımının bütün uzunluklardan aynı anda söz etmesinin nedeni budur.

::: check chk:fmr-compact-extensions
1. $\mathcal{Y} = \mathcal{B}$ olsun. Hangi fonksiyonlar koşullu hemen hemen periyodiktir?
2. $\delta = 0.1$ ve $k = 3$ olsun. İspatta $\varepsilon$ ne kadar büyük olabilir? @ex:fmr-skew-net içinde kaç tane $g_i$ fonksiyonu bu hatayı verir?
3. İspat neden $x$'e ait olan ikiliyi değil de bütün $(a, d)$ ikilileri üzerinden toplamı alır?
:::
