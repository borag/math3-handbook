---
title: "Neyi dışarıda bırakacağımızı seçmek"
source: content/S21-counting-and-probability/03-choosing-subsets/03-cmb-symmetry.md
source_hash: "c1ddff82"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir sınıfta 30 öğrenci var ve bunlardan 28'i geziye gidiyor. Öğretmen bu 28 öğrenciyi kaç farklı yolla seçebilir? Formül $\binom{30}{28} = \frac{30!}{28! \, 2!}$ sonucunu verir. Ama cevabı görmenin daha kısa bir yolu var. Gidecek 28 öğrenciyi seçmek, kalacak 2 öğrenciyi seçmekle aynıdır. Bu yüzden cevap $\binom{30}{2} = \frac{30 \cdot 29}{2} = 435$ olur.

::: theorem thm:cmb-symmetry (Simetri)
$0 \le k \le n$ olsun. O zaman şu eşitlik geçerlidir:
$$ \binom{n}{k} = \binom{n}{n - k}. $$
:::

::: proof
Önce sayma yoluyla bir ispat. $S$, $n$ nesneden oluşan bir küme olsun. $k$ elemanlı her $A$ alt kümesini, $A$'da olmayan nesnelerden oluşan alt kümeyle eşleştirin. Bu ikinci alt kümenin $n - k$ elemanı vardır. Farklı $A$ alt kümeleri farklı nesneleri dışarıda bırakır, bu yüzden farklı alt kümelerin eşleri de farklıdır. $n - k$ elemanlı her $B$ alt kümesi, $B$'de olmayan nesnelerden oluşan alt kümenin eşidir. Böylece eşleme birebirdir ve iki tür alt kümenin sayısı aynıdır.

Şimdi cebirle bir ispat. @thm:cmb-formula gereğince şu eşitlik geçerlidir:
$$ \binom{n}{n - k} = \frac{n!}{(n - k)! \, \bigl(n - (n - k)\bigr)!} = \frac{n!}{(n - k)! \, k!} = \binom{n}{k}. $$
:::

@fig:cmb-symmetry, $n = 5$ ve $k = 2$ için eşlemeyi gösteriyor. 5 noktalık her sütun, 2 elemanlı bir alt kümeyi renkli olarak gösterir. Sütundaki öbür 3 nokta, eşleşen 3 elemanlı alt kümedir.

::: figure fig:cmb-symmetry {fig=s21-cmb-symmetry width=1}
$\{1, 2, 3, 4, 5\}$ kümesinin 2 elemanlı 10 alt kümesi; seçilen 2 nokta renklidir. Her sütundaki içi boş noktalar 3 elemanlı bir alt küme oluşturur. Demek ki $\binom{5}{2} = \binom{5}{3} = 10$.
:::

::: example ex:cmb-short (Küçük sayıyı kullanın)
$\binom{100}{98} = \binom{100}{2} = \frac{100 \cdot 99}{2} = 4950$. Ayrıca $\binom{20}{17} = \binom{20}{3} = \frac{20 \cdot 19 \cdot 18}{6} = 1140$.
:::

## Bütün alt kümeler

@thm:mpr-subsets gereğince $n$ elemanlı bir kümenin $2^n$ alt kümesi vardır. Bunların her birinin, 0'dan $n$'ye kadar bir $k$ sayısı kadar elemanı vardır. Alt kümeleri eleman sayısına göre ayırırsak, toplama yoluyla sayma ilkesi yeni bir özdeşlik verir.

::: corollary cor:cmb-sum (Binom katsayılarının toplamı)
Her $n \ge 0$ doğal sayısı için şu eşitlik geçerlidir:
$$ \binom{n}{0} + \binom{n}{1} + \binom{n}{2} + \dots + \binom{n}{n} = 2^n. $$
:::

::: proof
$n$ elemanlı bir kümenin alt kümelerini eleman sayılarına göre gruplara ayırın. $k$ elemanlı alt kümelerin grubunun $\binom{n}{k}$ üyesi vardır ve her alt küme tek bir gruptadır. @thm:mpr-addition gereğince toplam, soldaki toplamdır. @thm:mpr-subsets gereğince toplam $2^n$'dir.
:::

$n = 4$ için bu eşitlik $1 + 4 + 6 + 4 + 1 = 16$ olur. Bölüm 5 aynı özdeşliği binom teoreminden yola çıkarak cebirle ispatlar (@prop:bnt-row-sum).

::: pitfall pit:cmb-not-fraction ($\binom{n}{k}$ bir kesir değildir)
$\binom{6}{2}$ sembolünde 6 ile 2 arasında bir çizgi yoktur. Bu $\frac{6}{2} = 3$ değildir. 6 elemanlı bir kümenin 2 elemanlı alt kümelerinin sayısıdır ve $\binom{6}{2} = 15$'tir. Ayrıca $\binom{n}{k}$, $\binom{k}{n}$ değildir: büyük sayı üstte yazılır.
:::

::: check chk:cmb-symmetry
1. $\binom{50}{48}$ ve $\binom{15}{12}$ değerlerini hesaplayın.
2. Bir pizzacıda 10 malzeme var ve bir pizzada bunların 7'si bulunuyor. Malzemeleri kaç farklı yolla seçebilirsiniz? Dışarıda bıraktığınız malzemelerle açıklayın.
3. @cor:cmb-sum sonucunu $n = 5$ için kontrol edin.
4. $\{1, 2, \dots, 7\}$ kümesinin kaç alt kümesinde tek sayıda eleman vardır? Simetriyi kullanın ve $k$ elemanlı alt kümelerle $7 - k$ elemanlı alt kümeleri karşılaştırın.
:::
