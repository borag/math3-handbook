---
title: On iki katlı yol
source: content/D1-discrete-mathematics/02-permutations-combinations/06-twelvefold-way.md
source_hash: "00c0cf88"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bu bölümdeki sayımların çoğu $k$ topu $n$ kutuya koyar. $n$ harfli alfabede uzunluğu $k$ olan bir kelime, $i$ numaralı topu $w_i$ numaralı kutuya koyar. $[n]$ kümesinin $k$ elemanlı bir alt kümesi, $k$ özdeş topu $n$ kutuya koyar ve her kutuya en çok bir top düşer. Bir donut kutusu 6 özdeş topu (donutları) 4 kutuya (çeşitlere) koyar. Bu kısım, bu sayımları tek bir tabloda toplar. Tablo, G.-C. Rota'ya dayanan on iki katlı yol adıyla bilinir [@stanley2012, Kısım 1.9].

## Üç soru

$K$, $k$ toptan oluşan bir küme ve $N$, $n$ kutudan oluşan bir küme olsun. Bir yerleştirme, $x$ topunu $f(x)$ kutusuna koyan bir $f \colon K \to N$ fonksiyonudur. Problemi üç soru belirler.

1. Toplar birbirinden farklı mı, özdeş mi?
2. Kutular birbirinden farklı mı, özdeş mi?
3. Her yerleştirmeye izin var mı, yoksa her kutuda en çok bir top mu olmalı ($f$ bire bir), ya da her kutuda en az bir top mu olmalı ($f$ örten)?

Özdeş toplar, bir yerleştirmenin diğerinden topların bir permütasyonuyla elde edildiği durumda iki yerleştirmenin aynı sayıldığı anlamına gelir. O zaman yalnızca her kutudaki top sayısı önemlidir. Özdeş kutular, bir yerleştirmenin diğerinden kutuların bir permütasyonuyla elde edildiği durumda iki yerleştirmenin aynı sayıldığı anlamına gelir. O zaman yalnızca topların nasıl gruplandığı önemlidir. Sorular $2 \cdot 2 \cdot 3 = 12$ problem verir.

## Tablo

@fig:twelvefold-way on iki sayımı veriyor. Tabloda $S(k, j)$, $k$ elemanlı bir kümeyi boş olmayan $j$ bloğa ayırmanın yollarının sayısıdır, yani bir ikinci tür Stirling sayısıdır. $p_j(k)$ sayısı, $k$'yi sıra gözetmeden tam $j$ pozitif tam sayının toplamı olarak yazmanın yollarını sayar, yani $k$'nin $j$ parçalı bölüntülerini. $[k \le n]$ köşeli parantezi $k \le n$ iken 1, aksi hâlde 0'dır.

::: figure fig:twelvefold-way {fig=d1-twelvefold-way width=1.0}
On iki katlı yol: $k$ topu $n$ kutuya koymanın yollarının sayısı. Satırlar, topların ve kutuların farklı (D) mı özdeş (I) mi olduğunu söyler. Sütunlar, her yerleştirmeye izin verilip verilmediğini, her kutuda en çok bir top mu yoksa en az bir top mu olması gerektiğini söyler. Gölgeli hücreler Bölüm 1 ve 2'de ispatlanır. Diğer her hücre, onu ispatlayan bölümü belirtir.
:::

Yedi hücre bu bölümden ve Bölüm 1'den gelir. İlk iki satırda, birinci satırın örten fonksiyonları dışındaki bütün hücreler ispatlanmıştır:

- farklı toplar, farklı kutular, her yerleştirme: $K$'den $N$'ye fonksiyonlar, @thm:count-functions gereğince $n^k$;
- farklı toplar, farklı kutular, her kutuda en çok bir: bire bir fonksiyonlar, @thm:count-injections gereğince $n^{\underline{k}}$;
- özdeş toplar, farklı kutular, her yerleştirme: $N$ üzerindeki $k$-çoklu kümeler, @thm:stars-and-bars gereğince;
- özdeş toplar, farklı kutular, her kutuda en çok bir: $N$'nin $k$ elemanlı alt kümeleri, @thm:count-combinations gereğince;
- özdeş toplar, farklı kutular, her kutuda en az bir: $x_1 + \cdots + x_n = k$ denkleminin pozitif çözümleri, @cor:sel-positive gereğince.

İki $[k \le n]$ hücresi, yedinin geri kalan ikisidir. Kutular özdeşse ve her kutuda en çok bir top varsa bütün yerleştirmeler birbirine benzer: her birinde bir top olan $k$ kutu ve geri kalan boş kutular. Bu yüzden $k \le n$ ise bir yerleştirme vardır, değilse hiç yoktur.

Diğer hücreler sonraki bölümlerin araçlarını gerektirir. $K$'den $N$'ye bir örten fonksiyon, $K$'yi her $y$ kutusu için bir tane olmak üzere boş olmayan $n$ bloğa, yani $f^{-1}(y)$ kümelerine ayırır. Kutuların adlarını unutmak, $K$'nin $n$ bloğa bir bölüntüsünü verir ve böyle her bölüntü, blokları adlandırmanın her yolu için bir tane olmak üzere $n!$ örten fonksiyondan gelir. Bölme kuralına göre örten fonksiyonların sayısı $n! \, S(k, n)$'dir. Bölüm 5, örten fonksiyonları içerme ve dışlama ilkesiyle sayar ve böylece $S(k, n)$ için bir formül bulur. Bölüm 8, $S(k, n)$ ve $p_n(k)$ sayılarını inceler, Bölüm 7 ise $p_n(k)$ sayısını üreteç fonksiyonlarla bulur. Son iki satırın “her yerleştirme” sütunundaki hücreler, toplama ilkesine göre boş olmayan $1, 2, \dots, n$ kutuya ait hücrelerin toplamıdır.

::: example ex:sel-small-table (Üç top, iki kutu)
$k = 3$ ve $n = 2$ alın. Farklı toplar farklı kutulara: $2^3 = 8$ yerleştirme vardır ve bunların $8 - 2 = 6$ tanesinde hiçbir kutu boş kalmaz. Özdeş toplar: $\binom{4}{3} = 4$ yerleştirme vardır (3 ve 0, 2 ve 1, 1 ve 2, 0 ve 3) ve bunların $\binom{2}{1} = 2$ tanesi örtendir. Farklı toplar özdeş kutulara, her birinde en az bir: bir kutuda bir top, diğerinde iki top vardır, yani $S(3, 2) = 3$ ve gerçekten $2! \cdot 3 = 6$. Özdeş toplar ve kutular, her birinde en az bir: yalnızca $3 = 2 + 1$ vardır, yani $p_2(3) = 1$.
:::

::: pitfall pit:sel-which-cell (Önce hücreyi bulun)
Sözle verilen bir problem nadiren “top” ve “kutu” der. Hangisinin hangi rolü oynadığına karar verin, üç soruyu cevaplayın ve ancak sonra hesaplayın. “5 özdeş şekeri 3 çocuğa verin” sorusunda toplar özdeş, kutular farklıdır. “6 kişiyi adsız 2 takıma ayırın” sorusunda toplar farklı, kutular özdeştir ve her kutuda en az bir top vardır.
:::

::: check chk:sel-twelvefold
1. 4 farklı mektubu 3 farklı posta kutusuna, hiçbir kutu boş kalmayacak biçimde koymanın yollarını hangi hücre sayar?
2. 8 özdeş madenî parayı 3 kişi arasında paylaşmanın yollarını hangi hücre sayar? Hesaplayın.
3. Tabloyu kullanarak 4 özdeş topu 4 özdeş kutuya, her kutuda en çok bir top olacak biçimde koymanın yollarını sayın.
:::
