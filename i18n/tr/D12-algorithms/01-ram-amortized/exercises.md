---
title: Alıştırmalar
source: content/D12-algorithms/01-ram-amortized/exercises.md
source_hash: "bb3364a3"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:amz-count-steps {level=1}
Her döngünün en içteki satırından kaç kez geçildiğini $n \geq 1$ için $n$'nin bir fonksiyonu olarak, kesin olarak ya da $\Theta$ ile sayın.

1. $i = 1, \dots, n$ için: $j = 1, \dots, i$ için: bir adım.
2. $i = n$ yapın. $i > 1$ olduğu sürece: $i = \lfloor i/2 \rfloor$ yapın.
3. $i = 1, \dots, n$ için: $j = i$ yapın ve $j \le n$ olduğu sürece: $j = j + i$ yapın.
:::

::: exercise exr:amz-find-invariant {level=1}
Her döngü için bir değişmez verin ve döngünün neyi hesapladığını söylemek için onu kullanın.

1. $m = a[1]$ yapın. $i = 2, \dots, n$ için: $a[i] > m$ ise $m = a[i]$ yapın.
2. $p = 1$ ve $i = 0$ yapın. $i < n$ olduğu sürece: $p = 2p$ ve $i = i + 1$ yapın.
3. $a \geq 0$ ve $b \geq 1$ tam sayıları için $q = 0$ ve $r = a$ yapın. $r \geq b$ olduğu sürece: $r = r - b$ ve $q = q + 1$ yapın.
:::

::: exercise exr:amz-increments-by-hand {level=1}
1. 0'dan 32'ye kadar bir sayacın 32 artırmasının her birinde çevrilen bitleri sayın ve toplamı @thm:amz-counter ile kontrol edin.
2. Bir sayaç 0'dan değil, $11 = 1011_2$'den başlıyor. Sonraki 5 artırmadaki çevirmeleri sayın. Toplamı $2m + \Phi(D_0) - \Phi(D_m)$ ile karşılaştırın. Burada $\Phi$, birlerin sayısıdır.
:::

::: exercise exr:amz-two-counters {level=2}
Bir döngü $i = 0$ ve $j = n$ ile başlar. $j > 0$ olduğu sürece, $i < j$ ise $i$'ye 1 ekler, değilse $i = 0$ yapar ve $j$'den 1 çıkarır. $V = j(j+3)/2 - i$ ifadesinin, her geçişte tam 1 azalan bir döngü varyantı olduğunu gösterin. Döngü kaç geçiş yapar?
:::

::: exercise exr:amz-counter-reset {level=2}
Bir ikili sayacın, bütün bitleri 0 yapan ikinci bir işlemi vardır: Sıfırla.

1. Sabit sayıda $k$ bitli bir sayaç için Sıfırla işlemi $k$ adıma mal olsun. Yaklaşık $mk/2$ adıma mal olan $m$ işlemlik bir dizi verin.
2. Şimdi, $h$ numaralı bitten itibaren bütün bitlerin 0 olduğu bir $h$ sayısı tutun ve başlangıçta $h = 0$ olsun. Sıfırla işlemi yalnızca $0, \dots, h - 1$ numaralı bitleri siler, $h = 0$ yapar ve maliyeti $1 + h$'dir. $\Phi = (\text{birlerin sayısı}) + h$ potansiyeliyle, 0'dan başlayan $m$ işlemin en çok $3m$ adıma mal olduğunu gösterin.
:::

::: exercise exr:amz-growth-three-halves {level=2}
Bir dinamik dizi, kapasitesi $c \geq 1$ olan dolu bir bloğu $\lceil 3c/2 \rceil$ kapasiteye, kapasitesi 0 olan boş bir bloğu da 1 kapasiteye büyütür. $\Phi = 3n - 2c$ potansiyeliyle, $n$ eklemenin en çok $4n$ adıma mal olduğunu gösterin. Sonra büyüme çarpanı $g > 1$ ve $(gn - c)/(g - 1)$ potansiyelinin her ekleme için $(2g - 1)/(g - 1)$ sınırını verdiğini gösterin.
:::

::: exercise exr:amz-multipush {level=2}
@ex:amz-multipop içindeki yığıta multipush($k$) işlemini ekleyin. Bu işlem $k$ öğeyi $k$ maliyetle iter.

1. Hiçbir sabitin dört işlemin hepsinin birden amortize maliyeti olamayacağını gösterin.
2. $m$ işlemin, itilen öğe sayısının en çok iki katına mal olduğunu gösterin. Yığıtın büyüklüğü olan $\Phi$ potansiyeliyle amortize maliyetleri verin.
:::

::: exercise exr:amz-factorial-bounds {level=2}
@prop:amz-sum-integral önermesini $\ln x$ ile kullanarak $n \geq 1$ için $e (n/e)^n \le n! \le e n (n/e)^n$ eşitsizliğini ispatlayın. Sınırları $n = 10$ için kontrol edin.
:::

::: exercise exr:amz-hiring-changes {level=2}
$n$ adayın rastgele sıralandığı işe alım probleminde, firma ilkinden sonraki her işe alımda memurunu değiştirir.

1. Beklenen değişiklik sayısını bulun.
2. Tek bir işe alım olma olasılığını ve tam $n$ işe alım olma olasılığını bulun.
3. $n = 3$ için altı sıralamayı işe alım sayılarıyla birlikte yazın ve ortalamanın $H_3$ olduğunu kontrol edin.
:::

::: exercise exr:amz-shrink-potential {level=3}
Bu alıştırma, hem büyüyen hem küçülen dizinin potansiyeli hakkındadır.

