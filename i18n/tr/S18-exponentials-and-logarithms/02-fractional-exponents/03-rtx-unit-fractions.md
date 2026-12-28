---
title: "$\\frac{1}{n}$ üssü"
source: content/S18-exponentials-and-logarithms/02-fractional-exponents/03-rtx-unit-fractions.md
source_hash: "3c33f841"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

S15'te üs, çarpan sayısını sayıyordu: $2^3 = 2 \cdot 2 \cdot 2$. Sonra üs kuralları, hiçbir şeyin sayılmadığı $2^0$ ve $2^{-3}$ için de bir anlam verdi. $2^0 = 1$ ve $2^{-3} = \frac{1}{8}$ seçimini yaptık, çünkü kuralları doğru tutan başka seçim yoktur. Şimdi aynısını $\frac{1}{2}$ üssü için yapacağız.

## Kuralların gerektirdiği

$2^{1/2}$ ifadesinin bir sayı belirttiğini ve $\left(a^m\right)^n = a^{mn}$ kuralının bu sayı için de doğru kaldığını varsayalım. O zaman şunu buluruz:

$$\left(2^{1/2}\right)^2 = 2^{\frac{1}{2} \cdot 2} = 2^1 = 2.$$

Demek ki $2^{1/2}$, karesi 2 olan bir sayı olmalıdır: $\sqrt{2}$ ya da $-\sqrt{2}$. S15'teki $2^n$ kuvvetlerinin hepsi pozitifti, bu yüzden pozitif olanı alırız: $2^{1/2} = \sqrt{2}$. Aynı biçimde $\left(2^{1/3}\right)^3 = 2$ eşitliği $2^{1/3} = \sqrt[3]{2}$ olmasını gerektirir. Bu, bölümün başındaki su deposunun ayrıtıdır.

$a^m \cdot a^n = a^{m+n}$ kuralı da aynı cevabı verir: $2^{1/2} \cdot 2^{1/2} = 2^{1/2 + 1/2} = 2^1$. @fig:rtx-side-edge anlamı resimlerle gösterir. $a^{1/2}$ kuvveti, alanı $a$ olan karenin kenarıdır. $a^{1/3}$ ise hacmi $a$ olan küpün ayrıtıdır.

::: figure fig:rtx-side-edge {fig=s18-rtx-side-edge width=0.85}
(a) Alanı 5 olan karenin kenarı $5^{1/2} = \sqrt{5} \approx 2.24$'tür. (b) Hacmi 5 olan küpün ayrıtı $5^{1/3} = \sqrt[3]{5} \approx 1.71$'dir.
:::

::: definition def:rtx-unit-fraction ($\frac{1}{n}$ üssü)
$a > 0$ ve $n \ge 2$ bir doğal sayı olsun. $a^{1/n}$ kuvvetini $a^{1/n} = \sqrt[n]{a}$ diye tanımlarız.
:::

Buna göre $81^{1/4} = 3$, $1000^{1/3} = 10$, $\left(\frac{1}{32}\right)^{1/5} = \frac{1}{2}$ ve $7^{1/2} = \sqrt{7}$ olur. Tanıma göre $a^{1/n}$ pozitiftir ve $\left(a^{1/n}\right)^n = a$ olur.

$n$ tek sayı olduğunda ve $\sqrt[n]{a}$ negatif $a$ için tanımlı olduğunda bile $a > 0$ koşulunu isteriz. Negatif tabanda neyin ters gittiğini Kısım 4 gösterir. Negatif bir sayı için kök işaretini koruruz: $\sqrt[3]{-8}$ gibi. Taban 0 ise gerektiğinde $\sqrt[n]{0} = 0$ yazarız.

## Dörtte birlik adımlar

Tabanı 16 alın ve üsleri $0, \frac{1}{4}, \frac{1}{2}, \frac{3}{4}, 1$ alın. $16^0 = 1$ ve $16^1 = 16$ olur. Sonra $16^{1/4} = \sqrt[4]{16} = 2$ ve $16^{1/2} = 4$ olur. $a^m \cdot a^n = a^{m+n}$ kuralı doğru kalacaksa $16^{3/4} = 16^{1/2} \cdot 16^{1/4} = 8$ olur. Kısım 4, $16^{3/4}$ kuvvetini tanımlar ve aynı değeri verir. Böylece değerler $1, 2, 4, 8, 16$ olur. Üssün her $\frac{1}{4}$ artışı, @fig:rtx-quarters içinde görüldüğü gibi, değeri aynı sayıyla, 2 ile çarpar.

::: figure fig:rtx-quarters {fig=s18-rtx-quarters width=0.9}
Üstte, eşit adımlarla $0, \frac{1}{4}, \frac{1}{2}, \frac{3}{4}, 1$ üsleri. Altta, bu üslerde 16'nın kuvvetleri. Üsse $\frac{1}{4}$ eklemek kuvveti $16^{1/4} = 2$ ile çarpar.
:::

