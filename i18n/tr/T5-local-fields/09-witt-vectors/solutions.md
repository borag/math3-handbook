---
title: "Çözümler"
source: content/T5-local-fields/09-witt-vectors/solutions.md
source_hash: "1c57c9b3"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:lwit-opening
1. Toplam $\frac15(6^5 - 2 \cdot 3^5) = 6 \cdot 243$'tür, dolayısıyla $c = -1458 = 2$'dir. Şekilde $(3, 3)$ için $2$ vardır.
2. Tek sayı olan $p$ için $i$ ve $p - i$'nin terimleri birbirini götürür, çünkü $\beta = -\alpha$'dır. $p = 2$ için $-a = a$ ve $c = a$'dır: gerçekten $[a] + [a] = 2[a]$'dır.
3. $7 = 1 - 3 + 9$ ve $10 = 1 + 9$, ayrıca $17 = -1 - 9 + 27$'dir.
:::

::: answer chk:lwit-polynomials
1. $w_3 = X_0^8 + 2X_1^4 + 4X_2^2 + 8X_3$.
2. Fermat'nın küçük teoremi gereğince $p$ modülünde $x \equiv x^p$'dir. $x_0 = 3$, sonra $9 + 2x_1 = 3$ ve $x_1 = -3$, sonra $81 + 18 + 4x_2 = 3$ ve $x_2 = -24$ elde ederiz.
3. Birincisi sağlamaz, çünkü $9 - 3 = 6$, $4$'e bölünmez. İkincisi @lem:lwit-congruence gereğince sağlar. $x = (3, 0, 0, \ldots)$'a aittir.
:::

::: answer chk:lwit-ring
1. $\mathbb{F}_4$ üzerinde toplam $(0, 1)$, çarpım $(1, 0)$'dır. $\mathbb{Z}$ üzerinde toplam $(2, 1)$, çarpım $(1, 4)$'tür.
2. $w_n(1) = 1^{p^n} + 0$. Vektör $(0, 1, 0, 0, \ldots)$'dır.
3. Bir tek elemanı vardır, dolayısıyla sıfır halkasıdır.
:::

::: answer chk:lwit-frobenius
1. $V(1) = (0, 1, 0, \ldots) = p$ ve $V(1)^2 = pV(1) = (0, 0, 1, 0, \ldots) = p^2$'dir.
2. $W(\mathbb{F}_3)$'te $3 = (0, 1, 0, \ldots)$ ve $9 = (0, 0, 1, 0, \ldots)$'dır. $W(\mathbb{Z})$'de $27 + 3x_1 = 3$ gerekir, dolayısıyla $3 = (3, -8, \ldots)$'dir.
3. $Vx$, $x$'in bütün bileşenlerini içerir. $F$ ancak ve ancak $A$'da $a^p = 0$, $a = 0$'ı gerektiriyorsa, yani $A$'nın sıfırdan farklı hiçbir nilpotent elemanı yoksa birebirdir.
:::

::: answer chk:lwit-perfect
1. $\mathbb{F}_9$ ve $\mathbb{F}_p \times \mathbb{F}_p$. $\mathbb{F}_p[t]$'de $t$ elemanının $p$-inci kökü yoktur ve son halkada $t^p = 0$'dır.
2. $\mathbb{Z}_p \times \mathbb{Z}_p$'dir, yani bu kalan sınıfı halkasına sahip kesin $p$-halkasıdır.
3. İki; her $\mathbb{F}_4 \to \mathbb{F}_{16}$ homomorfizması için bir tane.
:::

::: answer chk:lwit-mixed
1. $k = \mathbb{F}_4$, $e_K = 2$, $K_0 = \mathbb{Q}_2(\sqrt5)$ ve $\Pi = \sqrt2$ için $x^2 - 2$.
2. $p \cdot 1 = 0$'ı $p \neq 0$'a götürürdü.
3. Bir. Burada $\mathcal{O}_K = W(k)$'dir ve $W(h)$ biricik yükseltmedir. Tersi $W(h^{-1})$ olduğundan birebir örtendir.
:::

::: answer chk:lwit-computing
1. $p^n$. @prop:lwit-weight önermesinin ispatı, $Y_i$'ler olmadan $X_i$'lere göre ağırlık için de işe yarar.
2. $\mathbb{Z}/9$'da $[2] = 8$'dir, dolayısıyla $s = 16 = 7$'dir. O zaman $a_0 = 1$, $s = (7 - 1)/3 = 2$ ve $a_1 = 2$'dir. Çıktı $(1, 2^3) = (1, 2)$'dir.
3. Çıktı, $W_n(\mathbb{F}_q)$'daki toplamdır ve onun tanımı $g$'yi kullanmaz.
:::

