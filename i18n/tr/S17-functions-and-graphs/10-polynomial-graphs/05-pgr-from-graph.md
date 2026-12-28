---
title: "Grafikten formüle"
source: content/S17-functions-and-graphs/10-polynomial-graphs/05-pgr-from-graph.md
source_hash: "2860c403"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Şimdiye kadar formülden grafiğe gittik. Şimdi ters yöne gidiyoruz. Derece biliniyorsa ve gerçek köklerin katlılıkları toplamı dereceye eşitse, kökler polinomu sabit bir çarpan dışında belirler. Grafiğin bir noktası daha bu çarpanı da belirler. Sonunda bölümün açılışındaki kutuya geri döneceğiz.

## Kökler polinomu sabit bir çarpan dışında belirler

::: proposition prop:pgr-from-roots (Köklerinden bir polinom)
$p$ polinomunun derecesi $n$, baş katsayısı $c$ olsun. $p$'nin farklı gerçek kökleri $r_1, \dots, r_m$ olsun ve bunların katlılıkları $k_1, \dots, k_m$ olmak üzere $k_1 + \dots + k_m = n$ olsun. O zaman
$$ p(x) = c\,(x - r_1)^{k_1} \cdots (x - r_m)^{k_m}. $$
:::

::: proof
@thm:pgr-count gereğince $p(x) = (x - r_1)^{k_1} \cdots (x - r_m)^{k_m} \, s(x)$ yazılır. Kuvvetlerin çarpımının derecesi $n$'dir, yani $p$'nin derecesiyle aynıdır. Bu yüzden $s$'nin derecesi 0'dır: sıfırdan farklı bir sabittir. @prop:pgr-leading-product gereğince $p$'nin baş katsayısı bu sabittir, yani $s = c$.
:::

Bir grafiği okurken kökleri ve grafiğin orada ekseni kestiğini mi yoksa eksene yalnızca değdiğini mi görürüz. Derece biliniyorsa ve katlılıklar toplamı dereceyi veriyorsa polinom, bilinen bir çarpımın $c$ katıdır. Grafiğin bir noktası daha $c$'yi verir.

::: example ex:pgr-read-cubic (Grafiğinden üçüncü dereceden bir polinom)
Üçüncü dereceden bir polinomun grafiği $x$ eksenini $-2$, 1 ve 3'te kesiyor ve $(0, 6)$ noktasından geçiyor. Polinomu bulun.

Üç basit kök, 3. dereceyi tamamen kullanır. Bu yüzden $p(x) = c(x + 2)(x - 1)(x - 3)$ olur. Sonra $p(0) = c \cdot 2 \cdot (-1) \cdot (-3) = 6c$ bulunur. $6c = 6$ eşitliğinden $c = 1$ çıkar ve $p(x) = (x + 2)(x - 1)(x - 3) = x^3 - 2x^2 - 5x + 6$ olur.
:::

::: example ex:pgr-read-quartic (Eksene değen dördüncü dereceden bir polinom)
Derecesi 4 olan bir polinomun grafiği $x$ eksenine $-1$'de değiyor, 2'de ve 4'te ekseni kesiyor ve $(0, 4)$ noktasından geçiyor. Polinomu bulun.

Değme, katlılığın çift, yani en az 2 olduğunu gösterir. Kesme noktalarında katlılık tek sayı, yani her birinde en az 1 olmalıdır. $2 + 1 + 1 = 4$ olduğu ve derece de 4 olduğu için katlılıklar tam olarak 2, 1 ve 1'dir. Böylece $p(x) = c(x + 1)^2 (x - 2)(x - 4)$ olur ve $p(0) = c \cdot 1 \cdot (-2) \cdot (-4) = 8c = 4$ bulunur. Yani $c = \frac12$ ve polinom şudur:
$$ p(x) = \tfrac12 (x + 1)^2 (x - 2)(x - 4). $$
@fig:pgr-read her iki grafiği gösteriyor.
:::

::: figure fig:pgr-read {fig=s17-pgr-read width=1}
(a) $(0, 6)$ noktasından geçen $y = (x + 2)(x - 1)(x - 3)$ üçüncü dereceden polinomu. (b) $(0, 4)$ noktasından geçen ve $-1$'de eksene değen $y = \frac12 (x + 1)^2 (x - 2)(x - 4)$ dördüncü dereceden polinomu.
:::

