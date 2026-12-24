---
title: "Çözümler"
source: content/T5-local-fields/07-ramification-groups/solutions.md
source_hash: "9d7a1670"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:lrmg-opening
1. $\sigma(\Pi) - \Pi = -2\sqrt2$'nin değerlemesi $3$'tür.
2. Toplam $2 + 4 + 2 = 8$'dir. Minimal polinom $g(x) = (x + 1)^4 + 1$'dir, dolayısıyla $g'(\Pi) = 4\zeta^3$'ün değerlemesi de $8$'dir. Bu bir rastlantı değildir, çünkü $g'(\Pi)$, $\Pi - \sigma_a(\Pi)$'lerin çarpımıdır.
3. Evet. $3 \cdot 7 = 21 \equiv 5 \pmod 8$'dir, dolayısıyla $\sigma_3\sigma_7 = \sigma_5$'tir.
:::

::: answer chk:lrmg-monogenic
1. İki sorunun da cevabı hayırdır. $(i\sqrt3)^2 = -3$ olduğundan birinci halkanın $\mathbb{Z}_3$ üzerindeki rankı $2$'dir, $\mathcal{O}_L$'nin rankı ise $4$'tür. İkinci halka $\mathbb{Z}_3[i]$'dir ve rankı yine $2$'dir.
2. Örneğin $x = \zeta_3 + \sqrt2$. $h(X) = X^2 + X + 1$ ile $h(x) = 2 + \sqrt2(2\zeta_3 + 1)$ elde ederiz; bunun değerlemesi $v_L = 1$'dir.
3. $v_L(h(x)) = 1$ olan bir $x$'e geçme adımı. $e = 1$ için @eq:lrmg-basis içinde yalnızca $j = 0$ görülür, dolayısıyla $\alpha$ sınıfındaki her $a$ bir üreteçtir.
:::

::: answer chk:lrmg-lower
1. $G_0$, $L$'nin $\mathbb{Q}_2(\sqrt5)$ üzerindeki grubudur ve mertebesi $2$'dir. Aşikâr olmayan elemanı $\Pi = \sqrt3 - 1$'i $-\sqrt3 - 1$'e gönderir. Farkın değerlemesi $v_L(2) = 2$'dir. Demek ki $G_{-1} = G$'dir, $G_0 = G_1$'in mertebesi $2$'dir ve $G_2 = 1$'dir.
2. $\mathcal{O}_L = \mathcal{O}_K[\Pi]$'dir, dolayısıyla $i_G(\sigma) = v_L(\sigma(\Pi) - \Pi) = v_L(a - 2\Pi)$'dir. Sıçrama $i_G(\sigma) - 1$'dir.
3. $\Pi$, $\mathcal{O}_L$'yi yalnızca $\mathcal{O}_{L_0}$ üzerinde üretir. $L = \mathbb{Q}_3(i, \sqrt3)$ için $\sigma(i) = -i$ ve $\sigma(\sqrt3) = \sqrt3$ olsun. O zaman $\Pi = \sqrt3$ için $\frac{\sigma(\Pi)}\Pi = 1$'dir, ama $\sigma \notin G_0$'dır.
:::

::: answer chk:lrmg-quotients
1. $\frac{\sigma_4(\Pi)}\Pi - 1 = \frac{\zeta^4 - \zeta}\Pi = \frac{\zeta(\zeta^3 - 1)}\Pi$'dir. Burada $\zeta^3 - 1 = \Pi^3 + 3\Pi^2 + 3\Pi \equiv \Pi^3 \pmod{\Pi^4}$'tür, çünkü $v_L(3) = 6$'dır. Demek ki oran $\Pi^3$ modülünde $\Pi^2$'dir ve $\theta_2(\sigma_4) = 1$'dir.
2. $\lvert G_0 \rvert = e = 20$'dir ve $G_1$'in mertebesi, $20$'deki $5$ kuvveti olan $5$'tir.
3. $G_1$, mertebesi tek sayı olan bir grubun içinde bir $2$-gruptur, dolayısıyla $G_1 = 1$'dir. O zaman $e = \lvert G_0 \rvert$ tek sayıdır ve genişleme uysaldır.
:::

