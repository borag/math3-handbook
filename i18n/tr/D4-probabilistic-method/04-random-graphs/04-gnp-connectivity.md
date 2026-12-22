---
title: "Yalıtılmış köşeler ve bağlantılılık"
source: content/D4-probabilistic-method/04-random-graphs/04-gnp-connectivity.md
source_hash: "52ac20d9"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$n \ge 2$ köşeli bağlantılı bir çizgenin yalıtılmış köşesi, yani derecesi 0 olan bir köşesi yoktur. Karşıtı genel olarak doğru değildir, ama $p = \ln n / n$ yakınında $G(n, p)$ için yüksek olasılıkla doğrudur.

## Faktöriyel momentler

Seyrek olayların bir $X$ sayımı çoğu zaman dağılımda bir Poisson dağılımına yakınsar. Bir ispat, $\mathbb{E}[X^{\underline{r}}]$ faktöriyel momentlerini, beklenen değeri $\lambda$ olan Poisson dağılımının faktöriyel momentleri olan $\lambda^r$ ile karşılaştırır. Burada $X^{\underline{r}}$, farklı nesnelerden oluşan sıralı $r$-lileri sayar.

::: proposition prop:gnp-factorial-moments (Faktöriyel momentler yöntemi) {lean="none: the method of moments for the Poisson law; the proof is long"}
$\lambda > 0$ olsun ve $X_n$, değerleri $\{0, 1, 2, \dots\}$ içinde olan, momentleri sonlu rastgele değişkenler olsun. Her $r \ge 1$ tam sayısı için $\mathbb{E}[X_n^{\underline{r}}] \to \lambda^r$ ise her $k \ge 0$ için $\mathbb{P}(X_n = k) \to e^{-\lambda} \lambda^k / k!$ olur.
:::

::: proof
$k \ge 0$'ı ve bir $x \ge 0$ tam sayısını sabitleyin. $t \ge 0$ için
$$ S_t(x) = \binom{x}{k} \sum_{j = 0}^{t} (-1)^j \binom{x - k}{j} , $$
koyun; $x < k$ için $S_t(x) = 0$ olsun. $x = k$ ise $S_t(x) = 1$'dir. $x > k$ ise $m = x - k$ ile @lem:ie-partial-binomial, $S_t(x) = (-1)^t \binom{x}{k} \binom{x - k - 1}{t}$ verir. Dolayısıyla $S_t(x) - \mathbf{1}[x = k]$, @thm:bonferroni teoremindeki gibi, çift sayı olan $t$ için en az 0, tek sayı olan $t$ için en çok 0'dır. $\binom{x}{k} \binom{x - k}{j} = \binom{k + j}{k} \binom{x}{k + j}$ ve $\binom{x}{r} = x^{\underline{r}} / r!$ olduğundan
$$ S_t(x) = \sum_{j = 0}^{t} (-1)^j \binom{k + j}{k} \frac{x^{\underline{k + j}}}{(k + j)!} . $$
$x = X_n$ koyun ve beklenen değer alın. Çift sayı olan $t$ için
$$ \mathbb{P}(X_n = k) \le \sum_{j = 0}^{t} (-1)^j \binom{k + j}{k} \frac{\mathbb{E}[X_n^{\underline{k + j}}]}{(k + j)!} \to \sum_{j = 0}^{t} (-1)^j \frac{\lambda^{k + j}}{k! \, j!} = \frac{\lambda^k}{k!} \sum_{j = 0}^{t} \frac{(-\lambda)^j}{j!} , $$
ve tek sayı olan $t$ için aynısı $\ge$ ile geçerlidir. $t$'yi, çift sayı değerleri ve tek sayı değerleri boyunca $\infty$'a götürün.
:::

## Yalıtılmış köşeler

::: theorem thm:gnp-isolated-poisson (Yalıtılmış köşeler) {lean="none: rests on prop:gnp-factorial-moments"}
$c$ bir gerçek sabit, $p = (\ln n + c)/n$ ve $X$, $G(n, p)$'nin yalıtılmış köşelerinin sayısı olsun. O zaman her $r \ge 1$ için $\mathbb{E}[X^{\underline{r}}] \to e^{-cr}$ olur ve $X$ dağılımda, beklenen değeri $e^{-c}$ olan Poisson dağılımına yakınsar. Özel olarak $\mathbb{P}(X = 0) \to e^{-e^{-c}}$ olur.
:::

