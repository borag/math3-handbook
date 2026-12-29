---
title: S-birimlerde x + y = 1 denklemi
source: content/T8-diophantine-approximation/10-thue-s-unit-equations/05-dsun-s-unit.md
source_hash: "dc57dc62"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

T2, $x + y = 1$ denkleminin $S$-birimlerde sonlu sayıda çözümü olduğunu ispatsız ifade etmişti (@thm:unth-s-unit-equation). Şimdi bunu, kuvvetler arasındaki açık özdeşliklerle ve $S$-birimler grubu üzerindeki yüksekliğin geometrisiyle ispatlıyoruz. İspat hiçbir yaklaşım teoremi kullanmaz.

$K$, derecesi $d$ olan bir sayı cismi, $S$ de $\mathcal{O}_K$'nin sıfırdan farklı asallarının sonlu bir kümesi olsun. $K$'nin sonsuz yerlerinin ve $S$'nin yerlerinin kümesi için $M_S$ yazarız. Mutlak değerler @def:dbak-height içindeki gibi normalleştirilmiştir, böylece çarpım formülü geçerlidir; $d_v$ ise yerel derecedir. $K$ üzerindeki bir $P = (a : b : c)$ noktası için $\lVert P\rVert_v = \max(\lvert a\rvert_v, \lvert b\rvert_v, \lvert c\rvert_v)$ ve $h(P) = \frac1d\sum_v\log\lVert P\rVert_v$ koyalım. Çarpım formülü gereğince $h(P)$, koordinatların seçimine bağlı değildir.

::: theorem thm:dsun-s-unit (S-birim denklemi) {lean="none: Mathlib has the unit theorem but neither S-units nor the height of points"}
$x + y = 1$ denkleminin $x, y \in \mathcal{O}_{K,S}^{\times}$ olan yalnızca sonlu sayıda çözümü vardır.
:::

## Minkowski fonksiyoneli olarak yükseklik

$u \in \mathcal{O}_{K,S}^{\times}$ için $\ell(u) = (\log\lvert u\rvert_v)_{v \in M_S}$ olsun. Diğer bütün yerler $\lvert u\rvert_v = 1$ verir.

::: lemma lem:dsun-gauge (Yükseklik bir Minkowski fonksiyonelidir) {lean="none: Mathlib has neither S-units nor the Weil height on them"}
1. $u \in \mathcal{O}_{K,S}^{\times}$ için $h(u) = \frac{1}{2d}\sum_{v\in M_S}\lvert\ell_v(u)\rvert$ olur.
2. Her $T$ için yalnızca sonlu sayıda $u \in \mathcal{O}_{K,S}^{\times}$ elemanı $h(u) \leq T$ koşulunu sağlar.
3. $\ell(u) = 0$ eşitliği ancak ve ancak $u$ bir birim kök ise sağlanır ve $\ell(\mathcal{O}_{K,S}^{\times})$, koordinatlarının toplamı $0$ olan vektörlerin $H$ hiperdüzlemini geren bir kafestir.

Demek ki $h$, $H$ üzerindeki bir normun, birim köklere göre bölüm alınmış $S$-birimlerin kafesine kısıtlanmasıdır.
:::

::: proof
(1) Çarpım formülü gereğince $\sum_v\ell_v(u) = 0$ olur. Bu yüzden pozitif kısımların ve negatif kısımların toplamı aynıdır ve $h(u) = \frac1d\sum_v\max(0, \ell_v(u))$, mutlak değerlerin toplamının yarısıdır. (2), bütün $u$'lar $K$ içinde olduğundan, Northcott teoremidir (@thm:dbak-northcott). (3) $\ell(u) = 0$ ise bütün $n$'ler için $h(u^n) = 0$ olur ve (2) gereğince $u$'nun iki kuvveti çakışır, dolayısıyla $u$ bir birim köktür. Karşıtı $\lvert\zeta\rvert_v^n = 1$ eşitliğinden çıkar. (1) ve (2) gereğince görüntü ayrıktır, dolayısıyla bir kafestir. Rankı, @thm:unth-s-units içindeki $r_1 + r_2 - 1 + \lvert S\rvert = \lvert M_S\rvert - 1$ rankıdır ve bu $\dim H$'dir.
:::

