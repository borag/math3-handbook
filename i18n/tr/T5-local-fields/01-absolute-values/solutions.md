---
title: "Çözümler"
source: content/T5-local-fields/01-absolute-values/solutions.md
source_hash: "3b6827c2"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:labs-opening
1. Mertebeler $0$'da $1$, $i$'de ve $-i$'de $-1$'dir ve $\operatorname{ord}_\infty = 2 - 1 = 1$'dir. Toplam $1 - 1 - 1 + 1 = 0$'dır.
2. Gerçek noktalardaki bütün mertebeler $0$, sonsuzdaki mertebe $2$'dir. Demek ki toplam $2$'dir. $t^2 + 1$ indirgenemez polinomunun yeri eksiktir. Oradaki mertebe $-1$'dir ve derecesi olan $2$ ağırlığıyla sayılır.
3. $x = \pm\frac83$. Bir rasyonel sayıyı, asallardaki mertebeleri işaret farkıyla belirler, dolayısıyla böyle iki sayı vardır.
:::

::: answer chk:labs-definition
1. Örneğin $n$, $f$'nin $t = 0$'daki mertebesi olmak üzere $\lvert f \rvert = 2^{-n}$. $\mathbb{F}_2(t)$ cismi $\mathbb{F}_2$ üzerinde cebirsel değildir, çünkü $t$ aşkındır.
2. Evet, çünkü $\lvert 2 \rvert > 1$'dir. @prop:labs-characteristic-p önermesinin 3. maddesi gereğince $\lvert 2 \rvert = 2^s = \frac32$'dir, dolayısıyla $s = \log_2\frac32 = 0.58\dots$ ve $\lvert 3 \rvert = 3^s = 1.90\dots$ olur.
3. Arşimetçi bir mutlak değer için $\lvert 3 \rvert = 3^s > 1$'dir. Demek ki bu mutlak değer Arşimetçi değildir ve $\mathbb{Q}$ üzerinde aşikâr değildir. @thm:padl-ostrowski gereğince $\mathbb{Q}$ üzerinde $\lvert x \rvert_3$'ün bir kuvvetidir. Dolayısıyla $\lvert 2 \rvert = 1$, $\lvert 6 \rvert = \frac12$ ve $\lvert \frac59 \rvert = 4$'tür. $K$'nin karakteristiği $p$ ise $\lvert 3 \rvert$, $0$ ya da $1$'dir, dolayısıyla bu durum ortaya çıkmaz.
:::

::: answer chk:labs-geometry
1. $10 - 1 = 9$ farkının büyüklüğü $\frac19$'dur, dolayısıyla $D(1, \frac19) = D(10, \frac19)$ olur. $\lvert 4 - 1 \rvert_3 = \frac13$ olduğundan bu disk $D(4, \frac13) = D(1, \frac13)$'ün içindedir. $\lvert 5 - 4 \rvert_3 = 1$ olduğundan $D(5, \frac13)$ diski $D(4, \frac13)$'ten, dolayısıyla küçük diskten de ayrıktır.
2. Beş. Bir noktayı $0$'a taşıyoruz. O zaman bütün noktalar $\mathbb{Z}_5$'tedir ve $1$ uzaklığı, $5$ modülünde farklı sınıflar demektir. $0, 1, 2, 3, 4$ noktaları sınıra ulaşır.
3. En büyük iki büyüklük eşittir, dolayısıyla $\lvert x_3 \rvert = 5$'tir.
:::

::: answer chk:labs-valuation
1. Değerlemeler $2$, $-2$ ve $0$'dır. Demek ki $\frac95$, $\mathfrak{m}_K$'dedir, $\frac59$, $\mathcal{O}_K$'de değildir ve $\frac{10}{7}$ bir birimdir. $10 \equiv 1$ ve $7 \equiv 1 \pmod 3$ olduğundan onun sınıfı $1$'dir.
2. Hayır. Ayrıksa her iki sayı da tek bir sayının kuvvetleridir, dolayısıyla bazı $m, n \geq 1$ tam sayıları için $2^m = 3^n$ olur. Bu yanlıştır. @prop:labs-value-group gereğince değer grubu yoğundur.
3. İki mutlak değer denktir, dolayısıyla değerleme halkaları aynıdır: $5 \nmid b$ olan $\frac ab$ kesirleri. Normalleştirilmiş değerleme ikisi için de $v_5$'tir.
:::

