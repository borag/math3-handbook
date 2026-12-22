---
title: Bir bölüntünün hücreleri üzerinde ortalamalar
source: content/P3-probability-theory/09-conditional-expectations/01-cexp-partition.md
source_hash: "8bd39d34"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Sonlu bir uzayda koşullu beklenen değer, ortalamalardan oluşan bir tablodur. Bu kısımda bu tür tabloları hesaplıyor, onları tanımlayan özelliği çıkarıyor ve N6'daki genel tanımı hatırlıyoruz.

## Bir zar ve iki bölüntü

Hilesiz bir zar atın ve $X$ gelen sayı olsun. Böylece $\Omega = \{1, \ldots, 6\}$ olur ve her sonucun olasılığı $\frac16$'dir. Bir arkadaşınız size yalnızca $X$'in tek mi çift mi olduğunu söylüyor. $\{1, 3, 5\}$ hücresinde $X$'in ortalaması $3$, $\{2, 4, 6\}$ hücresinde $4$'tür. Şunu yazın:
$$ Y(\omega) = \begin{cases} 3 , & \omega \text{ tek} , \\ 4 , & \omega \text{ çift} . \end{cases} $$
Arkadaşınız bunun yerine $X \le 2$ olup olmadığını söylerse hücreler $\{1, 2\}$ ve $\{3, 4, 5, 6\}$ olur, ortalamalar ise $1.5$ ve $4.5$'tir. Her iki durumda da tahmin, her hücrede sabit olan bir rastgele değişkendir. Bu tahmin, ortalama kare anlamında her hücredeki en iyi sabittir, çünkü $c$ ortalama olduğunda $\sum_i (x_i - c)^2$ en küçük değerini alır.