@fig:dsun-hexagon bunu $K = \mathbb{Q}$ ve $S = \{2, 3\}$ için gösteriyor. Burada $\pm2^a3^b$ sayısının yüksekliği $\frac12(\lvert a\log2 + b\log3\rvert + \lvert a\rvert\log2 + \lvert b\rvert\log3)$ olur ve bu normun yuvarları altıgendir.

::: figure fig:dsun-hexagon {fig=t8-dsun-hexagon width=0.8}
$x + y = 1$ denkleminin $\{2, 3\}$-birimlerdeki çözümleri. $x = \pm2^a3^b$, $(a, b)$ noktasında, $x < 0$ için bir halka olarak çizilmiştir. Altıgenler, yüksekliği $\log 2$, $\log 4$ ve $\log 9$ olan kümelerdir.
:::

## Üç kuvvet arasındaki özdeşlikler

$N \geq 0$ ve $m = 2N + 1$ için şunları koyalım:
$$ \begin{aligned} A_N(a, b) &= \sum_{k=0}^{N}\binom{3N+1}{k}\binom{2N-k}{N}a^{N-k}b^k, \\ B_N(a, b) &= (-1)^NA_N(b, a), \qquad C_N(a, b) = A_N(a + b, -b) . \end{aligned} $$

::: lemma lem:dsun-syzygy (Thue özdeşlikleri) {lean="none: Mathlib has no approximants of Padé"}
$c = a + b$ olsun.

1. $A_Na^m + B_Nb^m = C_Nc^m$.
2. Katsayıların mutlak değerlerinin toplamı, $A_N$ ve $B_N$ için en çok $2\cdot32^N$, $C_N$ için en çok $2\cdot64^N$ olur.
3. $A_Na^mB_{N+1}b^{m+2} - A_{N+1}a^{m+2}B_Nb^m = k_N(abc)^m(a^2 + ab + b^2)$; burada $k_N = (-1)^{N+1}\binom{2N+2}{N+1}\binom{3N+1}{N} \neq 0$.
:::

$N = 0$ için özdeşlik $a + b = c$, $N = 1$ için $(2a + 4b)a^3 - (4a + 2b)b^3 = (2a - 2b)c^3$ olur; $N = 2$ için ise $A_2 = 6a^2 + 21ab + 21b^2$ ve $C_2 = 6a^2 - 9ab + 6b^2$ elde ederiz. Program (1) ve (3) maddelerini $N \leq 8$ için kontrol eder.

::: proof
$T$, derecesi $N$ olan ve $Aa^m + Bb^m = Cc^m$ eşitliğini sağlayan formların $(A, B, C)$ üçlülerinin uzayı olsun. $a = 1$ ve $b = -z$ koyalım. O zaman $(A(1, -z), C(1, -z))$, @prop:dsun-pade-root ispatındaki $V$ uzayında yer alır; burada $r = N$ olur ve $\frac13$ yerine $m$ üssü alınır. O ispat burada da $\dim V \leq 1$ verir: ispatın sonunda, $B_1 = 0$ olmadıkça $(1-z)^mB_1$ polinomunun derecesi en az $m > N$ olur. $B$, $A$ ve $C$ ile belirlendiğinden $\dim T \leq 1$ olur.

@prop:dsun-pade-root önermesinin (1) maddesinin ispatı her gerçek üs için geçerlidir. $m$ üssü ve $r = N$ için bu ispat $X_N(z) = A_N(1, -z)$ polinomunu ve öyle bir $U_N$ polinomu verir ki $X_N - (1-z)^mU_N = z^mR(z)$ olur; burada $\deg R \leq N$ ve $R(0) = (-1)^N\binom{3N+1}{N}$ sağlanır. Homojen biçimde bu, $T$'nin $B'(1, 0) = R(0)$ ve $C'(1, 0) = A_N(1, 0)$ olan bir $(A_N, B', C')$ elemanıdır.

