---
title: "Grafiğin uçları"
source: content/S17-functions-and-graphs/10-polynomial-graphs/01-pgr-ends.md
source_hash: "a2f44cc8"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Orijinden uzakta, bir polinomun grafiği baş teriminin grafiğine benzer. Bu kısımda bunu kesin hâle getiriyoruz. Öyle bir sayı buluyoruz ki mutlak değeri bu sayıdan büyük olan $x$ değerleri için diğer terimler işareti değiştiremez. Sonra grafiğin iki ucunu polinomun derecesinden ve baş katsayının işaretinden okuyoruz.

## Büyük girdiler

$p(x) = x^3 - 4x^2 + x + 6$ polinomunu alın. $x = 10$ için terimler $1000$, $-400$, $10$ ve $6$'dır. $x = 100$ için terimler $1\,000\,000$, $-40\,000$, $100$ ve $6$'dır. $x^3$ terimi baskın gelir: terimlerin mutlak değerleri toplamındaki payı $x$ büyüdükçe artar. Sonraki lemma bunun ne kadar olduğunu söyler.

::: lemma lem:pgr-tail (Baş terim baskın gelir)
$p(x) = a_n x^n + a_{n - 1} x^{n - 1} + \dots + a_1 x + a_0$ olsun; burada $n \ge 1$ ve $a_n \ne 0$ olsun. $C$, $k = 0, 1, \dots, n - 1$ için $\left|\frac{a_k}{a_n}\right|$ sayılarının en büyüğü olsun ve $R$, 1 ile $2nC$ sayılarından büyüğü olsun. O zaman $|x| \ge R$ olan her $x$ için
$$ p(x) = a_n x^n \big(1 + r(x)\big) \quad \text{ve} \quad |r(x)| \le \tfrac12. $$
Böylece $p(x)$, $a_n x^n$ ile aynı işaretlidir ve $|p(x)| \ge \frac12 |a_n| \, |x|^n$ olur.
:::

::: proof
$|x| \ge R$ olsun. O zaman $x \ne 0$ olur ve $a_n x^n$ çarpanını dışarı alabiliriz:
$$ p(x) = a_n x^n \left(1 + \frac{a_{n - 1}}{a_n} \cdot \frac1x + \frac{a_{n - 2}}{a_n} \cdot \frac1{x^2} + \dots + \frac{a_0}{a_n} \cdot \frac1{x^n}\right). $$
1'den sonraki toplama $r(x)$ adını verelim. Bu toplamda $n - k \ge 1$ olmak üzere $\frac{a_k}{a_n} \cdot \frac{1}{x^{n - k}}$ biçiminde $n$ terim vardır. $|x| \ge 1$ olduğundan $|x|^{n - k} \ge |x|$ olur, bu yüzden her terimin mutlak değeri en çok $\frac{C}{|x|}$'tir. Üçgen eşitsizliğiyle $|r(x)| \le \frac{nC}{|x|}$ buluruz. $|x| \ge 2nC$ olduğundan bu değer en çok $\frac12$'dir. O zaman $1 + r(x)$ sayısı $\frac12$ ile $\frac32$ arasında kalır. Bu sayı pozitiftir, dolayısıyla $p(x)$, $a_n x^n$ ile aynı işaretlidir ve $|p(x)| = |a_n x^n| \, |1 + r(x)| \ge \frac12 |a_n| \, |x|^n$ olur.
:::

$p(x) = x^3 - 4x^2 + x + 6$ için $C = 6$ ve $R = 2 \cdot 3 \cdot 6 = 36$ buluruz. Bu sınır gerekenden çok büyüktür: $p$ zaten $x > 3$ için pozitiftir. Ama böyle bir sınır her polinom için bulunur ve bunun için grafik gerekmez.

## Uç davranış

