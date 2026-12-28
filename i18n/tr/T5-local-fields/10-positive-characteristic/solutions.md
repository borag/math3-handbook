---
title: "Çözümler"
source: content/T5-local-fields/10-positive-characteristic/solutions.md
source_hash: "94dba9c0"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:lpos-opening
1. $3^3 = 27$ eleman vardır. Şimdi $t^3 + t = t(t^2 + 1)$'dir ve $t^2 + 1$ indirgenemezdir. Çin kalan teoremi gereğince $(3 - 1)(9 - 1) = 16$ birim vardır.
2. Tek türlü çarpanlama gereğince $c \in \mathbb{F}_5^\times$ ve $n \in \mathbb{Z}$ ile $f = ct^n$'dir. Benzeri $\pm5^n$'dir.
3. Örneğin $a = t^p$. $\sum a_it^i$'nin türevi $\sum ia_it^{i - 1}$'dir. Bu, ancak ve ancak $p \nmid i$ olan bütün $i$'ler için $a_i = 0$ ise $0$'dır. Demek ki bunlar $t^p$'nin polinomlarıdır.
:::

::: answer chk:lpos-places
1. $\mathbb{F}_5$ üzerinde $t^3 + t = t(t^2 + 1) = t(t + 2)(t + 3)$'tür. Demek ki $t$, $t + 2$, $t + 3$ ve $\infty$ dallanır.
2. $g$'nin asal çarpanı yalnızca $t$ ve derecesi tek sayı olmalıdır. Demek ki $g = ct$'dir. Kare çarpanları farkıyla $c$ için iki seçim vardır ve $F(\sqrt t)$'yi ve $c$ bir kare olmamak üzere $F(\sqrt{ct})$'yi elde ederiz.
3. @thm:lext-tensor, $x^2 - g$'nin ayrılabilir olmasını gerektirir. $x^2 - u$ için Hensel lemması, kalan sınıfı cisminde $2$'nin $0$ olmamasını gerektirir. Çift sayı olan $q$ için ikisi de bozulur.
:::

::: answer chk:lpos-artin-schreier
1. $t^{-9}$ terimi $t^{-3}$'e taşınır ve $2t^{-3}$ verir. Bu, $2t^{-1}$'e taşınır. İndirgenmiş biçim $2t^{-1} + 2$'dir. Sıçrama $1$, üs $2 \cdot 2 = 4$'tür.
2. $m \leq 2$ olan indirgenmiş elemanlar $j + a_1t^{-1} + a_2t^{-2}$'dir ve $27$ tanedir. $0$'ı atıyoruz. $a$ ve $-a$ elemanları aynı cismi verir. Demek ki $\frac{26}2 = 13$ genişleme vardır.
3. Evet. $t$ elemanında $t$'nin yalnızca pozitif kuvvetleri vardır, dolayısıyla $\wp(K)$'dedir ve iki sağ taraf aynı sınıftadır.
:::

::: answer chk:lpos-reciprocity
1. O zaman $\frac{q - 1}2$ çift sayıdır ve bütün $P$ ve $Q$ için $\left(\frac PQ\right) = \left(\frac QP\right)$'dir.
2. $t$ modülünde polinom $1$'dir, dolayısıyla birinci sembol $1$'dir. $q = 5$ için karşılıklılığın işareti $+$'dır, dolayısıyla ikincisi de $1$'dir. Diskriminant $1 - 4 = -3 = 2$'dir ve $2$, $5$ modülünde bir kare değildir. Demek ki $t^2 + t + 1$ indirgenemezdir.
3. $P \neq t$ için $\left(\frac tP\right) = (-1)^{\deg P}\left(\frac Pt\right) = (-1)^{\deg P}\chi(P(0))$'dır. $\mathbb{F}_3$'te bu, ancak ve ancak $P(0) = (-1)^{\deg P}$ ise $1$'dir. $P = t$ için $t$'nin sınıfı $0$'dır ve bu bir karedir.
:::

::: answer chk:lpos-zeta
1. $N_1 = 2$, $N_2 = 1$. $8 = 2 + 3N_3$'ten, $t^3 + t + 1$ ve $t^3 + t^2 + 1$ polinomlarıyla $N_3 = 2$ elde ederiz. $16 = 2 + 2 + 4N_4$'ten $N_4 = 3$ elde ederiz.
2. @eq:lpos-count gereğince, toplam $d < n$ bölenleri üzerinden olmak üzere, $nN_n = q^n - \sum dN_d$'dir. Burada $0 \leq dN_d \leq q^d$ ve $d \leq \frac n2$'dir. $q \geq 2$ olduğundan $j \leq \frac n2$ olan $q^j$ kuvvetlerinin toplamı en çok $2q^{n/2}$'dir. $q^{n/2} > 2$ için sol taraf pozitiftir. Öteki durumlar $n = 1$ ve $n = 2$ ile $q^n = 4$'tür ve orada $N_1 = q$ ve $N_2 = 1$'dir.
3. $g = t$ için $L$'nin derecesi en çok $0$'dır, dolayısıyla $L(u, t) = 1$'dir. $g = c$ için sembol @eq:lpos-constant gereğince $(-1)^{\deg a}$'dır ve $L(u, c) = \sum q^n(-u)^n = \frac1{1 + qu}$'dur. Bu bir polinom değildir.
:::

