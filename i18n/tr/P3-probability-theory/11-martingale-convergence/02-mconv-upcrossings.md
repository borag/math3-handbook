---
title: Yukarı geçişler
source: content/P3-probability-theory/11-martingale-convergence/02-mconv-upcrossings.md
source_hash: "41c40caf"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Gerçek sayılardan oluşan bir dizi, ancak ve ancak $\liminf$ değeri $\limsup$ değerinin altında ise $[-\infty, \infty]$ içinde yakınsamaz. O zaman bu ikisinin arasında $a < b$ olan rasyonel sayılar vardır ve dizi, sonsuz kez $a$'nın altından $b$'nin üstüne geçer. Doob'un fikri bu geçişleri saymak ve bir martingalin yalnızca sonlu sayıda geçiş yaptığını göstermektir.

## Yukarı geçişleri saymak

::: definition def:mconv-upcrossing (Yukarı geçişler)
$a < b$ olsun ve $x_0, x_1, \ldots$ gerçek sayılar olsun. $\tau_0 = -1$ alın ve $j \ge 1$ için
$$ \sigma_j = \min\{k > \tau_{j-1} : x_k \le a\} , \qquad \tau_j = \min\{k > \sigma_j : x_k \ge b\} , $$
tanımlayın; burada $\min \emptyset = \infty$. $\sigma_j < \tau_j < \infty$ olan her çifte $[a, b]$ aralığının bir **yukarı geçiş**i (upcrossing) denir. $n$ zamanına kadar yapılan yukarı geçişlerin sayısı $U_n[a, b] = \max\{j : \tau_j \le n\}$ ile verilir; burada $\max \emptyset = 0$.
:::

$0, 1, 2, 1, 0, 2$ dizisi $[\frac12, 2]$ aralığında iki yukarı geçiş yapar, $3, 0, 1, 0, 1$ dizisi ise hiç yapmaz. Uyarlanmış bir $(X_n)$ süreci için her $\sigma_j$ ve $\tau_j$ bir durma zamanıdır, çünkü bir durma zamanından sonra $X$'in bir Borel kümesine girdiği ilk zaman da bir durma zamanıdır. `examples/P3/mconv` içindeki `Upcrossings` fonksiyonu bunları sayar.

::: algorithm alg:mconv-upcrossings (Yukarı geçişleri saymak)
```go file=examples/P3/mconv/mconv.go region=upcrossings
// Upcrossings counts the completed upcrossings of [a, b] by the path x. An
// upcrossing starts at a time when the path is at most a, and it ends at the
// first later time when the path is at least b.
func Upcrossings(x []float64, a, b float64) int {
    count, below := 0, false
    for _, v := range x {
        if !below && v <= a {
            below = true
        } else if below && v >= b {
            count++
            below = false
        }
    }
    return count
}

```
:::

## Ucuzken al stratejisi

