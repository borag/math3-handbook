---
title: Maliyet nasıl ölçülür
source: content/D1-discrete-mathematics/16-asymptotics/01-measuring-cost.md
source_hash: "1d11d47c"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Algoritma, bir girdiyi bir çıktıya dönüştüren sonlu bir yönerge listesidir. Bölüm 10 ile 13 arası birkaç algoritma verdi: genişlik öncelikli arama, Kruskal algoritması, açgözlü boyama. Aynı iş için iki algoritmayı karşılaştırmak için, bilgisayara ve programlama diline bağlı olmayan bir maliyet ölçüsüne ihtiyacımız var. Bu kısım böyle bir ölçü kurar.

## Adımlar

Adımları basit bir bilgisayar modeli üzerinde sayarız. Makinenin numaralı hücrelerden oluşan bir belleği vardır ve her hücre orta büyüklükte bir tam sayı tutar. Bir *adım*, hücrelerdeki iki tam sayı üzerinde yapılan bir aritmetik işlem (toplama, çıkarma, çarpma ya da bölme), bu türden iki tam sayının karşılaştırılması, bir hücrenin okunması ya da yazılması veya başka bir yönergeye atlamadır. Gerçek bir bilgisayar bu işlemlerin her birini en çok sabit bir sürede yapar; bu süre bugün birkaç nanosaniyedir. Bu yüzden bir programın süresi en çok, adım sayısının bir sabitle çarpımıdır; sabit makineye bağlıdır ama girdiye bağlı değildir.

Adımları tam olarak da saymayız. `a[j] = a[j-1]` gibi bir program satırı birkaç adım alır ve adımların kesin sayısı, satırın makine yönergelerine çevrilme biçimine bağlıdır. Böyle bir satırdan her geçiş için bir birim sayarız ya da yalnızca tek tür işlemi sayarız, örneğin girdinin elemanları arasındaki karşılaştırmaları. Kısım 2, böyle sayımların neden yalnızca sabit bir çarpan kaybettirdiğini kesin olarak açıklar.

Maliyet girdiye bağlıdır. Büyük girdiler daha pahalıdır; bu yüzden maliyeti girdinin bir $n$ büyüklüğünün fonksiyonu olarak ölçeriz: bir listenin uzunluğu ya da bir çizgenin köşe ve ayrıt sayıları. Aynı büyüklükteki girdiler yine de farklı maliyetlere yol açabilir ve biz en kötüsünü alırız.

::: definition def:running-time (Çalışma süresi)
$A$ bir algoritma olsun ve $A$'nın her girdisinin bir doğal sayı olan bir büyüklüğü olsun. $A$'nın **çalışma süresi** (running time), şu eşitliği sağlayan $T_A$ fonksiyonudur:
$$ T_A(n) = \max \{ \text{adım sayısı: } A \text{ algoritması, girdi } x : x \text{ girdisinin büyüklüğü } n \} . $$
:::

Bu, en kötü durumdaki çalışma süresidir. En kötü durum bir güvencedir: büyüklüğü $n$ olan hiçbir girdinin maliyeti daha fazla değildir. En iyi durumdaki maliyet, maksimum yerine minimumu kullanır ve nadiren işe yarar. Ortalama durumdaki maliyet, büyüklüğü $n$ olan girdiler üzerinde bir olasılık ister ve Bölüm 15'teki gibi adım sayısının beklenen değeridir. Kısım 4, eklemeli sıralama için böyle bir ortalama hesaplar.

::: example ex:asy-linear-search (Doğrusal arama)
$a_0, a_1, \dots, a_{n-1}$ listesinde bir $x$ sayısını bulmak için, $x$'i bulana ya da sona varana kadar $x$'i önce $a_0$ ile, sonra $a_1$ ile, böyle devam ederek karşılaştırın. $x$ listede yoksa bu $n$ karşılaştırma alır, yani en kötü durum $n$ karşılaştırmadır. $x$ listede, düzgün rastgele seçilmiş bir $i$ konumundaysa karşılaştırma sayısı $i + 1$'dir ve beklenen değeri şudur:
$$ \frac{1}{n} \sum_{i=0}^{n-1} (i + 1) = \frac{n + 1}{2} . $$
:::

