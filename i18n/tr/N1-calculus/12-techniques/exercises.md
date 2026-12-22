---
title: Alıştırmalar
source: content/N1-calculus/12-techniques/exercises.md
source_hash: "b1a44c94"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:tech-table-practice {level=1}
@sec:tech-table içindeki tabloyu ve onu genişleten üç kuralı kullanarak integralleri hesaplayın.

1. $\int_0^1 (e^x + 2x) \, dx$
2. $\int_0^{\pi/4} \cos 2x \, dx$
3. $\int_1^e \frac{\ln x}{x} \, dx$
4. $\int_0^1 2x \, e^{x^2} \, dx$
5. $\int_0^3 \frac{dx}{\sqrt{1 + x}}$
:::

::: exercise exr:tech-parts-practice {level=1}
İntegralleri kısmi integrasyonla hesaplayın.

1. $\int_0^1 x \, e^x \, dx$
2. $\int_1^e x \ln x \, dx$
3. $\int_0^\pi x^2 \sin x \, dx$
4. $\int_0^{\pi/2} e^x \cos x \, dx$
:::

::: exercise exr:tech-pf-practice {level=1}
İntegralleri basit kesirlere ayırarak hesaplayın.

1. $\int_2^3 \frac{dx}{x^2 - 1}$
2. $\int_0^1 \frac{x^2}{x + 1} \, dx$
3. $\int_1^2 \frac{dx}{x^2 (x + 1)}$
4. $\int_0^1 \frac{dx}{x^2 + x + 1}$. Tam kareye tamamlayın ve $\arctan \sqrt 3 = \pi/3$ ile $\arctan(1/\sqrt 3) = \pi/6$ değerlerini kullanın (@exr:elem-special-values).
:::

::: exercise exr:tech-improper-practice {level=1}
Her has olmayan integralin yakınsak olup olmadığına karar verin. Yakınsaksa değerini hesaplayın.

1. $\int_1^\infty \frac{dx}{x^3}$
2. $\int_0^1 \ln x \, dx$
3. $\int_0^\infty x \, e^{-x} \, dx$
4. $\int_2^\infty \frac{dx}{x \ln x}$
5. $\int_{-1}^{1} \frac{dx}{x^2}$
:::

::: exercise exr:tech-trig-powers {level=2}
@eq:tech-half-angle denklemini kullanarak integralleri hesaplayın.

1. $\int_0^{\pi/2} \sin^4 x \, dx$
2. $\int_0^{\pi/2} \cos^5 x \, dx$. $\cos^5 = (1 - \sin^2)^2 \cos$ yazın.
3. $\int_0^{\pi} \sin^2 x \cos^2 x \, dx$
:::

::: exercise exr:tech-weierstrass {level=2}
$t \in \mathbb{R}$ için $g(t) = 2 \arctan t$ olsun.

1. $\cos g(t) = \frac{1 - t^2}{1 + t^2}$ ve $\sin g(t) = \frac{2t}{1 + t^2}$ olduğunu gösterin. @prop:elem-addition sonucundan çıkan $\cos 2\theta = \frac{1 - \tan^2 \theta}{1 + \tan^2 \theta}$ ve $\sin 2\theta = \frac{2 \tan \theta}{1 + \tan^2 \theta}$ eşitliklerini kullanın.
2. $x = g(t)$ değişken değiştirmesiyle $\int_0^{\pi/2} \frac{dx}{2 + \cos x}$ integralini hesaplayın.
3. Bu değişken değiştirmenin, $\sin x$ ve $\cos x$ ifadelerinin her rasyonel fonksiyonunun integralini neden $t$'nin bir rasyonel fonksiyonunun integraline dönüştürdüğünü açıklayın.
:::

::: exercise exr:tech-quadratic-recursion {level=2}
Her $k \ge 1$ tam sayısı için $J_k = \int_0^1 \frac{dx}{(1 + x^2)^k}$ olsun.

1. $1 \cdot (1 + x^2)^{-k}$ ifadesinin kısmi integrasyonla integralini alın ve $2k \, J_{k+1} = 2^{-k} + (2k - 1) J_k$ olduğunu gösterin.
2. $J_1$, $J_2$ ve $J_3$ değerlerini hesaplayın. $J_2$ değerini @ex:tech-tan-substitution ile karşılaştırın.
3. Aynı yolla, $(1 + x^2)^{-k-1}$ ifadesinin bir ters türevinin, $\frac{x}{2k (1 + x^2)^k}$ ile $(1 + x^2)^{-k}$ ifadesinin bir ters türevinin $\frac{2k - 1}{2k}$ katının toplamı olduğunu gösterin.
:::

