---
title: Sıralama
source: content/D1-discrete-mathematics/16-asymptotics/04-sorting.md
source_hash: "31019041"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir listeyi sıralamak, elemanlarını artan sıraya koymaktır. Sıralama, bir bilgisayarın en sık yaptığı işlerden biridir ve ikili aramanın gösterdiği gibi, sıralı bir liste başka işleri de hızlandırır. Bu kısımda girdi, $a_0, a_1, \dots, a_{n-1}$ sayılarından oluşan bir listedir. Algoritmalar sayılar hakkında yalnızca $a_i \le a_j$ karşılaştırmalarıyla bilgi edinir. Bu karşılaştırmaları sayarız. Aşağıdaki iki algoritmanın diğer adımlarının sayısı en çok, karşılaştırma sayısının bir sabit katı ile $n$'nin bir sabit katının toplamıdır.

Çıktı, girdinin elemanlarını, her birini girdide geçtiği kadar kez içeren sıralı bir liste olmalıdır. Başka bir deyişle çıktı, $\{0, \dots, n-1\}$ kümesinin bir $\pi$ permütasyonu için $a_{\pi(0)} \le a_{\pi(1)} \le \dots \le a_{\pi(n-1)}$ olur.

## Eklemeli sıralama

Eklemeli sıralama, birçok kişinin elindeki oyun kâğıtlarını sıralama biçiminde çalışır. Elemanları tek tek alır ve her birini kendisinden önceki elemanlar arasında yerine ekler.

::: algorithm alg:insertion-sort (Eklemeli sıralama)
1. $i = 1, \dots, n - 1$ için:
2. $\quad$ $x = a_i$ ve $j = i$ olsun
3. $\quad$ $j > 0$ ve $a_{j-1} > x$ olduğu sürece:
4. $\quad\quad$ $a_j = a_{j-1}$ ve $j = j - 1$ olsun
5. $\quad$ $a_j = x$ olsun
:::

Satır 4 daha büyük bir elemanı bir yer sağa kaydırır, satır 5 ise $x$'i boşluğa koyar. @fig:insertion-sort-trace içindeki resim, $5, 2, 4, 6, 1, 3$ listesi üzerinde bir çalıştırmayı gösteriyor. `examples/D1/sorting` içindeki `InsertionSort` fonksiyonu, satır 3'te $a_{j-1}$ ile $x$ arasındaki karşılaştırmaları sayar.

::: figure fig:insertion-sort-trace {fig=d1-insertion-sort-trace width=0.9}
$5, 2, 4, 6, 1, 3$ üzerinde eklemeli sıralama. Her satır, $i = 1, \dots, 5$ için geçişten önceki listeyi gösterir ve son satır sonucu gösterir. Boyalı $a_0, \dots, a_{i-1}$ kısmı sıralıdır. Halka $x = a_i$ elemanını işaretler ve ok onu yerine götürür; onun geçtiği elemanlar bir yer sağa kayar. Sağdaki sütunlar her geçişin karşılaştırmalarını ve kaydırmalarını sayar; toplam 12 ve 9'dur.
:::

::: proposition prop:asy-insertion-correct (Eklemeli sıralama doğrudur)
Eklemeli sıralama, listeyi aynı elemanlara sahip sıralı bir listeye dönüştürür.
:::

::: proof
Satır 1 ile 5 arasındaki döngünün şu değişmezi vardır. $i$ için geçişten önce $a_0, \dots, a_{i-1}$ elemanları, girdinin ilk $i$ elemanıdır ve artan sıradadır. $a_i, \dots, a_{n-1}$ ise hâlâ girdi elemanlarıdır ve yerlerindedir. Bu, $i = 1$ için doğrudur, çünkü tek elemanlı bir liste sıralıdır. $i$ için geçişte, satır 3 ve 4'teki iç döngü, $a_0, \dots, a_{i-1}$ içinde $x$'ten büyük olan elemanları bir yer sağa kaydırır. $j = 0$ olan ya da $a_{j-1} \le x$ olan ilk $j$ konumunda durur. @exr:asy-insertion-invariant bunu iç döngünün bir değişmeziyle ispatlar. Sonra satır 5, $x$'i $j$ konumuna koyar. $j$'den önceki bütün elemanlar en çok $x$'tir, $j$'den sonra $i$ konumuna kadar olan bütün elemanlar $x$'ten büyüktür ve iki kısım da hâlâ sıralıdır. Böylece $a_0, \dots, a_i$ sıralıdır ve girdinin ilk $i + 1$ elemanından oluşur. Döngü bittiğinde $i = n$ olur ve bütün liste sıralıdır.
:::