$X_n$'i bir hisse senedinin fiyatı olarak düşünün. Bir tüccar, fiyat en çok $a$ olduğunda bir hisse alır ve fiyat ilk kez $b$'ye ulaştığında satar. Sonra fiyatın yeniden $a$'ya düşmesini bekler. $k$ zamanında elinde tuttuğu hisse sayısı şudur:
$$ H_k = \sum_{j \ge 1} \mathbf{1}\{\sigma_j < k \le \tau_j\} . $$
$\{\sigma_j < k \le \tau_j\} = \{\sigma_j \le k - 1\} \setminus \{\tau_j \le k - 1\}$ olayı $\mathcal{F}_{k-1}$ içinde yer alır, dolayısıyla $H$ öngörülebilirdir ve değerleri $\{0, 1\}$ kümesindedir. Tamamlanan her yukarı geçiş en az $b - a$ kazandırır. Tüccar $n$ zamanında bir hisse tutuyorsa, açık işlemin kazancı $X_n - X_{\sigma_j} \ge X_n - a$ olur. Böylece
$$ (H \cdot X)_n \ge (b - a) \, U_n[a, b] - (X_n - a)^- . $$ {#eq:mconv-strategy}
@fig:mconv-upcrossings, yukarı geçişleriyle birlikte bir yolu ve tüccarın kazançlarını gösterir.

::: figure fig:mconv-upcrossings {fig=p3-mconv-upcrossings width=1.0 panels=2}
numpy tohumu $10$ ile $200$ adımlık adil bir yürüyüş üzerinde ucuzken al stratejisi; $a = -2$ ve $b = 2$. (a) Yol; hissenin tutulduğu zamanlar gölgeli. $b$'de biten her gölgeli kesim bir yukarı geçiştir. (b) Tüccarın kazancı $(H \cdot X)_n$ (kalın) ve @eq:mconv-strategy ile verilen $(b - a) U_n - (X_n - a)^-$ alt sınırı (ince).
:::

## Doob'un yukarı geçiş eşitsizliği

Bir martingal için stratejinin ortalama kazancı $0$'dır (@thm:mart-transform). Bu yüzden @eq:mconv-strategy, yukarı geçişlerin ortalama sayısını açık işlemin ortalama kaybıyla sınırlar.

::: theorem thm:mconv-upcrossing (Doob'un yukarı geçiş eşitsizliği)
$(X_n)$ bir alt martingal olsun ve $a < b$ olsun. O zaman her $n$ için
$$ (b - a) \, \mathbb{E}\big[U_n[a, b]\big] \le \mathbb{E}\big[(X_n - a)^+\big] - \mathbb{E}\big[(X_0 - a)^+\big] . $$ {#eq:mconv-upcrossing}
:::

::: proof
$Y_n = (X_n - a)^+$ olsun. $x \mapsto (x - a)^+$ fonksiyonu dışbükey ve azalmayandır, dolayısıyla $(Y_n)$ bir alt martingaldir (@prop:mart-convex). $X$ ancak ve ancak $Y = 0$ ise en çok $a$'dır ve ancak ve ancak $Y \ge b - a$ ise en az $b$'dir. Böylece $Y$ için $[0, b - a]$ aralığında aynı $\sigma_j, \tau_j$ zamanları ve aynı $H$ hisse sayısı geçerlidir. $Y$ için açık işlemin kazancı $Y_n - Y_{\sigma_j} = Y_n \ge 0$ olur. Bu yüzden $Y$ için @eq:mconv-strategy, $(H \cdot Y)_n \ge (b - a) U_n[a, b]$ verir.

$1 - H$ süreci öngörülebilirdir ve değerleri $\{0, 1\}$ kümesindedir. Bu yüzden $((1 - H) \cdot Y)_n$, $0$'dan başlayan bir alt martingaldir (@thm:mart-transform) ve ortalaması $\ge 0$'dır. $(H \cdot Y)_n + ((1 - H) \cdot Y)_n = Y_n - Y_0$ olduğundan
$$ (b - a) \, \mathbb{E}\big[U_n[a, b]\big] \le \mathbb{E}\big[(H \cdot Y)_n\big] \le \mathbb{E}[Y_n - Y_0] . \qquad \square $$
:::

Bu eşitsizliğe **yukarı geçiş eşitsizliği** (upcrossing inequality) denir. Sınır yalnızca son nokta $X_n$'e bağlıdır. $a = 0$ ve $b = 2$ olan adil yürüyüş için $n = 100$'deki sınır, Bölüm 10'daki $7.9589$ değerinden $\frac12 \mathbb{E}[S_{100}^+] = \frac14 \mathbb{E}\lvert S_{100} \rvert = 1.9897$ olur. Go fonksiyonu `WalkUpcrossings`, $4$ tohumuyla $200\,000$ yürüyüş çalıştırır ve ortalamayı $1.9875$ bulur. Burada sınır bir eşitliktir. Yürüyüş $1$'lik adımlarla ilerler, bu yüzden $a$ ya da $b$'yi hiç aşmaz ve çift bir zamanda açık bir işlem $\le 0$ olan bir noktada biter. $[-2, 2]$ için ortalama $0.7445$'tir, sınır ise $\frac14 \big(\mathbb{E}[(S_{100} + 2)^+] - 2\big) = 0.7648$'dir. @fig:mconv-strategy ispatın iki tarafını $10\,000$ yürüyüş üzerinde gösterir: stratejinin kazançları ortalamada $0$ eder ve yukarı geçişlerin ortalama sayısı her $n$ için sınırın altında kalır.

::: figure fig:mconv-strategy {fig=p3-mconv-strategy width=1.0 panels=2}
@fig:mconv-upcrossings içindeki strateji, numpy tohumu $11$ ile $200$ adımlık $10\,000$ adil yürüyüş üzerinde; $a = -2$ ve $b = 2$. (a) Son kazanç $(H \cdot X)_{200}$ ve kesikli çizgiyle gösterilen ortalaması $0.02$. Her yukarı geçiş $4$ ekler, açık bir işlem ise çok daha fazla kaybedebilir. (b) Her $10$ adımda $U_n[-2, 2]$ ortalaması (noktalar) ve $\frac14 \big(\mathbb{E}[(S_n + 2)^+] - 2\big)$ sınırı (eğri). $n = 200$'de bunlar $1.1509$ ve $1.1728$'dir.
:::

::: check chk:mconv-upcrossings
1. $0, 2, -1, 1, 1, 0, 3, 1$ dizisinin $[0, 1]$ aralığındaki yukarı geçişlerini sayın.
2. $(X_n)$, $\lvert X_n \rvert \le 1$ olan bir martingal olsun. Her $n$ için $\mathbb{E}\big[U_n[-\frac12, \frac12]\big]$ değerini sınırlayın.
3. İspat neden $X_n$ yerine $Y_n = (X_n - a)^+$ kullanır?
:::
