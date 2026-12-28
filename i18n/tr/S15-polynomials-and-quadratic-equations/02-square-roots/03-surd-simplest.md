---
title: Kareköklü ifadeleri sadeleştirmek
source: content/S15-polynomials-and-quadratic-equations/02-square-roots/03-surd-simplest.md
source_hash: "817404bd"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$\sqrt{8} + \sqrt{18}$, $\sqrt{50}$'ye eşit midir? Hesap makinesi $2.828 + 4.243 = 7.071$ ve $\sqrt{50} = 7.071$ verir. Öyle görünüyor. Ama $\sqrt{8} + \sqrt{18}$, $\sqrt{8 + 18} = \sqrt{26} \approx 5.10$ değildir. Ne olduğunu görmek için her kökten en büyük tam kare çarpanı dışarı alırız: $\sqrt{8} = \sqrt{4 \cdot 2} = 2\sqrt{2}$, $\sqrt{18} = \sqrt{9 \cdot 2} = 3\sqrt{2}$ ve $\sqrt{50} = \sqrt{25 \cdot 2} = 5\sqrt{2}$. Şimdi toplam $2\sqrt{2} + 3\sqrt{2} = 5\sqrt{2}$ olur, tıpkı 2 elma ile 3 elmanın 5 elma etmesi gibi.

@fig:surd-multiples bu sayıları uzunluk olarak gösteriyor. Bir ızgara karesinin köşegeninin uzunluğu $\sqrt{2}$'dir. 2 kareyi boydan boya geçen bir köşegenin uzunluğu $\sqrt{2^2 + 2^2} = \sqrt{8}$'dir ve 2 küçük köşegenden oluşur. Böylece $\sqrt{8} = 2\sqrt{2}$ eşitliği görülebilir.

::: figure fig:surd-multiples {fig=s15-surd-multiples width=0.85}
Bir ızgara üzerindeki köşegenler. Bir karenin köşegeninin uzunluğu $\sqrt{2}$'dir. Kenarı 2 olan karenin köşegeni ortasında bir ızgara noktasından geçer ve bu türden 2 parçadan oluşur, bu yüzden $\sqrt{8} = 2\sqrt{2}$. Kenarı 3 ve kenarı 5 olan karelerin köşegenleri $\sqrt{18} = 3\sqrt{2}$ ve $\sqrt{50} = 5\sqrt{2}$ eşitliklerini verir.
:::

## En sade biçim

::: definition def:surd-simplest (En sade kök biçimi)
$k$ bir rasyonel sayı ve $n \ge 2$ bir doğal sayı olmak üzere, $k\sqrt{n}$ kareköklü ifadesi, $n$'nin 1'den büyük hiçbir tam kare çarpanı yoksa **en sade kök biçimi**ndedir. Yani $4, 9, 16, 25, \ldots$ karelerinden hiçbiri $n$'yi bölmez. Ayrıca kök işaretinin altında kesir yoktur ve paydada kök yoktur.
:::

Yani $5\sqrt{2}$, $3\sqrt{10}$ ve $\frac{1}{2}\sqrt{3}$ en sade kök biçimindedir. $\sqrt{50}$, $2\sqrt{12}$ ve $\sqrt{\frac{1}{2}}$ ifadeleri öyle değildir: 25, 50'yi böler, 4, 12'yi böler ve $\sqrt{\frac{1}{2}}$ ifadesinde kökün altında bir kesir vardır.

$\sqrt{n}$'yi en sade biçime getirmek için $n$'yi asal çarpanların çarpımı olarak yazın. Eşit asalların her çifti bir kare verir ve kökten bir çarpan olarak dışarı çıkar.

::: example ex:surd-simplify
(a) $\sqrt{72} = \sqrt{2^3 \cdot 3^2} = \sqrt{2^2 \cdot 3^2} \cdot \sqrt{2} = 2 \cdot 3 \cdot \sqrt{2} = 6\sqrt{2}$.

(b) $\sqrt{300} = \sqrt{100 \cdot 3} = 10\sqrt{3}$.

