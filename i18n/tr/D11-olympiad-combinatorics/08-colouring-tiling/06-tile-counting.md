---
title: Döşemeleri saymak
source: content/D11-olympiad-combinatorics/08-colouring-tiling/06-tile-counting.md
source_hash: "328e0a37"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Önceki kısımlar bir tahtanın döşenip döşenemeyeceğini sordu. Bu kısım tahtanın kaç döşemesi olduğunu soruyor. $m \times n$ tahtasının domino döşemelerinin sayısına $T(m, n)$ deyin. Boş tahta için $T(m, 0) = 1$ alın.

## İki satır

@fig:tile-two-by-n içindeki gibi, $2 \times n$ tahtasının bir döşemesinin sol ucuna bakın. Ya 0. sütunu düşey bir domino kaplar ve geri kalanı $2 \times (n - 1)$ tahtasının bir döşemesidir, ya da $(0, 0)$ hücresini yatay bir domino kaplar. İkinci durumda onun üstündeki $(0, 1)$ hücresinde de yatay bir domino olmalıdır ve geri kalanı $2 \times (n - 2)$ tahtasının bir döşemesidir. Bu yüzden şu bağıntı elde edilir:
$$ T(2, n) = T(2, n - 1) + T(2, n - 2) \quad (n \ge 2), $$
burada $T(2, 0) = T(2, 1) = 1$'dir. Bunlar, indisi bir kaydırılmış [[fibonacci-number|Fibonacci sayılarıdır]]: $T(2, n) = F_{n+1}$. Bu, D1 Bölüm 6'daki @exr:rec-domino-strip alıştırmasıdır.

::: figure fig:tile-two-by-n {fig=d11-tile-two-by-n}
$n$'nin 1'den 5'e kadar olan değerleri için $2 \times n$ tahtasının bütün domino döşemeleri. Gölgeli döşemeler düşey bir dominoyla başlar ve bunlardan $T(2, n - 1)$ tane vardır. Diğerleri iki yatay dominoyla başlar ve bunlardan $T(2, n - 2)$ tane vardır. Sayılar 1, 2, 3, 5 ve 8'dir.
:::

## Üç satır

$3 \times n$ tahtasında $3n$ hücre vardır, bu yüzden $n$ tek sayıysa $T(3, n) = 0$ olur. Çift $n$ için sol uçta daha çok durum vardır ve bunlardan biri dikdörtgen olmayan bir tahta bırakır. Bu yüzden iki tür tahtayı aynı anda sayarız. $f(n) = T(3, n)$ olsun. $g(n)$ de $3 \times n$ tahtasından sol üst hücresi $(0, 2)$ çıkarılınca kalan tahtanın domino döşemelerinin sayısı olsun.

::: proposition prop:tile-three-by-n (Üç satır) {lean="none: this library has only the step from the two recurrences to the formula and the values, not the recurrences for the numbers of tilings"}
$n \ge 2$ için $f(n) = f(n - 2) + 2 g(n - 1)$, $n \ge 3$ için $g(n) = f(n - 1) + g(n - 2)$ olur. Başlangıç değerleri $f(0) = 1$, $f(1) = 0$, $g(1) = 1$ ve $g(2) = 0$'dır. Böylece şu bağıntı elde edilir:
$$ T(3, n) = 4 \, T(3, n - 2) - T(3, n - 4) \quad (n \ge 4), $$
ve $T(3, 0), T(3, 2), T(3, 4), \dots$ değerleri $1, 3, 11, 41, 153, 571, 2131, \dots$ sayılarıdır.
:::

