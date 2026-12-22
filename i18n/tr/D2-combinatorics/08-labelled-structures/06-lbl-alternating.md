---
title: Alterne permütasyonlar
source: content/D2-combinatorics/08-labelled-structures/06-lbl-alternating.md
source_hash: "b336bdf3"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Şimdiye kadarki yapılar parçaları, etiketleri arasında hiçbir ilişki kurmadan yan yana koyuyordu. Bazı etiketli nesneler en büyük etiketlerinden ikiye ayrılır ve bu etiketin iki yanındaki parçaların etiketleri ondan küçük olmak zorundadır. Alterne permütasyonlar bunun klasik örneğidir. Serileri $\sec x + \tan x$'tir ve boustrophedon adlı bir sayı üçgeni onları yalnızca toplama yaparak hesaplar.

## Yukarı ve aşağı

::: definition def:lbl-alternating (Alterne permütasyon)
$[n]$ kümesinin tek satırlı gösterimle yazılmış bir $w = w_1 w_2 \cdots w_n$ permütasyonu
$$ w_1 < w_2 > w_3 < w_4 > \cdots , $$
koşulunu sağlıyorsa, yani tek $i$ için $w_i < w_{i+1}$ ve çift $i$ için $w_i > w_{i+1}$ ise bu permütasyona **alterne permütasyon** (alternating permutation) ya da yukarı-aşağı permütasyon denir. $[n]$ kümesinin alterne permütasyonlarının sayısına **Euler zikzak sayısı** (Euler zigzag number) denir ve $E_n$ ile gösterilir; $E_0 = E_1 = 1$.
:::

::: lean def:lbl-alternating
:::

$w_1 > w_2 < w_3 > \cdots$ ise permütasyon aşağı-yukarıdır. $w_i \mapsto n + 1 - w_i$ dönüşümü yukarı-aşağı permütasyonları aşağı-yukarı permütasyonlara çevirir, bu yüzden her türden $E_n$ tane vardır. $n \ge 2$ için hiçbir permütasyon iki türden birden değildir. İlk değerler şunlardır:
$$ E_0, \dots, E_{10} = 1, \ 1, \ 1, \ 2, \ 5, \ 16, \ 61, \ 272, \ 1385, \ 7936, \ 50521 . $$
@fig:lbl-alternating, $[5]$ kümesinin 16 alterne permütasyonunu çiziyor.

::: figure fig:lbl-alternating {fig=d2-lbl-alternating width=1.0}
$[5]$ kümesinin 16 alterne permütasyonu; her biri $(i, w_i)$ noktalarından geçen bir zikzak olarak çizilmiştir. Her zikzak yukarı, aşağı, yukarı, aşağı gider. Zikzaklar, en büyük eleman olan 5'in yerine göre renklendirilmiştir; bu yer 2 ya da 4'tür.
:::

## En büyük etiketten ayırma

