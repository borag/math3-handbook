---
title: "Çözümler"
source: content/T5-local-fields/04-complete-dvrs/solutions.md
source_hash: "b3be7315"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:lcdv-opening
1. $8 = 1 + 7$ sayısının düzeyi $1$'dir ve iki yedinci kuvvet onu $3$ düzeyine götürür. Demek ki cevap $3$'tür.
2. $(1 + t^2)^{25} = 1 + t^{50}$'nin düzeyi $50$'dir. $26 = 1 + 5^2$ sayısının düzeyi $2$'dir ve $26^{25}$'in düzeyi $4$'tür.
3. $u^2 - 1 = (u - 1)(u + 1)$, ardışık iki çift sayının çarpımıdır ve bunlardan biri $4$'e bölünür.
:::

::: answer chk:lcdv-modules
1. $M$ tek bir elemanla üretilir, dolayısıyla $M \cong \mathbb{Z}_p$ ya da $n \geq 1$ ile $M \cong \mathbb{Z}/p^n$'dir.
2. $\sum_j c_{ij}\pi^j$ toplamlarının $\mathcal{O}_K$'de yakınsamasında.
3. @ex:lcdv-gaussian gereğince $e_K = 2$, $f = 1$ ve $q = 2$'dir.
:::

::: answer chk:lcdv-teichmuller
1. $2^7 = 128 \equiv 30$ ve $3^7 = 2187 \equiv 31 \pmod{49}$'dur. Demek ki $[2] \equiv 30$ ve $[3] \equiv 31$'dir.
2. $a \in \mathbb{F}_9$ sabitleri. Çarpımları korurlar ve kendi sınıflarındadırlar, dolayısıyla $[a] = a$'dır.
3. $a$ elemanının her $n$ için $k$'de bir $p^n$-inci kökü olmalıdır. $\mathbb{F}_p(s)$'de yalnızca $\mathbb{F}_p$'nin elemanlarının bu özelliği vardır.
:::

::: answer chk:lcdv-equal
1. $\mathbb{Q}_p$'deki bir cismin karakteristiği $0$'dır.
2. Kalan sınıfı cismi $\mathbb{F}_4$'tür, dolayısıyla $K \cong \mathbb{F}_4((X))$'tir; burada $P$, $X$'e karşılık gelir. $t$'nin sınıfının mertebesi $3$'tür. Demek ki $\lim t^{4^n}$, mertebesi $3$ olan bir elemandır.
3. Hayır. $\mathbb{Q}((X))$'te $2$'nin bir karekökü $\mathbb{Q}[[X]]$'te olurdu ve sabit terimi $2$'nin rasyonel bir karekökü olurdu. Tamlama ise $\theta^2 = 2$ olan $\theta$'yı içerir.
:::

::: answer chk:lcdv-filtration
1. Her iki durumda da $q = 2$'dir, dolayısıyla indeks $1 \cdot 2^2 = 4$'tür.
2. Burada $e = 2$'dir ve $n = 1$, $c = 1$ ile, kritik düzeydir. $1$ sınıfı $\mathbb{F}_3$'te $1^3 + 1 = 2 \neq 0$'a gider. Demek ki düzey tam olarak $3$'tür. Doğrudan, $(1 + \pi)^3 = 1 + 3\pi + 3\pi^2 + \pi^3 = 1 + 2\pi^3 + \pi^4$'tür.
3. @lem:lcdv-p-power lemmasının 2. maddesinde $e = 1$ ve $n = 1 > \frac1{p - 1}$ alın. $p = 2$ için $n = 2$ gerekir. Demek ki $1 + 8\mathbb{Z}_2$'nin her elemanı bir karedir ve $1 + 4\mathbb{Z}_2$'nin elemanlarının hepsinin kare olduğu doğru değildir.
:::

::: answer chk:lcdv-logarithm
1. $x \in 3\mathbb{Z}_3$ için $\exp x$ ve $u \in 1 + 3\mathbb{Z}_3$ için $\log u$.
2. $x = 7$ ile $x^n/n$ terimlerinin değerlemesi $n < 7$ için $n$, $n \geq 7$ için en az $6$'dır. Demek ki $n \leq 3$ olan üç terim yeterlidir.
3. Üçüncüden başlayarak bütün terimler $125$'e bölündüğünden $\log 11 = 10 - 50 + \frac{1000}3 - \cdots \equiv 85 \pmod{125}$'tir. Koşul $a\log 6 \equiv \log 11 \pmod{125}$'tir, dolayısıyla $55a \equiv 85$ ve $11a \equiv 17 \pmod{25}$ olur. Bu, $a \equiv 22$ verir. Gerçekten, $6^{22} \equiv 11 \pmod{125}$'tir.
:::

