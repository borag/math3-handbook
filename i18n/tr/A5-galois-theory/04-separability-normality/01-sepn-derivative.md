---
title: Katlı kökler ve türev
source: content/A5-galois-theory/04-separability-normality/01-sepn-derivative.md
source_hash: "015786bd"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

N1'de $x^n$ ifadesinin türevi, fark bölümlerinin limiti olarak bulunur ve $nx^{n-1}$ olur. Bir polinom için cevap, katsayılara bağlı bir formüldür ve bu formül her cisim üzerinde anlamlıdır. Bu formülü tanım olarak alırız.

## Formal türev

::: definition def:sepn-formal-derivative (Formal türev)
$K$ bir cisim olsun ve $f = a_0 + a_1x + a_2x^2 + \dots + a_nx^n \in K[x]$ olsun. $f$ polinomunun **formal türev**i (formal derivative) şu polinomdur:
$$ f' = a_1 + 2a_2x + 3a_3x^2 + \dots + na_nx^{n-1} \in K[x] . $$
Burada $ia_i$, $a_i + \dots + a_i$ toplamı anlamına gelir ve toplamda $i$ terim vardır. Bu, $a_i$ ile $K$ cisminin $i \cdot 1$ elemanının çarpımıdır.
:::

::: lean def:sepn-formal-derivative
:::

$\mathbb{R}$ üzerinde bu, kuvvet kuralı ve doğrusallık sayesinde N1'deki türevdir. A4, Bölüm 6 aynı tanımı kullandı ve $Df$ yazdı (@lem:irrt-squarefree). Formal türev limit gerektirmez, bu yüzden limitin hiçbir anlam taşımadığı $\mathbb{F}_p$ üzerinde de çalışır.

::: proposition prop:sepn-derivative-rules (Formal türev için kurallar)
$f, g \in K[x]$, $c \in K$ ve $n \geq 1$ olsun. O zaman

1. $(f + g)' = f' + g'$ ve $(cf)' = cf'$;
2. $(fg)' = f'g + fg'$;
3. $(f^n)' = nf^{n-1}f'$;
4. $f$ sabit olduğunda $f' = 0$.
:::

::: proof
Madde 1 ve madde 4 tanımdan, katsayı katsayı gelir. Madde 2'nin iki tarafı da sabit $g$ için $f$'de, sabit $f$ için $g$'de doğrusaldır. Bu yüzden madde 2'yi $f = x^i$ ve $g = x^j$ için kontrol etmek yeterlidir. Sol taraf $(i + j)x^{i+j-1}$ olur. Sağ taraf $ix^{i-1}x^j + x^ijx^{j-1}$ olur ve aynıdır. Madde 3, madde 2'den $n$ üzerinden tümevarımla çıkar: $(f^{n+1})' = (f^n)'f + f^nf' = nf^{n-1}f'f + f^nf' = (n + 1)f^nf'$.
:::

::: lean prop:sepn-derivative-rules
:::

Analizdeki bazı kurallar geçerli kalır, bazıları kalmaz. Karakteristik 0'da $f'$ polinomunun derecesi $\deg f - 1$'dir, çünkü baş katsayı $na_n$ sıfır değildir. Karakteristik $p$'de $n$ çarpanı sıfır olabilir.

::: pitfall pit:sepn-derivative-zero (Türevi 0 olan sabit olmayan bir polinom)
$\mathbb{F}_p$ üzerinde $x^p$ ifadesinin türevi $px^{p-1} = 0$'dır. Yani $f' = 0$ olması $f$'nin sabit olmasını gerektirmez. $\mathbb{F}_5$ üzerinde $x^5 + x + 1$ polinomunun türevi 1'dir, yani derece 4 düşer. $\mathbb{F}_3$ üzerinde $2x^6 + x^3 + 1$ polinomunun türevi $12x^5 + 3x^2 = 0$'dır. “$f' = 0$, o hâlde $f$ sabittir” diye biten bir analiz argümanı burada geçersizdir.
:::

## Katlı kökler

$f \in K[x]$ sıfırdan farklı olsun, $L$ de $K$'nin bir genişlemesi olsun ve $\alpha \in L$, $f$'nin bir kökü olsun. Çarpan teoremine göre $x - \alpha$, $L[x]$ içinde $f$'yi böler. $(x - \alpha)^m \mid f$ olacak şekildeki en büyük $m$, S17'deki gibi $\alpha$'nın [[root-multiplicity|katlılığıdır]]. Katlılığı en az 2 olan bir kök **katlı kök**tür (multiple root), katlılığı 1 olan kök ise basit köktür. O zaman $g \in L[x]$ ve $g(\alpha) \neq 0$ için $f = (x - \alpha)^mg$ olur.

::: theorem thm:sepn-multiple-root (Katlı kökler ve türev)
$f \in K[x]$ sıfırdan farklı olsun.

