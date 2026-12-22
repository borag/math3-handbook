---
title: Alıştırmalar
source: content/D2-combinatorics/06-transfer-matrix/exercises.md
source_hash: "80e5812f"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:tfm-state-matrices {level=1}
1. İçinde 00 bulunmayan, 0 ve 1 harflerinden oluşan kelimelerin transfer matrisini yazın ve uzunluğu 3 olanları sayın.
2. $a$, $b$ ve $c$ harflerinden oluşan ve $a$'dan sonra hiçbir zaman $b$ gelmeyen kelimelerin transfer matrisini, durum son harf olacak şekilde yazın. Uzunluğu 3 olanları matrisle sayın, sonra $ab$ içeren kelimeleri çıkararak yeniden sayın.
:::

::: exercise exr:tfm-pay-twenty {level=1 compute=true}
1. 1, 2 ve 5 değerinde madenî paralarla 20'yi ödemenin yollarının sayısını, 5'lik paranın sayısı $j = 0, \dots, 4$ olan yolları sayarak @eq:tfm-coins ile bulun.
2. Sonucu, @sec:tfm-rational kısmındaki gibi, $(n + 4)^2/20$ sayısına en yakın tam sayıyla karşılaştırın.
:::

::: exercise exr:tfm-domino-two-six {level=1}
1. $2 \times 6$ şeridin kaç domino döşemesi vardır?
2. Bunların kaçında tam iki dik domino vardır?
3. Solunda iki yatay domino bulunan, geri kalanı dik dominolardan oluşan döşemenin durum yürüyüşünü yazın.
:::

::: exercise exr:tfm-no-three-ones {level=2 lean=true}
$b_n$, 0 ve 1 harflerinden oluşan, yan yana üç tane 1 içermeyen ve uzunluğu $n$ olan kelimelerin sayısı olsun.

1. Kelimenin sonundaki 1'lerin sayısı olan 0, 1 ve 2 durumlarını kullanarak bir transfer matrisi yazın.
2. $\sum_n b_n x^n = (1 + x + x^2)/(1 - x - x^2 - x^3)$ olduğunu gösterin ve $n \le 7$ için $b_n$ değerlerini hesaplayın.
:::

::: exercise exr:tfm-cyclic-words {level=2}
Uzunluğu $n$ olan bir devirli kelime, $a_n$ harfinin de $a_1$ harfine komşu sayıldığı bir $a_1 \cdots a_n$ kelimesidir.

1. 0 ve 1 harflerinden oluşan, yan yana iki tane 1 içermeyen ve uzunluğu $n$ olan devirli kelimelerin sayısının, @fig:tfm-state-graph içindeki matris için $\operatorname{tr}(A^n)$ olduğunu gösterin.
2. @thm:tfm-cycle-trace teoremini kullanarak bu sayının, $L_1 = 1$ ve $L_2 = 3$ olmak üzere, $L_n = \varphi^n + (-1/\varphi)^n$ Lucas sayısı olduğunu gösterin.
:::

::: exercise exr:tfm-multiples-of-three {level=2 lean=true}
0 ve 1 harflerinden oluşan bir kelimeyi, ilk harf en yüksek basamak olacak şekilde 2 tabanında bir sayı olarak okuyun.

1. Durumları 0, 1 ve 2 olan, yani o âna kadar okunan sayının 3'e bölümünden kalan olan ve 3'ün katlarını kabul eden bir sonlu otomat kurun.
2. Bu otomatın kabul ettiği, uzunluğu $n$ olan kelimelerin sayısının çift $n$ için $(2^n + 2)/3$, tek $n$ için $(2^n + 1)/3$ olduğunu gösterin.
:::

::: lean exr:tfm-multiples-of-three
:::

::: exercise exr:tfm-short-patterns {level=2}
1. 010 ve 011 için korelasyon polinomlarını bulun.
2. Bu iki örüntünün her biri için, ondan kaçınan ikili kelimelerin üreteç fonksiyonunu ve ilk sekiz katsayısını bulun.
3. Uzunluğu $n$ olan ve 011'den kaçınan kelimelerin sayısının $F_{n+3} - 1$ olduğunu gösterin.
:::

::: exercise exr:tfm-path-walks {level=2}
$A$, köşeleri 1, 2 ve 3 olan yol çizgesinin komşuluk matrisi olsun.

1. $\det(I - xA)$ değerini ve $(I - xA)^{-1}$ matrisinin $(1, 3)$ elemanını @prop:tfm-cramer-entries ile hesaplayın.
2. Buradan 1'den 3'e giden ve uzunluğu $n$ olan yürüyüşlerin sayısını çıkarın.
:::

::: exercise exr:tfm-kasteleyn-small {level=2 compute=true}
1. @eq:tfm-kasteleyn ifadesini $3 \times 4$ ve $4 \times 4$ tahtaları için hesaplayın.
2. `examples/D2/transfer` içindeki `Domino` fonksiyonunu aynı tahtalar ve $6 \times 6$ tahta için çalıştırın ve sonuçları @eq:tfm-kasteleyn ile karşılaştırın.
:::

