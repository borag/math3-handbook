---
title: "Dallanma grupları"
source: content/T5-local-fields/07-ramification-groups/03-lrmg-lower.md
source_hash: "9352dd89"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu bölümün geri kalanında $L/K$, ayrık değerlemeli tam cisimlerin sonlu bir Galois genişlemesidir, $G$ onun grubudur ve $\ell/k$ kalan sınıfı cismi genişlemesi ayrılabilirdir. $e = e(L/K)$ ve $f = f(L/K)$ yazıyoruz. $v_K$ ve $v_L$ değerlemeleri normalleştirilmiştir, dolayısıyla her birinin değer grubu $\mathbb{Z}$'dir; $\Pi$, $L$'nin bir yerel üretecidir. @cor:lext-conjugates gereğince her $\sigma \in G$ için $v_L(\sigma(y)) = v_L(y)$'dir.

::: definition def:lrmg-group (Dallanma grupları)
$\sigma \in G$ için
$$ i_G(\sigma) = \min_{y \in \mathcal{O}_L} v_L(\sigma(y) - y) , $$ {#eq:lrmg-i}
olsun; burada $i_G(1) = \infty$'dur. Bir $u \geq -1$ gerçek sayısı için $u$ numaralı **dallanma grubu** (ramification group) şudur:
$$ G_u = \{\sigma \in G : i_G(\sigma) \geq u + 1\} . $$ {#eq:lrmg-group}
:::

::: lean def:lrmg-group
:::

$i \geq -1$ bir tam sayı ise $G_i$, bütün $y \in \mathcal{O}_L$ için $\sigma(y) \equiv y \pmod{\Pi^{i + 1}}$ olan $\sigma$'lardan oluşur. Bunlar, $\mathcal{O}_L/\Pi^{i + 1}\mathcal{O}_L$ üzerinde birim dönüşüm olarak etki eden otomorfizmalardır. $i_G(\sigma)$ sayıları tam sayıdır, dolayısıyla $i - 1 < u \leq i$ için $G_u = G_i$'dir. Gerçek $u$ sayıları yeni gruplar vermez, ama @sec:lrmg-herbrand kısmından başlayarak yararlıdırlar.

::: proposition prop:lrmg-lower (İlk özellikler) {lean="none: this library has only the chain of the ramification groups"}
1. $\mathcal{O}_L = \mathcal{O}_K[x]$ ise her $\sigma \in G$ için $i_G(\sigma) = v_L(\sigma(x) - x)$'tir.
2. $\sigma, \tau \in G$ için $i_G(\sigma\tau) \geq \min(i_G(\sigma), i_G(\tau))$ ve $i_G(\tau\sigma\tau^{-1}) = i_G(\sigma)$ olur.
3. $G_i$'ler, $G = G_{-1} \supseteq G_0 \supseteq G_1 \supseteq \cdots$ olmak üzere $G$'nin normal alt gruplarıdır ve yeterince büyük bütün $i$'ler için $G_i = 1$'dir.
4. $G_0$ grubu, $G$'nin $\ell$ üzerindeki etkisinin çekirdeğidir. $\ell/k$ genişlemesi Galois'dır ve $G/G_0 \cong \operatorname{Gal}(\ell/k)$'dir; $K$'nin $L$ içindeki en büyük dallanmamış genişlemesi $L_0$ ile $G_0 = \operatorname{Gal}(L/L_0)$'dır. Demek ki $\lvert G_0 \rvert = e$'dir.
5. $H$, $G$'nin sabit cismi $M$ olan bir alt grubu olsun. O zaman $H = \operatorname{Gal}(L/M)$'nin dallanma grupları $H_i = H \cap G_i$'dir.
6. $\sigma \in G_0$ ve $i \geq 0$ olsun. O zaman $\sigma \in G_i$ ancak ve ancak $\frac{\sigma(\Pi)}\Pi \in U_L^{(i)}$ ise geçerlidir.
:::

::: proof
*Madde 1*, @lem:lrmg-one-element lemmasıdır.

*Madde 2.* $\sigma\tau(y) - y = (\sigma(\tau(y)) - \tau(y)) + (\tau(y) - y)$ ve $\tau(y) \in \mathcal{O}_L$'dir. Bu, birinci iddiayı verir. İkincisi için $y = \tau(z)$ yazın. O zaman $\tau\sigma\tau^{-1}(y) - y = \tau(\sigma(z) - z)$'dir ve $\tau$ değerlemeyi korur. $y$, $\mathcal{O}_L$'yi dolaşırken $z$ de dolaşır.

*Madde 3.* 2. madde gereğince her $G_i$, çarpım altında ve eşleme altında kapalıdır. Sonludur, dolayısıyla bir normal alt gruptur. Yalnızca sonlu sayıda $\sigma \neq 1$ vardır ve her birinin $i_G(\sigma)$ sayısı sonludur.

*Madde 4.* $\sigma \in G_0$, bütün $y$'ler için $\sigma(y) \equiv y \pmod \Pi$ demektir. Demek ki $G_0$, $\ell$ üzerindeki etkinin çekirdeğidir. Şimdi $L_0$, @cor:lunr-inertia-field sonucundaki cisim olsun. Bu, $K$'nin $L$ içindeki en büyük dallanmamış genişlemesidir, dolayısıyla her $\sigma \in G$ onu kendisine gönderir. O hâlde $L_0/K$ Galois'dır. Kalan sınıfı cismi $\ell$'dir. @cor:lunr-galois gereğince $\ell/k$ Galois'dır ve $\operatorname{Gal}(L_0/K) \to \operatorname{Gal}(\ell/k)$ bir izomorfizmadır. Demek ki $\sigma$, ancak ve ancak $L_0$ üzerinde birim dönüşüm ise $\ell$ üzerinde birim dönüşümdür. $\operatorname{Gal}(L/L_0)$'ın mertebesi $[L : L_0] = e$'dir.

*Madde 5.* $i_H(\sigma)$ sayısı aynı $L$ cismiyle ve aynı $\mathcal{O}_L$ halkasıyla tanımlanır. Demek ki $\sigma \in H$ için $i_H(\sigma) = i_G(\sigma)$'dır. $L/M$'nin kalan sınıfı cismi genişlemesi ayrılabilirdir, çünkü $\ell$, $k$ üzerinde ayrılabilirdir.

*Madde 6.* 5. madde gereğince $K$'nin yerine $L_0$'ı koyabiliriz. O zaman @thm:lunr-eisenstein gereğince $\mathcal{O}_L = \mathcal{O}_{L_0}[\Pi]$'dir ve 1. madde şunu verir:
$$ i_G(\sigma) = v_L(\sigma(\Pi) - \Pi) = 1 + v_L\Bigl( \frac{\sigma(\Pi)}\Pi - 1 \Bigr) . $$ {#eq:lrmg-i-uniformizer}
Demek ki $i_G(\sigma) \geq i + 1$, $\frac{\sigma(\Pi)}\Pi - 1$'in değerlemesinin en az $i$ olduğu anlamına gelir.
:::

$G_0$ grubu, $L/K$'nin *eylemsizlik grubu*dur. Sayı cisimleri için T2, bir $\mathfrak{P}$ asalının [[inertia-group-prime|eylemsizlik grubunu]] tanımladı; @thm:lext-decomposition gereğince $\mathfrak{P}$'deki tamlama için iki grup eşittir, çünkü tamlamanın kalan sınıfı cisimleri aynıdır. Sıradaki grubun da bir adı vardır.

::: definition def:lrmg-wild (Vahşi eylemsizlik grubu ve sıçramalar)
$G_1$ grubuna $L/K$'nin **vahşi eylemsizlik grubu** (wild inertia group) denir. Bir $t \geq -1$ gerçek sayısı, bütün $\varepsilon > 0$ için $G_t \neq G_{t + \varepsilon}$ ise $L/K$'nin alt numaralamadaki bir **dallanma sıçraması**dır (ramification break).
:::

::: lean def:lrmg-wild
:::

Demek ki alt numaralamadaki sıçramalar, $\sigma \neq 1$ olmak üzere $i_G(\sigma) - 1$ tam sayılarıdır. Bir sıçrama, zincirin bir grubunun elemanlarını hâlâ koruduğu son yerdir. İngilizcede *jump* sözcüğü de kullanılır.

Bölümün başındaki @fig:lrmg-chain zincirin bir haritasıdır. Sıradaki kısım, onun bölüm grupları hakkında söylediğini ispatlar. Önce örneklere bakıyoruz.

::: example ex:lrmg-zeta-eight (Sekizinci birim kökler)
$L = \mathbb{Q}_2(\zeta_8)$ olsun. Açılışta $i_G(\sigma_3) = i_G(\sigma_7) = 2$ ve $i_G(\sigma_5) = 4$ bulduk. Demek ki
$$ G = G_0 = G_1 , \qquad G_2 = G_3 = \{1, \sigma_5\} , \qquad G_4 = 1 . $$
Sıçramalar $1$ ve $3$'tür. $\sigma_5$'in sabit cismi $\mathbb{Q}_2(\zeta^2) = \mathbb{Q}_2(i)$'dir. 5. madde gereğince $L/\mathbb{Q}_2(i)$ genişlemesinin biricik sıçraması $3$'tür.
:::

::: example ex:lrmg-zeta-nine (Dokuzuncu birim kökler)
$\zeta$'nın mertebesi $9$ olmak üzere $L = \mathbb{Q}_3(\zeta)$ ve $\Pi = \zeta - 1$ olsun. Grup, $6$ elemanlı $(\mathbb{Z}/9)^\times$'dir. $\sigma_a(\Pi) - \Pi = \zeta(\zeta^{a - 1} - 1)$'dir. $a = 4$ ve $a = 7$ için $\zeta^{a - 1}$ sayısının mertebesi $3$'tür. O zaman @thm:lunr-cyclotomic gereğince $\zeta^{a - 1} - 1$, $\mathbb{Q}_3(\zeta_3)$'ün bir yerel üretecidir ve $e(L/\mathbb{Q}_3(\zeta_3)) = 3$'tür. Demek ki $i_G(\sigma_4) = i_G(\sigma_7) = 3$'tür. $a = 2, 5, 8$ için $a - 1$ üssü $3$ ile aralarında asaldır, dolayısıyla $i_G(\sigma_a) = 1$'dir. $G_0, G_1, G_2, G_3$'ün mertebeleri $6, 3, 3, 1$'dir ve sıçramalar $0$ ve $2$'dir.
:::

::: example ex:lrmg-quadratic-two ($\mathbb{Q}_2$'nin kuadratik genişlemeleri)
Yedi $\mathbb{Q}_2(\sqrt d)$ genişlemesinin her birinin tek bir sıçraması vardır. Aşikâr olmayan otomorfizma $\sqrt d$'yi $-\sqrt d$'ye gönderir.

- $d = 5$ için genişleme dallanmamıştır. Demek ki $G_0 = 1$'dir ve sıçrama $-1$'dir.
- $d = 3$ ve $d = 7$ için $\Pi = \sqrt d - 1$ sayısının normu $1 - d$, yani $-2$ ya da $-6$'dır. Demek ki $\Pi$ bir yerel üreteçtir. O zaman $\sigma(\Pi) - \Pi = -2\sqrt d$'nin değerlemesi $v_L(2) = 2$'dir ve sıçrama $1$'dir.
- $d = 2, 6, 10, 14$ için $\Pi = \sqrt d$ sayısı bir yerel üreteçtir. O zaman $\sigma(\Pi) - \Pi = -2\sqrt d$'nin değerlemesi $3$'tür ve sıçrama $2$'dir.

Demek ki sıçrama, $e$ ve $f$'den fazlasını görür. Onu @fig:lunr-opening içindeki $d(L)$ sayısıyla karşılaştırın. Bu sayı $0$, $2$ ve $3$'tür, yani sıçramanın bir fazlasıdır. Bölüm 8 bunu açıklar.
:::

::: example ex:lrmg-s3 (Grubu $S_3$ olan iki cisim)
$\alpha = \sqrt[3]3$ olsun, $\zeta$, mertebesi $3$ olan bir birim kök ve $M = \mathbb{Q}_3(\alpha, \zeta)$ olsun. $v(3) = 1$ olan $v$ değerlemesiyle $v(\alpha) = \frac13$ ve $v(\zeta - 1) = \frac12$'dir. Demek ki $\Pi = \frac{\zeta - 1}\alpha$'nın değerlemesi $\frac16$'dır. $M$'nin derecesi $6$'dır. Demek ki $M$ tam dallanır, $\Pi$ bir yerel üreteçtir ve $v_M = 6v$'dir. Grup $S_3$'tür. $\sigma(\alpha) = \zeta\alpha$ ve $\sigma(\zeta) = \zeta$ olsun. O zaman
$$ \frac{\sigma(\Pi)}\Pi - 1 = \zeta^{-1} - 1 , \qquad v_M(\zeta^{-1} - 1) = 3 . $$
Demek ki $\sigma \in G_3$ ve $\sigma \notin G_4$'tür. $\tau(\alpha) = \alpha$ ve $\tau(\zeta) = \zeta^{-1}$ olan $\tau$ için $\frac{\tau(\Pi)}\Pi = \frac{\zeta^{-1} - 1}{\zeta - 1} = -\zeta^{-1}$'dir ve bu, $-1$ sınıfındadır. Demek ki $\tau \notin G_1$'dir ve $G_1$ normal alt grubu $S_3$ değildir. O hâlde
$$ G_0 = S_3 , \qquad G_1 = G_2 = G_3 = A_3 , \qquad G_4 = 1 . $$

Şimdi $3$'ün yerine $2$ koyun: $\alpha = \sqrt[3]2$ olsun. @ex:lunr-splitting gereğince $\beta = \alpha - 2$'nin değerlemesi $\frac13$'tür ve $\Pi = \frac{\zeta - 1}\beta$ bir yerel üreteçtir. Aynı $\sigma$ ile şunu elde ederiz:
$$ \frac{\sigma(\Pi)}\Pi - 1 = \frac\beta{\sigma(\beta)} - 1 = \frac{\alpha(1 - \zeta)}{\sigma(\beta)} . $$
Bunun değerlemesi $v_M = 6(\frac12 - \frac13) = 1$'dir, çünkü $\alpha$ şimdi bir birimdir. $\tau$ için yine $\frac{\tau(\Pi)}\Pi = -\zeta^{-1}$'dir, dolayısıyla $\tau \notin G_1$'dir. Demek ki $G_1 = A_3$ ve $G_2 = 1$'dir. İki cismin derecesi aynı, $e$ ve $f$'si aynı ve grubu aynıdır. Sıçramalar $0, 3$ ve $0, 1$'dir.
:::

@fig:lrmg-orders üç örneğin zincirlerini karşılaştırır.

::: figure fig:lrmg-orders {fig=t5-lrmg-orders width=0.95}
Üç cisim için $u$'nun bir fonksiyonu olarak $G_u$'nun mertebesi: $\mathbb{Q}_2(\zeta_8)$, $\mathbb{Q}_3(\zeta_9)$ ve $x^3 - 3$'ün $\mathbb{Q}_3$ üzerindeki parçalanma cismi. Her fonksiyon sıçramalar arasında sabittir ve bir sıçramada hâlâ büyük olan değeri alır.
:::

::: check chk:lrmg-lower
1. $\mathbb{Q}_2(\sqrt5, \sqrt3)$ için $G_i$ zincirini bulun. $\sqrt3 - 1$'in bu cismin bir yerel üreteci olduğunu kullanın.
2. $L/K$, derecesi $2$ olan tam dallanan bir genişleme, $\Pi$ bir yerel üreteç ve $\Pi + \sigma(\Pi) = a$ olsun. Sıçramanın $v_L(a - 2\Pi) - 1$ olduğunu gösterin.
3. @prop:lrmg-lower önermesinin 6. maddesi neden $\sigma \in G_0$'ı gerektirir? $\sigma(\Pi) = \Pi$ olan bir $\sigma \notin G_0$ verin.
:::
