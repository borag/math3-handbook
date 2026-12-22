---
title: Denk metrikler
source: content/N3-real-analysis/02-open-closed/06-mtop-equivalent.md
source_hash: "2bee80ff"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir uzayın açık kümeleri ve yakınsak dizileri metriğe yalnızca yuvarlar aracılığıyla bağlıdır ve farklı metrikler aynı açık kümeleri verebilir. Düzlemde $d_1$, $d_2$ ve $d_\infty$ farklı yuvarlar verir, ama bir metriğin her yuvarı, öbür metriklerin her birinin aynı merkezli bir yuvarını içerir (@fig:mtop-equivalent-balls).

::: definition def:mtop-equivalent-metrics (Denk metrikler)
Bir $X$ kümesi üzerindeki $d$ ve $d'$ metrikleri aynı açık kümeleri veriyorsa bunlara **denk metrikler** (equivalent metrics) denir.
:::

::: lean def:mtop-equivalent-metrics
:::

::: proposition prop:mtop-equivalent-same-open (Denk metrikler için testler)
$X$ üzerindeki $d$ ve $d'$ metrikleri için şunlar birbirine denktir:

1. $d$ ve $d'$ denktir;
2. her $x \in X$ ve $r > 0$ için $B_{d'}(x, s) \subseteq B_d(x, r)$ olacak bir $s > 0$ vardır ve $d$ ile $d'$ yer değiştirdiğinde de aynısı geçerlidir;
3. $d$ ve $d'$ aynı yakınsak dizileri aynı limitlerle verir.

Özel olarak, @eq:ms-comparable içindeki gibi $a\, d \le d' \le b\, d$ olacak $a, b > 0$ sabitleri varsa $d$ ve $d'$ denktir.
:::

::: proof
1'den 2'ye: $B_d(x, r)$ yuvarı $d$ için açıktır (@prop:mtop-ball-open), bu yüzden $d'$ için de açıktır ve bir $B_{d'}(x, s)$ yuvarı içerir. Öbür yarı aynıdır.

2'den 1'e: $U$, $d$ için açık olsun ve $x \in U$ olsun. Bir $B_d(x, r)$ yuvarı $U$ içindedir ve 2'ye göre bir $B_{d'}(x, s)$ yuvarı $B_d(x, r)$ içindedir. Böylece $U$, $d'$ için açıktır ve karşıtı da aynı biçimde gösterilir.

2'den 3'e: $d'(x_n, x) \to 0$ olsun ve $r > 0$ olsun. $s$'yi 2'deki gibi seçin. Büyük $n$ için $x_n$ noktası $B_{d'}(x, s)$ içinde, dolayısıyla $B_d(x, r)$ içindedir ve böylece $d(x_n, x) \to 0$ olur.

