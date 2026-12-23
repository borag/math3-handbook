---
title: "Tek terimli sıralamaları"
source: content/A7-commutative-algebra/13-groebner-bases/02-grob-orders.md
source_hash: "cf6a1df3"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bölme, hangi terimin önce geldiğini bilmek zorundadır. Birden çok değişkende bir seçim vardır.

::: definition def:grob-monomial-order (Tek terimli sıralaması)
$P$'nin tek terimlileri üzerinde aşağıdaki iki özelliği taşıyan bir tam sıralamaya $P$ üzerinde bir **tek terimli sıralaması** (monomial order) denir.

1. $x^\alpha > x^\beta$ ise her $x^\gamma$ tek terimlisi için $x^\alpha x^\gamma > x^\beta x^\gamma$ olur.
2. Her $x^\alpha$ tek terimlisi için $x^\alpha \ge 1$'dir.
:::

::: lean def:grob-monomial-order
:::

$x^\beta$, $x^\alpha$'yı bölüyorsa $x^\alpha \ge x^\beta$ olur: $x^{\alpha - \beta} \ge 1$'i $x^\beta$ ile çarpın. $n = 1$ için yalnız bir tek terimli sıralaması vardır, $1 < x < x^2 < \cdots$. $n \ge 2$ için üç sıralama kullanırız. $\alpha \ne \beta$ olsun ve $|\alpha| = \alpha_1 + \dots + \alpha_n$, $x^\alpha$'nın derecesi olsun.

- *Sözlük sırası* (lex): $\alpha - \beta$'nın sıfırdan farklı ilk bileşeni pozitif iken $x^\alpha > x^\beta$'dır. Bu, A4, Bölüm 11'deki sıralamadır.
- *Dereceli sözlük sırası* (grlex): $|\alpha| > |\beta|$ iken ya da $|\alpha| = |\beta|$ ve lex'te $x^\alpha > x^\beta$ iken $x^\alpha > x^\beta$'dır.
- *Dereceli ters sözlük sırası* (grevlex): $|\alpha| > |\beta|$ iken ya da $|\alpha| = |\beta|$ ve $\alpha - \beta$'nın sıfırdan farklı son bileşeni negatif iken $x^\alpha > x^\beta$'dır.

Her kural yalnızca $\alpha - \beta$'yı ve tek bir sayının, $\alpha - \beta$'nın işaretiyle değişen işaretini okur. Bağıntı geçişkendir, çünkü $x^\alpha > x^\beta$ olan $\alpha - \beta$'ların kümesi toplama altında kapalıdır. Bunu lex için görmek üzere $u$ ve $v$ kümenin içinde olsun. $u + v$'nin sıfırdan farklı ilk bileşeni, $u$ ve $v$'ninkilerin bulunduğu iki konumun küçük olanındadır ve pozitiftir. Grlex ve grevlex için dereceler toplanır. İki derece de $0$ ise grlex, lex durumudur. Grevlex'te ise $u + v$'nin sıfırdan farklı son bileşeni o zaman iki konumun büyük olanındadır ve negatiftir. $\gamma$ sadeleştiğinden 1. özellik, $\alpha - 0$'ın negatif bileşeni olmadığından 2. özellik geçerlidir. Üçünde de $x_1 > x_2 > \dots > x_n$'dir.

Lex'te $x > y^{100}$'dür. Dereceli bir sıralama önce dereceleri karşılaştırır, dolayısıyla orada $y^{100} > x$'tir. İki değişkende grlex ve grevlex eşittir: eşit dereceler için $\alpha - \beta$'nın bileşenleri $a, -a$'dır ve iki kural da $a > 0$ olup olmadığını sorar. Üç değişkenden başlayarak bunlar farklıdır. $x$'in daha büyük kuvveti $xz$'de olduğundan grlex'te $xz > y^2$'dir. $z$'nin daha küçük kuvveti $y^2$'de olduğundan grevlex'te $y^2 > xz$'dir. @fig:grob-orders bunu gösterir.

::: figure fig:grob-orders {fig=a7-grob-orders width=0.95}
\(a) ve (b)'de $x^ay^b$ tek terimlisi $(a, b)$'de çizilmiştir ve sayılar en küçük tek terimliden yukarı doğru sayar. (a) $x$ ve $y$'ye göre derecesi en çok $3$ olan on tek terimli üzerinde lex. (b) Aynı tek terimliler üzerinde grlex; bu, orada grevlex'e eşittir. (c) ve (d) $x, y, z$'nin derecesi $2$ olan altı tek terimlisi, grlex'te ve grevlex'te. Vurgu, yer değiştiren $xz$ ve $y^2$'yi işaretler.
:::