Bölümün ana fikri budur. Üs eşit miktarlarda artınca kuvvet her defasında aynı sayıyla çarpılır. Bölüm 4 üstel fonksiyonları bu fikir üzerine kurar.

## 1'den büyük bir sayının kökleri

::: proposition prop:rtx-roots-to-one (1'den büyük bir sayının kökleri)
$a > 1$ ve $n \ge 1$ bir doğal sayı olsun. O zaman $a^{1/(n+1)} < a^{1/n}$ olur ve bu köklerin hepsi 1'den büyüktür. ($n = 1$ için $a^{1/1}$ ifadesini $a$ diye okuruz.)
:::

::: proof
$x = a^{1/n}$ ve $y = a^{1/(n+1)}$ olsun. O zaman $x > 1$ olur: aksi hâlde $0 < x \le 1$ olurdu ve @prop:rtx-power-order gereği $a = x^n \le 1$ çıkardı, bu yanlıştır. Aynı biçimde $y > 1$ olur. $y \ge x$ olduğunu varsayalım. O zaman @prop:rtx-power-order gereği $y^{n+1} \ge x^{n+1}$ olur ve $x > 1$ olduğu için $x^{n+1} = x \cdot x^n > x^n$ olur. Böylece $a = y^{n+1} > x^n = a$ çıkar, bu olanaksızdır. Demek ki $y < x$ olur.
:::

Yani $2 > \sqrt{2} > \sqrt[3]{2} > \sqrt[4]{2} > \ldots > 1$. @fig:rtx-roots-of-two, 2'nin ilk on iki kökünü gösterir. Kökler 1'e gitgide yaklaşır. Örneğin $2^{1/12} \approx 1.0595$ ve $2^{1/100} \approx 1.0070$ olur.

::: figure fig:rtx-roots-of-two {fig=s18-rtx-roots-of-two width=0.8}
$n = 1, 2, \ldots, 12$ için $2^{1/n}$ kökleri. Her biri kendinden öncekinden küçüktür ve hepsi 1'den büyüktür.
:::

## Müzikte on iki eşit adım

$2^{1/12}$ kökü her piyanonun içindedir. Bir telin titreşim hızı (frekansı) 2 katına çıkınca sesi bir oktav yükselir. Piyano her oktavı 12 eşit adıma, yani yarım sese böler ve bugün yaygın olan akortta her adım frekansı aynı $f$ çarpanıyla çarpar. On iki adım bir oktav eder, bu yüzden $f^{12} = 2$ ve $f = 2^{1/12} \approx 1.0595$ olur.

::: example ex:rtx-piano
Bir piyanoda orta do sesinden sonraki la sesinin frekansı 440 hertzdir. Bir oktav yukarıdaki la sesinin ve ilk la sesinden 7 adım (bir tam beşli) yukarıdaki sesin frekanslarını bulun.

Bir oktav yukarıda frekans $440 \cdot 2 = 880$ hertz olur. Yedi adım frekansı $\left(2^{1/12}\right)^7 = 2^{7/12} \approx 1.4983$ ile çarpar. Böylece ses yaklaşık $440 \cdot 1.4983 \approx 659.3$ hertz olur. Bu çarpan $\frac{3}{2}$'ye yakındır ve oranı böyle olan iki ses birbiriyle iyi uyum sağlar.
:::

@fig:rtx-semitones bir oktavın on iki adımını gösterir. Frekanslar eşit miktarlarla değil, eşit çarpanlarla artar.

::: figure fig:rtx-semitones {fig=s18-rtx-semitones width=0.95}
440 hertzlik la sesinden 880 hertzlik la sesine kadar 13 sesin frekansları. Her sütun kendinden önceki sütunun $2^{1/12}$ katı yüksekliktedir, yani sütunlar eşit çarpanlarla büyür. Kesikli çizgi ilk ve son sütunu birleştirir. Aradaki bütün sütunlar bu çizginin altında kalır.
:::

::: check chk:rtx-unit-fractions
1. $49^{1/2}$, $125^{1/3}$, $\left(\frac{16}{81}\right)^{1/4}$ ve $0.00001^{1/5}$ değerlerini hesaplayın.
2. Üs kurallarını kullanarak $10^{1/2}$ sayısının neden $\sqrt{10}$ olması gerektiğini açıklayın.
3. $3^{1/3}$ ve $3^{1/4}$ sayılarından hangisi daha büyüktür? Bir gerekçe verin.
4. $2^{1/12} \approx 1.0595$ değerini kullanarak 440 hertzlik la sesinden bir adım yukarıdaki sesin frekansını bulun.
:::
