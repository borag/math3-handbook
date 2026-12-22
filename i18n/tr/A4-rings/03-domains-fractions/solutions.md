---
title: Çözümler
source: content/A4-rings/03-domains-fractions/solutions.md
source_hash: "9dd0ad80"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:idom-domains
1. $\mathbb{Z}/9$ bir tamlık bölgesi değildir, çünkü $3 \cdot 3 = 0$. $\mathbb{Z}/11$ bir tamlık bölgesidir, çünkü $11$ asaldır. $\mathbb{Z}[x]/(x^2)$ içinde $x$'in sınıfı $\alpha$ sıfır değildir ama $\alpha \cdot \alpha = 0$. $\mathbb{Q} \times \mathbb{Q}$ içinde $(1, 0)(0, 1) = (0, 0)$. Yani yalnızca $\mathbb{Z}/11$ bir tamlık bölgesidir.
2. $c = 4$, $a = 0$ ve $b = 3$ alın. O zaman $ac = 0$ ve $bc = 12 = 0$.
3. $x = 1, 2, 3$ için $4x$ değerleri $4, 8, 1$'dir. Yani $4^{-1} = 3$.
4. $x^2 + x = x(x + 1)$ polinomu $x = 0, 2, 3, 5$ için $0$'dır. Bunlar derecesi $2$ olan bir polinomun dört köküdür, ama $\mathbb{Z}/6$ bir tamlık bölgesi değildir, bu yüzden @prop:idom-roots uygulanmaz.
:::

::: answer chk:idom-quadratic
1. $(2 + \sqrt 3)(5 - 2\sqrt 3) = 10 - 4\sqrt 3 + 5\sqrt 3 - 6 = 4 + \sqrt 3$. Normlar $4 - 3 = 1$, $25 - 12 = 13$ ve $16 - 3 = 13$'tür ve $1 \cdot 13 = 13$.
2. $a^2 + 5b^2 = 9$ olmalı. O zaman $b = 0$ ve $a = \pm 3$, ya da $b = \pm 1$ ve $a = \pm 2$. Elemanlar $\pm 3$ ve $\pm 2 \pm \sqrt{-5}$'tir, toplam altı tane.
3. $N(3 + 2\sqrt 2) = 9 - 8 = 1$, bu yüzden ters, eşlenik olan $3 - 2\sqrt 2$'dir. $(1 + \sqrt 2)^2 = 3 + 2\sqrt 2$ olduğundan ters $(1 + \sqrt 2)^{-2}$'dir.
4. Hayır. $3 = (1 + \sqrt{-5})y$ olsaydı $9 = 6N(y)$ olurdu, ama $6$, $9$'u bölmez.
:::

::: answer chk:idom-characteristic
1. Karakteristikler $3$, $6$ ve $3$'tür. Son halkada $3 \cdot 1$, $(3)$ idealindedir, ama $1$ ve $2$ değildir, çünkü $1/3$ ve $2/3$ Gauss tam sayısı değildir.
2. Hayır, çünkü $10$ asal değildir (@thm:idom-characteristic). $10a = 0$ olduğundan $25a = 5a + 2 \cdot 10a = 5a$.
3. $15$ elemanlı bir tane yoktur, çünkü $15$ bir asalın kuvveti değildir (@cor:idom-finite-domain-size). $49$ elemanlı bir tane vardır: $\mathbb{F}_7$ içindeki kareler $0, 1, 2, 4$'tür, bu yüzden $x^2 - 3$ polinomunun $\mathbb{F}_7$ içinde kökü yoktur ve $\mathbb{F}_7[x]/(x^2 - 3)$ bir cisimdir.
:::

