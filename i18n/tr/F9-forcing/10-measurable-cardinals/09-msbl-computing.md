---
title: Homojen kümeleri hesaplamak
source: content/F9-forcing/10-measurable-cardinals/09-msbl-computing.md
source_hash: "fabd1879"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir bilgisayarda ölçülebilir kardinal yoktur. Ama @thm:msbl-rowbottom için verilen ispat bir adımlar listesidir ve ultrafiltrenin yerine saymayı koyarsak bu adımları sonlu bir küme üzerinde izleyebiliriz. Programlar `examples/F9/measurable` içindedir.

## Ultrafiltrenin yerine saymak

$F$, sonlu bir sayı kümesinin ikililerinin bir boyaması olsun. Bir $a$ noktası için ultrafiltre, $a$'nın üstündeki noktalardan oluşan ve $a$'nın tek bir renkte ikililer oluşturduğu büyük bir $H_a$ kümesi seçiyordu. Sonlu bir kümede en sık görülen rengi alır ve yalnızca bu renkteki noktalarla devam ederiz. Sonunda yine en sık görülen rengi alırız, bu kez $a$ noktaları arasında. Üçlüler için her $a$ noktası ikililerin bir boyamasını verir ve algoritma kendini çağırır.

::: algorithm alg:msbl-homogeneous (Homojen bir küme bulmak)
Girdi: sonlu bir $S$ sayı kümesinin alt kümelerinden $k$ elemanlı olanların $r$ renkli bir $F$ boyaması. Çıktı: homojen bir $H \subseteq S$ kümesi.

1. $k = 1$ ise en sık görülen renkteki noktaları verin.
2. $k > 1$ ise $R = S$ ile başlayın ve $R$ boş olana kadar şu adımları tekrarlayın:
   1. $a$, $R$'nin en küçük elemanı olsun ve $F_a(x) = F(\{a\} \cup x)$ olsun;
   2. bu algoritmayı $F_a$ ve $R$'nin $a$'nın üstündeki noktaları için kullanın ve sonuç $H_a$ olsun;
   3. $H_a$'nın en az $k - 1$ noktası varsa $a$ için $F_a$'nın $H_a$ üzerindeki rengini yazın, yoksa $a$'ya *serbest* deyin;
   4. $R$'nin yerine $H_a$'yı koyun.
3. En sık görülen renkteki $a$ noktalarını bütün serbest noktalarla birlikte verin.
:::

```go file=examples/F9/measurable/homogeneous.go region=steps
var taken, colors []int
for rest := points; len(rest) > 0; {
    a := rest[0]
    slice := func(x []int) int { return f(append([]int{a}, x...)) }
    rest = Homogeneous(k-1, r, rest[1:], slice) // the set H_a
    c := free
    if len(rest) >= k-1 {
        c = slice(rest[:k-1])
    }
    taken, colors = append(taken, a), append(colors, c)
}
return largestClass(r, taken, colors)
```

::: example ex:msbl-primes (Toplamlar ve asal sayılar)
$0$'dan $9$'a kadar olan sayıları alın. $\{a, b\}$ ikilisini $a + b$ bir asal sayıysa *kırmızıya*, değilse *maviye* boyayın. $a = 0$ için $2, 3, 5, 7$ sayıları kırmızı, $1, 4, 6, 8, 9$ sayıları mavi verir. Dolayısıyla $H_0 = \{1, 4, 6, 8, 9\}$. $a = 1$ için $4$ ve $6$ sayıları kırmızı, $8$ ve $9$ sayıları mavi verir. Eşitlik durumunda maviyi seçeriz ve $H_1 = \{8, 9\}$ olur. $a = 8$ için yalnızca $9$ kalır ve $8 + 9 = 17$ kırmızıdır. Son nokta olan $9$ serbesttir. Böylece liste $0$ (mavi), $1$ (mavi), $8$ (kırmızı), $9$ (serbest) olur ve sonuç $\{0, 1, 9\}$ kümesidir. Daha büyük bir mavi küme vardır: $\{1, 3, 5, 7, 9\}$ tek sayıları.
:::

::: proposition prop:msbl-finite-bound (Algoritmanın garanti ettiği)
$S$'nin $m \ge 1$ noktası olsun ve $r \ge 1$ renk sayısı olsun. @alg:msbl-homogeneous ile elde edilen $H$ çıktısı homojendir.

1. İkililer için $t(m)$, $t(0) = 0$ ve $t(m) = 1 + t(\lceil (m - 1) / r \rceil)$ ile verilsin. O zaman $H$'nin en az $h(m) = 1 + \lceil (t(m) - 1) / r \rceil$ noktası vardır. $r = 2$ için $t(m) = 1 + \lfloor \log_2 m \rfloor$ olur.
2. Üçlüler ve $m \ge 2$ için $u(0) = 0$, $u(1) = 1$ ve $u(m) = 1 + u(h(m - 1))$ olsun. O zaman $H$'nin en az $2 + \lceil (u(m) - 2) / r \rceil$ noktası vardır.
:::