::: answer chk:lwit-artin-schreier
1. $\wp(\mathbb{F}_p) = 0$'dır, dolayısıyla koşul $a_0 \neq 0$'dır. Cismin $p^{p^n}$ elemanı vardır.
2. $y_0 = 0$ ve $y_1^2 + y_1 = t^{-1}$. Derece $2$'dir.
3. Yalnızca $K(y_0)$, çünkü mertebesi $4$ olan bir devirli grubun mertebesi $2$ olan yalnız bir alt grubu vardır.
:::

::: answer chk:lwit-view
1. $\lim 2^{p^j} = [2]$'dir; bu, tek sayı olan $p$ için bir birim köktür, $p = 2$ için ise $0$'dır. Demek ki $2$ değildir ve dönüşüm toplamsal değildir.
2. Aynı köklerle $(p^{1/p}, p^{1/p^2}, \ldots)$ dizisi.
3. Hayır. $[p^\flat] - p$ vektörünün ilk bileşeni $p^\flat \neq 0$'dır.
:::

## Alıştırmalar

::: solution exr:lwit-add-three
$S_0 = 2$ ve $S_1 = 0 + 0 - 1 - 1 = 1$'dir, dolayısıyla toplam $(2, 1)$'dir. Bu, $\mathbb{Z}/9$'da $1 + 1 = 2$'dir. Test: $(2, 1) = [2] + 3[1]$'dir ve $[2] = 2^3 = 8$, $8 + 3 = 11 = 2$ verir.
:::

::: solution exr:lwit-ghost-teichmuller
$w_n([a]) = a^{p^n}$'dir. $[a] + [-a]$ için hayalet bileşenler $a^{p^n} + (-a)^{p^n}$'dir. Bu, tek sayı olan $p$ için $0$'dır. $p = 2$ için, $n = 0$ iken $0$, $n \geq 1$ iken $2a^{2^n}$'dir. $a = 1$ ve $p = 2$ için $x_0 = 0$ ve $x_0^2 + 2x_1 = 2$ gerekir, dolayısıyla ilk bileşenler $(0, 1)$'dir.
:::

