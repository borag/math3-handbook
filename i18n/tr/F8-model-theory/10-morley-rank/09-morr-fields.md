---
title: "Rankı olan cisimler"
source: content/F8-model-theory/10-morley-rank/09-morr-fields.md
source_hash: "a10c51da"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

@ex:morr-stable-examples gereğince her cebirsel kapalı cisim ω-kararlıdır. Bu kısım bu özelliği taşıyan başka sonsuz cisim olmadığını ispatlar. İspat, gruplar hakkındaki sonuçları denklemler hakkında ifadelere dönüştürür, gerisini Galois teorisi yapar.

::: theorem thm:morr-macintyre (Macintyre)
$K$, ω-kararlı bir teorinin bir modelinde tanımlanabilir sonsuz bir cisim olsun. O zaman $K$ cebirsel kapalıdır. Özel olarak, halka dilindeki teorisi ω-kararlı olan sonsuz bir cisim cebirsel kapalıdır.
:::

Burada bir cismin *tanımlanabilir* olması, kümesinin ve iki işleminin tanımlanabilir olması demektir. Genel biçimin ek bir bedeli yoktur ve ispatın ona ihtiyacı vardır: $K$'nin sonlu bir $L$ genişlemesi yine aynı modelde tanımlanabilirdir. $L$'nin $K$ üzerinde bir $e_1, \dots, e_m$ tabanını seçin ve $L$'yi $K^m$ ile özdeşleştirin. Toplama $K^m$'ninkidir, çarpma ise katsayıları $e_i e_j$ çarpımlarından gelen polinomlarla verilir. Demek ki $K$ için ispatladığımız her ifade $K$'nin bütün sonlu genişlemeleri için geçerlidir.

::: proof
*Adım 1: toplamsal grup bağlantılıdır.* $I = (K, +)^\circ$ olsun. Sonsuz $K$ grubundaki indeksi sonludur, dolayısıyla $I \neq 0$ olur. $c \neq 0$ olan $c \in K$ için $x \mapsto cx$ dönüşümü $(K, +)$'nın tanımlanabilir bir otomorfizmasıdır, dolayısıyla $cI = I$ olur. Demek ki $I$, $K$ cisminin sıfırdan farklı bir idealidir ve $I = K$ olur.

*Adım 2: çarpımsal grup bağlantılıdır.* @prop:morr-connected-degree ve adım 1 gereğince $\operatorname{MD}(K) = 1$ olur. $K^\times = K \setminus \{0\}$ kümesinin rankı ve derecesi aynıdır. @thm:morr-chains teoreminin 1. maddesi gereğince, $K^\times$ içindeki indeksi sonlu bir $m$ sayısı olan tanımlanabilir bir $H$ alt grubu $1 = m \cdot \operatorname{MD}(H)$'yi sağlar, dolayısıyla $m = 1$ olur.

*Adım 3: bazı dönüşümler örtendir.* $n \geq 1$ için $x \mapsto x^n$ dönüşümü $K^\times$'ın bir endomorfizmasıdır. Derecesi $n$ olan bir polinomun en çok $n$ kökü olduğundan çekirdeği sonludur. @cor:morr-finite-kernel gereğince örtendir. $K$'nin karakteristiği $p > 0$ olsun. O zaman $x \mapsto x^p - x$, $(K, +)$'nın çekirdeği $\mathbb{F}_p$ olan bir endomorfizmasıdır, dolayısıyla o da örtendir. Özel olarak $K$'nin her elemanı bir $p$. kuvvettir ve $K$ mükemmeldir (@thm:sepn-perfect-fields).

*Adım 4: derecesi asal olan devirli bir genişleme.* $K$'nin cebirsel kapalı olmadığını varsayalım. O zaman $K$'nin sonlu bir has genişlemesi vardır. $K$ mükemmel olduğundan bu genişleme $K$'nin sonlu bir $L$ Galois genişlemesinin içindedir (@thm:sepn-normal-splitting, @thm:ftgt-galois-equiv). Grubunun, mertebesi asal olan bir $\sigma$ elemanı vardır (@thm:act-cauchy). $F$, $\sigma$'nın sabit cismi olsun. @thm:ftgt-fundamental gereğince $L/F$ genişlemesi Galois'dır ve grubu $\sigma$ tarafından üretilir, mertebesi asaldır. $F$ ve $L$, $K$'nin sonlu genişlemeleri, $L/F$ de derecesi asal olan bir Galois genişlemesi olmak üzere, bütün $(F, L)$ ikililerini ele alın. $q$ derecesi olabildiğince küçük olan birini seçin.

*Adım 5: $q$ karakteristik değildir.* $q$'nun karakteristik olduğunu varsayalım. @prop:kumm-artin-schreier gereğince $\beta^q - \beta \in F$ olmak üzere $L = F(\beta)$ olur. $F$ cismi için adım 3 gereğince $c^q - c = \beta^q - \beta$ olan bir $c \in F$ vardır. O zaman $(\beta - c)^q = \beta - c$ olur, dolayısıyla $\beta - c$, $x^q - x$'in $q$ kökünden biridir. Bu kökler $\mathbb{F}_q \subseteq F$'nin elemanlarıdır. Demek ki $\beta \in F$ olur; bu bir çelişkidir.