## İnversiyonlarla sayma

Eklemeli sıralama kaç karşılaştırma yapar? Bu, girdinin sıralı olmaktan ne kadar uzak olduğuna bağlıdır. Bir listenin bir [inversiyon]{.idx}u, $a_i > a_j$ olan bir $i < j$ konum çiftidir. Sıralı bir listede inversiyon yoktur. $n - 1, n - 2, \dots, 0$ listesinde ise bütün $\binom{n}{2}$ çift inversiyondur. @fig:insertion-sort-trace içindeki listenin 9 inversiyonu vardır: 5, 2'den, 4'ten, 1'den ve 3'ten önce gelir ve böyle sürer.

::: proposition prop:asy-insertion-cost (Eklemeli sıralamanın maliyeti)
Girdinin $I$ inversiyonu olsun. O zaman eklemeli sıralama satır 4'te tam $I$ kaydırma ve $I$ ile $I + n - 1$ arasında karşılaştırma yapar. En kötü durumda $\binom{n}{2} = n(n-1)/2$ karşılaştırma yapar.
:::

::: proof
Satır 4'teki bir kaydırma $a_{j-1} > x$ olduğunda olur ve aslında bir inversiyon oluşturan iki komşunun yerini değiştirir. Böyle bir yer değiştirme bu tek inversiyonu kaldırır ve başka hiçbir çifti değiştirmez. Algoritma, inversiyonu olmayan sıralı bir listeyle durur. Bu yüzden tam $I$ kaydırma vardır. Satır 3'teki her karşılaştırmayı bir kaydırma izler; tek istisna, bir geçişin döngünün $a_{j-1} \le x$ ile durduğu son karşılaştırmasıdır. $n - 1$ geçiş vardır, bu yüzden karşılaştırma sayısı $I$ ile $I + n - 1$ arasındadır. Azalan sıradaki listede $I = \binom{n}{2}$ olur ve her geçişte her karşılaştırma bir kaydırmaya yol açar, bu yüzden $\binom{n}{2}$ karşılaştırma gerekir. Hiçbir girdi bundan fazlasını gerektirmez, çünkü her $i$ geçişi en çok $i$ karşılaştırma yapar ve $1 + 2 + \dots + (n-1) = \binom{n}{2}$.
:::

Demek ki eklemeli sıralamanın çalışma süresi $\Theta(n^2)$'dir. Sıralı bir listede yalnızca $n - 1$ karşılaştırma yapar ve az inversiyonlu bir listede hızlıdır. $n$ farklı sayının düzgün rastgele bir sıralamasında her çift, $1/2$ olasılıkla bir inversiyondur. Bu yüzden inversiyonların ortalama sayısı $n(n-1)/4$'tür ve ortalama süre yine $\Theta(n^2)$'dir.

## Birleştirmeli sıralama

Birleştirmeli sıralama listeyi iki yarıya böler, her yarıyı aynı yöntemle sıralar ve sıralı iki yarıyı birleştirir. Birleştirme kolaydır: sonucun en küçük elemanı, iki ilk elemandan küçük olanıdır.

::: algorithm alg:merge-sort (Birleştirmeli sıralama)
Uzunluğu $n$ olan bir $a$ listesini sıralamak için:

1. $n \le 1$ ise $a$'yı döndürün
2. ilk $\lfloor n/2 \rfloor$ elemanı birleştirmeli sıralamayla sıralayın ve sonuca $x$ deyin
3. kalan $\lceil n/2 \rceil$ elemanı birleştirmeli sıralamayla sıralayın ve sonuca $y$ deyin
4. $x$ ile $y$'nin birleştirmesini döndürün

Sıralı $x_0 \le \dots \le x_{p-1}$ ve $y_0 \le \dots \le y_{q-1}$ listelerini birleştirmek için: $i = j = 0$ ve boş bir çıktıyla başlayın. $i < p$ ve $j < q$ olduğu sürece $x_i$ ile $y_j$'yi karşılaştırın, küçük olanı çıktının sonuna ekleyin (eşitlerse $x_i$'yi alın) ve onun ötesine geçin. Sonunda, tükenmemiş listenin kalanını çıktının sonuna ekleyin.
:::

`examples/D1/sorting` içindeki `MergeSort` ve `Merge` fonksiyonları bu adımları yapar ve karşılaştırmaları sayar.

::: lemma lem:asy-merge (Birleştirme)
Uzunlukları $p$ ve $q$ olan sıralı $x$ ve $y$ listelerinin birleştirmesi, $x$ ile $y$'nin elemanlarını içeren sıralı bir listedir. $p + q \ge 1$ ise en çok $p + q - 1$ karşılaştırma gerektirir.
:::

::: proof
İspatı @exr:asy-merge-proof alıştırmasına bırakıyoruz.
:::

::: theorem thm:merge-sort-correct (Birleştirmeli sıralama doğrudur)
Uzunluğu $n$ olan her $a$ listesi için birleştirmeli sıralama, $a$ ile aynı elemanlara sahip sıralı bir liste döndürür.
:::

::: proof
$n$ üzerinde güçlü tümevarımla (@thm:strong-induction). $n \le 1$ için liste sıralıdır ve algoritma onu döndürür. $n \ge 2$ olsun ve ifadenin bütün daha kısa listeler için doğru olduğunu varsayalım. İki yarının uzunlukları $\lfloor n/2 \rfloor$ ve $\lceil n/2 \rceil$'dir, ikisi de $n$'den küçük ve en az 1'dir. Tümevarım varsayımı gereğince $x$ ve $y$ sıralıdır ve ikisi birlikte $a$'nın elemanlarını içerir. @lem:asy-merge gereğince bunların birleştirmesi sıralıdır ve bu elemanları içerir.
:::

::: lean thm:merge-sort-correct
:::

@fig:merge-sort-tree, 8 elemanlı bir listede birleştirmeli sıralamanın çağrılarını bir ağaç olarak gösterir. Ağacın her düzeyi toplam uzunluğu $n$ olan birleştirmeler yapar; bu yüzden $n$'den az karşılaştırma yapar ve birleştirme yapan $\log_2 n$ düzey vardır. Bu, aşağıdaki sınırı verir. 2'nin kuvvetleri için Bölüm 6, $M(1) = 0$ ile $M(n) = 2 M(n/2) + n$ indirgeme bağıntısını çözdü ve $M(n) = n \log_2 n$ buldu (@ex:rec-merge). Burada bütün $n$ için bir sınır ispatlıyoruz.

::: figure fig:merge-sort-tree {fig=d1-merge-sort-tree width=1.0}
8 elemanlı bir listede birleştirmeli sıralama. Üst yarı listeyi tek elemanlara kadar böler; alt yarı sıralı parçaları yeniden birleştirir. Üç birleştirme düzeyinin her biri toplam uzunluğu 8 olan listeleri en çok 7 karşılaştırmayla birleştirir; sağdaki sayılar, bu girdinin her düzeyde gerektirdiği karşılaştırmalardır.
:::

::: proposition prop:asy-merge-cost (Birleştirmeli sıralamanın maliyeti)
$C(n)$, birleştirmeli sıralamanın uzunluğu $n$ olan bir listede yaptığı en büyük karşılaştırma sayısı olsun. O zaman $C(1) = 0$ olur ve her $n \ge 1$ için $C(n) \le n \lceil \log_2 n \rceil$ olur. Böylece birleştirmeli sıralamanın çalışma süresi $O(n \log n)$'dir.
:::