::: answer chk:labs-approximation
1. Örneğin $a = \frac{10}{21}$. Büyüklükleri $3$, $\frac12$, $\frac15$ ve $\frac{10}{21}$'dir.
2. Evet. @thm:labs-weak-approximation teoreminde $a_1 = \frac18$, $a_2 = 9$, $a_\infty = 100$ ve $\varepsilon = 10^{-6}$ alıyoruz. O zaman $\lvert x - \frac18 \rvert_2 < 8 = \lvert \frac18 \rvert_2$'dir, dolayısıyla @eq:padl-isosceles gereğince $\lvert x \rvert_2 = 8$ olur. Aynı biçimde $\lvert x - 9 \rvert_3 < \frac19$, $\lvert x \rvert_3 = \frac19$ verir.
3. $n = 1$ için; orada büyüklüğü $1$'den büyük olan bir eleman gerekir. Bir de $n = 2$ için kullandığımız @prop:padl-equivalent önermesinde. Birinci mutlak değer aşikârsa ve ikincisi değilse o önerme yanlıştır, çünkü o zaman 3. madde geçerlidir, 1. madde ise değildir.
:::

::: answer chk:labs-rational-functions
1. $t^2 + 1 = (t + 1)^2$'dir ve $t^3 + t^2 + 1$ indirgenemezdir. Mertebeler $t + 1$'de $2$, $t^3 + t^2 + 1$'de $-1$ ve $\infty$'da $3 - 2 = 1$'dir. Dereceler ağırlık olarak alındığında toplam $2 - 3 + 1 = 0$'dır.
2. Derece $1$: $t$, $t + 1$, $t + 2$ ve $\infty$, demek ki dört. Derece $2$: $9$ monik polinom vardır ve bunların $6$'sı iki doğrusal polinomun çarpımıdır. Demek ki üçü indirgenemezdir: $t^2 + 1$, $t^2 + t + 2$ ve $t^2 + 2t + 2$.
3. $t - a$ için ve $\infty$ için derece $1$, kalan sınıfı cismi $\mathbb{R}$'dir. $b^2 < 4c$ olan $t^2 + bt + c$ için derece $2$, kalan sınıfı cismi $\mathbb{C}$'dir.
:::

::: answer chk:labs-gauss-norm
1. Terimlerin büyüklükleri $\frac{r^3}{2}$, $r$ ve $\frac14$'tür. Norm $r = \frac14$ için $\frac14$, $r = 1$ için $1$ ve $r = 4$ için $32$'dir.
2. $x$ ve $4$'ün eşit olduğu $r = \frac14$ için ve $\frac{r^3}{2} = r$ olan $r = \sqrt 2$ için.
3. Güçlü üçgen eşitsizliği geçersizdir: bir toplamın büyüklüğü, terimlerinin en büyük büyüklüğünü aşabilir. $g = h = x + 1$ için $gh = x^2 + 2x + 1$'dir ve en büyük katsayısı $2$'dir, ama normların çarpımı $1$'dir.
:::

::: answer chk:labs-archimedean
1. $0 < s \leq 1$ için. $s > 1$ için üçgen eşitsizliği $1 + 1$'de geçersizdir, çünkü $2^s > 2$'dir.
2. Yalnızca $z = 3$'te, çünkü $f(z) = \lvert 9 - 3(z + \bar z) + z\bar z \rvert = \lvert 3 - z \rvert^2$'dir.
3. $\mathbb{Q}(i)$ cismi tam değildir. Tamlaması $\mathbb{C}$'dir.
:::

::: answer chk:labs-computing
1. $e \equiv c \pmod M$ olsun. O zaman $\frac le \equiv nc^{-1} \pmod M$ olur ve bu, $c \not\equiv 1$ ise ve $n$, $M$ ile aralarında asalsa $n$ değildir. Bu, $l \equiv nc \pmod M$ ile onarılabilir.
2. $d = 1$, $M = 3$, $n = 1$ ve $\varepsilon = \frac12$'dir. Demek ki $j = 1$ ve $e = 4$'tür. $40$'a en yakın $l \equiv 1 \pmod 3$ sayısı $40$'tır. Cevap $x = \frac{40}{4} = 10$'dur ve $10 - 1 = 9$'un büyüklüğü $\frac19 \leq \frac13$'tür.
3. $q$ geriye kalanı bölüyorsa ve derecesi daha küçük olan polinomların bir çarpımıysa böyle bir çarpan da geriye kalanı böler. Ama derecesi daha küçük olan bütün çarpanlar daha önce çıkarılmıştır.
:::

