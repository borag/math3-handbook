---
title: Alıştırmalar
source: content/N1-calculus/03-completeness/exercises.md
source_hash: "4eeecb4a"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:cpl-recursions {level=1}
Her dizinin monoton ve sınırlı olduğunu gösterin ve limitini bulun. @ex:cpl-sqrt-recursion içindeki üç adımı izleyin.

1. $a_1 = 1$ ve $a_{n+1} = (a_n + 6)/3$.
2. $a_1 = 0$ ve $a_{n+1} = \sqrt{6 + a_n}$.
3. $a_1 = \tfrac12$ ve $a_{n+1} = a_n^2$.
:::

::: exercise exr:cpl-divergence {level=1}
Her dizinin ıraksadığını gösterin. Limitleri farklı iki alt dizi bulun ya da sınırlı olmayan bir alt dizi bulun.

1. $a_n = (-1)^n \, n / (n + 1)$.
2. $a_n = \cos(2 n \pi / 3)$.
3. $a_n = \sin(n \pi / 4) + 1/n$.
4. $a_n = n \sin^2(n \pi / 2)$.
:::

::: exercise exr:cpl-limsup-compute {level=1}
Her dizi için $\sup_n a_n$, $\inf_n a_n$, $\limsup a_n$ ve $\liminf a_n$ değerlerini bulun. Supremum ile infimumun dizinin terimi olup olmadığını söyleyin.

1. $a_n = (-1)^n (2 - 1/n)$.
2. $a_n = (-1)^{n(n+1)/2}$.
3. $a_n = r_n (1 + 1/n)$, burada $r_n \in \{0, 1, 2\}$, $n$'nin 3'e bölümünden kalandır.
:::

::: exercise exr:cpl-cauchy-check {level=1}
@def:cauchy-sequence ya da @prop:cpl-geometric-steps yardımıyla hangi dizilerin Cauchy dizisi olduğuna karar verin.

1. $a_n = (n + 1)/n$.
2. $a_n = (-1)^n$.
3. $a_n = \sum_{k=1}^{n} 1/k!$. $(n+1)! \ge 2^n$ eşitsizliğini kullanın.
4. $a_n = \sum_{k=1}^{n} 1/\sqrt{k}$.
:::

::: exercise exr:cpl-e-variants {level=2}
Her limiti @def:euler-number ve limitlerin cebiri yardımıyla bulun.

1. $(1 + 1/n)^{2n}$.
2. $(1 + 1/n)^{n + 5}$.
3. $(1 - 1/n)^n$. $1 - 1/n = (n - 1)/n$ yazın ve $f_{n-1}$ ile karşılaştırın.
4. $(1 + 1/(2n))^n$. Karesini alın ve @exr:seq-root-limit alıştırmasını kullanın.
:::

::: exercise exr:cpl-e-bounds {level=2}
1. $2.5 < e < 3$ olduğunu ispatlamak için $e_n < e < f_n$ eşitsizliğini kullanın. Her sınır için hangi $n$ gerekir?
2. Hangi $n$ için @eq:cpl-e-bounds, $e$ sayısını $10^{-3}$ hata payı içinde verir?
3. $e$ sayısının hiçbir $n$ için $f_n$ ya da $e_n$ biçiminde olmadığını gösterin.
:::

::: exercise exr:cpl-heron-compute {level=2 compute=true}
Heron yinelemesini kesin kesirler üzerinde, elle ya da @sec:cpl-monotone içindeki `Heron` ile kullanın.

1. $c = 10$ ve $x_1 = 3$ için $x_1, \dots, x_4$ değerlerini ve $x_n^2 - 10$ sapmalarını hesaplayın.
2. $c = 5$ ve $x_1 = 2$ için aynısını yapın.
3. $c = 10$ için $x_1 = 1$ ile başlayın. $x_2$ neden $x_1$'den çok daha kötüdür ve $3.2$'nin altına geri dönmek kaç adım sürer?
4. $n \ge 2$ için $x_{n+1} - \sqrt{c} \le (x_n - \sqrt{c})^2 / (2 \sqrt{c})$ olduğunu göstermek için @eq:cpl-heron-error eşitliğini kullanın. $c = 10$ için $x_4$'ün kaç ondalık basamağı doğrudur?
:::

::: exercise exr:cpl-pell-recursion {level=2}
$a_1 = 0$ ve $a_{n+1} = 1/(2 + a_n)$ olsun.

1. $a_1$'den $a_6$'ya kadar olan terimleri kesir olarak hesaplayın. Dizi monoton mudur?
2. $0 \le a_n \le \tfrac12$ ve $n \ge 2$ için $\lvert a_{n+1} - a_n \rvert \le \tfrac14 \lvert a_n - a_{n-1} \rvert$ olduğunu gösterin.
3. @prop:cpl-geometric-steps yardımıyla $(a_n)$ dizisinin yakınsadığını gösterin ve limitini bulun.
:::

::: exercise exr:cpl-nested-roots {level=2}
$c > 0$, $a_1 = \sqrt{c}$ ve $a_{n+1} = \sqrt{c + a_n}$ olsun. $(a_n)$ dizisinin $\tfrac12 (1 + \sqrt{1 + 4c})$ değerine yakınsadığını ispatlayın. $c = 2$ için bu, başlangıcı farklı olan @ex:cpl-sqrt-recursion örneğidir. $c = 6$ ve $c = 12$ için limit nedir?
:::

