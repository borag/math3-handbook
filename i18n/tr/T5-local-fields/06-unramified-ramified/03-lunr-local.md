---
title: "Bir yerel cismin dallanmamış genişlemeleri"
source: content/T5-local-fields/06-unramified-ramified/03-lunr-local.md
source_hash: "5c76f817"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu kısımda $K$ bir yerel cisimdir ve $k = \mathbb{F}_q$'dur. Sonlu bir cismin her dereceden tek bir genişlemesi vardır ve onu birim kökler üretir. Önceki kısmın teoremi bunu $K$'ye taşır.

::: corollary cor:lunr-each-degree (Her dereceden yalnız bir dallanmamış genişleme) {lean="none: the proof needs the correspondence between unramified extensions and residue extensions, which Mathlib does not have"}
$n \geq 1$ olsun.

1. $K$'nin $\bar K$'de $n$ dereceli yalnız bir $K_n$ dallanmamış genişlemesi vardır. Mertebesi $q^n - 1$ olan her $\zeta$ birim kökü için $K_n = K(\zeta)$'dır.
2. $K_n/K$ Galois ve devirlidir. Grubunu, şunu sağlayan $\varphi$ otomorfizması üretir:
$$ \varphi(x) \equiv x^q \pmod{\mathfrak{m}_{K_n}} \quad \text{şunların her biri için: } x \in \mathcal{O}_{K_n} . $$ {#eq:lunr-frobenius}
Mertebesi $q$ ile aralarında asal olan her $\zeta \in K_n$ birim kökü için $\varphi(\zeta) = \zeta^q$'dur.
3. $K_m \subseteq K_n$ ancak ve ancak $m$, $n$'yi bölerse geçerlidir.
4. $\zeta \in \bar K$, mertebesi $m$ olan bir birim kök ve $m$, $q$ ile aralarında asal olsun. O zaman $r$, $q$'nun $(\mathbb{Z}/m)^\times$'teki mertebesi olmak üzere $K(\zeta) = K_r$'dir.
:::

::: proof
*Madde 1.* $\mathbb{F}_q$'nun bir $\mathbb{F}_{q^n}$ genişlemesi vardır ve Galois'dır (@thm:ffld-existence, @thm:ffld-galois-cyclic). Teorem, $n$ dereceli dallanmamış bir $L$ genişlemesi verir ve bu Galois'dır. $L'$, $\bar K$'de böyle bir başka genişleme olsun. @thm:ffld-uniqueness gereğince kalan sınıfı cisimleri $\mathbb{F}_{q^n}$'ye izomorftur. $\mathbb{F}_{q^n}$'nin $\bar K$'nin kalan sınıfı cismindeki iki kopyası eşittir, çünkü ikisi de $x^{q^n} - x$'in kökleri kümesidir. Demek ki $L$ ve $L'$, $K$ üzerinde izomorftur. Bir Galois genişlemesi $\bar K$'deki kendisine izomorf her genişlemeye eşittir, dolayısıyla $L = L'$'dür.

$K_n$ cismi, mertebesi $q^n - 1$'i bölen $q^n - 1$ birim kök içerir ve sıfırdan farklı her sınıfta bunlardan tam olarak bir tane vardır (@prop:lhen-roots-of-unity). Demek ki mertebesi $q^n - 1$ olan bütün $\zeta \in \bar K$'ler $K_n$'dedir. $\zeta$'nın sınıfı $\mathbb{F}_{q^n}^\times$ grubunu üretir, dolayısıyla $\mathbb{F}_{q^n}$'yi $\mathbb{F}_q$ üzerinde üretir. @thm:lunr-unramified teoreminin 2. maddesi gereğince $K_n = K(\zeta)$'dır.

*Madde 2.* @cor:lunr-galois gereğince grup $\operatorname{Gal}(\mathbb{F}_{q^n}/\mathbb{F}_q)$'ya izomorftur ve bu, üreteci $\alpha \mapsto \alpha^q$ olan devirli bir gruptur. $\varphi$ otomorfizması, indirgemesi bu olan otomorfizmadır. $\varphi(\zeta)$ ve $\zeta^q$'nun ikisi de, mertebesi $q$ ile aralarında asal olan, aynı sınıftaki birim köklerdir, dolayısıyla eşittirler.

*Madde 3.* $K_m \subseteq K_n$ ise $m$ derecesi $n$'yi böler. $m$, $n$'yi bölerse $q^m - 1$, $q^n - 1$'i böler ve 1. madde kapsamayı verir.

*Madde 4.* $m$ sayısı $q^r - 1$'i böler, dolayısıyla $K(\zeta) \subseteq K_r$'dir. 1\. madde ve @cor:lunr-galois gereğince $K_r/K$ genişlemesi devirlidir. $0 \leq i < r$ olan $\varphi^i(\zeta) = \zeta^{q^i}$ kuvvetlerinin hepsi birbirinden farklıdır. Demek ki $\zeta$'nın $r$ eşleniği vardır ve $[K(\zeta) : K] = r$'dir.
:::

$\varphi$ otomorfizmasına $K_n/K$'nin *Frobenius otomorfizması* denir. Bu, kalan sınıfı cisimlerinin $\alpha \mapsto \alpha^q$ [[frobenius-automorphism|Frobenius otomorfizmasını]] yükseltir, ama $x \mapsto x^q$ dönüşümü değildir. $K$'nin bütün elemanlarını sabit bırakır.

::: figure fig:lunr-residue {fig=t5-lunr-residue width=0.9}
Solda $K$ ile $K_{12}$ arasındaki cisimler, sağda $\mathbb{F}_q$ ile $\mathbb{F}_{q^{12}}$ arasındaki cisimler. İkisi de $12$'nin bölenlerinin kafesidir. İndirgeme birini ötekine gönderir. Resim, $K = \mathbb{F}_q((t))$ için ve $\mathbb{Q}_p$'nin bir genişlemesi için aynıdır.
:::

@fig:lunr-residue, $n = 12$ için karşılık gelmeyi gösterir.

::: example ex:lunr-q3 ($\mathbb{Q}_3$'ün kuadratik dallanmamış genişlemesi)
Burada $q = 3$ ve $K_2 = \mathbb{Q}_3(\zeta_8)$'dir. $3$'ün $4$ modülündeki mertebesi $2$'dir, dolayısıyla $K_2 = \mathbb{Q}_3(i)$ de geçerlidir. $-2 \equiv 1 \pmod 3$ sayısı $\mathbb{Z}_3$'te bir karedir; bu, $-2 = c^2$ olsun; o zaman $\sqrt2 = \pm ci$'dir. Demek ki $\sqrt2 \in K_2$'dir ve $\zeta_8 = \frac{1 + i}{\sqrt2}$, birim kök için bir formüldür. Frobenius otomorfizması için $\varphi(i) = i^3 = -i$ ve $\varphi(\zeta_8) = \zeta_8^3$'tür. Tam sayılar halkası $\mathbb{Z}_3[i]$'dir, çünkü $1, i$'nin sınıfları $\mathbb{F}_9$'un bir tabanıdır.
:::

::: example ex:lunr-q2-cubic ($\mathbb{Q}_2$'nin kübik dallanmamış genişlemesi)
Burada $q^3 - 1 = 7$'dir, dolayısıyla mertebesi $7$ olan bir $\zeta$ birim köküyle $K_3 = \mathbb{Q}_2(\zeta)$'dır. $\zeta$'nın eşlenikleri $\zeta$, $\varphi(\zeta) = \zeta^2$ ve $\varphi^2(\zeta) = \zeta^4$'tür. $\eta = \zeta + \zeta^2 + \zeta^4$, $\zeta$'nın izi, yani $\mathbb{Z}_2$'de bir sayı olsun. Öteki üç kuvvetin toplamı $\eta' = \zeta^3 + \zeta^5 + \zeta^6 = -1 - \eta$'dır. $\eta\eta'$ çarpımında altı kuvvetin her biri bir kez, $1$ ise üç kez ortaya çıkar, dolayısıyla $\eta\eta' = 3 - 1 = 2$'dir. Dolayısıyla şu geçerlidir:
$$ \eta^2 + \eta + 2 = 0 . $$
Bu polinomun $\mathbb{Z}_2$'de, $2$ modülündeki her sınıfta bir tane olmak üzere, iki kökü vardır. $\zeta$'yı, $\eta$ çift sayı olacak biçimde seçiyoruz. $\eta \mapsto -2 - \eta^2$ adımı $0, -2, -6, -38$ verir ve $\eta \equiv -38 \equiv 26 \pmod{64}$'tür.

$\zeta^{1 + 2}$, $\zeta^{1 + 4}$, $\zeta^{2 + 4}$ üç çarpımının toplamı $\eta'$'dür ve $\zeta^{1 + 2 + 4} = 1$'dir. Demek ki $\zeta$'nın $\mathbb{Q}_2$ üzerindeki minimal polinomu
$$ x^3 - \eta x^2 - (1 + \eta)x - 1 , $$
polinomudur ve indirgemesi $x^3 + x + 1$'dir. $x^3 + x + 1$ polinomunun kendisinin de aynı cismi üreten kökleri vardır, ama bunlar birim kök değildir. @thm:lunr-unramified teoreminin 2. maddesi gereğince bu iki polinomdan herhangi birinin bir kökü $\mathcal{O}_{K_3}$ halkasını verir.
:::

## Birimlerin normları

$L = K_n$ olsun. $L$'nin bir biriminin normu $K$'nin bir birimidir. Her birim bir norm mudur? Dallanmış bir genişlemede bu yanlıştır: $\mathbb{Q}_3(\sqrt3)$'ün normları $a^2 - 3b^2$'dir ve bu biçimdeki bir birim $3$ modülünde $1$'dir. Dallanmamış bir genişlemede ise, filtrasyonun her düzeyinde, doğrudur.

::: proposition prop:lunr-norm-units (Dallanmamış durumda birimlerin normları) {lean="none: the proof is long and is left to a later pass"}
$K$ bir yerel cisim ve $L = K_n$ olsun. O zaman şu geçerlidir:
$$ N_{L/K}(U_L^{(i)}) = U_K^{(i)} \quad \text{şunların her biri için: } i \geq 0 . $$ {#eq:lunr-norm-units}
Bir $x \in K^\times$ elemanı ancak ve ancak $n$, $v_K(x)$'i bölerse $L^\times$'ten bir normdur. Demek ki norm grubunun $K^\times$'teki indeksi $n$'dir.
:::

::: proof
Norma, filtrasyonun bölümleri üzerinde bakıyoruz. $\pi$ elemanı iki cismin de yerel üretecidir. Norm, $0 \leq j < n$ için $\varphi^j(y)$ eşleniklerinin çarpımıdır ve $U_L^{(i)}$'yi $U_K^{(i)}$'ye gönderir.

*Düzey 0.* $\alpha$ sınıfındaki $y \in U_L$ için $N_{L/K}(y)$'nin sınıfı $\alpha^{1 + q + \dots + q^{n - 1}} = \alpha^{(q^n - 1)/(q - 1)}$'dir. $\mathbb{F}_{q^n}^\times$ grubu, mertebesi $q^n - 1$ olan devirli bir gruptur. Demek ki bu kuvvet alma dönüşümünün görüntüsünün $q - 1$ elemanı vardır ve görüntü $\mathbb{F}_q^\times$'tir.

*Düzey $i \geq 1$.* $\alpha$ sınıfındaki $z$ ile $y = 1 + \pi^iz$ için şunu elde ederiz:
$$ N_{L/K}(y) = \prod_{j = 0}^{n - 1}(1 + \pi^i\varphi^j(z)) \equiv 1 + \pi^i\sum_{j = 0}^{n - 1}\varphi^j(z) \pmod{\pi^{i + 1}} . $$
Toplamın sınıfı $\alpha + \alpha^q + \dots + \alpha^{q^{n - 1}}$'dir. $\alpha$'nın bu polinomunun derecesi $q^{n - 1}$'dir, dolayısıyla $\mathbb{F}_{q^n}$ üzerinde özdeş olarak sıfır değildir. Bu, $\mathbb{F}_q$'ya giden $\mathbb{F}_q$-doğrusal bir dönüşümdür, dolayısıyla örtendir.

*Bütün düzeyler birlikte.* $u \in U_K^{(i)}$ olsun. $u/N_{L/K}(y_i) \in U_K^{(i + 1)}$ olan bir $y_i \in U_L^{(i)}$, sonra bu oran için bir $y_{i + 1} \in U_L^{(i + 1)}$ buluyor ve böyle sürdürüyoruz. $y = y_iy_{i + 1}y_{i + 2} \cdots$ çarpımı yakınsar ve $U_L^{(i)}$'dedir. Norm süreklidir, dolayısıyla $N_{L/K}(y) = u$'dur.

*Bütün elemanlar.* $L^\times$'in her elemanı bir $y$ birimiyle $\pi^jy$'dir ve normu $\pi^{nj}N_{L/K}(y)$'dir. Demek ki normlar, $j \in \mathbb{Z}$ ve $u \in U_K$ ile $\pi^{nj}u$ elemanlarıdır.
:::

@fig:lunr-norm-units, düzeylerdeki dönüşümleri gösterir. Bölüm 7'de aynı yöntem dallanmış genişlemeler için indeksi verir. Orada düzeylerden yalnız birindeki dönüşüm örten değildir.

::: figure fig:lunr-norm-units {fig=t5-lunr-norm-units width=0.85}
$n$ dereceli dallanmamış bir genişlemenin normu, birim gruplarının düzeylerinde. $0$ düzeyinin $\mathbb{F}_{q^n}^\times$ bölümü üzerinde bu, sonlu cisimlerin normudur. Daha yüksek her düzeyde $\mathbb{F}_{q^n} \to \mathbb{F}_q$ izidir. Bütün bu dönüşümler örtendir.
:::

::: example ex:lunr-norm-three (Bir norm olarak 3 sayısı)
$\omega = \frac{1 + \sqrt5}2$ ile $\mathbb{Q}_2(\sqrt5)$'te $a + b\omega$'nın normu $a^2 + ab - b^2$'dir. Önerme gereğince $\mathbb{Z}_2$'nin her birimi $a, b \in \mathbb{Z}_2$ ile bu biçimdedir. $3$ için $8$ modülünde arıyoruz: $a = 3$ ve $b = 1$, $11 \equiv 3$ verir. $\frac3{11} \equiv 1 \pmod 8$ oranı $\mathbb{Z}_2$'de bir $c^2$ karesidir, dolayısıyla $3$, $c(3 + \omega)$'nın normudur. $2$ sayısı bir norm değildir, çünkü değerlemesi tek sayıdır.
:::

::: check chk:lunr-local
1. $K = \mathbb{Q}_2$ olsun. $7$, $11$ ve $15$ mertebelerinin her biri için, $K_n$'nin bu mertebeden bir birim kök içerdiği en küçük $n$'yi bulun.
2. $\mathbb{Q}_5(\sqrt2)$'den normların $\mathbb{Q}_5^\times$'teki alt grubu kareler grubundan daha büyük müdür?
3. $x = 1 + \pi$ için $\varphi(x) = x^q$ eşitliğinin yanlış olduğunu gösterin.
:::
