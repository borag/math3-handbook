---
title: "Katsayıları iyi olan doğrusal sistemler"
source: content/N11-elliptic-equations/12-elliptic-systems/04-esy-linear.md
source_hash: "7f57626f"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Enerjinin verdikleri

Bölüm 4 ve 6'nın düzenlilik teorisi Caccioppoli eşitsizliğiyle başlar. Onun ispatı $\zeta^2 (u - m)$ ile test eder ve bu, bir $m \in \mathbb{R}^N$ vektörü için de olanaklıdır. Legendre-Hadamard koşulu altında tek bir fark vardır: alt sınırı her noktada kullanamayız. Onu integral için, dolayısıyla sınırda $0$ olan bir fonksiyon için kullanmamız gerekir.

::: lemma lem:esy-caccioppoli (Sistemler için Caccioppoli eşitsizliği)
$0 < \rho < R \le 1$ olsun ve $B_\rho$, $B_R$ aynı merkezli yuvarlar olsun. $A$, $B_R$ üzerinde $a_1$ ile sınırlı olsun ve aşağıdakilerden biri $a_0$ ile geçerli olsun:

- (a) $A$ ölçülebilirdir ve Legendre koşulunu sağlar;
- (b) $A$ sabittir ve Legendre-Hadamard koşulunu sağlar;
- (c) $A$, $\bar B_R$ üzerinde süreklidir ve Legendre-Hadamard koşulunu sağlar.

