---
title: Egorov teoremi
source: content/N6-measure/04-measurable-functions/05-mfn-egorov.md
source_hash: "e0e190c5"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Noktasal yakınsama zayıftır, [[uniform-convergence|düzgün yakınsaklık]] (@def:uniform-convergence) ise güçlüdür. Egorov teoremi, sonlu ölçülü bir küme üzerinde ikisi arasındaki farkın küçük olduğunu söyler: noktasal yakınsak bir dizi, ölçüsü küçük bir küme çıkarıldığında düzgün yakınsar.

## Çözümlü bir örnek

$[0, 1]$ üzerinde $f_n(x) = x^n$ olsun. $x < 1$ olan her noktada $f_n(x) \to 0$ olur ve $f_n(1) = 1$'dir. $[0, 1)$ üzerindeki yakınsaklık düzgün değildir: her $n$ için $x = 2^{-1/n}$ noktasında $f_n(x) = \frac12$ olur. Kötü noktalar $1$'e doğru yığılır.

$1$'in yakınında kısa bir aralığı çıkarın. $[0, 1 - \delta]$ üzerinde şunu buluruz:
$$ \sup_{0 \le x \le 1 - \delta} |f_n(x)| = (1 - \delta)^n \to 0 , $$
Yani orada yakınsaklık düzgündür. Çıkardığımız $(1 - \delta, 1]$ kümesinin uzunluğu $\delta$'dır ve istediğimiz kadar küçüktür. @fig:mfn-egorov bunu gösteriyor.

::: figure fig:mfn-egorov {fig=n6-mfn-egorov width=0.8}
$[0, 1]$ üzerinde $n = 1, 2, 4, 8, 16, 32$ için $x^n$ fonksiyonları. Noktalar $x = 0.9$ noktasındaki $0.9^n$ değerlerini işaretler. Taralı $(0.9, 1]$ aralığının dışında her fonksiyon en çok $0.9^n$ olur, bu yüzden $n \ge 22$ için $0.1$ yüksekliğindeki kesikli çizginin altında kalır.
:::

Bunun yerine sıfır ölçülü bir küme çıkaramayız. Sıfır ölçülü herhangi bir $Z$ kümesinin dışında, her $\delta > 0$ için $(1 - \delta, 1)$ içinden noktalar kalır. Bu yüzden her $n$ için $\sup_{x \notin Z, x < 1} x^n = 1$ olur ve orada yakınsaklık düzgün değildir.

## Teorem

::: definition def:mfn-almost-uniform (Hemen hemen düzgün yakınsaklık)
$(X, \mathcal{A}, \mu)$ bir ölçü uzayı olsun. Her $\varepsilon > 0$ için $\mu(E) < \varepsilon$ olan ve $X \setminus E$ üzerinde $f_n \to f$ düzgün yakınsaması sağlanan bir $E \in \mathcal{A}$ kümesi varsa, $f_n$ fonksiyonları $f$'ye hemen hemen düzgün yakınsar. Buna **hemen hemen düzgün yakınsaklık** (almost uniform convergence) denir.
:::

Hemen hemen düzgün yakınsaklık, h.h.y. yakınsamayı gerektirir. $\mu(E_k) < 1/k$ olan ve dışında $f_n \to f$ düzgün yakınsayan $E_k$ kümelerini alın. O zaman $Z = \bigcap_k E_k$ kümesinin dışındaki her noktada $f_n \to f$ olur ve $\mu(Z) = 0$'dır. Egorov teoremi, sonlu ölçülü bir uzayda bunun karşıtını verir.

::: theorem thm:mfn-egorov (Egorov)
$(X, \mathcal{A}, \mu)$, $\mu(X) < \infty$ olan bir ölçü uzayı olsun. $f_n$ ve $f$, $X$ üzerinde ölçülebilir gerçek fonksiyonlar olsun ve hemen her yerde $f_n \to f$ olsun. O zaman $f_n \to f$ hemen hemen düzgün yakınsar.
:::

::: proof
$k, N \ge 1$ tam sayıları için şunu tanımlayalım:
$$ E_{k, N} = \bigcup_{n \ge N} \big\{ |f_n - f| \ge 1/k \big\} , $$
yani $n \ge N$ olan bir $f_n$'nin hâlâ $f$'den $1/k$ uzakta olduğu noktaların kümesi. Bu kümeler ölçülebilirdir ve $k$ sabitken $N$ arttıkça küçülür. Hepsinde bulunan bir noktada sonsuz çoklukta $n$ için $|f_n(x) - f(x)| \ge 1/k$ olur, dolayısıyla $f_n(x) \not\to f(x)$ olur. Bu yüzden $\bigcap_N E_{k, N}$ sıfır ölçülü bir kümenin içinde kalır. $\mu(X) < \infty$ olduğundan @thm:salg-continuity, $N \to \infty$ iken $\mu(E_{k, N}) \to 0$ olduğunu verir.