::: answer chk:idom-frobenius
1. @eq:idom-freshman gereğince $(a + b)^3 = a^3 + b^3$. Karakteristik $2$ iken $(a + b)^4 = \big((a + b)^2\big)^2 = (a^2 + b^2)^2 = a^4 + b^4$.
2. @cor:idom-fermat gereğince $3^{13} \equiv 3 \pmod{13}$. $2^3 = 8 \equiv 1 \pmod 7$ olduğundan $2^{100} = (2^3)^{33} \cdot 2 \equiv 2 \pmod 7$.
3. $\operatorname{Fr}(2 + \alpha) = 2 - \alpha = 2 + 2\alpha$. $\operatorname{Fr}^2$ birim dönüşüm olduğundan $(1 + \alpha)^9 = \operatorname{Fr}^2(1 + \alpha) = 1 + \alpha$.
4. $x \mapsto x^2$ dönüşümü değildir, çünkü $(1 + 1)^2 = 4$ ama $1^2 + 1^2 = 2$. $x \mapsto x^3$ dönüşümü $\mathbb{Z}/6$'nın birim dönüşümüdür, çünkü $x^3 - x = (x - 1)x(x + 1)$ üç ardışık tam sayının çarpımıdır, yani $6$'nın katıdır. Dolayısıyla $6$ asal olmadığı hâlde bir halka homomorfizmasıdır.
:::

::: answer chk:idom-fractions
1. $(a, b)$ ikilisi, $3a = b$ olduğunda $(1, 3)$ ile bağıntılıdır. Bu, $(2, 6)$, $(-1, -3)$ ve $(5, 15)$ için geçerlidir, ama $(3, 1)$ için geçerli değildir.
2. $\dfrac{1}{x} + \dfrac{1}{x + 1} = \dfrac{2x + 1}{x^2 + x}$ ve $\dfrac{x}{x + 1} \cdot \dfrac{x + 1}{x^2} = \dfrac{x(x + 1)}{x^2(x + 1)} = \dfrac{1}{x}$.
3. $\dfrac{2 + i}{1 + i} = \dfrac{(2 + i)(1 - i)}{2} = \dfrac32 - \dfrac12 i$ ve $\dfrac{1}{1 + \sqrt 2} = \dfrac{1 - \sqrt 2}{-1} = -1 + \sqrt 2$.
:::

::: answer chk:idom-universal
1. Evet. Çekirdekte $f \neq 0$ polinomu olsaydı $\pi$ onun kökü olurdu. Yani $\Phi$ vardır ve $(x^2 + 1)/(x - 3)$ ifadesini $(\pi^2 + 1)/(\pi - 3)$ ifadesine götürür.
2. Dönüşüm birebir değildir: $x - 2 \neq 0$ elemanını $0$'a götürür. Bir genişleme $1/(x - 2)$ ifadesini $0$'ın bir tersine götürmek zorunda kalırdı.
3. @cor:idom-smallest-field ve @sec:idom-fractions içindeki hesaba göre, $r$ ve $s$ rasyonel olmak üzere $r + s\sqrt{-5}$ sayılarının oluşturduğu $\mathbb{Q}(\sqrt{-5})$ cismi.
:::

::: answer chk:idom-localization
1. $3$'ün kuvvetleri, $\{1\} \cup 2\mathbb{Z}$ kümesi ve tek sayılar çarpımsal kümelerdir. İkincisi $0$ içerir, bu yüzden kesirler halkası vermez. $\{1, 2, 3\}$ kümesi çarpımsal küme değildir, çünkü $2 \cdot 2 = 4$ içinde değildir.
2. Kesir en sade biçimdedir ve $3 \mid 21$, bu yüzden $\mathbb{Z}_{(3)}$ içinde değildir. $5 \nmid 21$ olduğundan $\mathbb{Z}_{(5)}$ içindedir. Orada tersinir eleman değildir, çünkü $5 \mid 10$ (@prop:idom-local).
3. $\tfrac{18}{5} = 3^2 \cdot \tfrac25$; $k = 2$ ve tersinir eleman $\tfrac25$.
:::

## Alıştırmalar