::: answer chk:lcdv-units
1. $v_2(5^a - 1) = v_2(\log 5^a) = 2 + v_2(a)$'dır. Demek ki koşul $16 \mid a$'dır.
2. $d = 2$, $q = 3$ ve $p^r = 3$'tür, dolayısıyla $K^\times \cong \mathbb{Z} \times \mathbb{Z}/2 \times \mathbb{Z}/3 \times \mathbb{Z}_3^2$ olur.
3. $(1 + t)^2(1 + t^3) = (1 + t^2)(1 + t^3) = 1 + t^2 + t^3 + t^5$'tir ve $t^4$ modülünde bu, verilen elemandır.
:::

::: answer chk:lcdv-powers
1. $\mathbb{Q}_5$ için $4 \cdot 4 = 16$'dır. $\mathbb{Q}_2$ için $\lvert 4 \rvert^{-1} = 4$ ve $\mu_4(\mathbb{Q}_2) = \{\pm1\}$'dir, dolayısıyla indeks $4 \cdot 2 \cdot 4 = 32$'dir.
2. $U_K^3$'ün indeksi $\lvert \mu_3(\mathbb{Q}_p) \rvert/\lvert 3 \rvert_p$'dir. Bu, ancak ve ancak $p \equiv 2 \pmod 3$ ise $1$'dir; $p = 2$ de buna girer.
3. $-1 \equiv 7 \pmod 8$, $7$'nin sınıfındadır. $\frac12 = 2 \cdot \frac14$ sayısı $2$'nin sınıfındadır ve $24 = 4 \cdot 6$, $6$'nın sınıfındadır.
:::

::: answer chk:lcdv-classification
1. $K$'nin karakteristiği $0$'dır ve $f = 2$ ve $e_K = 3$ ile $p = 5$'tir. Demek ki $K$, $\mathbb{Q}_5$'in derecesi $6$ olan bir genişlemesidir.
2. Hayır. Tamlama $\mathbb{Q}$'yu içerir, dolayısıyla karakteristiği $0$'dır.
3. $n - v_3(n)$ değerlemeleri $n \leq 9$ için $10$'dan küçüktür ve $n = 10, 11, 12$ için $10, 11, 11$'dir. Demek ki $T = 9$ ve $g = 2$'dir.
:::

## Alıştırmalar

::: solution exr:lcdv-teichmuller-seven
@thm:lcdv-teichmuller teoreminin 2. maddesi gereğince $[3] \equiv 3^{49} \pmod{7^3}$'tür. $3^7 = 2187 \equiv 129 \pmod{343}$ ve $129^7 \equiv 325$'tir. Demek ki $[3] \equiv 325 = 3 + 4 \cdot 7 + 6 \cdot 7^2$ olur. $3$'ün sınıfının $\mathbb{F}_7^\times$'teki mertebesi $6$'dır ve $3^3 \equiv -1$'dir. Demek ki $[3]^3 = [-1] = -1$ olur. Test olarak, $325 \equiv -18$, $18^2 = 324 \equiv -19$ ve $18 \cdot 19 = 342 \equiv -1$'dir, dolayısıyla $(-18)^3 = -18 \cdot 324 \equiv 18 \cdot 19 \equiv -1 \pmod{343}$ olur.
:::

::: solution exr:lcdv-ten
$\mathbb{Z}_3$'ün $10 = 1 + 3^2$ biriminin düzeyi $2$'dir. Burada $e = 1$ ve $2 > \frac12$'dir, dolayısıyla her küp düzeyi $1$ yükseltir (@lem:lcdv-p-power). Üs $n + 2$'dir.

Demek ki $n \geq 1$ için $3^{n + 2}$, $10^{3^n} - 1$'i böler ve $10^{3^{n - 1}} - 1$'i bölmez. $10$'un $3^{n + 2}$ modülündeki mertebesi $3^n$'nin bir bölenidir, dolayısıyla $3^n$'dir. Bu, $\frac1{3^{n + 2}}$'nin ondalık kesrinin periyodunun uzunluğudur. Örneğin $\frac1{27} = 0.037037\ldots$
:::