## Alıştırmalar

::: solution exr:labs-orders
$\frac{t^3 + 1}{t^2 + t} = \frac{(t + 1)(t^2 - t + 1)}{t(t + 1)} = \frac{t^2 - t + 1}{t}$'dir. Demek ki üç durumun hepsinde $\operatorname{ord}_t = -1$ ve $\operatorname{ord}_\infty = 1 - 2 = -1$'dir.

$\mathbb{Q}$ üzerinde $t^2 - t + 1$ polinomunun sıfırı yoktur, $\mathbb{F}_2$ üzerinde ise bu polinom $t^2 + t + 1$'dir. Her iki durumda da indirgenemezdir, oradaki mertebe $1$'dir ve toplam $2 - 1 - 1 = 0$'dır. $\mathbb{F}_3$ üzerinde $t^2 + 2t + 1 = (t + 1)^2$'dir. Demek ki $t + 1$'deki mertebe $2$'dir ve toplam yine $2 - 1 - 1 = 0$'dır. Öteki bütün mertebeler $0$'dır.
:::

::: solution exr:labs-sizes
$\lvert x \rvert_\infty = \frac{12}{35}$, $\lvert x \rvert_2 = \frac14$, $\lvert x \rvert_3 = \frac13$, $\lvert x \rvert_5 = 5$, $\lvert x \rvert_7 = 7$'dir ve ötekilerin hepsi $1$'dir. $y$'nin $\infty$'daki ve $5$ dışındaki bütün asallardaki büyüklükleri aynı olsun. Çarpım formülü gereğince $5$'teki büyüklüğü de aynıdır. Demek ki $\frac yx$'in büyüklüğü her asalda $1$'dir ve $y = \pm\frac{12}{35}$ olur.
:::

::: solution exr:labs-triples
1. Hayır. En uzun iki kenar eşit olmak zorundadır.
2. Evet, örneğin $0$, $25$ ve $\frac15$. Farklar, büyüklüğü $\frac{1}{25}$ olan $25$ ile büyüklüğü $5$ olan $\frac15$ ve $\frac15 - 25$'tir.
3. Hayır. $\mathbb{Q}_5$'teki bütün uzaklıklar $5$'in kuvvetleridir.
:::

::: solution exr:labs-gauss-three
Terimlerin büyüklükleri $\frac{r^2}{9}$, $\frac r3$ ve $1$'dir. Normlar $r = 1$ için $1$, $r = 3$ için $1$ ve $r = 9$ için $9$'dur. $r = 3$'te üç terimin de büyüklüğü $1$'dir. $r < 3$ için $1$ terimi, $r > 3$ için $9x^2$ terimi ötekilerden büyüktür. Demek ki bir sıfırın büyüklüğü $3$'tür.
:::

::: solution exr:labs-restriction
$\mathbb{Q}$'ya kısıtlama aşikâr değilse @thm:padl-ostrowski gereğince $\lvert x \rvert_\infty$'un ya da $\lvert x \rvert_p$'nin bir kuvvetidir. Birincisi olanaklı değildir, çünkü $\lvert 2 \rvert \leq 1$'dir. $k$ kalan sınıfı cismi olsun. Kısıtlama aşikârsa sıfırdan farklı bütün tam sayıların büyüklüğü $1$'dir ve bunlar $k$'de $0$ değildir. Demek ki $k$'nin karakteristiği $0$'dır. Kısıtlama $\lvert x \rvert_p$'nin bir kuvvetiyse $\lvert p \rvert < 1$'dir, dolayısıyla $k$'de $p = 0$'dır ve $k$'nin karakteristiği $p$'dir.
:::