::: solution exr:idom-is-domain
1. $\mathbb{Z}/15$ bir tamlık bölgesi değildir, çünkü $3 \cdot 5 = 0$. $\mathbb{Z}/13$, @prop:idom-zn-domain gereğince bir tamlık bölgesidir.
2. Tamlık bölgesi değildir: $2$ ve $2$ sabitleri sıfırdan farklıdır ve $2 \cdot 2 = 0$.
3. Tamlık bölgesi değildir: $(1, 0)(0, 1) = (0, 0)$.
4. Tamlık bölgesidir. Küme $1$'i içerir ve $(a + 2bi)(c + 2ei) = (ac - 4be) + 2(ae + bc)i$ olduğundan $\mathbb{C}$ cisminin bir alt halkasıdır. Bir cismin alt halkasında sıfır bölen yoktur.
5. Tamlık bölgesi değildir: köşegen elemanları $1, 0$ ve $0, 1$ olan köşegen matrislerin çarpımı $0$'dır.
:::

::: solution exr:idom-char-product
1. $\mathbb{Z}/4 \times \mathbb{Z}/6$ içinde ancak ve ancak $4 \mid n$ ve $6 \mid n$ ise $n(1, 1) = (0, 0)$ olur, yani karakteristik $12$'dir. Aynı biçimde $\mathbb{Z}/5 \times \mathbb{Z}/5$ halkasının karakteristiği $5$'tir. $\mathbb{Z} \times \mathbb{Z}/2$ içinde $n \neq 0$ için $\mathbb{Z}$ içinde $n \cdot 1 \neq 0$'dır, bu yüzden karakteristik $0$'dır.
2. $\mathbb{Z} \to R$ dönüşümünün çekirdeği $m\mathbb{Z}$'dir, yani ancak ve ancak $m \mid k$ ise $k \cdot 1_R = 0$ olur. Dolayısıyla ancak ve ancak $m \mid k$ ve $n \mid k$ ise $k(1_R, 1_S) = 0$ olur. Bu koşulu sağlayan en küçük $k > 0$, $\operatorname{lcm}(m, n)$'dir.
3. Hiçbiri, çünkü sıfırdan farklı iki halkanın her çarpımında $(1, 0)(0, 1) = 0$'dır.
:::

::: solution exr:idom-units-sqrt-minus-two
Burada $N(a + b\sqrt{-2}) = a^2 + 2b^2$.

1. Norm $1$ için $b = 0$ ve $a = \pm 1$ gerekir. Tersinir elemanlar $\pm 1$'dir.
2. Norm $2$, $\pm \sqrt{-2}$ verir. Norm $3$, $\pm 1 \pm \sqrt{-2}$ verir. Norm $6$ için $b = \pm 1$ ve $a^2 = 4$ gerekir, yani $\pm 2 \pm \sqrt{-2}$ elde edilir.
3. $\sqrt{-2}\,(1 - \sqrt{-2}) = \sqrt{-2} - (-2) = 2 + \sqrt{-2}$. Aynı biçimde $2 - \sqrt{-2} = -\sqrt{-2}\,(1 + \sqrt{-2})$. Ayrıca $2 = -(\sqrt{-2})^2$ ve $3 = (1 + \sqrt{-2})(1 - \sqrt{-2})$. Yani $6$'nın iki çarpanlara ayrılışı da $-1$ tersinir elemanı farkıyla aynı dört çarpana ayrılır: $\sqrt{-2}$, $\sqrt{-2}$, $1 + \sqrt{-2}$ ve $1 - \sqrt{-2}$. $\mathbb{Z}[\sqrt{-5}]$ içinde normu $2$ ya da $3$ olan eleman yoktur. Bu yüzden normları $4$, $9$ ve $6$ olan $2$, $3$ ve $1 \pm \sqrt{-5}$ daha küçük çarpanlara ayrılmaz ve $6$'nın iki çarpanlara ayrılışı birbirinden farklı kalır.
:::