::: proof
*Homojenlik.* Adım 2'nin aldığı noktalar $a_1 < a_2 < \dots < a_t$ olsun. $i < l$ için $a_l$ noktası $H_{a_i}$ içindedir, çünkü $R$ kümeleri yalnızca küçülür. $x$, $H$'nin $k$ elemanlı ve en küçük elemanı $a$ olan bir alt kümesi olsun. Öbür $k - 1$ eleman $H_a$ içindedir. Dolayısıyla $a$ serbest değildir ve $F(x) = F_a(x \setminus \{a\})$, $a$'nın rengidir. Bu, böyle her $x$ için en sık görülen renktir.

*İkililer.* $R$'nin $m$ noktası varsa $F_a$'nın en sık görülen rengi en az $\lceil (m - 1) / r \rceil$ kez görülür. $t$ fonksiyonu azalmaz, bu yüzden tümevarımla döngü en az $t(m)$ nokta alır. Sonuncusu serbesttir ve öbürlerinden en az $\lceil (t(m) - 1) / r \rceil$ tanesi en sık görülen renktedir. $r = 2$ için $\lceil (m - 1) / 2 \rceil = \lfloor m / 2 \rfloor$ olur. Dolayısıyla $t(m)$, $0$ elde edene kadar $m$'yi kaç kez yarıya indirebileceğimizin sayısıdır.

*Üçlüler.* Madde 1 gereğince $m \ge 2$ ise $H_a$ kümesinin en az $h(m - 1)$ noktası vardır. Dolayısıyla döngü en az $u(m)$ nokta alır. Algoritma boş olmayan bir küme için boş olmayan bir küme verir. Bu yüzden $H_a$, son $a$ noktası için boştur ve sondan bir önceki nokta için bir elemanlıdır. Her iki nokta da serbesttir. Gerisi ikililerdeki gibidir.
:::

Programda bu sayıları `Bound` fonksiyonu hesaplar. Testler bu sayıları az sayıda noktanın bütün boyamalarıyla ve birçok rastgele boyamayla karşılaştırır.

## Ne buluyoruz

Tablo, iki renkli rastgele boyamalar için sonucu gösterir. Her $n$ için $n$ noktanın ikililerinin 20 boyamasını ve üçlülerinin 20 boyamasını, tohumları sabit bir üreteçten aldık.

| $n$ | ikililer: ispatlanan | ikililer: bulunan | ortalama | üçlüler: ispatlanan | üçlüler: bulunan | ortalama |
| --- | --- | --- | --- | --- | --- | --- |
| 10 | 3 | 3 ile 5 arası | 3.80 | 3 | 3 ile 4 arası | 3.70 |
| 100 | 4 | 5 ile 8 arası | 5.95 | 3 | 3 ile 5 arası | 4.35 |
| 1000 | 6 | 6 ile 10 arası | 8.15 | 3 | 4 ile 5 arası | 4.15 |
| 10 000 | 8 | 8 ile 12 arası | 9.85 | 3 | 4 ile 5 arası | 4.30 |

İkililer için büyüklük, $n$'nin logaritması gibi büyür. Üçlüler için neredeyse yerinde sayar. Üç nokta, üçlüler için her zaman homojendir, bu yüzden ispatlanan sınır bu tabloda hiçbir şey söylemez. İspatlanan sınırın $4$ olduğu ilk $m$, $m = 2^{15} + 1 = 32\,769$ sayısıdır. $5$ sınırı için $1 + 2^{2^{65\,536} - 1}$ noktaya ihtiyacımız olurdu.

Sonlu bir kümenin gösteremeyeceği şey budur. Sonlu bir kümede her adım noktaların büyük bölümüne mal olur. Bir $a$ noktasının adımından sonra yalnızca $1 / r$ büyüklüğünde bir parça kalır, üçlüler için ise yalnızca bir logaritma. Ölçülebilir bir kardinalde adımların hiçbir bedeli yoktur. $\kappa$ adım atarız ve hepsinden sonra köşegen kesişim hâlâ ölçüsü $1$ olan bir kümedir. Sonlu bir küme üzerinde her ultrafiltre temeldir (@prop:club-finite-principal) ve yalnızca bir noktayı görür.

@ex:msbl-sierpinski içindeki boyama, $\omega_1$'in de sonlu tarafta olduğunu gösterir. Orada her $\alpha$ noktasının hâlâ tek bir renkte sayılamaz bir $H_\alpha$ kümesi vardır. Ama @thm:club-ulam gereğince hiçbir sayılabilir tam ultrafiltre bu seçimleri birleştirmez. Tablo sonsuz kümeler hakkında hiçbir şey ispatlamaz. “$\kappa$-tam” sözünün ne kadar çok şey içerdiğini gösterir.

::: check chk:msbl-computing
1. @alg:msbl-homogeneous ile verilen algoritmayı $\{1, \dots, 8\}$ kümesinin ikilileri için kullanın; burada $\{a, b\}$, $b - a$ tek sayıysa kırmızı, $b - a$ çift sayıysa mavidir. Eşitlik durumunda maviyi seçin. Sonuç olabildiğince büyük müdür?
2. $m = 100$ ve üç renk için $t(m)$ ve $h(m)$ değerlerini hesaplayın.
3. Altı noktanın ikililerinin iki renkli her boyamasının üç noktalı bir homojen kümesi vardır. @prop:msbl-finite-bound, $m = 6$ için neyi ispatlar?
:::