::: answer chk:lpos-carlitz
1. $C_{t^2}(x) = t(tx + x^3) + (tx + x^3)^3 = t^2x + (t + t^3)x^3 + x^9$'dur. Demek ki $t^2 + 1$ modülünde $C_{t^2 + 1}(x) = (t^2 + 1)x + t(t^2 + 1)x^3 + x^9 \equiv x^9$'dur.
2. $C_P(x) = (t - c)x + x^q$'dur. Demek ki $\Lambda_P$, $0$'dan ve $x^{q - 1} = -(t - c)$'nin $q - 1$ kökünden oluşur. $F(\Lambda_P) = F(\sqrt[q - 1]{-(t - c)})$ cismi bir Kummer genişlemesidir, çünkü $\mathbb{F}_q$, mertebesi $q - 1$ olan birim kökleri içerir.
3. Çarpım $\lambda^3(t + \lambda)(t + 1 + \lambda) = \lambda^3(\lambda^2 + \lambda + t^2 + t) = \lambda^3(\lambda^2 + \lambda + P + 1)$'dir. $\lambda^3 = P(\lambda + 1)$ ile bu, $P$ ile şunun çarpımıdır:
$$ (\lambda + 1)(\lambda^2 + \lambda + P + 1) = \lambda^3 + P\lambda + P + 1 = 1 . $$
Demek ki çarpım $P$'dir.
:::

::: answer chk:lpos-c2
1. Sıfırdan farklı bir elemanın karesi $1$'dir. Demek ki toplam, hiçbir eleman sıfırdan farklı değilse ya da üç eleman da sıfırdan farklıysa $0$'dır. Bu, $1 + 8 = 9$ sıfır verir ve $9$, $3$'e bölünür.
2. Koşul $3(3N + 5) < 10(N + 1)$'dir, dolayısıyla $N > 5$'tir ve $N = 6$ yeterlidir.
3. $N_{\ell/k}(x) - ay^d$ formunun $d + 1 > d$ değişkeni vardır, dolayısıyla aşikâr olmayan bir $(x, y)$ sıfırı vardır. $y = 0$ ise $N_{\ell/k}(x) = 0$ ve $x = 0$'dır; bu bir çelişkidir. Demek ki $y \neq 0$'dır ve $a$, $\frac xy$'nin normudur.
:::

::: answer chk:lpos-terjanian
1. Değerler $-1$, $1 - 2 = -1$, $3 + 3 - 3 = 3$ ve $-1 + 3 - 3 = -1$'dir. Hepsi $4$ modülünde $3$'tür.
2. $\mathbb{Q}_2$ üzerinde yoktur. Bir elemanı tek sayı olan her noktada $f \not\equiv 0 \pmod 4$ olduğunu gösterdik. $\mathbb{R}$'de vardır: $f$'nin sıfırdan farklı noktalarda $-1$ değeri ve $3$ değeri vardır. Bu iki noktayı $0$'dan geçmeyen bir yolla birleştiriyor ve ara değer teoremini kullanıyoruz.
3. Hayır. Derecesi $2$ olan $x_1^2 + \dots + x_n^2$ formunun her $n$ için yalnızca aşikâr sıfırı vardır.
:::

::: answer chk:lpos-computing
1. $t^{-8}$ terimi $t^{-4}$'e taşınır ve orada götürülür. $t^{-6}$ terimi $t^{-3}$'e taşınır. Sonuç, sıçraması $5$ ve üssü $6$ olan $t^{-5} + t^{-3}$'tür.
2. $2$ ve $3$ dereceleri $+$ işaretini verir. $t^2 + t + 2$ modülünde $t^2 = 2t + 1$ ve $t^3 = 2t^2 + t = 2t + 2$'dir, dolayısıyla öteki polinom $4t + 3 = t$ olur. $1$ ve $2$ dereceleri yine $+$ işaretini verir. $t$ modülünde $t^2 + t + 2$ polinomu $2$'dir ve $\chi(2) = -1$'dir. Demek ki sembol $-1$'dir.
3. Çözümlerin sayısı $5 + a_1$'dir. Demek ki en büyük sayı $9$, en küçük sayı $1$'dir.
:::

## Alıştırmalar

::: solution exr:lpos-reduce
$t^{-4}$ terimi $t^{-2}$'ye taşınır ve orada götürülür. $t$ terimi $\wp(K)$'dedir. Demek ki indirgenmiş biçim $0$'dır ve denklemin kökleri $K$'dedir.

$z = \sum_{n \geq 0} t^{2^n}$ için $z^2 = z - t$'dir, dolayısıyla $z^2 + z = t$'dir. Ayrıca $\wp(t^{-2}) = t^{-4} + t^{-2}$'dir. Demek ki çözümler $y = t^{-2} + t + t^2 + t^4 + t^8 + \cdots$ ve $y + 1$'dir.
:::

::: solution exr:lpos-splitting
$t^2 + 2$'nin $0, 1, 2, 3, 4$'teki değerleri $2, 3, 1, 1, 3$'tür. $\mathbb{F}_5^\times$'taki kareler $1$ ve $4$'tür. Demek ki $t - 2$ ve $t - 3$ yerleri parçalanır, $t$, $t - 1$ ve $t - 4$ atıldır. Derece çift sayı ve başkatsayı $1$'dir, dolayısıyla $\infty$ parçalanır. Kök olmadığından derecesi $1$ olan hiçbir yer dallanmaz.