::: pitfall pit:pgr-degree-unknown (Grafik dereceyi göstermez)
Derece bilinmiyorsa kökler polinomu belirlemez. $(x + 2)(x - 1)(x - 3)$ ile $(x + 2)(x - 1)(x - 3)(x^2 + 1)$ polinomlarının grafikleri aynı köklere, aynı işaretlere ve aynı uçlara sahiptir, çünkü $x^2 + 1 > 0$'dır. Gerçek kökü olmayan bir çarpan $x$ ekseninde iz bırakmaz. Grafiğin yalnızca bir penceresini gösteren bir çizim, ikisini kesin olarak ayıramaz. @thm:rft-interpolation gereğince $n + 1$ nokta, derecesi en çok $n$ olan bir polinomu belirler, ama bunun için $n$ sınırını bilmemiz gerekir.
:::

## Yine kutu

30 cm × 20 cm'lik kartonumuza dönelim. Hacim şudur:
$$ V(x) = x(30 - 2x)(20 - 2x) = 4x(15 - x)(10 - x), \qquad 0 < x < 10. $$
Bütün $\mathbb{R}$ üzerinde bir polinom olarak $V$'nin basit kökleri 0, 10 ve 15'tir ve baş terimi $4x^3$'tür. $(0, 10)$ aralığında $x$, $15 - x$ ve $10 - x$ çarpanları pozitiftir, bu yüzden bir hacmin olması gerektiği gibi $V(x) > 0$'dır. $V$'nin $(0, 10)$ dışındaki değerlerinin kutu için bir anlamı yoktur, ama grafiği çizmemize yardım eder: grafik 0, 10 ve 15'te ekseni keser.

::: example ex:pgr-box (Bir litrelik kutu)
Kutu hangi $x$ kesimleri için 1000 cm³, yani bir litre alır?

$4x(15 - x)(10 - x) = 1000$, yani $x(15 - x)(10 - x) = 250$ denklemini çözeriz. Çarpımı açarsak $x^3 - 25x^2 + 150x - 250 = 0$ olur. Rasyonel kök adayları 250'yi bölenlerdir. $x = 5$'i deneyin: $125 - 625 + 750 - 250 = 0$. Horner yöntemi şunu verir:
$$ x^3 - 25x^2 + 150x - 250 = (x - 5)(x^2 - 20x + 50). $$
İkinci dereceden çarpanın kökleri $10 \pm \sqrt{50} = 10 \pm 5\sqrt2$'dir. Yalnızca $10 - 5\sqrt2 \approx 2.93$ değeri $(0, 10)$ aralığındadır. Demek ki iki kesim vardır: $x = 5$ cm, bu durumda kutu $20 \times 10 \times 5$ olur, ve $x = 10 - 5\sqrt2 \approx 2.93$ cm. @fig:pgr-box, $V$'nin grafiğini ve $V = 1000$ doğrusunu gösteriyor.
:::

::: figure fig:pgr-box {fig=s17-pgr-box width=0.7}
$0 \le x \le 10$ için $V(x) = 4x(15 - x)(10 - x)$ grafiği ve noktalı $V = 1000$ doğrusu. İkisi $x = 10 - 5\sqrt2 \approx 2.93$ ve $x = 5$ noktalarında kesişir. Bu iki kesim arasında kutu bir litreden fazla alır.
:::

$V(x) - 1000 = 4(x - 5)(x^2 - 20x + 50)$ ifadesinin işaret tablosu bize daha fazlasını söyler. Kökler $10 - 5\sqrt2$, 5 ve $10 + 5\sqrt2$'dir, hepsi basittir ve baş katsayı pozitiftir. Sağdan başlayınca işaretler $+$, $-$, $+$, $-$ olur. Böylece $(0, 10)$ aralığında kutu, ancak ve ancak $10 - 5\sqrt2 < x < 5$ ise bir litreden fazla alır. En büyük hacim bu aralığın bir yerindedir. Grafik, $x = 3.9$ civarında $V \approx 1056$ olan bir tepe gösteriyor. N1 bu tepenin tam yerini türevle bulur.

::: check chk:pgr-from-graph
1. Üçüncü dereceden bir polinom $x$ eksenine 3'te değiyor, $-1$'de ekseni kesiyor ve $(0, -9)$ noktasından geçiyor. Polinomu bulun.
2. Derecesi 4 olan bir polinomun grafiği $y$ eksenine göre simetrik, $x$ eksenine 2'de değiyor ve $(0, 8)$ noktasından geçiyor. Polinomu bulun.
3. 16 cm × 10 cm'lik bir kartonun köşelerinden kenarı $x$ cm olan kareler kesiyoruz. Hacim hangi $x$ için 144 cm³ olur?
:::