::: solution exr:labs-no-boundary
@prop:labs-discs gereğince her $A$ diski açık ve kapalıdır. Sınır, $A$'nın kapanışından $A$'nın içi çıkarıldığında kalandır. İkisi de $A$'dır, dolayısıyla sınır boştur.

Çember, $D(0, 1)$'den $D^{-}(0, 1)$ çıkarıldığında kalandır. Açık ve kapalı bir küme ile böyle bir kümenin tümleyeninin kesişimidir, dolayısıyla açık ve kapalıdır. Bir disk değildir. Aralarındaki uzaklık $1$ olan $1$ ve $2$'yi içerir. İkisini de içeren bir diskin bir merkezi $1$'dir ve bu disk $1$'e uzaklığı $1$ olan bütün noktaları içerir, dolayısıyla $0$'ı da içerir. Ama $0$ çemberin üzerinde değildir.
:::

::: solution exr:labs-algebraic-trivial
Tam sayıların büyüklüğü en çok $1$'dir, dolayısıyla mutlak değer her iki durumda da Arşimetçi değildir. Her $f \in k(t)$, $g, h \in k(t^2)$ ile $f = g + ht$'dir. $\lvert t \rvert^2 = \lvert t^2 \rvert = 1$ olduğundan $\lvert f \rvert \leq 1$ elde ederiz. $f \neq 0$ için aynısı $f^{-1}$ için de geçerlidir, dolayısıyla $\lvert f \rvert = 1$ olur.

Genel olarak, bir $x \in L$ için $\lvert x \rvert > 1$ olduğunu varsayın. $a_i \in K$ ile bir $x^n + a_{n - 1}x^{n - 1} + \dots + a_0 = 0$ denklemi vardır. Terimlerin büyüklükleri $\lvert x \rvert^n$ ve $i < n$ için en çok $\lvert x \rvert^i$'dir. Demek ki tam olarak bir terim en büyüktür ve toplam $0$ olamaz. Dolayısıyla bütün $x \in L$ için $\lvert x \rvert \leq 1$'dir. $x \neq 0$ için aynısı $x^{-1}$ için de geçerlidir.
:::

::: solution exr:labs-switch
1. $\lvert x \rvert < 1$ için $x^n \to 0$'dır, dolayısıyla limit $1$'dir. $\lvert x \rvert > 1$ için $1 + x^n$'nin büyüklüğü sonsuza ıraksar, dolayısıyla limit $0$'dır.
2. $\frac{1}{1 + x^n} - 1 = -\frac{x^n}{1 + x^n}$'dir. $\lvert x^n \rvert < 1$ olduğundan paydanın büyüklüğü $1$'dir. Demek ki uzaklık $\lvert x \rvert^n$'dir.
3. $2$'nin $5$ modülündeki kuvvetleri $1, 2, 4, 3$'tür ve böyle devam eder. $n \equiv 2 \pmod 4$ için $1 + 2^n$ sayısı $5$'e bölünür, dolayısıyla tersinin büyüklüğü en az $5$'tir. Öteki bütün $n$'ler için tersin büyüklüğü $1$'dir. Birinci türden bir terim ile ikinci türden bir terim arasındaki uzaklık en az $5$'tir. Demek ki bu bir Cauchy dizisi değildir.
:::

::: solution exr:labs-by-hand
$M = 20$'dir ve $11 \equiv 3 \pmod 4$ ve $11 \equiv 1 \pmod 5$ olduğundan sınıf $11$'dir. $e = 201 = 1 + 10 \cdot 20$ ile, $l \equiv 11 \pmod{20}$ olan $\frac{l}{201}$ kesirlerinin arasındaki uzaklık $0.1$'den küçüktür. $201 \cdot 1.4142 = 284.3$'e yakın bir $l$ gerekir, dolayısıyla $l = 291$'dir. Cevap, $0.034$ hatayla, $x = \frac{291}{201} = \frac{97}{67} = 1.4477\dots$'dir.

Kontrol: $97 - 3 \cdot 67 = -104 = -8 \cdot 13$ ve $97 - 67 = 30 = 5 \cdot 6$.
:::