::: proof
@fig:tile-three-by-n içindeki soldaki gibi, tam tahtanın 0. sütununa bakın. Üç yatay domino onu kaplarsa 1. sütunu da kaplarlar ve $n - 2$ sütunluk tam bir tahta kalır. Aksi hâlde düşey bir domino 0. sütunun iki hücresini kaplar, ya 0 ve 1. satırları ya da 1 ve 2. satırları. Üçüncü hücrede yatay bir domino vardır ve geri kalan, üstte ya da altta bir köşe hücresi çıkarılmış $n - 1$ sütunluk bir tahtadır. Orta satıra göre bir yansıma alt köşeyi üst köşeye çevirir, bu yüzden iki durumun da $g(n - 1)$ döşemesi vardır. Bu, birinci indirgeme bağıntısını verir.

Şimdi @fig:tile-three-by-n içindeki sağdaki gibi, sol üst hücresi çıkarılmış tahtayı alın. 0. sütunun 0 ve 1. satırlarda iki hücresi vardır. Ya düşey bir domino onları kaplar ve $n - 1$ sütunluk tam bir tahta kalır, ya da iki yatay domino onları ve 1. sütunun 0 ve 1. satırlarını kaplar. O zaman $(1, 2)$ hücresi yalnızca $(2, 2)$ ile yatay bir domino tutabilir ve sol üst hücresi çıkarılmış $n - 2$ sütunluk bir tahta kalır. Bu, ikinci indirgeme bağıntısını verir. Başlangıç değerleri küçük tahtalardan gelir: bir hücresi çıkarılmış $3 \times 1$ tahtası tek bir düşey dominodur ve bir hücresi çıkarılmış $3 \times 2$ tahtasında 5 hücre vardır.

Birinci bağıntı $2 g(n - 1) = f(n) - f(n - 2)$ verir. $n$ yerine $n - 2$ koyarsak $2 g(n - 3) = f(n - 2) - f(n - 4)$ olur. $n - 1$ için ikinci bağıntı $2 g(n - 1) - 2 g(n - 3) = 2 f(n - 2)$ verir. Yerine koyun: $f(n) - 2 f(n - 2) + f(n - 4) = 2 f(n - 2)$. Bu, $T(3, n)$ için bağıntıdır. Değerler $f(0) = 1$ ve $f(2) = 3$'ten çıkar.
:::

::: figure fig:tile-three-by-n {fig=d11-tile-three-by-n}
@prop:tile-three-by-n içindeki durumlar. Solda: tam $3 \times n$ tahtasının sol sütununu kaplamanın üç yolu; bunlar $f(n - 2)$, $g(n - 1)$ ve $g(n - 1)$ döşeme bırakır. Sağda: sol üst hücresi çıkarılmış tahtanın sol sütununu kaplamanın iki yolu; bunlar $f(n - 1)$ ve $g(n - 2)$ döşeme bırakır.
:::

$T(3, 2k)$ için bağıntı, $k$ cinsinden bir [[linear-recurrence|doğrusal indirgeme bağıntısıdır]]. Karakteristik polinomu $x^2 - 4x + 1$, kökleri $2 \pm \sqrt3$'tür. Bu yüzden $T(3, 2k)$, bir sabit çarpı $(2 + \sqrt3)^k$ gibi büyür ve @exr:tile-three-closed sabiti bulur. Fazladan her sütun çifti döşeme sayısını yaklaşık 3.73 ile çarpar.

## Her tahta için bir program

Daha çok satırda sol uçtaki durumlar çoğalır ve bir program bunları listeleyebilir. Tahtayı soldan sağa, bir sütun bir sütun doldurun. Bir sütun bitince bazı yatay dominolar bir sonraki sütuna taşar. Taştıkları satırların kümesi profildir ve doldurmanın geri kalanının bilmesi gereken tek şey budur. Bir profili, $r$. biti 1 olduğunda $r$. satırın zaten kaplı olduğunu gösteren bir tam sayı olarak saklayın.