(c) $\sqrt{252} = \sqrt{2^2 \cdot 3^2 \cdot 7} = 6\sqrt{7}$.

(d) $5\sqrt{48} = 5\sqrt{16 \cdot 3} = 5 \cdot 4\sqrt{3} = 20\sqrt{3}$.

(e) $\sqrt{\dfrac{3}{4}} = \dfrac{\sqrt{3}}{\sqrt{4}} = \dfrac{\sqrt{3}}{2}$.
:::

::: example ex:surd-not-simplest
$2\sqrt{18}$ kareköklü ifadesi en sade kök biçiminde değildir, çünkü 9, 18'i böler. İlk adım olan $2\sqrt{18} = 2\sqrt{9}\sqrt{2}$ doğrudur, ama bazı öğrenciler $2 \cdot 9\sqrt{2}$ ile durur. Doğru biçim $2 \cdot 3\sqrt{2} = 6\sqrt{2}$'dir, çünkü $\sqrt{9} = 3$'tür, 9 değil.
:::

İyi bir alışkanlık, önce en büyük tam kare çarpanı aramaktır. Daha küçük birini alırsanız devam etmeniz gerekir: $\sqrt{72} = \sqrt{4 \cdot 18} = 2\sqrt{18} = 2 \cdot 3\sqrt{2} = 6\sqrt{2}$. Sonuç aynıdır, adım sayısı daha fazladır.

## Benzer kareköklü ifadeler

::: definition def:surd-like (Benzer kareköklü ifadeler)
En sade kök biçimindeki iki kareköklü ifade, kök işaretinin altında aynı sayı varsa **benzer kareköklü ifadeler**dir. Yani $k\sqrt{n}$ ve $m\sqrt{n}$ benzer kareköklü ifadelerdir.
:::

Yani $2\sqrt{3}$ ve $-7\sqrt{3}$ benzer kareköklü ifadelerdir. $\sqrt{8}$ ve $\sqrt{50}$ ise sadeleştirdikten sonra benzer kareköklü ifadeler olur. $\sqrt{2}$ ve $\sqrt{3}$ benzer kareköklü ifadeler değildir.

Benzer kareköklü ifadeleri, cebirde benzer terimleri topladığımız gibi dağılma özelliğiyle toplarız: $k\sqrt{n} + m\sqrt{n} = (k + m)\sqrt{n}$. Benzer olmayan kareköklü ifadeler olduğu gibi kalır. $\sqrt{2} + \sqrt{3}$ toplamı tek bir $k\sqrt{n}$ kareköklü ifadesi olarak yazılamaz (@exr:surd-sum-not-one).

::: example ex:surd-add
(a) $3\sqrt{5} + 4\sqrt{5} - \sqrt{5} = (3 + 4 - 1)\sqrt{5} = 6\sqrt{5}$.

(b) $\sqrt{12} + \sqrt{27} = 2\sqrt{3} + 3\sqrt{3} = 5\sqrt{3}$.

(c) $\sqrt{50} - \sqrt{18} + \sqrt{3} = 5\sqrt{2} - 3\sqrt{2} + \sqrt{3} = 2\sqrt{2} + \sqrt{3}$.

(d) $\sqrt{20} + \sqrt{\dfrac{1}{5}}$. Önce $\sqrt{20} = 2\sqrt{5}$. Sonra, bir sonraki kısmın yöntemiyle $\sqrt{\dfrac{1}{5}} = \dfrac{1}{\sqrt{5}} = \dfrac{\sqrt{5}}{5}$. Böylece toplam $2\sqrt{5} + \frac{1}{5}\sqrt{5} = \frac{11}{5}\sqrt{5}$ olur.
:::

## Toplamların çarpımı

Dağılma özelliği, harflerde olduğu gibi, kareköklü ifadeler içeren toplamların çarpımlarını açar. Sonra çarpım kuralı $\sqrt{a}\sqrt{b}$'yi $\sqrt{ab}$'ye, $\sqrt{a}\sqrt{a}$'yı $a$'ya çevirir.

