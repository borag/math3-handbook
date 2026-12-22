---
title: Alıştırmalar
source: content/T1-elementary-number-theory/04-reciprocity/exercises.md
source_hash: "2c0b39a2"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:rcp-compute {level=1}
Karesel karşılıklılık yasasını ve tamamlayıcı yasaları kullanarak $\left(\frac{17}{101}\right)$, $\left(\frac{71}{73}\right)$ ve $\left(\frac{-21}{31}\right)$ değerlerini hesaplayın. Üç modül de asaldır.
:::

::: exercise exr:rcp-minus-three {level=1}
$p > 3$ olan her asal $p$ için $\left(\frac{-3}{p}\right) = \left(\frac{p}{3}\right)$ olduğunu gösterin. 50'nin altında $-3$'ün kare olduğu asalları listeleyin.
:::

::: exercise exr:rcp-gauss-five {level=1}
$\zeta = e^{2\pi i/5}$ olsun. $g = \zeta - \zeta^2 - \zeta^3 + \zeta^4 = 2\cos 72^\circ - 2\cos 144^\circ$ olduğunu gösterin ve $\cos 72^\circ = (\sqrt 5 - 1)/4$ eşitliğini kullanarak $g = \sqrt 5$ olduğunu gösterin.
:::

::: exercise exr:rcp-eisenstein-compute {level=1}
Eisenstein lemmasını kullanarak $\left(\frac{5}{11}\right)$ ve $\left(\frac{3}{13}\right)$ değerlerini hesaplayın. Her cevabı bir karekökle kontrol edin.
:::

::: exercise exr:rcp-seven {level=2}
$p \neq 7$ tek sayı olan bir asal olsun. Ancak ve ancak $p \equiv \pm 1, \pm 3, \pm 9 \pmod{28}$ ise $\left(\frac{7}{p}\right) = 1$ olduğunu gösterin.
:::

::: exercise exr:rcp-ten {level=2}
10'un $p$ asalı modülünde kare olduğu $p$ değerlerinin 40 modülündeki sınıflarını bulun.
:::

::: exercise exr:rcp-jacobi-compute {level=2}
10 007 sayısı asaldır. @alg:rcp-jacobi ile $\left(\frac{2024}{10\,007}\right)$ değerini hesaplayın ve her turdaki $(a, n)$ ikililerini listeleyin. 2024, 10 007 modülünde bir kare midir?
:::

::: exercise exr:rcp-jacobi-21 {level=2}
21 modülünde $\left(\frac{a}{21}\right) = 1$ olan tersinir $a$ elemanlarını ve 21 modülünde kare olan tersinir elemanları ayrı ayrı listeleyin. Hangi tersinir elemanlar birinci listede olup ikinci listede yoktur?
:::

::: exercise exr:rcp-8k3 {level=2}
$p_1, \dots, p_r$, $\equiv 3 \pmod 8$ olan asallar olsun ve $N = (p_1 \cdots p_r)^2 + 2$ olsun. $N$'nin her $q$ asal çarpanı için $\left(\frac{-2}{q}\right) = 1$ olduğunu, dolayısıyla $q \equiv 1$ ya da $3 \pmod 8$ olduğunu gösterin. Buradan $\equiv 3 \pmod 8$ olan sonsuz çoklukta asal bulunduğunu çıkarın.
:::

::: exercise exr:rcp-5k4 {level=2}
$n \geq 2$ olsun ve $N = 5 (n!)^2 - 1$ olsun. $N$'nin her $q$ asal çarpanı için $\left(\frac{5}{q}\right) = 1$ olduğunu, dolayısıyla $q \equiv \pm 1 \pmod 5$ olduğunu gösterin. $N$'nin $\equiv 4 \pmod 5$ olan ve $n$'den büyük olan bir asal çarpanı bulunduğunu, ayrıca $\equiv 4 \pmod 5$ olan sonsuz çoklukta asal bulunduğunu çıkarın.
:::

::: exercise exr:rcp-test-pairs {level=2 compute=true}
1000'in altında, tek sayı olan ve birbirinden farklı iki asaldan oluşan bütün ikililer için karesel karşılıklılık yasasını, her sembol için Euler ölçütüyle kontrol eden bir program yazın. Kaç çiftte $p \equiv q \equiv 3 \pmod 4$ olur? Programınızı `examples/T1/qres/jacobi_test.go` içindeki testle karşılaştırın.
:::

::: exercise exr:rcp-gauss-square-direct {level=3}
Bu alıştırma $g^2 = \left(\frac{-1}{p}\right) p$ eşitliğini karmaşık sayılarla ispatlar. $g_b = \sum_a \left(\frac{a}{p}\right) \zeta^{ab}$ olsun. O zaman @prop:rcp-shift gereğince $g_b = \left(\frac{b}{p}\right) g$ olur.