$u \in H^1(B_R; \mathbb{R}^N)$, $L^2$'deki $f$ ve $F$ ile, $B_R$'de $-\operatorname{div}(A \nabla u) = f - \operatorname{div} F$'nin bir zayıf çözümü olsun. O zaman her $m \in \mathbb{R}^N$ için
$$ \int_{B_\rho} |\nabla u|^2 \, dx \le \frac{C}{(R - \rho)^2} \int_{B_R} |u - m|^2 \, dx + C (R - \rho)^2 \int_{B_R} |f|^2 \, dx + C \int_{B_R} |F|^2 \, dx . $$ {#eq:esy-caccioppoli}
\(a) ve (b) durumlarında $C$ yalnızca $n$, $N$, $a_0$ ve $a_1$'e bağlıdır ve $R \le 1$ gerekmez. (c) durumunda $A$'nın süreklilik modülüne de bağlıdır.
:::

::: proof
$\zeta \in C_c^\infty(B_R)$, $B_\rho$ üzerinde $\zeta = 1$, $0 \le \zeta \le 1$ ve $|\nabla \zeta| \le \frac{2}{R - \rho}$ ile verilsin. $w = u - m$, $Q = w \otimes \nabla \zeta$ ve $G = \nabla (\zeta w) = \zeta \nabla u + Q$ yazın. $\varphi = \zeta^2 w \in H_0^1(B_R; \mathbb{R}^N)$ test fonksiyonunun gradyanı $\zeta^2 \nabla u + 2\zeta Q = \zeta (G + Q)$'dur. Demek ki $A \nabla u : \nabla \varphi = A (G - Q) : (G + Q)$'dur ve @eq:esy-weak şunu söyler:
$$ \int A G : G \, dx = \int \big( \zeta^2 f \cdot w + \zeta F : (G + Q) \big) \, dx + \int \big( A Q : G - A G : Q + A Q : Q \big) \, dx . $$ {#eq:esy-caccioppoli-identity}
$\zeta w$ fonksiyonu $H_0^1(B_R; \mathbb{R}^N)$'dedir. @eq:esy-legendre, @eq:esy-garding-constant ya da @eq:esy-garding gereğince sol taraf en az $\frac{a_0}{2} \int |G|^2 \, dx - C' \int |\zeta w|^2 \, dx$'tir; burada (a) ve (b) durumlarında $C' = 0$'dır. Sağ tarafta $G$'li çarpımlar için $2st \le \varepsilon s^2 + \frac1\varepsilon t^2$'yi kullanırız ve $\frac{a_0}{4} \int |G|^2 \, dx$'i sola geçiririz. Geri kalan en çok şudur:
$$ C \int |Q|^2 \, dx + C \int_{B_R} |F|^2 \, dx + (R - \rho)^2 \int_{B_R} |f|^2 \, dx + \frac{1}{(R - \rho)^2} \int_{B_R} |w|^2 \, dx . $$
Son olarak $|Q|^2 \le \frac{4}{(R - \rho)^2} |w|^2$'dir, (c) durumunda $C' \le C' (R - \rho)^{-2}$'dir ve $B_\rho$ üzerinde $G = \nabla u$'dur.
:::

Sabit bir dönüşüm için bu zaten pürüzsüzlüğe giden asıl adımdır.

::: lemma lem:esy-decay (Sabit katsayılar)
$A_0$ sabit ve $a_1$ ile sınırlı olsun ve $a_0$ ile Legendre-Hadamard koşulunu sağlasın. $C$ sabitleri yalnızca $n$, $N$, $a_0$ ve $a_1$'e bağlıdır ve bütün yuvarların merkezi aynıdır.

1. $v \in H^1(B_R; \mathbb{R}^N)$, $B_R$'de $-\operatorname{div}(A_0 \nabla v) = 0$'ın bir zayıf çözümü olsun. O zaman $v$, $B_R$'de pürüzsüzdür ve $0 < r \le R$ için
$$ \int_{B_r} |\nabla v|^2 \, dx \le C \Big( \frac rR \Big)^n \int_{B_R} |\nabla v|^2 \, dx , \qquad J(\nabla v, B_r) \le C \Big( \frac rR \Big)^{n+2} J(\nabla v, B_R) . $$ {#eq:esy-decay}
2. $w \in H^1(B_R; \mathbb{R}^N)$, $L^2$'deki $g$ ve $F$ ile, $B_R$'de $-\operatorname{div}(A_0 \nabla w) = g - \operatorname{div} F$'nin bir zayıf çözümü olsun. O zaman $0 < r \le R$ için
$$ J(\nabla w, B_r) \le C \Big( \frac rR \Big)^{n+2} J(\nabla w, B_R) + C \, J(F, B_R) + C R^2 \int_{B_R} |g|^2 \, dx , $$ {#eq:esy-comparison}
$$ \int_{B_r} |\nabla w|^2 \, dx \le C \Big( \frac rR \Big)^n \int_{B_R} |\nabla w|^2 \, dx + C \, J(F, B_R) + C R^2 \int_{B_R} |g|^2 \, dx . $$ {#eq:esy-comparison-size}
:::

::: proof
*Madde 1.* Eşitsizlikler $x \mapsto Rx$ altında değişmez, dolayısıyla $R = 1$ olsun. $r \ge \frac12$ için $C = 2^{n+2}$ ile aşikârdırlar. $\eta_\delta$ bir yumuşatıcı olsun. $A_0$ sabit olduğundan, küçük $\delta$ için $v_\delta = \eta_\delta * v$ fonksiyonu $B_{7/8}$ üzerinde pürüzsüz bir çözümdür ve $v_\delta$'nın bütün türevleri de çözümdür. $v_\delta$ ve türevleri için, $B_{1/2}$ ile $B_{3/4}$ arasındaki sonlu sayıda yuvar üzerinde, $f = 0$, $F = 0$ ve $m = 0$ ile @lem:esy-caccioppoli (b)'yi kullanırız. Bu, her $k$ için $\lVert v_\delta \rVert_{H^k(B_{1/2})} \le C_k \lVert v_\delta \rVert_{L^2(B_{3/4})}$ verir. $k > \frac n2 + 1$ ve @thm:esm-embedding ile
$$ \sup_{B_{1/2}} \big( |v_\delta| + |\nabla v_\delta| \big) \le C \lVert v_\delta \rVert_{L^2(B_{3/4})} . $$ {#eq:esy-smooth-bound}
Aynısı $v_\delta - v_{\delta'}$ için de geçerlidir. Demek ki $\delta \to 0$ iken $v_\delta$ fonksiyonları $H^k(B_{1/2})$'de yakınsar ve $v$ orada pürüzsüzdür. Aynı ispat $B_1$'in her noktasının çevresinde işler, dolayısıyla $v$, $B_1$'de pürüzsüzdür.

Şimdi $\partial_k v - m$, her $m$ vektörü için bir çözümdür. Bu fonksiyon için @eq:esy-smooth-bound gereğince $\sup_{B_{1/2}} |\partial_k v| \le C \lVert \partial_k v \rVert_{L^2(B_1)}$ ve, $m$, $\partial_k v$'nin $B_1$ üzerindeki ortalaması olmak üzere, $\sup_{B_{1/2}} |\nabla \partial_k v|^2 \le C J(\partial_k v, B_1)$'dir. $r \le \frac12$ için $\int_{B_r} |\nabla v|^2 \, dx \le \omega_n r^n \sup_{B_{1/2}} |\nabla v|^2$ ve $J(\nabla v, B_r) \le \omega_n r^n \cdot r^2 \sup_{B_{1/2}} |D^2 v|^2$'dir.

*Madde 2.* $F_B$, $F$'nin $B_R$ üzerindeki ortalaması olsun. $\varphi \in H_0^1(B_R; \mathbb{R}^N)$ için $\int F_B : \nabla \varphi \, dx = 0$ olduğundan $F$ yerine $F - F_B$ koyabiliriz. $d = 2R$ ile @cor:esy-existence gereğince $-\operatorname{div}(A_0 \nabla h) = g - \operatorname{div} F$ olan bir $h \in H_0^1(B_R; \mathbb{R}^N)$ vardır ve
$$ \int_{B_R} |\nabla h|^2 \, dx \le C \, J(F, B_R) + C R^2 \int_{B_R} |g|^2 \, dx . $$
Madde 1, $v = w - h$'ye uygulanır. Sonra @eq:esc-oscillation-rules kuralları gereğince $J(\nabla w, B_r) \le 2 J(\nabla v, B_r) + 2 \int_{B_R} |\nabla h|^2 \, dx$'i ve $R$ yarıçapı için, $v$ ile $w$ yer değiştirmiş olarak, aynısını kullanın. İkinci eşitsizlik aynı biçimde çıkar.
:::

Bunlar @lem:esc-decay ve @lem:esc-comparison lemmalarının, şimdi vektör değerli fonksiyonların gradyanları için olan ifadeleridir.

## Bir arada iki teorem

::: theorem thm:esy-linear (Doğrusal sistemler için düzenlilik)
$A$, $B_1$'de $a_0$ ile Legendre-Hadamard koşulunu sağlasın ve $u \in H^1(B_1; \mathbb{R}^N)$, $B_1$'de $-\operatorname{div}(A \nabla u) = f - \operatorname{div} F$'nin bir zayıf çözümü olsun.

1. Katsayılar $\bar B_1$ üzerinde $\Lambda$ ile sınırlı ve $\Lambda$ sabitiyle Lipschitz sürekli olsun, $f \in L^2(B_1; \mathbb{R}^N)$ ve $F = 0$ olsun. O zaman $u \in H^2(B_{1/2}; \mathbb{R}^N)$'dir ve
$$ \lVert u \rVert_{H^2(B_{1/2})} \le C \big( \lVert u \rVert_{L^2(B_1)} + \lVert f \rVert_{L^2(B_1)} \big) . $$ {#eq:esy-linear-energy}
2. $0 < \gamma < 1$ olsun, katsayılar normları en çok $\Lambda$ olmak üzere $C^{0,\gamma}(\bar B_1)$'de olsun, $f \in L^\infty(B_1; \mathbb{R}^N)$ ve $F \in C^{0,\gamma}(\bar B_1; \mathbb{R}^{N \times n})$ olsun. O zaman $u \in C^{1,\gamma}(\bar B_{1/2}; \mathbb{R}^N)$'dir ve
$$ \lVert u \rVert_{C^{1,\gamma}(\bar B_{1/2})} \le C \big( \lVert u \rVert_{L^2(B_1)} + \sup |f| + \lVert F \rVert_{C^{0,\gamma}(\bar B_1)} \big) . $$ {#eq:esy-linear-schauder}

$C$ sabitleri yalnızca $n$, $N$, $a_0$ ve $\Lambda$'ya, 2. maddede ayrıca $\gamma$'ya bağlıdır.
:::

*Plan.* Madde 1, Bölüm 4'teki gibi fark bölümlerini kullanır. $u$'nun bir fark bölümü aynı türden bir sistemi çözer ve @lem:esy-caccioppoli onun gradyanını sınırlar. Madde 2, @thm:esc-divergence teoreminin ispatındaki gibi katsayıları dondurur. O ispatın üç adımı yalnızca karşılaştırma eşitsizliklerini, yineleme lemmasını ve Campanato teoremini kullanır.

::: proof
*Madde 1.* Bir $k$ yönünü ve $0 < |h| < \frac{1}{16}$ olan $h$'yi sabit tutun ve $B_{3/4}$ üzerinde $W = D_k^h u$ olsun. $0$ ile genişletilmiş $\varphi \in H_0^1(B_{3/4}; \mathbb{R}^N)$ için sistemi $D_k^{-h} \varphi$ ile test edin. Kısmi toplama, fark bölümünü $-1$ işaretiyle öteki çarpana geçirir. Ayrıca $A^h(x) = A(x + h e_k)$ ile $D_k^h (A \nabla u) = A^h \nabla W + (D_k^h A) \nabla u$ ve $D_k^{-h} \varphi(x) = \int_0^1 \partial_k \varphi(x - t h e_k) \, dt$'dir. Demek ki
$$ \int A^h \nabla W : \nabla \varphi \, dx = - \int \Big( (D_k^h A) \nabla u + f_h \otimes e_k \Big) : \nabla \varphi \, dx , \qquad f_h(x) = \int_0^1 f(x + t h e_k) \, dt . $$ {#eq:esy-quotient}
$|D_k^h A| \le C\Lambda$ olduğundan parantezin $L^2(B_{3/4})$'teki normu en çok $C ( \lVert \nabla u \rVert_{L^2(B_{7/8})} + \lVert f \rVert )$'dir. $A^h$ dönüşümü $a_0$ ile Legendre-Hadamard koşulunu sağlar ve süreklilik modülü $C \Lambda t$'dir. $W$ için @lem:esy-caccioppoli (c) ve @prop:edq-quotients önermesinin 1. maddesi gereğince
$$ \lVert \nabla D_k^h u \rVert_{L^2(B_{1/2})} \le C \big( \lVert D_k^h u \rVert_{L^2(B_{3/4})} + \lVert \nabla u \rVert_{L^2(B_{7/8})} + \lVert f \rVert \big) \le C \big( \lVert \nabla u \rVert_{L^2(B_{7/8})} + \lVert f \rVert \big) . $$
Aynı lemma $u$ için sağ tarafı $C ( \lVert u \rVert + \lVert f \rVert )$ ile sınırlar. Bu, bütün küçük $h$'ler için geçerlidir. @prop:edq-quotients önermesinin 2. maddesi gereğince $\partial_k \partial_i u$ türevleri $L^2(B_{1/2})$'de bu sınırla vardır.

*Madde 2, hazırlık.* $K$, @eq:esy-linear-schauder eşitsizliğinin sağ tarafındaki parantez olsun. @lem:esy-caccioppoli (c) gereğince $\int_{B_{7/8}} |\nabla u|^2 \, dx \le CK^2$'dir. $x_0 \in B_{3/4}$ ve $0 < r \le R \le R_0 \le \frac18$ olsun. Bütün yuvarların merkezi $x_0$'dır. $A_0 = A(x_0)$ ile
$$ -\operatorname{div}(A_0 \nabla u) = f - \operatorname{div} F_1 , \qquad F_1 = F + (A_0 - A) \nabla u , $$
$$ J(F_1, B_R) + R^2 \int_{B_R} |f|^2 \, dx \le C K^2 R^{n + 2\gamma} + C R^{2\gamma} \int_{B_R} |\nabla u|^2 \, dx . $$ {#eq:esy-frozen-error}
*Adım 1.* $\varphi(r) = \int_{B_r} |\nabla u|^2 \, dx$ olsun. @eq:esy-comparison-size ve @eq:esy-frozen-error gereğince
$$ \varphi(r) \le C \Big( \Big( \frac rR \Big)^n + R_0^{2\gamma} \Big) \varphi(R) + C K^2 R^{n + 2\gamma} . $$
$\delta = \frac\gamma4$ olsun. Yeterince küçük $R_0$ için @lem:esc-iteration, $a = n$ ve $b = n - 2\delta$ ile uygulanır ve $r \le R_0$ için $\varphi(r) \le C K^2 r^{n - 2\delta}$ verir. Bu $R_0$'ı sabit tutarız.

*Adım 2.* $\psi(r) = J(\nabla u, B_r)$ olsun. @eq:esy-comparison, @eq:esy-frozen-error ve Adım 1 gereğince $\psi(r) \le C (\frac rR)^{n+2} \psi(R) + C K^2 R^{n + 2\gamma - 2\delta}$'dır. $a = n + 2$ ve $b = n + 2\gamma - 2\delta$ ile @lem:esc-iteration gereğince bütün $x_0 \in B_{3/4}$'ler için $\psi(r) \le C K^2 r^{n + 2(\gamma - \delta)}$ elde ederiz. $\nabla u$'nun her elemanı için @thm:esc-campanato gereğince $\sup_{B_{3/4}} |\nabla u| \le CK$ çıkar.

*Adım 3.* $x_0 \in B_{1/2}$ olsun. Şimdi $R \le R_0$ için $\varphi(R) \le C K^2 R^n$'dir ve @eq:esy-frozen-error eşitsizliğinin sağ tarafı en çok $C K^2 R^{n + 2\gamma}$'dır. Adım 2'yi $\delta = 0$ ile tekrarlayın: $\psi(r) \le C K^2 r^{n + 2\gamma}$. @thm:esc-campanato gereğince $|x - y| \le \frac12 R_0$ olan $x, y \in B_{1/2}$ için $|\nabla u(x) - \nabla u(y)| \le C K |x - y|^\gamma$'dır. Daha büyük uzaklıklar için $|\nabla u|$'nun sınırı yeterlidir. $|u|$'nun sınırı, $\nabla u$'nun ve $\lVert u \rVert_{L^2(B_1)}$'in sınırlarından çıkar.
:::

Bölüm 4, 6 ve 7'nin öteki kestirimleri aynı biçimde taşınır. Pürüzsüz $A$, $f$ ve $F$ için çözüm pürüzsüzdür, çünkü 1. madde türevler için kullanılabilir. $L^p$'deki kestirimler sürekli katsayılar için geçerlidir, çünkü çekirdeği bir matris olan bir integral operatöründen gelirler.

::: check chk:esy-linear
1. @lem:esy-caccioppoli lemmasının ispatı, (a) ve (b) durumlarında, $\zeta w$'nin sınır değerlerinin sıfır olduğunu nerede kullanır?
2. Bölüm 6'nın hangi sonucu, ispatı maksimum ilkesini kullandığı için, sistemler için elimizde değildir?
3. @lem:esy-decay lemmasının 2. maddesinde $F$'den neden sabit bir matris çıkarabiliriz?
4. Adım 1 üssün ne kadarını yitirir ve bu sonda neden önemli değildir?
:::