::: answer chk:lrmg-herbrand
1. $L/M$'nin grubu, sıçraması $3$ olan $\{1, \sigma_5\}$'tir. Demek ki $u \leq 3$ için $\varphi_{L/M}(u) = u$ ve $u \geq 3$ için $\varphi_{L/M}(u) = 3 + \frac{u - 3}2$'dir. $G_1$'in görüntüsünün numarası $\varphi_{L/M}(1) = 1$'dir ve bu, $\mathbb{Q}_2(i)$'nin sıçramasıdır.
2. $\frac u{e'}$'dür, çünkü $t > 0$ için $G_t = 1$'dir.
3. $\sigma_2, \sigma_5, \sigma_8$ otomorfizmalarının görüntüsü $s$'dir ve her biri için $i_G = 1$'dir. Toplamın $e(L/M) = 3$'e bölünmüşü $1$'dir. $M$'de $\zeta_3 - 1$ yerel üreteci $\zeta_3^{-1} - 1$'e gider. Farkın değerlemesi $1$'dir, dolayısıyla $i_{G/H}(s) = 1$'dir.
:::

::: answer chk:lrmg-upper
1. Cisimler $\mathbb{Q}_2(\sqrt3)$ ve $\mathbb{Q}_2(\sqrt7)$'dir. $21 \equiv 5 \pmod 8$ olduğundan üçüncü cisim, sıçraması $-1$ olan $\mathbb{Q}_2(\sqrt5)$'tir.
2. $-1 \leq v \leq 0$ için $G^v = S_3$, $0 < v \leq \frac32$ için $G^v = A_3$ ve $v > \frac32$ için $G^v = 1$'dir.
3. $\varphi(t) = \frac{9 + 3(t - 1)}9 = 1 + \frac{t - 1}3$ bir tam sayıdır, dolayısıyla $t \equiv 1 \pmod 3$'tür.
:::

::: answer chk:lrmg-cyclotomic
1. Alt sıçramalar $0$ ve $4$, üst sıçramalar $0$ ve $1$'dir.
2. $a - 1 = -2$, $i_G(\sigma_{-1}) = 2$ verir. $n = 3$ için $\{1, \sigma_{-1}\}$'in cismi, sıçraması $2$ olan $\mathbb{Q}_2(\sqrt2)$'dir.
3. $G^{5/2} = G(3)$'tür. Bunlar $81$ modülündeki, $a \equiv 1 \pmod{27}$ olan $a$'lardır, dolayısıyla mertebe $3$'tür.
:::

::: answer chk:lrmg-norm-index
1. $\sqrt3$'ün normu $-3$'tür. Genişleme uysaldır, dolayısıyla birim olan normlar, $\mathbb{F}_3^\times$'deki sınıfı bir kare olan birimlerdir. Bunlar $1 + 3\mathbb{Z}_3$'ün elemanlarıdır. Norm grubu, indeksi $2$ olan $\langle -3 \rangle \times (1 + 3\mathbb{Z}_3)$'tür.
2. $s(m) = \lfloor \frac{m + 4}3 \rfloor$'ün değerleri $1, 1, 2, 2, 2$'dir.
3. Uysal durumda $k^\times$'in mertebesi için. Vahşi durumda $k$ üzerindeki $x \mapsto x^p$ dönüşümü, $k$ sonlu olduğundan örtendir ve $x^p - \beta x$'in görüntüsünün indeksi, çekirdeğin $p$ elemanı olduğundan $p$'dir.
:::

::: answer chk:lrmg-computing
1. $v_L(c_1) = \min(2 + 1 - 2, 2 + 2 - 2) = 1$ olduğundan noktalar $(1, 1)$ ve $(2, 0)$'dır. Eğimi $-1$ olan tek bir kenar vardır, dolayısıyla sıçrama $1$'dir. Kökler $1 \pm \sqrt3$'tür ve cisim $\mathbb{Q}_2(\sqrt3)$'tür.
2. $c_n = a_n = 1$'dir. $g(\Pi x + \Pi)$'de $x$'in katsayısı $\Pi g'(\Pi)$'dir, dolayısıyla $c_1 = \frac{g'(\Pi)}{\Pi^{n - 1}}$'dir.
3. $\varphi(1) = 1$ değeri $g_1 = g_0$'ı, son eğim ise $g_0 = 8$'i verir. O zaman $g_2 + g_3 = 8 \cdot \frac12 = 4$'tür. Mertebeler $g_2 \geq g_3$ olan $2$ kuvvetleridir, dolayısıyla liste $8, 8, 2, 2, 1$'dir.
:::