::: solution exr:idom-norm-mult
1. Sol taraf $a^2c^2 - da^2e^2 - db^2c^2 + d^2b^2e^2$'dir. Sağ taraf
$$ a^2c^2 + 2dabce + d^2b^2e^2 - d(a^2e^2 + 2abce + b^2c^2) , $$
ifadesidir ve $\pm 2dabce$ terimleri birbirini götürür. İki taraf eşittir.
2. $(1 + 2i)(2 + 3i) = -4 + 7i$ ve $(1 + 2i)(2 - 3i) = 8 + i$. İkisinin de normu $5 \cdot 13 = 65$'tir. Yani $65 = 4^2 + 7^2 = 8^2 + 1^2$.
3. $(3 + \sqrt 2)^2 = 11 + 6\sqrt 2$ elemanının normu $7 \cdot 7 = 49$'dur. Yani $u = 11$ ve $v = 6$: $121 - 72 = 49$.
:::

::: solution exr:idom-sqrt3-units
1. $N(2 + \sqrt 3) = 4 - 3 = 1$, bu yüzden $2 + \sqrt 3$ tersi $2 - \sqrt 3$ olan bir tersinir elemandır. $2 + \sqrt 3 > 1$ olduğundan kuvvetleri artar, yani hepsi farklı tersinir elemanlardır.
2. $a^2 - 3b^2 \equiv a^2 \pmod 3$ ve $3$ modülünde kareler $0$ ve $1$'dir. $-1 \equiv 2 \pmod 3$ olduğundan hiçbir elemanın normu $-1$ değildir.
3. $\varepsilon = 2 + \sqrt 3$ olsun. $v = a + b\sqrt 3$, $v > 1$ olan bir tersinir eleman olsun. 2. madde gereğince $v\bar v = 1$, yani $0 < \bar v < 1$. @prop:idom-sqrt2-units içindeki gibi $2a = v + \bar v > 0$ ve $2b\sqrt 3 = v - \bar v > 0$. Dolayısıyla $a, b \geq 1$ ve $a^2 = 1 + 3b^2 \geq 4$ olduğundan $a \geq 2$. Yani $v \geq 2 + \sqrt 3 = \varepsilon$. @prop:idom-sqrt2-units ispatının ikinci paragrafı şimdi kelimesi kelimesine uygulanır: her tersinir eleman $\pm \varepsilon^n$ biçimindedir.
:::

::: solution exr:idom-finite-char
1. $(R, +)$ grubunda $1$'in mertebesi $m$, $m \cdot 1 = 0$ olan en küçük $m > 0$'dır, yani $m = \operatorname{char} R$. Lagrange teoremine göre $m$, $n$'yi böler.
2. $q$, $n$'yi bölen bir asal olsun. @thm:act-cauchy gereğince $R$ içinde $q \cdot a = 0$ olan bir $a \neq 0$ vardır. O zaman $(q \cdot 1)a = 0$ ve $a \neq 0$'dır. $R$ bir tamlık bölgesi olduğundan $q \cdot 1 = 0$ olur. Yani $p \mid q$ ve $q = p$. $n$'nin her asal çarpanı $p$'dir, yani $n$, $p$'nin bir kuvvetidir.
3. $\mathbb{Z}/6 \times \mathbb{Z}/2$ halkasının $12$ elemanı vardır ve @exr:idom-char-product gereğince karakteristiği $\operatorname{lcm}(6, 2) = 6$'dır.
:::

::: solution exr:idom-frac-gaussian
1. $\mathbb{Q}(i)$ kümesi $0$ ve $1$'i içerir; toplamlar, negatifler ve çarpımlar altında kapalıdır. $r + si \neq 0$ için $(r - si)/(r^2 + s^2)$ tersi $\mathbb{Q}(i)$ içindedir. Yani $\mathbb{C}$'nin bir alt cismidir. $m \geq 1$, $r$ ve $s$'nin ortak paydası olsun. O zaman $a$ ve $b$ tam sayı olmak üzere $r + si = (a + bi)/m$. $\mathbb{Z}[i] \to \mathbb{Q}(i)$ içerme dönüşümü birebirdir, bu yüzden $\Phi$ vardır ve birebirdir. $x/y$ ifadesini $x/y$ karmaşık sayısına götürür, bu yüzden örtendir.
2. $\dfrac{3 + 4i}{1 - 2i} = \dfrac{(3 + 4i)(1 + 2i)}{5} = \dfrac{-5 + 10i}{5} = -1 + 2i$. Yani $1 - 2i$, $3 + 4i$'yi böler ve $3 + 4i = (1 - 2i)(-1 + 2i)$. Ayrıca $\dfrac{2 + i}{1 + i} = \dfrac32 - \dfrac12 i$ bir Gauss tam sayısı değildir, bu yüzden $1 + i$, $2 + i$'yi bölmez. Normlar da bunu gösterir: $2 \nmid 5$.
:::

