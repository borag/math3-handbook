---
title: "Derecesi p olan genişlemeler"
source: content/T5-local-fields/10-positive-characteristic/03-lpos-artin-schreier.md
source_hash: "721f24c4"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu kısımda $q = p^f$ ile $K = \mathbb{F}_q((t))$'dir. $p$ ile aralarında asal $n$ için $\bar K$'de derecesi $n$ olan sonlu sayıda genişleme vardır (@thm:lunr-finitely-many). Şimdi derece olarak, teoremin hiçbir şey söylemediği $p$'yi alıyoruz.

## Ayrılamaz genişleme

::: proposition prop:lpos-inseparable (Tek bir ayrılamaz genişleme) {lean="none: the proof is long and is left to a later pass"}
$K$ cisminin $\bar K$'de derecesi $p$ olan tam olarak bir ayrılamaz genişlemesi vardır. Bu, $K(\sqrt[p]t) = \mathbb{F}_q((\sqrt[p]t))$'dir ve $K$'nin bütün elemanlarının $p$-inci köklerinden oluşur.
:::

::: proof
$L/K$ ayrılamaz ve derecesi $p$ olsun. $L$'nin ayrılabilir elemanları, derecesi $p$'yi bölen bir $L_s$ cismi oluşturur. Bu cisim $L$ değildir, dolayısıyla $L_s = K$'dir. $y \in L$ için bir $y^{p^m}$ kuvveti $K$ üzerinde ayrılabilirdir, dolayısıyla $K$'dedir. $m$, böyle sayıların en küçüğüyse $x^{p^m} - y^{p^m}$, $K$ üzerinde indirgenemezdir ve $p^m \leq p$'dir. Demek ki bütün $y \in L$ için $y^p \in K$'dir. Buradan $L \subseteq K^{1/p}$ çıkar; burada $K^{1/p}$, $K$'nin elemanlarının bütün $p$-inci köklerinin cismidir.

$\mathbb{F}_q$'nun her elemanı bir $p$-inci kuvvettir. Demek ki $(\sum a_it^i)^{1/p} = \sum a_i^{1/p}(\sqrt[p]t)^i$ ve $K^{1/p} = \mathbb{F}_q((\sqrt[p]t))$'dir. Bu cismin $K$ üzerindeki derecesi $p$'dir, çünkü $x^p - t$ bir Eisenstein polinomudur. Demek ki $L = K^{1/p}$'dir.
:::

Mükemmel bir cismin ayrılamaz genişlemesi yoktur ve $K$, mükemmel olmayan bir cismin gelebileceği kadar buna yaklaşır. Yeni cisim yine $\mathbb{F}_q$ üzerinde bir Laurent serileri cismidir.

## Devirli genişlemeler

$y \in \bar K$ için $\wp(y) = y^p - y$ yazıyoruz. $p$ karakteristiğinde bu, çekirdeği $\mathbb{F}_p$ olan, toplamsal grupların bir homomorfizmasıdır. @prop:kumm-artin-schreier gereğince $K$'nin derecesi $p$ olan devirli genişlemeleri, $\wp(y) = a$ ile $K(y)$ cisimleridir; burada $a \in K$, $\wp(K)$'de değildir. $b \in K$ ile $y + b$ elemanı aynı cismi üretir ve $a + \wp(b)$'ye aittir. Demek ki $K/\wp(K)$'nin her sınıfında basit bir temsilci arıyoruz.