::: lemma lem:lbl-zigzag-recurrence (Zikzak indirgeme bağıntısı) {lean="none: needs a bijection on alternating permutations, long"}
$n \ge 1$ için şu eşitlik vardır:
$$ 2 E_{n+1} = \sum_{k=0}^{n} \binom{n}{k} E_k \, E_{n-k} . $$ {#eq:lbl-zigzag-recurrence}
:::

::: proof
$[n + 1]$ kümesinin yukarı-aşağı ya da aşağı-yukarı olan permütasyonlarını sayın. $n \ge 1$ için iki tür kesişmez, bu yüzden bunlardan $2 E_{n+1}$ tane vardır. Böyle bir permütasyonu $w = u \, (n + 1) \, v$ olarak yazın; burada $u$'nun $k$, $v$'nin $n - k$ elemanı vardır.

$n + 1$ en büyük eleman olduğu için bir tepedir: $u_k < n + 1 > v_1$. Bu inişten sonra $v$'yi soldan sağa okuyun. $v$ önce yukarı, sonra aşağı gitmeli ve bu böyle sürmelidir, yani $v$ bir kelime olarak yukarı-aşağıdır: $v_1 < v_2 > v_3 < \cdots$. $u_k < n + 1$ çıkışından sonra $u$'yu sağdan sola okuyun. $u_k$'den $u_{k-1}$'e yukarı, sonra aşağı gitmeli ve bu böyle sürmelidir, yani $u$'nun tersi yukarı-aşağıdır. Tersine, $v$ ve $u$'nun tersi yukarı-aşağı ise $w$ alternedir.

$u$'nun $k$ elemanının kümesini $\binom{n}{k}$ yolla seçin. Yeniden etiketleme ile bu küme üzerinde $u$ için $E_k$, geri kalan üzerinde $v$ için $E_{n-k}$ seçim vardır. $k$ üzerinden toplayın.
:::

İspat en büyük etiketten bir ayırmadır ve bir [azalan ikili ağaç]{.idx} kurar: $n + 1$ köktür ve $u$ ile $v$'nin aynı biçimde ayrılması iki alt ağacı verir. @exr:lbl-andre alıştırması bu ayırmayı bu ağaçlarla bir eşlemeye dönüştürür.

## $\sec x + \tan x$ serisi

Kosinüs ve sinüsün formal serilerini,
$$ \cos x = \sum_{m \ge 0} (-1)^m \frac{x^{2m}}{(2m)!} , \qquad \sin x = \sum_{m \ge 0} (-1)^m \frac{x^{2m+1}}{(2m+1)!} , $$
ve $\cos x$ serisinin sabit terimi 1 olduğu için var olan $\sec x = 1/\cos x$ ile $\tan x = \sin x/\cos x$ serilerini kullanırız. Terim terim türev alınırsa $(\sin x)' = \cos x$ ve $(\cos x)' = -\sin x$. Böylece $(\cos^2 x + \sin^2 x)' = 0$ ve türevi 0 olan bir seri sabit terimine eşit olduğu için $\cos^2 x + \sin^2 x = 1$. N1'de bu seriler aynı adlı fonksiyonlardır.

::: theorem thm:lbl-andre (André teoremi) {lean="none: rests on the zigzag recurrence and the series of `sec` and `tan`"}
Euler zikzak sayılarının üstel üreteç fonksiyonu şudur:
$$ \sum_{n \ge 0} E_n \frac{x^n}{n!} = \sec x + \tan x . $$ {#eq:lbl-andre}
Yani $E_{2m}$, $\sec x$ içindeki $x^{2m}$ teriminin katsayısının $(2m)!$ katıdır ve $E_{2m+1}$, $\tan x$ içindeki $x^{2m+1}$ teriminin katsayısının $(2m+1)!$ katıdır.
:::

::: proof
$Y(x) = \sum_n E_n x^n/n!$ olsun. $Y'$ içinde $x^n/n!$ teriminin katsayısı $E_{n+1}$'dir, $Y^2$ içinde ise @thm:lbl-product gereğince $\sum_k \binom{n}{k} E_k E_{n-k}$'dir. Dolayısıyla @eq:lbl-zigzag-recurrence, $2Y'$ ile $Y^2$'nin $n \ge 1$ olan terimlerinin aynı olduğunu söyler. $n = 0$ için $2E_1 = 2$ ve $E_0^2 = 1$. Böylece şu eşitlikler vardır:
$$ 2 Y' = 1 + Y^2 , \qquad Y(0) = 1 . $$
Soldaki $x^n$ teriminin katsayısı $2 (n + 1) y_{n+1}$'dir, sağdaki ise yalnızca $y_0, \dots, y_n$'ye bağlıdır. Böylece denklem ve $y_0 = 1$ bütün katsayıları belirler ve bunları yalnızca bir seri sağlar.

$Z = \sec x + \tan x = (1 + \sin x)/\cos x$ olsun. Bölüm kuralı ve $\cos^2 x + \sin^2 x = 1$ ile şunlar elde edilir:
$$ Z' = \frac{\cos^2 x + (1 + \sin x) \sin x}{\cos^2 x} = \frac{1 + \sin x}{\cos^2 x} , \qquad 1 + Z^2 = \frac{\cos^2 x + (1 + \sin x)^2}{\cos^2 x} = \frac{2 + 2 \sin x}{\cos^2 x} . $$
Yani $Z(0) = 1$ ile $2Z' = 1 + Z^2$ ve $Y = Z$. $\cos x$ yalnızca çift kuvvetler içerdiği için $\sec x$ de yalnızca çift kuvvetler içerir ve $\tan x$ yalnızca tek kuvvetler içerir. Bu, son iddiayı verir.
:::

$E_{2m}$ sayıları $1, 1, 5, 61, 1385$ [sekant sayıları]{.idx}, $E_{2m+1}$ sayıları da $1, 2, 16, 272, 7936$ [tanjant sayıları]{.idx}dır. `examples/D2/labelled` içinde `ZigzagSeries` fonksiyonu $1 + \sin x$ serisini rasyonel sayılar üzerinde $\cos x$ serisine böler ve katsayılarının $n!$ ile çarpımları yukarıdaki değerlerdir.

## Boustrophedon

Seri bir bölme gerektirir. Bir toplama üçgeni aynı sayıları verir ve $E_n$'yi ilk elemana göre ayırır.

::: proposition prop:lbl-boustrophedon (Boustrophedon) {lean="none: a long bijection"}
$0 \le k \le n$ için $T(n, k)$, $[n + 1]$ kümesinin ilk elemanı $k + 1$ olan aşağı-yukarı permütasyonlarının sayısı olsun. O zaman $T(0, 0) = 1$, $n \ge 1$ için $T(n, 0) = 0$ ve şu eşitlik vardır:
$$ T(n, k) = T(n, k - 1) + T(n - 1, n - k) \qquad (1 \le k \le n) . $$ {#eq:lbl-boustrophedon}
Ayrıca $T(n, n) = E_n$ ve $\sum_{k} T(n, k) = E_{n+1}$.
:::

::: proof
$n \ge 1$ için bir aşağı-yukarı permütasyon bir inişle başlar, bu yüzden 1 ile başlayamaz ve $T(n, 0) = 0$.

$1 \le k \le n$ olsun ve $w$, $w_1 = k + 1$ olan bir aşağı-yukarı permütasyon olsun. Önce $w_2 \ne k$ olsun. $w$ içinde $k$ ve $k + 1$ değerlerinin yerlerini değiştirin. Aralarında başka değer yoktur ve yan yana değildirler, bu yüzden komşuların her karşılaştırması aynı kalır. Sonuç aşağı-yukarıdır ve $k$ ile başlar. $w'_1 = k$ olan her aşağı-yukarı $w'$ bu yolla bir kez elde edilir, çünkü $w'_2 < k$ olduğundan $w'_2 \ne k + 1$. Bu, $T(n, k - 1)$ terimini verir.

Şimdi $w_2 = k$ olsun. $w_1$'i çıkarın. Geri kalan, $[n + 1] \setminus \{k + 1\}$ üzerinde yukarı-aşağıdır ve $k$ ile başlar. $k + 1$'den büyük her değeri 1 azaltın. Bu, $[n]$ kümesinin $k$ ile başlayan bir yukarı-aşağı permütasyonunu verir. $w_i \mapsto n + 1 - w_i$ dönüşümünü uygulayın ve $[n]$ kümesinin $n + 1 - k$ ile başlayan bir aşağı-yukarı permütasyonunu elde edin. Her adım geri alınabilir, bu yüzden bunlardan $T(n - 1, n - k)$ tane vardır.

Son iddialar için: $[n + 1]$ kümesinin $n + 1$ ile başlayan bir aşağı-yukarı permütasyonu, $n + 1$ ve onu izleyen, $[n]$ kümesinin bir yukarı-aşağı permütasyonudur, bu yüzden $T(n, n) = E_n$. $k$ üzerinden toplam, $[n + 1]$ kümesinin bütün aşağı-yukarı permütasyonlarını sayar ve bunlar $E_{n+1}$ tanedir.
:::

@eq:lbl-boustrophedon eşitliğinde $n$. satır soldan sağa kurulur ve her adım, $n - 1$. satırın sağdan sola okunan bir elemanını ekler. Yani @fig:lbl-boustrophedon içindeki resimde görüldüğü gibi satırlar, eski bir yazı biçimi olan [boustrophedon]{.idx} gibi okunur; bu yazıda satırlar dönüşümlü olarak bir soldan sağa, bir sağdan sola gider.

::: figure fig:lbl-boustrophedon {fig=d2-lbl-boustrophedon width=0.85}
$n \le 6$ için boustrophedon üçgeni; çift numaralı satırlar soldan sağa, tek numaralı satırlar sağdan sola yazılmıştır. İlk satırdan sonraki her satır 0 ile başlar ve sonraki her eleman, satırında kendinden önceki eleman ile aynı yandaki üst elemanın toplamıdır. Oklar elemanların sırasını gösterir ve her satırın renkli son elemanı $E_n$'dir.
:::

::: algorithm alg:lbl-boustrophedon (Boustrophedon)
1. girdi: bir $N \ge 1$ sayısı
2. $T(0, 0) \gets 1$
3. $n = 1, \dots, N$ için:
4. | $T(n, 0) \gets 0$
5. | $k = 1, \dots, n$ için: $T(n, k) \gets T(n, k - 1) + T(n - 1, n - k)$
6. $n = 0, \dots, N$ için $E_n = T(n, n)$ değerlerini döndürün
:::

Algoritma yaklaşık $N^2/2$ toplama yapar; hiç çarpma ve bölme yoktur. `examples/D2/labelled` içinde her satır yeni bir dilimdir ve üstteki satır tersten okunur:

```go file=examples/D2/labelled/labelled.go region=boustrophedon
for n := 1; n < size; n++ {
    row := zeros(n + 1) // row[0] = T(n, 0) = 0
    for k := 1; k <= n; k++ {
        row[k].Add(row[k-1], prev[n-k]) // read the row above backwards
    }
    e[n].Set(row[n])
    prev = row
}
```

Test, sonuçları $n \le 12$ için $\sec x + \tan x$ serisinin katsayılarıyla, $n \le 8$ için de bütün permütasyonların bir listesiyle karşılaştırır.

::: check chk:lbl-alternating
1. $[4]$ kümesinin beş alterne permütasyonunu listeleyin.
2. $E_0, \dots, E_4$ değerlerinden $E_5$'i hesaplamak için @eq:lbl-zigzag-recurrence bağıntısını $n = 4$ ile kullanın.
3. Boustrophedon üçgeninin 4. ve 5. satırlarını yazın ve $E_4$, $E_5$ ve $E_6$ değerlerini okuyun.
:::