::: solution exr:labs-no-pole
$f \neq 0$ ve aralarında asal $g$ ve $h$ ile $f = \frac gh$ olsun. $h$'nin bir indirgenemez $P$ çarpanı $\operatorname{ord}_P(f) < 0$ verir. Demek ki $h$ sabittir ve $f$ bir polinomdur. O zaman $\operatorname{ord}_\infty(f) = -\deg f \geq 0$'dır, dolayısıyla $\deg f = 0$ ve $f \in k$ olur.

Bütün $p$'ler için $\lvert x \rvert_p \leq 1$ olan bir rasyonel sayı bir tam sayıdır. $\lvert x \rvert_\infty \leq 1$ ile bu sayı $0$, $1$ ya da $-1$'dir.
:::

::: solution exr:labs-all-values
$k$ bir cisim, $A$ da gerçek $\gamma \geq 0$ ve $a_\gamma \in k$ ile $f = \sum_\gamma a_\gamma t^\gamma$ sonlu toplamlarının kümesi olsun. $t^\gamma t^\delta = t^{\gamma + \delta}$ ile bu, değişmeli bir halkadır. $f \neq 0$ için $v(f)$, $a_\gamma \neq 0$ olan en küçük $\gamma$ olsun.

$f$ ve $g$ sıfırdan farklı, en düşük terimleri $at^\gamma$ ve $bt^\delta$ olsun. $fg$'de terimlerin öteki bütün çarpımlarının üssü daha büyüktür, dolayısıyla $fg$'nin en düşük terimi $abt^{\gamma + \delta} \neq 0$'dır. Demek ki $A$ bir tamlık bölgesidir ve $v(fg) = v(f) + v(g)$'dir. $v(f + g) \geq \min(v(f), v(g))$ kuralı üslerden okunabilir.

$K$ kesirler cismi ve $v(\frac fg) = v(f) - v(g)$ olsun. Bu, çarpım kuralı gereğince iyi tanımlıdır. Ortak paydalı iki kesir için toplam kuralı $A$'daki kuraldan çıkar. Demek ki $\lvert x \rvert = e^{-v(x)}$, $K$ üzerinde Arşimetçi olmayan bir mutlak değerdir. $t^\gamma$ ve $t^{-\gamma}$ elemanlarının büyüklükleri $e^{-\gamma}$ ve $e^{\gamma}$'dır, dolayısıyla bütün pozitif gerçek sayılar ortaya çıkar.
:::

::: solution exr:labs-free-radius
$a_ix^i$ ve $a_jx^j$, $i < j$ olan sıfırdan farklı terimler olsun. $r$ için büyüklükleri eşitse $r^{j - i} = \lvert \frac{a_i}{a_j} \rvert$ olur, bu ise varsayıma aykırıdır. Demek ki her $g \neq 0$ polinomunda tam olarak bir terim en büyüktür ve $a \in K^\times$ ve $u \in K(x)$, $\lVert u \rVert_r < 1$ ile $g = ax^i(1 + u)$ olur.

$\lVert f \rVert_r = 1$ olan bir $f \in K(x)$ alalım. O zaman $c \in K^\times$, $n \in \mathbb{Z}$, $\lVert u \rVert_r < 1$ ve $\lVert u' \rVert_r < 1$ ile $f = cx^n\frac{1 + u}{1 + u'}$ olur. Demek ki $\lvert c \rvert r^n = 1$'dir ve varsayım $n = 0$ ve $\lvert c \rvert = 1$ verir. Şimdi
$$ f - c = c\,\frac{u - u'}{1 + u'} $$
elemanının normu $1$'den küçüktür. Demek ki $f$'nin sınıfı $c$'nin sınıfıdır ve kalan sınıfı cismi $k$'dir.

$r = 1$ için kalan sınıfı cismi $k$'den $k(\bar x)$'e büyür, değer grubu ise aynı kalır. Burada kalan sınıfı cismi aynı kalır. Değer grubu büyür, çünkü artık $r$'yi ve onun bütün kuvvetlerini içerir.
:::

