---
title: "Kombinasyonların sayısı"
source: content/S21-counting-and-probability/03-choosing-subsets/02-cmb-formula.md
source_hash: "a78abeab"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Sıra önemli olmadığında bir alt küme seçeriz.

::: definition def:cmb-combination (Kombinasyon ve binom katsayısı)
$S$, $n$ nesneli bir küme olsun ve $0 \le k \le n$ olsun. $S$ kümesinden $k$ nesnenin bir kombinasyonu, $S$ kümesinin $k$ elemanlı bir alt kümesidir. Bu alt kümelerin sayısı $\binom{n}{k}$ ile yazılır ve “$n$'nin $k$'li kombinasyonu” diye okunur. Okul kitaplarında bu sayı $C(n, k)$ ile de gösterilir.
:::

$S$ kümesinin $k$ elemanlı bir alt kümesine, $S$ kümesinden $k$ nesnenin **kombinasyon**u denir. $\binom{n}{k}$ sayısı bir **binom katsayısı**dır. Bu ad Bölüm 5'ten gelir. Orada bu sayılar, $a + b$ iki terimlisinin kuvvetlerinin katsayılarıdır (@thm:bnt-binomial).

Örneğin $\{A, B, C, D\}$ kümesinden 2 nesnenin kombinasyonları şunlardır:
$$ \{A, B\}, \ \{A, C\}, \ \{A, D\}, \ \{B, C\}, \ \{B, D\}, \ \{C, D\}, $$
bu yüzden $\binom{4}{2} = 6$. Bazı değerler hemen görülür. Hiç elemanı olmayan tek bir alt küme vardır, boş küme. Bu yüzden $\binom{n}{0} = 1$. Bütün $n$ elemanı olan tek bir alt küme vardır. Bu yüzden $\binom{n}{n} = 1$. Bir elemanlı $n$ alt küme vardır. Bu yüzden $\binom{n}{1} = n$.

## Formül

::: theorem thm:cmb-formula (Kombinasyonların sayısı)
$0 \le k \le n$ olsun. O zaman şu eşitlik geçerlidir:
$$ \binom{n}{k} = \frac{n (n - 1) \cdots (n - k + 1)}{k!} = \frac{n!}{k! \, (n - k)!}. $$
:::

::: proof
$n$ nesneden $k$ nesnenin permütasyonlarını iki yolla sayalım. @thm:pmn-some ile bunların sayısı $\frac{n!}{(n - k)!}$ olur.

Her permütasyonu iki adımda da oluşturabiliriz. Önce permütasyondaki $k$ nesnenin kümesini seçeriz: $\binom{n}{k}$ yol vardır. Sonra bu kümenin $k$ nesnesini sıraya koyarız: @thm:pmn-orders ile $k!$ yol vardır. Her permütasyon tek bir kümeden ve bir sıradan gelir. @thm:mpr-product ile $\binom{n}{k} \cdot k!$ permütasyon vardır. Böylece şu eşitlik elde edilir:
$$ \binom{n}{k} \cdot k! = \frac{n!}{(n - k)!}. $$
$k!$ ile bölün. Teoremin ilk biçimi, @thm:pmn-some teoremindeki ilk biçimden aynı yolla çıkar.
:::

Bölümün ilk kulübü için $\binom{10}{3} = \frac{10 \cdot 9 \cdot 8}{3 \cdot 2 \cdot 1} = 120$ olur. $\binom{n}{k}$ sayısını elle hesaplamak için ilk biçimi kullanın: kesir çizgisinin üstüne $n$'den aşağı doğru $k$ çarpan, altına $k!$ yazın ve sadeleştirin.

::: example ex:cmb-hands (İskambil elleri)
Bir destede 52 kart var. 5 kartlık bir el, 5 karttan oluşan bir kümedir, çünkü kartları hangi sırayla aldığınız önemli değildir. Bu yüzden
$$ \binom{52}{5} = \frac{52 \cdot 51 \cdot 50 \cdot 49 \cdot 48}{5 \cdot 4 \cdot 3 \cdot 2 \cdot 1} = 2\,598\,960 $$
el vardır.
:::

::: example ex:cmb-lottery (Bir loto)
Bir loto oyununda oyuncu 1'den 45'e kadar olan sayılardan 6'sını işaretler. İşaretlerin sırası önemli değildir. Bu yüzden işaretleri farklı $\binom{45}{6} = 8\,145\,060$ bilet vardır. Bunlardan yalnızca birinde çekilen 6 sayı bulunur.
:::

## Bir eşleştirmeyle ikinci ispat

Formülü görmenin ikinci bir yolu vardır. $n$ nesneyi 1'den $n$'ye kadar numaralayın. Bir alt küme için $n$ harfli bir dizgi yazın: $j$ numaralı nesne alt kümedeyse $j$. harf E, değilse H olsun. Bu, @sec:mpr-words kısmındaki eşleştirmedir. $k$ elemanlı bir alt küme, $k$ tane E ve $n - k$ tane H harfi olan bir dizgi verir ve böyle her dizgi tek bir alt kümeden gelir.

Örneğin 10 kişi varken 2, 5 ve 9 numaralı kişilerden oluşan kurul HEHHEHHHEH dizgisini verir. Böylece 10 kişiden 3 kişilik kurullar, üç E ve yedi H içeren dizgilerle eşleşir. @thm:pmn-repeats ile böyle $\frac{10!}{3! \, 7!} = 120$ dizgi vardır. Genel olarak bu yine $\binom{n}{k} = \frac{n!}{k! \, (n - k)!}$ verir.

Eşleştirme öbür yönde de işler. $k$ tane E harfi olan $n$ harfli bir dizgi, E harflerinin $k$ yeri bilindiğinde belirlenmiş olur. Bu yerleri seçmenin $\binom{n}{k}$ yolu vardır.

::: pitfall pit:cmb-no-cancel (Büyük faktöriyelleri hesaplamayın)
$\binom{52}{5}$ sayısını hesaplamak için Sam hesap makinesine $52!$ yazıyor ve makine hata gösteriyor. $52!$ sayısı 68 basamaklıdır. $47!$ ve $52!$ faktöriyellerinde büyük $47!$ çarpanı ortaktır. Önce onu sadeleştirin ve @thm:cmb-formula teoremindeki ilk biçimi kullanın.
:::

::: check chk:cmb-formula
1. $\{A, B, C, D\}$ kümesinden 3 nesnenin kombinasyonlarını listeleyin. Kaç tane var?
2. $\binom{8}{3}$ ve $\binom{12}{2}$ değerlerini hesaplayın.
3. Bir öğretmen, sınıfın 20 öğrencisinden 4'ünü bir gezi için kaç yolla seçebilir?
4. $\{1, 2, \dots, 6\}$ kümesinin hangi alt kümesi EHHEEH dizgisiyle eşleşir? $\{2, 3\}$ alt kümesiyle hangi dizgi eşleşir?
:::