3'ten 2'ye: 2'nin bir $x$ ve $r$ için bozulduğunu varsayın; diyelim ki hiçbir $B_{d'}(x, s)$ yuvarı $B_d(x, r)$ içinde değildir. Her $n$ için $d(x_n, x) \ge r$ olacak biçimde $x_n \in B_{d'}(x, 1/n)$ seçin. O zaman $d'$ için $x_n \to x$ olur, $d$ için olmaz. Bu, 3 ile çelişir.

Son iddia için $B_{d'}(x, a r) \subseteq B_d(x, r)$ ve $B_d(x, r/b) \subseteq B_{d'}(x, r)$ olduğundan 2 sağlanır.
:::

::: lean prop:mtop-equivalent-same-open
:::

::: figure fig:mtop-equivalent-balls {fig=n3-mtop-equivalent-balls width=0.5}
Orijin çevresinde $d_1$ (bir eşkenar dörtgen), $d_2$ (bir daire) ve $d_\infty$ (bir kare) için yarıçapı 1 olan yuvarlar. Eşkenar dörtgen dairenin içinde, daire karenin içindedir. Yarı kenarı $\tfrac12$ olan bir kare eşkenar dörtgenin içine sığar, bu yüzden bir metriğin her yuvarı öbür metriklerin her birinden bir yuvar içerir.
:::

::: example ex:mtop-equivalent-examples (Denk metrikler)
1. $\mathbb{R}^n$ üzerinde $d_1$, $d_2$ ve $d_\infty$ metrikleri denktir, çünkü $d_\infty \le d_2 \le d_1 \le n\, d_\infty$. Bu yüzden “$\mathbb{R}^n$'nin açık kümesi” ifadesi üçü için de tek bir anlama gelir.
2. Her $d$ metriği için @exr:ms-truncated-metric içindeki $d' = \min(d, 1)$ ve $d'' = d/(1 + d)$ metrikleri $d$'ye denktir. $d'$ için yarıçapı $r \le 1$ olan yuvarlar $d$'nin yuvarlarıdır ve önermenin 2. maddesi yalnızca küçük yarıçaplara ihtiyaç duyar. $d''$ için yarıçapı $r < 1$ olan yuvar, yarıçapı $r/(1 - r)$ olan $d$ yuvarıdır. $\mathbb{R}$ üzerinde bu metrikler sınırlıdır, $d$ ise sınırlı değildir; bu yüzden hiçbir $d \le b\, d'$ eşitsizliği geçerli olmaz. Denk metrikler karşılaştırılabilir olmak zorunda değildir.
3. $\mathbb{R}$ üzerinde olağan metrik ile ayrık metrik denk değildir: $\{0\}$ kümesi ayrık metrik için açıktır, olağan metrik için açık değildir. $1/n$ dizisi olağan metrik için 0'a yakınsar, ayrık metrik için limiti yoktur.
4. $C[0, 1]$ üzerinde $d_1$ ve $d_\infty$ metrikleri denk değildir. $x^n$ fonksiyonları $d_1$ için $0$'a yakınsar, $d_\infty$ için yakınsamaz (@eq:ms-l1-uniform). @ex:mtop-closed-depends içindeki $F$ kümesi biri için kapalı, öbürü için kapalı değildir.
:::

Denk metrikler açık kümeleri, kapalı kümeleri, kapanışları, yoğun kümeleri ve yakınsak dizileri paylaşır, çünkü bunların her biri açık kümelerden tanımlanır. Örnekteki 2. maddenin gösterdiği gibi sınırlı kümeleri paylaşmak zorunda değildirler. Bölüm 3, Cauchy dizilerini de paylaşmak zorunda olmadıklarını gösterir. Yalnızca açık kümelere bağlı bir özellik topolojik bir özelliktir ve G1 açık kümeleri başlangıç noktası yapar. @eq:ms-comparable içindeki karşılaştırılabilir metrikler daha fazlasını paylaşır: sınırlı kümeleri ve Cauchy dizilerini.

## Bir metriği bilgisayarla test etmek

Bir bilgisayar bir fonksiyonun metrik olduğunu ispatlayamaz, ama bir kuralın bozulduğu noktaları arayabilir. Aşağıdaki test, sonlu bir nokta listesinin tüm ikililerinde ve üçlülerinde üç kuralı dener. Bilgisayar gerçek sayıları yuvarladığı için küçük bir $\tau$ hatasına izin verir.

::: algorithm alg:mtop-axiom-check (Bir metriğin kurallarının testi)
1. girdi: bir $d$ fonksiyonu, $p_1, \dots, p_N$ noktaları ve bir $\tau \ge 0$ toleransı
2. her $i$ ve $j$ için:
3. | $d(p_i, p_j) < -\tau$ ise ya da $p_i = p_j$ için $d(p_i, p_j)$ değeri $\tau$'dan büyükse ya da $p_i \ne p_j$ için en çok $\tau$ ise pozitifliği bildirin
4. | $|d(p_i, p_j) - d(p_j, p_i)| > \tau$ ise simetriyi bildirin
5. | her $k$ için, $d(p_i, p_k) > d(p_i, p_j) + d(p_j, p_k) + \tau$ ise üçgen kuralını bildirin
6. bu noktalarda hiçbir kuralın bozulmadığını bildirin
:::

Test, $d$ fonksiyonunu yaklaşık $N^3$ kez hesaplar. Go fonksiyonu, herhangi bir `P` türündeki noktalar için algoritmayı izler:

```go file=examples/N3/metrics/metrics.go region=check
for _, x := range pts {
    for _, y := range pts {
        dxy := d(x, y)
        if dxy < -tol || (same(x, y) && dxy > tol) || (!same(x, y) && dxy <= tol) {
            return &Violation[P]{"positivity", x, y, zero}
        }
        if math.Abs(dxy-d(y, x)) > tol {
            return &Violation[P]{"symmetry", x, y, zero}
        }
        for _, z := range pts {
            if d(x, z) > dxy+d(y, z)+tol {
                return &Violation[P]{"triangle", x, y, z}
            }
        }
    }
}
return nil
```

$\mathbb{R}$'nin $0, 1, 2$ noktalarında test $(x - y)^2$ fonksiyonunu reddeder, çünkü $(0 - 2)^2 = 4 > 1 + 1$. $|x - 2y|$ fonksiyonunu da simetri yüzünden reddeder. Aynı paket, nokta ikililerinde $d'/d$ oranının en küçük ve en büyük değerini döndüren `Ratios` fonksiyonunu içerir. $\mathbb{R}^4$ üzerinde $d_1$ ile $d_\infty$ karşılaştırıldığında değerler, @eq:ms-comparable eşitsizliğinin öngördüğü gibi $[1, 4]$ içinde kalır. $d/(1 + d)$ ile $d$ karşılaştırıldığında en küçük değer uzak noktalar için 0'a yakınsar, yani denk olan bu iki metrik karşılaştırılabilir değildir. Cildin sonraki paketleri bu testi kendi testlerinde kullanır.

::: check chk:mtop-equivalent
1. $\mathbb{R}^3$ içinde $B_{d_\infty}(x, s) \subseteq B_{d_1}(x, r)$ olacak bir $s$ bulun.
2. $\mathbb{Q}$ üzerindeki 2-adik metrik olağan metriğe denk midir? $2^n$ dizisini kullanın.
3. $\mathbb{R}$ üzerindeki $|x - y|$ ve $|x^3 - y^3|$ metriklerinin denk olduğunu ve karşılaştırılabilir olmadığını gösterin.
:::
