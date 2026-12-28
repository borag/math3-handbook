---
title: Teorem
source: content/P5-information-theory/04-equipartition/02-aepr-theorem.md
source_hash: "34339717"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$X_1, X_2, \ldots$, $\mathcal{X}$ üzerinde dağılımı $p$ olan bağımsız harfler olsun. Bir kelimenin olasılığı bir çarpımdır, bu yüzden logaritması bir toplamdır:
$$ \log \frac1{p(x^n)} = \sum_{i=1}^n \log \frac1{p(x_i)} . $$ {#eq:aepr-sum}
Şimdi rastgele kelimeyi kendi olasılığında yerine koyun. $p(X^n)$ sayısı bir rastgele değişkendir: önce bir kelime çekeriz, sonra bu kelimenin ne kadar olası olduğunu sorarız. @eq:aepr-sum gereğince logaritması, aynı dağılımlı bağımsız değişkenlerin bir toplamıdır ve her birinin beklenen değeri şudur:
$$ \mathbb{E} \log \frac1{p(X_1)} = \sum_x p(x) \log \frac1{p(x)} = H(p) . $$ {#eq:aepr-mean}
Demek ki büyük sayılar yasası hemen $\frac1n \log \frac1{p(X^n)}$'in $H(p)$'ye yakın olduğunu söyler.

Harfleri $a, b, c, d$, olasılıkları $\frac12, \frac14, \frac18, \frac18$ olan bir dağılım alın. $\log \frac1{p(x)}$ logaritmaları $1, 2, 3, 3$'tür ve $H(p) = 1.75$'tir. $abacadab$ kelimesinin logaritması $1 + 2 + 1 + 3 + 1 + 3 + 1 + 2 = 14$'tür, bu yüzden olasılığı $2^{-14}$'tür ve $\frac{14}8 = 1.75$ kesin olarak entropidir. $aaaaaaaa$ kelimesinin ortalaması $1$, $dddddddd$ kelimesinin ortalaması $3$'tür. Gerçekten gelen uzun kelimelerin ortalaması $1.75$'e yakındır.

Ne kadar yakındır? Bunu bir terimin varyansı belirler.

::: definition def:aepr-varentropy (Varentropi) {lean="none: not in Mathlib"}
$X$'in $\mathcal{X}$ üzerindeki dağılımı $p$ olsun. $p$'nin **varentropi**si (varentropy), $\log \frac1{p(X)}$'in varyansıdır:
$$ V(p) = \sum_{x : p(x) > 0} p(x) \Bigl( \log \frac1{p(x)} - H(p) \Bigr)^2 . $$ {#eq:aepr-varentropy}
:::

Dört harf için $V = \frac12 \cdot 0.75^2 + \frac14 \cdot 0.25^2 + \frac14 \cdot 1.25^2 = 0.6875$'tir. $0 < a < 1$ olmak üzere olasılığı $a$ olan bir para için değişken, $\log \frac1a$ ve $\log \frac1{1 - a}$ değerlerini alır, bu yüzden
$$ V = a(1 - a) \Bigl( \log \frac{1 - a}a \Bigr)^2 . $$ {#eq:aepr-coin-varentropy}
$a = 0.1$ için bu $0.09 \cdot (\log 9)^2 = 0.9044$'tür. Hilesiz para için $0$'dır.

$p(x) = 0$ olan bir harf $\infty$ logaritmasını verirdi. Böyle harflere $\mathcal{X}$'te izin verilir, ama bunlar gelmez ve ispat neden zarar vermediklerini söyler.

::: theorem thm:aepr-iid (Asimptotik eşbölüşüm özelliği) {lean="none: not in Mathlib"}
$X_1, X_2, \ldots$ bağımsız olsun ve sonlu $\mathcal{X}$ kümesi üzerindeki dağılımları $p$ olsun. $1$ olasılıkla, bütün $n$'ler için $p(X^n) > 0$ olur. Bütün $n \ge 1$ ve $\varepsilon > 0$ için
$$ \mathbb{P}\Bigl( \Bigl\lvert \frac1n \log \frac1{p(X^n)} - H(p) \Bigr\rvert \ge \varepsilon \Bigr) \le \frac{V(p)}{n \varepsilon^2} . $$ {#eq:aepr-chebyshev}
Dolayısıyla $\frac1n \log \frac1{p(X^n)} \to H(p)$ yakınsaması olasılıkta geçerlidir. Bu yakınsama $1$ olasılıkla da geçerlidir. Buna **asimptotik eşbölüşüm özelliği** (asymptotic equipartition property) denir.
:::

::: proof
$p(X_i) = 0$ olayının olasılığı $\sum_{x : p(x) = 0} p(x) = 0$'dır. Olasılığı $0$ olan sayılabilir sayıda olayın birleşiminin olasılığı $0$'dır. Demek ki $1$ olasılıkla bütün $p(X_i)$ değerleri pozitiftir ve o zaman bütün $n$'ler için $p(X^n) > 0$ olur.

$p(X_i) > 0$ ise $L_i = \log \frac1{p(X_i)}$, değilse $L_i = 0$ olsun. $L_1, L_2, \ldots$ değişkenleri bağımsızdır ve aynı dağılıma sahiptir. Sınırlıdırlar: $m = \min \{ p(x) : p(x) > 0 \}$ ile $0 \le L_i \le \log \frac1m$ olur, çünkü yalnızca sonlu sayıda harf vardır. Beklenen değer $H(p)$, varyans $V(p)$'dir.

$1$ olasılıkla, bütün $n$'ler için $\frac1n \log \frac1{p(X^n)}$, $L_1, \ldots, L_n$'nin ortalamasıdır. Büyük sayıların zayıf yasası (@thm:weak-law) @eq:aepr-chebyshev eşitsizliğini verir ve bunun sağ tarafı $0$'a yakınsar. Değişkenler sınırlıdır, bu yüzden $\mathbb{E}(L_i - H(p))^4$ sonlu bir sayıdır ve bütün $i$'ler için aynıdır. Buradan @thm:strong-law-fourth-moment bize $1$ olasılıkla yakınsamayı verir.
:::

$a = 0.1$ olan para için, $n = 1000$ ve $\varepsilon = 0.05$ ile sınır $\frac{0.9044}{1000 \cdot 0.0025} = 0.362$'dir. Gerçek olasılık çok daha küçüktür. $k$ tane bir içeren bir kelimenin $\frac1n \log \frac1{p(x^n)}$ ortalaması $0.152 + 3.170 \, \frac kn$'dir. Bunun $0.469$'a uzaklığı ancak ve ancak $85 \le k \le 115$ ise $0.05$'i aşmaz. Demek ki gerçek olasılık $1 - 0.898 = 0.102$'dir. Chebyshev eşitsizliği kabadır, ama her dağılım ve her $n$ için geçerlidir ve $0$'a yakınsar. @exr:aepr-hoeffding üstel olarak düşen bir sınır verir.

@fig:aepr-paths teoremin güçlü biçimini gösteriyor. Her çizgi bir atış dizisini izler ve çizgiler $0.469$ yüksekliğinde bir araya gelir.

::: figure fig:aepr-paths {fig=p5-aepr-paths width=1.0}
Olasılığı $0.1$ olan paradan yirmi rastgele dizi. Her çizgi, $10$'dan $2000$'e kadar $n$ için $\frac1n \log \frac1{p(X^n)}$ değerini gösterir. Kesikli çizgi $h(0.1) = 0.469$ entropisidir. $n = 2000$'de bütün değerler $0.432$ ile $0.508$ arasındadır.
:::

## Burada “eşit” ne demektir

“Eşbölüşüm” sözcüğü, olasılığın eşit bölündüğünü söyler. Bu yalnızca üsler için doğrudur.

::: pitfall pit:aepr-equal (Neredeyse eşit üsler, neredeyse eşit olasılıklar değildir)
Banttan, biri $85$, öteki $115$ tane bir içeren iki kelime alın. Olasılıkları $2^{-421.4}$ ve $2^{-516.5}$'tir. Birincisi $9^{30} = 2^{95}$ kat daha büyüktür. Neredeyse eşit olan, harf başına üstür: $0.421$ ve $0.517$. @eq:aepr-chebyshev gereğince $\log \frac1{p(X^n)}$ üssünün $nH(p)$'den farkı genellikle en çok $\sqrt n$'nin bir katıdır, ama bir $2^{c \sqrt n}$ çarpanı sınırsız büyür. O yalnızca $2^{nH}$'nin yanında küçüktür.
:::

Teorem, $p(X^n)$'nin beklenen değeri hakkında bir önerme de değildir. Para için bu beklenen değer $(0.1^2 + 0.9^2)^n = 0.82^n = 2^{-0.286 n}$'dir ve $2^{-0.469 n}$'den çok daha büyüktür. Olasılığı yüksek olan ve neredeyse hiç gelmeyen birkaç kelime, olasılığın beklenen değerini belirler. Logaritmanın beklenen değerinde bu sorun yoktur.

Bir okuma daha yararlıdır. @thm:aepr-iid gereğince her kaynağın kendi üssü vardır ve yanlış bir dağılımın üssü başkadır. Harflerin dağılımı $p$ ise ve olasılığı bir $q$ dağılımıyla hesaplıyorsak $\frac1n \log \frac1{q(X^n)}$, $\sum_x p(x) \log \frac1{q(x)} = H(p) + D(p \,\Vert\, q)$ değerine yakınsar. Bu, @eq:mutu-cross eşitliğidir ve $p(x) > 0$ olan bütün harfler için $q(x) > 0$ ise ispat aynıdır. Demek ki uzun bir kelime, hangi dağılımın kendisine daha iyi uyduğunu kendi üssüyle gösterir.

::: check chk:aepr-theorem
1. $p = (\frac12, \frac14, \frac18, \frac18)$ olsun. @eq:aepr-chebyshev, hangi $n$'ler için $\frac1n \log \frac1{p(X^n)}$'in en az $0.99$ olasılıkla $1.75$'e $0.1$'den daha yakın olduğunu gösterir?
2. $\mathcal{X}$'in bir harfi varsa teorem ne söyler? $6$ harf üzerindeki düzgün dağılım için ne söyler?
3. Bir kaynağın dağılımı $p = (0.1, 0.9)$'dur ve biz $q = (0.5, 0.5)$ dağılımını kullanıyoruz. $\frac1n \log \frac1{q(X^n)}$'in limiti nedir? Bunun $H(p) + D(p \,\Vert\, q)$ olduğunu kontrol edin.
:::
