---
title: "Ağırlıklar ve kafesler"
source: content/G12-lie-groups/09-weyl-formulas/03-wint-weights.md
source_hash: "71698d67"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir $T$ simidinin indirgenemez temsilleri, $\lambda \in X^*(T)$ olan $e^\lambda$'lardır. Şimdi $G$'nin bir temsilini $T$'ye kısıtlar ve ortaya çıkan ağırlıklara bakarız.

## Simidin iki kafesi

::: definition def:wint-cocharacter-lattice (Eş karakter kafesi)
$T$'nin **eş karakter kafesi** (cocharacter lattice) $X_*(T) = \{H \in i\mathfrak{t} : \exp(2\pi iH) = e\}$'dir.
:::

::: lean def:wint-cocharacter-lattice
:::

::: definition def:wint-integral-weights (Tam ağırlıklar)
$T$ için bir **analitik olarak tam ağırlık** (analytically integral weight), şu kümenin bir elemanıdır:
$$ X^*(T) = \{\lambda \in i\mathfrak{t}^* : \lambda(H) \in \mathbb{Z} \text{ şunların her biri için: } H \in X_*(T)\} . $$ {#eq:wint-integral}
Her $\alpha \in \Phi^+$ için $\lambda(\alpha^\vee) \ge 0$ ise ağırlık baskındır.
:::

::: lean def:wint-integral-weights
:::

Bunlar @eq:mtor-lattices içindeki kafeslerdir ve ikisinin de rankı $\dim T$'dir. A9'da bir ağırlık, eş kökler üzerindeki değerleri tam sayı ise tamdır. Şöyle yazarız:
$$ P = \{\lambda \in i\mathfrak{t}^* : \lambda(\alpha^\vee) \in \mathbb{Z} \text{ şunların her biri için: } \alpha \in \Phi\} . $$ {#eq:wint-algebraic}
$G$ yarı basit ise bu, A9'un [[weight-lattice|ağırlık kafesidir]]. Yalnızca Lie cebirine bağlıdır. $X^*(T)$ kafesi ise gruba bağlıdır.

::: proposition prop:wint-lattices (Üç kafes) {lean="none: the statement uses the roots of a compact Lie group, which this library has not defined yet"}
$G$ yarı basit olsun. O zaman $\mathbb{Z}\Phi \subseteq X^*(T) \subseteq P$'dir, üçü de $i\mathfrak{t}^*$'da rankı $\dim T$ olan kafeslerdir ve her birinin bir sonrakindeki indeksi sonludur.
:::

::: proof
Kökler $\operatorname{Ad}$ temsilinin ağırlıklarıdır, dolayısıyla $\Phi \subset X^*(T)$'dir. Eş kökler @thm:mtor-su2-root gereğince $X_*(T)$'dedir. Demek ki $\lambda \in X^*(T)$'nin onlar üzerindeki değerleri tam sayıdır ve $\lambda \in P$'dir.

$G$ yarı basit olduğundan $\mathfrak{z} = 0$'dır ve $\alpha_1, \dots, \alpha_\ell$ kök tabanı $i\mathfrak{t}^*$'ın bir tabanıdır (@prop:mtor-roots-a9). Demek ki $\mathbb{Z}\Phi$, rankı $\ell = \dim T$ olan bir kafestir. $\alpha_i$'lerin aynalarındaki yansımalar her kökü tabandan verir (@thm:wgrp-generated) ve $s_i\beta = \beta - \beta(\alpha_i^\vee)\alpha_i$'dir. $\alpha_1^\vee, \dots, \alpha_\ell^\vee$ eş kökleri $i\mathfrak{t}$'nin bir tabanıdır. Bu nedenle bunlar üzerindeki değerleri tam sayı olan $\lambda$'lar, rankı $\ell$ olan bir kafes oluşturur ve $P$ bu kafesin içindedir. Demek ki $P$ bir kafestir ve $P$'nin aynı ranklı bir alt grubunun $P$'deki indeksi sonludur.
:::

$G$'nin merkezinin boyutu pozitif ise iki kapsama yine geçerlidir, ama $\mathbb{Z}\Phi$'nin rankı daha küçüktür ve $P$ bir kafes değildir. $U(n)$ için kökler yalnızca $n - 1$ boyutlu bir uzay gerer. $c$ gerçek olmak üzere $c(\theta_1 + \dots + \theta_n)$ katlarının hepsi $P$'dedir. $X^*(T)$ kafesi, $\lambda_j$'leri tam sayı olan $\lambda = \lambda_1\theta_1 + \dots + \lambda_n\theta_n$'lerden oluşur ve $\lambda$ ancak ve ancak $\lambda_1 \ge \dots \ge \lambda_n$ ise baskındır. Negatif bileşenlere izin vardır. $\lambda = (\lambda_1, \dots, \lambda_n)$ de yazarız.

::: example ex:wint-lattices (Rank bir ve rank iki)
*$SU(2)$ ve $SO(3)$.* İki grubun da tek bir $\pm\alpha$ kök çifti vardır ve $P = \mathbb{Z}\frac\alpha2$'dir. $SU(2)$ için $\operatorname{diag}(1, -1)$ eş kökü $X_*(T)$'nin bir tabanıdır, dolayısıyla $X^*(T) = P$'dir. $SO(3)$ için eş kök bir taban elemanının iki katıdır, dolayısıyla $X^*(T) = \mathbb{Z}\alpha$'dır. Burada $\rho = \frac\alpha2$'dir ve $SO(3)$ için bu, $X^*(T)$'de *değildir*.

*$SU(3)$.* $\operatorname{diag}(1, -1, 0)$ ve $\operatorname{diag}(0, 1, -1)$ eş kökleri $X_*(T)$'nin bir tabanıdır, dolayısıyla $X^*(T) = P$'dir. [[fundamental-weight|Temel ağırlıklar]] $\omega_1 = \theta_1$ ve $\omega_2 = \theta_1 + \theta_2$'dir. Baskın ağırlıklar, $a, b \ge 0$ tam sayılarıyla $a\omega_1 + b\omega_2$'lerdir ve $\rho = \omega_1 + \omega_2 = \alpha_1 + \alpha_2$'dir. $a\omega_1 + b\omega_2$ ağırlığı ancak ve ancak $a - b$, $3$'e bölünüyorsa $\mathbb{Z}\Phi$'dedir (@fig:wint-lattices).
:::

::: figure fig:wint-lattices {fig=g12-wint-lattices width=0.75}
$SU(3)$'ün ağırlıkları. Büyük noktalar $\mathbb{Z}\Phi$ kök kafesinin noktaları, küçük noktalar ise $P = X^*(T)$'nin öteki noktalarıdır. Gölgeli koni, $0$, $\omega_1$ ve $\omega_2$ ile başlayan baskın ağırlıkları içerir. Oklar $\alpha_1$ ve $\alpha_2$ kökleridir.
:::

## Bir temsilin ağırlıkları

$V$, $G$'nin bir temsili olsun. $T$'nin elemanları birbiriyle değişmeli olan üniter operatörlerle etki eder, dolayısıyla $V$ şu uzayların ortogonal toplamıdır:
$$ V_\mu = \{v \in V : tv = e^\mu(t)v \text{ şunların her biri için: } t \in T\} , \qquad \mu \in X^*(T) . $$ {#eq:wint-weight-spaces}
$V_\mu \ne 0$ olan $\mu$'ler $V$'nin ağırlıklarıdır ve $\dim V_\mu$, $\mu$'nün katlılığıdır. Demek ki karakter $T$ üzerinde tam sayı katsayılı sonlu bir toplamdır:
$$ \chi_V|_T = \sum_{\mu} (\dim V_\mu)\, e^\mu , \qquad \dim V_{w\mu} = \dim V_\mu \;\; \text{şunlar için: } w \in W . $$ {#eq:wint-character-sum}
İkinci eşitlik için $w = nT$ olsun. O zaman $nV_\mu = V_{w\mu}$'dür, çünkü $tnv = n(n^{-1}tn)v = e^\mu(w^{-1}t)nv = e^{w\mu}(t)nv$'dir.

@thm:mtor-conjugacy gereğince karakter, $T$ üzerinde bilindiğinde $G$ üzerinde de bilinir. Demek ki @cor:pewe-characters gereğince $V$'nin ağırlıkları, katlılıklarıyla birlikte, $V$'yi izomorfizma farkıyla belirler. $\mathbb{C}^n$'nin $U(n)$ altındaki ağırlıkları $\theta_1, \dots, \theta_n$'dir. $\mathfrak{g}_{\mathbb{C}}$'nin $\operatorname{Ad}$ altındaki ağırlıkları, her biri bir kez olmak üzere kökler ve $\dim T$ katlılığıyla $0$'dır.

## Sıralama

$\mu, \lambda \in i\mathfrak{t}^*$ için, $k_i \ge 0$ tam sayılarıyla $\lambda - \mu = k_1\alpha_1 + \dots + k_\ell\alpha_\ell$ ise $\mu \le \lambda$ yazarız. Bu, A9'un kısmi sıralamasıdır. $U(n)$'nin $\mu, \lambda \in X^*(T)$ ağırlıkları için bu, bütün bileşenlerin toplamlarının eşit olması ve her $j$ için $\mu_1 + \dots + \mu_j \le \lambda_1 + \dots + \lambda_j$ olması demektir. $G$ bir simit ise $\mu \le \lambda$ yalnızca $\mu = \lambda$ için geçerlidir.

::: lemma lem:wint-dominant (Baskın ağırlıklar ve yörüngeler) {lean="none: the statement uses dominant weights, which this library has not defined yet"}
1. $W$'nin $X^*(T)$'deki her yörüngesi tam olarak bir baskın ağırlık içerir.
2. $\lambda \in X^*(T)$ baskın ise her $w \in W$ için $w\lambda \le \lambda$'dır.
3. $\lambda \in X^*(T)$ ancak ve ancak her $i$ için $(\lambda + \rho)(\alpha_i^\vee) > 0$ ise baskındır. Bu durumda $w \in W$ olan $w(\lambda + \rho)$'lar $|W|$ farklı noktadır.
:::

::: proof
*Madde 1.* @eq:mtor-form iç çarpımı $i\mathfrak{t}^*$'ı $i\mathfrak{t}$ ile özdeşleştirir. $\lambda$'yı ancak ve ancak $\lambda$ baskın ise $\overline{C}$'nin bir noktasına götürür. $W$'nin $i\mathfrak{t}$'deki her yörüngesi $\overline{C}$ ile tek bir noktada kesişir (@prop:wgrp-fundamental-domain).

*Madde 2.* $\mu$, $\lambda$'nın yörüngesinde olsun ve $\mu'$, yörüngenin $\mu \le \mu'$ olan maksimal bir elemanı olsun. Her $i$ için $\mu'(\alpha_i^\vee)$ bir tam sayıdır ve $s_i\mu' = \mu' - \mu'(\alpha_i^\vee)\alpha_i$'dir. Bu tam sayı negatif olsaydı $\mu'$'nün seçimine aykırı olarak $s_i\mu' > \mu'$ olurdu. Demek ki $\mu'$ baskındır. 1. maddeye göre $\mu' = \lambda$'dır.

*Madde 3.* @lem:wint-denominator lemmasının ispatı gereğince $\rho(\alpha_i^\vee) = 1$'dir ve $\lambda(\alpha_i^\vee)$ bir tam sayıdır. Her pozitif eş kök basit eş köklerin bir toplamıdır, dolayısıyla $\alpha_i^\vee$'lere bakmak yeter. Demek ki $\lambda(\alpha_i^\vee) \ge 0$ ile $(\lambda + \rho)(\alpha_i^\vee) > 0$ aynı şeydir. Böyle bir nokta $C$ odasının bir noktasına karşılık gelir ve onu yalnızca $w = e$ sabit bırakır.
:::

::: check chk:wint-weights
1. $S^2\mathbb{C}^3$'ün $U(3)$ altındaki ağırlıklarını bulun ve hangisinin sıralamada en büyük olduğunu söyleyin.
2. $U(2)$ için $\rho \in X^*(T)$ midir? $U(3)$ için?
3. Hangi $a\omega_1 + b\omega_2$'ler için $e^{a\omega_1 + b\omega_2}$, $SU(3)$'ün merkezi üzerinde $1$'dir?
:::