::: solution exr:labs-exponents
1. Bir $p$ asalı için $x = p$ alıyoruz. Yalnızca $p$ ve $\infty$ yerlerindeki büyüklük $1$'den farklıdır ve $p^{-s_p}p^{s_\infty} = 1$'dir. Demek ki her $p$ için $s_p = s_\infty$ olur.
2. $w \in S$ olsun. $w$ yeri aşikâr değildir, dolayısıyla $\lvert a \rvert_w > 1$ olan bir $a \in K$ vardır. @thm:labs-weak-approximation gereğince $K$'de, $w$'de $a$'ya ve $S$'nin öteki yerlerinde $1$'e yakınsayan bir $(x_n)$ dizisi vardır. $\bigl\lvert \lvert x \rvert_v - \lvert y \rvert_v \bigr\rvert_\infty \leq \lvert x - y \rvert_v$ olduğundan büyüklükler de yakınsar. Demek ki $x_n$ için çarpım $\lvert a \rvert_w^{s_w}$'ye yakınsar. $s_w \neq 0$ olduğundan bu $1$ değildir. Dolayısıyla büyük $n$ için $x_n$'nin çarpımı $1$ değildir.
:::

::: solution exr:labs-sqrt-two
@cor:labs-archimedean-embedding gereğince bunlar, bir $\sigma \colon \mathbb{Q}(\sqrt 2) \to \mathbb{C}$ gömmesi ve $0 < s \leq 1$ ile $\lvert \sigma(x) \rvert_\infty^s$'dir. İki gömme vardır: $\sqrt 2 \mapsto \sqrt 2$ ve $\sqrt 2 \mapsto -\sqrt 2$. Bu fonksiyonların hepsi mutlak değerdir. İki gömme farklı yerler verir, çünkü $1 + \sqrt 2$'nin büyüklüğü birincisi için $1$'in üstünde, ikincisi için $1$'in altındadır. Demek ki iki Arşimetçi yer vardır.

$a + b\sqrt 2 \approx 1$ ve $a - b\sqrt 2 \approx 0$ gerekir, dolayısıyla $a = \frac12$ ve $b \approx \frac{1}{2\sqrt 2} = 0.3535\dots$ olur. $b = \frac{6}{17} = 0.3529\dots$ ile iki değer $0.99913\dots$ ve $0.00086\dots$'dır.
:::

::: solution exr:labs-s-units
$P_1, \dots, P_n$, $S$'deki monik indirgenemez polinomlar olsun. Bir $f \in U_S$ fonksiyonunun başka indirgenemez çarpanı yoktur, dolayısıyla $c \in k^\times$ ve $e_i \in \mathbb{Z}$ ile $f = cP_1^{e_1} \cdots P_n^{e_n}$ olur. $f \mapsto (e_1, \dots, e_n)$ dönüşümü, çekirdeği $k^\times$ olan bir $U_S \to \mathbb{Z}^n$ homomorfizmasıdır. Demek ki $U_S/k^\times$, $\mathbb{Z}^n$'nin bir alt grubudur ve böyle bir alt grup serbest ve sonlu üreteçlidir.

$\infty \in S$ ise $\mathbb{Z}^n$'deki her vektör ortaya çıkar ve rank $n = \lvert S \rvert - 1$'dir. $\infty \notin S$ ise $n = \lvert S \rvert$'dir ve ayrıca $\operatorname{ord}_\infty(f) = 0$ gerekir. Çarpım formülü gereğince bu, $e_1\deg P_1 + \dots + e_n\deg P_n = 0$'dır. Çözümler, sıfırdan farklı bir $\mathbb{Z}^n \to \mathbb{Z}$ dönüşümünün çekirdeğidir, dolayısıyla rank $n - 1$'dir. Her iki durumda da rank $\lvert S \rvert - 1$'dir.
:::