## Alıştırmalar

::: solution exr:lrmg-zeta-five
Genişleme $\Pi = \zeta - 1$ ile tam dallanır ve derecesi $p - 1$'dir. $a \neq 1$ için $\zeta^{a - 1}$ sayısı yine ilkel bir $p$-inci birim köktür. Demek ki $\sigma_a(\Pi) - \Pi = \zeta(\zeta^{a - 1} - 1)$'in değerlemesi $1$'dir. O hâlde $G_{-1} = G_0 = G$ ve $G_1 = 1$'dir. Herbrand fonksiyonu $u \geq 0$ için $\varphi(u) = \frac u{p - 1}$'dir, yani $p = 5$ için $\frac u4$'tür. $p = 2$ için cisim $\mathbb{Q}_2$'dir ve $G = 1$'dir.
:::

::: solution exr:lrmg-sqrt-three
$\sigma(\sqrt3) - \sqrt3 = -2\sqrt3$'ün değerlemesi $1$'dir, dolayısıyla sıçrama $0$'dır. Genel olarak $G$'nin mertebesi $2$'dir, dolayısıyla $G_1$ $p$-grubu tek sayı olan $p$ için aşikârdır. Genişleme dallanır, dolayısıyla $G_0 = G$'dir. Sıçrama $0$'dır.
:::

::: solution exr:lrmg-phi-nine
$G_0, \dots, G_3$'ün mertebeleri $6, 3, 3, 1$'dir. Demek ki $\varphi$'nin değerleri $0$, $\frac12$, $1$ ve $\frac76$'dır. Eğimler $0 < u < 2$ için $\frac12$ ve $u > 2$ için $\frac16$'dır. Ters fonksiyonun eğimleri $2$ ve $6$'dır. Demek ki $\psi(1) = 2$ ve $\psi(2) = 2 + 6 = 8$'dir. $8$ sayısı $\mathbb{Q}_3(\zeta_{27})$'deki bir sonraki alt sıçramadır.
:::

::: solution exr:lrmg-norms-unramified
Genişleme dallanmamıştır ve derecesi $2$'dir. @prop:lunr-norm-units gereğince her birim bir normdur ve bir normun değerlemesi çift sayıdır. Demek ki norm grubu $1, 3, 5, 7$ sınıflarından oluşur. $2$ sayısı bir norm değildir. $2 + \sqrt5$ elemanının normu $4 - 5 = -1$'dir.
:::

::: solution exr:lrmg-subgroup-upper
$H$'nin alt sıçraması $2$'dir. Alt grubun fonksiyonu $2$'ye kadar $u$'dur, dolayısıyla üst sıçraması da $2$'dir. O hâlde $v \leq 2$ için $H^v = H$ ve $v > 2$ için $H^v = 1$'dir. $G$'nin üst sıçramaları $0$ ve $1$'dir ve $0 < v \leq 1$ için $G^v = H$'dir. Demek ki $H \cap G^v$, $v \leq 1$ için $H$'dir ve $v > 1$ için $1$'dir. İki grup $1 < v \leq 2$ için farklıdır.

Kübik alt cisim, $\{1, \sigma_8\}$ ile alınan bölüm grubuna aittir. @thm:lrmg-upper gereğince $G^v$'nin görüntüsünün mertebesi $v \leq 1$ için $3$, $v > 1$ için $1$'dir. Demek ki üst sıçrama $1$'dir. Bu kübik genişleme için alt sıçrama $\psi(1) = 1$'dir, çünkü fonksiyonu ilk pozitif sıçramaya kadar $u$'dur.
:::