::: exercise exr:tech-sin-over-x {level=2}
1. $[1, b]$ üzerinde kısmi integrasyon yapın ve $\int_1^\infty \frac{\sin x}{x} \, dx$ integralinin yakınsak olduğunu gösterin.
2. $|\sin x| \ge \sin^2 x = \frac{1 - \cos 2x}{2}$ olduğunu gösterin ve $\int_1^\infty \frac{|\sin x|}{x} \, dx$ integralinin ıraksak olduğunu çıkarın.
3. $\frac{\sin x}{x}$ fonksiyonu $x \to 0^+$ iken 1'e yakınsar. $\int_0^\infty \frac{\sin x}{x} \, dx$ integralinin neden yakınsak olduğunu, ama mutlak yakınsak olmadığını açıklayın.
:::

::: exercise exr:tech-gamma-recursion {level=2}
1. Her gerçek $x > 0$ için $\Gamma(x + 1) = x \, \Gamma(x)$ olduğunu gösterin. $0 < c < b$ olmak üzere $[c, b]$ üzerinde kısmi integrasyon yapın ve $\infty$'daki limit için @prop:exp-dominates-polynomials sonucunu kullanın.
2. $\Gamma(\tfrac52)$ ve $\Gamma(\tfrac72)$ değerlerini hesaplayın.
3. Her $n \ge 0$ tam sayısı için $\Gamma(n + \tfrac12) = \frac{(2n)!}{4^n \, n!} \sqrt \pi$ olduğunu gösterin.
:::

::: exercise exr:tech-which-converge {level=2}
Her has olmayan integralin yakınsak olup olmadığına karar verin. Yapabildiğiniz yerde değerini hesaplayın.

1. $\int_1^\infty \frac{dx}{x \sqrt{1 + x}}$
2. $\int_0^1 \frac{dx}{x (1 + x)}$
3. $\int_0^\infty \frac{dx}{\sqrt x \, (1 + x)}$. $x = u^2$ değişken değiştirmesini yapın.
4. $\int_0^1 \frac{\ln x}{\sqrt x} \, dx$
5. $\int_1^\infty \frac{\ln x}{x^2} \, dx$
6. $\int_0^{\pi/2} \frac{dx}{\sin x}$. $x \ge 0$ için $\sin x \le x$ eşitsizliğini kullanın.
:::

::: exercise exr:tech-tail-not-zero {level=2}
1. $[1, \infty)$ üzerinde, her $n \ge 2$ tam sayısı için $f(n) = 1$ olan ve $\int_1^\infty f$ integrali yakınsak olan, sürekli bir $f \ge 0$ fonksiyonu oluşturun. Her $n$ noktasında yüksekliği 1, alanı $1/n^2$ olan bir üçgen kullanın.
2. $f \ge 0$ fonksiyonu $[a, \infty)$ üzerinde azalansa ve $\int_a^\infty f$ yakınsaksa, $x \to \infty$ iken $f(x) \to 0$ olduğunu gösterin. $f(x)$ değerini $\frac{2}{x - a} \int_{(a+x)/2}^{x} f$ ile karşılaştırın.
3. $\int_a^\infty f$ yakınsaksa ve $f(x)$, $x \to \infty$ iken bir $L$ limitine yakınsıyorsa, $L = 0$ olduğunu gösterin.
:::

::: exercise exr:tech-zeta-tails {level=2}
@eq:tech-tail-bounds denklemini kullanın.

1. Kuyruğun $10^{-6}$'nın altında kalması için $\sum 1/k^2$ serisinin kaç terimi gerekir?
2. $\sum_{k=1}^{n} \frac{1}{k^2} + \frac{1}{n + 1} \le \sum_{k=1}^{\infty} \frac{1}{k^2} \le \sum_{k=1}^{n} \frac{1}{k^2} + \frac1n$ olduğunu gösterin. Bu aralık $n = 1000$ için ne kadar geniştir?
3. Kuyruğun $10^{-6}$'nın altında kalması için $\sum 1/k^4$ serisinin kaç terimi gerekir?
:::

