---
title: Hesaplama
source: content/N20-geometric-measure-theory/09-federer-fleming/09-fefl-computing.md
source_hash: "4b08fe60"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir bilgisayar, bir ızgara üzerinde en küçük kütleyi arayabilir. Koboyut $1$ olduğunda problem bir doğrusal programdır ve çözümlerinden en az birinin katlılıkları tam sayıdır. Bu programın duali bir kalibrasyondur.

$\mathbb{R}^{m+1}$ içinde, yüzleri $e$ olan $s$ birim küplerine bölünmüş bir kutu alın. Bir zincir, her yüz için bir sayıdır. $D$, her yüz için bir satırı ve her küp için bir sütunu olan matris olsun. $e$ yüzü $s$ küpünün sınırına aitse yönlendirmenin işaretiyle $D_{es} = \pm 1$, aksi hâlde $0$ koyarız. $c$, sayıları tam sayı olan bir zincir olsun. Kutuda aynı sınıra sahip zincirler, $y$ küpler üzerinde bir vektör olmak üzere, $c + Dy$ zincirleridir.

::: proposition prop:fefl-grid (Izgara üzerinde en küçük kütle) {lean="none: a statement about our grid chains, and the Go tests check it"}
1. $w$, $|w_e| \le 1$ ve $D^{\mathsf T} w = 0$ koşullarını sağlayan bir zincirse, her gerçek $y$ için $\sum_e |(c + Dy)_e| \ge \sum_e w_e c_e$ olur.
2. $\sum_e |(c + Dy)_e|$ toplamının gerçek $y$'ler üzerindeki en küçük değeri, elemanları tam sayı olan bir $y$ ile alınır.
:::

::: proof
1. Sol taraf en az $\sum_e w_e (c + Dy)_e = \sum_e w_e c_e + \sum_s (D^{\mathsf T} w)_s \, y_s$ kadardır ve son toplam $0$'dır.

2. Fonksiyon parçalı doğrusaldır ve alttan sınırlıdır, bu yüzden bir gerçek $y$'de minimumu vardır. $t \in [0, 1)$ için $y^t_s$, en çok $y_s + t$ olan en büyük tam sayı olsun. Her yüz en çok iki küpte bulunur ve iki küpte bulunduğunda işaretleri terstir. Böylece $(c + Dy)_e = \pm (a - b)$ olur; burada $a = y_s \pm c_e$ ve $b = y_{s'}$ ya da $b = 0$'dır. $c_e$ tam sayı olduğu için $(c + Dy^t)_e = \pm (a^t - b^t)$ olur. Bütün $t$'ler için bu fark aynı işarete sahiptir ya da $0$'dır ve $t$ üzerinden ortalaması $\pm (a - b)$'dir. Böylece $c + Dy^t$ zincirlerinin kütlelerinin $t$ üzerinden ortalaması, $c + Dy$ zincirinin kütlesidir. Dolayısıyla en az bir $y^t$, $y$ kadar iyidir.
:::

$w$ formu ızgara üzerinde bir kalibrasyondur. $D^{\mathsf T} w = 0$ koşulu formun kapalı olduğunu söyler, $|w_e| \le 1$ ise kokütlesidir. Madde 2'de $D$'nin her satırında en çok bir tane $1$ elemanı ve en çok bir tane $-1$ elemanı vardır. Böyle bir matris *tümüyle unimodülerdir*: her kare bloğun determinantı $0$ ya da $\pm 1$'dir (@exr:fefl-unimodular).

::: algorithm alg:fefl-lp (Doğrusal programla en küçük kütle)
Girdi: $D$ ve tam sayılı bir $c$ zinciri. Çıktı: en küçük kütleli bir $c + Dy$ zinciri ve bunu ispatlayan bir $w$ formu.

1. $p, q \ge 0$ vektörleriyle $c + Dy = p - q$ yazın. Amaç, en küçük $\sum_e (p_e + q_e)$ değeridir.
2. $y = 0$ ile başlayın; burada $p$ ve $q$, $c$'nin pozitif ve negatif kısımlarıdır. Bu, programın bir köşesidir.
3. Değeri $0$ olan bir değişkenin fiyatı negatif olduğu sürece, başka bir değişken $0$ olana kadar onu büyütün ve ikisini değiş tokuş edin. Bütün adaylar arasından ilkini alın.
4. $p - q$ zincirini ve $w_e = 1 - \text{şunun fiyatı: } p_e$ formunu döndürün.
:::

