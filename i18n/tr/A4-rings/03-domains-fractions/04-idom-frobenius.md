---
title: Frobenius dönüşümü
source: content/A4-rings/03-domains-fractions/04-idom-frobenius.md
source_hash: "287506cc"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$\mathbb{Z}$ içinde $(a + b)^2 = a^2 + 2ab + b^2$ olur ve ortadaki terim can sıkar. Karakteristiği $2$ olan bir halkada bu terim $0$'dır, yani $(a + b)^2 = a^2 + b^2$ olur. Aynısı her $p$ asalı için olur: karakteristik $p$ iken $p$-inci kuvvet toplamlara saygı gösterir. Bu kısım $x \mapsto x^p$ dönüşümünü inceler ve sonuç olarak Fermat'nın küçük teoremini elde eder.

## p modülünde binom katsayıları

Eşlik eden ciltteki binom teoremi (@thm:binomial-theorem) her değişmeli $R$ halkasında geçerlidir ve ispatı aynı tümevarımdır:
$$ (a + b)^n = \sum_{k=0}^{n} \binom{n}{k} a^k b^{n-k} , $$
burada $\binom{n}{k}$ tam sayı [[binomial-coefficient|binom katsayısı]], $1$'in $\binom{n}{k} \cdot 1$ katı olarak işlev görür. İspat, terimleri toplamak için $ab = ba$ eşitliğini kullanır. $M_2(\mathbb{R})$ içinde formül $n = 2$ için yanlıştır.

::: lemma lem:idom-binomial-mod-p (Ortadaki katsayılar)
$p$ bir asal ve $0 < k < p$ olsun. O zaman $p$, $\binom{p}{k}$ sayısını böler.
:::

::: proof
$p! = \binom{p}{k} \, k! \, (p - k)!$ olur. $p$ asalı sol tarafı böler. $p$, $p$'den küçük sayıların çarpımı olan $k!$ ve $(p - k)!$ sayılarını bölmez, bu Öklid lemmasından (@thm:euclid-lemma) gelir. Öyleyse Öklid lemması bir kez daha uygulanınca $p$, $\binom{p}{k}$ sayısını böler.
:::

::: lean lem:idom-binomial-mod-p
:::

$p = 5$ için katsayılar $1, 5, 10, 10, 5, 1$'dir ve ortadaki dördü $5$'in katıdır. Asal olmayan $n = 4$ için katsayılar $1, 4, 6, 4, 1$'dir ve $6$, $4$'ün katı değildir.

## Frobenius dönüşümü

