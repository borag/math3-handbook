---
title: Özyinelemeli tanımlar
source: content/F1-proofs/07-induction/05-recursive-definitions.md
source_hash: "9539254e"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir bulmacada bir çubuğa geçirilmiş bir disk yığını vardır ve yığını, her seferinde bir disk taşıyarak başka bir çubuğa götürmeniz gerekir. $a_n$, $n$ diskli bir yığın için gereken hamle sayısı olsun. Kuralların $a_0 = 0$ ve $a_{n+1} = 2a_n + 1$ verdiğini varsayalım: $n + 1$ diski taşımak için üstteki $n$ diski başka bir çubuğa taşırsınız, en büyük diski taşırsınız ve $n$ diski onun üstüne geri taşırsınız. Bu iki satır, dizinin her değerini sırayla belirler:
$$ a_0 = 0, \quad a_1 = 1, \quad a_2 = 3, \quad a_3 = 7, \quad a_4 = 15, \quad a_5 = 31 . $$
Değerler, 2'nin kuvvetlerinden birer eksiktir ve bunu tümevarım ispatlar. Başlangıç adımı: $a_0 = 0 = 2^0 - 1$. Tümevarım adımı: $a_k = 2^k - 1$ ise $a_{k+1} = 2(2^k - 1) + 1 = 2^{k+1} - 1$ olur. Böylece her $n$ için $a_n = 2^n - 1$ olur.

Burada dizi önce, her değeri kendinden önceki değerden veren bir kural olarak geldi. Formül ise ikinci olarak, tümevarımla bir ispatla geldi. Bu kısım böyle kuralları inceler. Bu kurallar kitaptaki dizilerin çoğunu tanımlar ve tümevarım, onlar hakkındaki olguları ispatlayan araçtır.

## Özyineleme ile tanımlar

Bir $(a_n)_{n \in \mathbb{N}}$ dizisinin (@def:sequence) **özyinelemeli tanım**ı (recursive definition) iki şey verir:

1. başlangıç değeri $a_0$ ve
2. her $k \in \mathbb{N}$ için $a_{k+1}$ değerini $k$ ve $a_k$ değerlerinden veren bir kural.

Bazı özyinelemeli tanımlar, aşağıdaki Fibonacci sayılarında olduğu gibi, birden fazla önceki değeri kullanır. O zaman kuralın geriye uzandığı kadar başlangıç değeri verirler.

Böyle bir kural bir dizi tanımlar mı? Burada iki soru gizlidir. Kurala uyan bir dizi var mı ve yalnızca bir tane mi var? İkinci sorunun kısa bir cevabı vardır.

::: proposition prop:recursion-unique (Özyinelemeli tanımların tek çözümü vardır)
$(a_n)$ ve $(b_n)$, $a_0 = b_0$ olan iki dizi olsun. $g$ bir fonksiyon olsun ve her $k \in \mathbb{N}$ için $a_{k+1} = g(k, a_k)$ ve $b_{k+1} = g(k, b_k)$ olduğunu varsayalım. O zaman her $n \in \mathbb{N}$ için $a_n = b_n$ olur.
:::

::: proof
$n$ üzerinde tümevarımla. Başlangıç adımı $a_0 = b_0$ bir varsayımdır. $a_k = b_k$ ise $a_{k+1} = g(k, a_k) = g(k, b_k) = b_{k+1}$ olur.
:::

::: lean prop:recursion-unique
:::

Birinci soru, yani varlık, bir ispat gerektirmiyor gibi görünür: $a_0$'ı hesaplayın, sonra $a_1$'i, sonra $a_2$'yi ve böyle sürdürün. Ama özen isteyen kısım “sürdürmek”tir. Çünkü $\mathbb{N}$ üzerinde bir fonksiyon ikililerden oluşan bir kümedir (@def:function) ve tek bir kümenin bütün ikilileri bir arada tuttuğunu göstermemiz gerekir. Bölüm 11 bu kümeyi küme teorisinin aksiyomlarından kurar. O zamana kadar özyinelemeli tanımları serbestçe kullanırız ve her birinin en çok bir dizi verdiğini biliriz.

## Toplamlar, çarpımlar ve kuvvetler

“$1 + 2 + \dots + n$” ifadesindeki noktalar, okuyucudan örüntüyü tahmin etmesini ister. Özyinelemeli bir tanım tahmini ortadan kaldırır.