İki yerine koyma $T$'yi kendisine gönderir. $a$ ile $b$'nin yerlerini değiştirmek ilk iki formun yerlerini değiştirir. $(a, b) \mapsto (a + b, -b)$ yerine koyması $(a, b, c)$'yi $(c, -b, a)$'ya gönderir ve $m$ tek olduğundan birinci ve üçüncü formun yerlerini değiştirir. Her bir yerine koyma kendi tersidir, bu yüzden $T$'nin elemanlarını $\pm1$ ile çarpar. $a^N$'nin katsayılarının karşılaştırılması $B' = B_N$ ve $C' = C_N$ olduğunu gösterir. Bu, (1) maddesidir.

(2) $\binom{3N+1}{k} \leq 2^{3N+1}$ ve $\binom{2N-k}{N} \leq 4^N$ olur. $B_N$ ve $A_N$ formlarının katsayıları işaret farkıyla aynıdır ve $C_N$'deki yerine koyma sınırı en çok $2^N$ ile çarpar.

(3) Sol tarafa $M$ diyelim. $M$, $a^mb^m$ ile bir formun çarpımıdır. $Bb^m = Cc^m - Aa^m$ olduğundan, aynı zamanda $\pm a^mc^m$ ile bir formun çarpımıdır ve aynı biçimde $\pm b^mc^m$ ile bir formun çarpımıdır. Demek ki bir $q$ kuadratik formu ile $M = (abc)^mq$ olur. Yukarıdaki iki yerine koyma $M$'yi ve $(abc)^m$'yi $\pm1$ ile çarpar, dolayısıyla $q(b, a) = \pm q(a, b)$ ve $q(a + b, -b) = \pm q(a, b)$ olur. $q = \alpha a^2 + \beta ab + \gamma b^2$ için ikinci koşul $+$ işaretiyle $\beta = \alpha$ olmasını, $-$ işaretiyle ise $\alpha = 0$ ve $\beta = 2\gamma$ olmasını zorunlu kılar. Birinci koşulla birlikte yalnızca $a^2 + ab + b^2$'nin katları kalır. $b = 0$'da $q(1, 0) = -A_{N+1}(1, 0)B_N(1, 0) = k_N$ olur.
:::

## Teoremin ispatı

İspatın planı şudur: her çözümün, boyutu sabit olan bir uzayda bir yönü vardır. Yönleri neredeyse aynı olan iki büyük çözüm için, uygun bir $N$ dereceli Thue özdeşliği, çarpım formülü için fazla küçük olan bir $\Delta_N$ sayısı verir, dolayısıyla bu sayı $0$'dır. @lem:dsun-syzygy lemmasının (3) maddesi gereğince bu sayı hem $N$ hem $N + 1$ için birden $0$ olamaz. Sonlu sayıda dar koni bütün yönleri örter.