::: proof
$n$ üzerinde güçlü tümevarımla. $n = 1$ için karşılaştırma yoktur. $n \ge 2$ ve $k = \lceil \log_2 n \rceil$ olsun, böylece $2^{k-1} < n \le 2^k$ olur. Yarıların uzunlukları $\lfloor n/2 \rfloor$ ve $\lceil n/2 \rceil$'dir, ikisi de en çok $2^{k-1}$'dir. Bu yüzden iki uzunluktan her biri $m$ için $\lceil \log_2 m \rceil \le k - 1$ olur. Tümevarım varsayımı ve @lem:asy-merge gereğince şu elde edilir:
$$ C(n) \le \lfloor n/2 \rfloor (k - 1) + \lceil n/2 \rceil (k - 1) + (n - 1) = n(k - 1) + n - 1 < n k . $$
:::

Kesin en kötü durum $C(n) = n \lceil \log_2 n \rceil - 2^{\lceil \log_2 n \rceil} + 1$ değeridir ve $n = 1, \dots, 8$ için $0, 1, 3, 5, 8, 11, 14, 17$ olur. `examples/D1/sorting` testleri bu formülü en çok 7 elemanın bütün permütasyonları üzerinde kontrol eder.

## Ölçülen süreler

Karşılaştırma sayıları sürenin büyümesini öngörür. @fig:timing-plot bu öngörüyü sınar. İki Go fonksiyonunu sunucumuzda 1000 ile 128 000 eleman arasındaki rastgele sayı listelerinde çalıştırdık ve beş çalıştırmanın en küçük süresini aldık. Her iki yönde logaritmik bir ölçekte $C n^e$ süresi, eğimi $e$ olan bir doğru olur, çünkü $\log t = \log C + e \log n$.

::: figure fig:timing-plot {fig=d1-timing-plot width=0.9}
Uzunluğu $n$ olan rastgele listelerde eklemeli sıralamanın (kareler) ve birleştirmeli sıralamanın (noktalar) ölçülen süreleri, her iki yönde logaritmik bir ölçekte. Gri doğrular, en büyük ölçüme uydurulmuş $c n^2$ ve $c' n \log_2 n$ fonksiyonlarıdır. Uydurulan eğimler 2.09 ve 0.98'dir.
:::

Eklemeli sıralama için eğim, $\Theta(n^2)$ sayımının öngördüğü gibi 2'ye yakındır. Birleştirmeli sıralama 1'e yakın bir eğim verir. $\log_2 n$ çarpanı bu aralıkta 10'dan 17'ye çıkar; bu, bir eğimde görülemeyecek kadar yavaş bir büyümedir. Ayrıca sunucudaki başka programlar kısa çalıştırmaları bozar. $n = 128\,000$ için eklemeli sıralama 3.9 saniye, birleştirmeli sıralama 0.06 saniye sürdü. Bir milyon eleman için birleştirmeli sıralama 0.42 saniye, eklemeli sıralama 6 dakika 54 saniye sürdü.

Daha birçok sıralama algoritması vardır. Yaygın kullanılan bir algoritma olan hızlı sıralama, rastgele bir eleman seçer ve listeyi daha küçük ve daha büyük elemanlara böler. En kötü durumda $\binom{n}{2}$ karşılaştırma yapar ama ortalama olarak yaklaşık $2 n \ln n$ yapar; @exr:dp-quicksort alıştırması bunu gösterge değişkenleriyle gösterir.

::: check chk:asy-sorting
1. $3, 1, 2, 5, 4$ listesinin kaç inversiyonu vardır? Eklemeli sıralama bu listede kaç karşılaştırma yapar?
2. Eklemeli sıralama hangi listelerde hiç kaydırma yapmaz? Bu listelerde kaç karşılaştırma yapar?
3. $1, 4, 9$ ve $2, 3, 10, 12$ listelerini birleştirin. Kaç karşılaştırmaya ihtiyacınız var?
:::
