---
title: "Çözümler sınırlıdır"
source: content/N11-elliptic-equations/09-de-giorgi-nash-moser/02-edg-bounded.md
source_hash: "fd01c504"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Her yükseklikte Caccioppoli eşitsizliği

$q > n$'yi sabit tutun. Sağ taraf, $f \in L^{q/2}(U)$ ve $F \in L^q(U; \mathbb{R}^n)$ ile $f - \operatorname{div} F$'dir. Sınırlı bir $U$ üzerinde bu, $H^{-1}(U)$'nun bir elemanıdır: $F$ için @prop:ewk-dual önermesini, $f$ için aşağıdaki @lem:edg-volume lemmasını kullanın. @sec:emx-weak-solutions kısmından anımsayın: zayıf anlamda $-\operatorname{div}(A \nabla u) \le f - \operatorname{div} F$ şu demektir:
$$ \int_U A \nabla u \cdot \nabla v \, dx \le \int_U ( f v + F \cdot \nabla v ) \, dx \qquad \text{şunların hepsi için: } v \in H_0^1(U) , \ v \ge 0 . $$ {#eq:edg-subsolution}
Bir $B_R$ yuvarı üzerinde verileri şu sayıyla ölçeriz:
$$ N_R = R^{\delta} \, \lVert F \rVert_{L^q(B_R)} + R^{2\delta} \, \lVert f \rVert_{L^{q/2}(B_R)} , \qquad \delta = 1 - \frac nq . $$ {#eq:edg-data}
$R$'nin kuvvetleri ölçeklemeden gelir. $u$, $B_R$'de denklemi çözüyorsa $\tilde u(x) = u(Rx)$, $B_1$'de $\tilde f(x) = R^2 f(Rx)$ ve $\tilde F(x) = R F(Rx)$ ile bir denklemi çözer ve onun için bu sayı aynıdır. Demek ki her zaman $R = 1$ alabiliriz. Merkezi aynı olan daha küçük yuvarlar için $N_r \le (r/R)^\delta N_R$'dir.

::: lemma lem:edg-volume (Hacimli Sobolev eşitsizliği)
$\frac1s \ge \frac12 - \frac1n$ ile $1 \le s < \infty$ olsun. $U$ sınırlı, $v \in H_0^1(U)$ ve $S = \{ v \ne 0 \}$ olsun. O zaman
$$ \lVert v \rVert_{L^s(U)} \le C \, |S|^{\frac1s + \frac1n - \frac12} \, \lVert \nabla v \rVert , $$ {#eq:edg-volume}
burada $C$ yalnızca $n$ ve $s$'ye bağlıdır.
:::

::: proof
Önce $s \ge 2$ olsun ve $\frac1p = \frac1s + \frac1n$ olsun. O zaman $1 \le p \le 2$, $p < n$ ve $p^* = s$'dir. $v$'nin $0$ ile genişletmesi için @thm:esm-sobolev, $\lVert v \rVert_{L^s} \le C \lVert \nabla v \rVert_{L^p}$ verir. @lem:esb-truncation gereğince $S$'nin dışında hemen her yerde $\nabla v = 0$'dır, dolayısıyla Hölder eşitsizliği $\lVert \nabla v \rVert_{L^p} \le |S|^{1/p - 1/2} \lVert \nabla v \rVert$ verir. $s < 2$ için $\lVert v \rVert_{L^s} \le |S|^{1/s - 1/2} \lVert v \rVert$'yi ve $s = 2$ durumunu kullanın.
:::

$s = 2$ durumu @lem:emx-volume lemmasıdır. Küçük bir küme üzerinde yaşayan bir fonksiyon gradyanına oranla küçüktür ve bütün ispatın motoru budur.

::: lemma lem:edg-caccioppoli (Bir düzeyin üstünde Caccioppoli eşitsizliği)
$u \in H^1(B_R)$, $B_R$'de $-\operatorname{div}(A \nabla u) \le f - \operatorname{div} F$'yi sağlasın. Yalnızca $n$, $q$, $a_0$ ve $a_1$'e bağlı, şu özelliği olan bir $C_0$ sabiti vardır. $k \in \mathbb{R}$, $w = (u - k)_+$ ve $0 \le \eta \le 1$ ile $\eta \in C_c^\infty(B_R)$ olsun. O zaman
$$ \int_{B_R} |\nabla (\eta w)|^2 \, dx \le C_0 \int_{B_R} w^2 |\nabla \eta|^2 \, dx + C_0 \, R^{-2\delta} N_R^2 \, |S|^{1 - 2/q} , \qquad S = \{ \eta > 0 , \, u > k \} . $$ {#eq:edg-caccioppoli}
:::

::: proof
$v = \eta^2 w \ge 0$ fonksiyonu $H_0^1(B_R)$'dedir ve $\{ u > k \}$ üzerinde hemen her yerde $\nabla u = \nabla w$'dir. $v$'yi @eq:edg-subsolution içine koyarız:
$$ a_0 \int \eta^2 |\nabla w|^2 \le 2 a_1 \int \eta w |\nabla w| |\nabla \eta| + \int_S |F| \big( \eta^2 |\nabla w| + 2 \eta w |\nabla \eta| \big) + \int |f| \, \eta w . $$
Her terimi, sol tarafın küçük bir parçasıyla ve izin verilen terimlerle kestiririz. Önce,
$$ 2 a_1 \eta w |\nabla w| |\nabla \eta| \le \frac{a_0}{8} \eta^2 |\nabla w|^2 + \frac{8 a_1^2}{a_0} w^2 |\nabla \eta|^2 , \qquad |F| \, \eta^2 |\nabla w| \le \frac{a_0}{8} \eta^2 |\nabla w|^2 + \frac{2}{a_0} |F|^2 , $$
ve $2 |F| \eta w |\nabla \eta| \le |F|^2 + w^2 |\nabla \eta|^2$'dir. Hölder eşitsizliği $\int_S |F|^2 \le \lVert F \rVert_{L^q}^2 |S|^{1 - 2/q}$ verir. Son terim için Hölder eşitsizliğini ve $\frac1s = 1 - \frac2q$ ile @lem:edg-volume lemmasını kullanırız:
$$ \int |f| \, \eta w \le \lVert f \rVert_{L^{q/2}} \lVert \eta w \rVert_{L^s} \le C \lVert f \rVert_{L^{q/2}} |S|^{\frac12 + \frac1n - \frac2q} \lVert \nabla (\eta w) \rVert \le \frac{a_0}{8} \lVert \nabla (\eta w) \rVert^2 + C \lVert f \rVert_{L^{q/2}}^2 |S|^{1 + \frac2n - \frac4q} . $$
Burada $\lVert \nabla(\eta w) \rVert^2 \le 2 \int \eta^2 |\nabla w|^2 + 2 \int w^2 |\nabla \eta|^2$'dir. Küçük parçaların toplamı $\frac{a_0}{2} \int \eta^2 |\nabla w|^2$'dir; bu sonludur ve sol tarafa gider. $S \subset B_R$ olduğundan $|S|$'nin kuvveti $|S|^{1 - 2/q} \, |S|^{2\delta/n} \le C |S|^{1 - 2/q} R^{2\delta}$'dır. İki veri terimi de artık en çok $C R^{-2\delta} N_R^2 |S|^{1 - 2/q}$'dur.
:::

Buradan sonra denklemi unuturuz. Bütün $k \ge 0$ ve yukarıdaki gibi bütün $\eta$'lar için aşağıdaki eşitsizlik sağlanıyorsa, $w \in H^1(B_R)$'nin $B_R$'de $N \ge 0$ sayısıyla *düzey eşitsizliklerini sağladığını* söyleriz:
$$ \int_{B_R} |\nabla (\eta (w - k)_+)|^2 \, dx \le C_0 \int_{B_R} (w - k)_+^2 |\nabla \eta|^2 \, dx + C_0 \, R^{-2\delta} N^2 \, |\{ \eta > 0 , \, w > k \}|^{1 - 2/q} . $$ {#eq:edg-levels}
@lem:edg-caccioppoli gereğince bir $u$ alt çözümünün $N = N_R$ ile bu özelliği vardır ve her $c$ sabiti için $u - c$'nin de vardır. Ayrı bir adın nedeni sınırdır; orada @sec:edg-boundary aynı eşitsizlikleri, hiçbir denklemi çözmeyen bir fonksiyon için kullanır.

## İki kuvvet arasında bir yarış

İspatın her adımı bir sayıyı, bir öncekinin $1$'den büyük bir kuvvetiyle, büyüyen bir çarpanla sınırlayacaktır. Başlangıç yeterince küçükse kuvvet kazanır.

::: lemma lem:edg-fast-convergence (Hızlı yakınsama)
$K > 0$, $b > 1$, $\beta > 0$ olsun ve bütün $j \ge 0$ için $y_{j+1} \le K b^j y_j^{1 + \beta}$ ile $y_j \ge 0$ olsun. Eğer
$$ y_0 \le K^{-1/\beta} \, b^{-1/\beta^2} , $$ {#eq:edg-threshold}
ise bütün $j$'ler için $y_j \le b^{-j/\beta} y_0$'dır ve böylece $y_j \to 0$'dır.
:::

İspat bir tümevarımdır ve @exr:edg-sequence-proof onu ister.

::: example ex:edg-sequence (Eşik)
$y_{j+1} = 2 \cdot 2^j \, y_j^2$ olsun. Burada $K = b = 2$ ve $\beta = 1$'dir, dolayısıyla eşik $\frac14$'tür. $y_j = \frac14 2^{-j} z_j$ koyun. O zaman $z_{j+1} = z_j^2$'dir. $y_0 = \frac14$ için $y_j = \frac14 2^{-j}$'dir. $y_0 < \frac14$ için dizi $0$'a çok daha hızlı, $y_0 > \frac14$ için $\infty$'a gider (@fig:edg-sequence). Demek ki lemma burada keskindir.
:::

::: figure fig:edg-sequence {fig=n11-edg-sequence width=0.7}
@ex:edg-sequence örneğinin dizisi, $y_0 = 0.24$, $0.25$ ve $0.26$ için. Düşey eksenin ölçeği logaritmiktir.
:::

## Sınır

İspat $u$'yu, küçülen yuvarlarda, artan yüksekliklerde keser (@fig:edg-levels).

::: theorem thm:edg-bounded (Yerel sınır)
$u \in H^1(B_R)$, $B_R$'de $-\operatorname{div}(A \nabla u) \le f - \operatorname{div} F$'yi sağlasın. O zaman
$$ \sup_{B_{R/2}} u \le C \big( m_2(u_+, B_R) + N_R \big) , $$ {#eq:edg-bounded}
burada $C$ yalnızca $n$, $q$, $a_0$ ve $a_1$'e bağlıdır. $u$, $-\operatorname{div}(A \nabla u) = f - \operatorname{div} F$'nin bir zayıf çözümüyse $|u|$ için $m_2(u, B_R)$ ile aynı sınır vardır. İspat yalnızca @eq:edg-levels eşitsizliğini kullanır, dolayısıyla sınır, $N_R$ yerine $N$ ile, düzey eşitsizliklerini sağlayan her $w$ için geçerlidir.
:::

::: figure fig:edg-levels {fig=n11-edg-levels width=0.8}
Bir aralık üzerindeki bir $u$ fonksiyonu için yinelemenin ilk adımları. $B_{r_j}$ yuvarları yarıçapın yarısına küçülür ve $k_j$ yükseklikleri $k$'ye artar. Gölgeli küme, $B_{r_1}$'de grafiğin altında ve $k_1$'in üstündedir. Limitte geriye hiçbir şey kalmaz.
:::

::: proof
*Plan.* $u$'yu, $k$'ye artan $k_j$ yüksekliklerinde, $B_1$'den $B_{1/2}$'ye küçülen yuvarlarda keseriz. $y_j$, $k_j$'nin üstündeki karesel integral olsun. Caccioppoli eşitsizliği $j + 1$ adımındaki enerjiyi $y_j$ ile sınırlar ve @lem:edg-volume hacmin bir kuvvetini kazandırır; bu da yine en çok $y_j$'nin bir kuvvetidir. Demek ki $y_{j+1}$, $y_j$'nin $1$'in üstündeki bir kuvvetiyle sınırlıdır.

$R = 1$ olsun. $k > 0$ ve $j \ge 0$ için şunlar olsun:
$$ k_j = k (1 - 2^{-j}) , \qquad r_j = \tfrac12 + 2^{-j-1} , \qquad w_j = (u - k_j)_+ , \qquad y_j = \frac{1}{k^2} \int_{B_{r_j}} w_j^2 \, dx . $$
$0 \le \eta_j \le 1$, $B_{r_{j+1}}$ üzerinde $\eta_j = 1$ ve $|\nabla \eta_j| \le C 2^j$ olan $\eta_j \in C_c^\infty(B_{r_j})$ alın. $S_j = \{ x \in B_{r_j} : u > k_{j+1} \}$ olsun. $S_j$ üzerinde $w_j > k_{j+1} - k_j = 2^{-j-1} k$'dir ve dolayısıyla
$$ |S_j| \le \frac{4^{j+1}}{k^2} \int_{B_{r_j}} w_j^2 \, dx = 4^{j+1} y_j . $$ {#eq:edg-chebyshev}
$\eta_j w_{j+1}$ için $s = 2$ ile @eq:edg-volume eşitsizliğini, sonra @eq:edg-levels eşitsizliğini ve $w_{j+1} \le w_j$'yi kullanırız:
$$ k^2 y_{j+1} \le \lVert \eta_j w_{j+1} \rVert^2 \le C |S_j|^{2/n} \lVert \nabla (\eta_j w_{j+1}) \rVert^2 \le C |S_j|^{2/n} \big( 4^j k^2 y_j + N^2 |S_j|^{1 - 2/q} \big) . $$
$k \ge N$ ve $k \ge \lVert u_+ \rVert_{L^2(B_1)}$ olsun. O zaman $y_j \le y_0 \le 1$'dir. $k^2$'ye böler ve @eq:edg-chebyshev eşitsizliğini kullanırız. Yalnızca $n$'ye bağlı bir $b$ sayısıyla
$$ y_{j+1} \le C b^j \big( y_j^{1 + 2/n} + y_j^{1 + 2/n - 2/q} \big) \le 2 C b^j \, y_j^{1 + \beta} , \qquad \beta = \frac2n - \frac2q > 0 . $$
$y_*$, $2C$, $b$ ve $\beta$ için @eq:edg-threshold içindeki eşik ve $k = \max(1, y_*^{-1/2}) \big( \lVert u_+ \rVert_{L^2(B_1)} + N \big)$ olsun. $k = 0$ ise $u \le 0$'dır. Aksi hâlde $y_0 = k^{-2} \lVert u_+ \rVert_{L^2(B_1)}^2 \le y_*$'dır, dolayısıyla $y_j \to 0$'dır. Bütün $j$'ler için $y_j \ge k^{-2} \int_{B_{1/2}} (u - k)_+^2$ olduğundan $B_{1/2}$'de hemen her yerde $u \le k$'dir. Bir çözüm için bunu $u$'ya ve $-u$'ya uygulayın.
:::

Bu, **De Giorgi yinelemesi**dir (De Giorgi iteration). $q > n$'nin işe karıştığı yer $\beta > 0$'dır. @exr:edg-loglog bu koşulun keskin olduğunu gösterir: $f \in L^{n/2}$ için bir çözüm sınırsız olabilir.

::: check chk:edg-bounded
1. @thm:edg-bounded teoreminde $f = 0$ ve $F = 0$ olsun. $u$ yerine $3u$ koyarsak ve $B_{R/2}$ üzerinde $u(2x)$ koyarsak iki taraf nasıl değişir?
2. @prop:edq-caccioppoli önermesini Sobolev eşitsizliğiyle birlikte bir kez kullanmak neden yetmez?
3. $u$, $B_R$'de $u \le 1$ olan bir alt çözümdür. Ölçüsü $\varepsilon |B_R|$ olan bir kümenin dışında $u \le 0$ olduğunu varsayın. $N_R = 0$ ise teorem $B_{R/2}$'de ne söyler?
4. $n = 3$, $f = |x|^{-s}$ ve $F = 0$ olsun. Teorem hangi $s$ için uygulanır?
:::