::: proof
Bir $(x, y)$ çözümü, $a + b = c$ olan $P = (a : b : c) = (x : y : 1)$ noktasını verir. $v \in M_S$ için $\alpha_v$, $\beta_v$, $\gamma_v$ sırasıyla $\lvert a\rvert_v/\lVert P\rVert_v$, $\lvert b\rvert_v/\lVert P\rVert_v$ ve $\lvert c\rvert_v/\lVert P\rVert_v$ sayılarının logaritmaları olsun. Bunlar en çok $0$'dır ve içlerinden biri $0$'dır. $a, b, c$'den biri diğer ikisinin toplamı ya da farkı olduğundan, ortadaki, sonsuz bir yerde en az $-d_v\log 2$, sonlu bir yerde ise $0$ olur. $abc$ için çarpım formülü gereğince şunlar elde edilir:
$$ \frac1d\sum_{v\in M_S}(\alpha_v + \beta_v + \gamma_v) = -3h(P), \qquad \frac1d\sum_{v\in M_S}\sigma_v \leq -3h(P) + \log2 , $$ {#eq:dsun-small-sum}
burada $\sigma_v$, $\alpha_v, \beta_v, \gamma_v$ sayılarının en küçüğüdür. $\lambda(P) \in \mathbb{R}^{3\lvert M_S\rvert}$, $\alpha_v/d$, $\beta_v/d$, $\gamma_v/d$ sayılarının vektörü olsun. Koordinatlarının mutlak değerlerinin toplamı $3h(P)$'dir. $h(P) > 0$ için yönü $u(P) = \lambda(P)/(3h(P))$ olur.

*Adım 1: $\Delta_N$ sayısı.* $P' = (a' : b' : c')$, $h(P') = \Lambda h(P)$, $\Lambda \geq 1$ ve $\lvert u(P) - u(P')\rvert_1 \leq \varepsilon = \frac{1}{100}$ olan ikinci bir çözüm olsun; burada $\lvert\cdot\rvert_1$, koordinatların mutlak değerlerinin toplamıdır. O zaman $\rho = \lambda(P') - \Lambda\lambda(P)$ için $\lvert\rho\rvert_1 \leq 3\varepsilon\Lambda h(P)$ olur. $N \geq 0$ için şunu koyalım:
$$ \Delta_N = A_Na^mb' - B_Nb^ma' = A_Na^mc' - C_Nc^ma' = C_Nc^mb' - B_Nb^mc' , $$
burada $A_N = A_N(a, b)$'dir ve diğerleri de böyledir. Üç ifade, @lem:dsun-syzygy ve $a' + b' = c'$ gereğince birbirine eşittir.

*Adım 2: bir üst sınır.* $M_S$ dışındaki bir yerde $\lvert\Delta_N\rvert_v \leq 1$ olur. $v \in M_S$ olsun ve $\alpha_v, \beta_v, \gamma_v$ sayılarının en küçük ikisini, diyelim ki $\alpha_v = \sigma_v$ ile $\beta_v$'yi içeren ifadeyi kullanalım. @lem:dsun-syzygy lemmasının (2) maddesi gereğince sonsuz bir yerde $\lvert A_N\rvert_v \leq 2^{d_v}64^{Nd_v}\lVert P\rVert_v^N$, sonlu bir yerde $\lvert A_N\rvert_v \leq \lVert P\rVert_v^N$ olur; $B_N$ ve $C_N$ için de aynısı geçerlidir. $\alpha'_v = \Lambda\alpha_v + d\rho_{\alpha,v}$ ve $\beta'_v = \Lambda\beta_v + d\rho_{\beta,v}$ ile şunu buluruz:
$$ \log\lvert\Delta_N\rvert_v \leq e_v + (3N+1)\log\lVert P\rVert_v + \log\lVert P'\rVert_v + \max(m\sigma_v + \Lambda\beta_v, m\beta_v + \Lambda\sigma_v) + d\lvert\rho_v\rvert_1 , $$
burada sonsuz bir yerde $e_v = (N+1)d_v\log64$, sonlu bir yerde $e_v = 0$ olur ve $\rho_v$, $\rho$'nun $v$'deki üç koordinatını bir araya getirir. $\beta_v \leq 0$ olduğundan maksimum en çok $\min(m, \Lambda)\sigma_v$'dir. $v$ üzerinden toplamak ve @eq:dsun-small-sum ile $\min(m, \Lambda) \leq 2N+1$ eşitsizliğini kullanmak şunu verir:
$$ \frac1d\sum_v\log\lvert\Delta_N\rvert_v \leq (N+1)\log256 + h(P)\,F_N(\Lambda), \qquad F_N(\Lambda) = 3N + 1 + \Lambda(1 + 3\varepsilon) - 3\min(m, \Lambda) . $$
$\Delta_N \neq 0$ ise çarpım formülü gereğince sol taraf $0$'dır. Demek ki $h(P) > 4\log256$ ve $F_N(\Lambda) \leq -\frac{N+1}{4}$ ise $\Delta_N = 0$ olur.

*Adım 3: bir boşluk.* $N = 0$ için $\Delta_0 = ab' - ba'$, $P' \neq P$ ise $0$ değildir. $1 \leq \Lambda < \frac53$ için $F_0(\Lambda) = 1.03\Lambda - 2 < -\frac14$ olur. Demek ki $h(P) > 4\log256$ ve $\lvert u(P) - u(P')\rvert_1 \leq \varepsilon$ olan iki farklı çözüm için $\Lambda \geq \frac53$ olur.