$R$, karakteristiği $p$ asalı olan değişmeli bir halka olsun. O zaman $0 < k < p$ için $\binom{p}{k} \cdot a = 0$ olur, dolayısıyla binom teoremindeki ortadaki bütün terimler sıfır olur:
$$ (a + b)^p = a^p + b^p . $$ {#eq:idom-freshman}
Ayrıca $R$ değişmeli olduğundan $(ab)^p = a^p b^p$ ve $1^p = 1$ olur.

::: definition def:idom-frobenius (Frobenius dönüşümü)
$R$, karakteristiği $p$ asalı olan değişmeli bir halka olsun. $\operatorname{Fr}(x) = x^p$ ile verilen $\operatorname{Fr} : R \to R$ dönüşümüne $R$'nin **Frobenius dönüşümü** (Frobenius map) denir.
:::

::: lean def:idom-frobenius
:::

::: proposition prop:idom-frobenius-hom (Frobenius dönüşümü bir homomorfizmadır)
$R$, karakteristiği $p$ asalı olan değişmeli bir halka olsun.

1. $\operatorname{Fr}$, $R$'den $R$'ye bir halka homomorfizmasıdır.
2. $R$ bir tamlık bölgesi ise $\operatorname{Fr}$ birebirdir.
3. $R$ sonlu bir cisim ise $\operatorname{Fr}$, $R$'den $R$'ye bir izomorfizmadır, yani $R$'nin bir [[automorphism|otomorfizmasıdır]].
:::

::: proof
1. Bu, @eq:idom-freshman ile $(ab)^p = a^p b^p$ ve $1^p = 1$ eşitliklerinin birleşimidir.
2. $\operatorname{Fr}$'nin çekirdeği, $x^p = 0$ olan $x$ elemanlarının kümesidir. Bir tamlık bölgesinde $x^p = 0$ eşitliği, üs üzerinden tümevarımla $x = 0$ verir. Çekirdeği $0$ olan bir homomorfizma birebirdir.
3. Bir cisim tamlık bölgesidir, bu yüzden 2. madde gereğince $\operatorname{Fr}$ birebirdir. Sonlu bir kümeden kendisine giden birebir dönüşüm örtendir.
:::

::: lean prop:idom-frobenius-hom
:::

Tümevarımla, her $k \geq 1$ için $(a + b)^{p^k} = a^{p^k} + b^{p^k}$ olur: $x \mapsto x^{p^k}$ dönüşümü, $\operatorname{Fr}$'nin $\operatorname{Fr}^k$ kuvvetidir. Ayrıca $\operatorname{Fr}$ farklara saygı gösterdiği için $(a - b)^p = a^p - b^p$ olur. Karakteristik $0$ iken böyle bir kural yoktur: $\mathbb{Z}$ içinde $(1 + 1)^2 = 4 \neq 2$.

## Fermat'nın küçük teoremi

$\mathbb{F}_p$ üzerinde Frobenius dönüşümü birim dönüşümdür. Bu, Fermat'nın küçük teoremidir.

::: corollary cor:idom-fermat (Fermat'nın küçük teoremi)
$p$ bir asal olsun. O zaman $\mathbb{F}_p$ içindeki her $a$ için $a^p = a$ olur. Dolayısıyla her $a$ tam sayısı için $a^p \equiv a \pmod p$ olur.
:::

::: proof
$\mathbb{F}_p$'nin Frobenius dönüşümü bir homomorfizmadır, bu yüzden $1$'i sabit tutar ve toplamlara saygı gösterir. Böylece $m \geq 0$ için $\operatorname{Fr}(m \cdot 1) = \operatorname{Fr}(1 + \dots + 1) = \operatorname{Fr}(1) + \dots + \operatorname{Fr}(1) = m \cdot 1$ olur. $\mathbb{F}_p$'nin her elemanı böyle bir $m \cdot 1$ katıdır.
:::

::: lean cor:idom-fermat
:::

$a$ üzerinde tümevarım olarak yazılırsa ispat, $(a + 1)^p = a^p + 1 = a + 1$ der. Eşlik eden cilt aynı teoremi, sıfırdan farklı sınıfların bir permütasyonuyla, $p \nmid a$ için $a^{p-1} \equiv 1$ biçiminde ispatlamıştı (@thm:fermat-little). İki biçim aynıdır: $a$ ile çarpın ya da $\mathbb{F}_p$ tamlık bölgesinde $a$'yı sadeleştirin. Demek ki [[fermat-little-theorem|Fermat'nın küçük teoremi]] Frobenius dönüşümüyle ilgili bir olgudur ve @exr:idom-gauss-fermat yukarıdaki ispatın Gauss'a ait biçimini verir.

Karakteristiği $p$ olan bir $F$ cisminde, $\operatorname{Fr}$'nin sabit tuttuğu elemanlar $x^p - x$ polinomunun kökleridir. Asal cisim $\mathbb{F}_p$'nin $p$ elemanı, @cor:idom-fermat gereğince köktür. @prop:idom-roots gereğince başka kök yoktur. Yani $F$'nin, Frobenius dönüşümünün sabit tuttuğu elemanları tam olarak asal cismi oluşturur.