::: solution exr:idom-frac-x2
1. $R$, $1$'i içerir. Çift polinomların toplamları ve negatifleri çifttir ve $x^{2i}x^{2j} = x^{2(i + j)}$. Yani $R$, $F[x]$ tamlık bölgesinin bir alt halkasıdır, dolayısıyla bir tamlık bölgesidir.
2. $f, g \in R$ ve $g \neq 0$ olmak üzere $x = f/g$ olsun. O zaman $f = xg \neq 0$. Ama $\deg f$ çift, $\deg(xg) = 1 + \deg g$ ise tek sayıdır. Bu olamaz.
3. $f, g \in R$ için $h = f/g$ ise $h(-x) = f(-x)/g(-x) = f/g = h$. Tersine, $h = f/g$ ve $h(-x) = h(x)$ olsun. $G = g(x)g(-x)$ ve $H = f(x)g(-x)$ alın. O zaman $G \neq 0$, $h = H/G$ ve $G(-x) = G(x)$. Ayrıca $H = hG$, yani $H(-x) = h(-x)G(-x) = H(x)$. $P(-x) = P(x)$ olan bir polinomda üssü tek sayı olan kuvvetlerin her $c$ katsayısı için $c = -c$ olur. $F$ içinde $2 \neq 0$ olduğundan $c = 0$. Yani $G$ ve $H$, $R$ içindedir ve $h \in L$.

Karakteristik $2$ iken her $h$ için $h(-x) = h(x)$'tir, ama $x \notin L$. Yani $F$ üzerindeki koşul gereklidir.
:::

::: solution exr:idom-zp-ideals
1. $I \neq (0)$ bir ideal olsun. @eq:idom-zp-form gereğince $I$'nın sıfırdan farklı her elemanı, $u$ tersinir eleman olmak üzere $p^k u$ biçimindedir. $k$'si en küçük olanı alın. O zaman $p^k = (p^k u)u^{-1} \in I$, yani $p^k\mathbb{Z}_{(p)} \subseteq I$. $I$'nın sıfırdan farklı her $p^j v$ elemanında $j \geq k$'dir, yani $p^k \cdot p^{j - k}v$'ye eşittir. Demek ki $I = p^k\mathbb{Z}_{(p)}$. $k$ sayısı tektir: $l > k$ için $p^k = p^l c$ ise $c = 1/p^{l - k}$ olur ve bu $\mathbb{Z}_{(p)}$ içinde değildir.
2. Her ideal $(0)$ ya da $(p^k)$ biçimindedir, yani esastır. $k \leq l$ için $(p^l) \subseteq (p^k)$, yani herhangi iki ideal karşılaştırılabilir.
3. $M = p\mathbb{Z}_{(p)}$ olmak üzere $\mathbb{Z}$'yi bölüm halkasına $n \mapsto n + M$ ile götürün. Dönüşüm örtendir. $p \nmid b$ olan $a/b$ için $bc \equiv 1 \pmod p$ olan bir $c$ alın. O zaman $a/b - ac = a(1 - bc)/b$, $M$ içindedir. Çekirdek, $n \in M$ olan $n$'lerin kümesidir, yani $p\mathbb{Z}$. @thm:rquo-first-isomorphism gereğince bölüm halkası, $p$ elemanlı bir cisim olan $\mathbb{Z}/p$'nin bir kopyasıdır.
:::