$\mathcal{G}$, hücrelerin birleşimlerinden oluşan σ-cebir olsun. O zaman $Y$, $\mathcal{G}$-ölçülebilirdir ve her $G \in \mathcal{G}$ için
$$ \mathbb{E}[X \mathbf{1}_G] = \mathbb{E}[Y \mathbf{1}_G] . $$ {#eq:cexp-defining}
$G = \{1, 3, 5\}$ hücresi için iki taraf da $\frac16 (1 + 3 + 5) = \frac96$ eder; hücrelerin bir birleşiminde ise iki taraf hücreler üzerinden toplanır. Yanlış tahmin olan $Y$, diğer bölüntü için @eq:cexp-defining koşulunu sağlamaz: $G = \{1, 2\}$ için sol taraf $\frac12$, sağ taraf $\frac76$'dir.

::: proposition prop:cexp-partition (Bir bölüntü üzerinde koşullu beklenen değer)
$B_1, B_2, \ldots$, $\Omega$'nın $\mathbb{P}(B_i) > 0$ olan olaylara sonlu ya da sayılabilir bir bölüntüsü olsun ve $\mathcal{G}$, $B_i$'lerin bütün birleşimlerinden oluşan σ-cebir olsun. İntegrallenebilir $X$ için şunu yazın:
$$ Y = \sum_i \frac{\mathbb{E}[X \mathbf{1}_{B_i}]}{\mathbb{P}(B_i)} \, \mathbf{1}_{B_i} . $$
O zaman $Y$, $\mathcal{G}$-ölçülebilir ve integrallenebilirdir ve @eq:cexp-defining koşulunu sağlar. @eq:cexp-defining koşulunu sağlayan $\mathcal{G}$-ölçülebilir bir $Y'$ değişkeni her yerde $Y$'ye eşittir.
:::

::: proof
$\mathcal{G}$-ölçülebilir bir değişken her $B_i$ üzerinde sabittir. Aksi hâlde uygun bir $c$ için $\{Y' \le c\}$ bir hücreyi bölerdi. Demek ki $Y'$, $B_i$ üzerinde bir $y_i$ değeri alır ve $G = B_i$ için @eq:cexp-defining koşulu $y_i \mathbb{P}(B_i) = \mathbb{E}[X \mathbf{1}_{B_i}]$ verir. Bu, $y_i$'yi belirler, dolayısıyla $Y' = Y$ olur. Tersine, $Y$ her hücre için @eq:cexp-defining koşulunu sağlar. $G = \bigcup_{i \in I} B_i$ birleşimi için de @eq:cexp-defining koşulunun iki tarafı $i \in I$ üzerinden toplamlardır. $X$ için toplam mutlak yakınsaktır, çünkü monoton yakınsaklık gereğince $\sum_i \mathbb{E}[\lvert X \rvert \mathbf{1}_{B_i}] = \mathbb{E}\lvert X \rvert$ olur. O zaman $Y$ için toplam da mutlak yakınsaktır. Özellikle $\mathbb{E}\lvert Y \rvert \le \sum_i \lvert \mathbb{E}[X \mathbf{1}_{B_i}] \rvert \le \mathbb{E}\lvert X \rvert$ olur.
:::

@alg:cexp-partition sonlu bir uzayda $Y$'yi hesaplar ve bir adayın @eq:cexp-defining koşulundan ne kadar uzak olduğunu ölçer. $\{1, 2\}, \{3, 4\}, \{5, 6\}$ bölüntüsüyle ortalamalar $1.5$, $3.5$ ve $5.5$ olur. Daha kaba olan $\{1, 2\}, \{3, 4, 5, 6\}$ bölüntüsü iki hücreyi birleştirir ve $3.5$ ile $5.5$'in ortalaması yukarıdaki gibi $4.5$'tir. İki adımda ortalama almak, tek seferde ortalama almakla aynı sonucu verir. Bu, paketin testlerinin kontrol ettiği kule kuralıdır.

::: algorithm alg:cexp-partition (Bir bölüntüye göre koşullu beklenen değer)
```go file=examples/P3/condexp/condexp.go region=partition
// CondExp returns E[X | G] on a finite probability space. The outcome i has
// the probability p[i] and the value x[i], and lies in the cell cell[i] of the
// partition that generates G. The result has one value for each outcome: the
// average of X on its cell, weighted by p. Cells of probability 0 get 0.
func CondExp(p, x []float64, cell []int) []float64 {
    mass := map[int]float64{}
    sum := map[int]float64{}
    for i := range p {
        mass[cell[i]] += p[i]
        sum[cell[i]] += p[i] * x[i]
    }
    out := make([]float64, len(p))
    for i := range p {
        if m := mass[cell[i]]; m > 0 {
            out[i] = sum[cell[i]] / m
        }
    }
    return out
}

// Defect returns the largest value of |E[X 1_C] - E[Y 1_C]| over the cells C
// of the partition. It is 0 exactly when Y satisfies the defining property of
// E[X | G] on the generating sets of G.
func Defect(p, x, y []float64, cell []int) float64 {
    d := map[int]float64{}
    for i := range p {
        d[cell[i]] += p[i] * (x[i] - y[i])
    }
    worst := 0.0
    for _, v := range d {
        worst = math.Max(worst, math.Abs(v))
    }
    return worst
}

// Refines reports whether each cell of fine lies inside one cell of coarse,
// that is, whether the σ-algebra of coarse is contained in that of fine.
func Refines(fine, coarse []int) bool {
    of := map[int]int{}
    for i := range fine {
        if c, ok := of[fine[i]]; ok && c != coarse[i] {
            return false
        }
        of[fine[i]] = coarse[i]
    }
    return true
}
```
:::

Açılıştaki örnekte hücreler, her birinin olasılığı $2^{-k}$ olan, uzunluğu $2^{-k}$ olan dyadik aralıklardır. $F$, $X$'in bir ters türeviyse $[a, b)$ üzerindeki ortalama $(F(b) - F(a))/(b - a)$'dır. $k = 1$ için sinüsün her yarıda ortalaması $0$'dır ve ortalamalar $\frac14$ ile $\frac34$'tür. $k = 2$ için bunlar $0.4433$, $0.0567$, $0.9433$ ve $0.5567$'dir. @fig:cexp-opening, $k = 1, 3, 5$ durumlarını çizer.

## Genel tanım

$\mathcal{G}$'nin hücreleri olmadığında da @eq:cexp-defining anlamlıdır ve N6 bunu tanım olarak alır.

Hatırlayalım (N6, @def:radn-conditional, @thm:radn-conditional-exists, @prop:radn-tower). $(\Omega, \mathcal{F}, \mathbb{P})$ bir olasılık uzayı, $\mathcal{G} \subseteq \mathcal{F}$ bir σ-cebir ve $X$ integrallenebilir olsun. $X$'in $\mathcal{G}$'ye göre koşullu beklenen değeri, her $G \in \mathcal{G}$ için @eq:cexp-defining koşulunu sağlayan, $\mathcal{G}$-ölçülebilir ve integrallenebilir bir $Y$ değişkenidir. Böyle bir değişken vardır ve bunlardan herhangi ikisi hemen hemen kesin olarak eşittir. $Y = \mathbb{E}[X \mid \mathcal{G}]$ yazarız. $\mathcal{H} \subseteq \mathcal{G}$ ise $\mathbb{E}\big[\mathbb{E}[X \mid \mathcal{G}] \bigm| \mathcal{H}\big] = \mathbb{E}[X \mid \mathcal{H}]$ olur ve $X$, $\mathcal{G}$-ölçülebilirse $\mathbb{E}[X \mid \mathcal{G}] = X$ olur.

Bir olasılık sonludur, dolayısıyla N6'daki σ-sonluluk koşulu burada her zaman sağlanır. Bu özelliklere sahip her $Y$, $\mathbb{E}[X \mid \mathcal{G}]$'nin bir sürümüdür. Koşullu beklenen değerler hakkındaki önermeler hemen hemen kesin olarak geçerlidir ve “hemen hemen kesin olarak” sözlerini çoğu zaman yazmayız.

$\mathcal{G}$ σ-cebiri bilgidir. Bir $G$ olayı, bilgiden $G$'nin gerçekleşip gerçekleşmediğini bildiğinizde $\mathcal{G}$ içindedir. $\mathbb{E}[X \mid \mathcal{G}]$ değişkeni yalnızca bu bilgiyi kullanan bir tahmindir ve @eq:cexp-defining, bu tahminin gözlemleyebileceğiniz her olayda ortalama olarak doğru olduğunu söyler.

Bir rastgele eleman $Z$ için $\mathbb{E}[X \mid Z] = \mathbb{E}[X \mid \sigma(Z)]$ yazarız ve $\sigma(Z)$, @def:pspace-generated içindeki gibidir. Doob-Dynkin lemması (@thm:pspace-doob-dynkin) gereğince $\sigma(Z)$-ölçülebilir bir değişken, ölçülebilir bir $g$ için $g(Z)$'dir ve $\sigma(Z)$'nin olayları $\{Z \in B\}$ olaylarıdır. Dolayısıyla gerçek değerli bir $Z$ için bu tanım P1'deki tanımdır (@def:ce-general) ve $g(z)$, $\mathbb{E}[X \mid Z = z]$'nin bir sürümüdür. P1 bunu toplamlarla ve yoğunluklarla hesapladı. Yalnızca bilgi önemlidir: $\mathbb{E}[X \mid Z] = \mathbb{E}[X \mid 2Z + 1]$, çünkü $Z$ ve $2Z + 1$ aynı σ-cebiri üretir.

::: check chk:cexp-partition
1. Zar için $\{1, 3, 5\}, \{2, 4, 6\}$ bölüntüsünde $\mathbb{E}[X^2 \mid \mathcal{G}]$ değerini bulun.
2. Açılıştaki örnekte $\mathbb{E}[\omega \mid \mathcal{G}_k]$ değerini bulun. Burada $\mathcal{G}_k$, uzunluğu $2^{-k}$ olan dyadik aralıkların σ-cebiridir.
3. $Z$, hilesiz bir madenî paranın iki atışındaki tura sayısı ve $X$ ilk atış olsun. $\mathbb{E}[X \mid Z]$ değerini bulun.
:::
