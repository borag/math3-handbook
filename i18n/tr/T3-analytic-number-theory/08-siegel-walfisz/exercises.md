---
title: "Alıştırmalar"
source: content/T3-analytic-number-theory/08-siegel-walfisz/exercises.md
source_hash: "7b07f3a0"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:ansg-range {level=1}
$x = 10^{10}$ için @thm:ansg-siegel-walfisz teoreminin $A = 2$ ile izin verdiği en büyük $q$ nedir? $1000$ modülü hangi $x$ için aralığa girer?
:::

::: exercise exr:ansg-upper-l-one {level=1}
$q$ modülüne göre her $\chi \neq \chi_0$ karakteri için $|L(1, \chi)| \le \log q + 2$ olduğunu gösterin.
:::

::: exercise exr:ansg-small-class-numbers {level=1}
$D = -7$, $-15$ ve $-23$ için $L(1, \chi_D)$'nin değerleri $1.187410$, $1.622311$ ve $1.965202$'dir. Sınıf sayılarını bulun.
:::

::: exercise exr:ansg-two-cases {level=1}
$a = \sqrt 2^{\sqrt 2}$ olsun. $u^v$ rasyonel olan $u$, $v > 0$ irrasyonel sayılarının var olduğunu iki durumla gösterin. İspatınız hangi çifti verir?
:::

::: exercise exr:ansg-local-factors {level=2}
@lem:ansg-four-factors lemmasının 1. maddesini Euler çarpımından ispatlayın: $\chi_1(p)$ ve $\chi_2(p)$'nin bütün değerleri için $b(p^k)$'yi bulun.
:::

::: exercise exr:ansg-way-back {level=2}
$C \le 1$ ve $\varepsilon > 0$ olsun ve $q > 1$ modülüne göre her gerçek ilkel $\chi$ ve $L(s, \chi)$'nin her gerçek $\beta$ sıfırı için $\beta \le 1 - C q^{-\varepsilon}$ olduğunu varsayın. Bu $\varepsilon$ için @thm:ansg-siegel teoremini, açıkça verilmiş bir sabitle, çıkarın.
:::

::: exercise exr:ansg-pi-form {level=2}
@eq:ansg-siegel-walfisz-pi formülünü $\theta(x; q, a)$ için olan formülden ispatlayın.
:::

::: exercise exr:ansg-mobius {level=2}
@cor:ansg-mobius sonucunu ispatlayın.
:::

::: exercise exr:ansg-cubefree {level=2}
$n$, bir asal artı hiçbir $d^3 > 1$ küpünün bölmediği bir sayı olarak kaç yolla yazılabilir? Ana terimi bulun ve onu $n = 10^6$ için $73735$ sayımıyla karşılaştırın.
:::

::: exercise exr:ansg-totient-mean {level=2}
$p \le x$ asalları üzerinden $\frac{\varphi(p - 1)}{p - 1}$'in ortalama değerinin $\prod_p \big( 1 - \frac{1}{p(p - 1)} \big)$'e yakınsadığını gösterin.
:::

::: exercise exr:ansg-shifted-squarefree {level=2}
$p + 2$'nin karesiz olduğu $p \le x$ asallarının sayısının ana terimini bulun. $x = 10^6$ için böyle $58692$ asal vardır.
:::

::: exercise exr:ansg-tatuzawa {level=3}
@thm:ansg-tatuzawa teoremini ispatlayın. $\delta = \frac{\varepsilon}{48}$'i ve @eq:ansg-value-from-zero eşitsizliğini kullanın.
:::

::: exercise exr:ansg-grh-class-number {level=3}
Gerçek bir karakterli hiçbir $L(s, \chi)$'nin gerçek bir $\beta > \frac12$ sıfırı olmadığını varsayın. $D < 0$ temel diskriminantları için, hesaplayabildiğiniz bir $c > 0$ sabitiyle, $h(D) \ge \frac{c \sqrt{|D|}}{\log |D|}$ olduğunu ispatlayın.
:::

::: exercise exr:ansg-heilbronn {level=3}
Heilbronn teoremini ispatlayın: bir $L(s, \chi_1)$'in $\operatorname{Re} \rho > \frac12$ olan bir $\rho$ sıfırı varsa $D \to -\infty$ için $h(D) \to \infty$ olur. $D < -4$ için şunu kullanın: $r(n) = \sum_{d \mid n} \chi_D(d)$, bütün $(a, b, c)$ indirgenmiş formları üzerinden, $a u^2 + b u v + c v^2 = n$ olan bütün $(u, v)$'lerin sayısının yarısıdır. $\sum_n \chi_1(n) r(n) n^{-\rho} e^{-n/|D|}$'yi iki yolla inceleyin.
:::

::: exercise exr:ansg-class-number-sum {level=3}
$c' = \prod_p \big( 1 - \frac{1}{p^2(p + 1)} \big)$ olmak üzere, temel diskriminantlar üzerinden $\sum_{-X < D < 0} h(D) \sim \frac{c'}{3\pi} X^{3/2}$ olduğunu gösterin. $L(1, \chi_D)$'nin, $n$'si kare olmayan terimleri için @thm:anch-polya-vinogradov teoremini kullanın.
:::

::: exercise exr:ansg-goldfeld {level=4 source=goldfeld1974}
D. Goldfeld, Siegel teoremini tek bir sayfada ispatladı. $\chi_1$'in gerçek $\beta$ sıfırı olsun ve $F$, dört fonksiyonun çarpımı olsun. $F(s + \beta) \frac{x^s}{s(s + 1) \cdots (s + 4)}$'ün düşey bir doğru üzerinde integralini alın. @thm:ansg-siegel teoremini Taylor serileri olmadan çıkarın.
:::

::: exercise exr:ansg-compute {level=2 compute=true}
$-10^6 \le D < -4$ için $L(1, \chi_D) \log \log |D|$'nin en küçük on değerini bulun. Ne görüyorsunuz?
:::

::: exercise exr:ansg-lean {level=2 lean=true}
Bir $I$ kümesindeki bütün $i$'ler için $f(i) > 0$ olsun ve $A$ bir önerme olsun. $A$ doğruysa, bütün $i$'ler için $f(i) \ge C$ olan bir $C > 0$ vardır. $A$ yanlışsa, tek bir $i_0$ dışında bütün $i$'ler için böyle bir $C$ vardır. Bütün $i$'ler için $f(i) \ge C$ olan bir $C > 0$'ın var olduğunu Lean'de ispatlayın. İspat, $A$'nın doğru ya da yanlış olduğunu nerede kullanır?
:::

## Konuşalım

- “Bir sabit vardır” ya da “yalnızca sonlu sayıda vardır” diyen başka hangi teoremleri biliyorsunuz? İspatları bir sayı veriyor mu?
- Bir bilgisayar, $q \le 10^{10}$ modülüne göre bütün gerçek $\chi$'ler için $L(s, \chi)$'nin $[0.99, 1)$'de hiçbir sıfırını bulmuyor. Bu bölümün hangi ifadeleri iyileşir?
- *Proje:* Go programını, $n$'yi bir asal artı bir kare çarpı bir asal olarak yazmanın yollarını sayacak biçimde değiştirin. Bir ana terim tahmin edin ve onu test edin.