*Adım 6: $F$, $q$. dereceden birim kökleri içerir.* $\zeta \neq 1$, $F$'nin bir genişlemesinde $q$. dereceden bir birim kök olsun. Vardır, çünkü $q$ karakteristik değildir, dolayısıyla $x^q - 1$'in $q$ farklı kökü vardır. $F(\zeta)$ cismi $x^q - 1$'in parçalanma cismidir, dolayısıyla $F$ üzerinde Galois'dır ve derecesi en çok $q - 1$'dir. $\zeta \notin F$ ise, adım 4'teki gibi, derecesi $[F(\zeta) : F]$'yi bölen bir asal olan bir $(F', F(\zeta))$ ikilisi vardır. Bu asal $q$'dan küçüktür; bu, $q$'nun seçimine aykırıdır.

*Adım 7: çelişki.* $\sigma$, $L/F$'nin grubunu üretsin. $\zeta \in F$ olduğundan normu $\zeta^q = 1$'dir. @thm:kumm-hilbert90 gereğince $\zeta = \gamma / \sigma(\gamma)$ olan bir $\gamma \in L^\times$ vardır. O zaman $\sigma(\gamma) = \zeta^{-1} \gamma \neq \gamma$, dolayısıyla $\gamma \notin F$ olur. Ama $\sigma(\gamma^q) = \gamma^q$'dur, dolayısıyla $\gamma^q \in F$ olur. $F$ için adım 3 gereğince $c^q = \gamma^q$ olan bir $c \in F$ vardır. Demek ki bir $i$ için $\gamma = \zeta^i c$'dir ve $\gamma \in F$ olur; bu bir çelişkidir.
:::

@fig:morr-fields adımların sırasını gösterir.

::: figure fig:morr-fields {fig=f8-morr-fields width=0.95}
İspatın adımları. Rank yalnızca ilk iki satırda, bağlantılı bileşen ve derece aracılığıyla girer. Çizelge, $K$ hakkındaki her ifadenin sonlu genişlemeleri için de kullanıldığını göstermez.
:::

::: example ex:morr-fields-not-stable (ω-kararlı olmayan üç cisim)
Teorem $\mathbb{Q}$, $\mathbb{R}$ ve $\mathbb{F}_p(t)$ cisimlerinin ω-kararlı olmadığını söyler, çünkü hiçbiri cebirsel kapalı değildir. Her durumda adım 3'ün dönüşümlerinden biri örten değildir ve bunu doğrudan görebiliriz. $\mathbb{R}$ içinde sıfırdan farklı kareler, $\mathbb{R}^\times$'ın indeksi $2$ olan tanımlanabilir bir alt grubunu oluşturur, dolayısıyla $\mathbb{R}^\times$ bağlantılı değildir. $\mathbb{Q}^\times$ içinde karelerin indeksi sonsuzdur ve $\mathbb{F}_p(t)$ içinde $t$ elemanı bir $p$. kuvvet değildir.
:::

Macintyre teoremi 1971'de ispatladı [@macintyre1971].

## Basit gruplar

Cebirsel kapalı bir $K$ cismi, rankı sonlu olan birçok grup verir: $\operatorname{GL}_n(K)$ gibi, polinom denklemlerinin tanımladığı matris grupları. Bunlar *doğrusal cebirsel gruplar*dır ve rankları boyutlarıdır. *Cherlin-Zilber sanısı*, rankı sonlu olan gruplar arasındaki basit grupların hepsinin buradan geldiğini söyler.

> Morley rankı sonlu olan her sonsuz basit grup, cebirsel kapalı bir cisim üzerinde bir cebirsel gruptur.

Sanı açıktır. Sonsuz bir elemanter değişmeli $2$-grup içeren gruplar için, Altınel, Borovik ve Cherlin'in bir kitabında ispatlanmıştır [@altinelborovikcherlin2008]. Frécon bir karşı örneğin rankının $3$ olamayacağını ispatladı [@frecon2018]. Rankı $1$ olan bir grup da aday değildir: @exr:morr-reineke alıştırmasının gösterdiği gibi, bağlantılı olanı değişmelidir.

::: check chk:morr-fields

1. $K$, karakteristiği $3$ olan sonsuz bir ω-kararlı cisim olsun. Her $a \in K$ için $x^3 - x = a$'nın $K$ içinde üç çözümü olduğunu doğrudan adım 3'ten gösterin.
2. İspatın hangi adımı $\mathbb{R}$ cismi için, hangisi $\overline{\mathbb{F}_p}(t)$ için başarısız olur?
3. Adım 6'nın neden yalnızca $F = K$ olan ikililer üzerinde değil, bütün ikililer üzerinde en küçük $q$ derecesine ihtiyacı vardır?
:::
