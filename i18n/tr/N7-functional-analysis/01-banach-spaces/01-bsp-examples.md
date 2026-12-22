---
title: Fonksiyon ve dizi uzayları
source: content/N7-functional-analysis/01-banach-spaces/01-bsp-examples.md
source_hash: "e476ef5d"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir [[normed-space|normlu uzay]], bir $\lVert \cdot \rVert$ normu olan bir $X$ vektör uzayıdır (@def:nsp-normed-space). Norm, $\lVert x - y \rVert$ uzaklığını verir. Bu uzaklıkla limitler, süreklilik ve Cauchy dizileri tanımlanır. Bu kısım, kitaptaki normlu uzayları sıralar.

## Bir aralıktaki fonksiyonlar

İlk örnek $C[0, 1]$ uzayıdır. Bu uzay, $[0, 1]$ üzerindeki sürekli fonksiyonlardan oluşur ve $\lVert f \rVert_\infty = \max_{0 \le x \le 1} |f(x)|$ sup normuyla donatılmıştır. Bu normda yakınsaklık düzgün yakınsaklıktır. G1, Bölüm 12, bu normla $C(K)$ uzayının, her kompakt $K$ uzayı için bu kitabın temel örneği olacağına söz vermişti.

Aynı fonksiyonların girişteki $\lVert f \rVert_1 = \int_0^1 |f|$ ve $\lVert f \rVert_2 = \big( \int_0^1 |f|^2 \big)^{1/2}$ normları da vardır. Bu normlar bir farkı yüksekliğiyle değil, alanıyla ölçer. Uzun ve ince bir sivri tepenin sup normu büyük, $\lVert \cdot \rVert_1$ normu küçüktür. Bu yüzden bu normlar farklı limitler verir. N6, sürekli fonksiyonları $\lVert \cdot \rVert_p$ normunda tamlayarak $L^p[0, 1]$ uzayını elde eder. Her $\mu$ ölçüsü için de $1 \le p \le \infty$ olmak üzere $L^p(\mu)$ Banach uzayını verir.

## Diziler

$1 \le p < \infty$ için $\ell^p$, şu koşulu sağlayan $x = (x_1, x_2, \ldots)$ gerçek dizilerinin uzayıdır:
$$ \lVert x \rVert_p = \Big( \sum_{k = 1}^\infty |x_k|^p \Big)^{1/p} < \infty , $$
$\ell^\infty$ ise $\lVert x \rVert_\infty = \sup_k |x_k|$ normuyla sınırlı dizilerin uzayıdır. $\ell^p$ uzayı, $\mathbb{N}$ üzerindeki sayma ölçüsünün $L^p$ uzayıdır ve Minkowski eşitsizliği onun üçgen eşitsizliğidir. $\ell^\infty$ uzayının üç alt uzayının kendi adları vardır:

- $c$, yakınsak diziler;
- $c_0$, $x_k \to 0$ olan diziler, yani **sıfır limitli diziler uzayı** (space of null sequences);
- $c_{00}$, yalnızca sonlu sayıda terimi $0$ olmayan diziler.

Üçü de $\lVert \cdot \rVert_\infty$ normunu taşır. $e_n$ birim vektörünün $n$-inci yerinde $1$, başka her yerinde $0$ vardır. $c_{00}$ uzayı, $e_n$ vektörlerinin germesidir.

::: example ex:bsp-inclusions (Dizi uzayları bir sırada)
$1 \le p < r \le \infty$ için @prop:lsp-inclusions önermesinin 2. maddesi $\lVert x \rVert_r \le \lVert x \rVert_p$ eşitsizliğini verir. Dolayısıyla $\ell^p \subseteq \ell^r$ olur. $p < \infty$ iken $\ell^p$ içindeki bir dizi $0$'a yakınsar. Böylece şu kapsamalar elde edilir:
$$ c_{00} \subseteq \ell^1 \subseteq \ell^p \subseteq \ell^r \subseteq c_0 \subseteq c \subseteq \ell^\infty \qquad (1 < p < r < \infty) . $$
Her kapsama kesindir. $x_k = k^{-1/2}$ dizisi $\ell^3$ içindedir, çünkü $\sum k^{-3/2}$ yakınsar. Ama $\ell^2$ içinde değildir, çünkü $\sum k^{-1}$ ıraksar. Aynı biçimde $x_k = k^{-1/p}$ dizisi $\ell^r$ içindedir ama $\ell^p$ içinde değildir. $(1, 1, \ldots)$ dizisi $c$ içindedir ama $c_0$ içinde değildir. $((-1)^k)$ dizisi de $\ell^\infty$ içindedir ama $c$ içinde değildir.
:::