::: definition def:sum-notation
$a_1, a_2, a_3, \dots$ sayılar olsun. $\sum_{i=1}^{n} a_i$ **toplam gösterimi** (sum notation), $n$ üzerinde özyinelemeyle tanımlanır:
$$ \sum_{i=1}^{0} a_i = 0, \qquad \sum_{i=1}^{k+1} a_i = \left( \sum_{i=1}^{k} a_i \right) + a_{k+1} . $$
Bunu “$i$ 1'den $n$'ye kadar giderken $a_i$'lerin toplamı” diye okuruz.
:::

Böylece $\sum_{i=1}^{3} a_i = ((0 + a_1) + a_2) + a_3$ olur, bu da $a_1 + a_2 + a_3$ eder. Hiç terimi olmayan toplam 0'dır ve buna boş toplam denir. Boş toplamla birlikte $\sum_{i=1}^{n} i = n(n + 1)/2$ özdeşliği $n = 0$ için de geçerlidir. $i$ harfi, bir niceleyicinin değişkeni gibi, bağlı değişkendir: $\sum_{i=1}^{n} i^2$ ve $\sum_{j=1}^{n} j^2$ aynı sayıdır. Aynı tanım $\sum_{i=0}^{n}$ ya da $\sum_{i=m}^{n}$ gibi başka sınırlarla da çalışır. Bu gösterimle @prop:finite-geometric-sum önermesi $\sum_{i=0}^{n} r^i = (r^{n+1} - 1)/(r - 1)$ biçiminde okunur.

::: definition def:product-notation
$\prod_{i=1}^{n} a_i$ **çarpım gösterimi** (product notation) şöyle tanımlanır:
$$ \prod_{i=1}^{0} a_i = 1, \qquad \prod_{i=1}^{k+1} a_i = \left( \prod_{i=1}^{k} a_i \right) \cdot a_{k+1} . $$
:::

Boş çarpım 0 değil 1'dir, boş toplamın 0 olmasıyla aynı nedenle: 0 eklemek hiçbir şeyi değiştirmediği gibi 1 ile çarpmak da hiçbir şeyi değiştirmez. Kuvvetler de aynı örüntüye uyar: $x^0 = 1$ ve $x^{k+1} = x^k \cdot x$. $x^{m+n} = x^m x^n$ ve $(x^m)^n = x^{mn}$ kuralları $n$ üzerinde tümevarımla çıkar (@exr:ind-power-laws).

::: definition def:factorial
$n \in \mathbb{N}$ sayısının **faktöriyel**i (factorial), $0! = 1$ ve $(k + 1)! = (k + 1) \cdot k!$ ile tanımlanır. Yani $n! = \prod_{i=1}^{n} i$ olur.
:::

İlk değerler $1, 1, 2, 6, 24, 120, 720$'dir. Hızla büyürler: $10! = 3\,628\,800$ ve $20!$ yaklaşık $2.4 \cdot 10^{18}$'dir. 64 bitlik bir bilgisayar sözcüğü $20!$'i tutar ama $21!$'i tutamaz. Go dilinde tanım, $k!$ değerini tutan ve onu bir sonraki $k$ ile çarpan bir döngüye dönüşür:

```go file=examples/F1/recursion/recursion.go region=factorial
f := uint64(1) // 0! = 1
for k := 1; k <= n; k++ {
    f *= uint64(k) // k! = k * (k-1)!
}
return f
```

## Fibonacci sayıları

1202'de Pisalı Leonardo, sonradan adı Fibonacci olarak anılan kişi, aritmetik kitabına tavşanlarla ilgili bir bilmece koydu. Her tavşan çifti, ikinci ayından başlayarak her ay yeni bir çift verir. $n$ ay sonra kaç çift olur? Cevap, sıradaki dizidir.

::: definition def:fibonacci
**Fibonacci sayıları** (Fibonacci numbers) $F_n$ şöyle tanımlanır:
$$ F_0 = 0, \qquad F_1 = 1, \qquad F_{k+2} = F_{k+1} + F_k \text{ şu değerlerin her biri için: } k \in \mathbb{N} . $$
:::

Kural iki basamak geriye uzanır, bu yüzden tanım iki başlangıç değeri verir. İlk değerler şunlardır:

| $n$ | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| $F_n$ | 0 | 1 | 1 | 2 | 3 | 5 | 8 | 13 | 21 | 34 | 55 |

İki önceki değeri kullanan bir kural da en çok bir dizi tanımlar: iki dizi kurala uyuyor ve 0 ile 1'de aynıysa, güçlü tümevarım bunların her yerde aynı olduğunu gösterir. Fibonacci sayıları hakkındaki olgular tümevarımla gelir ve kural iki önceki değeri kullandığı için çoğunlukla güçlü tümevarımla gelir. İşte resimli bir olgu (@fig:fibonacci-squares içindeki resim).

::: proposition prop:fibonacci-squares (Fibonacci sayılarının karelerinin toplamı)
Her $n \in \mathbb{N}$ için
$$ F_1^2 + F_2^2 + \dots + F_n^2 = F_n F_{n+1} . $$
:::

::: proof
$n$ üzerinde tümevarımla. $n = 0$ için sol taraf boş toplam olan 0'dır ve sağ taraf $F_0 F_1 = 0$'dır. İddianın $k$ için doğru olduğunu varsayalım. O zaman şu eşitlik sağlanır:
$$ \sum_{i=1}^{k+1} F_i^2 = F_k F_{k+1} + F_{k+1}^2 = F_{k+1} (F_k + F_{k+1}) = F_{k+1} F_{k+2} , $$
bu da $k + 1$ için iddiadır.
:::

::: figure fig:fibonacci-squares {fig=f1-fibonacci-squares width=0.56}
Kenarları $1, 1, 2, 3, 5, 8$ olan kareler 8 çarpı 13 boyutunda bir dikdörtgeni doldurur, yani $1 + 1 + 4 + 9 + 25 + 64 = 8 \cdot 13 = 104$ olur. Her yeni kare, kendinden önceki dikdörtgenin uzun kenarına oturur.
:::

Resim tümevarım adımını gösterir. $F_k$ çarpı $F_{k+1}$ boyutunda bir dikdörtgen, uzun kenarına kenarı $F_{k+1}$ olan bir kare eklenince $F_{k+1}$ çarpı $F_k + F_{k+1} = F_{k+2}$ boyutunda bir dikdörtgen olur.

Tablo, Fibonacci sayılarının büyüdüğünü ama 2'nin kuvvetlerinden daha yavaş büyüdüğünü düşündürür. Sıradaki sınırın ispatı, iki başlangıç adımıyla güçlü tümevarım kullanır.

::: proposition prop:fibonacci-bound (Fibonacci sayıları için bir sınır)
Her $n \in \mathbb{N}$ için $F_n < 2^n$.
:::

::: proof
Güçlü tümevarımla. Başlangıç adımları: $F_0 = 0 < 1 = 2^0$ ve $F_1 = 1 < 2 = 2^1$. Tümevarım adımı: $k \geq 1$ olsun ve her $j \leq k$ için $F_j < 2^j$ olduğunu varsayalım. O zaman şu sağlanır:
$$ F_{k+1} = F_k + F_{k-1} < 2^k + 2^{k-1} < 2^k + 2^k = 2^{k+1} . $$
Adım $k - 1$ değerini kullanır ve $k \geq 1$ olduğu için bu değer aralığın içindedir. Böylece adım her $n \geq 2$ durumunu kapsar ve başlangıç adımları 0 ile 1'i kapsar.
:::

## Özyineleme ile hesaplamak

Özyinelemeli bir tanım aynı zamanda bir programdır. Olduğu gibi yazıldığında $F_n$ tanımı, kendini iki kez çağıran bir fonksiyona dönüşür:

```go file=examples/F1/recursion/recursion.go region=fib-rec
*calls++
if n < 2 {
    return uint64(n) // F_0 = 0, F_1 = 1
}
return FibRec(n-1, calls) + FibRec(n-2, calls)
```

Fonksiyon @prop:recursion-unique gereğince doğrudur: kurala ve başlangıç değerlerine uyar, bu yüzden $F_n$'yi döndürür. Ama yavaştır. $F_5$ için yapılan çağrı $F_4$ ve $F_3$'ü çağırır, $F_4$ için yapılan çağrı $F_3$'ü yeniden çağırır ve böyle sürer. `calls` sayacı çağrıları sayar. $c_n$, $F_n$ için sayı olsun. O zaman $c_0 = c_1 = 1$ ve $c_{k+2} = 1 + c_{k+1} + c_k$ olur.