::: solution exr:labs-rank-two
1. $w(f) = (a, b)$ ve $w(g) = (a', b')$ olsun. $x$'teki mertebeler toplanır ve $(fg)_0 = f_0g_0$'dır. Demek ki $y$'deki mertebeler de toplanır ve $w(fg) = w(f) + w(g)$ olur. Toplam için $a \leq a'$ ve $f + g \neq 0$ olsun. $a < a'$ ise $f + g$'nin $x$'teki mertebesi $a$'dır ve $(f + g)_0 = f_0$'dır, dolayısıyla $w(f + g) = w(f)$ minimumdur. $a = a'$ ise $x^{-a}(f + g)$'nin $x = 0$'daki değeri $f_0 + g_0$'dır. Bu $0$ değilse $f + g$'nin $x$'teki mertebesi $a$'dır ve ikinci bileşen en az $\min(b, b')$'dür. $0$ ise $f + g$'nin $x$'teki mertebesi $a$'dan büyüktür ve $w(f + g)$ ikisinden de büyüktür.
2. $V$, $0$'dan ve $w(f) \geq (0, 0)$ olan bütün $f$'lerden oluşur. En küçük pozitif değer $(0, 1) = w(y)$'dir, dolayısıyla maksimal ideal $\mathfrak{m} = yV$'dir. $\mathfrak{p}$, $0$'dan ve $a > 0$ olan bütün $f$'lerden oluşsun. Bu bir idealdir ve asaldır, çünkü $a = a' = 0$ olan $f, g \in V$ için çarpımda $a + a' = 0$'dır. $y \notin \mathfrak{p}$ olduğundan $\mathfrak{m}$ değildir ve $x \in \mathfrak{p}$'dir. $\mathfrak{q} \neq 0$ herhangi bir asal ideal olsun. $\mathfrak{q}$, $w = (0, b)$ olan bir eleman içeriyorsa $y^b$'yi, dolayısıyla $y$'yi içerir ve $\mathfrak{q} = \mathfrak{m}$ olur. Aksi hâlde $\mathfrak{q} \subseteq \mathfrak{p}$'dir. $f \in \mathfrak{q}$ için $w(f) = (a, b)$, $g \in \mathfrak{p}$ için de $g \neq 0$ olsun. $n > a$ için $w(g^n)$'nin birinci bileşeni $a$'dan büyüktür. Demek ki $g^n \in fV \subseteq \mathfrak{q}$ ve $g \in \mathfrak{q}$ olur. Dolayısıyla $\mathfrak{q} = \mathfrak{p}$'dir.
3. $R$, $0$'dan ve $a \geq 0$ olan bütün $f$'lerden oluşsun. Bu, $V$'yi içeren bir halkadır. $w(y^{-1}) = (0, -1)$ olduğundan $V$ değildir ve $x^{-1} \notin R$ olduğundan bütün cisim değildir. Ama @sec:labs-valuation kısmında, bir mutlak değerin değerleme halkası ile cismin kesin olarak arasında hiçbir halka olmadığını gördük.
:::

::: solution exr:labs-five-places
@alg:labs-approximate içindeki `Approximate`, dört koşul, $a = 1.41421356$ ve $\varepsilon = 10^{-6}$ ile şunu verir:
$$ x = \frac{113158624684208131}{80015200030080003} = 1.4142141\dots . $$
Payda, $d = 3$ ile $3e$'dir, çünkü $\frac13$'ün paydasında bir $3$ vardır. İkinci hesap farkları çarpanlarına ayırır. $x - 1$'in $2$'deki, $x - \frac13$'ün $3$'teki, $x - 2$'nin $5$'teki ve $x$'in $7$'deki mertebeleri $10$, $5$, $4$ ve $3$'tür. $1.41421356$'ya uzaklık $6 \cdot 10^{-7}$'den küçüktür.
:::

::: solution exr:labs-lean
Bir yön güçlü üçgen eşitsizliğidir. Öteki yön için onu, noktaların öteki iki sıralanışı için kullanıyoruz. Büyük kenar küçük olanla sınırlanamaz, dolayısıyla üçüncü kenarla sınırlanır.

```lean
import Mathlib.Topology.MetricSpace.Ultra.Basic

example {X : Type*} [PseudoMetricSpace X] [IsUltrametricDist X] (x y z : X)
    (h : dist x y ≠ dist y z) :
    dist x z = max (dist x y) (dist y z) := by
  apply le_antisymm (dist_triangle_max x y z)
  have h1 := dist_triangle_max x z y
  have h2 := dist_triangle_max y x z
  rw [dist_comm z y] at h1
  rw [dist_comm y x] at h2
  rcases lt_or_gt_of_ne h with hlt | hlt
  · rw [max_eq_right hlt.le]
    rcases le_max_iff.mp h2 with h3 | h3
    · exact absurd h3 (not_le.mpr hlt)
    · exact h3
  · rw [max_eq_left hlt.le]
    rcases le_max_iff.mp h1 with h3 | h3
    · exact h3
    · exact absurd h3 (not_le.mpr hlt)
```
:::