$\operatorname{Tr}_{\mathbb{F}_q/\mathbb{F}_p}(c_0) = 1$ olan bir $c_0 \in \mathbb{F}_q$ elemanını sabit tutuyoruz. $q = p$ için $c_0 = 1$ alıyoruz. $K$'nin bir elemanına şu biçimdeyse *indirgenmiş* denir:
$$ a = jc_0 + \sum_{m > 0,\ p \nmid m} a_mt^{-m} , \qquad 0 \leq j < p , \quad a_m \in \mathbb{F}_q , $$ {#eq:lpos-reduced}
burada sonlu sayıda $a_m \neq 0$ vardır.

::: theorem thm:lpos-artin-schreier (Derecesi $p$ olan devirli genişlemeler) {lean="none: Mathlib has no Artin-Schreier theory for Laurent series fields"}
$K = \mathbb{F}_q((t))$ olsun.

1. $K/\wp(K)$'nin her sınıfı tam olarak bir indirgenmiş eleman içerir.
2. İndirgenmiş $a, b \neq 0$ elemanları için $y^p - y = a$ ve $y^p - y = b$ denklemleri ancak ve ancak bir $i \in \mathbb{F}_p^\times$ için $b = ia$ ise aynı cismi verir.
3. $a \neq 0$ indirgenmiş ve $y^p - y = a$ ile $L = K(y)$ olsun. $a = jc_0$ ise $L/K$ dallanmamıştır. $a$'nın mertebesi $m > 0$ olan bir kutbu varsa $L/K$ tam dallanır, biricik sıçraması $m$'dir ve şu geçerlidir:
$$ d(L/K) = (p - 1)(m + 1) . $$ {#eq:lpos-different}
:::

::: proof
*Madde 1, varlık.* $a = \sum_{i \geq -N} a_it^i$'nin terimlerini soldan sağa doğru kaldırıyoruz.

- $m > 0$ ve $a_{-pm} \neq 0$ olsun. $c^p = a_{-pm}$ olan bir $c \in \mathbb{F}_q$ seçiyoruz. O zaman $a - \wp(ct^{-m})$'de $a_{-pm}t^{-pm}$'nin yerinde $ct^{-m}$ terimi vardır. Öteki terimler değişmez. Sonlu sayıda adımdan sonra hiçbir kutup teriminin mertebesi $p$'ye bölünmez.
- $b = \sum_{i > 0} a_it^i$ kısmı $\wp(K)$'dedir. Çünkü $z = -\sum_{n \geq 0} b^{p^n}$, $v_K(b^{p^n}) \geq p^n$ olduğundan yakınsar ve $\wp(z) = -\sum_{n \geq 1} b^{p^n} + \sum_{n \geq 0} b^{p^n} = b$'dir.
- $j$, $a_0$'ın izi olsun. O zaman $a_0 - jc_0$'ın izi $0$'dır. Hilbert 90 teoreminin toplamsal biçimi (@thm:kumm-hilbert90) gereğince bu, bir $z \in \mathbb{F}_q$ için $z - z^p$'dir ve böylece $\wp(-z)$'dir.

*Madde 1, biriciklik.* İki indirgenmiş elemanın farkı, $p \nmid m$ ile $b = jc_0 + \sum b_mt^{-m}$ biçimindedir; burada $j$ bir tam sayıdır. $y \in K$ ile $b = \wp(y)$ olduğunu varsayın. $v_K(y) < 0$ ise $v_K(b) = p\,v_K(y)$ negatiftir ve $p$'ye bölünür. Ama $b$'nin böyle bir mertebeden kutbu yoktur. Demek ki $v_K(y) \geq 0$ ve $b = jc_0$'dır. $\bar y$, $y$'nin $\mathbb{F}_q$'daki sınıfı olsun. O zaman $jc_0 = \bar y^p - \bar y$'nin izi $0$'dır. Demek ki $p \mid j$ ve $b = 0$'dır.

*Madde 2.* 1. madde gereğince indirgenmiş bir $a \neq 0$ elemanı $\wp(K)$'de değildir, dolayısıyla @prop:kumm-artin-schreier gereğince $K(y)$ devirlidir ve derecesi $p$'dir. $b = ia$ ise $iy$, $x^p - x - b$'nin bir köküdür. Şimdi $\wp(y) = a$ ve $\wp(z) = b$ ile $L = K(y) = K(z)$ olsun. $\sigma$, $\sigma(y) = y + 1$ olan otomorfizma olsun. O zaman $i \in \mathbb{F}_p$ ile $\sigma(z) = z + i$'dir ve $z \notin K$ olduğundan $i \neq 0$'dır. Demek ki $z - iy$, $\sigma$ altında sabittir ve $K$'dedir, ayrıca $b - ia = \wp(z - iy)$'dir. $ia$ elemanı, kutup terimleri $ia_mt^{-m}$ ve sabiti $(ij \bmod p)c_0$ olan indirgenmiş bir elemana denktir. $p$ karakteristiğinde bu, $ia$'nın kendisidir. Biriciklik gereğince $b = ia$'dır.

*Madde 3.* $a = jc_0$ olsun. İzi $0$ değildir, dolayısıyla $x^p - x - a$'nın $\mathbb{F}_q$'da kökü yoktur. @prop:kumm-artin-schreier gereğince $\mathbb{F}_q$ üzerinde indirgenemezdir. $y$'nin sınıfı onun bir köküdür ve böylece, kalan sınıfı cismi genişlemesi ayrılabilir olmak üzere, kalan sınıfı derecesi $p$'dir.

$a$'nın mertebesi $m > 0$ olan bir kutbu ve $e = e(L/K)$ olsun. O zaman $v_L(y) < 0$ ve $p\,v_L(y) = v_L(a) = -em$'dir. $p \nmid m$ olduğundan $p \mid e$ elde ederiz. Demek ki $e = p$ ve $v_L(y) = -m$'dir. $-mr + ps = 1$ olan $r$ ve $s$ tam sayıları vardır ve $\Pi = y^rt^s$ bir yerel üreteçtir. $i \in \mathbb{F}_p^\times$ ile $\sigma(y) = y + i$ olsun. O zaman şu geçerlidir:
$$ \frac{\sigma(\Pi)}\Pi = \Bigl( 1 + \frac iy \Bigr)^r = 1 + \frac{ri}y + \cdots , $$ {#eq:lpos-break}
ve sonraki terimler $y^{-2}$'ye bölünür. Ayrıca $p \nmid r$'dir, çünkü $-mr \equiv 1 \pmod p$'dir. Demek ki $\frac{\sigma(\Pi)}\Pi$, $U_L^{(m)}$'dedir, $U_L^{(m + 1)}$'de değildir. @prop:lrmg-lower önermesinin 6. maddesi gereğince her $\sigma \neq 1$, $G_m$'dedir, $G_{m + 1}$'de değildir. Demek ki $m$ biricik sıçramadır. Hilbert formülünde (@thm:ldif-hilbert) $m + 1$ tane $p - 1$ terimi vardır ve bu, @eq:lpos-different eşitliğidir.
:::

::: example ex:lpos-three-right-sides (Üç sağ taraf)
$K = \mathbb{F}_2((t))$ olsun. $t^{-1}$ ve $t^{-3}$ elemanları indirgenmiştir. Demek ki $y^2 + y = t^{-1}$'in sıçraması $1$ ve üssü $2$'dir, $y^2 + y = t^{-3}$'ün sıçraması $3$ ve üssü $4$'tür. $t^{-2}$ elemanı indirgenmiş değildir. $\wp(t^{-1}) = t^{-2} + t^{-1}$'dir, dolayısıyla $t^{-2}$, $t^{-1}$'e denktir. $y^2 + y = t^{-2}$ denklemi, $y$'nin yerinde $y + t^{-1}$ olmak üzere, yine birinci cismi verir. Daha uzun bir indirgeme @fig:lpos-reduction içindedir.
:::

::: figure fig:lpos-reduction {fig=t5-lpos-reduction width=0.95}
$a = t^{-6} + t^{-4} + t^{-1} + 1$'in $\mathbb{F}_2$ üzerinde indirgenmesi. Her adımda mertebesi çift sayı olan bir kutup terimi, mertebesinin yarısına taşınır. İki eşit terim birbirini götürür. Sonuç $t^{-3} + 1$'dir. Demek ki, $a$'nın mertebesi $6$ olan bir kutbu olmasına karşın, sıçrama $3$'tür.
:::

::: pitfall pit:lpos-break (Kutbun mertebesi sıçrama değildir)
$a$'nın kutbunun mertebesi yalnızca $p$ ile aralarında asalsa sıçramadır. $a = t^{-p^2}$ için indirgenmiş eleman $t^{-1}$ ve sıçrama $1$'dir. Mükemmel olmayan bir kalan sınıfı cismi üzerinde $a_{-pm}$ katsayısının $p$-inci kökü olmayabilir. O zaman indirgeme daha erken durur ve teorem yanlıştır.
:::

::: corollary cor:lpos-infinitely-many (Sonsuz sayıda genişleme) {lean="none: the proof needs the classification of Artin-Schreier extensions, which this library has not stated yet"}
$K$ cisminin $\bar K$'de, derecesi $p$ olan sonsuz sayıda devirli genişlemesi vardır. $p \nmid m$ olan her $m \geq 1$ için, sıçraması $m$ olan bir tane vardır.
:::

::: proof
$t^{-m}$ elemanı indirgenmiştir ve farklı $m$'ler farklı sıçramalar verir.
:::

$\mathbb{Q}_p$'nin sonlu bir $K$ genişlemesi üzerinde bu olamaz. $L/K$ tam dallanan, derecesi $p$ ve sıçraması $m$ olan devirli bir genişleme olsun. Hilbert formülü ve @thm:ldif-exponent teoreminin sınırı gereğince şu geçerlidir:
$$ (p - 1)(m + 1) = d(L/K) \leq p - 1 + v_L(p) = p - 1 + pe_K , \qquad \text{dolayısıyla} \qquad m \leq \frac{p\,e_K}{p - 1} . $$ {#eq:lpos-break-bound}
$K = \mathbb{Q}_p$ ve tek sayı olan $p$ için geriye yalnızca $m = 1$ kalır; $K = \mathbb{Q}_2$ için ise sıçramalar $1$ ve $2$'dir. $e_K$ büyürse sınır sonsuza gider. $p$ karakteristiğinde $e_K = v_K(p) = \infty$'dur ve sınır yoktur. @fig:lpos-breaks içinde iki durum yan yanadır.

::: figure fig:lpos-breaks {fig=t5-lpos-breaks width=0.95}
$p = 2$, $3$ ve $5$ için, derecesi $p$ olan tam dallanan devirli genişlemelerin sıçramaları. Dolu kareler $\mathbb{Q}_p$ üzerindeki sıçramalar, içi boş çemberler $\mathbb{F}_p((t))$ üzerindeki sıçramalardır. Çemberler sonsuza dek sürer ve $p$'nin katlarını atlar. $\mathbb{Q}_2$ için $2$ sıçraması $p$'nin bir katıdır.
:::

Aynı denklemler $F = \mathbb{F}_q(t)$ global cismi üzerinde de yeni bir biçimde davranır. $F$'nin $y^p - y = t$ ile genişlemesi her $P$'de dallanmamıştır, çünkü $P$ modülünde $x^p - x - t$ polinomunun türevi $-1$'dir ve çift katlı kökü yoktur. $\infty$'da $t = (1/t)^{-1}$ elemanı indirgenmiştir ve sıçrama $1$'dir. Demek ki dallanan bir genişleme için tek bir yer yeterlidir ve $y^p - y = t^m$ ve $p \nmid m$ ile, yalnızca $\infty$'da dallanan, derecesi $p$ olan sonsuz sayıda genişleme vardır. Sayı cisimleri için @thm:ldif-finite bunu dışlar.

::: check chk:lpos-artin-schreier
1. $\mathbb{F}_3((t))$ üzerindeki $t^{-9} + t^{-3} + 2$'yi indirgenmiş biçimine getirin. Sıçrama ve diferentin üssü nedir?
2. $\mathbb{F}_3((t))$'nin derecesi $3$ olan kaç devirli genişlemesinin $m \leq 2$ olan bir sıçraması vardır? Dallanmamış olanı da sayın.
3. $\mathbb{F}_p((t))$'nin $y^p - y = t^{-1} + t$ ile genişlemesi, $y^p - y = t^{-1}$ ile genişlemesine eşit midir?
:::