@fig:bsp-unit-balls içindeki resim, $\mathbb{R}^2$ düzlemindeki $\{\lVert x \rVert_p \le 1\}$ birim yuvarlarını gösteriyor. $\lVert x \rVert_r \le \lVert x \rVert_p$ eşitsizliğinin söylediği gibi, bunlar $p$ ile birlikte büyür. Norm üçgen eşitsizliğini sağladığı için hepsi dışbükeydir. Biçimleri farklıdır: $p = 1$ ve $p = \infty$ için yuvarların köşeleri ve düz kenarları vardır, $1 < p < \infty$ için yuvarların ikisi de yoktur. @sec:bsp-convexity kısmında, en yakın nokta sorularını düz kenarların belirlediği gösterilecek.

::: figure fig:bsp-unit-balls {fig=n7-bsp-unit-balls width=0.55}
$p = 1, 1.5, 2, 4$ için düzlemdeki $|x_1|^p + |x_2|^p = 1$ birim küreleri ve $p = \infty$ için $\max(|x_1|, |x_2|) = 1$ karesi. Noktalar, $t = 2^{-1/p}$ olmak üzere $(t, t)$ noktalarıdır ve $p$ büyüdükçe dışarı doğru kayar.
:::

Büyük bir $p$ için, $\lVert x \rVert_p$ tanımındaki $|x_k|^p$ kuvvetleri bilgisayarda taşar, oysa normun kendisi küçüktür. Çare, önce en büyük elemana bölmektir.

::: algorithm alg:bsp-pnorm (Sonlu bir dizinin $\ell^p$ normu)
1. girdi: $x_1, \dots, x_n$ ve $1 \le p \le \infty$
2. $m = \max_k |x_k|$ olsun
3. $m = 0$ ya da $p = \infty$ ise $m$ döndürün
4. $s = \sum_k (|x_k|/m)^p$ olsun
5. $m \, s^{1/p}$ döndürün
:::

Her $|x_k|/m$ değeri $[0, 1]$ içindedir ve bunlardan biri $1$'dir. Bu yüzden $1 \le s \le n$ olur ve hiçbir adım taşmaz.

```go file=examples/N7/normspace/normspace.go region=pnorm
m := 0.0
for _, v := range x {
    m = math.Max(m, math.Abs(v))
}
if m == 0 || math.IsInf(p, 1) {
    return m
}
s := 0.0
for _, v := range x {
    s += math.Pow(math.Abs(v)/m, p)
}
return m * math.Pow(s, 1/p)
```

Testler $\lVert (3, 4) \rVert_1 = 7$ ve $\lVert (3, 4) \rVert_2 = 5$ değerlerini kontrol eder. Ayrıca $p = 1000$ için taşma olmadan $4$'e yakın bir sayı çıktığını kontrol eder.

## Dört operatör ve plan

Kitap boyunca dört operatör sürekli kullanılır: Volterra operatörü $V$, sağa kaydırma $S$, çarpma operatörü $M$ ve telin operatörü $K$. Bunlar, bu kısmın iki uzayı olan $L^2[0, 1]$ ve $\ell^2$ üzerinde etki eder. Bölüm 3 bunların normlarını hesaplar.

Bölümün planı şöyledir. @sec:bsp-complete kısmı, yukarıdaki uzayların tam olduğunu ispatlar. @sec:bsp-finite-dim kısmı, sonlu boyutun ne sağladığını hatırlatır. @sec:bsp-quotient kısmı bölüm uzaylarını ve tümleyenleri kurar. @sec:bsp-convexity kısmı birim yuvarın biçimini inceler. @sec:bsp-bases kısmı tabanları inceler. @sec:bsp-isomorphism kısmı uzayları izomorfizmalarla karşılaştırır.

::: check chk:bsp-examples
1. $x = (2^{-k})_{k \ge 1}$ için $\lVert x \rVert_1$, $\lVert x \rVert_2$ ve $\lVert x \rVert_\infty$ değerlerini bulun.
2. $\ell^2$ içinde olup $\ell^1$ içinde olmayan bir dizi verin.
3. $[0, 1]$ üzerinde $f(x) = \max(0, 1 - nx)$ için $\lVert f \rVert_\infty$ ve $\lVert f \rVert_1$ değerlerini bulun. $n \to \infty$ iken ne olur?
:::