1. $1 \leq b \leq p - 1$ için $g_b g_{-b} = \left(\frac{-1}{p}\right) g^2$ olduğunu gösterin.
2. $\sum_{b=1}^{p-1} g_b g_{-b}$ toplamını $a$, $c$ ve $b$ üzerinden bir toplam olarak açın ve önce $b$ üzerinden toplayın.
3. Buradan $(p - 1) \left(\frac{-1}{p}\right) g^2 = p (p - 1)$ olduğunu çıkarın.
:::

::: exercise exr:rcp-squares-count {level=3}
$p$ ve $q$ birbirinden farklı ve tek sayı olan asallar olsun. $N$, $x_1^2 + \dots + x_q^2 \equiv 1 \pmod p$ denkliğinin $p$ modülündeki $(x_1, \dots, x_q)$ çözümlerinin sayısı olsun. $N = p^{q-1} + p^{(q-1)/2} \left(\frac{(-1)^{(q-1)/2}}{p}\right)$ eşitliğini verilmiş kabul edin.

1. Koordinatların devirli kaydırılması çözümleri çözümlere götürür. $N \equiv 1 + \left(\frac{q}{p}\right) \pmod q$ olduğunu gösterin.
2. $N$ formülünü Euler ölçütüyle $q$ modülünde indirgeyin ve karesel karşılıklılık yasasını çıkarın.
:::

::: exercise exr:rcp-fermat-divisors {level=3}
$m \geq 2$ olsun ve $q$, $F_m = 2^{2^m} + 1$ sayısının bir asal çarpanı olsun. $q \equiv 1 \pmod{2^{m+2}}$ olduğunu gösterin. Bunu $641 \mid F_5$ için kontrol edin ve 700'ün altında $F_5$'in hangi deneme bölenlerinin kaldığını söyleyin.
:::

::: exercise exr:rcp-composite-test {level=3}
$n > 1$ tek sayı olsun ve kare olmasın. $n$ modülünde $\left(\frac{a}{n}\right) = -1$ olan bir tersinir $a$ elemanı bulunduğunu gösterin. İpucu: $n$'nin asal çarpanlara ayrılışında üssü tek sayı olan bir $p$ asalı vardır.
:::

::: exercise exr:rcp-eisenstein-even {level=4 source=eisenstein1844}
Eisenstein'ın notu $u = 2, 4, \dots, p - 1$ çift sayılarını kullanır. $p$ tek sayı olan bir asal olsun ve $p \nmid a$ olsun; $a$ çift olabilir. $au = p \lfloor au/p \rfloor + r_u$ yazın.

1. $(-1)^{r_u} r_u$ sayılarının $p$ modülünde, bir sırayla, $2, 4, \dots, p - 1$ çift sayılarına denk olduğunu gösterin.
2. Buradan $\left(\frac{a}{p}\right) = (-1)^{\sum_u r_u}$ olduğunu, sonra da $\left(\frac{a}{p}\right) = (-1)^{\sum_u \lfloor au/p \rfloor}$ olduğunu çıkarın.
3. Formülü $a = 2$ ve $p = 7$ için kontrol edin.
:::

::: exercise exr:rcp-rousseau {level=4 source=rousseau1991}
Rousseau'nun ispatı, $pq$ modülünde tersinir elemanlardan oluşan iki kümeyi karşılaştırır; bu kümelerin her biri, her tersinir $x$ elemanı için $x$ ile $-x$'ten birini içerir. Çin kalan teoremi gereğince $pq$ modülünde bir tersinir eleman, $p$ ve $q$ modülünde birer tersinir elemandan oluşan bir çifttir.

1. $T$, $1 \leq a \leq p - 1$ ve $1 \leq b \leq (q - 1)/2$ olan $(a, b)$ ikilileri olsun. $T$'nin çarpımının $\left((-1)^{(q-1)/2}, (-1)^{\frac{p-1}{2} \cdot \frac{q+1}{2}}\right)$ olduğunu gösterin.
2. $S$, $1 \leq x \leq (pq - 1)/2$ olan, $pq$ modülündeki tersinir $x$ elemanları olsun. $S$'nin çarpımının $p$ modülünde $(-1)^{(q-1)/2} \left(\frac{q}{p}\right)$ ile, $q$ modülünde $(-1)^{(p-1)/2} \left(\frac{p}{q}\right)$ ile denk olduğunu gösterin.
3. $S$ ve $T$'nin çarpımları ortak bir işaret farkıyla aynıdır. Buradan karesel karşılıklılık yasasını çıkarın.
:::

::: exercise exr:rcp-lemmermeyer {level=4 source=lemmermeyer2000}
Lemmermeyer'in kitabı karesel karşılıklılık yasasının bilinen ispatlarını sıralar. Gauss'un sekiz ispatını yönteme göre gruplayın ve bu bölümün bunlardan hangisini izlediğini söyleyin.
:::
