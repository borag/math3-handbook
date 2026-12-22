---
title: İki ispat daha
source: content/D3-graph-theory/08-turan/03-tur-more-proofs.md
source_hash: "347e6c9e"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Turán teoremi, eksik ayrıtı az olan bir çizgenin büyük bir klik içerdiğini söyler. Tümleyene geçince teorem, ayrıtı az olan bir çizgenin büyük bir bağımsız küme içerdiğini söyler. Bu kısım tümleyen biçimini rastgele bir sıralamayla ispatlar, sonra teoremi dördüncü kez bir kuadratik formla ispatlar.

## Caro-Wei sınırı

::: theorem thm:tur-caro-wei (Caro-Wei sınırı)
Her $G$ çizgesi şu eşitsizliği sağlar:
$$ \alpha(G) \ge \sum_{v} \frac{1}{\deg v + 1} . $$
:::

::: lean thm:tur-caro-wei
:::

Sağdaki toplama $G$'nin **Caro-Wei sınırı** (Caro-Wei bound) denir. $K_n$ için bu toplam $n \cdot \frac{1}{n} = 1$, ayrıtı olmayan bir çizge için $n$'dir. İkisi de kesindir.

::: proof
Köşeleri rastgele bir sıraya koyun. $n!$ sıranın hepsi eş olasılıklıdır. $S$, bütün komşularından önce gelen köşelerin kümesi olsun. $u$ ve $v$ komşuysa biri önce gelir, bu yüzden ikisi birden $S$'de olamaz. Demek ki $S$ bağımsızdır.

Bir $v$ köşesi seçin. $v$ ile $\deg v$ komşusu sırada bir dizi içinde görünür ve bu $\deg v + 1$ köşenin her biri aralarında ilk olmaya eşit olasılıkla sahiptir. Böylece $v \in S$ olasılığı $1/(\deg v + 1)$'dir. $X_v$, $v \in S$ olayının gösterge değişkeni olsun. Beklenen değerin doğrusallığı (@thm:linearity-expectation-finite) ile
$$ \mathbb{E}\,|S| = \sum_v \mathbb{E}\, X_v = \sum_v \frac{1}{\deg v + 1} . $$
@prop:dp-first-moment gereğince bir sıralama için $|S| \ge \mathbb{E}\,|S|$ olur ve bu $S$ bir bağımsız kümedir.
:::

@fig:tur-caro-wei bir sıralamayı gösteriyor. İspat bir rastgele algoritmadır ve çıktısının beklenen büyüklüğü sınırın kendisidir.

::: figure fig:tur-caro-wei {fig=d3-tur-caro-wei width=0.62}
Sekiz köşenin 1'den 8'e kadar sayılarla yazılmış rastgele bir sıralaması. Dolu köşeler bütün komşularından önce gelir. Büyüklüğü 3 olan bir bağımsız küme oluştururlar ve bu çizgenin Caro-Wei sınırı olan $\frac{137}{60} \approx 2.28$ değerinin üstündedir.
:::

::: algorithm alg:tur-caro-wei (Caro-Wei rastgele sıralaması)
Girdi: bir $G$ çizgesi.

1. köşelerin $v_1, \dots, v_n$ sıralamasını rastgele seçin
2. $v_i$'nin her komşusu bir $j > i$ için $v_j$ olacak biçimdeki $v_i$'lerin $S$ kümesini döndürün
:::

`examples/D3/extremal` içinde `CaroWei` fonksiyonu sıralamayı girdi olarak alır:

```go file=examples/D3/extremal/extremal.go region=carowei
var s []int
for _, v := range order {
    first := true
    for _, w := range g.Neighbors(v) {
        if pos[w] < pos[v] {
            first = false
            break
        }
    }
    if first {
        s = append(s, v)
    }
}
```

Test, $n \le 7$ olan rastgele çizgelerin $n!$ sıralamasının hepsinde çalışır. Her çıktı bağımsızdır ve $|S|$'nin ortalaması, ispatın söylediği gibi tam olarak Caro-Wei sınırına eşittir.

::: corollary cor:tur-independence (Ortalama derece)
$n$ köşeli ve ortalama derecesi $d$ olan bir çizge için $\alpha(G) \ge \dfrac{n}{d + 1}$ olur.
:::