::: solution exr:lcdv-squares-five
$2$'nin sınıfı $\mathbb{F}_5$'te bir kare değildir. Demek ki @cor:lcdv-square-classes gereğince $1, 2, 5, 10$ temsilcilerdir. $-1 \equiv 2^2$'dir, dolayısıyla $-1$, $1$'in sınıfındadır. $3$ birimi bir kare değildir, dolayısıyla $2$'nin sınıfındadır. $6 \equiv 1$ ile $30 = 5 \cdot 6$'dır, dolayısıyla $30$, $5$'in sınıfındadır. $\frac4{45} = 5^{-1}(\frac23)^2 = 5 \cdot (\frac2{15})^2$ sayısı $5$'in sınıfındadır.
:::

::: solution exr:lcdv-cubes-seven
$\mathbb{F}_7^\times$'in mertebesi $3$ olan elemanları vardır, dolayısıyla $\mu_3(\mathbb{Q}_7)$'nin üç elemanı vardır ve $\lvert 3 \rvert_7 = 1$'dir. İndeks $3 \cdot 3 = 9$'dur. $\mathbb{F}_7^\times$'teki küpler $\pm1$'dir ve $1, 2, 4$ onlara göre sınıfları temsil eder. Demek ki temsilciler $i = 0, 1, 2$ ile $7^i \cdot \{1, 2, 4\}$, yani $1, 2, 4, 7, 14, 28, 49, 98, 196$'dır.
:::

::: solution exr:lcdv-log-two
1. $\mathbb{Q}_2$ için $\frac e{p - 1} = 1$'dir, dolayısıyla @thm:lcdv-log-exp teoreminin 2. maddesinde $n = 2$'ye izin vardır. Logaritma birebir örten bir $U^{(2)} \to \mathfrak{m}^2$ dönüşümüdür.
2. $1 + 2\mathbb{Z}_2 = \{\pm1\} \times (1 + 4\mathbb{Z}_2)$ ve $\log(-1) = 0$'dır. Demek ki görüntü yine $4\mathbb{Z}_2$'dir ve her noktanın ters görüntüsü bir $u, -u$ çiftidir.
:::

::: solution exr:lcdv-exp-p
$p^n/n!$ teriminin değerlemesi $n - \frac{n - s_p(n)}{p - 1} \geq n - \frac{n - 1}{p - 1}$'dir. $p \geq 5$ ve $n \geq 3$ için bu en az $n - \frac{n - 1}4 \geq \frac52$'dir, dolayısıyla en az $3$'tür. $n \leq 2$ olan terimler kalır.

$p = 3$ ise $n = 1, \dots, 6$ için değerlemeler $1, 2, 2, 3, 4, 4$'tür. $n \geq 6$ için bunlar en az $n - \frac{n - 1}2 \geq \frac72$'dir. Demek ki şu geçerlidir:
$$ \exp(3) \equiv 1 + 3 + \frac92 + \frac{27}6 = 4 + 9 = 13 \pmod{27} . $$
$\frac{27}6$ terimi burada sayılır ve $p = 3$'ün bir istisna olmasının nedeni budur.
:::

::: solution exr:lcdv-roots-of-unity
$\zeta \in \mathbb{Q}_p$'nin mertebesi bir $l$ asalı olsun. $l \neq p$ ise $\zeta$, mertebesi $p$ ile aralarında asal olan $p - 1$ birim kökten biridir, dolayısıyla $l$, $p - 1$'i böler ve böyle her $l$ için mertebesi $l$ olan bir eleman vardır. $l = p$ ise @cor:lcdv-p-roots, $p - 1$'in $1$'i böldüğünü söyler, dolayısıyla $p = 2$ ve $\zeta = -1$ olur.

$\mathbb{Q}_2$'de mertebesi tek sayı olan birim kökler, mertebesi $1$ olan bir grup oluşturur. Mertebesi $2$'nin bir kuvveti olan birim kökler devirli bir grup oluşturur. Bu grubun mertebesi $4$ olan bir $i$ elemanı olsaydı $-1$, $\mathbb{Q}_2$'de bir kare olurdu, oysa $-1 \not\equiv 1 \pmod 8$'dir. Demek ki $\mathbb{Q}_2$'deki bütün birim kökler $\pm1$'dir. $\mathbb{Q}_3$'te mertebesi $3$ ile aralarında asal olan iki birim kök vardır, mertebesi $3$ olan ise hiç yoktur. Demek ki yine yalnızca $\pm1$ kalır.
:::