::: exercise exr:cpl-subsequence-tests {level=2}
1. $(a_n)$ monoton olsun ve bir alt dizisi $L$ değerine yakınsasın. $a_n \to L$ olduğunu ispatlayın.
2. $(a_n)$ sınırlı olsun ve yakınsak her alt dizisi aynı $L$ değerine yakınsasın. $a_n \to L$ olduğunu ispatlayın. İpucu: değilse, bir $\varepsilon > 0$ ve $L$'ye uzaklığı hep en az $\varepsilon$ kalan bir alt dizi bulun ve ona @thm:bolzano-weierstrass uygulayın.
3. Madde 2'nin sınırlı olmayan diziler için geçerli olmadığını bir örnekle gösterin.
:::

::: exercise exr:cpl-limsup-sum {level=3}
$(a_n)$ ve $(b_n)$ sınırlı olsun.

1. $\limsup (a_n + b_n) \le \limsup a_n + \limsup b_n$ olduğunu ispatlayın.
2. Eşitsizliğin kesin olduğu bir örnek verin.
3. $(b_n)$ yakınsaksa eşitliğin geçerli olduğunu ispatlayın.
4. $\liminf a_n = -\limsup (-a_n)$ olduğunu ispatlayın.
:::

::: exercise exr:cpl-subsequential-limits {level=3}
$(a_n)$ sınırlı olsun ve $E$, $(a_n)$ dizisinin yakınsak alt dizilerinin bütün limitlerinin kümesi olsun.

1. $a_n = (-1)^n (1 + 1/n)$ için, $a_n = 1/n$ için ve @exr:cpl-limsup-compute alıştırmasının 3. maddesindeki dizi için $E$ kümesini bulun.
2. $\limsup a_n$ değerinin $E$ kümesinin en büyük elemanı olduğunu ispatlayın.
3. $E$ kümesinin kapalı olduğunu ispatlayın: her $k$ için $x_k \in E$ ve $x_k \to x$ ise $x \in E$.
4. $E = [0, 1]$ olan bir dizi bulun.
:::

::: exercise exr:cpl-mct-implies-complete {level=3}
$F$, Arşimet özelliğine sahip bir sıralı cisim olsun ve üstten sınırlı her artan dizi $F$ içinde yakınsasın. $F$ cisminin tam olduğunu ispatlayın: üstten sınırlı her boş olmayan $A \subseteq F$ kümesinin bir supremumu vardır.
:::

::: exercise exr:cpl-cauchy-implies-complete {level=3}
$F$, Arşimet özelliğine sahip bir sıralı cisim olsun ve her Cauchy dizisi $F$ içinde yakınsasın. $F$ cisminin tam olduğunu ispatlayın. @exr:cpl-mct-implies-complete alıştırmasındaki aralıkları kullanın.
:::

::: exercise exr:cpl-root-test-limsup {level=3}
$a_n \ge 0$ ve $q = \limsup \sqrt[n]{a_n}$ olsun; $q$ sonlu olsun.

1. $q < 1$ ise $\sum a_n$ serisinin yakınsadığını, $q > 1$ ise ıraksadığını ispatlayın. Yararlanacağınız sonuç: @prop:limsup-characterization.
2. Çift $n$ için $a_n = 2^{-n}$ ve tek $n$ için $a_n = 3^{-n}$ olsun. $\sqrt[n]{a_n}$ dizisinin limiti olmadığını gösterin, $q$ değerini bulun ve $\sum a_n$ serisinin yakınsayıp yakınsamadığına karar verin.
:::

::: exercise exr:cpl-sin-n-dense {level=4 source=hardy2008}
$[-1, 1]$ aralığındaki her $y$ sayısının $(\sin n)$ dizisinin bir alt dizisinin limiti olduğunu ispatlayın. Özellikle $\limsup \sin n = 1$ ve $\liminf \sin n = -1$ olur. $\pi$ sayısının irrasyonel olduğunu kullanabilirsiniz; bunu Bölüm 16 ispatlar. Ana adım, Kronecker'in 1884 tarihli teoreminin bir özel durumudur [@hardy2008, Bölüm 23]: $n \ge 1$ ve $m$ tam sayıları için $n - 2\pi m$ sayıları her gerçek sayıya istediğiniz kadar yaklaşır. Güvercin yuvası ilkesiyle başlayın: $k = 1, \dots, N + 1$ için $k / (2\pi)$ sayılarının kesirli kısımları arasında, birbirine uzaklığı en fazla $1/N$ olan iki tanesi vardır.
:::

## Konuşalım

- Monoton yakınsaklık teoreminin $\mathbb{Q}$ içinde neden geçerli olmadığını bir arkadaşınıza açıklayın. Örnek olarak Heron'un $\tfrac32, \tfrac{17}{12}, \tfrac{577}{408}$ sayılarını kullanın.
- Bileşik faiz $(1 + 1/n)^n$ ifadesini verir. Banka faizi her saniye eklerse ne ödeyeceğini ve tutarın neden sınırsız büyümediğini tartışın.
- @thm:bolzano-weierstrass için ikiye bölmeyle yapılan ispat limiti hesaplamak için bir yöntem vermez. Böyle bir ispatın hesaplayan bir ispat kadar iyi olup olmadığını tartışın. Bir bilgisayar bu ispatı izleyebilir mi?
- Tamlığın bu bölümdeki üç biçimini karşılaştırın: monoton yakınsaklık, Bolzano-Weierstrass ve Cauchy ölçütü. Aksiyom olarak hangisini seçerdiniz ve neden?
- Küçük bir proje: $\sqrt{2}$ için Heron yinelemesini kayan noktalı sayılarla çalıştırın ve $x_n^2 - 2$ sapmasını izleyin. Kaç adımdan sonra düşmeyi bırakır ve neden?