::: example ex:idom-frobenius-f9 ($\mathbb{F}_9$ cisminin Frobenius dönüşümü)
@ex:rquo-f9 içindeki gibi $\mathbb{F}_9 = \mathbb{F}_3[x]/(x^2 + 1)$ olsun ve $\alpha^2 = -1$ alalım. O zaman $\alpha^3 = \alpha^2 \alpha = -\alpha$ olur ve $\mathbb{F}_3$ içindeki her $a$, $b$ için şu eşitlik vardır:
$$ \operatorname{Fr}(a + b\alpha) = a^3 + b^3 \alpha^3 = a - b\alpha , $$
Bu, @eq:idom-freshman ve @cor:idom-fermat gereğince doğrudur. Böylece $\operatorname{Fr}$, $0$, $1$ ve $2$'yi sabit tutar; $\alpha$ ile $2\alpha$'yı, $1 + \alpha$ ile $1 + 2\alpha$'yı, $2 + \alpha$ ile $2 + 2\alpha$'yı yer değiştirir (@fig:idom-frobenius). @prop:idom-frobenius-hom içinde söylendiği gibi bu bir permütasyondur ve $\operatorname{Fr}^2$ birim dönüşümdür. $\beta = 1 + \alpha$ için $\beta^3 = 1 - \alpha = 1 + 2\alpha$ olur. Gerçekten $\beta^3 = \beta \cdot \beta^2 = (1 + \alpha) \cdot 2\alpha = 2\alpha + 2\alpha^2 = 1 + 2\alpha$.
:::

::: figure fig:idom-frobenius {fig=a4-idom-frobenius width=0.6}
$\mathbb{F}_9$'un dokuz elemanı $a + b\alpha$; $a$ sütunu, $b$ satırı belirler. $x \mapsto x^3$ Frobenius dönüşümü, asal cisim $\mathbb{F}_3$ olan boyalı en alt satırı sabit tutar. Çift oklarla gösterildiği gibi üstteki iki satırı birbiriyle yer değiştirir.
:::

Frobenius dönüşümü karmaşık eşlenik almaya benzer. İkisi de burada mertebesi $2$ olan otomorfizmalardır: $\mathbb{C}$, $\mathbb{R}$'den nasıl elde ediliyorsa $\mathbb{F}_9$ da $\mathbb{F}_3$'ten $-1$'in bir karekökü ile öyle elde edilir. İkisi de küçük cismi sabit tutar ve kökün işaretini değiştirir.

::: pitfall pit:idom-frobenius-not-onto (Frobenius dönüşümü örten olmak zorunda değildir)
Karakteristiği $p$ olan sonsuz bir tamlık bölgesinde Frobenius dönüşümü bazı elemanları kaçırabilir. $\mathbb{F}_p[x]$ içinde @cor:idom-fermat şunu verir:
$$ \operatorname{Fr}(a_0 + a_1 x + \dots + a_n x^n) = a_0 + a_1 x^p + \dots + a_n x^{np} . $$
Yani $\operatorname{Fr}$'nin görüntüsü $x^p$ cinsinden polinomların kümesidir ve $x$ bu kümede değildir. @exr:idom-frobenius-onto, aynısının @sec:idom-fractions içindeki $\mathbb{F}_p(x)$ cisminde de olduğunu gösterir.
:::

::: check chk:idom-frobenius
1. Karakteristiği $3$ olan değişmeli bir halkada $(a + b)^3$ ifadesini, karakteristiği $2$ olan bir halkada $(a + b)^4$ ifadesini açın.
2. $3^{13}$ sayısını $13$ modülünde, $2^{100}$ sayısını $7$ modülünde hesaplayın; hesap makinesi kullanmayın.
3. @ex:idom-frobenius-f9 içindeki $\mathbb{F}_9$ cisminde $\operatorname{Fr}(2 + \alpha)$ ve $(1 + \alpha)^9$ değerlerini bulun.
4. $\mathbb{Z}/6$ içinde $x \mapsto x^2$ dönüşümü bir halka homomorfizması mıdır? $x \mapsto x^3$ dönüşümü müdür?
:::