Sonunda $p_e$'nin fiyatı $1 - w_e$ ve $q_e$'nin fiyatı $1 + w_e$ negatif değildir, $y_s$'nin fiyatı $(D^{\mathsf T} w)_s$ ise $0$'dır. Böylece $w$, madde 1'i eşitlikle sağlar. Adım 3'teki kural Bland'e aittir ve sonsuz bir döngüyü önler. Program kesin kesirlerle hesap yapar:

```go file=examples/N20/plateau/plateau.go region=simplex
// Simplex improves a corner of the program until no price is negative. The
// table t has one row for each equation and a last row for the prices. Its
// last column holds the values of the variables in base.
func Simplex(t [][]*big.Rat, base []int) {
    prices, last := t[len(base)], len(t[0])-1
    for {
        in := 0
        for in < last && prices[in].Sign() >= 0 {
            in++
        }
        if in == last {
            return
        }
        out := -1
        best := new(big.Rat)
        for i := range base {
            if t[i][in].Sign() <= 0 {
                continue
            }
            q := new(big.Rat).Quo(t[i][last], t[i][in])
            if out < 0 || q.Cmp(best) < 0 || q.Cmp(best) == 0 && base[i] < base[out] {
                out, best = i, q
            }
        }
        pivot(t, out, in)
        base[out] = in
    }
}
```

::: example ex:fefl-grid-values (Izgaralar üzerinde değerler)
Kenarı $2$ olan, kapağı çıkarılmış ve alanı $20$ olan küpü alın. Program, alanı $4$ olan kapağı döndürür. Kenarı $3$ olan ve aralarındaki uzaklık $h$ olan iki paralel kare için tüpün alanı $12h$, iki karenin alanı $18$'dir. Program $h = 1, 2, 3$ için $12, 18, 18$ değerlerini bulur. Düzlemde $(0, 0)$ noktasından $(3, 4)$ noktasına giden $c$ için $7$ bulur.
:::

::: pitfall pit:fefl-grid (Izgaranın kendi kütlesi vardır)
$(0, 0)$ noktasından $(3, 4)$ noktasına giden doğru parçasının uzunluğu $5$'tir ve ızgaradaki $7$ değeri daha ince ızgaralarda iyileşmez. Program, Plateau problemini eğik parçaların daha pahalı olduğu başka bir alan için çözer. Izgara üzerindeki değer, en küçük kütle için yalnızca bir üst sınırdır.
:::

Bir yüz iki hücrede eşit işaretlerle bulunuyorsa, tam sayılı çözümler var olmayabilir. Köşeleri $5$ modülüne göre $i, i+1, i+2$ olan beş üçgeni alın. Bunlar bir Möbius şeridi oluşturur. $c$, $i$'den $i + 1$'e giden beş ayrıttan geçen kapalı yol olsun ve her ayrıtın maliyeti $1$ olsun. O zaman bütün üçgenler için $y_s = -\frac12$ almak, şeridin sınırını $\frac12$ katlılığıyla ve $\frac52$ kütlesiyle verir. En iyi tam sayılı zincirin kütlesi $3$'tür. $D$'nin beş iç ayrıta karşılık gelen bloğunun determinantı $2$'dir. Koboyut $2$ ya da daha büyük olduğunda bir yüz birçok hücrede bulunabilir ve madde 2'nin ispatı aynı biçimde başarısız olur.

::: check chk:fefl-computing
1. Kenarı $3$ olan, aralarındaki uzaklık $h = 3$ olan ve ters yönlendirilmiş iki kare için $18$ değerini ispatlayan bir $w$ formu verin. Değerleri kesir olabilir.
2. $c \ge 0$ ise adım 2'deki $p$, $q$ ve toplam nedir?
3. Beş üçgenden oluşan şeritte, tam sayılı bir $y$ için $c + Dy$ olan üç ayrıtlı bir kapalı yol bulun.
:::