::: solution exr:idom-universal-localization
1. $\Phi$ varsa $\Phi(a/s)\varphi(s) = \Phi(a/s)\Phi(s/1) = \Phi(a/1) = \varphi(a)$, yani $\Phi(a/s) = \varphi(a)\varphi(s)^{-1}$. Bu teklik ispatıdır. Varlık için bu formülü tanım olarak kullanın. $a/s = b/t$ ise $at = bs$, yani $\varphi(a)\varphi(t) = \varphi(b)\varphi(s)$. Aynı değeri bulmak için $\varphi(s)^{-1}\varphi(t)^{-1}$ ile çarpın. $\Phi$'nin toplamları ve çarpımları koruduğunun ispatı, @thm:idom-universal ispatındaki hesaptır; yalnızca $\varphi(b)^{-1}$ yerine $\varphi(s)^{-1}$ gelir.
2. $S = R \setminus \{0\}$ için $S^{-1}R = \operatorname{Frac} R$. $T$ bir cisimse ve $\varphi$ birebirse, $s \neq 0$ olan her $\varphi(s)$, $T$'nin sıfırdan farklı bir elemanıdır, yani tersinirdir.
3. $\mathbb{Z} \to \mathbb{Z}/5$ için tek homomorfizma $n \mapsto \bar n$'dir (@prop:rng-from-z). $\bar 2$'nin tersi $\bar 3$ olduğundan 1. madde tek bir homomorfizma verir: $m/2^k \mapsto \overline{m \cdot 3^k}$. Bir $\Phi : \mathbb{Z}[\tfrac12] \to \mathbb{Z}/4$ homomorfizması $\Phi(\tfrac12) \cdot \bar 2 = \bar 1$ verirdi. Ama her $y$ için $\bar 2 \cdot y$, $\bar 0$ ya da $\bar 2$'dir.
:::

::: solution exr:idom-frobenius-onto
1. @prop:idom-frobenius-hom gereğince $\operatorname{Fr}$ birebirdir. Sonlu bir kümeden kendisine giden birebir dönüşüm örtendir. Yani $F$ içindeki her $y$, tek bir $x$ için $x^p$'dir. $\mathbb{F}_9$ içinde $\operatorname{Fr}(a + b\alpha) = a - b\alpha$, $a = 0$ ve $b = -1 = 2$ için $\alpha$'ya eşittir. Yani $\alpha$'nın küpkökü $2\alpha$'dır. Kontrol: $(2\alpha)^3 = 8\alpha^3 = 2 \cdot (-\alpha) = \alpha$.
2. $f, g \in \mathbb{F}_p[x]$ ve $g \neq 0$ olmak üzere $x = (f/g)^p$ olsun. O zaman $f^p = xg^p$. Sol tarafın derecesi $p \deg f$'dir, yani $p$'nin katıdır. Sağ tarafın derecesi $1 + p\deg g$'dir ve $p$'ye bölününce kalan $1$'dir. Bu olamaz.
3. $\operatorname{Fr}$, bir cisimden çıkan bir halka homomorfizmasıdır, bu yüzden birebirdir (@prop:rng-hom-from-field). 2. madde gereğince $x$, görüntüsünde değildir.
:::

::: solution exr:idom-finite-ideals
1. $(a) \supseteq (a^2) \supseteq (a^3) \supseteq \cdots$ ideallerinin hepsi farklı olamaz. Yani bir $n < m$ için $(a^n) = (a^m)$. O zaman $(a^{n+1})$ ikisinin arasındadır, dolayısıyla $(a^n) = (a^{n+1})$.
2. $a^n \in (a^{n+1})$, yani bir $r$ için $a^n = ra^{n+1}$. O zaman $a^n(1 - ra) = 0$. Tamlık bölgesinde $a^n \neq 0$ olduğundan $ra = 1$. Yani sıfırdan farklı her eleman tersinirdir ve $R$ bir cisimdir.
3. $\mathbb{Z}/4$ halkasının $(0)$, $(2)$ ve $\mathbb{Z}/4$ olmak üzere üç ideali vardır ve $2$ tersinir değildir. 2. maddenin istediği gibi bir tamlık bölgesi değildir.
:::

