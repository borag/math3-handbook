---
title: Tamamlanmış on iki katlı yol
source: content/D1-discrete-mathematics/08-partitions-stirling/05-counting-table.md
source_hash: "81bc33ac"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bölüm 2, $k$ topu $n$ kutuya koymanın yollarını üç soruyla sınıfladı (@fig:twelvefold-way). Toplar birbirinden farklı mı? Kutular birbirinden farklı mı? Bir kutu istediği kadar top alabilir mi, en çok bir top mu alabilir, yoksa en az bir top mu almalıdır? Bölüm 2, on iki sayımdan sekizini ispatladı. Bölüm 5 örten fonksiyonları buldu ve dört hücre bu bölümü bekledi: kutuların özdeş olduğu, “tüm” ve “en az bir” sütunlarındaki hücreler. @fig:ptn-counting-table içindeki resim tablonun tamamını verir.

::: figure fig:ptn-counting-table {fig=d1-counting-table width=1.0}
Tamamlanmış on iki katlı yol: $k$ topu $n$ kutuya koymanın yollarının sayısı. D farklı (different), I özdeş (identical) demektir; önce toplar için, sonra kutular için. Her hücre onu ispatlayan bölümü gösterir ve bu bölümün dört hücresi boyalıdır. Burada $p_{\le n}(k)$, $k$'nin parçaları en çok $n$ olan bölüntülerinin sayısıdır. Bu sayı, $k$'nin en çok $n$ parçalı bölüntülerinin sayısına da eşittir.
:::

## Dört yeni hücre

Bölüm 2'deki gibi, bir yerleştirme, topların $K$ kümesinden kutuların $N$ kümesine giden bir $f$ fonksiyonudur. Özdeş kutular, kutuların bir permütasyonu bir yerleştirmeyi ötekine çeviriyorsa iki yerleştirmenin aynı olduğu anlamına gelir. O zaman yalnızca boş olmayan $f^{-1}(y)$ lifleri kümesi önemlidir ve bu küme, $K$'nin bir bölüntüsüdür.

::: proposition prop:ptn-identical-boxes (Özdeş kutular)
$k, n \ge 0$ olsun. $k$ topu $n$ özdeş kutuya koyun.

1. Toplar farklıysa ve hiçbir kutu boş kalmıyorsa $S(k, n)$ yerleştirme vardır.
2. Toplar farklıysa ve her yerleştirmeye izin veriliyorsa $\sum_{j=0}^{n} S(k, j)$ yerleştirme vardır.
3. Toplar özdeşse ve hiçbir kutu boş kalmıyorsa $p_n(k)$ yerleştirme vardır.
4. Toplar özdeşse ve her yerleştirmeye izin veriliyorsa $\sum_{j=0}^{n} p_j(k)$ yerleştirme vardır. Bu sayı, $k$'nin parçaları en çok $n$ olan bölüntülerinin sayısı $p_{\le n}(k)$'dir.
:::

::: proof
1. Bir yerleştirmenin boş olmayan lifleri, $K$'nin $n$ bloklu bir bölüntüsünü oluşturur. $K$'nin $n$ bloklu her bölüntüsü bir yerleştirmeden gelir ve blokları aynı olan iki yerleştirme yalnızca kutuların adlarıyla ayrılır. Yani yerleştirmeler, $K$'nin $n$ bloklu bölüntüleridir ve bunların sayısı $S(k, n)$'dir.

2. $j$ kutu kullanılıyorsa boş olmayan lifler $K$'nin $j$ bloklu bir bölüntüsünü oluşturur ve boş kutuların hepsi birbirine benzer. Bu yüzden $j$ kutunun kullanıldığı yerleştirmelerin sayısı $0 \le j \le n$ için $S(k, j)$'dir ve toplama ilkesi bunları toplar.

3. Toplar özdeşse yalnızca her kutudaki top sayısı önemlidir. Kutular da özdeşse yalnızca bu sayıların listesi önemlidir, hangi kutunun hangisini tuttuğu önemli değildir. Top sayıları büyükten küçüğe dizildiğinde $k$'nin $n$ parçalı bir bölüntüsü oluşur ve böyle her bölüntü bir yerleştirmedir.

