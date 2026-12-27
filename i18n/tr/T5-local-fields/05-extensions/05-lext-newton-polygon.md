---
title: "Newton çokgenleri"
source: content/T5-local-fields/05-extensions/05-lext-newton-polygon.md
source_hash: "133797f9"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$K$, değerlemesi $v$ olan Arşimetçi olmayan değerlemeli bir cisim olsun ve şunu alalım:
$$ g(x) = a_0 + a_1x + \dots + a_nx^n \in K[x] , \qquad a_0 \neq 0 , \quad a_n \neq 0 . $$ {#eq:lext-polynomial}
$g(x)$'in köklerinin büyüklükleri katsayılarının büyüklüklerinden okunabilir.

::: definition def:lext-newton-polygon (Newton çokgeni)
$a_i \neq 0$ olan $(i, v(a_i))$ noktalarının dışbükey örtüsünün alt sınırına, $g(x)$'in **Newton çokgeni** (Newton polygon) denir. Bu, bütün $i$'ler için $h(i) \leq v(a_i)$ olan, $[0, n]$ üzerindeki en büyük dışbükey $h$ fonksiyonunun grafiğidir. *Kenarları*, grafiğin maksimal doğru parçalarıdır. Bir kenarın bir *eğimi* ve bir *uzunluğu* vardır; uzunluk, kenarın yatay eksene izdüşümünün uzunluğudur.
:::

::: lean def:lext-newton-polygon
:::

Eğimler soldan sağa artar ve uzunlukların toplamı $n$'dir. Kenarların uç noktalarına *köşe* denir. Her köşe, $(i, v(a_i))$ noktalarından biridir.

::: theorem thm:lext-newton-polygon (Kenarlar ve kökler) {lean="none: the proof needs the slopes of the Newton polygon, which Mathlib does not have"}
$L$, $K$'nin, $g(x)$'in doğrusal çarpanların bir çarpımı olduğu ve $K$'ninkini genişleten bir mutlak değeri olan bir genişlemesi olsun. $g(x)$'in Newton çokgeninin eğimi $-m$ ve uzunluğu $l$ olan bir kenarı varsa $g(x)$'in $L$'deki köklerinden, katlılıklarıyla sayıldığında, tam olarak $l$ tanesinin değerlemesi $m$'dir. Bütün köklerin değerlemesi bu türdendir.
:::

::: proof
$a_n$'ye bölme çokgeni düşey yönde kaydırır ve $a_n = 1$ olduğunu varsayabiliriz. $\alpha_1, \dots, \alpha_n$, $v(\alpha_1) \leq \dots \leq v(\alpha_n)$ olan kökler olsun ve şunu koyalım:
$$ s_i = v(\alpha_1) + \dots + v(\alpha_i) , \qquad s_0 = 0 . $$
$a_{n - i}$ katsayısı, işaret farkıyla, $i$ tane farklı kökün bütün çarpımlarının toplamıdır. Böyle her çarpımın değerlemesi en az $s_i$'dir, dolayısıyla $v(a_{n - i}) \geq s_i$ olur. $i = n$ ya da $v(\alpha_i) < v(\alpha_{i + 1})$ ise tam olarak bir çarpımın değerlemesi $s_i$'dir ve ötekilerin hepsininki daha büyüktür. Demek ki o zaman $v(a_{n - i}) = s_i$ olur. Bu, $i = 0$ için de geçerlidir.

$h$, $[0, n]$ üzerinde $h(n - i) = s_i$ olan ve tam sayılar arasında doğrusal olan fonksiyon olsun. $n - i$ ile $n - i + 1$ arasındaki eğimi $-v(\alpha_i)$'dir. Bu eğimler soldan sağa artar, dolayısıyla $h$ dışbükeydir. Bütün $(i, v(a_i))$ noktaları $h$'nin grafiğinin üzerinde ya da yukarısındadır ve uçlarda ve eğimin değiştiği her noktada grafiğin üzerindedir. Demek ki $h$'nin grafiği Newton çokgenidir. $v(\alpha_i) = m$ olan $i$'lerin sayısı, eğimi $-m$ olan kenarın uzunluğudur.
:::

Teorem tam bir cisim gerektirmez. $K$ tam ise çokgen, $g(x)$'in $K$ üzerinde nasıl çarpanlarına ayrıldığını da söyler.

::: corollary cor:lext-slopes (Her eğim için bir çarpan) {lean="none: the proof needs the theorem on sides and roots, which this library has not stated yet"}
$K$ tam olsun ve $g(x)$'in çokgeninin kenarlarının eğimleri $-m_1, \dots, -m_r$ ve uzunlukları $l_1, \dots, l_r$ olsun. O zaman $l_j$ dereceli monik $g_j \in K[x]$ polinomlarıyla $g = a_n g_1 \cdots g_r$'dir ve $g_j(x)$'in bütün köklerinin değerlemesi $m_j$'dir. Özel olarak, indirgenemez bir polinomun çokgeninin yalnızca bir kenarı vardır.
:::

::: proof
$g(x)$'i $K$ üzerinde indirgenemez polinomlara ayırın. Bir indirgenemez çarpanın kökleri eşleniktir, dolayısıyla değerlemeleri aynıdır (@cor:lext-conjugates). $g_j(x)$, köklerinin değerlemesi $m_j$ olan monik indirgenemez çarpanların, katlılıklarıyla, çarpımı olsun. Teorem gereğince derecesi $l_j$'dir.
:::

::: example ex:lext-polygon-cubic (İki büyüklükte kökler)
$\mathbb{Q}_2$ üzerinde $g(x) = x^3 + 2x^2 + 2x + 8$ olsun. Noktalar $(0, 3)$, $(1, 1)$, $(2, 1)$ ve $(3, 0)$'dır. @fig:lext-newton-polygon içinde çokgenin köşeleri $(0, 3)$, $(1, 1)$ ve $(3, 0)$'dır ve $(2, 1)$ noktası onun yukarısındadır. Demek ki bir kökün değerlemesi $2$, iki kökün değerlemesi $\frac12$'dir. Sonuç gereğince birinci kök $\mathbb{Q}_2$'dedir. Öteki ikisi $\mathbb{Q}_2$ üzerinde bir kuadratik polinomun kökleridir. Bu polinom indirgenemezdir, çünkü $\mathbb{Q}_2$'nin hiçbir elemanının değerlemesi $\frac12$ değildir ve $e = 2$ olan bir genişleme verir.
:::

::: figure fig:lext-newton-polygon {fig=t5-lext-newton-polygon width=0.75}
$x^3 + 2x^2 + 2x + 8$'in $\mathbb{Q}_2$ üzerindeki Newton çokgeni. Eğimi $-2$ olan kenarın uzunluğu $1$'dir ve bu, değerlemesi $2$ olan bir kök içindir. Eğimi $-\frac12$ olan kenarın uzunluğu $2$'dir ve bu, değerlemesi $\frac12$ olan iki kök içindir. $(2, 1)$ noktası çokgenin yukarısındadır.
:::

::: pitfall pit:lext-one-side (Yalnız bir kenar, indirgenemez demek değildir)
$x^2 - 1$'in $\mathbb{Q}_p$ üzerindeki çokgeninin eğimi $0$ olan yalnız bir kenarı vardır ve polinom indirgenebilirdir. Çokgen, köklerin yalnızca değerlemelerini görür. Sıradaki önerme onların kalan sınıflarına da bakar.
:::

::: corollary cor:lext-product (Bir çarpımın çokgeni) {lean="none: the statement uses the sides of a Newton polygon, which Mathlib does not have"}
$g, h \in K[x]$ ve $g(0)h(0) \neq 0$ olsun. $g(x)h(x)$'in Newton çokgeninin kenarları, iki çokgenin, eğimlerine göre sıralanmış kenarlarıdır. Eğimi aynı olan iki kenar tek bir kenar olarak birleştirilir.
:::

::: proof
$K$'nin mutlak değeri, $g(x)h(x)$'in doğrusal çarpanların bir çarpımı olduğu bir $L$ cismine genişler: $K$'nin tamlamasının cebirsel kapanışını alın (@cor:lext-conjugates). $g(x)h(x)$'in kökleri, $g(x)$'in kökleri ve $h(x)$'in kökleridir. Teorem gereğince, eğimi $-m$ olan kenarın uzunluğu, değerlemesi $m$ olan köklerin sayısıdır ve bu sayılar toplanır.
:::

Bu, Dumas'nın teoremidir [@dumas1906]. Tam olmayan bir $K$ cismi üzerinde de geçerlidir, dolayısıyla bir $p$ asalıyla $\mathbb{Q}$ üzerinde de geçerlidir. Bir polinomun çarpanlara ayrılışının, onun çokgenini parçalara böldüğünü söyler. Her parçanın uç noktalarının koordinatları tam sayıdır. Demek ki uçları arasında koordinatları tam sayı olan nokta bulunmayan bir kenar bölünemez ve uzunluğu, onu kullanan bir çarpanın en küçük derecesidir. Birden çok asal kullanabiliriz.

::: example ex:lext-two-primes (İki asal birlikte)
$g(x) = x^5 + 6x^2 + 12x + 36$'nın $\mathbb{Q}$ üzerinde indirgenemez olduğunu gösteriyoruz.

- $p = 2$ için noktalar $(0, 2)$, $(1, 2)$, $(2, 1)$, $(5, 0)$'dır. Çokgenin eğimi $-\frac12$ ve uzunluğu $2$ olan bir kenarı ile eğimi $-\frac13$ ve uzunluğu $3$ olan bir kenarı vardır. İki kenar da bölünemez. Demek ki $g(x)$'in $\mathbb{Q}$ üzerindeki her çarpanının derecesi $2$, $3$ ya da $5$'tir.
- $p = 3$ için noktalar $(0, 2)$, $(1, 1)$, $(2, 1)$, $(5, 0)$'dır. Çokgenin eğimi $-1$ ve uzunluğu $1$ olan bir kenarı ile eğimi $-\frac14$ ve uzunluğu $4$ olan bir kenarı vardır. Demek ki $\mathbb{Q}$ üzerindeki her çarpanın derecesi $1$, $4$ ya da $5$'tir.

İki asal için birlikte olanaklı olan biricik derece $5$'tir. $\mathbb{Q}_2$ üzerinde ve $\mathbb{Q}_3$ üzerinde polinom, @cor:lext-slopes gereğince indirgenebilirdir. Demek ki iki asaldan hiçbiri öteki olmadan karar vermez.
:::

## Kalan polinomu

$K$'nin değerlemesi $v = v_K$ ile ayrık olsun ve $S$, eğimi $-m$, sol ucu $(i_0, v(a_{i_0}))$ ve uzunluğu $l$ olan bir kenar olsun. $m = \frac he$'yi, $e \geq 1$ ile, en sade biçimde yazıyoruz. $S$'nin, birinci koordinatı bir $i_0 + i$ tam sayısı ve yüksekliği bir tam sayı olan noktaları $e \mid i$ olanlardır, dolayısıyla $e \mid l$ olur. $S$'nin *kalan polinomu* şudur:
$$ r(y) = \sum_{j = 0}^{l/e} \overline{\pi^{jh - v(a_{i_0})}a_{i_0 + je}} \; y^j \in k[y] . $$ {#eq:lext-residual}
$\pi^{jh - v(a_{i_0})}a_{i_0 + je}$'nin sınıfı ancak ve ancak $a_{i_0 + je}$'nin noktası $S$ üzerinde ise $0$ değildir. Demek ki $r(y)$'nin derecesi $l/e$'dir ve $r(0) \neq 0$'dır.

::: proposition prop:lext-residual (Bir kenar üzerindeki kökler) {lean="none: the statement uses the sides of a Newton polygon, which Mathlib does not have"}
$K$ ayrık bir değerlemeyle tam olsun ve $\alpha_1, \dots, \alpha_l$, $g(x)$'in değerlemesi $m = \frac he$ olan kökleri olsun. $\beta_i \in \bar k$, $\alpha_i^e/\pi^h$'nin $\bar K$'nin kalan sınıfı cismindeki sınıfı olsun.

1. Bir $c \in k^\times$ sabitiyle $\prod_{i = 1}^{l}(y - \beta_i) = c\,r(y)^e$'dir.
2. $r_1(y)$, $r(y)$'nin, $r(y)$'yi yalnızca bir kez bölen $d$ dereceli indirgenemez bir çarpanı olsun. O zaman $\beta_i$'nin $r_1(y)$'nin bir kökü olduğu $ed$ tane $\alpha_i$ kökü, $g(x)$'in $K$ üzerindeki tek bir indirgenemez çarpanının kökleridir. Bu çarpan $K$'nin, dallanma indeksi $e$ ve kalan sınıfı derecesi $d$ olan bir genişlemesini verir.
:::

::: proof
1. $\rho^e = \pi^h$ olan bir $\rho \in \bar K$ alalım, dolayısıyla $v(\rho) = m$ olur. $g(\rho z)$'de $z^{i_0 + i}$'nin katsayısı $a_{i_0 + i}\rho^{i_0 + i}$'dir. Değerlemesi $v(a_{i_0 + i}) + (i_0 + i)m$'dir. Bu en az $M = v(a_{i_0}) + i_0m$'dir ve eşitlik ancak ve ancak $S$ üzerindeki noktalar için geçerlidir. Demek ki $g(\rho z)$'yi $a_{i_0}\rho^{i_0}$'a bölüp indirgiyor ve şunu elde ediyoruz:
$$ z^{i_0} \cdot c_1 \cdot r(z^e) , \qquad c_1 \in k^\times , $$
çünkü $\rho^{je} = \pi^{jh}$'dir. Bu polinomun $0$ olmayan kökleri, katlılıklarıyla, $\alpha_1/\rho, \dots, \alpha_l/\rho$'nun sınıflarıdır. Gerçekten de $g(\rho z)$, bir sabit ile, $g(x)$'in her $\alpha$ kökü için bir çarpanı olan bir çarpımın çarpımıdır. $v(\alpha) \geq m$ ise $z - \alpha/\rho$ çarpanını, $v(\alpha) < m$ ise $1 - z\rho/\alpha$ çarpanını alıyoruz. $v(\alpha) > m$ için çarpanın indirgemesi $z$'dir, $v(\alpha) < m$ için ise $1$'dir. $\alpha_i/\rho$'nun sınıfının $e$-inci kuvveti $\beta_i$'dir. $r(y) = c_2\prod_j(y - \gamma_j)$ ise $r(z^e) = c_2\prod_j(z^e - \gamma_j)$'dir. Her $j$ için $z^e - \gamma_j$'nin $e$ kökünün $e$-inci kuvveti $\gamma_j$'dir. Demek ki her $\gamma_j$, $\beta_i$'ler arasında $e$ kez ortaya çıkar.
2. 1\. madde gereğince, katlılıklarıyla sayıldığında, böyle $ed$ kök vardır. $\bar K$'nin $K$ üzerindeki bir otomorfizması bir $\alpha_i$ kökünün değerlemesini korur ve $\beta_i$ sınıfını $k$ üzerindeki bir otomorfizmayla değiştirir. Demek ki $g(x)$'in bir indirgenemez çarpanının bir kökü $r_1(y)$'ye aitse bütün kökleri aittir. $\alpha$, bu $ed$ kökten biri ve $E = K(\alpha)$ olsun. $E$'nin değer grubu, $\gcd(h, e) = 1$ olmak üzere $\frac he$'yi içerir, dolayısıyla $e$, $e(E/K)$'yi böler. $E$'nin kalan sınıfı cismi $r_1(y)$'nin bir kökünü içerir, dolayısıyla $d$, $f(E/K)$'yi böler. Dolayısıyla $[E : K] \geq ed$'dir. $\alpha$'nın minimal polinomunun kökleri en çok kümemizin $ed$ köküdür, dolayısıyla $[E : K] = ed$, $e(E/K) = e$ ve $f(E/K) = d$ olur.
:::

$e = 1$ ve $h = 0$ ise 2. madde, $\bar g(x)$'in basit bir çarpanı için Hensel lemmasıdır. Kalan polinomu bunu öteki kenarlara genişletir. Ore bu polinomları 1928'de bir sayı cisminde $p$'nin üstündeki asalları bulmak için kullandı [@ore1928].

::: example ex:lext-three-slopes (Üç eğim)
$\mathbb{Q}_2$ üzerinde $g(x) = x^5 + x^4 + x^3 + 2x + 16$ olsun. @fig:lext-slopes, köşeleri $(0, 4)$, $(1, 1)$, $(3, 0)$, $(5, 0)$ olan çokgeni gösterir. Kalan polinomları $1 + y$, $1 + y$ ve $1 + y + y^2$'dir ve üçü de $\mathbb{F}_2$ üzerinde indirgenemezdir. Demek ki indirgenemez çarpanlarla $g = g_1g_2g_3$'tür.

- $g_1(x)$ çarpanının derecesi $1$'dir ve $\mathbb{Q}_2$'de değerlemesi $3$ olan bir kökü vardır.
- $g_2(x)$ çarpanının derecesi $2$'dir ve $e = 2$ ve $f = 1$ olan bir cisim verir.
- $g_3(x)$ çarpanının derecesi $2$'dir ve $e = 1$ ve $f = 2$ olan bir cisim verir.
:::

::: figure fig:lext-slopes {fig=t5-lext-slopes width=0.95}
$x^5 + x^4 + x^3 + 2x + 16$'nın $\mathbb{Q}_2$ üzerindeki Newton çokgeni. Üç kenarın eğimleri $-3$, $-\frac12$ ve $0$, uzunlukları $1$, $2$ ve $2$'dir. Her kenar $\mathbb{Q}_2$ üzerindeki tek bir indirgenemez çarpana aittir ve tablo, o çarpanın cisminin $e$ ve $f$'sini verir.
:::

Çokgen hızlı hesaplanır, çünkü noktalar birinci koordinatlarının sırasıyla gelir.

::: algorithm alg:lext-newton-polygon (Newton çokgeni)
Girdi: $g(0) \neq 0$ olan bir $g \in \mathbb{Z}[x]$ polinomu ve bir $p$ asalı. Çıktı: $g(x)$'in $\mathbb{Q}_p$ üzerindeki Newton çokgeninin, soldan sağa, kenarları.

1. $a_i \neq 0$ olan $(i, v_p(a_i))$ noktalarını soldan sağa alın ve bir nokta listesi tutun; bu liste, o ana kadar görülen noktaların çokgeninin köşeleridir.
2. Yeni bir $c$ noktası için $a$, $b$ listenin son iki noktası olsun. $b$, $a$'dan $c$'ye giden doğru parçasının aşağısında olmadığı sürece $b$'yi listeden çıkarın. Sonra $c$'yi sona ekleyin.
3. Listede birbirini izleyen iki nokta bir kenarın uçlarıdır.

```go file=examples/T5/newton/newton.go region=polygon
// Polygon returns the sides of the Newton polygon of g over Q_p, from left to
// right. The coefficient of x^i is g[i], and the first and the last are not 0.
func Polygon(g []*big.Int, p int64) []Side {
    type point struct{ i, v int }
    var hull []point
    for i, a := range g {
        if a.Sign() == 0 {
            continue
        }
        c := point{i, Valuation(a, p)}
        for len(hull) >= 2 {
            a, b := hull[len(hull)-2], hull[len(hull)-1]
            if (b.v-a.v)*(c.i-a.i) < (c.v-a.v)*(b.i-a.i) {
                break // b is below the segment from a to c
            }
            hull = hull[:len(hull)-1]
        }
        hull = append(hull, c)
    }
    var sides []Side
    for j := 1; j < len(hull); j++ {
        a, b := hull[j-1], hull[j]
        d := gcd(a.v-b.v, b.i-a.i)
        sides = append(sides, Side{a.i, a.v, b.i - a.i, (a.v - b.v) / d, (b.i - a.i) / d})
    }
    return sides
}
```
:::

Her nokta listeye bir kez girer ve listeden en çok bir kez çıkar. Demek ki algoritma, değerlemeler bilindikten sonra, en çok $2(n + 1)$ karşılaştırma yapar. 2\. adımdaki test iki eğimi karşılaştırır ve yalnızca tam sayılar kullanır.

::: check chk:lext-newton-polygon
1. $x^4 + 2x^3 + 4x + 4$'ün $\mathbb{Q}_2$ üzerindeki köklerinin değerlemelerini bulun.
2. $g(x) = x^n + \dots + a_0$'ın katsayıları $\mathcal{O}_K$'de olsun, değerleme $v = v_K$ ayrık olsun ve $v(a_0) = 1$ olsun. Çokgenin, eğimi $-\frac1n$ olan yalnız bir kenarı tek bir durumda vardır. Hangi durumda?
3. $x^2 - 5$'in $\mathbb{Q}_2$ üzerindeki biricik kenarı için kalan polinomunu bulun. @prop:lext-residual ne söyler ve $x = 2z + 1$ yerine koymasından sonra ne söyler?
:::
