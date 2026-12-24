---
title: Legendre sembollerinin toplamları ve en küçük kalan olmayan
source: content/T1-elementary-number-theory/03-quadratic-residues/06-qres-sums.md
source_hash: "b2a97a1a"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$p$ modülünde tersinir elemanların yarısı kalandır, ama hangi yarısı? @fig:qres-runs içindeki resim 101 modülündeki kalanları bir çubuk kod olarak gösterir. Rastgele görünürler ve sayı teorisinin büyük bir kısmı bunu kesin hâle getirmeye çalışır. Bu kısım iki kesin sayımı ve bir sınırı temel araçlarla ispatlar.

::: figure fig:qres-runs {fig=t1-qres-runs width=0.95}
101 modülündeki kalanlar: 1'den 100'e kadar karesel kalan olan her $a$ için bir çubuk vardır. $-1$, 101 modülünde bir kalan olduğu için örüntü simetriktir. Ardışık kalanların en uzun dizisi $19, \dots, 25$'tir.
:::

## Bir parabol üzerindeki toplam

::: proposition prop:qres-quadratic-sum (Parabol üzerindeki toplam)
$p$ tek sayı olan bir asal ve $p \nmid a$ olsun. Bu durumda
$$
\sum_{x=0}^{p-1} \left(\frac{x^2 + a}{p}\right) = -1.
$$
:::

::: proof
Her $x$ için, $p$ modülünde $y^2 \equiv x^2 + a$ koşulunu sağlayan $y$'lerin sayısı $1 + \left(\frac{x^2 + a}{p}\right)$'dir. Bu yüzden $y^2 - x^2 \equiv a$ koşulunu sağlayan $(x, y)$ ikililerinin $N$ sayısı, $S$ toplam olmak üzere $p + S$'dir. İkilileri başka bir yolla sayalım. $u = y - x$ ve $v = y + x$ alalım. 2 bir tersinir eleman olduğundan $(x, y)$ ve $(u, v)$ ikilileri birebir karşılık gelir ve koşul $uv \equiv a$ olur. $p - 1$ tersinir elemanın her biri, yani her $u$, tek bir $v$ verir; $u = 0$ ise hiç $v$ vermez. Böylece $N = p - 1$ ve $S = -1$ bulunur.
:::

$\pm 1$ değerli (en çok ikisi sıfır olan) $p$ terimin bu toplamı olabildiğince küçüktür. Yani $x^2 + a$ değerlerinin neredeyse tam olarak yarısı kalan, yarısı kalan olmayandır. @exr:qres-consecutive alıştırması ardışık kalanlardan oluşan $a, a + 1$ ikililerini saymak için bu toplamı kullanır. Bunların sayısı $(p - 4 - \left(\frac{-1}{p}\right))/4$'tür; bu, $p = 101$ için @fig:qres-runs içindeki resimde olduğu gibi 24 eder.

## Bir çember üzerindeki noktalar

::: proposition prop:qres-circle-count (Bir çember üzerindeki noktalar)
$p$ tek sayı olan bir asal ve $p \nmid a$ olsun. $x^2 + y^2 \equiv a \pmod p$ denkliğinin tam olarak $p - \left(\frac{-1}{p}\right)$ tane $(x, y)$ çözümü vardır.
:::

::: proof
Her $x$ için $1 + \left(\frac{a - x^2}{p}\right)$ tane $y$ değeri vardır. @prop:qres-multiplicative gereğince $\left(\frac{a - x^2}{p}\right) = \left(\frac{-1}{p}\right) \left(\frac{x^2 - a}{p}\right)$ olur. Böylece çözüm sayısı şudur:
$$
p + \left(\frac{-1}{p}\right) \sum_{x=0}^{p-1} \left(\frac{x^2 - a}{p}\right) = p - \left(\frac{-1}{p}\right),
$$
burada @prop:qres-quadratic-sum önermesi $a$ yerine $-a$ ile kullanıldı.
:::

$p = 13$ ve $a = 1$ için $13 - 1 = 12$ nokta vardır ve bunlar @fig:qres-circle-points içindeki resimde gösterilmiştir. $p = 7$ için $7 + 1 = 8$ nokta vardır. Gerçek $x^2 + y^2 = 1$ çemberinin sonsuz sayıda noktası vardır, ama $p$ modülündeki nokta sayısı, bir doğrunun nokta sayısı olan $p$'ye yakındır.