::: solution exr:idom-subrings-q
1. @thm:bezout gereğince $ua + vb = 1$ olan $u$ ve $v$ tam sayıları vardır. O zaman $1/b = u \cdot (a/b) + v$ ve bu $A$ içindedir.
2. $S$, $1$'i içerir ve $P$ içindeki asalların iki çarpımının çarpımı yine böyle bir çarpımdır. Yani $S$ bir çarpımsal kümedir ve $0 \notin S$. Her $p_j \in P$ olmak üzere $s = p_1 \cdots p_r$ ise $1/s = (1/p_1) \cdots (1/p_r) \in A$, yani $a/s \in A$. Tersine, $A$ içindeki $a/b$ en sade biçimde olsun ve $b > 0$ olsun. 1. madde gereğince $1/b \in A$. $b$'yi bölen her $p$ asalı için $1/p = (b/p) \cdot (1/b) \in A$, yani $p \in P$. Demek ki $b \in S$ ve $a/b \in S^{-1}\mathbb{Z}$.
3. Her $P$ asal kümesi $S^{-1}\mathbb{Z}$ halkasını verir ve bu halkanın asal kümesi yine $P$'dir. Gerçekten de $1/q = a/s$ ve $s \in S$ ise $s = qa$, yani $q$ asalı $s$'yi böler ve @thm:euclid-lemma gereğince $q \in P$. Böylece $A \mapsto P$ bir birebir eşlemedir. Boş küme $\mathbb{Z}$'yi, bütün asallar kümesi $\mathbb{Q}$'yu, $3$ dışındaki bütün asallar kümesi $\mathbb{Z}_{(3)}$'ü verir.
:::

::: solution exr:idom-gauss-fermat
1. $k$ üzerinden tümevarımla. $k = 1$ durumu açıktır. $k \geq 2$ için $a = a_1 + \dots + a_{k-1}$ ve $b = a_k$ ile @eq:idom-freshman, $(a_1 + \dots + a_k)^p = (a_1 + \dots + a_{k-1})^p + a_k^p$ verir. Sonra tümevarım varsayımını uygulayın.
2. $\mathbb{Z}/p$ içinde çalışın. $a$ terimle $\bar a = \bar 1 + \dots + \bar 1$, yani 1. madde gereğince $\bar a^p = \bar 1^p + \dots + \bar 1^p = \bar a$.
3. $e_1 + \dots + e_k = p$ ve her $e_j < p$ olmak üzere $c = p!/(e_1! \cdots e_k!)$ olsun. O zaman $c \cdot e_1! \cdots e_k! = p!$ ve $p$, $p!$'i böler. Her $e_j!$, $p$'den küçük pozitif tam sayıların çarpımıdır, bu yüzden @thm:euclid-lemma gereğince $p$ onu bölmez. Yani $p \mid c$. Gauss, 1. maddeyi bundan bizim tümevarımımız olmadan çıkarır [@gauss1801, Madde 51].
4. $a^p$ dizgi vardır ve bunlardan $a$ tanesi tek bir harf kullanır. Devirli kaydırma $\sigma$, son harfi öne taşır ve $\sigma^p$ birim dönüşümdür. Yani $\langle \sigma \rangle$ grubunun mertebesi $1$ ya da $p$'dir ve her yörüngenin $1$ ya da $p$ elemanı vardır. $\sigma$ tarafından sabit bırakılan bir dizginin bütün harfleri eşittir. Yani geri kalan $a^p - a$ dizgi $p$ elemanlı yörüngelere ayrılır ve $p \mid a^p - a$.
:::