$p(x)$ yeterince büyük her $x$ için verilen herhangi bir sayıdan büyük oluyorsa, $x$ sonsuza giderken $p(x)$ sonsuza gider deriz. Sembollerle, $x \to \infty$ iken $p(x) \to \infty$. Aynı biçimde $p(x) \to -\infty$, $p(x)$'in verilen herhangi bir negatif sayıdan küçük olması demektir.

::: definition def:pgr-end-behaviour (Uç davranış)
Bir $f$ fonksiyonunun uç davranışı, büyük pozitif $x$ ve büyük negatif $x$ için aldığı değerleri anlatır. Sabit olmayan bir polinom için, her uçta $f(x) \to \infty$ mu yoksa $f(x) \to -\infty$ mu olduğunu söyler.
:::

**Uç davranış**ı, grafiğin iki ucu hakkında bir ifadedir: sağ uçta grafik yukarı ya da aşağı gider, sol uçta da yukarı ya da aşağı gider.

::: theorem thm:pgr-ends (Bir polinomun uçları)
$p$ polinomunun derecesi $n \ge 1$ ve baş katsayısı $a_n$ olsun.

1. $a_n > 0$ ise $x \to \infty$ iken $p(x) \to \infty$ olur. $a_n < 0$ ise $x \to \infty$ iken $p(x) \to -\infty$ olur.
2. $n$ çiftse sol uç sağ uçla aynı yöne gider. $n$ tekse sol uç ters yöne gider.
:::

::: proof
$R$, @lem:pgr-tail içindeki sayı olsun. $x \ge R$ için $x^n$ pozitiftir, bu yüzden $p(x)$, $a_n$ ile aynı işaretlidir. Ayrıca $x \ge 1$ olduğundan $|p(x)| \ge \frac12 |a_n| x^n \ge \frac12 |a_n| x$ olur. Verilen herhangi bir $M > 0$ sayısı için, hem $R$'den hem de $\frac{2M}{|a_n|}$'den büyük her $x$ için bu değer $M$'den büyüktür. Bu, 1. maddeyi ispatlar.

$x \le -R$ için $x^n$ sayısının işareti, $n$ çiftse $+$, $n$ tekse $-$'dir. Böylece $p(x)$, $n$ çiftse $a_n$ ile aynı işaretli, $n$ tekse ters işaretlidir. $|p(x)| \ge \frac12 |a_n| \, |x|$ sınırı yine $|p(x)|$'i istediğimiz kadar büyük yapar. Bu, 2. maddeyi ispatlar.
:::

@fig:pgr-ends dört durumu gösteriyor. Derecesi tek sayı olan bir polinom bir uçta yukarı, öbür uçta aşağı gider. Derecesi çift sayı olan bir polinom iki uçta da aynı yöne gider.

::: figure fig:pgr-ends {fig=s17-pgr-ends width=1}
Dört tür uç davranışı. (a) Çift derece, pozitif baş katsayı: iki uçta da yukarı. (b) Çift derece, negatif baş katsayı: iki uçta da aşağı. (c) Tek derece, pozitif baş katsayı: solda aşağı, sağda yukarı. (d) Tek derece, negatif baş katsayı: solda yukarı, sağda aşağı.
:::

::: corollary cor:pgr-odd-root (Tek sayı olan derece işaret değişimi verir)
Derecesi tek sayı olan bir polinom hem pozitif hem de negatif bir değer alır.
:::

::: proof
@thm:pgr-ends gereği, büyük $|x|$ için iki uçtaki değerler ters işaretlidir.
:::

Kısım 3'te işaret değişiminin bir kök verdiğini göreceğiz. Yani derecesi tek sayı olan her polinomun bir gerçek kökü vardır. Derecesi çift sayı olan bir polinomun gerçek kökü olmak zorunda değildir: $x^2 + 1$'in hiç kökü yoktur.

## Çarpımların baş terimleri

Bir polinom çoğu zaman çarpanların çarpımı olarak gelir. Uç davranışını bulmak için onu açmamız gerekmez.

::: proposition prop:pgr-leading-product (Bir çarpımın baş terimi)
Sıfırdan farklı polinomların çarpımının baş terimi, onların baş terimlerinin çarpımıdır.
:::