1. $\Phi = \max(2n - c, 0)$ potansiyelinin @prop:amz-shrinking-array önermesini ispatlamadığını gösterin: amortize maliyeti büyük olan bir işlem bulun.
2. 3 sınırının daha küçük yapılamayacağını gösterin: $3n - 3$ adıma mal olan $n$ ekleme bulun.
3. Silme kuralını değiştirin: $3n < c$ olduğunda blok yarıya indirilsin. $\Phi = \max\bigl(2n - c, \; 3(c/2 - n)\bigr)$ potansiyelinin her işleme en çok 4 amortize maliyet verdiğini gösterin.
:::

::: exercise exr:amz-decrement {level=3}
Bir ikili sayacın artırma ve azaltma işlemleri vardır ve her biri çevirdiği bit sayısı kadar maliyetlidir. Hiçbir $C$ sabitinin iki işlemin ikisinin birden amortize maliyeti olamayacağını gösterin: her $C$ için, 0'dan başlayan ve $Cm$ adımdan fazlaya mal olan $m$ işlemlik bir dizi bulun.
:::

::: exercise exr:amz-deque {level=3}
Bir deque bir dizi tutar ve iki ucunda da itme ve çekme yapılmasına izin verir. Üç yığıttan bir deque kurun: sol kısım için $L$, sağ kısım için $R$ ve geçici kullanım için üçüncü bir yığıt. Bir çekme kendi yığıtını boş bulur ve öbür yığıtta $n \geq 2$ öğe varsa, o yığıtı ortadan ikiye bölün. Boş deque'ten başlayan $m$ işlemin $O(m)$ itme ve çekmeye mal olduğunu gösterin. $\Phi = 4 \bigl| |L| - |R| \bigr|$ potansiyelini kullanın.
:::

::: exercise exr:amz-random-search {level=3}
$n$ öğelik bir liste $x$'i tam $k \geq 1$ yerde tutar. Rastgele bir arama, yerlere düzgün rastgele bir sırayla bakar ve $x$'i tutan ilk yerde durur. Baktığı yerlerin beklenen sayısının böyle her liste için $(n + 1)/(k + 1)$ olduğunu gösterin. Bunu soldan doğrusal aramanın en kötü durumuyla karşılaştırın.
:::

::: exercise exr:amz-records-cycles {level=3}
$1, \dots, n$ sayılarının düzgün rastgele bir permütasyonunun rekor sayısının ve devir sayısının dağılımlarının aynı olduğunu gösterin. İpucu: her devri en büyük elemanı başta olacak biçimde yazın, devirleri bu elemanların artan sırasına göre dizin ve parantezleri silin. Rastgele bir permütasyonun ortalama $H_n$ devri olduğu sonucuna varın.
:::

::: exercise exr:amz-splay-path {level=4 source=tarjan1985}
Tarjan amortize analizin iki görünümünü anlatır: yapıda saklanan kredilerle bankacının görünümü ve bir potansiyelle fizikçinin görünümü [@tarjan1985].

1. İki görünümün aynı sınırları ispatladığını gösterin. Bir kredi düzenini potansiyele, bir potansiyeli de kredi düzenine dönüştürün.
2. Bir ikili arama ağacı $1, \dots, n$ sayılarını tutar. Her aramadan sonra bulduğu sayıyı tek tek döndürmelerle köke taşır. $n$'nin kök olduğu ve her $k \geq 2$ için $k - 1$'in $k$'nin sol çocuğu olduğu yolla başlayın. $1, 2, \dots, n$ sayılarını bu sırayla arayın. Bunun $(n - 1)(n + 2)/2$ döndürmeye mal olduğunu ve ağacın sonunda yine aynı yol olduğunu gösterin.
3. Bu kuralın arama başına $O(\log n)$ amortize maliyeti olmadığı sonucuna varın. @tarjan1985 içindeki splay kuralı çiftler hâlinde döndürür ve böyle bir maliyeti vardır.
:::

::: exercise exr:amz-knuth-omega {level=4 source=knuth1976}
Hardy ve Littlewood, bir $C > 0$ ve sonsuz çoklukta $n$ için $f(n) \geq C g(n)$ olduğunda $f(n) = \Omega(g(n))$ yazdı. Knuth bunun yerine bu koşulun bütün büyük $n$ için aranmasını önerdi ve D1'in anlamı budur [@knuth1976].

1. $f(n) = n^{1 + (-1)^n}$ olsun. $f(n) = \Omega(n)$ olduğunu Hardy ve Littlewood anlamında gösterin; Knuth anlamında bunun doğru olmadığını ve $f(n)$'nin $O(n)$ olmadığını da gösterin.
2. Pozitif $f$ ve $g$ için Hardy ve Littlewood'un $\Omega(g(n))$ ifadesinin, $f(n)$'nin $o(g(n))$ olmadığı anlamına geldiğini gösterin.
3. Bir sıralama algoritması en kötü durumda $T(n)$ karşılaştırma yapar. $T(n) = \Omega(n \log n)$ ifadesi her iki anlamda ne söyler? Hangi anlam, her büyük girdi büyüklüğü için geçerli bir alt sınır verir?
:::

::: exercise exr:amz-growth-compute {level=2 compute=true}
Kapasitesi $c$ olan dolu bir bloğu $\max(1, \lceil gc \rceil)$ kapasiteye büyüten bir dinamik diziye $n = 10^6$ öğe ekleyen ve her yazma ile her kopyalama için bir adım sayan bir program yazın. $g = 1.25$, $1.5$, $2$ ve $3$ için bir eklemenin ortalama maliyetini bildirin ve bunu @exr:amz-growth-three-halves içindeki $(2g - 1)/(g - 1)$ sınırıyla karşılaştırın. Ortalama hangi $n$ için sınıra en yakındır?
:::