::: solution exr:lwit-z-four
Kural $(a, b) + (a', b') = (a + a', b + b' + aa')$'dür.

| $+$ | $(0,0)$ | $(1,0)$ | $(0,1)$ | $(1,1)$ |
| --- | --- | --- | --- | --- |
| $(0,0)$ | $(0,0)$ | $(1,0)$ | $(0,1)$ | $(1,1)$ |
| $(1,0)$ | $(1,0)$ | $(0,1)$ | $(1,1)$ | $(0,0)$ |
| $(0,1)$ | $(0,1)$ | $(1,1)$ | $(0,0)$ | $(1,0)$ |
| $(1,1)$ | $(1,1)$ | $(0,0)$ | $(1,0)$ | $(0,1)$ |

$1 = (1, 0)$'ın katları $(1, 0), (0, 1), (1, 1), (0, 0)$'dır. Demek ki $a, b \in \{0, 1\}$ ile $(a, b) \mapsto a + 2b$, $\mathbb{Z}/4$'e bir izomorfizmadır.
:::

::: solution exr:lwit-two
$2 = (0, 1, 0, \ldots)$'dır. $F$ birim dönüşümdür, dolayısıyla $F(2) = 2$'dir. $V(2) = (0, 0, 1, 0, \ldots) = 4$'tür. @eq:lwit-expansion gereğince $1 + V(2) = [1] + V^2[1] = (1, 0, 1, 0, \ldots) = 5$'tir.
:::

::: solution exr:lwit-product-one
$X_0^pY_0^p + pP_1 = (X_0^p + pX_1)(Y_0^p + pY_1)$, $P_1 = X_0^pY_1 + X_1Y_0^p + pX_1Y_1$ verir. $pA = 0$ için $(a, b)(a', b') = (aa', a^pb' + a'^pb) = (1, 0)$ gerekir. Demek ki $a' = a^{-1}$ ve $b' = -a^{-2p}b$'dir.
:::

::: solution exr:lwit-s-two
$4S_2 = X_0^4 + Y_0^4 + 2X_1^2 + 2Y_1^2 + 4X_2 + 4Y_2 - S_0^4 - 2S_1^2$ gerekir. Burada şunlar geçerlidir:
$$ X_0^4 + Y_0^4 - (X_0 + Y_0)^4 = - 4X_0^3Y_0 - 6X_0^2Y_0^2 - 4X_0Y_0^3 , $$
$$ 2X_1^2 + 2Y_1^2 - 2S_1^2 = - 4X_1Y_1 + 4X_0X_1Y_0 + 4X_0Y_0Y_1 - 2X_0^2Y_0^2 . $$
Topluyor ve $4$'e bölüyoruz:
$$ S_2 = X_2 + Y_2 - X_1Y_1 + X_0X_1Y_0 + X_0Y_0Y_1 - X_0^3Y_0 - 2X_0^2Y_0^2 - X_0Y_0^3 . $$
$X_1 = X_2 = Y_1 = Y_2 = 0$ için bu, @eq:lwit-s-two-short eşitliğidir. $(1, 1, 1) + (1, 0, 0)$ için $S_0 = 0$, $S_1 = 1 + 0 - 1 = 0$ ve $S_2 = 1 + 1 - 1 - 2 - 1 = -2 = 0$ elde ederiz. Bu, $\mathbb{Z}/8$'de $7 + 1 = 0$'dır.
:::

::: solution exr:lwit-p-invertible
Verilen $u_n$'ler için $u_n = w_n(x_0, \dots, x_n)$'yi, birbiri ardına, $p^n$'ye bölerek $x_n$ için çözüyoruz. Demek ki $w$ birebir örtendir ve bir homomorfizmadır. $F$, $(u_0, u_1, \ldots) \mapsto (u_1, u_2, \ldots)$'ye, $V$ ise $(u_0, u_1, \ldots) \mapsto (0, pu_0, pu_1, \ldots)$'e karşılık gelir. $W(\mathbb{Q}) \cong \mathbb{Q}^{\mathbb{N}}$ bir tamlık bölgesi değildir, çünkü $\mathbb{Q}^{\mathbb{N}}$'deki $(1, 0, 0, \ldots)$ ve $(0, 1, 0, \ldots)$'ın çarpımı $0$'dır.
:::

::: solution exr:lwit-torsion
$2[x] = (0, x^2, 0, \ldots) = 0$'dır. Genel olarak $py = 0$, bütün $i$'ler için $y_i^p = 0$ demektir. $A$'nın sıfırdan farklı hiçbir nilpotent elemanı yoksa $y = 0$'dır. Aksi hâlde $a \neq 0$ ve en küçük $r \geq 1$ ile $a^{p^r} = 0$ olsun. $b = a^{p^{r - 1}}$ için $b \neq 0$ ve $b^p = 0$'dır, dolayısıyla $p[b] = 0$'dır.
:::

::: solution exr:lwit-units
1. $V^i(x)z = V^i(x\,F^i(z))$ ve $FV = VF$ gereğince $V^i(x)V^j(y)$ çarpımı $V^i(x\,V^jF^i(y))$'dir ve $V^jW(A)$ bir ideal olduğundan $x\,V^jF^i(y) \in V^jW(A)$'dır.
2. $xy = 1$ ise $x_0y_0 = 1$'dir. Tersine $x_0$ bir birim olsun. $x[x_0^{-1}]$'in ilk bileşeni $1$'dir, dolayısıyla bu, $z \in VW(A)$ ile $1 - z$'dir. 1. madde gereğince $z^j \in V^jW(A)$'dır. $1 + z + \dots + z^{j}$ toplamlarının indisi en çok $j$ olan bileşenleri sabit kalır, dolayısıyla bir $u$ vektörü tanımlarlar. O zaman $(1 - z)u - 1$, bütün $V^jW(A)$'lardadır ve $0$'dır.
3. $x_0 \neq 0$'dır ve öteki bileşenler serbesttir: $(q - 1)q^{n - 1}$.
:::

::: solution exr:lwit-v-additive
@eq:lwit-ghost-v gereğince $V(x + y)$ ve $V(x) + V(y)$'nin hayalet bileşenleri $0$ ve $p\,w_{n - 1}(x) + p\,w_{n - 1}(y)$'dir. Hayalet dönüşümün birebir olduğu $\mathbb{Z}[X_0, \ldots, Y_0, \ldots]$ üzerinde $x = (X_0, X_1, \ldots)$ ve $y = (Y_0, Y_1, \ldots)$ alın. Demek ki $V(x) + V(y) = V(x + y)$'dir ve indisi $n$ olan bileşen iddiadır. Çarpım için $V(x)V(y) = pV(xy)$'dir ve bu, $V(xy)$ değildir. Demek ki böyle bir kural yoktur. Daha ilk adımda $P_1(0, X_0; 0, Y_0) = pX_0Y_0$'dır, oysa $P_0 = X_0Y_0$'dır.
:::

::: solution exr:lwit-f-minus-one
$a \in W(\bar{\mathbb{F}}_p)$ olsun. @thm:lwit-artin-schreier teoreminin 1. maddesindeki gibi, $F(y) = y + a$ denkleminin bileşenleri $y_i^p - y_i = a_i + Q_i$'dir; burada $Q_i$ yalnızca indisi daha küçük olan bileşenlere bağlıdır. Onları, cebirsel kapalı $\bar{\mathbb{F}}_p$ cisminde birbiri ardına çözüyoruz. Çekirdek, bütün $i$'ler için $y_i^p = y_i$ olan $y$'lerden oluşur ve bu, $W(\mathbb{F}_p) = \mathbb{Z}_p$'dir. $W(\mathbb{F}_p)$ üzerinde dönüşüm $0$'dır.
:::

::: solution exr:lwit-domain
$x, y \neq 0$ olsun. $x'_0 \neq 0$ ve $y'_0 \neq 0$ ile $x = V^m(x')$ ve $y = V^n(y')$ yazın. $V(u)z = V(uF(z))$ ve $FV = VF$ gereğince şu geçerlidir:
$$ V^m(x')V^n(y') = V^m\big(x'\,V^nF^m(y')\big) = V^{m + n}\big(F^n(x')F^m(y')\big) . $$
$F^n(x')F^m(y')$'nün ilk bileşeni $x_0'^{p^n}y_0'^{p^m} \neq 0$'dır ve $V$ birebirdir. Demek ki $xy \neq 0$'dır. $x = 1$ için $p = V(1) \neq 0$'dır ve buradan karakteristiğin $0$ olduğu çıkar: karakteristik ya $0$ ya da bir $r$ asal sayısıdır. $r \neq p$ için $r = r \cdot 1$ elemanının ilk bileşeni $A$'da $r \neq 0$'dır.
:::

::: solution exr:lwit-section
1. $p$ modülünde $\varphi(x) \equiv x^p$'dir ve $p$, $\mathcal{O}$'da bir sıfır bölen değildir. $u_n = \varphi^n(x)$ dizisi $u_n = \varphi(u_{n - 1})$'i sağlar. Demek ki @lem:lwit-dwork tam olarak bir $s(x)$ vektörü verir. Hayalet dönüşüm birebirdir ve $x \mapsto (\varphi^n(x))_n$ bir halka homomorfizmasıdır, dolayısıyla $s$ bir halka homomorfizmasıdır. $w_0(s(x)) = x$ olduğundan birebirdir.
2. Bileşke, $x$'i ilk bileşeni $p$ modülünde $x$ olan bir vektöre götürür. Onu $W(k) \to \mathcal{O}$ izomorfizmasıyla birleştirin. @thm:lwit-universal gereğince $k$'nin birim dönüşümü üzerindeki biricik $W(k) \to \mathcal{O}$ homomorfizması bu izomorfizmadır ve böylece $\mathcal{O} \cong W(k)$'nin, $k$'nin birim dönüşümü üzerindeki biricik endomorfizması birim dönüşümdür.
3. $x_0 = p$ ve $p^p + px_1 = \varphi(p) = p$'dir. Demek ki $s(p) = (p, 1 - p^{p - 1}, \ldots)$'dir.
:::

::: solution exr:lwit-not-noetherian
1. $V(x)V(y) = pV(xy) = V(pxy)$'dir ve $V$ toplamsaldır. Demek ki böyle çarpımların toplamları $V(pW(k))$'nin elemanlarıdır.
2. $n \geq 2$ ve $y = V^n[b] \in V^nW(k)$ olsun. $M_{n + 1} = M_n$ ise $y = V^{n + 1}(z) + V(pz')$'dür. $V$ birebir olduğundan $V^{n - 1}[b] - V^n(z) = pz'$'dür. @eq:lwit-expansion gereğince sol tarafın indisi $n - 1 \geq 1$ olan bileşeni $b$'dir. Sağ tarafta indisi pozitif olan her bileşen bir $p$-inci kuvvettir. Bu bir çelişkidir.
3. $\mathfrak{a}/\mathfrak{a}^2$, $W(k)/\mathfrak{a} = k$ üzerinde bir vektör uzayıdır ve $V^nW(k)$'ler ideal olduğundan $M_n$'ler alt uzaylardır. Sonsuz, kesin azalan bir zincir oluştururlar. Demek ki boyut sonsuzdur, ama sonlu üreteçli bir ideal sonlu bir boyut verirdi.
:::

::: solution exr:lwit-fixed-vectors
$k = \bar{\mathbb{F}}_p$ ve $\bar M = M/pM$ olsun. $\Phi$ dönüşümü, $\bar M$'nin $\Phi(cm) = c^p\Phi(m)$ olan birebir örten ve toplamsal bir dönüşümünü verir.

1. $\bar M$'de $m \neq 0$ olsun. $\Phi(m) = cm$ ise $c \neq 0$'dır ve $u^{p - 1} = c^{-1}$ için $um$ sabittir. Aksi hâlde $m, \Phi(m)$ bir tabandır ve $\Phi^2(m) = \alpha m + \beta\Phi(m)$'dir. Burada $\alpha \neq 0$'dır: aksi hâlde $\Phi(\Phi(m)) = \Phi(\beta^{1/p}m)$ ve $\Phi(m) = \beta^{1/p}m$ olurdu. $um + v\Phi(m)$ vektörü ancak ve ancak $u = \alpha v^p$ ve $v = u^p + \beta v^p$ ise, yani $\alpha^pv^{p^2} + \beta v^p - v = 0$ ise sabittir. Bu polinomun türevi $-1$'dir, dolayısıyla $p^2$ farklı kökü vardır ve bunlardan en az biri $0$ değildir. Demek ki sabit bir $e_1 \neq 0$ vektörü vardır. Aynı biçimde $\bar M/ke_1$'in sıfırdan farklı bir sabit vektörü vardır. $e_2$ bir yükseltme olsun. O zaman $\Phi(e_2) = e_2 + ce_1$'dir ve $u^p - u = -c$ ile $e_2 + ue_1$ sabittir.
2. $e_1, e_2 \in M$ yükseltmeleri $M$'nin bir tabanıdır, çünkü verilen bir tabana geçişin determinantı $p$ modülünde bir birimdir. $r \geq 1$ ile $\Phi(e_i) = e_i + p^r\delta_i$ olduğunu varsayın. $e_i' = e_i + p^r\eta_i$ için $\Phi(e_i') - e_i' = p^r(\delta_i + \Phi(\eta_i) - \eta_i)$'dir. $\bar M$'nin sabit vektörlerden oluşan tabanında $\Phi - 1$ dönüşümü iki koordinatta da $u \mapsto u^p - u$'dur, dolayısıyla örtendir. $\eta_i$'yi, parantez $pM$'de olacak biçimde seçiyoruz. $r \to \infty$ için limit, sabit vektörlerden oluşan bir tabandır.
3. Sabit vektörlerden oluşan bir taban için $\Phi(x_1e_1 + x_2e_2) = F(x_1)e_1 + F(x_2)e_2$'dir. @exr:lwit-f-minus-one gereğince vektör ancak ve ancak $x_1, x_2 \in \mathbb{Z}_p$ ise sabittir.
:::

::: solution exr:lwit-upper-breaks
@exr:lrmg-artin-schreier alıştırmasının ispatı yalnızca sağ tarafın değerlemesini kullanır. Şunu gösterir: $E$, karakteristiği $p$ olan bir yerel cisimse ve $v_E(c) = -m$, $m \geq 1$ ve $p \nmid m$ ile $z^p - z = c$ ise $E(z)/E$ tam dallanır, derecesi $p$ ve sıçraması $m$'dir, ayrıca $v_{E(z)}(z) = -m$'dir.

1. Demek ki $K_1/K$ tam dallanır, derecesi $p$ ve sıçraması $m_0$'dır. @thm:lwit-artin-schreier gereğince $K(y)/K$ devirlidir ve derecesi $p^2$'dir. $G = \mathbb{Z}/p^2$ onun grubu ve $H = p\mathbb{Z}/p^2$, $K(y)/K_1$'in grubu olsun. @thm:lrmg-upper gereğince $G^vH = G$ ancak ve ancak $v \leq m_0$ ise geçerlidir ve $G^vH = G$, $G^v = G$'yi gerektirir. Demek ki ilk üst sıçrama $m_0$'dır. Özel olarak $G_0 = G$'dir.
2. $a_1 = 0$ olsun. @eq:lwit-s-one gereğince şu geçerlidir:
$$ y_1^p - y_1 = - \sum_{i = 1}^{p - 1} \frac1p\binom pi\, y_0^ia_0^{p - i} . $$
$K_1$'de $y_0$ ve $a_0$'ın değerlemeleri $-m_0$ ve $-pm_0$'dır. Değerlemesi en küçük olan, $i = 1$ olan terimdir; bu değerleme, $l = m_0(p^2 - p + 1)$ ile $-l$'dir ve $p \nmid l$'dir. Demek ki $H$'nin sıçraması $l > m_0$'dır. $H_u = G_u \cap H$ olduğundan $G$'nin alt sıçramaları $m_0$ ve $l$'dir ve $m_0 < u \leq l$ için $G_u = H$'dir. İkinci üst sıçrama şudur:
$$ \varphi_{K(y)/K}(l) = m_0 + \frac{l - m_0}p = p\,m_0 . $$
3. $E$, $[a_0]$ ve $V[a_1]$ için genişlemelerin bileşik cismi ve $\Gamma = \operatorname{Gal}(E/K)$ olsun. $\chi', \chi'': \Gamma \to \mathbb{Z}/p^2$, iki denklemin $z$ çözümleri için $\sigma \mapsto \sigma(z) - z$ homomorfizmaları olsun. $\wp$ toplamsal olduğundan $\chi = \chi' + \chi''$, $a$'ya aittir ve @thm:lrmg-upper gereğince $\chi(\Gamma^v) = G^v$'dir. 2. madde gereğince ancak ve ancak $v > pm_0$ ise $\chi'(\Gamma^v) = 0$'dır. $a_1 \neq 0$ ise $V[a_1]$ için genişleme $z_1^p - z_1 = a_1$ ile verilir, dolayısıyla ancak ve ancak $v > m_1$ ise $\chi''(\Gamma^v) = 0$'dır. $a_1 = 0$ ise $\chi'' = 0$'dır. $w = \max(pm_0, m_1)$ olsun. $v > w$ için $G^v = 0$ elde ederiz. $p \nmid m_1$ ya da $m_1 = 0$ olduğundan $pm_0 \neq m_1$'dir. Demek ki $v = w$ için iki homomorfizmadan tam olarak biri $\Gamma^w$ üzerinde sıfırdır ve $G^w \neq 0$'dır. Buradan $w$'nin son sıçrama olduğu çıkar ve 1. madde gereğince ilk sıçrama $m_0$'dır.
:::

::: solution exr:lwit-compute
@alg:lwit-polynomials tabloyu verir.

| $n$ | $0$ | $1$ | $2$ | $3$ | $4$ |
| --- | --- | --- | --- | --- | --- |
| $S_n$'nin terimleri | $2$ | $3$ | $8$ | $40$ | $454$ |
| bir katsayının en büyük mutlak değeri | $1$ | $1$ | $2$ | $12$ | $992$ |
| $\mathbb{F}_2$ üzerindeki terimler | $2$ | $3$ | $5$ | $9$ | $17$ |

$W(\mathbb{F}_2) = \mathbb{Z}_2$'de bileşenler ikili basamaklardır. Demek ki $\mathbb{F}_2$ üzerinde, $c_0 = 0$, $c_{n + 1} = x_ny_n + c_nx_n + c_ny_n$ ikili eldesiyle, $S_n = x_n + y_n + c_n$'dir. $c_n$'nin $r$ terimi varsa $c_{n + 1}$'in $2r + 1$ terimi vardır. Demek ki $c_n$'nin $2^n - 1$, $S_n$'nin ise $2^n + 1$ terimi vardır.
:::

::: solution exr:lwit-lean
```lean
import Mathlib.RingTheory.WittVector.Compare
import Mathlib.RingTheory.WittVector.Identities

open WittVector

variable (p : ℕ) [Fact p.Prime]

theorem witt_iso : Nonempty (WittVector p (ZMod p) ≃+* ℤ_[p]) :=
  ⟨WittVector.equiv p⟩

theorem equiv_verschiebung (x : WittVector p (ZMod p)) :
    WittVector.equiv p (verschiebung x) = p * WittVector.equiv p x := by
  have h : verschiebung x = x * p := by
    rw [← verschiebung_frobenius, frobenius_zmodp]
  rw [h, map_mul, map_natCast, mul_comm]
```
$VF = p$ kuralı $p$ karakteristiğinde geçerlidir ve $F$, $W(\mathbb{F}_p)$ üzerinde birim dönüşümdür. Demek ki $V$, $p$ ile çarpmadır.
:::