::: solution exr:lcdv-teichmuller-sum
1. $p$ tek sayı olduğundan $-1$ sınıfının mertebesi $2$'dir. $-1 \in K$ elemanı bu sınıfta, mertebesi $p$ ile aralarında asal olan bir birim köktür, dolayısıyla $[-1] = -1$ ve $[-a] = [-1][a] = -[a]$ olur. $\mathbb{Z}_5$'te $[1] + [2] \equiv 1 + 7 = 8 \pmod{25}$ ve $[3] \equiv 18$'dir.

2. $2$'nin sınıfının $\mathbb{F}_7^\times$'teki mertebesi $3$'tür, dolayısıyla $x = [2]$, $x^2 + x + 1 = 0$ eşitliğini sağlar. Demek ki $1 + x = -x^2 = [-4] = [3]$ olur.

3. $[a]$'ya bölün ve $x = [b/a]$ olsun. $b/a$'nın mertebesi $3$ ise $x$'inki de öyledir. 2. maddedeki gibi $1 + x = -x^2 = [-(b/a)^2] = [1 + b/a]$'dır, çünkü $k$'de $1 + b/a + (b/a)^2 = 0$'dır.

Tersine, $x$ ve $y = [1 + b/a]$ birim kökleriyle $1 + x = y$ olsun. $\mathbb{Q}(x)$ cismi bir sayı cismidir ve $\mathbb{C}$'ye bir gömmesi vardır. Orada $\lvert x \rvert = \lvert 1 + x \rvert = 1$'dir. Demek ki $1 = (1 + x)(1 + \bar x) = 2 + x + \bar x$ olur, $x$'in gerçek kısmı $-\frac12$'dir ve $x$, $x \neq 1$ olan bir üçüncü birim köktür. Demek ki $x$'in mertebesi $3$'tür, $b/a$ sınıfınınki de öyledir.
:::

::: solution exr:lcdv-binomial
1. Bir $a \geq 0$ tam sayısı için $\binom an$ sayısı bir tam sayıdır. $a \mapsto \binom an$ polinom fonksiyonu $\mathbb{Z}_p$ üzerinde süreklidir, $a \geq 0$ tam sayıları $\mathbb{Z}_p$'de yoğundur ve $\mathbb{Z}_p$, $\mathbb{Q}_p$'de kapalıdır. Demek ki $\binom an \in \mathbb{Z}_p$'dir. $K$'nin karakteristiği $p$ ise bu sayının $\mathbb{F}_p \subset K$'deki görüntüsünü alıyoruz.

$x = u - 1$ olsun. Serinin terimlerinin değerlemesi en az $n$'dir, dolayısıyla seri yakınsar. $a_j \geq 0$, $a_j \to a$ olan tam sayılar olsun. Her $N$ için, $n < N$ olan $\binom{a_j}n$ sayıları $\binom an$'ye yakınsar. Demek ki büyük $j$ için $\sum_n \binom{a_j}nx^n = u^{a_j}$ ve $\sum_n \binom anx^n$ toplamları $\pi^N$ modülünde denktir. Sol taraflar $u^a$'ya yakınsar.

2. $a = \frac12$ ve $x = 5$ ile $\binom a2 = -\frac18$'dir ve $n = 3$'ten başlayarak terimler $125$'e bölünür. Demek ki $6^{1/2} \equiv 1 + \frac52 - \frac{25}8 \pmod{125}$ olur. $125$ modülünde $\frac52 = 5 \cdot 63 \equiv 65$ ve $\frac18 \equiv 47$'dir, dolayısıyla $-\frac{25}8 \equiv -1175 \equiv 75$ olur. Toplam $141 \equiv 16$'dır. Gerçekten, $16^2 = 256 \equiv 6 \pmod{125}$'tir.
:::

::: solution exr:lcdv-finite-index
$H \subseteq U_K$'nin indeksi $m$ olsun. O zaman bütün $u \in U_K$ için $u^m \in H$'dir. @prop:lhen-powers gereğince $\lvert u - 1 \rvert < \lvert m \rvert^2$ olan her $u$, $\lvert v - 1 \rvert < \lvert m \rvert \leq 1$ ile $v^m$'dir, dolayısıyla $v$ bir birimdir. Demek ki $H$ bir $U_K^{(n)}$'yi içerir ve açıktır. İndeksi $m$ olan $H \subseteq K^\times$ için $K^{\times m} \subseteq H$'dir ve $K^{\times m}$ açıktır.
:::