$a_1$ katsayısı sembollerin toplamıdır, $2 - 3 = -1$. $L$'nin derecesi en çok $1$'dir. Demek ki, @prop:lpos-zeta önermesinin 2. maddesiyle uyumlu olarak, $L(u, t^2 + 2) = 1 - u$'dur.
:::

::: solution exr:lpos-symbol
*Karşılıklılık.* $t^2 + t + 2$ modülünde $t^2 + 1 \equiv -t - 1 = -(t + 1)$'dir. $-1$ sabiti, derecesi çift sayı olan bir polinom modülünde bir karedir. $1$ ve $2$ dereceleri $+$ işaretini verir. $t = -1$'de $t^2 + t + 2$'nin değeri $2$'dir ve $\chi(2) = -1$'dir. Demek ki sembol $-1$'dir.

*Dokuz elemanlı cisim.* $t^2 = 2t + 1$ olsun. O zaman $t^2 + 1 = 2t + 2$'dir. Karesi $t^2 + 2t + 1 = t + 2$'dir ve bunun karesi $t^2 + 4t + 4 = 3t + 2 = -1$'dir. Demek ki dördüncü kuvvet $-1$'dir ve Euler ölçütü gereğince sembol $-1$'dir.
:::

::: solution exr:lpos-ct2
$C_{t^{n + 1}}(x) = t\,C_{t^n}(x) + C_{t^n}(x)^q$'dan şunu elde ederiz:
$$ \begin{aligned} C_{t^2}(x) &= t^2x + (t + t^q)x^q + x^{q^2} , \\ C_{t^3}(x) &= t^3x + (t^2 + t^{q + 1} + t^{2q})x^q + (t + t^q + t^{q^2})x^{q^2} + x^{q^3} . \end{aligned} $$
$q = 2$ için $C_t(x) = tx + x^2$'yi ve $x$'i ekliyoruz. $P = t^3 + t + 1$ ile bu şudur:
$$ C_P(x) = Px + (t^4 + t^3 + t^2 + 1)x^2 + (t^4 + t^2 + t)x^4 + x^8 . $$
İçteki katsayılar $(t + 1)P$ ve $tP$'dir.
:::

::: solution exr:lpos-count
1. Derecesi $2$ olan ayrılabilir bir genişleme devirlidir. $p = 2$ için biricik $i \in \mathbb{F}_2^\times$, $1$'dir. Demek ki @thm:lpos-artin-schreier gereğince genişlemeler indirgenmiş $a \neq 0$ elemanlarına karşılık gelir. En çok $m$ olan bir sıçrama için sabite iki seçim, $m$'ye kadar olan her tek sayı mertebesine iki seçim vardır. Bu mertebelerin sayısı $\lceil \frac m2 \rceil$'dir. Demek ki $2^{1 + \lceil m/2 \rceil} - 1$ genişleme vardır.
2. Çift sayı olan $m$ için hiç yoktur. Tek sayı olan $m$ için $t^{-m}$'nin katsayısı $1$'dir ve sabit ile öteki $\frac{m - 1}2$ katsayı serbesttir. Bu, $2^{(m + 1)/2}$ genişleme verir.
3. Üs @eq:lpos-different gereğince $d(L) = m + 1$'dir, dolayısıyla terim $2^{-(d(L) - 1)} = 2^{-m}$'dir. Tek sayı olan bütün $m$'ler üzerinden toplam şudur:
$$ \sum_{m \text{ tek sayı}} 2^{\frac{m + 1}2} \cdot 2^{-m} = \sum_{m \text{ tek sayı}} 2^{\frac{1 - m}2} = 1 + \frac12 + \frac14 + \dots = 2 . $$
:::

::: solution exr:lpos-two-types
$x^p - t$ polinomu Eisenstein polinomudur, dolayısıyla $K(\Pi)$ tam dallanır, derecesi $p$'dir ve $\Pi$ bir yerel üreteçtir. $t^{-1}$ elemanı indirgenmiştir, dolayısıyla $K(y)$ tam dallanır, derecesi $p$ ve sıçraması $1$'dir. Orada $v_L(y) = -1$'dir ve $\Pi' = \frac1y$ bir yerel üreteçtir.

