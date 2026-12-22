---
title: Diğer ünlü açılımlar
source: content/T1-elementary-number-theory/07-continued-fractions/06-cfr-famous.md
source_hash: "22ceb436"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Karesel irrasyonellerin açılımları tekrar eder. Diğer sayıların açılımlarında açık bir örüntü olabilir, bilinen bir örüntü olmayabilir ya da tipik bir sayının örüntüsü görülebilir.

## $e$ sayısı

Euler, $e$ sayısının açılımını, periyodik açılımları incelediği 1737 tarihli aynı makalede buldu [@euler1744]:
$$
e = [2; 1, 2, 1, 1, 4, 1, 1, 6, 1, 1, 8, \dots] ,
$$
burada kısmi bölümler $k = 1, 2, 3, \dots$ için $1, 2k, 1$ biçimindedir. Bunu ispatsız veriyoruz. Açılım sonsuzdur, bu yüzden $e$ irrasyoneldir. Açılım periyodik değildir, bu yüzden @prop:cfr-euler-periodic ve @thm:cfr-lagrange-periodic gereğince $e$ bir karesel irrasyonel de değildir. Yakınsayanları olan $2, 3, \frac83, \frac{11}{4}, \frac{19}{7}, \frac{87}{32}, \dots$ kesirleri $e = 2.71828\dots$ sayısına hızla yaklaşır.

## $\pi$ sayısı

$\pi = [3; 7, 15, 1, 292, 1, 1, 1, 2, 1, 3, 1, 14, 2, 1, \dots]$ açılımında bilinen bir örüntü yoktur. Go testleri bu terimleri $\pi$'nin 50 basamaklı bir değerinden hesaplar. 50 basamağı doğru olan bir değer ilk birkaç düzine kısmi bölümü belirler, çünkü $p_n/q_n$ yaklaşımının hatası $1/q_n^2$ gibi azalır.

$\pi$'nin irrasyonel olduğunun ilk ispatı da sürekli kesirleri kullandı, ama basit olanları değil. Lambert, Berlin Akademisi'ne sunduğu 1768 tarihli bir makalede $\tan x$ fonksiyonunu bir sürekli kesir olarak açtı. Bundan, sıfırdan farklı her rasyonel $x$ için $\tan x$ sayısının irrasyonel olduğunu ispatladı [@oconnor2004l]. $\tan(\pi/4) = 1$ rasyonel olduğundan $\pi/4$ irrasyoneldir, $\pi$ da öyledir. Niven 1947'de bir sayfalık kısa bir ispat verdi (@exr:cfr-niven).

## Tipik bir sayı

Tipik bir sayının kısmi bölümleri nasıl görünür? @fig:cfr-gauss-kuzmin, rastgele seçilen 10 000 sayı için, her birinden 20 kısmi bölüm alarak bunları sayar. Kısmi bölümlerin yaklaşık $\%41$'i 1, yaklaşık $\%17$'si 2'dir ve büyük değerler nadirdir.

::: figure fig:cfr-gauss-kuzmin {fig=t1-cfr-gauss-kuzmin width=0.95}
10 000 rastgele sayının ilk 20 kısmi bölümü içinde $k$'ye eşit olanların payı (çubuklar) ve $k = 1, \dots, 10$ için Gauss-Kuzmin yasası $\log_2\bigl(1 + \frac{1}{k(k + 2)}\bigr)$ (noktalar).
:::

Çubuklar, Gauss'un 1800'de bulduğu bir yasayı izler. Gauss bunu 1812'de Laplace'a yazdığı bir mektupta belirtti [@knuth1997], Kuzmin ise 1928'de ispatladı [@kuzmin1932].

::: proposition prop:cfr-gauss-kuzmin (Gauss-Kuzmin yasası)
$(0, 1)$ aralığından düzgün olarak seçilen rastgele bir $x$ için $a_n = k$ olma olasılığı, $n \to \infty$ iken $\log_2\bigl(1 + \frac{1}{k(k + 2)}\bigr)$ değerine yakınsar.
:::

Değerler $k = 1$ için $0.415$, $k = 2$ için $0.170$ ve $k = 3$ için $0.093$'tür. Toplamları 1'dir, çünkü $k \leq K$ üzerindeki toplam sadeleşerek $\log_2 \frac{2(K + 1)}{K + 2}$ olur. Yasa hemen hemen her $x$ için geçerlidir, ama kısmi bölümleri sınırlı olan karesel irrasyoneller için geçerli değildir, $e$ için de değildir. $\pi$ için bunu kimse bilmiyor.

::: check chk:cfr-famous
1. $e$ sayısının yakınsayanlarını açılımdan başlayarak $\frac{87}{32}$'ye kadar hesaplayın.
2. $e$ sayısının açılımı, $e$'nin en az biri 0'dan farklı olan $A, B, C$ tam sayıları için $A x^2 + B x + C$ polinomunun bir kökü olmadığını neden gösterir?
3. $k = 1, 2, 3$ için Gauss-Kuzmin değerlerinin toplamının $\log_2 \frac{8}{5}$ olduğunu kontrol edin.
:::
