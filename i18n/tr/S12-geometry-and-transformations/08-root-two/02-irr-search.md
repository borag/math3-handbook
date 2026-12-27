---
title: Kesri arama
source: content/S12-geometry-and-transformations/08-root-two/02-irr-search.md
source_hash: "a6ce0970"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$\sqrt{2}$ sayısının, $p$ ve $q \ge 1$ doğal sayılarıyla $\frac{p}{q}$ kesri olduğunu varsayın. O zaman $\left(\frac{p}{q}\right)^2 = 2$ olur, yani $\frac{p^2}{q^2} = 2$. İki tarafı $q^2$ ile çarpın:
$$
p^2 = 2q^2 .
$$
Yani iki doğal sayı arıyoruz: birincisinin karesi, ikincisinin karesinin iki katı olsun. Her $q$ için $\frac{p}{q}$ kesrini $1.414$ sayısına en yakın yapan $p$ doğal sayısını alın ve $p^2$ ile $2q^2$ sayılarını karşılaştırın.

| $q$ | $p$ | $\frac{p}{q}$ | $p^2$ | $2q^2$ | $p^2 - 2q^2$ |
| --- | --- | --- | --- | --- | --- |
| 1 | 1 | 1 | 1 | 2 | $-1$ |
| 2 | 3 | 1.5 | 9 | 8 | $1$ |
| 5 | 7 | 1.4 | 49 | 50 | $-1$ |
| 7 | 10 | 1.4286 | 100 | 98 | $2$ |
| 12 | 17 | 1.4167 | 289 | 288 | $1$ |
| 29 | 41 | 1.4138 | 1681 | 1682 | $-1$ |

$\frac{3}{2}$, $\frac{7}{5}$, $\frac{17}{12}$ ve $\frac{41}{29}$ kesirleri $\sqrt{2}$ sayısına gittikçe yaklaşır. Ama her seferinde $p^2$ ile $2q^2$ arasındaki fark en az 1'dir. Son sütun hiçbir zaman 0 olmaz.

## Aramanın resmi

@fig:irr-lattice aramayı bir resim olarak gösteriyor. Her nokta, $q$ ve $p$ doğal sayılarıyla bir $(q, p)$ noktasıdır. Doğru orijinden geçer ve eğimi $\sqrt{2}$'dir, yani $(q, \sqrt{2}\,q)$ noktalarını içerir. $\frac{p}{q}$ kesri, ancak ve ancak $(q, p)$ noktası doğru üzerindeyse $\sqrt{2}$ sayısına eşittir.

::: figure fig:irr-lattice {fig=s12-irr-lattice width=0.7}
Noktalar, koordinatları doğal sayı olan noktalardır. $p = \sqrt{2}\,q$ doğrusu $(5, 7)$ ve $(12, 17)$ noktalarının yakınından geçer ama orijin dışında hiçbir noktadan geçmez.
:::

Doğru bazı noktaların yakınından geçer ama resimde hiçbirine değmez. Bir bilgisayar bir milyona kadar her $q$ değerini deneyebilir ve doğru üzerinde hiçbir nokta bulamaz. Ama bir milyon sayılık bir deneme, sonraki sayı hakkında hiçbir şey söylemez. Belki daha büyük bir $q$ işe yarar.

::: pitfall pit:irr-search (Uzun bir arama ispat değildir)
Paydası bir milyona kadar olan hiçbir kesir $\sqrt{2}$ sayısına eşit değildir. Bu, hiçbir kesrin $\sqrt{2}$ sayısına eşit olmadığını göstermez. Paydaların sayısı, bir aramanın deneyebileceğinden her zaman fazladır. Bir şeyin hiçbir zaman olmadığını göstermek için bütün doğal sayılar için aynı anda geçerli olan bir gerekçe gerekir.
:::

## Karekökün ondalık gösterimi

Bir hesap makinesi ilk rakamları verir: $\sqrt{2} = 1.41421356\ldots$ Rakamlar tekrar etmiyor gibi görünür. Ama bir kesrin devri uzun olabilir: $\frac{1}{97}$ kesri 96 rakamlık bir devirle tekrar eder ve hesap makinesi yalnızca ilk 8 ya da 10 rakamı gösterir. Bu yüzden hesap makinesindeki rakamlar da $\sqrt{2}$ sayısının bir kesir olup olmadığını söyleyemez.

::: example ex:irr-near (Yakın olmak eşit olmak değildir)
$\frac{17}{12}$ kesri için $17^2 = 289$ ve $2 \cdot 12^2 = 288$ olur. Yani $\left(\frac{17}{12}\right)^2 = \frac{289}{144} = 2 + \frac{1}{144}$, 2'den biraz fazladır. $\frac{41}{29}$ kesri için $\left(\frac{41}{29}\right)^2 = \frac{1681}{841} = 2 - \frac{1}{841}$, 2'den biraz azdır. İki karenin de 2'ye uzaklığı $0.01$'den azdır.
:::

::: check chk:irr-search
1. $q = 3$ için hangi $p$ doğal sayısı $\frac{p}{q}$ kesrini $\sqrt{2}$ sayısına en yakın yapar? $p^2 - 2q^2$ değerini hesaplayın.
2. $\left(\frac{7}{5}\right)^2$ değerini hesaplayın. 2'den fazla mı, az mı?
3. Bir öğrenci şöyle diyor: “Paydası 1000'e kadar olan bütün kesirleri denedim, bu yüzden $\sqrt{2}$ bir kesir değildir.” Burada yanlış olan nedir?
:::