::: exercise exr:tfm-converse {level=3}
$f$, periyodu $N$ ve derecesi $d$ olan bir yarı polinom olsun.

1. $\sum_n n^j y^n$ toplamının, paydası $(1 - y)^{j+1}$ olan iki polinomun oranı olduğunu gösterin.
2. $y = x^N$ yazın ve $\sum_n f(n) x^n = P(x)/(1 - x^N)^{d+1}$ ve $\deg P < N(d + 1)$ olduğunu çıkarın.
:::

::: exercise exr:tfm-domino-three-formula {level=3 compute=true}
1. @eq:tfm-domino-3n eşitliğini kullanarak $3 \times 2k$ şeridin döşeme sayısının şu olduğunu gösterin:
$$ t_{2k} = \frac{(3 + \sqrt 3)(2 + \sqrt 3)^k + (3 - \sqrt 3)(2 - \sqrt 3)^k}{6} . $$
2. Buradan $t_{2k}$ sayısının $(3 + \sqrt 3)(2 + \sqrt 3)^k / 6$ sayısına en yakın tam sayı olduğunu çıkarın ve bunu $k \le 5$ için kontrol edin.
:::

::: exercise exr:tfm-waiting-bounds {level=3}
1. @prop:tfm-waiting-time önermesindeki ortalama bekleme süresinin, uzunluğu $k$ olan bir ikili örüntü için $2^k$ ile $2^{k+1} - 2$ arasında olduğunu gösterin.
2. Bu iki sınırın her birine hangi örüntüler ulaşır?
3. Uzunluğu 3 olan sekiz örüntünün bekleme sürelerini listeleyin ve sınırlar arasındaki, ulaşılmayan çift sayıyı bulun.
:::

::: exercise exr:tfm-frobenius {level=3}
$a$ ve $b$, $\gcd(a, b) = 1$ olan pozitif tam sayılar olsun.

1. Her $n$ tam sayısının $0 \le i < b$ koşuluyla $n = ia + jb$ biçiminde tek bir yolla yazılabileceğini gösterin.
2. Buradan $n$ sayısının $a$ ve $b$ değerindeki madenî paralarla ancak ve ancak bu biçimde $j \ge 0$ ise ödenebileceğini çıkarın.
3. $ab - a - b$ sayısının ödenemeyeceğini ve ondan büyük her tam sayının ödenebileceğini gösterin.
:::

::: exercise exr:tfm-penney-replies {level=3 compute=true}
1. @cor:tfm-penney sonucunu kullanarak $\bar b a b$ yanıtının, uzunluğu 3 olan her $abc$ örüntüsüne karşı bahis oranını bulun.
2. Uzunluğu 3 olan hiçbir örüntünün diğerlerinin hepsini yenemediğini ve en iyi yanıtın bahis oranının her zaman en az $2 : 1$ olduğunu gösterin.
:::

::: exercise exr:tfm-overlaps {level=4 source=guibasodlyzko1981}
Guibas ve Odlyzko, aynı uzunlukta iki örüntüden kaçınan kelimelerin sayılarını karşılaştırdı.

1. Aynı korelasyon polinomuna sahip iki örüntüden, her uzunlukta aynı sayıda kelimenin kaçındığını gösterin.
2. $c_w$ korelasyon polinomunun $x = 1/2$ noktasındaki değerini bir ikili sayı olarak okuyun. $c_u(1/2) > c_v(1/2)$ ise büyük $n$ için uzunluğu $n$ olan kelimelerden $u$'dan kaçınanların $v$'den kaçınanlardan daha çok olduğunu gösterin.
:::

::: exercise exr:tfm-kasteleyn-entropy {level=4 source=kasteleyn1961}
$T_n$, $2n \times 2n$ tahtanın domino döşemelerinin sayısı olsun.

1. @eq:tfm-kasteleyn ifadesinden $\log T_n$ değerini bir çift toplam olarak yazın ve $(\log T_n)/(4n^2)$ ifadesinin $\frac{1}{\pi^2} \int_0^{\pi/2} \int_0^{\pi/2} \log(4 \cos^2 s + 4 \cos^2 t) \, ds \, dt$ değerine yaklaştığını gösterin.
2. İntegralin $G/\pi$ değerini, Catalan sabiti $G$ ile birlikte kullanarak $T_4^{1/64}$ sayısını $e^{G/\pi}$ ile karşılaştırın.
:::

::: exercise exr:tfm-cospectral {level=4 source=stanley2012}
1. Komşuluk matrislerinin karakteristik polinomu aynı olan iki çizgenin, her uzunlukta aynı sayıda kapalı yürüyüşe sahip olduğunu gösterin.
2. $K_{1,4}$ yıldızının ve fazladan bir yalıtılmış köşesi olan $C_4$ döngüsünün, izomorf olmadıkları hâlde aynı karakteristik polinoma sahip olduğunu gösterin.
3. Uzunluğu $n$ olan yürüyüşlerin toplam sayısı bunlarda aynı mıdır?
:::