$\varepsilon > 0$ sabitleyin. Her $k$ için $\mu(E_{k, N_k}) < \varepsilon 2^{-k}$ olacak biçimde $N_k$ seçin ve $E = \bigcup_k E_{k, N_k}$ olsun. O zaman $\mu(E) < \sum_k \varepsilon 2^{-k} = \varepsilon$ olur. $x \notin E$ olan bir nokta her $E_{k, N_k}$ kümesinin dışındadır, bu yüzden tüm $n \ge N_k$ için $|f_n(x) - f(x)| < 1/k$ olur. Bu sınır $x$'e bağlı değildir, dolayısıyla $X \setminus E$ üzerinde $f_n \to f$ düzgün yakınsar.
:::

$x^n$ için ispattaki kümeler açıkça yazılabilir: bir $n \ge N$ için $x^n \ge 1/k$ olması ancak ve ancak $x^N \ge 1/k$ olmasıyla aynıdır, yani $E_{k, N} = [k^{-1/N}, 1]$ olur.

## Kötü kümeleri hesaplamak

İspatın ihtiyaç duyduğu şey $\mu(E_{k, N})$ ölçüsüdür. `examples/N6/simple` paketi bunu her biri $1/M$ ölçülü $M$ hücrelik bir ızgara üzerinde tahmin eder.

::: algorithm alg:mfn-egorov (Bir dizinin limitinden hâlâ uzak olduğu küme)
1. girdi: $[0, 1]$'in $M$ hücresinin $x_1, \dots, x_M$ orta noktalarında $f_k$ ve $f$ değerleri, bir $\varepsilon$ toleransı ve $N \le K$ indisleri
2. $N \le k \le K$ olan bir $k$ için $|f_k(x_i) - f(x_i)| \ge \varepsilon$ olan $x_i$ noktalarını sayın
3. sayının $M$'ye bölümünü döndürün
:::

```go file=examples/N6/simple/simple.go region=slow
bad := 0
for _, x := range Midpoints(m) {
    for k := n; k <= kmax; k++ {
        if math.Abs(fk(k, x)-f(x)) >= eps {
            bad++
            break
        }
    }
}
return float64(bad) / float64(m)
```

$f_k(x) = x^k$, $\varepsilon = 0.1$ ve $M = 100\,000$ için fonksiyon $N = 1$, $10$ ve $100$ değerlerinde sırasıyla $0.9$, $0.206$ ve $0.023$ döndürür. Bunlar $1 - 0.1^{1/N}$ değerleriyle üç basamağa kadar uyuşur.

## Sonsuz ölçü

Teorem $\mu(X) < \infty$ ister. Lebesgue ölçülü $\mathbb{R}$ üzerinde $f_n = \mathbf{1}_{[n, n + 1]}$ olsun. Bu, @fig:mfn-sliding-bump içindeki kayan tümsektir. Her $x$ için $n > x$ olunca $f_n(x) = 0$ olur, bu yüzden her yerde $f_n \to 0$ olur. $m(E) < 1$ olan herhangi bir ölçülebilir $E$ kümesi alın. Her $n$ için $[n, n + 1] \not\subseteq E$ olur, yani $f_n(x) = 1$ olan bir $x \notin E$ vardır. $E$'nin dışında yakınsaklık düzgün değildir. İspatta her $E_{1, N} = [N, \infty)$ kümesinin ölçüsü sonsuzdur.

::: figure fig:mfn-sliding-bump {fig=n6-mfn-sliding-bump width=0.85}
$n = 0, 1, 2, 3, 4$ için $f_n = \mathbf{1}_{[n, n + 1]}$ tümsekleri, her biri kendi renginde. Her tümseğin yüksekliği $1$'dir, ama sabit bir $x$ noktasında $n > x$ olur olmaz $f_n(x) = 0$ olur.
:::

::: check chk:mfn-egorov
1. $[0, 1]$ üzerinde $f_n(x) = x^n$ için, tüm $n \ge N$ ve $x \le 0.95$ değerlerinde $x^n < 0.01$ olacak biçimde bir $N$ bulun.
2. $[0, 1]$ üzerinde $f_n = n \mathbf{1}_{(0, 1/n)}$ olsun. $f_n \to 0$ yakınsamasının her yerde olduğunu gösterin ve dışında yakınsamanın düzgün olduğu, ölçüsü küçük $E$ kümeleri bulun.
:::