::: solution exr:lrmg-biquadratic
1. Alt cisimler, sıçramaları $2, 1, 2$ olan $\mathbb{Q}_2(\sqrt2)$, $\mathbb{Q}_2(\sqrt3)$ ve $\mathbb{Q}_2(\sqrt6)$'dır. @ex:lrmg-composite örneğindeki gibi $v \leq 1$ için $G^v = G$'dir. $1 < v \leq 2$ için sabit cismi $\mathbb{Q}_2(\sqrt3)$ olan, mertebesi $2$ olan gruptur ve $v > 2$ için $1$'dir. Üst sıçramalar $1$ ve $2$'dir. Alt sıçramalar $\psi(1) = 1$ ve $\psi(2) = 1 + 2 = 3$'tür.
2. $\mathbb{Q}_2(\sqrt2)$, $\mathbb{Q}_2(\sqrt5)$, $\mathbb{Q}_2(\sqrt{10})$ alt cisimlerinin sıçramaları $2, -1, 2$'dir. Demek ki üst sıçramalar $-1$ ve $2$'dir ve $G_0$'ın mertebesi $2$'dir. O zaman $2$'ye kadar $\varphi(u) = u$'dur ve alt sıçramalar aynıdır.
3. Sıçramalar $v_1 \leq v_2 \leq v_3$ olsun. @thm:lrmg-upper gereğince $v > v_2$ için $G^v$ grubu iki farklı kuadratik cisim üzerinde aşikârdır. Bunlar $L$'yi üretir, dolayısıyla $G^v = 1$'dir. O zaman $G^v$ üçüncü cisim üzerinde de aşikârdır ve $v_3 \leq v_2$'dir.
:::

::: solution exr:lrmg-tame
$p$, $k$'nin karakteristiği olsun. $p = 0$ için bütün genişlemeler uysaldır ve $G_1 = 1$'dir. Şimdi $p > 0$ olsun. Genişleme ancak ve ancak $e = \lvert G_0 \rvert$, $p$ ile aralarında asal ise uysaldır. @cor:lrmg-structure gereğince $G_1$, $G_0$'ın Sylow $p$-alt grubudur. Demek ki bu, $G_1 = 1$ demektir.

$G_1$ grubu $G$'de normaldir. $M = L^{G_1}$ için $M/K$'nin eylemsizlik grubu, $u = 0$ ile @thm:lrmg-herbrand gereğince, $G_0$'ın $G_0/G_1$ görüntüsüdür. Mertebesi $p$ ile aralarında asaldır, dolayısıyla $M/K$ uysaldır. $M'/K$, $L$ içindeki bir uysal genişleme ve $H' = \operatorname{Gal}(L/M')$ olsun. O zaman $e(M'/K) = \frac{\lvert G_0 \rvert}{\lvert G_0 \cap H' \rvert}$, $p$ ile aralarında asaldır. Demek ki $G_0 \cap H'$, $G_0$'ın bir Sylow $p$-alt grubunu içerir. Bu $G_1$'dir, çünkü böyle yalnız bir alt grup vardır. $G_1 \subseteq H'$'den $M' \subseteq M$ elde ederiz.
:::

::: solution exr:lrmg-artin-schreier
Doğrudan $t^{-m}$'yi ele alıyoruz. $y^p - y$'nin bir kutbu olduğundan $v_L(y) < 0$'dır ve o zaman $v_L(y^p - y) = p\,v_L(y)$'dir. Demek ki $p\,v_L(y) = -m\,e(L/K)$'dir. $p$, $m$'yi bölmediğinden $e(L/K) \leq [L : K] \leq p$'yi böler. Demek ki $L/K$ tam dallanır, derecesi $p$'dir ve $v_L(y) = -m$'dir. $m = 1$ için $\frac1y$ elemanı bir yerel üreteçtir.

$-mb + pc = 1$ olan $b, c$ tam sayılarını seçin. O zaman $\Pi = y^bt^c$ bir yerel üreteçtir ve $p \nmid b$'dir. $a \neq 0$ ile $\sigma(y) = y + a$ için şu geçerlidir:
$$ \frac{\sigma(\Pi)}\Pi = \Bigl( 1 + \frac ay \Bigr)^b \equiv 1 + \frac{ab}y \pmod{\Pi^{m + 1}} . $$
Burada $\mathbb{F}_p$'de $ab \neq 0$'dır, dolayısıyla $\frac{\sigma(\Pi)}\Pi - 1$'in değerlemesi $m$'dir. @prop:lrmg-lower önermesinin 6. maddesi gereğince $\sigma \in G_m$ ve $\sigma \notin G_{m + 1}$'dir. Sıçrama $m$'dir. Demek ki $p$ karakteristiğinde, derecesi $p$ olan genişlemelerin sıçramaları sınırlı değildir.
:::

