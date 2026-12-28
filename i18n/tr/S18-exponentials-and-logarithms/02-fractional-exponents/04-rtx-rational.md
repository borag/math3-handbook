---
title: "Rasyonel üsler"
source: content/S18-exponentials-and-logarithms/02-fractional-exponents/04-rtx-rational.md
source_hash: "4d2f844e"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$a^{1/n}$ ifadesini biliyoruz. $8^{2/3}$ ne olmalı? $\frac{2}{3}$ üssü $2 \cdot \frac{1}{3}$ olarak yazılabilir, bu yüzden $\left(a^m\right)^n = a^{mn}$ kuralı $8^{2/3} = \left(8^{1/3}\right)^2 = 2^2 = 4$ sonucunu düşündürür. Aynı kural $8^{2/3} = \left(8^2\right)^{1/3} = \sqrt[3]{64} = 4$ sonucunu da düşündürür. İki yol da 4 verir ve Kısım 2'deki @prop:rtx-power-root bunların her zaman aynı olduğunu söyler.

## Tanım

::: definition def:rtx-rational-exponent (Rasyonel üs)
$a > 0$ olsun. $m$ bir tam sayı ve $n \ge 1$ bir doğal sayı olsun. $a$ sayısının $\frac{m}{n}$ **rasyonel üs**lü kuvveti şudur:

$$a^{m/n} = \left(\sqrt[n]{a}\right)^m = \sqrt[n]{a^m}.$$
:::

$n = 1$ için bu, S15'teki $a^m$ kuvvetidir. $m = 1$ için ise Kısım 3'teki $a^{1/n}$ olur. Tanımdaki iki biçim @prop:rtx-power-root gereği eşittir. Her $a^{m/n}$ kuvveti pozitiftir.

::: example ex:rtx-compute
\(a) $8^{2/3}$, (b) $27^{-4/3}$, (c) $\left(\frac{1}{16}\right)^{3/4}$ ve (d) $32^{0.4}$ değerlerini hesaplayın.

(a) $8^{2/3} = \left(\sqrt[3]{8}\right)^2 = 2^2 = 4$.

(b) $27^{-4/3} = \left(\sqrt[3]{27}\right)^{-4} = 3^{-4} = \frac{1}{81}$.

(c) $\left(\frac{1}{16}\right)^{3/4} = \left(\frac{1}{2}\right)^3 = \frac{1}{8}$.

(d) $0.4 = \frac{2}{5}$ olduğundan $32^{0.4} = \left(\sqrt[5]{32}\right)^2 = 2^2 = 4$.
:::

## Bir kesrin farklı yazılışları

$\frac{2}{3}$ kesri aynı zamanda $\frac{4}{6}$ ve $\frac{-6}{-9}$ kesridir. $m$ ve $n$ kullanan bir tanım, kesrin her adı için aynı kuvveti vermelidir. Yoksa $8^{2/3}$ iki değer alırdı.

::: proposition prop:rtx-well-defined (Kuvvet, kesrin adına bağlı değildir)
$a > 0$ olsun. $n, q \ge 1$ doğal sayılar olmak üzere $\frac{m}{n} = \frac{p}{q}$ ise $a^{m/n} = a^{p/q}$ olur.
:::

::: proof
$x = a^{m/n}$ ve $y = a^{p/q}$ olsun. Tanıma göre $x > 0$ ve $x^n = a^m$, aynı şekilde $y > 0$ ve $y^q = a^p$ olur. Bu durumda $x^{nq} = \left(x^n\right)^q = a^{mq}$ ve $y^{nq} = \left(y^q\right)^n = a^{pn}$ bulunur. $\frac{m}{n} = \frac{p}{q}$ eşitliğinden $mq = pn$ elde ederiz. Dolayısıyla $x^{nq} = y^{nq}$ olur ve $x$ ile $y$ pozitiftir. @prop:rtx-power-order gereği $x = y$ olur.
:::

## Rasyonel üsler için kurallar

::: theorem thm:rtx-laws (Rasyonel üsler için üs kuralları)
$a > 0$ ve $b > 0$ olsun, $r$ ve $s$ rasyonel sayılar olsun. Bu durumda şunlar doğrudur:

1. $a^r \cdot a^s = a^{r+s}$;
2. $\dfrac{a^r}{a^s} = a^{r-s}$;
3. $\left(a^r\right)^s = a^{rs}$;
4. $(ab)^r = a^r b^r$;
5. $\left(\dfrac{a}{b}\right)^r = \dfrac{a^r}{b^r}$.
:::

::: proof
Fikir, her kuvveti tek bir kökün tam sayı kuvveti olarak yazmak ve sonra tam sayı üsler için kuralları (@thm:exp-laws-integers) kullanmaktır.

1 ve 2. $r = \frac{m}{n}$ ve $s = \frac{p}{n}$ yazın, yani paydası aynı olsun. $u = \sqrt[n]{a}$ olsun. Tanıma göre $a^r = u^m$ ve $a^s = u^p$ olur. Böylece $a^r a^s = u^{m+p} = a^{(m+p)/n} = a^{r+s}$ ve $\frac{a^r}{a^s} = u^{m-p} = a^{r-s}$ bulunur.

3. $r = \frac{m}{n}$ ve $s = \frac{p}{q}$ yazın ve $u = \sqrt[nq]{a}$ olsun, yani $u^{nq} = a$. O zaman @prop:rtx-well-defined gereği $a^r = a^{mq/(nq)} = u^{mq}$ olur. $v = \left(a^r\right)^{1/q}$ olsun. $v$ pozitiftir ve $v^q = a^r = u^{mq} = \left(u^m\right)^q$ olduğundan @prop:rtx-power-order gereği $v = u^m$ olur. Böylece $\left(a^r\right)^s = v^p = u^{mp} = a^{mp/(nq)} = a^{rs}$ bulunur.

4. $r = \frac{m}{n}$ yazın. @prop:rtx-product gereği $\sqrt[n]{ab} = \sqrt[n]{a} \cdot \sqrt[n]{b}$ olur. İki tarafın $m$. kuvvetini alın ve $(uv)^m = u^m v^m$ eşitliğini kullanın.

5. Aynı ispat, @prop:rtx-quotient önermesiyle yapılır.
:::

Böylece S15'teki bütün kurallar, taban pozitif olmak üzere rasyonel üsler için de geçerli kalır. Bu kuralları köklü ifadeleri sadeleştirmek için kullanırız.

::: example ex:rtx-laws
$x > 0$ için şunları sadeleştirin: (a) $\sqrt{x} \cdot \sqrt[3]{x}$, (b) $\dfrac{x^{3/4}}{x^{1/4}}$, (c) $\left(x^{2/3}\right)^{9}$ ve (d) $\sqrt[3]{x\sqrt{x}}$.

(a) $x^{1/2} \cdot x^{1/3} = x^{1/2 + 1/3} = x^{5/6} = \sqrt[6]{x^5}$.

(b) $x^{3/4 - 1/4} = x^{1/2} = \sqrt{x}$.

(c) $x^{(2/3) \cdot 9} = x^6$.

(d) $x\sqrt{x} = x^{1} \cdot x^{1/2} = x^{3/2}$, bu yüzden $\sqrt[3]{x\sqrt{x}} = \left(x^{3/2}\right)^{1/3} = x^{1/2} = \sqrt{x}$.
:::

## Kâğıt boyutları

Bir A4 kâğıdı $210 \text{ mm} \times 297 \text{ mm}$ boyutlarındadır. A0, A1, A2 gibi boyutlar iki kurala uyar. A0'ın alanı $1 \text{ m}^2$'dir. Bir kâğıdı uzun kenarının ortasından keserek iki eş parçaya ayırmak bir sonraki boyutu verir ve yarılar kâğıda benzerdir. @fig:rtx-paper kesimleri gösterir.

::: figure fig:rtx-paper {fig=s18-rtx-paper width=0.75}
A1, A2, A3, A4 ve A5 olarak kesilmiş bir A0 kâğıdı. Her kesim alanı yarıya indirir ve şekli korur: uzun kenar, kısa kenarın $\sqrt{2}$ katıdır.
:::

::: example ex:rtx-paper
A0 ve A4 kâğıtlarının kenarlarını bulun.

Bir kâğıdın kenarları $x$ ve $y$ olsun, $y > x$. Kâğıdın yarısının kenarları $\frac{y}{2}$ ve $x$'tir ve benzer olmaları $\frac{y}{x} = \frac{x}{y/2}$ demektir. Buradan $y^2 = 2x^2$ ve $y = 2^{1/2} x$ bulunur. A0 için $xy = 2^{1/2}x^2 = 1$, yani $x^2 = 2^{-1/2}$ olur ve şunu buluruz:

$$x = 2^{-1/4} \approx 0.841 \text{ m}, \qquad y = 2^{1/2} \cdot 2^{-1/4} = 2^{1/4} \approx 1.189 \text{ m}.$$

A4, 4 kesimden sonra elde edilir ve iki kesim her kenarı yarıya indirir. Böylece A4'ün kenarları $2^{-1/4} \cdot 2^{-2} = 2^{-9/4} \approx 0.210$ m ve $2^{1/4} \cdot 2^{-2} = 2^{-7/4} \approx 0.297$ m olur. Bunlar, A4 kâğıdının 210 mm ve 297 mm'lik kenarlarıdır.
:::

## Taban neden pozitif olmalı

::: pitfall pit:rtx-negative-base ($(-8)^{1/3}$ nedir?)
$(-8)^{1/3} = \sqrt[3]{-8} = -2$ yazmak cazip gelir. Ama $\frac{1}{3} = \frac{2}{6}$ ve $\frac{2}{6}$ ile yapılan tanım $(-8)^{2/6} = \sqrt[6]{(-8)^2} = \sqrt[6]{64} = 2$ verir. Bir kuvvet $-2$ ve 2 gibi iki değere sahip olamaz. Negatif bir tabanda @prop:rtx-well-defined bozulur, kurallar da bozulur: $\left((-8)^2\right)^{1/2} = 8$ olur, $-8$ değil. Bu yüzden kitap rasyonel üsleri yalnızca pozitif taban için kullanır. Negatif bir sayının küpkökü için kök işaretiyle $\sqrt[3]{-8}$ yazın.
:::

@fig:rtx-negative-base, $-8$ sayısından çıkıp farklı sayılarda biten iki yolu gösterir.

::: figure fig:rtx-negative-base {fig=s18-rtx-negative-base width=0.9}
$-8$ sayısından çıkan iki yol. Üstte küpkök $-2$ verir. Altta kare 64 verir ve altıncı dereceden kök 2 verir. $\frac{1}{3}$ ve $\frac{2}{6}$ üsleri eşittir ama yollar farklı sayılarda biter.
:::

Hesap makineleri $(-8)^{1/3}$ için farklı cevaplar verir: bazıları hata, bazıları $-2$, bazıları da S23'te karşılaşacağınız bir karmaşık sayı. Bu kitapta $(-8)^{1/3}$ yazımını kullanmıyoruz; $-8$'in küpkökünü $\sqrt[3]{-8}$ diye yazıyoruz.

## Bir eğri üzerindeki noktalar

Taban 2 için artık her rasyonel $x$ değerinde $2^x$ değerini biliyoruz. @fig:rtx-points, $x$ değerleri $\frac{1}{4}$'lük adımlarla giderken $(x, 2^x)$ noktalarını gösterir. Noktalar düzgün, yükselen bir eğri üzerinde bulunur. Aralarında, $x = \sqrt{2}$ gibi irrasyonel sayılarda boşluklar vardır. Bölüm 3 bu boşlukları doldurur.

::: figure fig:rtx-points {fig=s18-rtx-points width=0.8}
$x = -2, -\frac{7}{4}, \ldots, 3$ için $\frac{1}{4}$'lük adımlarla $\left(x, 2^x\right)$ noktaları. Büyük noktaların üsleri tam sayıdır. İki nokta arasındaki $x = \sqrt{2}$ değerinde $2^x$ nedir?
:::

::: check chk:rtx-rational
1. $9^{3/2}$, $16^{-3/4}$, $\left(\frac{27}{8}\right)^{2/3}$ ve $100^{0.5}$ değerlerini hesaplayın.
2. $x > 0$ için $x$'in bir kuvveti olarak yazın: $\sqrt[4]{x^3}$, $\dfrac{1}{\sqrt[3]{x}}$ ve $x^2\sqrt{x}$.
3. $a, b > 0$ için $\left(a^{1/2} b^{1/3}\right)^6$ ifadesini sadeleştirin.
4. $2^{2/3}$, $4^{1/3}$ ve $8^{2/9}$ sayılarından hangileri eşittir? Gerekçesini yazın.
:::