::: proof
$r \ge 1$'i sabitleyin. $r$ farklı köşeden oluşan bir sıralı $r$-li, bu köşelerden en az birini içeren $r(n - r) + \binom{r}{2} = rn - r(r + 1)/2$ ikiliden hiçbiri ayrıt olmadığında yalıtılmıştır. Dolayısıyla
$$ \mathbb{E}[X^{\underline{r}}] = n^{\underline{r}} \, (1 - p)^{rn - r(r + 1)/2} . $$ {#eq:gnp-isolated-moment}
$\ln(1 - p) = -p + O(p^2)$ olduğundan $1 - p$'nin kuvvetinin logaritması şudur:
$$ -\Big( rn - \frac{r(r + 1)}{2} \Big) p + O(n p^2) = -r(\ln n + c) + O\Big( \frac{(\ln n)^2}{n} \Big) + O(p) = -r \ln n - rc + o(1) . $$
$n^{\underline{r}} / n^r \to 1$ olduğundan @eq:gnp-isolated-moment içindeki ifade $e^{-cr}$'ye yakınsar ve $\lambda = e^{-c}$ ile @prop:gnp-factorial-moments ispatı bitirir.
:::

@fig:gnp-isolated, örneklerdeki sayımları Poisson dağılımıyla karşılaştırıyor.

::: figure fig:gnp-isolated {fig=d4-gnp-isolated width=1}
$G(1000, (\ln n + c)/n)$'nin 1000 örneğindeki yalıtılmış köşeler (tohum 2026) ve beklenen değeri $e^{-c}$ olan Poisson dağılımı (noktalar). (a) $c = -1$: sayımın ortalaması 2.70. (b) $c = 1$: sayımın ortalaması 0.36.
:::

## Bağlantılılık

::: theorem thm:gnp-connectivity (G(n, p)'nin bağlantılılığı) {lean="none: rests on thm:gnp-isolated-poisson and a count of small components; the proof is long"}
$c$ bir gerçek sabit ve $p = (\ln n + c)/n$ olsun. O zaman
$$ \mathbb{P}(G(n, p) \text{ bağlantılı}) \to e^{-e^{-c}} . $$ {#eq:gnp-connectivity}
$c = c(n) \to \infty$ ise olasılık 1'e, $c = c(n) \to -\infty$ ise 0'a yakınsar.
:::

::: proof
$X$, yalıtılmış köşelerin sayısı olsun. $X = 0$ ise ve çizge bağlantılı değilse en küçük bileşeninin köşe sayısı $k$ için $2 \le k \le n/2$'dir. Dolayısıyla
$$ \mathbb{P}(X = 0) - \mathbb{P}(\text{bağlantılı}) \le \sum_{k = 2}^{\lfloor n/2 \rfloor} T_k , $$
burada $T_k$, $k$ köşeli bileşenlerin beklenen sayısıdır. Toplamın 0'a yakınsadığını gösteririz.

$k$ köşeli bir $S$ kümesi, @thm:cayley-formula gereğince sayıları $k^{k - 2}$ olan kapsayan ağaçlardan birini taşıdığında ve $S$'den çıkan $k(n - k)$ ikiliden hiçbiri ayrıt olmadığında bir bileşendir. Ağaçlar üzerinden birleşim sınırı gereğince
$$ T_k \le \binom{n}{k} k^{k - 2} p^{k - 1} (1 - p)^{k(n - k)} . $$
$\binom{n}{k} \le (en/k)^k$ ve $(1 - p)^{k(n - k)} \le n^{-k} e^{-ck} e^{pk^2}$ ile
$$ T_k \le \frac{e^k n^k}{k^k} \, k^{k - 2} p^{k - 1} \, n^{-k} e^{-ck} e^{pk^2} = \frac{y_k^{\,k}}{k^2 p} , \qquad y_k = e^{1 - c} \, p \, e^{pk} . $$ {#eq:gnp-component-bound}

Küçük bileşenler, $2 \le k \le \sqrt{n}$. Burada $pk \le (\ln n + c)/\sqrt{n} \to 0$'dır, dolayısıyla büyük $n$ için $e^{pk} \le 2$ ve $B = 2e^{1 - c}$ ile $y_k \le Bp$ olur. O zaman
$$ \sum_{k = 2}^{\sqrt{n}} T_k \le \frac{1}{p} \sum_{k \ge 2} (Bp)^k = \frac{B^2 p}{1 - Bp} \to 0 . $$

Büyük bileşenler, $\sqrt{n} < k \le n/2$. Burada $e^{pk} \le e^{c/2} \sqrt{n}$'dir, dolayısıyla büyük $n$ için $y_k \le n^{-1/3}$ olur; ayrıca $1/(k^2 p) \le n$'dir. Demek ki toplam en çok $n^2 \, n^{-\sqrt{n}/3} \to 0$'dır.

Buradan, @thm:gnp-isolated-poisson gereğince $\mathbb{P}(\text{bağlantılı}) = \mathbb{P}(X = 0) + o(1) \to e^{-e^{-c}}$ çıkar. $c(n) \to \infty$ ise monotonlukla sabit bir $C$ ile karşılaştırın ve $C \to \infty$ olsun. $c(n) \to -\infty$ ise aynı biçimde $\mathbb{P}(\text{bağlantılı}) \le \mathbb{P}(X = 0)$ eşitsizliğini kullanın.
:::

Demek ki yüksek olasılıkla, bağlantılı olmayan bir çizge bir dev bileşenden ve yalıtılmış köşelerden oluşur. Rastgele çizge sürecinde çizge, yüksek olasılıkla, son yalıtılmış köşesi bir ayrıt aldığında bağlantılı olur [@bollobas2001].

## Keskin ve kaba eşikler

::: definition def:gnp-sharp-threshold (Keskin eşik)
$Q = (Q_n)$ aşikâr olmayan artan bir özellik olsun. Değerleri $(0, 1)$ içinde olan bir $p^* = p^*(n)$ fonksiyonu her $\varepsilon > 0$ için şunları sağlıyorsa ona $Q$ için bir **keskin eşik** (sharp threshold) denir:

1. $p \le (1 - \varepsilon) p^*$ ise $\mathbb{P}_p(Q_n) \to 0$ olur;
2. $p \ge (1 + \varepsilon) p^*$ ise $\mathbb{P}_p(Q_n) \to 1$ olur.

Sabit bir çarpan farkıyla bile keskin eşik olmayan bir eşik fonksiyonuna [kaba eşik]{.idx} denir.
:::

::: lean def:gnp-sharp-threshold
:::

::: corollary cor:gnp-connectivity-sharp (Bağlantılılığın keskin bir eşiği vardır) {lean="none: rests on thm:gnp-connectivity"}
$\ln n / n$ fonksiyonu, bağlantılılık için ve ayrıca yalıtılmış köşesi olmama özelliği için bir keskin eşiktir.
:::

::: proof
@thm:gnp-connectivity teoreminde $(1 \pm \varepsilon) \ln n / n$ değerleri için $c = \pm \varepsilon \ln n \to \pm \infty$'dur ve teoremin ispatı $\mathbb{P}(X = 0)$'ı da kapsar.
:::

$c$, $-2$'den $4$'e giderken, yani $p$'deki $6/n$'lik bir değişimle, bağlantılılığın olasılığı $0.0006$'dan $0.98$'e çıkar. Bir ayrıtın (@ex:gnp-has-edge) ve bir üçgenin eşikleri kabadır.

## Bileşenleri hesaplama

Bir ayrık küme yapısı, bir ayrışımın iki sınıfını neredeyse sabit sürede birleştirir.

::: algorithm alg:gnp-components (Birleştir-bul ile bileşenler)
1. $\{0\}, \{1\}, \dots, \{n - 1\}$ biçimindeki $n$ sınıfla başlayın
2. her $\{u, v\}$ ayrıtı için $u$ ile $v$'nin sınıflarını birleştirin
3. sınıfların büyüklüklerini, en büyüğü başta olmak üzere, döndürün
:::

Sonunda sınıflar bileşenlerdir. `Components` programı her sınıfın büyüklüğünü sınıfın kökünde tutar.

```go file=examples/D4/gnp/gnp.go region=components
d := NewDSU(n)
for _, e := range edges {
    d.Union(e.U, e.V)
}
var sizes []int
for v := 0; v < n; v++ {
    if d.Find(v) == v {
        sizes = append(sizes, d.size[v])
    }
}
slices.SortFunc(sizes, func(a, b int) int { return b - a })
```

@fig:gnp-connectivity, @eq:gnp-connectivity limitini simülasyonlarla karşılaştırıyor.

::: figure fig:gnp-connectivity {fig=d4-gnp-connectivity width=1}
$n = 100$, $1000$ ve $10\,000$ için (400, 400 ve 200 çalıştırma, tohum 2026), $G(n, (\ln n + c)/n)$'nin bağlantılı olması olasılığı, $c$'ye göre. Kesikli eğri $e^{-e^{-c}}$'dir.
:::

::: remark rem:gnp-gilbert-recursion (Gilbert'in kesin formülü)
$C_n$, $G(n, p)$'nin bağlantılı olması olasılığı olsun. 1 köşesinin bileşeninin $\binom{n - 1}{k - 1} C_k (1 - p)^{k(n - k)}$ olasılıkla $k$ köşesi vardır. Dolayısıyla
$$ C_n = 1 - \sum_{k = 1}^{n - 1} \binom{n - 1}{k - 1} C_k \, (1 - p)^{k(n - k)} , \qquad C_1 = 1 . $$
Gilbert bu özyinelemeyi 1959'da verdi [@gilbert1959]. $p = \ln n / n$'de bu, $n = 100$, $400$ ve $1000$ için $C_n = 0.3886$, $0.3785$ ve $0.3740$ verir.
:::

::: check chk:gnp-connectivity
1. $n = 10^6$ ve $p = (\ln n + 2)/n$ için $G(n, p)$'nin bağlantılı olmasının limit olasılığı kaçtır?
2. $G(n, p)$'nin yalıtılmış köşelerinin sayısı $X$ için $\mathbb{E}[X^{\underline{2}}]$'yi hesaplayın ve $p = \ln n / n$'deki limitini bulun.
3. @rem:gnp-gilbert-recursion ile $C_2$ ve $C_3$'ü $p$'nin polinomları olarak bulun.
:::