::: proof
Girdileri $(\deg v + 1)^{-1/2}$ ve $(\deg v + 1)^{1/2}$ olan vektörler için Cauchy-Schwarz eşitsizliğiyle
$$ n^2 \le \sum_v \frac{1}{\deg v + 1} \cdot \sum_v (\deg v + 1) = \sum_v \frac{1}{\deg v + 1} \cdot n(d + 1) . $$
$n(d+1)$ ile bölün ve @thm:tur-caro-wei kullanın.
:::

::: lean cor:tur-independence
:::

## Caro-Wei'den Turán

$G$'nin $n$ köşesi, $m$ ayrıtı olsun ve $K_{r+1}$ içermesin. Tümleyeni $\overline{G}$ için $\alpha(\overline{G}) = \omega(G) \le r$ olur. $\overline{G}$'nin ortalama derecesi $n - 1 - d$'dir. Burada $d = 2m/n$, $G$'nin ortalama derecesidir. @cor:tur-independence ile
$$ r \ge \alpha(\overline{G}) \ge \frac{n}{n - d} , $$
yani $n - d \ge n/r$ ve $m = nd/2 \le \left(1 - \frac{1}{r}\right) \frac{n^2}{2}$ bulunur. $r$, $n$'yi böldüğünde bu, Turán teoreminin sınırıdır. Diğer $n$ değerleri için $t_r(n)$'den biraz zayıftır, ama yalnızca $K_{r+1}$ içermeyen çizgeler için değil, bütün çizgeler için geçerli bir önermeden gelir.

## Motzkin-Straus teoremi

Dördüncü ispat çizgeyi bir fonksiyona dönüştürür. $G$'nin köşeleri $1, \dots, n$ ve komşuluk matrisi $A$ olsun. Şu simpleks üzerinde
$$ \Delta = \{ x \in \mathbb{R}^n : x_v \ge 0 \text{ şu köşelerin her biri için: } v, \ x_1 + \dots + x_n = 1 \} $$
şu kuadratik formu ele alın:
$$ f(x) = \sum_{uv \in E} x_u x_v = \tfrac{1}{2}\, x^{\mathsf{T}} A x . $$
$x$'i, bir birim ağırlığı köşeler arasında paylaştırmanın bir yolu olarak düşünün. O zaman $f(x)$, ayrıtların topladığı ağırlıktır.

::: theorem thm:tur-motzkin-straus (Motzkin-Straus teoremi) {lean="none: an optimization over the simplex; the proof is long"}
En az bir köşesi olan her $G$ çizgesi için şu eşitlik geçerlidir:
$$ \max_{x \in \Delta} f(x) = \frac{1}{2}\left(1 - \frac{1}{\omega(G)}\right) . $$
:::

Alt sınır kolaydır. En büyük bir $K$ kliğinin her köşesine $1/\omega$, başka yerlere $0$ ağırlık verin. O zaman $f(x) = \binom{\omega}{2} / \omega^2 = \frac{1}{2}(1 - 1/\omega)$ olur. Üst sınır, simetrileştirmenin ayrıtları taşıması gibi, ağırlığı komşu olmayan iki köşe arasında taşır (@exr:tur-motzkin-straus).

Şimdi $G$, $K_{r+1}$ içermesin, yani $\omega(G) \le r$ olsun. Her köşeye $1/n$ ağırlık verin. O zaman $f(x) = m/n^2$ olur ve teorem $m/n^2 \le \frac{1}{2}(1 - 1/r)$ sonucunu verir. Bu, bir kez daha Turán sınırı $m \le (1 - 1/r)\, n^2/2$'dir. Bölüm 10 bu biçime $A$'nın özdeğerleriyle geri döner.

::: check chk:tur-more-proofs
1. $K_{1,n}$ yıldızının Caro-Wei sınırını hesaplayın ve $\alpha(K_{1,n})$ ile karşılaştırın.
2. $r$, $n$'yi bölerken $T_r(n)$'nin Caro-Wei sınırını hesaplayın. $\alpha(T_r(n))$ kaçtır?
3. 5-döngü için $f(x) = \frac{1}{4}$ olan bir $x \in \Delta$ noktası bulun. Daha büyük değerli bir nokta var mı?
:::
