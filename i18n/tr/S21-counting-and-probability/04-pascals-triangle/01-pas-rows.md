---
title: "Üçgenin satırları"
source: content/S21-counting-and-probability/04-pascals-triangle/01-pas-rows.md
source_hash: "f7786f7a"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Binom katsayılarını bir tabloya yazıyoruz. Satırları 0'dan başlayarak numaralandırırız ve her satırda yerleri de 0'dan başlayarak numaralandırırız.

::: definition def:pas-triangle (Pascal üçgeni)
**Pascal üçgeni**, $n$. satırında şu $n + 1$ sayının bulunduğu binom katsayıları tablosudur:
$$ \binom{n}{0}, \ \binom{n}{1}, \ \binom{n}{2}, \ \dots, \ \binom{n}{n}. $$
$n$. satırın $k$. yerindeki sayı $\binom{n}{k}$ olur. Her satırı kendinden önceki satırın altına yazarız ve bütün satırların ortası tek bir düşey doğru üzerinde olur.
:::

Buna göre 0. satır $\binom{0}{0} = 1$'dir, 1. satır $1, 1$'dir ve 4. satır $\binom{4}{0}, \dots, \binom{4}{4} = 1, 4, 6, 4, 1$'dir. @fig:pas-opening 0'dan 7'ye kadar olan satırları gösteriyor. O resimde satırları toplamlarla oluşturduk. @sec:pas-rule kısmında toplamların binom katsayılarını verdiği ispatlanır.

## Satırlar neyi gösterir

Bölüm 3'teki sonuçlar satırlarda örüntülere dönüşür.

1. Her satır 1 ile başlar ve 1 ile biter, çünkü $\binom{n}{0} = \binom{n}{n} = 1$. Hiçbir şey seçmenin tek bir yolu vardır ve bütün nesneleri seçmenin de tek bir yolu vardır.
2. Her satır soldan sağa ve sağdan sola aynıdır, çünkü $\binom{n}{k} = \binom{n}{n - k}$ (@thm:cmb-symmetry). Tepeden geçen düşey doğru, üçgenin bir simetri doğrusudur.
3. $n$. satırın 1. yerindeki sayı $\binom{n}{1} = n$'dir, yani satırın numarasıdır.
4. 2\. yerdeki sayılar $\binom{2}{2}, \binom{3}{2}, \binom{4}{2}, \dots = 1, 3, 6, 10, 15, \dots$ sayılarıdır. Bunlar [[triangle-number|üçgensel sayılardır]], çünkü $\binom{n}{2} = \frac{n (n - 1)}{2}$.
5. $n$. satırın toplamı $2^n$'dir (@cor:cmb-sum).

::: example ex:pas-row-sums (Satır toplamları)
0'dan 6'ya kadar olan satırların toplamları şunlardır:
$$ 1, \quad 1 + 1 = 2, \quad 1 + 2 + 1 = 4, \quad 8, \quad 16, \quad 32, \quad 1 + 6 + 15 + 20 + 15 + 6 + 1 = 64. $$
Her toplam, kendinden öncekinin iki katıdır. @sec:pas-rule bunu açıklar: bir satırın her sayısı, sonraki satırın iki sayısına girer.
:::

::: example ex:pas-middle (Bir satırın ortası)
Üçgenin 8. satırı $1, 8, 28, 56, 70, 56, 28, 8, 1$ sayılarından oluşur. Bu satırda 9 sayı vardır, bu yüzden ortada tek bir sayı bulunur: $\binom{8}{4} = 70$. 7. satırda 8 sayı vardır ve ortada eşit iki sayı bulunur: $\binom{7}{3} = \binom{7}{4} = 35$. Her satırda sayılar ortaya kadar artar, sonra azalır (@exr:pas-increase).
:::

::: pitfall pit:pas-count-from-zero (Satırlar 0. satırdan başlar)
En üstteki satır 0. satırdır ve bir satırın ilk yeri 0. yerdir. Bu yüzden yukarıdan altıncı satır 5. satırdır ve 6. satırın üçüncü sayısı $\binom{6}{3} = 20$ değil, $\binom{6}{2} = 15$'tir. $n$. satırda $n + 1$ sayı vardır.
:::

::: check chk:pas-rows
1. 6\. satırı @thm:cmb-formula teoremindeki formülle yazın.
2. Hangi satırın ikinci sayısı 12'dir? O satırın ilk üç sayısını yazın.
3. 9\. satırın toplamı kaçtır?
4. 7\. satırın hangi yerlerinde 21 sayısı vardır?
:::
