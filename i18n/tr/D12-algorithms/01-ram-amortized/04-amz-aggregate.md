---
title: Toplu analiz
source: content/D12-algorithms/01-ram-amortized/04-amz-aggregate.md
source_hash: "aa112ebd"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

İkili bir sayaç 0'dan başlar ve her artırma 1 ekler. 1 eklemek için sondaki birleri sıfıra çevirin ve en düşük sıfırı bire çevirin. $7 = 0111$ sayısından $8 = 1000$ sayısına geçen artırma dört biti çevirir, 15'ten 16'ya geçen artırma ise beş biti çevirir. Yani $k$ bitli bir sayacın tek bir artırması $k$ biti çevirebilir. Şimdi @fig:amz-counter içindeki gibi ilk 16 artırmanın bütün çevirmelerini sayın. Bunlar $1, 2, 1, 3, 1, 2, 1, 4, \dots$ olur ve toplam 31'dir, yani artırma başına 2'den azdır.

::: figure fig:amz-counter {fig=d12-amz-counter width=0.95}
İkili bir sayacın bitleri, 16 artırmanın her birinden sonra; 0. bit en altta. Gölgeli bir hücre, artırmanın çevirdiği bittir ve çevirme sayıları sütunların altındadır. $j$. bit her $2^j$. artırmada çevrilir, bu yüzden toplam $16 + 8 + 4 + 2 + 1 = 31$ olur.
:::

## Amortize maliyet

Bir veri yapısı $D_0$ durumunda başlar ve bir işlem dizisi onu $D_1, D_2, \dots$ durumlarına dönüştürür. $c_i$, $i$. işlemin gerçek maliyeti olsun. Her $c_i$ için ayrı bir sınır, sayaçta olduğu gibi çok büyük olabilir. Bir programın ihtiyaç duyduğu şey toplam için bir sınırdır.

::: definition def:amz-amortized-cost (Amortize maliyet)
Her $i$ işlemine, işlemin türünden ve ondan önceki durumdan hesaplanan bir $\hat{c}_i$ sayısı verin. $D_0$ durumundan başlayan her işlem dizisi her $m$ için şu eşitsizliği sağlıyorsa, her $\hat{c}_i$ sayısına $i$ işleminin **amortize maliyet**i (amortized cost) denir:
$$ \sum_{i=1}^{m} c_i \le \sum_{i=1}^{m} \hat{c}_i . $$
:::

::: lean def:amz-amortized-cost
:::

Artırma için 2 olan bir amortize maliyet, her dizi hakkında verilmiş bir sözdür: $m$ artırma en çok $2m$ tutar. Tek bir artırma 2'den fazla tutabilir ve bu durumda önceki bazıları daha az tutar. Amortize maliyetler diziler için en kötü durum sınırlarıdır. Olasılık kullanmazlar.

Onları bulmanın en basit yolu **toplu analiz**dir (aggregate analysis): $m$ işlemden oluşan herhangi bir dizinin toplam maliyeti $T(m)$ için bir sınır bulun ve her işleme $T(m)/m$ amortize maliyetini verin. Sonraki iki kısım, farklı işlem türlerine farklı amortize maliyetler verebilen iki yol daha gösterir.

## İkili sayaç

::: algorithm alg:amz-counter (İkili sayacın artırılması)
Girdi: bir sayacın $b_0, b_1, \dots, b_{k-1}$ bitleri; $b_0$ en düşük bittir.

1. $j = 0$ olsun
2. $j < k$ ve $b_j = 1$ iken:
3. $\quad$ $b_j = 0$ ve $j = j + 1$ olsun
4. $j = k$ ise: yeni bir $b_k$ biti ekleyin ve $k = k + 1$ olsun
5. $b_j = 1$ olsun
:::

::: theorem thm:amz-counter (Çevirmeleri saymak)
İkili bir sayaca 0'dan başlayın. O zaman $n$ artırma tam $2n - s(n)$ bit çevirir; burada $s(n)$, $n$'nin ikili yazılışındaki birlerin sayısıdır. Özellikle $2n$'den az bit çevirirler.
:::

::: proof
$i - 1$'den $i$'ye geçen artırma $0, 1, \dots, t$ bitlerini çevirir; burada $t$, $i - 1$'in sondaki birlerinin sayısıdır. Bu birler sıfır olur, böylece $i$ tam olarak $t$ sıfırla biter. Demek ki artırma $j$ bitini ancak ve ancak $2^j$, $i$'yi bölüyorsa çevirir. $1, \dots, n$ arasında $2^j$'nin $\lfloor n/2^j \rfloor$ katı vardır, bu yüzden toplam $\sum_{j \geq 0} \lfloor n/2^j \rfloor$ olur.

$n = \sum_t d_t 2^t$ yazın; $d_t$ ikili basamaklardır. O zaman $\lfloor n/2^j \rfloor = \sum_{t \geq j} d_t 2^{t-j}$ olur. $j$ üzerindeki toplamda $d_t$ basamağının çarpanı $2^t + 2^{t-1} + \dots + 1 = 2^{t+1} - 1$ olur. Böylece toplam $\sum_t d_t (2^{t+1} - 1) = 2n - s(n)$ olur. $n \geq 1$ için $s(n) \geq 1$ olduğundan toplam $2n$'den azdır.
:::

::: lean thm:amz-counter
:::

Go'daki `Increment` metodu @alg:amz-counter algoritmasını izler. Bitleri bir dilimde, en düşük bit önce gelecek biçimde tutar:

```go file=examples/D12/amortized/counter.go region=increment
i := 0
for i < len(c.bits) && c.bits[i] { // the trailing ones become zeros
    c.bits[i] = false
    i++
}
if i == len(c.bits) {
    c.bits = append(c.bits, false)
}
c.bits[i] = true // the lowest zero becomes a one
```

Paketin testi, her $n \le 10^5$ için kesin $2n - s(n)$ sayısını kontrol eder.

## Çoklu çekme (multipop) işlemli bir yığıt

Bir yığıtın itme (push) ve çekme (pop) işlemleri vardır; üçüncü bir işlem olan multipop($k$) ise $\min(k, \text{büyüklük})$ öğe çeker. İtme ve çekme 1 tutar, multipop($k$) ise çektiği öğe sayısı kadar tutar. $m - 1$ itmeden sonra tek bir multipop $m - 1$ tutabilir, bu yüzden tek bir işlem için sınır yaklaşık $m$'dir.

::: example ex:amz-multipop (Multipop işlemli yığıt)
Boş bir yığıtla başlayın ve herhangi $m$ işlem yapın. Her öğe, itildikten sonra bir çekme ya da bir multipop ile en çok bir kez çekilir. Bu yüzden çekilen öğe sayısı en çok itme sayısı kadardır, yani en çok $m$'dir. Toplam maliyet, itme sayısı artı çekilen öğe sayısıdır, yani en çok $2m$. Tek bir multipop $m - 1$ tutabilse de her işlemin amortize maliyeti 2'dir.
:::

## Dinamik dizi

Öğelerini sabit bir $c$ büyüklüğündeki bir bellek bloğunda tutan ve blok dolduğunda büyüyen yapıya **dinamik dizi** (dynamic array) denir; $c$ sayısı dizinin kapasitesidir. Dolu bir bloğa yapılan ekleme, iki katı büyüklükte yeni bir blok ister ve $n$ öğeyi ona kopyalar. Silme, son öğeyi alır ve dörtte birinden az dolu olan bir blok yarıya indirilir. Yazılan ya da kopyalanan her öğe için bir adım sayarız, yeni blok istemek için ise hiçbir şey saymayız. Bu istek, kelime RAM üzerinde $O(1)$ adım tutar ve bir yazma ile birlikte gelir, bu yüzden sayımı en çok sabit bir çarpanla değiştirir.

::: algorithm alg:amz-dynamic-array (Dinamik dizi)
Girdi: $A[1], \dots, A[n]$ öğelerini tutan bir $A[1..c]$ bloğu; başlangıçta $c = n = 0$.

1. Ekle($x$):
2. $\quad$ $n = c$ ise: $A[1..n]$ öğelerini $\max(1, 2c)$ büyüklüğünde yeni bir bloğa kopyalayın ve $c$ bu büyüklüğe eşit olsun
3. $\quad$ $n = n + 1$ ve $A[n] = x$ olsun
4. Sil, $n \geq 1$ için:
5. $\quad$ $x = A[n]$ ve $n = n - 1$ olsun
6. $\quad$ $4n < c$ ise: $A[1..n]$ öğelerini $\lfloor c/2 \rfloor$ büyüklüğünde yeni bir bloğa kopyalayın ve $c$ bu büyüklüğe eşit olsun
7. $\quad$ $x$ değerini döndürün
:::

Kapasite her zaman 0 ya da 2'nin bir kuvvetidir. Go'da ekleme şöyledir:

```go file=examples/D12/amortized/array.go region=append
if d.n == len(d.block) { // full: move to a block twice as large
    d.move(max(1, 2*len(d.block)))
}
d.block[d.n] = x
d.n++
d.Steps++
```

::: theorem thm:amz-dynamic-array (Dinamik diziye eklemeler)
Boş bir dinamik diziyle başlayın. O zaman $n$ eklemenin maliyeti $3n$ adımdan azdır.
:::

::: proof
Yalnızca eklemeler olurken, $i$ eklemeden sonraki kapasite, 2'nin $i$'den küçük olmayan en küçük kuvvetidir. Bu yüzden $i$. ekleme bloğu ancak ve ancak $i - 1$ sayısı 0 ya da 2'nin bir kuvvetiyse dolu bulur ve o zaman $i - 1$ öğe kopyalar. $n$ eklemenin kopyaları
$$ \sum_{0 \le j \le \log_2 (n-1)} 2^j = 2^{\lfloor \log_2 (n - 1) \rfloor + 1} - 1 < 2(n - 1) $$
adım tutar ($n \geq 2$ için); $n = 1$ için 0 adım tutar. Yazmalar $n$ adım tutar. Toplam $3n$'den azdır.
:::

::: lean thm:amz-dynamic-array
:::

@fig:amz-opening 64 eklemeyi gösterdi: toplam 127 adımdır ve ilk $i$ maliyetin ortalaması en çok $32/11 \approx 2.91$'dir ve bu $i = 33$ için olur. 3 sınırı, 2 olan katlama çarpanına ihtiyaç duymaz. $g > 1$ çarpanı $(2g - 1)/(g - 1)$ sınırını verir; bunu @exr:amz-growth-three-halves ve @exr:amz-growth-compute gösterir. Silmeler daha fazla özen ister ve @sec:amz-potential bunları ele alır.

::: check chk:amz-aggregate
1. 0'dan 100'e kadar olan artırmalar toplam kaç biti çevirir? $100 = 1100100_2$ eşitliğini kullanın.
2. 6 itme, bir multipop(4), 3 itme ve bir multipop(10) içeren bir dizi var. Maliyeti kaçtır ve @ex:amz-multipop içindeki sınır nedir?
3. Boş bir dinamik diziye 100 ekleme yapıldıktan sonra kapasite kaçtır ve kaç öğe kopyalanmıştır?
:::