::: solution exr:lcdv-finite-index-p
$V$, $U_K^{(1)}$'in $p$-inci kuvvetler grubuna göre bölüm grubu olsun. @thm:lcdv-units-p gereğince $\mathbb{F}_p$'nin sonsuz sayıda kopyasının bir çarpımıdır, dolayısıyla $\mathbb{F}_p$ üzerinde sonsuz boyutlu bir vektör uzayıdır. Sıfırdan farklı her $V \to \mathbb{F}_p$ doğrusal dönüşümünün çekirdeğinin indeksi $p$'dir. Bir doğrusal dönüşüm bir taban üzerinde herhangi değerleri alabilir, dolayısıyla sayılamaz çoklukta doğrusal dönüşüm vardır. Her çekirdek yalnızca $p - 1$ tane sıfırdan farklı dönüşüme aittir, dolayısıyla $U_K^{(1)}$'de indeksi $p$ olan sayılamaz çoklukta alt grup vardır.

Açık bir alt grup bir $U_K^{(n)}$'yi içerir. Sonlu $U_K^{(1)}/U_K^{(n)}$ grubunun sonlu sayıda alt grubu vardır. Demek ki yalnızca sayılabilir çoklukta açık alt grup vardır. Demek ki indeksi $p$ olan alt grupların en az biri açık değildir.
:::

::: solution exr:lcdv-iwasawa-log
1. $v_K(x) = n$ olmak üzere $x \in K^\times$ ve $M = e_K(q - 1)$ olsun. $x^{e_K}p^{-n}$ elemanı bir birimdir, dolayısıyla $u = x^Mp^{-n(q - 1)}$ bir esas birimdir. $\log_\lambda$ varsa $M\log_\lambda(x) = n(q - 1)\lambda + \log u$ olur. Demek ki böyle en çok bir dönüşüm vardır ve o şudur:
$$ \log_\lambda(x) = \frac{n(q - 1)\lambda + \log(x^Mp^{-n(q - 1)})}M . $$
Bu formül bir homomorfizma tanımlar, çünkü $x \mapsto n$ ve $\log$ birer homomorfizmadır. $x \in U_K^{(1)}$ için $\frac1M\log(x^M) = \log x$ verir. $x = p$ için $n = e_K$ ve $u = p^Mp^{-M} = 1$'dir ve değer $\lambda$'dır.

2. $\log_0(x) = 0$, $u$'nun bir birim kök olması demektir. Demek ki $x$'in bir pozitif kuvveti $p$'nin bir kuvvetidir. Tersine, $s \geq 1$ ile $x^s = p^r$, $s\log_0(x) = r\log_0(p) = 0$ verir. Demek ki çekirdek, bir pozitif kuvveti $p^{\mathbb{Z}}$'de olan $x$'lerden oluşur.

3. $\log_0(10) = \log_0(2) = \frac14\log 16$'dır. $x = 15$ ile $\log 16 \equiv 15 - \frac{225}2 \pmod{125}$'tir, çünkü üçüncü terim $\frac{15^3}3 = 1125$ ve sonrakilerin hepsi $125$'e bölünür. $25$ modülünde bu, $15$'tir. Demek ki $\log_0(10) \equiv \frac{15}4 \equiv 15 \cdot 19 = 285 \equiv 10 \pmod{25}$ olur.
:::

::: solution exr:lcdv-degree-p
1. Eisenstein ölçütünün ispatı $\mathbb{Z}_p$ üzerinde işler. $g$, $\mathbb{Z}_p$ üzerinde derecesi $n \geq 1$ olan monik bir polinom olsun; öteki bütün katsayıları $p$'ye bölünsün ve sabit terimi $p^2$'ye bölünmesin. Derecesi pozitif olan monik çarpanlarla $\mathbb{Q}_p$ üzerinde $g = g_1g_2$ ise, çarpımsal Gauss normu (@thm:labs-gauss-norm) gereğince çarpanların katsayıları $\mathbb{Z}_p$'dedir. $p$ modülünde iki çarpan da $x$'in bir kuvvetidir. Demek ki iki sabit terim de $p$'ye bölünür ve çarpımları $p^2$'ye bölünür. Bu bir çelişkidir. $x^p - p$ polinomu bu biçimdedir. $\alpha$ için $\alpha - 1$'in polinomunu alın; bu şudur:
$$ (y + 1)^p - 1 - p = y^p + \sum_{i = 1}^{p - 1} \binom piy^i - p . $$