1. $f$'nin bir $L$ genişlemesindeki bir $\alpha$ kökü ancak ve ancak $f'(\alpha) = 0$ ise katlı köktür.
2. $d = \gcd(f, f')$ monik en büyük ortak böleni, $K$'nin her $L$ genişlemesi için, $K[x]$ içinde hesaplansa da $L[x]$ içinde hesaplansa da aynıdır.
3. $f$'nin ancak ve ancak $d \neq 1$ ise $K$'nin bir genişlemesinde katlı kökü vardır. O zaman $f$'nin katlı kökleri $d$'nin kökleridir.
4. $K$'nin karakteristiği 0 ise, $f$'nin katlılığı $m$ olan bir kökü, $f'$'nin katlılığı $m - 1$ olan bir köküdür.
:::

::: proof
1. $g(\alpha) \neq 0$ olacak şekilde $f = (x - \alpha)^mg$ yazın. @prop:sepn-derivative-rules gereğince şu eşitlik vardır:
$$ f' = m(x - \alpha)^{m-1}g + (x - \alpha)^mg' = (x - \alpha)^{m-1}\bigl(mg + (x - \alpha)g'\bigr) . $$
$m = 1$ ise $f'(\alpha) = g(\alpha) \neq 0$ olur. $m \geq 2$ ise $(x - \alpha)^{m-1}$ çarpanı $f'(\alpha) = 0$ verir.

2. Öklid algoritması (@thm:pdiv-euclid) kalanlı bölme yapar. $K[x]$ içindeki iki polinomun bölmesi, kalan tek olduğu için $L[x]$ içinde de aynı bölümü ve kalanı verir. Yani algoritma $K[x]$ içinde ve $L[x]$ içinde aynı biçimde işler ve aynı monik en büyük ortak bölenle biter.

3. @thm:splf-existence gereğince $f$'nin üzerinde parçalandığı bir $L$ genişlemesi vardır. $\alpha$ bir genişlemede katlı kökse, madde 1 gereğince $x - \alpha$ hem $f$'yi hem $f'$'yi böler, dolayısıyla $d$'yi böler ve $d \neq 1$ olur. $d \neq 1$ ise $d$, $f$'yi böler, bu yüzden $d$, $L$ üzerinde parçalanır (@prop:splf-split-factors). $d$'nin her kökü hem $f$'nin hem $f'$'nin köküdür, dolayısıyla madde 1 gereğince katlı köktür. Aynı argüman, katlı köklerin tam olarak $d$'nin kökleri olduğunu gösterir.

4. $f'$ formülünde ikinci çarpanın $\alpha$'daki değeri $m\,g(\alpha)$'dır. Karakteristik 0'da bu sıfır değildir. Yani $(x - \alpha)^{m-1}$, $f'$'yi böler ve $(x - \alpha)^m$ bölmez.
:::

::: lean thm:sepn-multiple-root
:::

Teoremi yararlı kılan şey madde 2'dir. $f$'nin katlı kökü olup olmadığını öğrenmek için $K[x]$ dışına hiç çıkmayız: $f$ ve $f'$ üzerinde Öklid algoritması, elimizde hiçbir kök olmadan soruyu cevaplar.

::: example ex:sepn-gcd (Bir beşinci dereceden polinomun katlı kökleri)
$f = x^5 - x^4 - 2x^3 + 2x^2 + x - 1$ olsun, yani $f' = 5x^4 - 4x^3 - 6x^2 + 4x + 1$. Bölme
$$ f = \Bigl(\tfrac15x - \tfrac{1}{25}\Bigr)f' - \tfrac{24}{25}(x^3 - x^2 - x + 1) , $$
verir ve sonraki bölmenin kalanı 0'dır, çünkü $f' = (5x + 1)(x^3 - x^2 - x + 1)$. Yani $\gcd(f, f') = x^3 - x^2 - x + 1 = (x - 1)^2(x + 1)$. $f$'nin katlı kökleri 1 ve $-1$'dir. Madde 4 gereğince katlılıkları 3 ve 2'dir ve gerçekten $f = (x - 1)^3(x + 1)^2$ olur. @fig:sepn-gcd içindeki resim yol boyunca dereceleri gösterir.
:::

::: figure fig:sepn-gcd {fig=a5-sepn-gcd width=0.95}
$f$ ve $f'$ üzerinde Öklid algoritması, yüksekliği derece olan çubuklarla çizilmiştir. Solda: $f = (x - 1)^3(x + 1)^2$ için dereceler 5, 4, 3'tür ve gölgeli, derecesi 3 olan $r_1$ kalanı, en büyük ortak bölen $(x - 1)^2(x + 1)$'in bir katıdır. Sağda: $f = x^3 - 2$ için dereceler 3, 2, 0'dır. Sıfırdan farklı son kalan bir sabittir, bu yüzden en büyük ortak bölen 1'dir ve kökler birbirinden farklıdır.
:::

Resmin sağ tarafında $x^3 - 2$ ve $3x^2$ polinomlarının en büyük ortak böleni 1'dir. Yani 2'nin $\mathbb{C}$ içindeki üç küpkökü birbirinden farklıdır. Bunu $\sqrt[3]{2}$, $\omega\sqrt[3]{2}$ ve $\omega^2\sqrt[3]{2}$ ifadelerinden zaten biliyorduk. Karakteristiği 3 olan bir cisim üzerinde cevap değişir: orada $f' = 3x^2 = 0$ olur ve $\gcd(f, 0) = f$ olur.

::: check chk:sepn-derivative
1. $x^7 + 3x^3 + x$ polinomunun formal türevini $\mathbb{F}_7$ üzerinde ve $\mathbb{F}_3$ üzerinde hesaplayın.
2. $x^3 - 3x - 2$ polinomunun $\mathbb{Q}$ üzerinde katlı kökü olup olmadığına, türevle en büyük ortak böleni kullanarak karar verin.
3. $\mathbb{F}_2$ üzerinde $x^2 + 1$ polinomu $(x + 1)^2$'dir. Türevi nedir ve @thm:sepn-multiple-root teoreminin 1. maddesi 1 kökünde ne söyler?
:::