::: proof
$p = a x^m + (\text{derecesi daha küçük terimler})$ ve $q = b x^k + (\text{derecesi daha küçük terimler})$ olsun; burada $a \ne 0$ ve $b \ne 0$'dır. Çarpımı açtığımızda $ab x^{m + k}$ terimi iki baş terimden gelir. $p$'nin bir terimi ile $q$'nun bir teriminin diğer her çarpımının derecesi $m + k$'den küçüktür. $ab \ne 0$ olduğundan $pq$ polinomunun baş terimi $ab x^{m + k}$'dir. Daha fazla çarpan için bu adımı tekrar tekrar kullanın.
:::

::: example ex:pgr-ends-examples (Uçları okumak)
(a) $p(x) = -2x^3 + x^2 + 5$. Derece 3 ve $a_3 = -2 < 0$. Böylece $x \to \infty$ iken $p(x) \to -\infty$ ve $x \to -\infty$ iken $p(x) \to \infty$ olur: solda yukarı, sağda aşağı.

(b) $q(x) = (1 - x)(x + 2)^2$. Çarpanların baş terimleri $-x$ ve $x^2$'dir, bu yüzden $q$'nun baş terimi $-x^3$'tür. Uçlar (a) ile aynıdır.

(c) $r(x) = x^2(3 - x)(2x - 1)^3$. Baş terim $x^2 \cdot (-x) \cdot (2x)^3 = -8x^6$'dır. Derece çift, baş katsayı negatiftir: iki uçta da aşağı.
:::

## Uzaktan görünüm

@fig:pgr-zoom, $p(x) = x^3 - 4x^2 + x + 6 = (x + 1)(x - 2)(x - 3)$ polinomunu ve $y = x^3$ küpünü iki pencerede gösteriyor. Orijinin yakınında birbirlerinden çok farklıdırlar: $p$'nin üç kökü ve iki dönüşü vardır. Çok daha büyük bir pencerede iki grafik neredeyse aynıdır. Nedenini @lem:pgr-tail verir: $|x| \ge 36$ için $p(x)$, $\frac12 x^3$ ile $\frac32 x^3$ arasındadır ve aslında $x^3$'e çok daha yakındır.

::: figure fig:pgr-zoom {fig=s17-pgr-zoom width=1}
(a) Orijinin yakınında, $y = (x + 1)(x - 2)(x - 3)$ (düz çizgi) ile $y = x^3$ (kesikli çizgi) farklı görünür. (b) $-40$ ile $40$ arasındaki pencerede, değerler binlik olarak alındığında, iki grafik neredeyse aynı eğridir.
:::

::: pitfall pit:pgr-ends-middle (Uçlar ortayı söylemez)
Uç davranışı grafiğin ortası hakkında hiçbir şey söylemez. $x^4$ ve $x^4 - 10x^2 + 9 = (x^2 - 1)(x^2 - 9)$ polinomlarının uçları aynıdır: iki uçta da yukarı. Birincinin 0'da tek bir kökü vardır. İkincinin $\pm 1$ ve $\pm 3$ olmak üzere dört kökü vardır ve grafiği iki kez $x$ ekseninin altına iner. Ortayı çizmek için köklere ve sonraki kısımlara ihtiyacımız var.
:::

::: check chk:pgr-ends
1. $5 - 3x + x^4$, $7x - 2x^5$ ve $(2 - x)^3 (x + 1)$ polinomlarının uç davranışını verin.
2. $p(x) = 2x^3 - 6x^2 + 4$ için @lem:pgr-tail içindeki $C$ ve $R$ sayılarını bulun. Lemma $p(-7)$'nin işareti hakkında ne söylüyor?
3. Bir polinom iki uçta da yukarı gidiyor. Derecesi 5 olabilir mi? Hiç gerçek kökü olmayabilir mi? Bir örnek ya da bir gerekçe verin.
:::
