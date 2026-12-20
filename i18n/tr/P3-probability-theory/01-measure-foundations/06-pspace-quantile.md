---
title: Rastgele değişkenler üretmek
source: content/P3-probability-theory/01-measure-foundations/06-pspace-quantile.md
source_hash: "9de82554"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir dağılımı simülasyonla üreten program, düzgün sayıları o dağılımın değerlerine çeviren bir tarife ihtiyaç duyar. P1 böyle bir tarif verdi: kantil dönüşümü. Bu kısım tarifi bir tabloda, bir formülde ve Kısım 1.5'teki karışık dağılımda çalıştırır. Sonra tek bir düzgün sayının bağımsız bir dizinin tamamını üretmeye yettiğini gösterir.

::: example ex:pspace-heads-table (Üç atışta tura sayısı, bir tablodan)
Üç atışta tura sayısı $0, 1, 2, 3$ değerlerini $1/8, 3/8, 3/8, 1/8$ olasılıklarıyla alır. Birikimli toplamlar $1/8, 1/2, 7/8, 1$'dir. Bir değer çekmek için $(0, 1)$ aralığında düzgün bir $u$ alın ve birikimli toplamı $u$'ya ulaşan ilk değeri çıktı olarak verin. Böylece $u = 0.3$ için $1$, $u = 0.9$ için $3$ çıkar. $n = 100\,000$ çekim ve tohum $2$ ile örneklemin ortalaması $1.4947$ (kesin $1.5$), varyansı $0.7506$ (kesin $0.75$) ve en az $2$ olan değerlerin oranı $0.4968$ (kesin $0.5$) bulunur.
:::

## Kantil dönüşümü