2. $\mathbb{Q}_p$ üzerinde bir izomorfizma $\beta$'yı, $p$'nin $\mathbb{Q}_p(\alpha)$'daki bir $p$-inci köküne götürür. Demek ki $\beta \in \mathbb{Q}_p(\alpha)$ olduğunu varsayıyoruz. $\zeta$'nın mertebesi $p$ olsun, $F = \mathbb{Q}_p(\zeta)$ ve $r = [F : \mathbb{Q}_p]$ olsun. $F$'nin Galois grubu $\mathbb{F}_p^\times$'in içine gömülür, dolayısıyla $r$, $p - 1$'i böler. $L = F(\alpha)$'nın $\mathbb{Q}_p$ üzerindeki derecesi $p$'ye ve $r$'ye bölünür ve en çok $pr$'dir. Demek ki $[L : F] = p$'dir ve $L$, $F$'nin derecesi $p$ olan ve $\beta$'yı içeren bir Galois genişlemesidir. $\sigma$, $\sigma(\alpha) = \zeta\alpha$ olan otomorfizma olsun. O zaman bir $j$ için $\sigma(\beta) = \zeta^j\beta$'dır, dolayısıyla $c = \beta\alpha^{-j}$, $\sigma$ altında sabittir ve $F$'dedir. Onun $p$-inci kuvveti $c^p = p(1 + p)^{-j}$'dir. $F$'den $\mathbb{Q}_p$'ye norm şunu verir:
$$ N(c)^p = p^r(1 + p)^{-jr} . $$
Sol tarafın değerlemesi $p$'ye bölünür, sağ tarafınki ise $r \geq 1$ olmak üzere $r < p$'dir. Bu bir çelişkidir.
:::

::: solution exr:lcdv-gaussian-units
1. @ex:lcdv-gaussian gereğince $e_K = 2$ ve $f = 1$'dir, dolayısıyla $q = 2$, $d = 2$ ve $U_K = U_K^{(1)}$ olur. $i$ elemanının mertebesi $4$'tür. Mertebesi $8$ olan bir eleman $x^4 + 1$'in bir kökü olurdu. $x = y + 1$ ile bu, Eisenstein'ın akıl yürütmesi (@exr:lcdv-degree-p) gereğince $\mathbb{Q}_2$ üzerinde indirgenemez olan $y^4 + 4y^3 + 6y^2 + 4y + 2$'dir. Demek ki elemanın $\mathbb{Q}_2$ üzerindeki derecesi $4$ olurdu, oysa $K$'nin derecesi $2$'dir. Şimdi @thm:lcdv-units-zero teoremini kullanın.

2. $\mu_2(K) = \{\pm1\}$ ve $\lvert 2 \rvert_K = \frac14$'tür. İndeks $2 \cdot 4 = 8$'dir. @prop:lhen-powers gereğince $v_K(u - 1) > 2v_K(2) = 4$ olan her $u$ bir karedir.

3. Kritik düzey $\frac e{p - 1} = 2$'dir. @lem:lcdv-p-power gereğince düzeyi $1$ olan bir birimin karesinin düzeyi $2$'dir. Düzeyi $2$ olan bir birimin karesinin düzeyi en az $5$'tir, çünkü $a^2 + ca = a^2 + a$, $\mathbb{F}_2$ üzerinde $0$'dır. Düzeyi $n \geq 3$ olan bir birimin karesinin düzeyi $n + 2 \geq 5$'tir. Demek ki bir karenin düzeyi $2$ ya da en az $5$'tir.

$i$ ve $2 + i$ birimlerinin düzeyi $1$'dir, çünkü $i - 1 = i\pi$ ve $2 + i - 1 = \pi$'dir. $i(2 + i) = -1 + 2i$ çarpımının düzeyi $3$'tür, çünkü $-2 + 2i = 2i(1 + i) = \pi^3$'tür. $5 = 1 + 4$ sayısının düzeyi $4$'tür. Düzeyi $4$ olan bir çarpan daha düşük bir düzeyi değiştirmez. Demek ki $i, 2 + i, 5$ elemanlarından bazılarının yedi çarpımının düzeyleri $1, 1, 3, 4, 1, 1, 3$'tür ve hiçbiri bir kare değildir. Demek ki üç eleman, kareler modülünde $8$ elemanı olan $U_K$'nin bu modüldeki bir tabanıdır.