::: exercise exr:tech-harmonic-compute {level=2 compute=true}
@sec:tech-integral-test içindeki programı kullanın ya da kendi programınızı yazın.

1. $n = 10, 100, 1000, 10^4, 10^5, 10^6$ için $H_n - \ln n$ değerlerini yazdırın ve $\varepsilon_n$ hatalarının $\frac{1}{2n}$'ye yakın olduğunu kontrol edin.
2. $H_n \ge 10$ olacak en küçük $n$ değerini bulun ve $e^{10 - \gamma}$ ile karşılaştırın.
3. Program terimleri $k = n$ değerinden $k = 1$ değerine doğru toplar. $n = 10^7$ için terimleri 32 bitlik kayan noktalı sayılarla ters sırayla toplayın ve sonuçları karşılaştırın. Farkı açıklayın.
:::

::: exercise exr:tech-gaussian-moments {level=2}
1. Kısmi integrasyon yapın ve $\int_{-\infty}^{\infty} x^2 e^{-x^2} \, dx = \frac{\sqrt \pi}{2}$ olduğunu gösterin.
2. Her $n \ge 0$ tam sayısı için $\int_0^\infty x^{2n} e^{-x^2} \, dx = \frac12 \Gamma(n + \tfrac12)$ olduğunu gösterin. $t = x^2$ değişken değiştirmesini yapın.
3. $\int_{-\infty}^{\infty} x^2 \frac{e^{-x^2/2}}{\sqrt{2\pi}} \, dx = 1$ olduğunu gösterin. Olasılık cildinde bu, @ex:tech-normal-density içindeki normal dağılımın varyansının 1 olduğu anlamına gelir.
:::

::: exercise exr:tech-limit-comparison {level=2}
$f$ ve $g$, $[a, \infty)$ üzerinde sürekli ve pozitif olsun ve bir $L > 0$ için $x \to \infty$ iken $f(x)/g(x) \to L$ olsun.

1. $\int_a^\infty f$ integralinin ancak ve ancak $\int_a^\infty g$ yakınsaksa yakınsadığını gösterin. Büyük $x$ için $\frac L2 g \le f \le 2L g$ eşitsizliğiyle birlikte @prop:improper-comparison sonucunu kullanın.
2. $\int_1^\infty \frac{dx}{\sqrt{x^3 + 1}}$ ve $\int_1^\infty \frac{x + 1}{x^2 + 5} \, dx$ integrallerinin yakınsaklığına karar verin.
3. $\int_1^\infty \frac{\sqrt{x + 1} - \sqrt x}{x} \, dx$ integralinin yakınsaklığına karar verin.
:::

::: exercise exr:tech-euler-constant {level=3}
@sec:tech-integral-test içindeki gibi $d_n = H_n - \ln n$ ve $\varepsilon_n = d_n - \gamma$ olsun. $k \ge 1$ için $t_k = \frac12 \big( \frac1k + \frac{1}{k + 1} \big) - \int_k^{k+1} \frac{dx}{x}$ olsun. Bu, kiriş ile $1/x$ grafiği arasındaki alandır.

1. $d_k - d_{k+1} = \frac12 \big( \frac1k - \frac{1}{k + 1} \big) - t_k$ olduğunu gösterin ve $\varepsilon_n = \frac{1}{2n} - \sum_{k \ge n} t_k$ eşitliğini çıkarın.
2. Dışbükeyliği kullanarak $t_k \ge 0$ olduğunu ve $\int_k^{k+1} \frac{dx}{x} \ge \frac{2}{2k + 1}$ olduğunu gösterin; sağ taraf orta noktadaki değerdir. $0 \le t_k \le \frac{1}{2k (k + 1)(2k + 1)}$ eşitsizliğini çıkarın.
3. $\frac{1}{2k (k + 1)(2k + 1)} \le \frac18 \big( \frac{1}{k^2} - \frac{1}{(k + 1)^2} \big)$ olduğunu gösterin ve $\frac{1}{2n} - \frac{1}{8n^2} \le \varepsilon_n \le \frac{1}{2n}$ eşitsizliğini çıkarın.
4. $H_{10} - \ln 10 \approx 0.6263832$ değeriyle $0.5763 < \gamma < 0.5777$ olduğunu gösterin.
:::