::: algorithm alg:tile-count (Domino döşemelerini sütun sütun saymak)
1. $\mathrm{ways}[0] = 1$ ve diğer her $p$ profili için $\mathrm{ways}[p] = 0$ alın
2. $n$ sütunun her biri için sıfırlardan oluşan yeni bir $\mathrm{next}$ tablosu başlatın
3. $\mathrm{ways}[p] > 0$ olan her $p$ profili için, sütunun boş hücrelerini düşey dominolarla ve yatay dominoların sol yarılarıyla olası her yolla kaplayın. Her yol için $q$, yatay dominoların satırları olsun ve $\mathrm{next}[q]$ değerine $\mathrm{ways}[p]$ ekleyin
4. $\mathrm{ways}$ yerine $\mathrm{next}$ koyun
5. $\mathrm{ways}[0]$ değerini döndürün: son sütunun ötesine hiçbir şeyin taşmadığı döşemeler
:::

`examples/D11/tiling` programı bu algoritmayı uygular. `Fill` fonksiyonu, $p$ profili girdiğinde bir sütunun bırakabileceği $q$ profillerini listeler ve ana döngü şudur:

```go file=examples/D11/tiling/tiling.go region=count
ways := make([]int64, 1<<m)
ways[0] = 1
for col := 0; col < n; col++ {
    next := make([]int64, 1<<m)
    for p, w := range ways {
        if w == 0 {
            continue
        }
        for _, q := range Fill(m, p) {
            next[q] += w // fill this column from p, leaving q
        }
    }
    ways = next
}
return ways[0]
```

$2^m$ profil vardır, bu yüzden iş, yaklaşık $n \cdot 2^m$ çarpı bir sütunu doldurmanın yol sayısı kadardır. Testler programı $n \le 40$ için $T(2, n) = F_{n+1}$ ile ve $n \le 30$ için @prop:tile-three-by-n ile karşılaştırır. Ayrıca bütün $m \le 8$ ve $n \le 10$ için $T(m, n) = T(n, m)$ eşitliğini ve aşağıdaki formülü kontrol ederler. $\mathrm{ways}$ tablosu bir sütundan ötekine doğrusal bir dönüşümle geçer ve bu dönüşümün matrisi, D2'de incelenen bir transfer matrisidir.

## Kasteleyn, Temperley ve Fisher formülü

1961'de P. W. Kasteleyn [@kasteleyn1961] ve ondan bağımsız olarak H. N. V. Temperley ile M. E. Fisher [@temperley1961], her tahta için kapalı bir formül buldu. İkisi de dimerler üzerinde çalışıyordu. Dimerler, bir kristalin iki komşu yerini kaplayan moleküllerdir ve dominoların fizikteki adı budur. Formül şudur:
$$ T(m, n) = \prod_{j=1}^{\lceil m/2 \rceil} \prod_{k=1}^{\lceil n/2 \rceil} \left( 4 \cos^2 \frac{\pi j}{m + 1} + 4 \cos^2 \frac{\pi k}{n + 1} \right). $$ {#eq:tile-kasteleyn}
Her çarpan bir gerçek sayıdır ve çarpım bir tam sayıdır, ama çarpanlardan hiçbirinin tam sayı olması gerekmez. Satranç tahtası için $T(8, 8) = 12\,988\,816$ verir ve bu bölümün programı aynı sayıyı bulur. İspatlar $T(m, n)$ değerini bir determinant olarak yazar; bu yöntem bu bölümün kapsamı dışındadır. $m = 2$ için formül Fibonacci sayılarının bir çarpım biçimini verir ve @exr:tile-kasteleyn-two bunu küçük $n$ için kontrol eder.

::: check chk:tile-counting
1. İndirgeme bağıntılarından $T(2, 7)$ ve $T(3, 8)$ değerlerini bulun.
2. $\{1\}$ profili girdiğinde, yani orta satır zaten kaplıyken, yüksekliği 3 olan bir sütunun bırakabileceği profilleri listeleyin.
3. @eq:tile-kasteleyn formülünü $m = n = 2$ için hesaplayın.
:::