::: example ex:asy-bfs-cost (Genişlik öncelikli arama)
Komşuluk listeleriyle saklanan, $n$ köşeli ve $m$ ayrıtlı bir çizgede genişlik öncelikli arama (@alg:bfs), her köşeyi kuyruğa en çok bir kez koyar ve en çok bir kez çıkarır. Bir $u$ köşesini çıkardığında, $u$'nun komşularının, $\deg(u)$ elemanlı listesini okur. Bu yüzden iç döngüden geçiş sayısı, el sıkışma lemmasına (@thm:handshake) göre en çok $\sum_u \deg(u) = 2m$'dir. Her geçiş ve her köşe sınırlı sayıda adım alır, dolayısıyla çalışma süresi bir $c$ sabiti için en çok $c (n + m)$'dir.
:::

## İkili arama

Liste sıralıysa doğrusal aramadan çok daha iyisini yapabiliriz. $x$'i ortadaki elemanla karşılaştırın. $x$ daha büyükse $x$ yalnızca sağ yarıda olabilir, değilse yalnızca sol yarıda. Bir karşılaştırma, listenin aranmaya kalan kısmını yarıya indirir.

::: algorithm alg:binary-search (İkili arama)
Girdi: $a_0 \le a_1 \le \dots \le a_{n-1}$ sayıları ve bir $x$ sayısı.

1. $\mathit{lo} = 0$ ve $\mathit{hi} = n$ olsun
2. $\mathit{lo} < \mathit{hi}$ olduğu sürece:
3. $\quad$ $\mathit{mid} = \mathit{lo} + \lfloor (\mathit{hi} - \mathit{lo})/2 \rfloor$ olsun
4. $\quad$ $a_{\mathit{mid}} = x$ ise $\mathit{mid}$ değerini döndürün
5. $\quad$ $a_{\mathit{mid}} < x$ ise $\mathit{lo} = \mathit{mid} + 1$ olsun; değilse $\mathit{hi} = \mathit{mid}$ olsun
6. “bulunamadı” döndürün
:::

$\mathit{lo} \le i < \mathit{hi}$ koşulunu sağlayan $i$ konumları, aranmaya kalan aralığı oluşturur. @fig:binary-search, 16 sayılık bir listede bir arama gösteriyor. `examples/D1/binsearch` içindeki `Search` fonksiyonu aynı adımları yapar ve turları sayar:

```go file=examples/D1/binsearch/binsearch.go region=search
lo, hi := 0, len(a) // invariant: if x is in a, then x is in a[lo:hi]
for lo < hi {
    rounds++
    mid := lo + (hi-lo)/2
    switch {
    case a[mid] == x:
        return mid, rounds
    case a[mid] < x:
        lo = mid + 1 // x is not in a[lo:mid+1]
    default:
        hi = mid // x is not in a[mid:hi]
    }
}
```

::: figure fig:binary-search {fig=d1-binary-search width=1.0}
Sıralı 16 sayılık bir listede $x = 37$ için ikili arama. Her satır, aranmaya kalan $\mathit{lo}$ ile $\mathit{hi} - 1$ arasındaki aralığı gösterir ve halka ortadaki elemanı işaretler. Arama $x$'i 29, 50, 41 ve 37 ile karşılaştırır ve $x$'i dördüncü turda bulur. Her tur aralığı en az yarıya indirir.
:::

İkili arama neden doğrudur? Koddaki yorumlar, döngünün koruduğu bir özelliği ifade eder. Böyle bir özellik, bir döngünün yapması gerekeni yaptığını ispatlamanın ana aracıdır.

::: definition def:loop-invariant (Döngü değişmezi)
Bir döngünün **döngü değişmezi** (loop invariant), algoritmanın değişkenleri hakkında, şu iki özelliği olan bir önermedir. Döngü başlarken doğrudur. Döngüden bir geçişten önce doğruysa, geçişten sonra da doğrudur.
:::

Geçiş sayısı üzerinde tümevarımla, bir döngü değişmezi her geçişten sonra doğrudur; bu yüzden döngü durduğunda da doğrudur. Bir döngünün doğru olduğunu ispatlamak için, döngüyü durduran koşulla birlikte istediğimiz sonucu veren bir değişmez seçeriz.

::: proposition prop:asy-binary-search (İkili arama doğru ve hızlıdır)
Uzunluğu $n \ge 1$ olan sıralı bir listede ikili arama, $x$ listedeyse $x$'in bir konumunu, değilse “bulunamadı” döndürür. En çok $\lfloor \log_2 n \rfloor + 1$ tur yapar.
:::

