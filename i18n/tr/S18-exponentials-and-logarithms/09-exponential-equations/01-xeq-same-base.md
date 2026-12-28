---
title: "İki tarafta aynı taban"
source: content/S18-exponentials-and-logarithms/09-exponential-equations/01-xeq-same-base.md
source_hash: "96a98d37"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bazı üstel denklemler yeni bir araç gerektirmez. $2^x = 32$ denkleminin çözümü $x = 5$'tir, çünkü $32 = 2^5$. Bu kısımda bu fikri bir yönteme dönüştürüyoruz ve yöntemin bütün çözümleri verdiğini ispatlıyoruz.

## Üstel denklemler

::: definition def:xeq-equation (Üstel denklem)
Bilinmeyeni bir üste bulunan denkleme **üstel denklem** denir. $2^x = 32$, $3 \cdot 2^x = 50$ ve $4^x - 6 \cdot 2^x + 8 = 0$ birer örnektir.
:::

$x^2 = 9$ denklemi üstel bir denklem değildir: orada bilinmeyen tabandır. Bu fark önemlidir. $x^2 = 9$ denkleminin iki çözümü vardır: $3$ ve $-3$. $2^x = 8$ denkleminin ise yalnızca bir çözümü vardır, çünkü $x \mapsto 2^x$ fonksiyonu birebirdir.

## Üsleri karşılaştırın

::: proposition prop:xeq-compare (Aynı tabanın eşit kuvvetleri)
$b > 0$ ve $b \ne 1$ olsun. Bütün $s$ ve $t$ gerçek sayıları için,
$$ b^s = b^t \quad \text{ancak ve ancak} \quad s = t. $$
:::

::: proof
$s = t$ ise $b^s = b^t$ olur. Tersine, $b > 1$ için $x \mapsto b^x$ fonksiyonu @thm:expf-shape gereğince birebirdir, bu yüzden $b^s = b^t$ eşitliğinden $s = t$ çıkar. $0 < b < 1$ için $\frac{1}{b} > 1$ ve $b^x = \left(\frac{1}{b}\right)^{-x}$ olur. Böylece $b^s = b^t$ eşitliğinden $\left(\frac{1}{b}\right)^{-s} = \left(\frac{1}{b}\right)^{-t}$, sonra $-s = -t$ ve dolayısıyla $s = t$ çıkar.
:::

1 tabanı boşuna dışarıda bırakılmadı: her $s$ ve $t$ için $1^s = 1^t$ olur. Yöntem şudur. İki tarafı da aynı $b$ tabanının ($b > 0$ ve $b \ne 1$) kuvveti olarak yazın, sonra üsleri eşitleyin. Her adım denk bir denklem verir, bu yüzden hiçbir çözümü kaybetmeyiz ve fazladan çözüm kazanmayız.

::: example ex:xeq-four-eight
$4^{x + 1} = 8^x$ denklemini çözün.

4 ve 8'in ikisi de 2'nin kuvvetidir: $4 = 2^2$ ve $8 = 2^3$. Kuvvetin kuvveti kuralına göre,
$$ 4^{x + 1} = \left(2^2\right)^{x + 1} = 2^{2x + 2} \qquad \text{ve} \qquad 8^x = \left(2^3\right)^x = 2^{3x}. $$
Böylece denklem $2^{2x + 2} = 2^{3x}$ olur. @prop:xeq-compare gereğince bu, $2x + 2 = 3x$ denklemine denktir, yani $x = 2$. Kontrol edin: $4^3 = 64$ ve $8^2 = 64$. @fig:xeq-four-eight iki eğriyi gösteriyor.
:::

::: figure fig:xeq-four-eight {fig=s18-xeq-four-eight width=0.65}
$y = 4^{x + 1}$ ve $y = 8^x$ eğrileri tek bir noktada, $(2, 64)$ noktasında kesişir. Bu noktanın solunda birinci eğri daha yukarıdadır, sağında ikinci eğri.
:::

::: example ex:xeq-roots
\(a) $9^x = \frac{1}{27}$ ve (b) $25^x = 5\sqrt{5}$ denklemlerini çözün.