::: proposition prop:ind-fib-calls (Özyinelemenin maliyeti)
Her $n \in \mathbb{N}$ için özyinelemeli fonksiyon $c_n = 2F_{n+1} - 1$ çağrı yapar.
:::

::: proof
Güçlü tümevarımla. $n = 0$ ve $n = 1$ için: $2F_1 - 1 = 1$ ve $2F_2 - 1 = 1$. $k \in \mathbb{N}$ olmak üzere $k + 2$ durumunu ele alalım ve iddianın $k$ ile $k + 1$ için doğru olduğunu varsayalım. O zaman şu eşitlik sağlanır:
$$ c_{k+2} = 1 + (2F_{k+2} - 1) + (2F_{k+1} - 1) = 2(F_{k+2} + F_{k+1}) - 1 = 2F_{k+3} - 1 . $$
:::

Böylece fonksiyon, cevabın büyüklüğünden daha fazla çağrı yapar: $F_{30} = 832\,040$ için $2F_{31} - 1 = 2\,692\,537$ çağrı yapar. Daha iyi bir yöntem son iki değeri tutar ve dizi boyunca ilerler.

::: algorithm alg:fib-iter (Yinelemeyle Fibonacci sayıları)
1. girdi: $n \in \mathbb{N}$
2. $(a, b) = (0, 1)$ olsun
3. $n$ kez tekrarlayın
4. | $(a, b) = (b, a + b)$ olsun
5. $a$ değerini döndürün
:::

Döngünün $k$ turundan sonra $(a, b) = (F_k, F_{k+1})$ olur. Bu, her $k$ için bir iddiadır ve $k$ üzerinde tümevarım onu ispatlar: $k = 0$ için doğrudur ve bir tur $(F_k, F_{k+1})$ ikilisini $(F_{k+1}, F_k + F_{k+1}) = (F_{k+1}, F_{k+2})$ ikilisine çevirir. Bir döngünün her turunda doğru kalan bir önerme bir döngü değişmezidir ve tümevarım, onu ispatlamanın yoludur. Go dilinde:

```go file=examples/F1/recursion/recursion.go region=fib-iter
a, b := uint64(0), uint64(1) // (F_0, F_1)
for k := 0; k < n; k++ {
    a, b = b, a+b // (F_k, F_{k+1}) becomes (F_{k+1}, F_{k+2})
}
return a
```

Döngü $n$ toplama yapar. 64 bitlik sözcüklerle $F_n$'yi $F_{93} = 12\,200\,160\,415\,121\,876\,738$'e kadar hesaplar; $F_{94}$ sığmaz.

::: pitfall pit:ind-bad-recursion
Bir kural, yalnızca her değeri önceki değerlerden veriyorsa ve yeterli başlangıç değeri varsa özyinelemeyle bir dizi tanımlar. Tek başlangıç değeri $a_0 = 0$ olan $a_{k+2} = a_{k+1} + a_k$ kuralı bir diziyi belirlemez: sıfır dizisi de, $(F_n)$ de, $(2F_n)$ de kurala uyar. $a_n = a_{2n} - n$ kuralı $a_n$ değerini sonraki bir değerden verir. $a_2 = a_1 + 1$ ve $a_4 = a_2 + 2$ der ama hiçbir şey $a_1$, $a_3$ ya da $a_5$ değerini belirlemez, bu yüzden pek çok dizi kurala uyar. Özyinelemeli bir tanımı kullanmadan önce onu, her değer öncekilerden gelecek biçimde yazın ve kuralın gerektirdiği başlangıç değerlerini sayın.
:::

::: check chk:ind-recursion
1. $\sum_{i=1}^{4} i^3$ ve $\prod_{i=1}^{4} (2i - 1)$ değerlerini hesaplayın.
2. Boş toplam kuralına göre $\sum_{i=5}^{4} i$ kaçtır?
3. $F_{11}$ ve $F_{12}$ değerlerini hesaplayın ve @prop:fibonacci-squares önermesini $n = 6$ için kontrol edin.
4. Özyinelemeli fonksiyon $F_{10}$ için kaç çağrı yapar?
:::