::: solution exr:lrmg-a5-s4
1. $A_5$ grubu basittir ve değişmeli değildir, dolayısıyla çözülebilir değildir. @cor:lrmg-solvable gereğince ortaya çıkamaz.
2. $S_4$'ün normal alt grupları, $V$'nin mertebesi $4$ olmak üzere $1$, $V$, $A_4$ ve $S_4$'tür. $S_4/G_0$ bölüm grubu devirlidir, dolayısıyla $G_0$, $A_4$ ya da $S_4$'tür. $G_1$ grubu $S_4$'ün normal bir $p$-alt grubudur, dolayısıyla $G_1$ ya $1$'dir ya da $p = 2$ ile $V$'dir. $G_0/G_1$ bölüm grubu devirlidir. $A_4$, $S_4$ ve $S_4/V \cong S_3$ grupları devirli değildir. Demek ki $G_0 = A_4$, $G_1 = V$ ve $p = 2$'dir.
3. $x^4 + 2x + 2$ polinomu bir Eisenstein polinomudur. Demek ki indirgenemezdir ve $4$, $G$ grubunun mertebesini böler. $(0, 2), (1, 3), (3, 0)$ noktaları $y^3 - 8y - 4$'ün Newton çokgenini, yani eğimi $-\frac23$ olan tek bir kenarı verir. Demek ki $y$ sıfırlarının değerlemesi $\frac23$ ve derecesi $3$'tür ve $3$, $G$'nin mertebesini böler. $S_4$'ün, mertebesi $12$'ye bölünen alt grupları $A_4$ ve $S_4$'tür. Diskriminant, $101 \equiv 5 \pmod 8$ olmak üzere $16 \cdot 101$'dir, dolayısıyla $\mathbb{Q}_2$'de bir kare değildir. O hâlde $G$, $A_4$'ün içinde değildir ve $G = S_4$'tür. $5$ kare sınıfı 2. maddeyle uyuşur: $A_4 = G_0$'ın sabit cismi, dallanmamış $\mathbb{Q}_2(\sqrt5)$ cismidir.
:::

::: solution exr:lrmg-psi-whole
$v = -1$ ve $v = 0$ için $\psi(v) = v$'dir. $v > 0$ bir tam sayı ve $u = \psi(v)$ olsun. $m$, $m < u \leq m + 1$ olan tam sayı olsun. @eq:lrmg-herbrand-sum gereğince
$$ \lvert G_0 \rvert v = \lvert G_1 \rvert + \dots + \lvert G_m \rvert + (u - m)\lvert G_{m + 1} \rvert . $$
$G_{m + 1}$'in mertebesi $G_0, \dots, G_m$'nin mertebelerini böler. Demek ki $u - m$ bir tam sayıdır. $\mathbb{Q}_2(\zeta_8)$ için $\varphi(2) = \frac32$'dir. $\psi$'nin $\varphi(t)$'deki eğimi $[G_0 : G_t]$'dir ve $t$ ile büyür. Demek ki $\psi$ dışbükeydir.
:::

::: solution exr:lrmg-norm-squares
$x \in K^\times$ için norm $x^2$'dir. Ayrıca $N(\sqrt d) = \sqrt d \cdot (-\sqrt d) = -d$'dir.

$\mathbb{Q}_2(i)$ cismi için $d = 7$ ve sıçrama $1$'dir. Demek ki norm grubu $1 + 4\mathbb{Z}_2$'yi ve onunla birlikte $1$ ve $5$ sınıflarını içerir. $1 + i$'nin normu $2$'dir. Demek ki $2$ ve $10$ sınıfları da ona aittir. İndeks $2$'dir, dolayısıyla norm grubu $1, 2, 5, 10$ sınıflarından oluşur.