::: solution exr:idom-pell
1. Normu $1$ olan bir eleman, @prop:idom-units-norm gereğince tersinirdir ve $x^2 - dy^2 = 1$ eşitliği tam olarak $N(x + y\sqrt d) = 1$ demektir. @prop:idom-norm-multiplicative gereğince $N$, tersinir elemanlar grubundan $\{1, -1\}$'e bir homomorfizmadır. Çekirdeği, yani normu $1$ olan tersinir elemanlar, indeksi $1$ ya da $2$ olan bir alt gruptur.
2. $\pm u$, $\pm u^{-1}$ elemanlarından biri $1$'den büyüktür, yani $1$'den büyük tersinir elemanlar vardır. @prop:idom-sqrt2-units içindeki gibi, $a + b\sqrt d > 1$ olan bir tersinir elemanda $a, b \geq 1$'dir. Verilen bir tersinir elemanın altında bu tür yalnızca sonlu sayıda eleman vardır. Yani en küçük bir $\varepsilon > 1$ tersinir elemanı vardır. @prop:idom-sqrt2-units ispatının ikinci paragrafı $\pm \varepsilon^n$ tersinir elemanlarını verir.
3. $1$'den büyük tersinir elemanlarda $a = \sqrt{db^2 \pm 1}$'dir, yani daha büyük $b$ daha büyük bir tersinir eleman verir. Bu yüzden $\varepsilon$'un $b$'si, $7b^2 + 1$ ya da $7b^2 - 1$'in kare olduğu en küçük $b \geq 1$ değeridir. $b = 1, 2$ için $8, 6, 29, 27$ bulunur ve hiçbiri kare değildir. $b = 3$ için $7 \cdot 9 + 1 = 64 = 8^2$. Yani $\varepsilon = 8 + 3\sqrt 7$ ve normu $1$'dir. $a^2 - 7b^2 \equiv a^2 \pmod 7$ ve $7$ modülünde kareler $0, 1, 2, 4$ olduğundan hiçbir elemanın normu $-1 \equiv 6$ değildir.
4. $29718^2 = 883159524$ ve $61 \cdot 3805^2 = 61 \cdot 14478025 = 883159525$, yani $N(\varepsilon) = -1$. O zaman $N(\varepsilon^n) = (-1)^n$, dolayısıyla normu $1$ olan ve $1$'den büyük tersinir elemanlar $m \geq 1$ için $\varepsilon^{2m}$'dir. En küçüğü şudur:
$$ \varepsilon^2 = 1766319049 + 226153980\sqrt{61} , $$
yani $x = 1766319049$ ve $y = 226153980$.
:::

::: solution exr:idom-units-compute
1. `FundamentalUnit(100000)` şu $\varepsilon$ değerlerini verir: $1 + \sqrt 2$, $2 + \sqrt 3$, $2 + \sqrt 5$, $5 + 2\sqrt 6$, $8 + 3\sqrt 7$ ve $18 + 5\sqrt{13}$. `Units(100000)` sırasıyla $58$, $38$, $38$, $22$, $18$ ve $14$ tersinir eleman döndürür. Her $u$ tersinir elemanı için `Div` ile $\varepsilon$'a ya da $\bar\varepsilon$'a tekrar tekrar bölmek $\pm 1$'e ulaşır, yani $u = \pm \varepsilon^n$.
2. $\varepsilon$'ların normları $-1$, $1$, $-1$, $1$, $1$ ve $-1$'dir. Yani $d = 2, 5, 13$ için normu $-1$ olan tersinir elemanlar vardır, $d = 3, 6, 7$ için yoktur.
3. `Factorizations` şunları verir:
$$ 6 = 2 \cdot 3 = (1 + \sqrt{-5})(1 - \sqrt{-5}), \qquad 9 = 3 \cdot 3 = (2 + \sqrt{-5})(2 - \sqrt{-5}), $$
$$ 14 = 2 \cdot 7 = (3 + \sqrt{-5})(3 - \sqrt{-5}), \qquad 21 = 3 \cdot 7 = (4 + \sqrt{-5})(4 - \sqrt{-5}) = (1 + 2\sqrt{-5})(1 - 2\sqrt{-5}) . $$
Dört sayının da birden fazla çarpanlara ayrılışı vardır ve $21$'in üç tanesi vardır.
:::