(a) $9^x = 3^{2x}$ ve $\frac{1}{27} = 3^{-3}$. Böylece $2x = -3$ ve $x = -\frac{3}{2}$.

(b) $25^x = 5^{2x}$ ve $5\sqrt{5} = 5^1 \cdot 5^{1/2} = 5^{3/2}$. Burada Bölüm 2'deki [[rational-exponent|rasyonel üs]] kullanılır. Böylece $2x = \frac{3}{2}$ ve $x = \frac{3}{4}$.
:::

::: example ex:xeq-quadratic-exponent
$2^{x^2 - 3x} = \frac{1}{4}$ denklemini çözün.

$\frac{1}{4} = 2^{-2}$ yazın. O zaman $x^2 - 3x = -2$ olur, yani $x^2 - 3x + 2 = (x - 1)(x - 2) = 0$. Çözümler $x = 1$ ve $x = 2$'dir. Burada üstel denklemin iki çözümü vardır, çünkü $x^2 - 3x$ üssü $-2$ değerini iki kez alır. @fig:xeq-quadratic-exponent bunu gösteriyor.
:::

::: figure fig:xeq-quadratic-exponent {fig=s18-xeq-quadratic-exponent width=0.65}
$y = 2^{x^2 - 3x}$ eğrisi ve $y = \frac{1}{4}$ doğrusu. $x = 1$ ve $x = 2$ noktalarında kesişirler. Eğrinin en alçak noktası $x = \frac{3}{2}$ noktasındadır ve yüksekliği $2^{-9/4} \approx 0.21$'dir.
:::

::: pitfall pit:xeq-different-bases (Farklı tabanların üsleri)
Canan, $4^{x + 1} = 8^x$ denklemini şöyle çözer: “İki taraf eşit, o hâlde üsler eşit: $x + 1 = x$. Bu yanlış, yani denklemin çözümü yok.” Ama @prop:xeq-compare iki tarafta aynı tabanı ister. 4 ve 8 tabanları farklıdır ve $4^3 = 8^2$ eşitliği, eşit olmayan üslerin eşit kuvvetler verebileceğini gösterir. Önce @ex:xeq-four-eight içindeki gibi iki tarafı da 2 tabanıyla yazın.
:::

## Kuvvetlerin çarpımları ve toplamları

Üs kuralları, bir denklemi çoğu zaman $b^s = b^t$ biçimine getirir.

::: example ex:xeq-product
$2^x \cdot 4^{x - 1} = 32$ denklemini çözün.

Sol taraf, çarpım kuralına göre $2^x \cdot 2^{2x - 2} = 2^{3x - 2}$ olur. Sağ taraf $2^5$'tir. Böylece $3x - 2 = 5$ ve $x = \frac{7}{3}$.
:::

::: example ex:xeq-common-factor
$3^{x + 2} + 3^x = 90$ denklemini çözün.

Burada solda kuvvetlerin bir toplamı var ve çarpım kuralı toplama uygulanmaz. Ama $3^{x + 2} = 9 \cdot 3^x$, bu yüzden sol taraf $9 \cdot 3^x + 3^x = 10 \cdot 3^x$ olur. Denklem $10 \cdot 3^x = 90$ olur, yani $3^x = 9 = 3^2$ ve $x = 2$.
:::

Her denklem bu yöntemle çözülmez. $2^x = 5$ denklemi, 2'yi 5'e çeviren üssü sorar ve 2'nin hiçbir basit kuvveti 5'e eşit değildir. @thm:expf-range gereğince tek bir çözüm vardır ve bu çözüm 2 ile 3 arasındadır. Sonraki kısım ona bir ad verir.

::: check chk:xeq-same-base
1. $5^{2x - 1} = 125$ ve $\left(\frac{1}{2}\right)^x = 16$ denklemlerini çözün.
2. $27^x = 9^{x + 2}$ denklemini çözün.
3. $3^{x^2} = 81$ denklemini çözün.
4. $2^{x + 3} - 2^x = 56$ denklemini çözün.
:::
