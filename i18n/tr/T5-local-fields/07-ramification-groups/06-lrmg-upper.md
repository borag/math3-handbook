---
title: "Üst numaralama"
source: content/T5-local-fields/07-ramification-groups/06-lrmg-upper.md
source_hash: "d8bb2f93"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Alt numaralar $L$'ye aittir ve alt gruplar için doğrudur. Herbrand teoremi, bölüm grupları için doğru olsunlar diye numaraların nasıl değiştirileceğini söyler.

::: definition def:lrmg-upper (Üst numaralama)
$L/K$'nin dallanma gruplarının **üst numaralama**sı (upper numbering) şudur:
$$ G^v = G_{\psi_{L/K}(v)} \quad (v \geq -1) , \qquad \text{yani} \quad G^{\varphi_{L/K}(u)} = G_u . $$ {#eq:lrmg-upper}
Bir $v$ sayısı, bütün $\varepsilon > 0$ için $G^v \neq G^{v + \varepsilon}$ ise üst numaralamadaki bir sıçramadır.
:::

::: lean def:lrmg-upper
:::

Bu, başka etiketlerle aynı gruplar zinciridir. $G^{-1} = G$ ve $G^0 = G_0$'dır. Üst numaralamadaki sıçramalar, alt numaralamadaki $t$ sıçramaları için $\varphi_{L/K}(t)$ sayılarıdır. $\mathbb{Q}_2(\zeta_8)$ için bunlar $1$ ve $2$'dir, $\mathbb{Q}_3(\zeta_9)$ için $0$ ve $\frac{3 + 3}6 = 1$'dir.

::: theorem thm:lrmg-upper (Üst numaralama bölüm gruplarına geçer) {lean="none: the proof needs Herbrand's theorem, which this library has not stated yet"}
$H$, $G$'nin bir normal alt grubu olsun. Bütün $v \geq -1$'ler için
$$ (G/H)^v = G^vH/H . $$ {#eq:lrmg-upper-quotient}
:::

::: proof
$M$, $H$'nin sabit cismi ve $u = \psi_{L/K}(v)$ olsun. @eq:lrmg-tower gereğince $u = \psi_{L/M}(\psi_{M/K}(v))$, dolayısıyla $\varphi_{L/M}(u) = \psi_{M/K}(v)$'dir. Herbrand teoremi şunu verir:
$$ G^vH/H = G_uH/H = (G/H)_{\varphi_{L/M}(u)} = (G/H)_{\psi_{M/K}(v)} = (G/H)^v . $$
:::

Üst numaralama, bir bileşik cismin bütün sıçramalarını parçalarının sıçramalarından verir. @fig:lrmg-subquotient iki kuralı da bir cisim için gösterir.

::: figure fig:lrmg-subquotient {fig=t5-lrmg-subquotient width=0.95}
$L = \mathbb{Q}_2(\zeta_8)$ için iki numaralama. Ortadaki satırda $G$'nin sıçramaları vardır. Üstte: $H = \operatorname{Gal}(L/\mathbb{Q}_2(i))$ grubu $3$ alt sıçramasını korur, ama üst sıçraması da $3$'tür, $2$ değildir. Altta: $\operatorname{Gal}(\mathbb{Q}_2(\sqrt2)/\mathbb{Q}_2)$ bölüm grubu $2$ üst sıçramasını korur, ama alt sıçraması $2$'dir, $3$ değildir.
:::

::: example ex:lrmg-composite (Bir cisimde üç kuadratik cisim)
$L = \mathbb{Q}_2(\zeta_8)$ cismi $\mathbb{Q}_2(i)$, $\mathbb{Q}_2(\sqrt2)$ ve $\mathbb{Q}_2(\sqrt{-2})$'yi içerir. Burada $-1$, $7$'nin kare sınıfındadır, $-2$ ise $14$'ünkindedir. @ex:lrmg-quadratic-two gereğince sıçramalar $1$, $2$ ve $2$'dir. Kuadratik bir genişleme için alt ve üst sıçrama eşittir, çünkü ilk sıçramaya kadar $\varphi(u) = u$'dur.

Şimdi $L$'nin zincirini, $L$'de hiçbir işlem yapmadan bulabiliriz. @thm:lrmg-upper gereğince $G^v$ grubu ancak ve ancak $v > 1$ ise $\mathbb{Q}_2(i)$ üzerinde aşikârdır ve ancak ve ancak $v > 2$ ise öteki iki cisim üzerinde aşikârdır. Demek ki $v \leq 1$ için $G^v = G$'dir. $1 < v \leq 2$ için $\mathbb{Q}_2(i)$ üzerinde aşikâr olan ve $\mathbb{Q}_2(\sqrt2)$ üzerinde aşikâr olmayan bir alt gruptur, dolayısıyla $\{1, \sigma_5\}$'tir. $v > 2$ için aşikârdır. Ters fonksiyonun eğimi $1$'e kadar $1$, sonra $2$'dir. Demek ki $\psi(1) = 1$ ve $\psi(2) = 3$'tür ve bunlar @ex:lrmg-zeta-eight örneğindeki alt sıçramalardır.
:::

::: corollary cor:lrmg-infinite (Sonsuz genişlemeler) {lean="none: the statement uses infinite Galois groups with the upper numbering, which this library has not stated yet"}
$\Omega/K$, $K$'nin $\Omega$ içindeki her sonlu Galois genişlemesinin kalan sınıfı cismi genişlemesi ayrılabilir olan sonsuz bir Galois genişlemesi olsun ve $G = \operatorname{Gal}(\Omega/K)$ olsun. $v \geq -1$ için $G^v$, $K$'nin $\Omega$ içindeki her sonlu $L$ Galois genişlemesi için $\operatorname{Gal}(L/K)$'deki görüntüsü $\operatorname{Gal}(L/K)^v$'de olan $\sigma \in G$'lerin kümesi olsun. O zaman $G^v$, $G$'nin kapalı bir normal alt grubudur ve böyle her $L$ için $\operatorname{Gal}(L/K)$'deki görüntüsü $\operatorname{Gal}(L/K)^v$'dir.
:::

::: proof
@thm:igal-galois-limit gereğince $G$, sonlu $\operatorname{Gal}(L/K)$ gruplarının ters limitidir. $\operatorname{Gal}(L/K)^v$ grupları normal alt gruplardır. @thm:lrmg-upper gereğince $L \subseteq L'$ için $\operatorname{Gal}(L'/K) \to \operatorname{Gal}(L/K)$ dönüşümü, $\operatorname{Gal}(L'/K)^v$'yi $\operatorname{Gal}(L/K)^v$ üzerine gönderir. Demek ki $G^v$ bu grupların ters limitidir. Kapalıdır ve normaldir.

$G^v \to \operatorname{Gal}(L/K)^v$'nin örten olduğunu göstermek kalır. $s \in \operatorname{Gal}(L/K)^v$ olsun. $\Omega$ içindeki her sonlu $L' \supseteq L$ Galois genişlemesi için $C_{L'}$, $\operatorname{Gal}(L/K)$'deki görüntüsü $s$ olan ve $\operatorname{Gal}(L'/K)^v$'de bir görüntüsü olan $\sigma \in G$'lerin kümesi olsun. Bu küme kapalıdır ve boş değildir. Bu kümelerden sonlu sayıda alındığında hepsi, bu kümelerden ortak bir tanesini, yani cisimlerin bileşik cismine ait olanı içerir. $G$ grubu kompakttır, dolayısıyla bütün $C_{L'}$'lerin kesişimi boş değildir. Bu kesişimin elemanları $G^v$'dedir ve görüntüleri $s$'dir.
:::

Demek ki bir yerel cismin mutlak Galois grubunun, bütün sonlu Galois genişlemelerinin zincirlerini içeren tek bir $G^v$ zinciri vardır. Alt numaralama için böyle bir zincir yoktur.

## Üst sıçramalar tam sayı mıdır?

$\varphi_{L/K}(t)$ sayıları, paydası $\lvert G_0 \rvert$'ı bölen kesirlerdir. Grupları değişmeli olan örneklerde tam sayılar bulduk. Bu bir rastlantı değildir.

::: theorem thm:lrmg-hasse-arf (Hasse ve Arf teoremi) {lean="none: the book states this result without a proof"}
$L/K$, grubu değişmeli olan sonlu bir Galois genişlemesi olsun. O zaman üst numaralamadaki bütün sıçramalar tam sayıdır.
:::

Buna **Hasse-Arf teoremi** (Hasse-Arf theorem) denir. Hasse bunu sonlu bir kalan sınıfı cismi için ispatladı [@hasse1930], Arf ise bütün ayrılabilir kalan sınıfı cismi genişlemeleri için ispatladı [@arf1940]. Onu burada ispatlamıyoruz ve bu ciltteki hiçbir ispat onu kullanmaz. Bir ispat [@serre1979, Bölüm V, Kısım 7] içindedir. @exr:lrmg-hasse-arf, $G_1$'in mertebesi $p^2$'yi bölüyorsa onu ispatlar.

::: example ex:lrmg-breaks-s3 ($S_3$ grubu için kesirler)
$x^3 - 2$'nin $\mathbb{Q}_3$ üzerindeki parçalanma cismi için alt sıçramalar $0$ ve $1$'dir ve $\varphi(1) = \frac{\lvert G_1 \rvert}6 = \frac12$'dir. $x^3 - 3$ için $0$ ve $3$'tür ve $\varphi(3) = \frac32$'dir. Demek ki üst sıçramalar $0, \frac12$ ve $0, \frac32$'dir. $S_3$ grubu değişmeli değildir ve teorem onun hakkında hiçbir şey söylemez.
:::

@fig:lrmg-s3 içinde $M/\mathbb{Q}_3(\zeta_3)$'ün $3$ sıçraması, teoremin bu değişmeli genişleme için gerektirdiği gibi, bir tam sayıdır. $\mathbb{Q}_3$ üzerinde uysal adım onu $\varphi(3) = \frac32$ yapar.

::: figure fig:lrmg-s3 {fig=t5-lrmg-s3 width=0.95}
$M = \mathbb{Q}_3(\sqrt[3]3, \zeta_3)$'ün alt cisimleri. $M/\mathbb{Q}_3(\zeta_3)$ adımının grubu, alt sıçraması $3$ olan $A_3$'tür. $\mathbb{Q}_3(\zeta_3)/\mathbb{Q}_3$ adımı uysaldır ve sıçraması $0$'dır. Bir kübik cisimden $M$'ye giden adım da uysaldır. Bir kübik cisim $\mathbb{Q}_3$ üzerinde Galois değildir, dolayısıyla sıçraması yoktur.
:::

::: pitfall pit:lrmg-numbering (İki kural, iki numaralama)
Alt numaralar alt gruplara, üst numaralar bölüm gruplarına gider. Kurallar birbirine karışmaz: genel olarak $H^v \neq H \cap G^v$'dir ve $G_u$'nun görüntüsü $(G/H)_u$ değildir. Bir kitaptaki sıçramalar tablosunu kullanmadan önce tabloda hangi numaralamanın olduğunu kontrol edin. Bazı kitaplar numaraları ayrıca $1$ kaydırır ve o zaman dallanmamış bir genişlemenin sıçraması $0$ olur.
:::

::: check chk:lrmg-upper
1. $\mathbb{Q}_2$'nin iki kuadratik genişlemesinin sıçramaları $1$ ve $1$'dir. Bileşik cisimlerindeki üçüncü sıçrama nedir? Cisimleri verin.
2. $x^3 - 3$'ün $\mathbb{Q}_3$ üzerindeki parçalanma cismi için bütün $v$'ler için $G^v$'yi bulun.
3. $G$ değişmeli olsun ve tam olarak iki alt sıçraması, $1$ ve $t$, olsun; $\lvert G_0 \rvert = 9$ ve $\lvert G_t \rvert = 3$ olsun. Hasse ve Arf teoremi $t$ hakkında ne söyler?
:::