$x + yi$'nin normu $x^2 + y^2$'dir. Demek ki bir $n$ tek sayısı ancak ve ancak $1$ ya da $5$ sınıfında ise, yani $n \equiv 1 \pmod 4$ ise $\mathbb{Q}_2$'de iki karenin toplamıdır.
:::

::: solution exr:lrmg-commutator
$v_L(a) \geq i$ ve $v_L(b) \geq j$'dir. $\beta \in \mathcal{O}_L$ ile $b = \beta\Pi^j$ yazıyoruz. $\sigma \in G_i$ olduğundan $\sigma(\beta) \equiv \beta \pmod{\Pi^{i + 1}}$'dir. Demek ki
$$ \sigma(b) = \sigma(\beta)\Pi^j(1 + a)^j \equiv b + jab \pmod{\Pi^{i + j + 1}} . $$
Aynı biçimde $\tau(a) \equiv a + iab$'dir. O hâlde $\Pi^{i + j + 2}$ modülünde
$$ \sigma\tau(\Pi) - \tau\sigma(\Pi) = \Pi(1 + a)(1 + \sigma(b)) - \Pi(1 + b)(1 + \tau(a)) \equiv (j - i)ab\,\Pi . $$
$\rho = \sigma\tau\sigma^{-1}\tau^{-1}$ ve $\Pi' = \tau\sigma(\Pi)$ olsun. Bu, $\rho(\Pi') = \sigma\tau(\Pi)$ ve $\frac{\Pi'}\Pi \in U_L^{(1)}$ olan bir yerel üreteçtir. Demek ki $\frac{\rho(\Pi')}{\Pi'} \equiv 1 + (j - i)ab \pmod{\Pi^{i + j + 1}}$'dir. @prop:lrmg-lower önermesinin 6. maddesi gereğince $\rho \in G_{i + j}$'dir. @thm:lrmg-quotients gereğince $\rho$'nun sınıfını hesaplamak için $\Pi'$'yü kullanabiliriz. $a\Pi^{-i}$'nin sınıfı $\theta_i(\sigma)$, $b\Pi^{-j}$'nin sınıfı $\theta_j(\tau)$'dur. Bu, formülü verir.
:::

::: solution exr:lrmg-breaks-congruent
$j$ en büyük sıçrama olsun, dolayısıyla $G_{j + 1} = 1$'dir; $i \geq 1$ herhangi bir sıçrama olsun. $\sigma \notin G_{i + 1}$ olan bir $\sigma \in G_i$ ve $\tau \neq 1$ olan bir $\tau \in G_j$ seçin. $\sigma$ ve $\tau$'nun komütatörü $G_{i + j} \subseteq G_{j + 1} = 1$'dedir. Demek ki @exr:lrmg-commutator, $\ell$'de $(j - i)\theta_i(\sigma)\theta_j(\tau) = 0$ verir. $\theta_i(\sigma)$ ve $\theta_j(\tau)$ çarpanlarının ikisi de $0$'dan farklıdır. O hâlde $p$, $j - i$'yi böler. $\geq 1$ olan her sıçrama en büyüğüne denktir, dolayısıyla herhangi ikisi denktir.

$\mathbb{Q}_p(\zeta_{p^n})$ için $\geq 1$ olan sıçramalar, $m \geq 1$ olmak üzere $p^m - 1$ sayılarıdır ve hepsi $\equiv -1 \pmod p$'dir.
:::

::: solution exr:lrmg-quaternion
1. $G_0, \dots, G_4$'ün mertebeleri $8, 8, 2, 2, 1$'dir. Demek ki üst sıçramalar $\varphi(1) = 1$ ve $\varphi(3) = \frac{8 + 2 + 2}8 = \frac32$'dir. Kuaterniyon grubu değişmeli değildir, dolayısıyla teorem uygulanmaz.
2. Kuaterniyon grubunun bütün alt grupları normaldir. Mertebesi $4$ olan üç alt grup, $K$'nin üç kuadratik genişlemesini verir; $\{\pm1\}$ ise onların, grubu $\mathbb{Z}/2 \times \mathbb{Z}/2$ olan bileşik cismini verir. $v \leq 1$ için $G^v = G$'nin görüntüsü bölüm grubunun tamamıdır. $v > 1$ için aşikârdır, çünkü $G^v \subseteq \{\pm1\}$'dir. Demek ki bu dört cismin her birinin üst numaralamadaki biricik sıçraması $1$'dir ve alt numaralamada da böyledir. $L$ için alt sıçramalar $1$ ve $3$'tür.
3. $G_1/G_2$'nin $4$ elemanı vardır ve $\ell$'nin bir alt grubuna izomorftur. $L/K$ tam dallandığından $\ell = k$'dir. Demek ki $K = \mathbb{Q}_2$ olamaz.
:::

::: solution exr:lrmg-norm-tame
$n \geq 1$ ile $w \in U_L^{(n)}$ olsun. $w$'nin bütün eşlenikleri $U_L^{(n)}$'dedir, dolayısıyla $N(w)$, $U_L^{(n)} \cap K = U_K^{(\lceil n/e \rceil)}$'dedir. $m \geq 1$ için bu, $U_L^{(em)}$'nin $U_K^{(m)}$'nin içine ve $U_L^{(em + 1)}$'in $U_K^{(m + 1)}$'in içine gittiğini gösterir. $\ell = k$ olduğundan $U_L^{(em)}/U_L^{(em + 1)}$'deki her sınıf, $a \in \mathcal{O}_K$ ve $K$'nin bir $\pi$ yerel üreteci ile bir $1 + a\pi^m$ elemanını içerir. Bunun normu $(1 + a\pi^m)^e \equiv 1 + ea\pi^m \pmod{\pi^{m + 1}}$'dir. Demek ki bu düzeyde norm $x \mapsto ex$'tir. $e$, $p$ ile aralarında asal olduğundan bu dönüşüm birebir ve örtendir. $\psi_{L/K}(m) = em$ fonksiyonu düzeyi yine verir.

$0$ düzeyinde $w$'nin bütün eşleniklerinin sınıfı aynıdır, dolayısıyla norm, $k^\times$ üzerinde $x \mapsto x^e$'dir. @cor:lrmg-structure gereğince $e$, $q - 1$'i böler. Demek ki çekirdeğin ve koçekirdeğin $e$'şer elemanı vardır.

@thm:lrmg-norm-index ispatındaki gibi $U_K^{(1)}$'in her elemanı bir normdur. Demek ki $[U_K : N(U_L)] = [k^\times : k^{\times e}] = e$'dir. $L$'nin bir yerel üretecinin normu $K$'nin bir yerel üretecidir ve @eq:lrmg-units-index iddiayı verir.
:::

::: solution exr:lrmg-hasse-arf
1. $b = \beta\Pi^t$ ile $\tau(\Pi) = \Pi(1 + b)$ ve $\Pi' = \sigma(\Pi)$ olsun. O zaman
$$ \sigma\tau\sigma^{-1}(\Pi') = \sigma(\tau(\Pi)) = \Pi'(1 + \sigma(\beta)\sigma(\Pi)^t) . $$
Burada $\sigma(\beta) \equiv \beta \pmod \Pi$'dir ve $\frac{\sigma(\Pi)}\Pi$'nin sınıfı $\theta_0(\sigma)$'dır. Demek ki $\theta_t(\sigma\tau\sigma^{-1}) = \theta_0(\sigma)^t\theta_t(\tau)$'dur. Grup değişmelidir, dolayısıyla sol taraf $\theta_t(\tau)$'dur. $t$ bir sıçrama olduğundan $\theta_t(\tau) \neq 0$ olan bir $\tau$ vardır. O hâlde bütün $\sigma \in G_0$'lar için $\theta_0(\sigma)^t = 1$'dir. $\theta_0(G_0)$ grubu devirlidir ve mertebesi $m$'dir, dolayısıyla $m$, $t$'yi böler.
2. $-1$ ve $0$ sıçramaları aynı kalır. Bir tek $t \geq 1$ sıçraması varsa $\varphi(t) = \frac{t\lvert G_1 \rvert}{m\lvert G_1 \rvert} = \frac tm$'dir ve bu, 1. madde gereğince bir tam sayıdır. İki $1 \leq t_1 < t_2$ sıçraması varsa $\lvert G_1 \rvert = p^2$ ve $\lvert G_{t_2} \rvert = p$'dir. Demek ki
$$ \varphi(t_1) = \frac{t_1}m , \qquad \varphi(t_2) = \frac{t_1}m + \frac{t_2 - t_1}{mp} . $$
1\. madde gereğince $m$, $t_2 - t_1$'i böler ve @exr:lrmg-breaks-congruent gereğince $p$ onu böler. $m$, $p$ ile aralarında asal olduğundan $mp$, $t_2 - t_1$'i böler.
3. Üç sıçrama ve $p^3, p^2, p$ mertebeleriyle $p^2$'nin $t_3 - t_2$'yi böldüğünü göstermemiz gerekir. @exr:lrmg-breaks-congruent yalnızca bir $p$ çarpanı verir.
:::

::: solution exr:lrmg-small-degrees
| $K$ | derece | genişlemeler | sıçrama |
| --- | --- | --- | --- |
| $\mathbb{Q}_2$ | $2$ | $\sqrt5$ | $-1$ |
| $\mathbb{Q}_2$ | $2$ | $\sqrt3$, $\sqrt7$ | $1$ |
| $\mathbb{Q}_2$ | $2$ | $\sqrt2$, $\sqrt6$, $\sqrt{10}$, $\sqrt{14}$ | $2$ |
| $\mathbb{Q}_2$ | $3$ | dallanmamış olan | $-1$ |
| $\mathbb{Q}_3$ | $2$ | $\sqrt{-1}$ | $-1$ |
| $\mathbb{Q}_3$ | $2$ | $\sqrt3$, $\sqrt{-3}$ | $0$ |
| $\mathbb{Q}_3$ | $3$ | dallanmamış olan | $-1$ |
| $\mathbb{Q}_3$ | $3$ | dallanan üç genişleme (@ex:lunr-cubic-three) | $1$ |

$\mathbb{Q}_2$'nin dallanan devirli bir kübik genişlemesi uysal olurdu ve o zaman @cor:lrmg-structure gereğince $3$, $q - 1 = 1$'i bölerdi. Demek ki böyle bir genişleme yoktur.

$\mathbb{Q}_3$ için program, katsayıları $0$'dan $26$'ya kadar olan ve diskriminantı bir kare olan $54$ Eisenstein polinomu bulur. Hepsinin sıçraması $1$'dir. İspat için $x^3 + ax^2 + bx + c$, sıçraması $t$ olan devirli bir genişlemenin bir Eisenstein polinomu olsun. O zaman $t \geq 1$'dir ve çokgenin biricik kenarının uzunluğu $2$ ve eğimi $-t$'dir. Demek ki $v_L(c_1) = 2t$'dir. @eq:lrmg-polygon-points gereğince
$$ v_L(c_1) = \min\bigl( 3v_3(b) - 2, \; 3v_3(2a) - 1, \; 3 \bigr) \leq 3 . $$
Demek ki $2t \leq 3$ ve $t = 1$'dir. Ayrıca $v_3(a) = 1$ ve $v_3(b) \geq 2$ olduğunu görürüz.
:::

::: solution exr:lrmg-lean-inertia
Eylemsizlik grubu bir homomorfizmanın çekirdeği olarak tanımlanır ve bir çekirdek normaldir.

```lean
theorem inertia_normal (K : Type*) {L : Type*} [Field K] [Field L] [Algebra K L]
    (A : ValuationSubring L) : (A.inertiaSubgroup K).Normal := by
  unfold ValuationSubring.inertiaSubgroup
  exact MonoidHom.normal_ker _
```

İkinci iddia için $g$ üzerindeki varsayımı $h^{-1}x$ elemanı için kullanıyoruz ve $h$'yi uyguluyoruz.

```lean
theorem ram_conj {G R : Type*} [Group G] [CommRing R] [MulSemiringAction G R] (I : Ideal R)
    (hI : ∀ g : G, ∀ x ∈ I, g • x ∈ I) (g h : G) (hg : ∀ x : R, g • x - x ∈ I) (x : R) :
    (h * g * h⁻¹) • x - x ∈ I := by
  have h1 := hI h _ (hg (h⁻¹ • x))
  rw [smul_sub, smul_inv_smul] at h1
  rwa [mul_smul, mul_smul]
```
:::
