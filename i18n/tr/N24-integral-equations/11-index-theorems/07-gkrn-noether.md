---
title: Noether teoremi
source: content/N24-integral-equations/11-index-theorems/07-gkrn-noether.md
source_hash: "4cc23872"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\Gamma$, Bölüm 6'daki gibi kapalı bir eğri olsun: basit, $C^2$ sınıfından ve pozitif yönde $2\pi$ periyotlu bir $\gamma$ parametrizasyonu olan bir eğri. @sec:siec-regularizer kısmında, $a^2 - b^2$'nin sıfırı yoksa $L^2(\Gamma)$ üzerindeki $aI + bS + K$ operatörü bir Fredholm operatörüydü. İndeksi @sec:rhpr-dominant kısmında yalnızca Hölder sürekli katsayılar için ve Hölder sürekli fonksiyonların bir uzayı üzerinde bulundu. Şimdi onu $L^2(\Gamma)$ üzerinde bütün sürekli katsayılar için buluyor ve $a^2 - b^2$ üzerindeki koşulun gerekli olduğunu gösteriyoruz.

## Eğriden çembere

$S$ operatörü $S^2 = I$ eşitliğini sağlar (@thm:plem-l2). $P_+ = \frac12(I + S)$ ve $P_- = \frac12(I - S)$ ile
$$ aI + bS = (a + b) P_+ + (a - b) P_- . $$ {#eq:gkrn-two-halves}
Çember üzerinde $P_+$, $H^2$ üzerine $P$ izdüşümüdür ve $P_- = I - P$'dir. $Q = I - P$ yazarız.

::: lemma lem:gkrn-transfer (Çember üzerinde aynı operatör) {lean="none: rests on the operator S, which is not in Mathlib"}
$(U\varphi)(e^{is}) = \varphi(\gamma(s))$ olsun. O zaman $U$, $L^2(\Gamma)$'dan $L^2(\mathbb{T})$ üzerine, tersi sınırlı olan sınırlı bir operatördür ve $U S U^{-1} - (P - Q)$, $L^2(\mathbb{T})$ üzerinde kompakttır.
:::

::: proof
$|\gamma'(s)|$ sayıları iki pozitif sabitin arasındadır, dolayısıyla $U$ ve $U^{-1}$ sınırlıdır. @eq:plem-compare gereğince $USU^{-1}$ operatörü, çemberin $S_0 = P - Q$ operatörü ile $(-\pi, \pi)$ üzerinde çekirdeği sürekli olan bir integral operatörünün toplamıdır. Bu bir Hilbert-Schmidt operatörüdür (@thm:cst-hilbert-schmidt-kernel), dolayısıyla kompakttır (@prop:cst-hs-compact).
:::

## Teorem

::: theorem thm:gkrn-noether (Noether teoremi) {lean="none: rests on thm:gkrn-gohberg-krein"}
$a$ ve $b$, $\Gamma$ üzerinde sürekli fonksiyonlar olsun ve $K$, $L^2(\Gamma)$ üzerinde kompakt bir operatör olsun. $A = aI + bS + K$ olsun.

1. $A$, ancak ve ancak her $t \in \Gamma$ için $a(t)^2 \ne b(t)^2$ ise $L^2(\Gamma)$ üzerinde bir Fredholm operatörüdür.
2. Bu durumda
$$ \operatorname{ind} A = \operatorname{wind} \frac{a - b}{a + b} . $$ {#eq:gkrn-noether}
:::

::: proof
*Plan.* Operatörü çembere taşırız; orada, kompakt bir operatör farkıyla, $c = a + b$ ve $d = a - b$ ile $cP + dQ$'dur. $z^n q$ test fonksiyonları $n \to \infty$ iken yalnızca $c$'yi, $n \to -\infty$ iken yalnızca $d$'yi görür. Bu, gerekli koşulu verir. $c$ ve $d$'nin sıfırı yoksa $cP + dQ$'yu tersinir operatörlere ve bir Toeplitz operatörüne ayırırız.

*Adım 1. Çember.* $L^2(\Gamma)$ üzerinde $a$ ile çarpma, $L^2(\mathbb{T})$ üzerinde $e^{is} \mapsto a(\gamma(s))$ sürekli fonksiyonuyla çarpma olur. Yeni fonksiyonlar için de $a$ ve $b$ yazarız. @lem:gkrn-transfer gereğince, kompakt bir $K_1$ operatörüyle, $U A U^{-1} = aI + b(P - Q) + K_1 = A_0 + K_1$'dir; burada
$$ A_0 = cP + dQ , \qquad c = a + b , \quad d = a - b . $$ {#eq:gkrn-pair}
$U$ ve $U^{-1}$ operatörleri birebir örtendir, dolayısıyla $A$, ancak ve ancak $A_0$ bir Fredholm operatörüyse bir Fredholm operatörüdür ve operatörlerin indeksleri eşittir (@thm:fred-index-stable). $\Gamma$ üzerindeki ve $\mathbb{T}$ üzerindeki fonksiyonların dolanım sayıları tanım gereği eşittir. Ayrıca $a^2 - b^2 = cd$'dir.

*Adım 2. Koşul gereklidir.* $A_0$ bir Fredholm operatörü olsun. @thm:gkrn-atkinson gereğince $L^2(\mathbb{T})$ üzerinde $B A_0 = I + L$ olan sınırlı bir $B$ operatörü ve kompakt bir $L$ operatörü vardır. $q$ trigonometrik bir polinom olsun. $n \to \infty$ iken $z^n q$ ve $z^{-n} q$ fonksiyonları $L^2(\mathbb{T})$'de 0'a zayıf yakınsar, dolayısıyla norma göre $L(z^{\pm n} q) \to 0$'dır. Büyük $n$ için $A_0(z^n q) = c z^n q$ ve $A_0(z^{-n} q) = d z^{-n} q$'dur. Demek ki
$$ \lVert q \rVert_2 \le \lVert B \rVert \, \lVert cq \rVert_2 , \qquad \lVert q \rVert_2 \le \lVert B \rVert \, \lVert dq \rVert_2 . $$
@lem:tplz-multiplication lemmasının 2. maddesi gereğince hemen hemen her yerde, süreklilik gereğince de her yerde $|c| \ge \lVert B \rVert^{-1}$ ve $|d| \ge \lVert B \rVert^{-1}$'dir. Demek ki $cd$'nin sıfırı yoktur.

*Adım 3. Koşul yeterlidir.* $c$ ve $d$'nin sıfırı olmasın. $g = \frac cd$ olsun. O zaman $A_0 = d \, (gP + Q)$'dur. $PQ = QP = 0$'ı kullanır ve şunu buluruz:
$$ gP + Q = PgP + QgP + Q = (PgP + Q)(I + QgP) . $$ {#eq:gkrn-pair-factors}
$I + QgP$ operatörü $I - QgP$ tersiyle tersinirdir, çünkü $(QgP)^2 = 0$'dır. $d$ ile çarpma $\frac1d$ tersiyle tersinirdir. $L^2(\mathbb{T}) = H^2 \oplus \operatorname{ran} Q$ ayrışımında $PgP + Q$ operatörü birinci uzayda $T(g)$, ikincisinde birim operatördür. Demek ki sıfır uzayı $T(g)$'nin sıfır uzayıdır ve görüntüsünün koboyutu $T(g)$'nin görüntüsününkidir. $g$ fonksiyonu süreklidir ve sıfırı yoktur, dolayısıyla @thm:gkrn-gohberg-krein gereğince $T(g)$ bir Fredholm operatörüdür ve
$$ \operatorname{ind} A_0 = \operatorname{ind} T(g) = -\operatorname{wind} \frac cd = \operatorname{wind} \frac{a - b}{a + b} . $$
:::

Bu, **Noether indeks teoremi**dir (Noether index theorem). $d(gP + Q)$ operatörü işaretin nedenini gösterir. Toeplitz operatörünün sembolü $\frac{a+b}{a-b}$ oranıdır. Noether'in formülü bu oranın tersini kullanır; bu ters, @sec:rhpr-dominant kısmındaki Riemann-Hilbert probleminin $G$ katsayısıdır.

Kompakt operatör yoksa ispat çember üzerinde daha fazlasını verir. $A_0$'ın $T(g)$ dışındaki bütün çarpanları tersinirdir. Demek ki Coburn lemması $L^2(\mathbb{T})$ üzerindeki $A_0 = aI + bS$ için de geçerlidir: $\kappa = \operatorname{wind} \frac{a-b}{a+b}$ ile
$$ \dim \ker(aI + bS) = \max(\kappa, 0) , \qquad \operatorname{codim} \operatorname{ran}(aI + bS) = \max(-\kappa, 0) . $$ {#eq:gkrn-noether-dimensions}
$K \ne 0$ için yalnızca iki sayının farkı bilinir.

## Bir sayıya giden üç yol

Hölder sürekli $a$, $b$ katsayıları ve $K = 0$ için operatörün indeksini üç kaynaktan biliyoruz.

- @thm:rhpr-dominant sayımı $C^\alpha(\Gamma)$ uzayı üzerinde yapar. Orada $\kappa \ge 0$ için $\dim \ker A = \kappa$'dır ve $\kappa < 0$ için $-\kappa$ koşul vardır. İspat denklemi bir formülle çözer.
- @thm:gkrn-noether sayımı $L^2(\Gamma)$ üzerinde yapar ve ispat sembolün bir deformasyonudur.
- @prop:siec-regularity gereğince, $f$ Hölder sürekli bir fonksiyonken $A\varphi = f$'nin $L^2(\Gamma)$'daki her çözümü Hölder sürekli bir fonksiyondur. Demek ki iki uzay üzerindeki sıfır uzayları aynıdır.

O zaman koboyutlar da aynıdır, çünkü operatörün iki uzaydaki indeksi de $\kappa$'dır. Birinci yol, çözümlerin yalnızca sayısını değil, kendilerini de verir. İkinci yol Hölder koşulu gerektirmez ve kompakt bir $K$ operatörüne izin verir.

::: example ex:gkrn-noether (Operatörünün indeksi 1 olan bir denklem)
$\Gamma = \mathbb{T}$ olsun ve şu denklemi alalım:
$$ (1 + t) \, \varphi(t) + (1 - t) \, (S\varphi)(t) = f(t) . $$ {#eq:gkrn-noether-example}
Burada $a + b = 2$ ve $a - b = 2t$'dir, dolayısıyla operatörün indeksi $\operatorname{wind} t = 1$'dir. @eq:gkrn-noether-dimensions gereğince her $f \in L^2(\mathbb{T})$ için bir $\varphi \in L^2(\mathbb{T})$ çözümü vardır ve sıfır uzayının boyutu 1'dir. İki yarı cinsinden denklem $2P_+\varphi + 2t P_-\varphi = f$'dir. $\varphi = 1 - t^{-1}$ için $P_+\varphi = 1$ ve $P_-\varphi = -t^{-1}$'dir ve $2 - 2 = 0$'dır. Demek ki sıfır uzayını bu fonksiyon gerer. @ex:rhpr-dominant bütün çözümleri Riemann-Hilbert problemiyle bulur.

Şimdi katsayıları değiştirin. $r$, $\mathbb{T}$ üzerinde $|r| < 1$ olan sürekli bir fonksiyon olsun ve $a + b = 2$ ile $a - b = 2(t + r(t))$ olsun. $r$ fonksiyonu Hölder sürekli olmayabilir, dolayısıyla @thm:rhpr-dominant uygulanmaz. Ama $|r| < |t|$'dir ve $t + r$'nin dolanım sayısı 1'dir. Demek ki denklemin yine her $f \in L^2(\mathbb{T})$ için, bir serbest sabitle, bir çözümü vardır.
:::

::: pitfall pit:gkrn-same-condition (Yalnızca bir yarı için Fredholm)
$a^2 \ne b^2$ koşulu iki koşuldur: $a + b \ne 0$ ve $a - b \ne 0$. $a = b = 1$ için operatör $I + S = 2P_+$'dır. O zaman $a + b = 2$'nin sıfırı yoktur, ama sıfır uzayı $P_-$'nin bütün görüntüsüdür ve sonsuz boyutludur. Çember üzerinde $a = 1 + t$, $b = t$ için $a - b = 1$ ve $a + b = 1 + 2t$'dir ve operatörün indeksi $-1$'dir. Demek ki iki fonksiyona da bakın ve oranı doğru sırayla alın.
:::

::: check chk:gkrn-noether
1. $L^2(\mathbb{T})$ üzerinde $S$'nin, $tI$'nın ve $tP_+ + P_-$'nin indeksini bulun.
2. $a$ ve $b$, $\Gamma$ üzerinde $a^2 \ne b^2$ olan gerçek değerli ve sürekli fonksiyonlar olsun. $aI + bS$'nin indeksi nedir?
3. $a = 0$ olsun ve $b$ sürekli olup sıfırı olmasın. $bS$'nin indeksini @eq:gkrn-noether ile ve doğrudan bulun.
:::
