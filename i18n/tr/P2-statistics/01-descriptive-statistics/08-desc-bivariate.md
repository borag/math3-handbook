---
title: İki değişken
source: content/P2-statistics/01-descriptive-statistics/08-desc-bivariate.md
source_hash: "c4dc7803"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir çalışmanın her birimi çoğu zaman iki sayı verir: bir kişinin boyu ve kilosu ya da bir hastanın iki ilaçtan her biriyle uyku süresi. Veriler $(x_1, y_1), \ldots, (x_n, y_n)$ çiftleridir ve model, tek bir ortak dağılımdan alınmış $(X_i, Y_i)$ rastgele çiftlerinden oluşan bir b.a.d. örneklemdir. Bir çiftin iki sayısı birbirine bağlı olabilir; farklı çiftler bağımsızdır. İlk resim serpilme grafiğidir: her çift için bir nokta.

## Örneklem kovaryansı ve korelasyonu

Tek değişkenin özetleri her koordinata aktarılır. Yeni bir özet, iki koordinatın birlikte nasıl değiştiğini ölçer.

Örneklem kovaryansı ve örneklem korelasyonu şunlardır:
$$ s_{xy} = \frac{1}{n - 1} \sum_{i=1}^n (x_i - \bar{x})(y_i - \bar{y}) , \qquad r = \frac{s_{xy}}{s_x s_y} , $$
burada $s_x$ ve $s_y$ iki koordinatın örneklem standart sapmalarıdır. $r$ sayısı S22'deki korelasyon katsayısıdır. Oranda $\frac{1}{n-1}$ çarpanları sadeleştiği için $r$, her veri noktasına $\frac1n$ kütle koyan ampirik ortak dağılım için P1'deki [[correlation|korelasyondur]] da. Bu yüzden P1'in kuralları onun için de geçerlidir: $-1 \le r \le 1$ ve ancak ve ancak bütün noktalar yatay ya da düşey olmayan tek bir doğru üzerindeyse $r = \pm 1$ olur (@prop:correlation-bounds).

Örneklem varyansıyla ilgili olgular da aktarılır. @prop:desc-variance-identity önermesinin ispatı, kareler yerine çarpımlarla şunu verir:
$$ \sum_{i=1}^n (x_i - \bar{x})(y_i - \bar{y}) = \sum_{i=1}^n x_i y_i - n \bar{x} \bar{y} , \qquad \mathbb{E}[S_{XY}] = \operatorname{Cov}(X, Y) , $$
burada $S_{XY}$, $s_{xy}$'nin rastgele hâlidir. $X$ ve $Y$'nin varyansları sonluysa güçlü yasanın $X_i$, $Y_i$, $X_i^2$, $Y_i^2$ ve $X_i Y_i$'ye uygulanması, $r$'nin hemen hemen kesin olarak ortak dağılımın $\rho$ korelasyonuna yakınsadığını gösterir.

::: example ex:desc-sleep-pairs (Uyku verilerinin iki sütunu)
Student'in tablosu her hasta için birinci ilaçla ek uykuyu,
$$ 0.7, \; -1.6, \; -0.2, \; -1.2, \; -0.1, \; 3.4, \; 3.7, \; 0.8, \; 0.0, \; 2.0 , $$
ve ikinci ilaçla ek uykuyu verir:
$$ 1.9, \; 0.8, \; 1.1, \; 0.1, \; -0.1, \; 4.4, \; 5.5, \; 1.6, \; 4.6, \; 3.4 . $$
Ortalamalar 0.75 ve 2.33, örneklem varyansları 3.201 ve 4.009'dur. Örneklem kovaryansı 2.848'dir, dolayısıyla $r = \frac{2.848}{1.789 \cdot 2.002} = 0.795$ olur. Bir ilaçla daha çok uyuyan hasta, öbür ilaçla da daha çok uyuma eğilimindedir.

Kısım 1'deki farkların örneklem varyansı, bir farkın varyansı kuralı gereğince $3.201 + 4.009 - 2 \cdot 2.848 = 1.513$'tür. Pozitif kovaryans olmasaydı bu 7.21 olurdu. Çalışmanın her hastaya iki ilacı da vermesinin nedeni budur: hasta içindeki karşılaştırma, hastalar arasındaki büyük farkları ortadan kaldırır.
:::

## Örneklem kovaryans matrisi

$d$ değişkenle veriler, A1'deki $n$ satırlı ve $d$ sütunlu [[data-matrix|veri matrisi]] $X$'i oluşturur. $X_c$, her sütunun ortalaması çıkarılmış [[centred-data|merkezlenmiş veri]] olsun. Şu [[sample-covariance|örneklem kovaryans matrisinin]]
$$ S = \frac{1}{n - 1} X_c^\top X_c $$
köşegeninde $j$-inci sütunun örneklem varyansı $s_{jj}$, köşegen dışında ise örneklem kovaryansları bulunur. $S$ simetrik ve pozitif yarı tanımlıdır, çünkü $v^\top S v = \frac{1}{n-1} \lVert X_c v \rVert^2 \ge 0$. $v^\top S v$ sayısı, $\sum_j v_j x_{ij}$ birleşik değişkeninin örneklem varyansıdır. A1, en büyük varyansın yönlerini $S$'nin özvektörleri, yani temel bileşenler olarak buldu. Bölüm 12, normal doğrusal model için $S$'yi kullanıyor.

## Korelasyon her şeyi söylemez

Korelasyon tek bir sayıdır ve farklı biçimli bulutlar aynı sayıyı verebilir. Frank Anscombe, ortalamaları, varyansları ve korelasyonu (0.816) aynı olan, 11'er çiftlik dört küme oluşturdu [@anscombe1973]. Özetler bu kümeleri birbirinden ayıramaz, serpilme grafikleri ayırır.

::: pitfall pit:desc-zero-correlation (Sıfır korelasyon, güçlü bağımlılık)
$x$, $-2, -1, 0, 1, 2$ değerlerini alsın ve $y = x^2$ olsun. O zaman $\bar{x} = 0$ ve $\sum x_i y_i = \sum x_i^3 = 0$, dolayısıyla $r = 0$ olur. Ama $y$, $x$'in bir fonksiyonudur. Korelasyon noktaların bir doğruya ne kadar yakın olduğunu ölçer ve parabol bir doğru değildir. $r$'ye güvenmeden önce serpilme grafiğine bakın.
:::

::: check chk:desc-bivariate
1. $(1, 2)$, $(2, 1)$, $(3, 4)$, $(4, 3)$ çiftleri için $s_{xy}$ ve $r$ değerlerini bulun.
2. $b < 0$ olmak üzere her $y_i$ yerine $a + b y_i$ konursa $s_{xy}$'ye ve $r$'ye ne olur?
3. $\frac{1}{n-1} \sum_i \bigl( (x_i - \bar{x}) - (y_i - \bar{y}) \bigr)^2 = s_x^2 + s_y^2 - 2 s_{xy}$ olduğunu gösterin.
:::