*Adım 4: iki komşu.* Şimdi $F_N(\Lambda) = \max\bigl(3N + 1 - 1.97\Lambda,\ 1.03\Lambda - 3N - 2\bigr)$ olur. Kısa bir hesap, $F_N(\Lambda) \leq -\frac{N+1}{4}$ ve $F_{N+1}(\Lambda) \leq -\frac{N+2}{4}$ eşitsizliklerinin $\frac{5N+7}{3} \leq \Lambda \leq \frac{8N+5}{3}$ için geçerli olduğunu gösterir. $N \geq 3$ için bu aralıklar $[\frac{22}{3}, \infty)$ aralığını örter. Demek ki $\Lambda \geq \frac{22}{3}$ ve $h(P) > 4\log256$ için, en az bir $N$ için $\Delta_N = \Delta_{N+1} = 0$ elde ederiz. O zaman $(A_Na^m, B_Nb^m)$ ve $(A_{N+1}a^{m+2}, B_{N+1}b^{m+2})$ vektörlerinin her ikisi de $(a', b')$'nün katıdır. @lem:dsun-syzygy lemmasının (3) maddesi gereğince $a^2 + ab + b^2 = 0$ olur. O zaman $a$, $b$ ve $c$ birbirinden birim kök çarpanlarıyla ayrılır ve bu, $h(P) > 0$ ile çelişir.

*Adım 5: örtü.* $u(P)$ yönleri $\lvert u\rvert_1 = 1$ küresi üzerindedir. Bu küreyi, $\lvert\cdot\rvert_1$ için çapı en çok $\varepsilon$ olan sonlu sayıda küple örtelim (@fig:dsun-cones). Bir küpün, $4\log256 < h(P_1) \leq \dots \leq h(P_5)$ olan beş çözümün yönlerini içerdiğini varsayalım. O zaman Adım 3 gereğince $h(P_5)/h(P_1) \geq (\frac53)^4 > \frac{22}{3}$ olur ve Adım 4 bunu dışlar. Demek ki her küp, $h(P) > 4\log256$ olan en çok dört çözüm içerir. Diğer çözümler için $h(x), h(y) \leq h(P) \leq 4\log256$ olur ve @lem:dsun-gauge gereğince bunlar sonlu sayıdadır.
:::

::: figure fig:dsun-cones {fig=t8-dsun-cones width=0.85}
@thm:dsun-s-unit ispatının düzlemdeki bir resmi. Yarıçapı $4\log256$ olan çemberin içinde sonlu sayıda çözüm vardır. Dar bir koninin içindeki, yüksekliklerinin oranı $\Lambda$ olan iki çözüm için, $2N + 1$ sayısı $\Lambda$'ya yakın olan özdeşlikler ikinci çözümü dışlar.
:::

İspat, çözümlerin sayısını sınırlar ama yüksekliklerini sınırlamaz, dolayısıyla etkin değildir.

::: check chk:dsun-s-unit
1. @lem:dsun-syzygy içindeki özdeşliği $N = 1$ için $a = 1$, $b = 2$ değerlerinde kontrol edin.
2. İspat, $N \geq 1$ iken neden $\Lambda$'yı $1$'e yakın alamaz ve Adım 3 bundan nasıl kaçınır?
3. @lem:dsun-syzygy lemmasının (3) maddesi hangi çözümlere izin verir ve bunlar ispata neden zarar vermez?
:::