::: proposition prop:grob-well-ordered (Bir tek terimli sıralaması bir iyi sıralamadır)
$P$ üzerinde bir tek terimli sıralamasını sabit tutun. Tek terimlilerin boş olmayan her kümesinin bir en küçük elemanı vardır. Demek ki sonsuz bir $x^{\alpha(1)} > x^{\alpha(2)} > \cdots$ dizisi yoktur.
:::

::: proof
$M$, tek terimlilerin boş olmayan bir kümesi olsun. Dickson lemması (A4, @thm:noeth-dickson) gereğince $M$'nin sonlu sayıda $m_1, \dots, m_s$ elemanı $(M)$ idealini üretir. Her $m \in M$ bir $m_i$'nin katıdır (A4, @lem:noeth-monomial-membership), dolayısıyla $m \ge m_i$'dir. Bu yüzden $m_1, \dots, m_s$'nin en küçüğü $M$'nin en küçük elemanıdır. Sonsuz bir azalan dizi, en küçük elemanı olmayan bir küme olurdu.
:::

::: lean prop:grob-well-ordered
:::

$k[x, y]$ üzerinde lex'te $x$'in altında sonsuz sayıda tek terimli, yani $y$'nin bütün kuvvetleri vardır. Önerme yine de her inişin durduğunu söyler, ama adımların sayısı için bir sınır vermez. 2. özellik gereklidir: $1 > x$ ise $1 > x > x^2 > \cdots$ hiç bitmez.

## Baş terimler

::: definition def:grob-leading-term (Baş terim)
Bir tek terimli sıralamasını sabit tutun ve $f \in P$ sıfırdan farklı olsun. $f$'nin, tek terimlisi en büyük olan terimine, $f$ için, **polinomun baş terimi** (leading term of a polynomial) denir. Onu $\mathrm{LT}(f) = \mathrm{LC}(f)\,\mathrm{LM}(f)$ olarak yazarız; burada $\mathrm{LM}(f)$ *baş tek terimlisinin* katsayısı $1$'dir ve $\mathrm{LC}(f) \in k$ *baş katsayısı* sıfır değildir.
:::

::: lean def:grob-leading-term
:::

Demek ki $\mathrm{LT}(f)$ katsayıyı içerir. Sıfır polinomunun baş terimi yoktur. $f = 2xz - 3y^2$ için baş terim lex ve grlex'te $2xz$, grevlex'te $-3y^2$'dir.

Sıfırdan farklı $f, g$ için 1. özellik $\mathrm{LT}(fg) = \mathrm{LT}(f)\,\mathrm{LT}(g)$ verir: en büyük tek terimlilerin çarpımı öteki her çarpımdan büyüktür. $f + g \ne 0$ ise $\mathrm{LM}(f + g)$, $\mathrm{LM}(f)$ ve $\mathrm{LM}(g)$'nin büyük olanından büyük değildir. Ancak ve ancak baş terimler birbirini götürüyorsa ondan küçüktür.

::: definition def:grob-initial-ideal (Baş terim ideali)
Bir tek terimli sıralamasını sabit tutun ve $I$, $P$'nin bir ideali olsun. $f \in I$ sıfırdan farklı olmak üzere $\mathrm{LM}(f)$ tek terimlilerinin ürettiği $\operatorname{in}(I)$ tek terimli idealine $I$'nın **baş terim ideali** (initial ideal) denir.
:::

::: lean def:grob-initial-ideal
:::

A4, lex'teki baş terim ideali için $\mathrm{LM}(I)$ yazar. Baş terim ideali sıralamaya bağlıdır. $\operatorname{in}((0)) = (0)$'dır ve ancak ve ancak $I = P$ ise $\operatorname{in}(I) = P$ olur. Her $m \in \operatorname{in}(I)$ tek terimlisi $I$'nın bir elemanının baş tek terimlisidir. Çünkü bir $\mathrm{LM}(f)$, $m$'yi böler ve $m = \mathrm{LM}((m/\mathrm{LM}(f))\, f)$ olur.

Üreteçlerin baş tek terimlileri $\operatorname{in}(I)$'yı üretmeyebilir. $I = (xy - 1, y^2 - 1)$ için $x$ tek terimlisi, @eq:grob-hidden gereğince $\operatorname{in}(I)$ içindedir, ama $(xy, y^2)$ içinde değildir.

::: check chk:grob-orders
1. $x^3$, $xyz$, $y^4$, $xz^2$, $y^2z$'yi lex, grlex ve grevlex'te en büyükten en küçüğe doğru yazın.
2. $f = 3x^2z^2 - 5xy^3 + 7x^3$ için $\mathrm{LT}(f)$'yi üç sıralamada bulun.
3. $k[x, y]$'nin tek terimlileri üzerinde, derecesi daha küçük olduğunda $x^\alpha$'ya $x^\beta$'dan büyük deyin; eşit dereceler arasında kararı lex versin. @def:grob-monomial-order tanımının hangi özelliği geçersizdir?
:::