4. Madde 2'deki gibi, madde 3'ü kullanılan kutuların $j \le n$ sayısı üzerinden toplayın. Sonuç, $k$'nin en çok $n$ parçalı bölüntülerini sayar. @thm:conjugate-partition gereğince bunların sayısı, $k$'nin parçaları en çok $n$ olan bölüntülerinin sayısına eşittir.
:::

::: lean prop:ptn-identical-boxes
:::

$n \ge k$ ise blok ya da parça sayısına konan sınır bir koşul değildir. O zaman ikinci hücre Bell sayısı $B_k$, dördüncü hücre $p(k)$ olur.

::: example ex:ptn-books (Kutulardaki kitaplar)
Altı farklı kitap üç özdeş kutuya konuyor. Bir kutu boş kalabiliyorsa $S(6, 1) + S(6, 2) + S(6, 3) = 1 + 31 + 90 = 122$ yol vardır. Hiçbir kutu boş kalmayacaksa $S(6, 3) = 90$ yol vardır. Bunun yerine bir kitabın altı kopyası varsa $p_1(6) + p_2(6) + p_3(6) = 1 + 3 + 3 = 7$ yol vardır. Boş kutu olmayan yerleştirmeler $p_3(6) = 3$ tanedir: $4 + 1 + 1$, $3 + 2 + 1$ ve $2 + 2 + 2$.
:::

## Satırlar nasıl ilişkilidir

Tablonun her satırı, üstündeki satırdan daha fazlasını unutur. Farklı topların farklı kutulara yerleştirilmesi bir fonksiyondur. Kutuların adlarını unutursanız birkaç fonksiyon tek bir yerleştirme olur. “En az bir” sütununda her yerleştirme tam olarak $n!$ fonksiyondan gelir, bu yüzden sayılar $n!$ çarpanıyla ayrılır: $\operatorname{Sur}(k, n) = n! \, S(k, n)$. Öbür sütunlarda böyle bir çarpan yoktur.

::: pitfall pit:ptn-divide (Genel olarak $n!$'e bölmeyin)
“Tüm” sütununda, özdeş kutulara yapılan bir yerleştirme tam olarak $n!$ fonksiyondan gelmez. İki boş kutu yer değiştirebilir ve fonksiyon değişmez. $k = 4$ top ve $n = 3$ kutu için $3^4 / 3! = 13.5$ bir tam sayı bile değildir. Doğru sayı $S(4, 1) + S(4, 2) + S(4, 3) = 1 + 7 + 6 = 14$'tür. $n!$'e yalnızca, toplar farklıyken ve hiçbir kutu boş değilken olduğu gibi, her yerleştirme $n!$ farklı fonksiyondan geldiğinde bölün.
:::

Aynı biçimde, topların adlarını unutmak bir fonksiyonu kutulardaki top sayılarının listesine çevirir. O zaman çarpan, her kutunun kaç top tuttuğuna bağlıdır. Özdeş topların bulunduğu satırlardaki sayıların formülleri de başka türdendir: binom katsayıları ve bölüntü sayıları.

$k = 4$ ve $n = 3$ için on iki sayı şöyledir. Farklı toplar ve kutular: $3^4 = 81$, $3^{\underline{4}} = 0$ ve $3! \, S(4, 3) = 36$. Özdeş toplar ve farklı kutular: $\binom{6}{4} = 15$, $\binom{3}{4} = 0$ ve $\binom{3}{2} = 3$. Farklı toplar ve özdeş kutular: 14, 0 ve $S(4, 3) = 6$. Özdeş toplar ve kutular: $p_{\le 3}(4) = 4$, 0 ve $p_3(4) = 1$.

::: check chk:ptn-table
1. 5 farklı kitap, bir kutu boş kalabilecek biçimde 2 özdeş kutuya kaç yolla konabilir? Sonucu $2^5 / 2$ ile karşılaştırın.
2. 7 özdeş şeker, hiçbir torba boş kalmayacak biçimde 3 özdeş torbaya kaç yolla konabilir? Hepsini yazın.
3. 4 özdeş top, her yerleştirmeye izin verilerek 4 özdeş kutuya kaç yolla konabilir?
:::