- *Otomorfizmalar.* $K(\Pi)$'de $x^p - t = (x - \Pi)^p$ polinomunun yalnızca bir kökü vardır. Demek ki $K$ üzerinde yalnızca birim dönüşüm bir otomorfizmadır. $K(y)$ cismi devirlidir ve $p$ otomorfizması vardır.
- *İz.* $K(\Pi)/K$ ayrılamazdır, dolayısıyla iz $0$ dönüşümüdür. $K(y)/K$ ayrılabilirdir, dolayısıyla iz $K$ üzerinde doğrusaldır ve $0$ değildir. Görüntüsü $K$'dir.
- *Kuvvet serileri.* Birinci cisimde $t = \Pi^p$'dir. İkincisinde $t = \frac1{y^p - y} = \frac{\Pi'^p}{1 - \Pi'^{p - 1}} = \Pi'^p(1 + \Pi'^{p - 1} + \Pi'^{2(p - 1)} + \cdots)$'dir.

Cisimler olarak ikisi de $\mathbb{F}_p((X))$'e izomorftur. $K$ üzerinde izomorf değildirler, çünkü biri $K$ üzerinde ayrılabilirdir, öteki değildir. Fark yalnızca $K$'yi gömen seridedir. $\Pi^p$'nin türevi $0$'dır, ikinci serininki değildir.
:::

::: solution exr:lpos-minus-one
1. $-1 = 1 = 1^2$'dir, dolayısıyla $s = 1$'dir.
2. Hensel lemması gereğince $-1$ ancak ve ancak $\mathbb{F}_q$'da bir kareyse $K$'de bir karedir. Bu, $q \equiv 1 \pmod 4$ için geçerlidir ve o zaman $s = 1$'dir. $q \equiv 3 \pmod 4$ olsun. @cor:lpos-common-zero gereğince $x^2 + y^2 + z^2 = 0$ olan, hepsi birden $0$ olmayan $x, y, z \in \mathbb{F}_q$ vardır. $-1$ bir kare olmadığından $z \neq 0$'dır. Demek ki bazı $a, b \in \mathbb{F}_q$ için $a^2 + b^2 = -1$'dir ve bunlardan biri, diyelim $a$, $0$ değildir. $b$'yi herhangi bir $b' \in \mathcal{O}_K$'ye yükseltiyoruz ve Hensel lemması gereğince $-1 - b'^2$, $K$'de bir karedir. Demek ki $s = 2$'dir.
3. Değeri $-1$ olan üç karelik bir toplam, $x^2 + y^2 + z^2 + w^2$'nin $\mathbb{Q}_2$'de aşikâr olmayan bir sıfırını ve böylece $\mathbb{Z}_2^4$'te bir ilkel sıfırını verirdi. $8$ modülündeki kareler $0$, $1$ ve $4$'tür. Tek sayı olan elemanların sayısı çift sayı olmak zorundadır. İki elemanı tek sayıysa toplam $8$ modülünde $2$ ya da $6$, dört elemanı tek sayıysa $4$'tür. Demek ki $8$ modülünde ilkel sıfır yoktur ve $s \geq 4$'tür. $-7$ sayısı $8$ modülünde $1$'dir, dolayısıyla $w \in \mathbb{Z}_2$ ile $-7 = w^2$'dir. O zaman $-1 = 4 + 1 + 1 + w^2$ ve $s = 4$'tür.
4. $\zeta = \zeta_3$ olsun. O zaman $\zeta^4 = \zeta$ olduğundan $-1 = \zeta + \zeta^2 = (\zeta^2)^2 + \zeta^2$'dir. $-1$ bir kare olsaydı cisim $\mathbb{Q}_2(i)$ olurdu. Ama bu cisim $\mathbb{Q}_2$ üzerinde dallanmıştır, $\mathbb{Q}_2(\zeta_3)$ ise dallanmamıştır. Demek ki $s = 2$'dir.
:::

::: solution exr:lpos-l-small
@prop:lpos-zeta önermesinin 1. maddesi gereğince $L$'nin derecesi en çok $\deg g - 1$'dir ve sabit terim $1$'dir. Derece $1$ için $L(u, g) = 1$ elde ederiz. Derece $2$ için polinom $1 + a_1u$ biçimindedir ve $1 - \chi(c)u$'ya bölünür. Demek ki $L(u, g) = 1 - \chi(c)u$'dur.

Çözümlerin sayısı $1 + \chi(g(x))$'lerin toplamıdır ve bu, $q + a_1 = q - \chi(c)$'dir.
:::

::: solution exr:lpos-carlitz-infinity
$C_t(x) = tx + x^q$'dur, dolayısıyla $\lambda^{q - 1} = -t$'dir. Buradan $F(\lambda) = F(\sqrt[q - 1]{-t})$ çıkar ve bu cisim aynı zamanda $\mathbb{F}_q(\lambda)$'dır. $q = 2$ için $F$'dir. Genel olarak $x^{q - 1} + t$ polinomu $t$'de bir Eisenstein polinomudur, dolayısıyla $t$ tam dallanır.

$\infty$'da $\frac1t$ elemanı bir yerel üreteçtir ve $\frac1\lambda$, $x^{q - 1} + \frac1t$'nin bir köküdür. Bu, $F_\infty$ üzerinde bir Eisenstein polinomudur. Demek ki $\infty$, $e = q - 1$ ile tam dallanır. Bu, $p$ ile aralarında asaldır, dolayısıyla dallanma uysaldır. $\lambda \mapsto c\lambda$ ile bütün $\mathbb{F}_q^\times$ Galois grubu $\infty$ yerine aittir.

Tek sayı olan $p$ ile $\mathbb{Q}(\zeta_p)$ için gerçek yerin grubu, birim dönüşümden ve $\zeta \mapsto \zeta^{-1}$ karmaşık eşlenik alma dönüşümünden oluşur. $(\mathbb{Z}/p)^\times$'ta bu, $\{\pm1\}$'dir. İki durumda da halkanın birimlerini, $\mathbb{Z}^\times$ ve $A^\times$'ı elde ederiz.
:::

::: solution exr:lpos-warning
1. $z$'nin normu, $0 \leq i < d$ ile $z^{q^i} = \sum x_j\omega_j^{q^i}$ eşleniklerinin çarpımıdır. Bu, $x_j$'lerin $d$ doğrusal formunun bir çarpımıdır ve derecesi $d$ olan bir formdur. Katsayıları $a \mapsto a^q$ altında değişmez, dolayısıyla $\mathbb{F}_q$'dadır. $z \neq 0$'ın normu $0$ değildir, dolayısıyla yalnızca aşikâr sıfır vardır.
2. $\mathbb{F}_{q^d}^\times \to \mathbb{F}_q^\times$ normu $z \mapsto z^{(q^d - 1)/(q - 1)}$'dir ve $\mathbb{F}_{q^d}^\times$, mertebesi $q^d - 1$ olan devirli bir grup olduğundan örtendir. Demek ki $\frac{q^d - 1}{q - 1} = 1 + q + \dots + q^{d - 1}$ sıfır vardır. Bu, $p$ modülünde $1$'dir. Burada $d$ derecesi değişken sayısına eşittir, dolayısıyla @thm:lpos-chevalley-warning teoremindeki varsayım daha zayıf olamaz.
3. Değişkenleri $d_1, \dots, d_m$ uzunluğunda bloklara ayırıyor ve $f_i$ olarak, $i$ bloğunun değişkenlerine göre $\mathbb{F}_{q^{d_i}}$'nin norm formunu alıyoruz. Bütün $f_i$'ler $0$ ise bütün bloklar $0$'dır.
:::

::: solution exr:lpos-frobenius
1. $Q$ modülünde $C_P(x)$ polinomunun türevi $P \not\equiv 0$'dır. Demek ki $d = \deg P$ olmak üzere, $\ell$'nin bir cebirsel kapanışında $q^d$ farklı sıfırı vardır. $M$'de, $\lambda \in \Lambda_P$ üzerinden $C_P(x) = \prod (x - \lambda)$'dır. Bunu $w$'de indirgiyoruz ve $\lambda$'ların sınıfları sıfırlardır. Demek ki farklıdırlar.
2. $Q$ için @lem:lpos-carlitz lemmasının 3. maddesi gereğince $w$'de $C_Q(\lambda) \equiv \lambda^{\lvert Q \rvert}$'dur. $\varphi$'nin seçimi gereğince $\varphi(\lambda) \equiv \lambda^{\lvert Q \rvert}$ da geçerlidir. $\varphi(\lambda)$ da $C_Q(\lambda)$ da $\Lambda_P$'dedir ve sınıfları aynıdır. 1. madde gereğince eşittirler. Demek ki $\varphi = \sigma_Q$'dur.
3. $Q$ yeri dallanmamıştır, dolayısıyla $w$'yi koruyan otomorfizmaların grubu $\operatorname{Gal}(\ell/(A/Q))$'ya izomorftur (@thm:lext-decomposition). Bu grubu $\varphi$ üretir ve mertebesi $f$'dir. @thm:lpos-carlitz gereğince $\sigma_Q$'nun mertebesi, $Q$'nun $(A/P)^\times$'taki mertebesidir. Demek ki $Q$'nun üstündeki bütün yerlerde $f = 1$ olması ancak ve ancak $Q \equiv 1 \pmod P$ ise geçerlidir. Bu, $\mathbb{Q}(\zeta_p)$ için $\ell \equiv 1 \pmod p$ asallarının benzeridir.
:::

::: solution exr:lpos-reciprocity-again
1. $P$ modülünde sıfırdan farklı her sınıf, tam olarak bir $c \in \mathbb{F}_q^\times$ ve derecesi $d$'den küçük olan tam olarak bir monik $b$ ile $cb$'dir. $s = \frac{q^d - 1}{q - 1}$, bu $b$'lerin sayısı olsun. $C_P(x)$'in sıfırdan farklı sıfırları $c\,C_b(\lambda)$'lardır. @eq:lpos-carlitz-eisenstein gereğince çarpımları $P$'dir, çünkü $q^d - 1$ derecesi çift sayıdır. Bütün $c \in \mathbb{F}_q^\times$'ların çarpımı $-1$'dir. Demek ki şu geçerlidir:
$$ P = \prod_{c, b} c\,C_b(\lambda) = (-1)^sw^{q - 1} . $$
Şimdi $s = 1 + q + \dots + q^{d - 1}$'in, her biri tek sayı olan $d$ terimi vardır, dolayısıyla $(-1)^s = (-1)^d$'dir. Buradan $w^{q - 1} = (-1)^dP = P^*$ çıkar ve $w^{(q - 1)/2}$, $P^*$'ın bir kareköküdür.
2. $P^*$ polinomu $F$'de bir kare değildir. Demek ki $\sigma \mapsto \frac{\sigma(\sqrt{P^*})}{\sqrt{P^*}}$, $\operatorname{Gal}(M/F)$'nin $\{\pm1\}$'in üzerine bir homomorfizmasıdır. Grup, mertebesi çift sayı olan devirli $(A/P)^\times$ grubuna izomorftur. $b \mapsto \left(\frac bP\right)$ dönüşümü de $\{\pm1\}$'in üzerine bir homomorfizmadır ve böyle yalnız bir tane vardır.
3. $\varphi = \sigma_Q$ ve $Q$'nun üstündeki bir yerin $\ell$ kalan sınıfı cismi @exr:lpos-frobenius alıştırmasındaki gibi olsun. $\ell$'de şu geçerlidir:
$$ \varphi(\sqrt{P^*}) \equiv (\sqrt{P^*})^{\lvert Q \rvert} = (P^*)^{\frac{\lvert Q \rvert - 1}2}\sqrt{P^*} \equiv \left(\frac{P^*}Q\right)\sqrt{P^*} . $$
$\sqrt{P^*}$'ın sınıfı $0$ değildir ve $\ell$'de $1 \neq -1$'dir. Demek ki 2. maddeyle $\left(\frac QP\right) = \left(\frac{P^*}Q\right)$'dur. @eq:lpos-constant gereğince $\left(\frac{(-1)^d}Q\right) = \chi(-1)^{d\deg Q}$ ve $\chi(-1) = (-1)^{\frac{q - 1}2}$'dir. Demek ki $\left(\frac QP\right) = (-1)^{\frac{q - 1}2\deg P\deg Q}\left(\frac PQ\right)$'dur ve bu, karşılıklılık yasasıdır.
:::

::: solution exr:lpos-power-classes
1. $m < n$, $p$ ile aralarında asal olsun ve $\frac{1 + t^m}{1 + t^n} = z^p$ olduğunu varsayın. Sol taraf $1 + t^m + \cdots$'dır. Demek ki $z$, sabit terimi $1$ olan bir birimdir ve $a \neq 0$ ve $k \geq 1$ ile $z = 1 + at^k + \cdots$'dır. O zaman $z^p = 1 + a^pt^{pk} + \cdots$ ve $m = pk$'dir. Bu bir çelişkidir. Demek ki $p \nmid m$ olan $1 + t^m$ elemanları farklı sınıflardadır.
2. $m < n$ olsun. Sıçramalar en az $1$'dir, dolayısıyla iki genişleme de tam dallanır. @thm:lrmg-norm-index gereğince $N_{L/K}(L^\times)$ grubu $U_K^{(m + 1)}$'i, böylece $U_K^{(n)}$'yi içerir. $N_{M/K}(M^\times)$ grubu $U_K^{(n)}$'yi içermez.
3. @cor:lpos-infinitely-many gereğince, $p \nmid m$ olan her $m \geq 1$ için sıçraması $m$ olan bir genişleme vardır. Norm gruplarının indeksi $p$'dir ve 2. madde gereğince farklıdırlar. $\mathbb{Q}_p^\times$'ta indeksi $p$ olan bir alt grup $\mathbb{Q}_p^{\times p}$'yi içerir. @cor:lcdv-units-qp gereğince bölüm grubu, $\mathbb{F}_p$ üzerinde, boyutu tek sayı olan $p$ için $2$, $p = 2$ için $3$ olan bir vektör uzayıdır. Demek ki indeksi $p$ olan alt grupların sayısı tek sayı olan $p$ için $p + 1$, $p = 2$ için $7$'dir.
:::

::: solution exr:lpos-global-lang
1. $f$, $n > d^2$ değişkenli, derecesi $d$ olan bir form olsun. Onu bir ortak paydayla çarpıyoruz. O zaman katsayılar, derecesi en çok bir $r$ olan polinomlardır. $x_i$'ler derecesi en çok $N$ olan polinomlarsa $f(x)$, $t$'nin, derecesi en çok $dN + r$ olan bir polinomudur. Demek ki $f(x) = 0$, $n(N + 1)$ katsayıya göre derecesi $d$ olan $dN + r + 1$ denklemden oluşur. Büyük $N$ için $d(dN + r + 1) < n(N + 1)$'dir ve @cor:lpos-common-zero aşikâr olmayan bir sıfır verir.
2. $f$'nin katsayıları $\mathbb{F}_q[[t]]$'de olsun. $m \geq 1$ için $f_m$, $f$'nin katsayılarının $t^{m - 1}$'den sonra kesilmesiyle elde edilen form olsun. 1. madde gereğince bunun $F$'de aşikâr olmayan bir sıfırı vardır; $f_m = 0$ için bu bellidir. Sıfırı $t$'nin bir kuvvetiyle çarpıyoruz. O zaman $\mathbb{F}_q[[t]]^n$'de ilkeldir. Bu, $f$'nin $t^m$ modülünde bir ilkel sıfırıdır. Şimdi @prop:lhen-compactness, $f$'nin aşikâr olmayan bir sıfırını verir.
3. Örneğin $(x^2 + y^2) + t(z^2 + w^2)$. Burada $-1$, $\mathbb{F}_3$'te bir kare değildir. $u = -1$ ile @ex:lpos-sharp gereğince formun $\mathbb{F}_3((t))$'de, dolayısıyla $\mathbb{F}_3(t)$'de de yalnızca aşikâr sıfırı vardır.
:::

::: solution exr:lpos-nine
1. Genişleme dallanmamıştır ve derecesi $3$'tür, dolayısıyla $z \in L^\times$ için $v_p(N(z)) = 3v_L(z)$'dir ve bu, $3$'e bölünür. Şöyle olsun:
$$ f = N(x_1, x_2, x_3) + pN(x_4, x_5, x_6) + p^2N(x_7, x_8, x_9) . $$
Üç terimin değerlemeleri $\infty$'dur ya da $3$ modülünde $0$, $1$ ve $2$ sınıflarındadır. Demek ki sonlu olanlar farklıdır ve toplamın değerlemesi onların en küçüğüdür. Toplam yalnızca üç normun üçü de $0$ ise, yani yalnızca aşikâr sıfır için $0$'dır. Demek ki $9 = 3^2$ değişken kübik formlar için yeterli değildir.
2. $\theta^3 = -\theta - 1$'dir. $a + b\theta + c\theta^2$'nin normu, bu elemanla çarpmanın determinantıdır. $1, \theta, \theta^2$ tabanında, taban elemanlarının görüntüleri şunlardır:
$$ a + b\theta + c\theta^2 , \qquad -c + (a - c)\theta + b\theta^2 , \qquad -b - (b + c)\theta + (a - c)\theta^2 . $$
Determinant $a^3 - b^3 + c^3 + ab^2 + ac^2 - 2a^2c - bc^2 + 3abc$'dir.
3. $L/K$ dallanmamış ve derecesi $d$ olsun ve $N$, $L$'nin $K$ üzerindeki bir tabanının norm formu olsun. O zaman $\sum_{i = 0}^{d - 1} \pi^iN(x_{i1}, \dots, x_{id})$'nin derecesi $d$'dir ve $d^2$ değişkeni vardır. Terimlerin değerlemeleri $d$ modülünde farklı $i$ sınıflarındadır ya da $\infty$'dur. Demek ki yalnızca aşikâr sıfır vardır.
:::

::: solution exr:lpos-weil-cubic
1. Derecesi $1$ olan monik polinomlar $t - x$'lerdir ve $\left(\frac g{t - x}\right) = \chi(g(x))$'tir.
2. $\psi(b) = \left(\frac bg\right)$ ve bir $r$ sınıfı için $G(r) = \sum_b \psi(b)e(c_2(rb))$ yazıyoruz, dolayısıyla $G = G(1)$'dir. Bir $r$ birimi için $b$'nin yerine $r^{-1}b$ koyuyor ve $G(r) = \psi(r)G$ elde ediyoruz. $r$, $g$'nin bir $P$ asal çarpanına bölünsün. @prop:lpos-zeta önermesinin ispatındaki gibi, $\frac gP$ modülünde $h \equiv 1$ ve $\psi(h) = -1$ olan bir $h$ birimi vardır. O zaman $g$ modülünde $rh \equiv r$'dir. $b$'nin yerine $hb$ koyuyor ve $G(r) = -G(r) = 0$ elde ediyoruz.

$E$, $g$ modülündeki birimlerin sayısı olsun. Demek ki $\sum_r \lvert G(r) \rvert^2 = E\lvert G \rvert^2$'dir. Öte yandan bu toplam şudur:
$$ \sum_{b, b'} \psi(b)\psi(b')\sum_r e(c_2(r(b - b'))) . $$
$b \neq b'$ için $r \mapsto c_2(r(b - b'))$ dönüşümü doğrusaldır ve $0$ değildir: $b - b'$'nün kalanının derecesi $j \leq 2$ ise $r = t^{2 - j}$ sıfırdan farklı bir değer verir. Demek ki içteki toplam $0$'dır. $b = b'$ için $q^3$'tür. Buradan $E\lvert G \rvert^2 = Eq^3$ ve $\lvert G \rvert = q^{3/2}$ çıkar.

Şimdi $b$ sınıflarını $c = c_2(b)$'ye göre ayırıyoruz. $c = 0$ için $\psi(b)$'nin $\deg b \leq 1$ üzerinden toplamı $0$'dır: $b$'nin yerine, bir kare olmayan bir $c'$ sabitiyle $c'b$ koyuyoruz ve $\psi(c') = \chi(c')^3 = -1$'dir. $c \neq 0$ için, derecesi $2$ olan monik bir $a$ ile $b = ca$ ve $\psi(b) = \chi(c)\psi(a)$'dır. Demek ki şu geçerlidir:
$$ G = \Bigl( \sum_{c \in \mathbb{F}_q^\times} \chi(c)e(c) \Bigr) \cdot \sum_{\substack{a \text{ monik} \\ \deg a = 2}} \left(\frac ag\right) . $$
$3$ ve $2$ dereceleriyle karşılıklılık gereğince ikinci çarpan $a_2$'dir. Birinci çarpan $\mathbb{F}_q$ üzerinde bir Gauss toplamıdır. $A/(g)$'nin yerinde $\mathbb{F}_q$ ile aynı hesap, mutlak değerinin $\sqrt q$ olduğunu gösterir. Demek ki $\lvert a_2 \rvert = q$ ve $\alpha\beta = a_2$'dir.

3. $A_k = \mathbb{F}_{q^k}[t]$ olsun ve $P \in A$ monik, indirgenemez ve derecesi $n$ olsun. $m = \gcd(n, k)$ olsun. $A_k$'de $P$ polinomu, derecesi $\frac nm$ olan $m$ farklı indirgenemez $P'$ polinomunun çarpımıdır. $P'$'nün kalan sınıfı cisminin $A/(P)$ üzerindeki derecesi $\frac km$'dir. $A/(P)$'nin bir kare olmayan bir elemanı ancak ve ancak bu derece çift sayıysa bir kare olur. Demek ki $z = \left(\frac gP\right)$ ile $\left(\frac g{P'}\right) = z^{k/m}$'dir. $P'$'lerin Euler çarpımındaki, $u^k$'deki çarpanları birlikte şudur:
$$ \bigl( 1 - z^{k/m}u^{kn/m} \bigr)^{-m} = \prod_{\omega^k = 1} \bigl( 1 - z(\omega u)^n \bigr)^{-1} , $$
çünkü $\omega^n$, $x^{k/m} = 1$ olan birim kökleri $m$ kez dolaşır. Bütün $P$'ler üzerinden çarpım, $\mathbb{F}_{q^k}$ üzerindeki L-fonksiyonunun $u^k$'deki değerinin şu olduğunu gösterir:
$$ \prod_{\omega^k = 1} L(\omega u, g) = \prod_{\omega^k = 1} (1 - \alpha\omega u)(1 - \beta\omega u) = (1 - \alpha^ku^k)(1 - \beta^ku^k) . $$
4. 1\. ve 3. madde gereğince $\mathbb{F}_{q^k}$'deki çözümlerin sayısı $q^k - (\alpha^k + \beta^k)$'dir. Demek ki bütün $k$'ler için $\lvert \alpha^k + \beta^k \rvert \leq Cq^{k/2}$'dir. $\lvert \alpha \rvert \geq \lvert \beta \rvert$ olsun ve $\lvert \alpha \rvert > \sqrt q$ olduğunu varsayın. $\lvert \alpha\beta \rvert = q$ olduğundan $\lvert \beta \rvert < \sqrt q$'dur. O zaman bütün $k$'ler için $\lvert \alpha \rvert^k \leq Cq^{k/2} + \lvert \beta \rvert^k \leq (C + 1)q^{k/2}$'dir. Büyük $k$ için bu yanlıştır. Demek ki $\lvert \alpha \rvert \leq \sqrt q$'dur ve $\lvert \alpha\beta \rvert = q$, $\lvert \alpha \rvert = \lvert \beta \rvert = \sqrt q$ verir. O zaman $\lvert \alpha^k + \beta^k \rvert \leq 2q^{k/2}$'dir, dolayısıyla $C = 2$ olanaklıdır. Herhangi bir sabitle kaba bir sınır kesin sonuç için yeterlidir, çünkü bütün $\mathbb{F}_{q^k}$ cisimleri üzerinde geçerlidir.
:::

::: solution exr:lpos-compute-l
1. $7^3 - 7^2 = 294$ polinom vardır ve her zaman $a_2 = 7$'dir.

| $a_1$ değeri | $0$ | $\pm1$ | $\pm2$ | $\pm3$ | $\pm4$ | $\pm5$ |
| --- | --- | --- | --- | --- | --- | --- |
| her işaret için $g$ sayısı | $42$ | $28$ | $42$ | $21$ | $28$ | $7$ |

Weil sınırı $\lvert a_1 \rvert \leq 2\sqrt7 = 5.29\dots$'dur ve olanaklı en büyük tam sayı olan $5$ ortaya çıkar.

2. $3^5 - 3^4 = 162$ polinom ve bunların $32$ farklı L-fonksiyonu vardır. Her zaman $a_3 = 3a_1$ ve $a_4 = 9$'dur. $a_1$ katsayısı $-3$'ten $3$'e, $a_2$ ise $-2$'den $7$'ye gider. Bağıntılar şunu söyler:
$$ L(u, g) = 9u^4 L\Bigl( \frac1{3u}, g \Bigr) . $$
Demek ki $u$ ile birlikte $\frac1{3u}$ da bir sıfırdır. Bu dönüşüm $\lvert u \rvert = 3^{-1/2}$ çemberini kendisine götürür ve çember üzerinde karmaşık eşlenik almadır. Bağıntılar sıfırların çember üzerinde olduğunu göstermez. Bir program bunu $32$ polinomun her biri için kontrol edebilir.
:::

::: solution exr:lpos-lean
```lean
import Mathlib.FieldTheory.ChevalleyWarning
import Mathlib.RingTheory.MvPolynomial.Homogeneous

open MvPolynomial

theorem exists_nontrivial_zero {K σ : Type*} [Field K] [Fintype K]
    [Fintype σ] {d : ℕ} (f : MvPolynomial σ K)
    (hf : f.IsHomogeneous d) (hd : d ≠ 0) (h : d < Fintype.card σ) :
    ∃ x : σ → K, x ≠ 0 ∧ eval x f = 0 := by
  classical
  obtain ⟨p, hp⟩ := CharP.exists K
  have h0 : eval (0 : σ → K) f = 0 := by
    rw [MvPolynomial.eval_zero]
    exact hf.coeff_eq_zero (by simpa using hd.symm)
  have hdvd : p ∣ Fintype.card { x : σ → K // eval x f = 0 } :=
    char_dvd_card_solutions p (lt_of_le_of_lt hf.totalDegree_le h)
  have hprime : p.Prime :=
    (CharP.char_is_prime_or_zero K p).resolve_right (CharP.char_ne_zero_of_finite K p)
  by_contra hne
  have hone : Fintype.card { x : σ → K // eval x f = 0 } = 1 := by
    rw [Fintype.card_eq_one_iff]
    refine ⟨⟨0, h0⟩, fun y => Subtype.ext ?_⟩
    by_contra hy
    exact hne ⟨y.1, hy, y.2⟩
  rw [hone] at hdvd
  exact hprime.one_lt.ne' (Nat.dvd_one.mp hdvd)
```
$0$ biricik sıfır olsaydı sıfırların sayısı $1$ olurdu. Chevalley ve Warning'in teoremi gereğince bu sayı $p$ asalına bölünür.
:::
