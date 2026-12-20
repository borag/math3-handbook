---
title: Gerçek sayı dizileri
source: content/N1-calculus/02-sequences/01-seq-sequences.md
source_hash: "4767ba0c"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir gerçek sayı dizisi, pozitif tam sayılardan $\mathbb{R}$'ye giden bir fonksiyondur (F1, Bölüm 5). Dizinin $n$'deki değerini $a_n$ ile gösteririz, $a_n$'ye $n$'inci terim, $n$'ye de onun indisi deriz ve dizinin tamamını $(a_n)$ ya da $(a_n)_{n \ge 1}$ diye yazarız. Bazen indis, $(r^n)_{n \ge 0}$ dizisindeki gibi 0'dan başlar. Bu bölümde hiçbir şey indisin nereden başladığına bağlı değildir.

## Bir diziyi vermenin üç yolu

Bir dizi, $n$'inci terimi için bir formülle, her terimi kendinden öncekilerden üreten bir kuralla ya da bir betimlemeyle verilebilir.

::: example ex:seq-first-terms (İlk terimler)
1. $a_n = (n + 1)/n$ formülü $2, \tfrac32, \tfrac43, \tfrac54, \dots$ dizisini verir.
2. $b_n = (-1)^n$ formülü $-1, 1, -1, 1, \dots$ dizisini verir. Dizinin sonsuz çok terimi vardır ama yalnızca iki değeri vardır.
3. $c_1 = 1$, $c_{n+1} = \tfrac12 (c_n + 2/c_n)$ kuralı $1, \tfrac32, \tfrac{17}{12}, \tfrac{577}{408}, \dots$ dizisini verir. Bunlar, Bölüm 3'te incelenen, $\sqrt{2}$ için Heron yaklaşımlarıdır: $\tfrac{577}{408} = 1.4142156\dots$ değeri şimdiden beş ondalık basamağa kadar doğrudur.
4. “$d_n$, $\sqrt{2}$'nin $n$'inci ondalık basamaktan sonra kesilmiş hâlidir” betimlemesi $1.4, 1.41, 1.414, 1.4142, \dots$ dizisini verir. Her terimi biliriz ama $n$ cinsinden bir formül yoktur.
:::

Üçüncü türden bir kural bir özyinelemedir ve F1, Bölüm 7 böyle bir kuralın tek bir dizi tanımladığını gösterir. Bir özyinelemeyi ifade etmek kolay, çözmek zor olabilir: @exr:seq-golden-ratio ve bölümün son alıştırması bu türdendir.

## İki resim

@fig:seq-sequence-plot, $a_n = 1 + (-1)^{n+1}/n$ dizisini iki biçimde çiziyor. Sayı doğrusunda terimlerin nerede olduğunu ve 1'in çevresinde yığıldıklarını görürsünüz. $(n, a_n)$ noktalarının grafiğinde ise terimlerin hangi sırayla geldiğini de görürsünüz. Bu bölümdeki şekillerin çoğu ikinci türden grafiklerdir.

::: pitfall pit:seq-not-a-set
Dizi, değerlerinin kümesi değildir. $(-1)^n$ dizisinin değer kümesi $\{-1, 1\}$'dir, $-1, 1, 1, 1, \dots$ dizisinin de öyle. Bunlar farklı dizilerdir ve yalnızca ikincisi bir değere oturur. Bir dizi terimlerinin sırasını korur ve terimleri yineleyebilir.
:::

## Kuyruklar

Bir dizinin bir değere oturup oturmadığı yalnızca sonraki terimlerine bağlıdır. Bir $N$ indisi için $(a_n)$ dizisinin $N$'den başlayan **kuyruk**u (tail), $a_N, a_{N+1}, a_{N+2}, \dots$ dizisidir. İki dizi bir indisten itibaren aynıysa, oradan başlayan kuyrukları da aynıdır. Bir sonraki kısım limitleri yalnızca kuyruklara bağlı olacak biçimde tanımlar. O zaman bir dizinin sonlu sayıda terimini, limitini değiştirmeden değiştirebilir, diziye terim ekleyebilir ya da diziden terim silebilirsiniz (@rem:seq-tails).

::: check chk:seq-sequences
1. $a_n = (-1)^n n/(n + 1)$ dizisinin ilk beş terimini yazın.
2. $c_1 = 2$ ve $c_{n+1} = c_n^2 - 2 c_n + 2$ olsun. $c_2$, $c_3$ ve $c_{10}$ değerlerini bulun.
3. Değer kümesi $\{0, 1\}$ olan iki farklı dizi verin.
:::