$\mathbb{Z}_2$-modül $U_K$ ayrılmıştır, çünkü $u^{2^n} \to 1$ düzgün olarak yakınsar. $\mathbb{Z}_2$ halkası için @lem:lcdv-generators gereğince $i, 2 + i, 5$ elemanları onu üretir. $U_K$'nin burulmasına göre bölüm modülü serbesttir, rankı $2$'dir ve $2 + i$ ile $5$ tarafından üretilir, dolayısıyla bunlar orada bir tabandır. $i^a(2 + i)^b5^c = 1$ ise $b = c = 0$ ve sonra $a = 0$ olur.
:::

::: solution exr:lcdv-other-coefficient-field
1. $\varphi$, $g(s) \in \mathbb{Q}[s]$'yi $g(s + t) \in k[[t]]$'ye götürsün. $g \neq 0$ için sabit terim $g(s) \neq 0$'dır, dolayısıyla $g(s + t)$ bir birimdir. Demek ki $\varphi$, görüntüsü $\mathbb{Q}(s + t)$ olan bir $k \to k[[t]]$ cisim homomorfizmasına genişler. $\varphi(a)$'nın sınıfı $a$'dır. Demek ki görüntü bir katsayı cismidir ve sabit olmayan $s + t$'yi içerir.

2. $k_0$, $s: k \to k_0$ ile bir katsayı cismi olsun, $a \in k$ olsun ve $g$ onun $\mathbb{Q}$ üzerindeki minimal polinomu olsun. $s$ izomorfizması $\mathbb{Q}$ üzerinde birim dönüşümdür, dolayısıyla $g(s(a)) = 0$ olur. $a$ sabiti, $g$'nin aynı sınıftaki bir köküdür. Bu kök $t$ modülünde basittir. @prop:lhen-newton önermesindeki biriciklik gereğince $s(a) = a$'dır.
:::

::: solution exr:lcdv-leopoldt
1. Her $U_{F_v}/U_v^{(1)}$ sonlu bir gruptur ve $p$'nin üstünde en çok iki yer vardır. Demek ki $E_1$, $E$'den sonlu bir gruba giden bir homomorfizmanın çekirdeğidir.

2. Gerçek $F$ cismindeki birim kökler $\pm1$'dir, dolayısıyla $\varepsilon$ bir birim kök değildir ve $F_v$'deki görüntüsü de değildir. @thm:lcdv-log-exp teoreminin 3. maddesi gereğince $\log\varepsilon \neq 0$'dır. Dirichlet teoremi (@thm:unth-dirichlet) gereğince $E$ grubunun rankı $1$'dir, dolayısıyla $E_1$, $\{\pm1\}$'in bir alt grubu ile, bir $\varepsilon_0 \neq \pm1$ için, $\varepsilon_0^{\mathbb{Z}}$'nin çarpımıdır. $\mathbb{Z}_p$'den $U_v^{(1)}$'lerin çarpımına giden $a \mapsto \varepsilon_0^a$ dönüşümü süreklidir ve görüntüsü kompakttır. Demek ki bu görüntü $\varepsilon_0^{\mathbb{Z}}$'nin kapanışıdır. Dönüşüm birebirdir, çünkü $\log(\varepsilon_0^a) = a\log\varepsilon_0$'dır. Demek ki $E_1$'in kapanışının rankı $1$'dir.

3. $\varepsilon_1, \varepsilon_2$, $E_1$'in sonlu indeksli bir alt grubunu üretsin. Şu gerekir: $a, b \in \mathbb{Z}_p$ ise ve bütün $v \mid p$'ler için $U_v^{(1)}$'de $\varepsilon_1^a\varepsilon_2^b = 1$ ise $a = b = 0$'dır. $a, b$ tam sayıları için bu doğrudur, çünkü $F$, $F_v$'ye gömülür. $a, b \in \mathbb{Z}_p$ için $\varepsilon_1^a\varepsilon_2^b$ elemanı genel olarak $F$'de değildir ve $F$'nin birimleri hakkında hiçbir şey söylemez. $(\log\varepsilon_i)_v$ vektörlerinin $\mathbb{Q}_p$ üzerinde bağımsız olduğu gösterilmelidir. $F$, $\mathbb{Q}$'nun değişmeli bir genişlemesiyse sanı, Baker'ın logaritmalar üzerine teoreminin $p$-adik bir biçimi gereğince bilinmektedir [@washington1997, Bölüm 5]. Genel durumda, Aralık 2026 itibarıyla, hakemli bir ispat bilinmemektedir. OpenAI'ın 8 Aralık 2026 tarihli bir ön baskısı, sanıyı her sayı cismi ve her asal için iddia eder [@openai2026r] ve bu cevap onu kullanmaz.
:::