::: proof
Değişmez şudur: $x$ listedeyse, $\mathit{lo} \le i < \mathit{hi}$ koşulunu sağlayan bir $i$ için $x = a_i$ olur. Değişmez başlangıçta, $\mathit{lo} = 0$ ve $\mathit{hi} = n$ ile doğrudur. Değişmezin, değer döndürmeyen bir turdan önce doğru olduğunu varsayalım. $a_{\mathit{mid}} < x$ ise liste sıralı olduğundan, her $i \le \mathit{mid}$ için $a_i \le a_{\mathit{mid}} < x$ olur. Yani $x$, $\mathit{mid}$'e kadar olan konumların hiçbirinde değildir ve $\mathit{mid} + 1$ ile $\mathit{hi}$ arasındaki yeni aralık, $x$'in bütün konumlarını hâlâ içerir. $a_{\mathit{mid}} > x$ ise aynı biçimde $x$, $\mathit{mid}$'den itibaren hiçbir konumda değildir ve $\mathit{hi} = \mathit{mid}$ atamasıyla değişmez korunur.

Algoritma $\mathit{mid}$ değerini yalnızca $a_{\mathit{mid}} = x$ olduğunda döndürür, bu yüzden döndürülen konum doğrudur. Döngü duruyorsa $\mathit{lo} \ge \mathit{hi}$ olur, $\mathit{lo} \le i < \mathit{hi}$ koşulunu sağlayan hiçbir $i$ konumu yoktur ve değişmez $x$'in listede olmadığını söyler.

Şimdi turları sayalım. $L = \mathit{hi} - \mathit{lo}$, bir turdan önceki aralığın uzunluğu olsun ve $h = \lfloor L/2 \rfloor$ olsun, böylece $\mathit{mid} = \mathit{lo} + h$ olur. Sol parçanın uzunluğu $h$'dir, sağ parçanın uzunluğu ise $L - h - 1 \le h$'dir. Dolayısıyla turdan sonra uzunluk en çok $\lfloor L/2 \rfloor$'dir. $k$ turdan sonra uzunluk en çok $\lfloor n / 2^k \rfloor$'dir, çünkü $\lfloor \lfloor m/2 \rfloor / 2 \rfloor = \lfloor m/4 \rfloor$ olur ve bu böyle sürer. $k = \lfloor \log_2 n \rfloor + 1$ olsun. O zaman $2^k > n$ olur, bu yüzden $k$ turdan sonra uzunluk 0'dır ve döngü, daha önce değer döndürmediyse durur.
:::

::: lean prop:asy-binary-search
:::

Bir milyon isimlik sıralı bir liste için ikili arama en çok $\lfloor \log_2 10^6 \rfloor + 1 = 20$ karşılaştırma ister, doğrusal arama ise bir milyon karşılaştırma isteyebilir. @exr:asy-binary-cost alıştırmasında bazı aramaların bütün $\lfloor \log_2 n \rfloor + 1$ turu gerektirdiğini gösterirsiniz.

::: pitfall pit:asy-mid-overflow (Ortayı hesaplamak)
Satır 3, $\lfloor (\mathit{lo} + \mathit{hi})/2 \rfloor$ değil, $\mathit{lo} + \lfloor (\mathit{hi} - \mathit{lo})/2 \rfloor$ değerini hesaplar. Matematikte ikisi eşittir. Sabit boyutlu tam sayılarla çalışan bir programda ise uzun listeler için $\mathit{lo} + \mathit{hi}$ toplamı en büyük tam sayıyı aşabilir, $\mathit{hi} - \mathit{lo}$ farkı ise aşamaz. Bu hata, yaygın kullanılan kütüphanelerde uzun yıllar boyunca kaldı.
:::

## Adımlar ve saniyeler

Adım sayısı, sürenin nasıl büyüyeceğini öngörür ama sürenin kendisini öngörmez. Adımlarla saniyeler arasındaki sabit çarpan makineye, derleyiciye ve belleğe bağlıdır. Kısım 4 iki Go programının çalışma sürelerini ölçer ve ölçümleri sayımlarla karşılaştırır. Büyük girdilerde sayımın büyümesi hangi algoritmanın daha hızlı olduğunu belirler. Büyümeleri karşılaştırma araçlarını Kısım 2 ve 3 verir.

::: check chk:asy-cost
1. Doğrusal arama en iyi durumda kaç karşılaştırma yapar? $x$ listedeyse en kötü durumda kaç karşılaştırma yapar?
2. @fig:binary-search içindeki listede $x = 40$ için ikili aramayı çalıştırın. $x$ ile hangi elemanları karşılaştırır ve ne döndürür?
3. @prop:asy-binary-search ispatında, aralığın sağ parçası neden hiçbir zaman sol parçadan uzun değildir?
:::