::: exercise exr:tech-central-binomial {level=3}
$W_n$, @eq:tech-wallis-integrals denklemindeki integraller olsun.

1. Her $n \ge 1$ için $n \, W_n W_{n-1} = \frac\pi2$ olduğunu gösterin.
2. $W_{2n} = \frac\pi2 \binom{2n}{n} 4^{-n}$ olduğunu gösterin.
3. $W_{2n+1} \le W_{2n} \le W_{2n-1}$ eşitsizliğini kullanarak şunu gösterin:
$$ \frac{4^n}{\sqrt{\pi (n + \frac12)}} \le \binom{2n}{n} \le \frac{4^n}{\sqrt{\pi n}} . $$
4. $\binom{20}{10} = 184\,756$ olduğu $n = 10$ için sınırları kontrol edin.
:::

::: exercise exr:tech-dirichlet-test {level=3}
$f$, $[a, \infty)$ üzerinde sürekli olsun ve $F(x) = \int_a^x f$ fonksiyonu sınırlı olsun, yani $|F| \le M$ olsun. $g$, $[a, \infty)$ üzerinde sürekli türevi olan, azalan ve 0'a yakınsayan bir fonksiyon olsun.

1. Kısmi integrasyon yapın ve $\int_a^\infty f g$ integralinin yakınsak olduğunu gösterin. $|F g'| \le -M g'$ eşitsizliğini ve @prop:improper-comparison sonucunu kullanın.
2. Her $p > 0$ için $\int_1^\infty \frac{\sin x}{x^p} \, dx$ integralinin yakınsak olduğunu çıkarın.
3. Hangi $p > 0$ değerleri için mutlak yakınsaktır?
:::

::: exercise exr:tech-stirling-bounds {level=4 source=stirling1730}
@thm:stirling ispatındaki gibi $a_k = (k + \tfrac12) \ln(1 + \tfrac1k) - 1$ olsun.

1. $r_n = \frac{n!}{\sqrt{2\pi n} \, (n/e)^n}$ oranının $e^{\sum_{k \ge n} a_k}$ olduğunu gösterin.
2. $a_k \le \frac{1}{12 k (k + 1)}$ olduğunu gösterin.
3. Her $n \ge 1$ için $1 \le r_n \le e^{1/(12n)}$ olduğunu çıkarın.
4. $\sqrt{100\pi} \, (50/e)^{50}$ değerini ve bunun $e^{1/600}$ katını hesaplayın, ikisini de $50! \approx 3.0414 \times 10^{64}$ ile karşılaştırın. Hangi sınır daha yakındır?
:::

## Konuşalım

- @sec:tech-table içindeki tablonun her satırında bir gerekçe vardır ve @sec:tech-table, kapalı formda ters türevi olmayan integrallerle biter. Bir arkadaşınızla “kapalı form”un ne demek olduğunu ve $\ln$ ile $\arctan$ kapalı form sayılırken $\int_0^x e^{-t^2} \, dt$ ifadesinin neden sayılmadığını konuşun.
- Has olmayan integral, integrallerin bir limitidir; sonsuz seri ise toplamların bir limitidir. Bu bölümdeki sonuçlardan Bölüm 4'te bir eşi olanların listesini yapın ve hangilerinin integraller için geçersiz olduğunu bir arkadaşınıza açıklayın.
- İntegral testi bir toplamı bir integralle iki yönde karşılaştırır. İspatın neden $f$ fonksiyonunun azalan olmasını gerektirdiğini konuşun ve $\sum f(k)$ yakınsak, $\int_1^\infty f$ ıraksak olan bir $f \ge 0$ fonksiyonu bulun.
- @thm:stirling ispatında $\sqrt{2\pi}$ sabiti Wallis çarpımından gelir, o da $\sin^n$ integrallerinden gelir. Faktöriyellerle ilgili bir sorunun neden $\pi$ sayısına çıktığını konuşun.
- Küçük proje: $n = 1, \dots, 170$ için $n!$, Stirling tahmini ve bunların oranını yazdıran bir program yazın. 64 bitlik kayan noktalı sayılarda $n = 170$'ten sonra ne ters gider ve logaritmalar bunu nasıl düzeltir?