::: solution exr:lcdv-compute-index
$p$'ye ve $K$'nin karakteristiğine, karakteristik $0$ için ayrıca $d$'ye, $q$'ya ve mertebesi $p$'nin bir kuvveti olan birim köklerin grubunun $p^r$ mertebesine gereksinim vardır. O zaman $\lvert \mu_m(K) \rvert = \gcd(m, (q - 1)p^r)$'dir ve indeks $m\lvert \mu_m(K) \rvert p^{dv_p(m)}$'dir. $\mathbb{Q}_2(i)$ için $q = 2$ ve $2^r = 4$'tür. $\mathbb{Q}_2(\sqrt5)$ için $q = 4$ ve $2^r = 2$'dir. $\mathbb{Q}_3(\sqrt{-3})$ ve $\mathbb{Q}_3(\sqrt3)$ için $q = 3$'tür ve $3^r$ sırasıyla $3$ ve $1$'dir.

| $K$ | $m = 2$ | $3$ | $4$ | $5$ | $6$ |
| --- | --- | --- | --- | --- | --- |
| $\mathbb{Q}_2$ | $8$ | $3$ | $32$ | $5$ | $24$ |
| $\mathbb{Q}_3$ | $4$ | $9$ | $8$ | $5$ | $36$ |
| $\mathbb{Q}_5$ | $4$ | $3$ | $16$ | $25$ | $12$ |
| $\mathbb{Q}_7$ | $4$ | $9$ | $8$ | $5$ | $36$ |
| $\mathbb{Q}_2(i)$ | $16$ | $3$ | $256$ | $5$ | $48$ |
| $\mathbb{Q}_2(\sqrt5)$ | $16$ | $9$ | $128$ | $5$ | $144$ |
| $\mathbb{Q}_3(\sqrt{-3})$ | $4$ | $81$ | $8$ | $5$ | $324$ |
| $\mathbb{Q}_3(\sqrt3)$ | $4$ | $27$ | $8$ | $5$ | $108$ |
| $\mathbb{F}_4((t))$ | $\infty$ | $9$ | $\infty$ | $5$ | $\infty$ |
| $\mathbb{F}_9((t))$ | $4$ | $\infty$ | $16$ | $5$ | $\infty$ |

@prop:lhen-powers gereğince, $N \geq 2v_p(m) + 1$ ise $1 + p^N\mathbb{Z}_p$'nin tamamı $m$-inci kuvvetlerden oluşur. Demek ki bu $N$ ile $p^N$ modülünde bir sayım bir ispattır. `examples/T5/units` içindeki `CountIndex` fonksiyonu bunu yapar.
:::

::: solution exr:lcdv-lean-dvr
```lean
import Mathlib.NumberTheory.Padics.PadicIntegers
import Mathlib.RingTheory.DiscreteValuationRing.Basic

theorem eq_unit_mul_pow {p : ℕ} [Fact p.Prime] {x : ℤ_[p]} (hx : x ≠ 0) :
    ∃ (n : ℕ) (u : ℤ_[p]ˣ), x = u * (p : ℤ_[p]) ^ n :=
  ⟨x.valuation, PadicInt.unitCoeff hx, PadicInt.unitCoeff_spec hx⟩

theorem padicInt_isDVR (p : ℕ) [Fact p.Prime] :
    IsDiscreteValuationRing ℤ_[p] := by
  apply IsDiscreteValuationRing.ofHasUnitMulPowIrreducibleFactorization
  refine ⟨p, PadicInt.irreducible_p, fun {x} hx => ?_⟩
  obtain ⟨n, u, h⟩ := eq_unit_mul_pow hx
  exact ⟨n, u, by rw [h, mul_comm]⟩
```
`PadicInt.unitCoeff_spec` lemması $x$'i $p$'nin doğru kuvvetine böler. İkinci teorem, tek bir indirgenemez elemanla verilen tanımdır: her $x \neq 0$, $p$'nin bir kuvveti ile bir birimin çarpımıdır.
:::