::: example ex:surd-expand
(a) $\sqrt{2}\left(3 + \sqrt{2}\right) = 3\sqrt{2} + 2$.

(b) $\left(2 + \sqrt{3}\right)\left(1 + \sqrt{3}\right) = 2 + 2\sqrt{3} + \sqrt{3} + 3 = 5 + 3\sqrt{3}$.

(c) $\left(1 + \sqrt{2}\right)^2 = \left(1 + \sqrt{2}\right)\left(1 + \sqrt{2}\right) = 1 + \sqrt{2} + \sqrt{2} + 2 = 3 + 2\sqrt{2}$.

(d) $\left(\sqrt{5} - \sqrt{2}\right)\left(\sqrt{5} + \sqrt{2}\right) = 5 + \sqrt{10} - \sqrt{10} - 2 = 3$.
:::

\(d) şıkkında kareköklü ifadeler birbirini götürür ve bir doğal sayı kalır. Bir sonraki kısmın fikri budur.

## Kareköklerin toplamı, toplamın karekökü değildir

::: pitfall pit:surd-sum ($\sqrt{a} + \sqrt{b} = \sqrt{a + b}$ midir?)
Hayır. $a = 9$ ve $b = 16$ için $\sqrt{9} + \sqrt{16} = 3 + 4 = 7$ buluruz, ama $\sqrt{9 + 16} = \sqrt{25} = 5$'tir. $\sqrt{a}\sqrt{b} = \sqrt{ab}$ çarpım kuralı doğrudur, ama toplamlar için böyle bir kural yoktur. Aynı biçimde $\sqrt{x^2 + 9}$, $x + 3$ değildir.
:::

$3 + 4 > 5$ örneği, kenarları 3, 4 ve 5 olan bir dik üçgendir. @fig:surd-triangle aynı resmin bütün pozitif $a$ ve $b$ için işlediğini gösteriyor.

::: figure fig:surd-triangle {fig=s15-surd-triangle width=0.6}
Dik kenarları $\sqrt{a}$ ve $\sqrt{b}$ olan bir dik üçgenin hipotenüsü, Pisagor bağıntısına göre $\sqrt{a + b}$'dir. İki dik kenar boyunca giden yol, hipotenüsten daha uzundur, bu yüzden $\sqrt{a} + \sqrt{b} > \sqrt{a + b}$. Burada $a = 9$ ve $b = 16$.
:::

Resim, düz yolun en kısa yol olduğu bilgisini kullanır. İşte yalnızca sayılarla bir ispat.

::: proposition prop:surd-sum (Kareköklerin toplamı)
$a > 0$ ve $b > 0$ olsun. O zaman $\sqrt{a} + \sqrt{b} > \sqrt{a + b}$.
:::

::: proof
$s = \sqrt{a} + \sqrt{b}$ olsun, bu pozitif bir sayıdır. Açarak,
$$ s^2 = \left(\sqrt{a} + \sqrt{b}\right)^2 = a + 2\sqrt{a}\sqrt{b} + b = a + b + 2\sqrt{ab}. $$
$ab > 0$ olduğundan $2\sqrt{ab}$ sayısı pozitiftir, bu yüzden $a + b < s^2$. İki sayı da pozitiftir, bu yüzden @prop:surd-increasing gereği $\sqrt{a + b} < \sqrt{s^2}$ olur. Son olarak $s > 0$ olduğundan @prop:surd-sqrt-square gereği $\sqrt{s^2} = s$ bulunur. Böylece $\sqrt{a + b} < \sqrt{a} + \sqrt{b}$.
:::

::: check chk:surd-simplest
1. En sade kök biçiminde yazın: $\sqrt{45}$, $\sqrt{98}$, $3\sqrt{24}$, $\sqrt{\dfrac{7}{9}}$.
2. $\sqrt{27} + \sqrt{75} - \sqrt{48}$ ifadesini hesaplayın.
3. $\left(3 - \sqrt{2}\right)^2$ ifadesini açın.
4. $\sqrt{16 + 9} = 4 + 3$ doğru mudur? Nedenini söyleyin.
:::