::: figure fig:qres-circle-points {fig=t1-qres-circle-points width=0.6}
169 ikili $(x, y)$ arasında $x^2 + y^2 \equiv 1 \pmod{13}$ denkliğinin on iki çözümü. Örüntü, $x \mapsto -x$, $y \mapsto -y$ dönüşümleri ve $x$ ile $y$'nin yer değiştirmesi altında simetriktir.
:::

$p - \left(\frac{-1}{p}\right) > 0$ olduğundan her $a$ kalan sınıfı, $p$ modülünde iki karenin toplamıdır. Bölüm 6, tam sayılar için daha zor soruyu sorar: hangi $n$ sayıları, $x, y \in \mathbb{Z}$ olmak üzere $x^2 + y^2$ biçiminde iki karenin toplamıdır?

## En küçük kalan olmayan

$n_p$, tek sayı olan bir $p$ asalı modülündeki en küçük karesel kalan olmayan olsun. @sec:qres-roots, Tonelli-Shanks algoritmasını başlatmak için bir kalan olmayana ihtiyaç duyar ve $2, 3, 4, \dots$ araması $n_p$'de durur. $n_p$ ne kadar büyük olabilir?

::: proposition prop:qres-least-nonresidue (En küçük kalan olmayan küçüktür)
$p$ tek sayı olan bir asal olsun. En küçük kalan olmayan $n_p$ bir asaldır ve $n_p < \sqrt{p} + 1$ olur.
:::

::: proof
$n = n_p$ yazalım. Bu durumda $n > 1$'dir. $1 < b, c < n$ olmak üzere $n = bc$ ise $b$ ve $c$ kalandır, @prop:qres-multiplicative gereğince $n$ de kalandır. Demek ki $n$ bir asaldır.

$m$, $mn > p$ koşulunu sağlayan en küçük tam sayı olsun. Bu durumda $(m - 1) n < p < mn$ olur, yani $0 < mn - p < n$. $n$'den küçük bütün pozitif sayılar kalandır, bu yüzden $mn - p$ bir kalandır ve $mn \equiv mn - p$ de öyledir. $n$ bir kalan olmayan olduğu için $m$ bir kalan olmayandır ve $m \geq n$ olur. Dolayısıyla $p > (m - 1) n \geq (n - 1) n > (n - 1)^2$ ve $n - 1 < \sqrt{p}$ bulunur.
:::

Bu sınır zayıftır. $p < 200$ için en küçük kalan olmayanların en büyüğü 7'dir ve ilk kez $p = 71$'de görülür; 1000'in altında en büyüğü 13'tür, $p = 479$'da görülür. @exr:qres-least-nonresidue-compute alıştırması $10^6$'ya kadar gider. Vinogradov 1919'da, her $c > 1/(2\sqrt{e}) \approx 0.303$ için ve yeterince büyük her $p$ için $n_p$'nin $p^{c}$'den küçük olduğunu gösterdi. Burgess 1957'de üssü $1/(4\sqrt{e}) \approx 0.152$ değerine düşürdü [@burgess1957] ve Aralık 2026 itibarıyla daha iyi hiçbir üssün hakem değerlendirmesinden geçmiş bir ispatı yoktur. Genelleştirilmiş Riemann hipotezi altında Bach, $n_p < 2 (\ln p)^2$ olduğunu ispatladı [@bach1990].

Öbür yönde ise $n_p$ sınırlı değildir. $q_1, \dots, q_r$ ilk $r$ asal olsun. Bölüm 4, her $q_i$'nin $p \equiv 1 \pmod{8 q_1 \cdots q_r}$ olan her $p$ asalı modülünde bir kalan olduğunu gösterir ve Bölüm 10 böyle asalların var olduğunu gösterir. Bunlar için $n_p > q_r$ olur.

::: check chk:qres-sums
1. $\sum_{x=0}^{6} \left(\frac{x^2 + 1}{7}\right)$ toplamını terim terim hesaplayın ve @prop:qres-quadratic-sum ile karşılaştırın.
2. $x^2 + y^2 \equiv 3 \pmod{11}$ denkliğinin kaç çözümü vardır?
3. $n_{23}$ ve $n_{41}$ değerlerini bulun ve @prop:qres-least-nonresidue sınırını kontrol edin.
:::