P1'den (@def:quantile-function) hatırlayın: bir $F$ dağılım fonksiyonunun kantil fonksiyonu şudur:
$$ F^{-1}(u) = \inf \{ x \in \mathbb{R} : F(x) \ge u \}, \qquad 0 < u < 1 . $$ {#eq:pspace-quantile}
Bu fonksiyon değiştirme kuralını sağlar: ancak ve ancak $u \le F(x)$ ise $F^{-1}(u) \le x$ olur (P1, @prop:rv-quantile-switch). @fig:pspace-quantile içindeki resim, $F^{-1}$ fonksiyonunu $F$ grafiğinin köşegene göre çevrilmiş hâli olarak gösterir. $F$'nin bir sıçraması $F^{-1}$'in düz bir parçası olur, $F$'nin düz bir parçası da $F^{-1}$'in bir sıçraması olur.

::: figure fig:pspace-quantile {fig=p3-pspace-quantile width=1.0 panels=2}
Kısım 1.5'teki karışık dağılımın kantil dönüşümü. (a) Dört $u$ düzeyi yatay olarak $F$ grafiğine gider, oradan aşağı inerek $F^{-1}(u)$ değerini verir: $0.1 \mapsto 0.5$, $0.35 \mapsto 1$, $0.75 \mapsto 2 + 1/12$ ve $0.95 \mapsto 2 + 11/12$. $0.35$ düzeyi $1$ noktasındaki sıçramanın içindedir, bu yüzden atoma gider. (b) $F^{-1}$ grafiği: $u$ değeri $(0.2, 0.5]$ aralığındayken $1$ yüksekliğinde düz bir parça ve $u > 0.7$ için sıçramalardan oluşan bir merdiven.
:::

::: proposition prop:pspace-quantile-sample (Verilen dağılımlı rastgele değişkenler)
1. $F$ bir dağılım fonksiyonu ve $U$, $(0, 1)$ aralığında düzgün bir değişken olsun. O zaman $F^{-1}(U)$, dağılım fonksiyonu $F$ olan bir rastgele değişkendir.
2. $\mu_1, \mu_2, \ldots$, $\mathbb{R}$ üzerinde dağılımlar olsun. Borel kümeleri ve Lebesgue ölçüsüyle donatılmış $[0, 1)$ uzayında, her $n$ için $X_n$ değişkeninin dağılımı $\mu_n$ olacak biçimde bağımsız $X_1, X_2, \ldots$ rastgele değişkenleri vardır.
:::

Madde 1, P1, @thm:quantile-transform ile aynıdır ve N6 bunu @prop:omeas-quantile olarak yeniden ispatlar. İspatı tek satırdır. $F^{-1}$ fonksiyonu azalmayandır, bu yüzden Borel ölçülebilirdir. Değiştirme kuralına göre $\mathbb{P}(F^{-1}(U) \le x) = \mathbb{P}(U \le F(x)) = F(x)$ olur. Madde 2 yeni bir fikir ister ve onu algoritmadan sonra ispatlıyoruz.

::: algorithm alg:pspace-quantile (Bir dağılımdan kantil dönüşümüyle örnek çekin)
1. $(0, 1)$ aralığında düzgün bir $u$ çekin. Üreteç $u = 0$ verirse yeniden çekin.
2. Dağılım, $x_1 < \cdots < x_m$ değerlerinden ve $c_1 \le \cdots \le c_m = 1$ birikimli toplamlarından oluşan bir tabloysa, $c_i \ge u$ olan en küçük $i$ için $x_i$ değerini çıktı olarak verin.
3. Dağılım $F$ için bir formülle veriliyorsa $F(a) < u \le F(b)$ olacak şekilde $a < b$ alın. $b - a$ toleranstan büyük olduğu sürece $c$'yi $[a, b]$ aralığının orta noktası yapın. $F(c) \ge u$ ise $b = c$, değilse $a = c$ koyun.
4. $b$ değerini çıktı olarak verin.
:::

Adım 3, $F(a) < u \le F(b)$ koşulunu korur. Değiştirme kuralına göre bu, $a < F^{-1}(u) \le b$ demektir. Böylece Adım 4'ün çıktısı, $F$'nin sıçramalarında ve düz parçalarında bile, $F^{-1}(u)$ değerine tolerans içinde yakındır. İşte üç adımın Go ile yazılışı: tablo araması, ikiye bölme ve çekim.

```go file=examples/P3/laws/laws.go region=table
i := sort.Search(len(d.cum), func(i int) bool { return d.cum[i] >= u })
if i == len(d.cum) { // u above the last sum by rounding
    i--
}
return d.vals[i]
```

```go file=examples/P3/laws/laws.go region=bisect
for hi-lo > tol {
    mid := lo + (hi-lo)/2
    if F(mid) >= u {
        hi = mid
    } else {
        lo = mid
    }
}
return hi
```

```go file=examples/P3/laws/laws.go region=quantile
u := rng.Float64()
for u == 0 { // Float64 lies in [0, 1); the quantile function needs (0, 1)
    u = rng.Float64()
}
return q(u)
```

Üstel dağılımda $x \ge 0$ için $F(x) = 1 - e^{-x}$ olur. $[-1, 50]$ aralığında $10^{-12}$ toleransıyla yapılan ikiye bölme, $u = 0.01, 0.02, \ldots, 0.99$ noktalarında $F^{-1}(u) = -\log(1 - u)$ formülüyle $10^{-11}$ içinde uyuşur. $n = 100\,000$ çekim ve tohum $3$ ile örneklem ortalaması $1.0036$ (kesin $1$) ve $2$'nin üstündeki değerlerin oranı $0.1365$ (kesin $e^{-2} = 0.1353$) bulunur. @ex:pspace-mixed-simulation örneğindeki karışık dağılım da aynı yolla, $10^{-10}$ toleransıyla çekildi. Dağılım fonksiyonu @alg:pspace-cantor ile hesaplandı.

## Tek bir düzgün sayı yeter

Düzgün bir $U$ sayısını 2 tabanında $U = 0.d_1 d_2 d_3 \ldots$ diye yazın. @prop:pspace-three-models gereğince basamakları, hilesiz bir madenî paranın bağımsız atışlarıdır. Bunları iskambil kâğıdı gibi iki oyuncuya dağıtın: $V$, $d_1, d_3, d_5, \ldots$ basamaklarını, $W$ ise $d_2, d_4, d_6, \ldots$ basamaklarını alır. 2 tabanında $U = 11/16 = 0.1011$ için $V$ oyuncusu $0.11 = 3/4$, $W$ oyuncusu $0.01 = 1/4$ alır. İşte $m$ oyuncu için, her birine $k$ basamak düşecek biçimde dağıtımın Go ile yazılışı.

```go file=examples/P3/laws/laws.go region=split
out := make([]float64, m)
w := make([]float64, m)
for j := range w {
    w[j] = 0.5
}
for i := range m * k {
    x *= 2
    d := math.Floor(x)
    x -= d
    j := i % m
    out[j] += d * w[j]
    w[j] /= 2
}
return out
```

::: example ex:pspace-split (Birden iki düzgün değişken)
$m = 2$, $k = 26$, $n = 100\,000$ çekim ve tohum $6$ ile $V$ ve $W$ değişkenlerinin ortalamaları $0.5002$ ve $0.4999$'dur. $V \le 1/2$ ve $W \le 1/2$ olan çekimlerin oranı $0.2489$'dur. Bağımsız düzgün değişkenlerde bu oran $1/4$ olurdu. $V$ ile $W$'nin örneklem korelasyonu $0.0003$'tür. Basamakların iki yarısı, iki bağımsız düzgün değişken gibi davranır.
:::

::: proof (@prop:pspace-quantile-sample önermesinde madde 2'nin ispatı)
$[0, 1)$ üzerinde $U(\omega) = \omega$ olsun ve ikili basamakları $d_1, d_2, \ldots$ olsun. Her $k \ge 1$, $n, j \ge 1$ olmak üzere tek bir biçimde $k = 2^{n-1}(2j - 1)$ olarak yazılır. $d_k$ basamağını $n$-inci oyuncuya, onun $j$-inci basamağı olarak dağıtın ve şunu koyun:
$$ U_n = \sum_{j=1}^{\infty} d_{2^{n-1}(2j - 1)} \, 2^{-j} . $$ {#eq:pspace-deal}
Her $U_n$, basamakların sonlu toplamlarının limitidir, bu yüzden bir rastgele değişkendir.

$n$ ve $\ell$ sabit olsun. $[0, 1)$ içinde uzunluğu $2^{-\ell}$ olan $I_1, \ldots, I_n$ dyadik aralıklarını alın. $\{ U_1 \in I_1, \ldots, U_n \in I_n \}$ olayı, ilk $n$ oyuncunun her birinin $\ell$ basamağını sabitler. Bunlar $n \ell$ farklı basamaktır, bu yüzden olayın olasılığı $2^{-n \ell} = \lambda(I_1) \cdots \lambda(I_n)$ olur. $I_1 \times \cdots \times I_n$ kutuları ve boş küme, $[0, 1)^n$'nin Borel kümelerini üreten bir π-sistemi oluşturur. Dolayısıyla @thm:pspace-law-unique gereğince $(U_1, \ldots, U_n)$ vektörünün dağılımı, $n$ düzgün dağılımın çarpımıdır. Bu, $U_1, \ldots, U_n$ değişkenlerinin bağımsız ve düzgün olduğunu söyler. $n$ keyfî olduğundan dizinin tamamı bağımsızdır (N6, @prop:fub-independent-sequences).

Şimdi $F_n$, $\mu_n$ dağılımının dağılım fonksiyonu olsun ve $X_n = F_n^{-1}(U_n)$ koyun. Madde 1 gereğince $X_n$ değişkeninin dağılımı $\mu_n$'dir. $X_n$ değişkenleri bağımsız $U_n$ değişkenlerinin fonksiyonlarıdır ve her biri yalnızca bir $U_n$'ye bağlıdır, bu yüzden bağımsızdırlar (P1, @prop:jd-functions-independent).
:::

Böylece Lebesgue ölçüsüyle donatılmış $[0, 1)$ uzayı, Bölüm 13'e kadar ihtiyaç duyacağımız bağımsız dağılımların her dizisini taşır. Bölüm 13'te Brown hareketi kontinuum kadar çok değişken ister. Bir program aynı işi rastgele bitlerden oluşan bir akışla yapar. Her iki durumda da uzay bir araçtır ve teoremler dağılımlar hakkındadır.

::: pitfall pit:pspace-split-precision (Bir kayan noktalı sayının yalnızca sonlu sayıda basamağı vardır)
Bir üreteç, $53$ rastgele ikili basamağı olan bir kayan noktalı sayı verir. $m$ oyuncu arasında bölüşülünce her biri $\lfloor 53/m \rfloor$ ya da $\lceil 53/m \rceil$ basamak alır, bu yüzden değerleri yaklaşık $2^{-53/m}$'nin katlarıdır. $m = 2$ için bu $2^{-26} \approx 1.5 \times 10^{-8}$'dir ve sorun olmaz. $m = 20$ için on üç oyuncu $3$ basamak, yedi oyuncu $2$ basamak alır, bu yüzden “düzgün” değişkenler yalnızca sekiz ya da dört değer alır. Çok sayıda bağımsız değişkene ihtiyaç duyan bir program her biri için yeni bir sayı çeker. @eq:pspace-deal ile verilen dağıtım bir ispattır, bir bilgisayar yöntemi değildir.
:::

::: check chk:pspace-quantile
1. @ex:pspace-heads-table örneğindeki tabloyu kullanarak $u = 0.5$ ve $u = 0.51$ için çekilen değeri bulun.
2. $[0, 1]$ üzerinde $F(x) = x^2$ olsun. $F^{-1}(u)$ değerini ve düzgün bir $U$ değişkenini dağılım fonksiyonu $F$ olan bir değişkene çeviren bir formülü bulun.
3. İki oyuncuya dağıtımda $W$, $U$ sayısının hangi basamaklarını alır? $U = 0.375$ için $V$ ve $W$ değerlerini bulun.
:::
