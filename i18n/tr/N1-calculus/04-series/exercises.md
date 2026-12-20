---
title: Alıştırmalar
source: content/N1-calculus/04-series/exercises.md
source_hash: "d206d2be"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:ser-first-partial-sums {level=1}
$\sum_{n=1}^\infty \frac{3}{4^n}$ serisi için $s_1, s_2, s_3, s_4$ değerlerini ondalık gösterimle hesaplayın, $s_n$ için bir formül bulun ve toplamı bulun. Kaç terim $s_n$'yi $0.999$'dan büyük yapar?
:::

::: exercise exr:ser-decide-basic {level=1}
Her serinin yakınsayıp yakınsamadığına karar verin ve kullandığınız testin adını söyleyin.

1. $\sum \frac{n}{3n + 1}$.
2. $\sum \frac{1}{n^2 + n + 1}$.
3. $\sum \frac{5}{2^n}$.
4. $\sum \frac{1}{\sqrt[3]{n}}$.
5. $\sum \frac{n + 1}{n^3}$.
:::

::: exercise exr:ser-ratio-basic {level=1}
Her serinin yakınsayıp yakınsamadığına karar vermek için oran testini kullanın: $\sum \frac{n^3}{3^n}$, $\sum \frac{4^n}{n!}$, $\sum \frac{n!}{10^n}$. Üçünden hangisi için oran testi bir sonuç vermez?
:::

::: exercise exr:ser-alternating-basic {level=1}
$1 - \frac13 + \frac15 - \frac17 + \cdots$ serisinin yakınsadığını gösterin. Toplamı $10^{-2}$ hata payıyla bildiğinizden emin olmak için @thm:alternating-series-test kaç terim gerektirir? (Bölüm 16'da toplamın $\pi/4$ olduğu görülür.)
:::

::: exercise exr:ser-abs-cond {level=1}
Her serinin mutlak mı yakınsadığını, koşullu mu yakınsadığını, yoksa ıraksadığını mı söyleyin.

1. $\sum \frac{(-1)^n}{\sqrt{n}}$.
2. $\sum \frac{(-1)^n}{n^3}$.
3. $\sum (-1)^n \frac{n}{n^2 + 1}$.
4. $\sum (-1)^n \frac{2^n}{n^2}$.
:::

::: exercise exr:ser-telescoping-two {level=2}
$\frac{1}{n(n + 2)}$ ifadesini $\frac{A}{n} + \frac{B}{n + 2}$ olarak yazın. $\sum_{n=1}^\infty \frac{1}{n(n + 2)}$ için $s_n$'yi ve serinin toplamını bulun.
:::

::: exercise exr:ser-nth-root-n {level=2}
$\sqrt[n]{n} \to 1$ olduğunu gösterin. $h_n \ge 0$ olmak üzere $\sqrt[n]{n} = 1 + h_n$ yazın ve $n \ge 2$ için $n \ge \frac{n(n - 1)}{2} h_n^2$ olduğunu göstermek için binom teoremini kullanın.
:::

::: exercise exr:ser-limit-comparison {level=2}
Bu serilerin yakınsayıp yakınsamadığına karar verin.

1. $\sum \bigl(\sqrt{n + 1} - \sqrt{n}\bigr)$.
2. $\sum \frac{\sqrt{n + 1} - \sqrt{n}}{n}$.
3. $\sum \frac{1}{n^{1 + 1/n}}$.
:::

::: exercise exr:ser-condensation-log {level=2}
Bu alıştırma Bölüm 16'da tanımlanan $\ln$ fonksiyonunu kullanır; yalnızca $\ln$'nin artan olduğunu, $(1, \infty)$ üzerinde pozitif olduğunu ve $\ln 2^k = k \ln 2$ olduğunu kullanın. @prop:ser-condensation ile $\sum_{n \ge 2} \frac{1}{n \ln n}$ serisinin ıraksadığını ve $\sum_{n \ge 2} \frac{1}{n (\ln n)^2}$ serisinin yakınsadığını gösterin.
:::

::: exercise exr:ser-brackets {level=2}
$\sum a_n$ serisi $L$'ye yakınsasın ve $1 \le n_1 < n_2 < \cdots$ olsun. Terimleri $b_1 = a_1 + \dots + a_{n_1}$, $b_2 = a_{n_1 + 1} + \dots + a_{n_2}$ biçiminde ve bu şekilde sürdürerek gruplayın. $\sum b_k$ serisinin $L$'ye yakınsadığını gösterin. Karşıtının geçerli olmadığını bir örnekle gösterin.
:::

::: exercise exr:ser-error-compute {level=2 compute=true}
@sec:series-alternating kısmındaki `AlternatingSum` fonksiyonunu ya da kendi programınızı $1 - \frac13 + \frac15 - \cdots$ üzerinde kullanın (Bölüm 16'ya göre toplamı $\pi/4$'tür).

1. $10^{-2}$, $10^{-4}$ ve $10^{-6}$ toleransları için kaç terim toplar? Gerçek hataları sınırlarla karşılaştırın.
2. $\sum_{n \ge 1} \frac{1}{n^2 2^n}$ serisi üzerinde $q = \tfrac12$ ve $m = 1$ ile `RatioSum` kullanın. Bu $q$ ve $m$ değerleri neden geçerlidir? Toplamı $10^{-10}$ hata payıyla vermek için kaç terim gerekir?
:::

::: exercise exr:ser-mertens-check {level=2 compute=true}
$n \ge 0$ için $a_n = \frac{(-1)^n}{n + 1}$ ve $b_n = \frac{1}{2^n}$ olsun; böylece $\sum a_n = \ln 2$ (Bölüm 16) ve $\sum b_n = 2$ olur. Bir programla Cauchy çarpımının $c_n$ terimlerini ve $N = 10, 100, 1000$ için $C_N = c_0 + \dots + c_N$ kısmi toplamlarını hesaplayın. $2 \ln 2 \approx 1.386294$ ile karşılaştırın. $\sum a_n$ yalnızca koşullu yakınsak olduğu hâlde $C_N$'nin yakınsayacağını bölümün hangi sonucu öngörür?
:::

::: exercise exr:ser-root-stronger {level=3}
1. $a_n = 2^{-n + (-1)^n}$ olsun. $a_{n+1}/a_n$ oranlarının limitinin olmadığını, ama $\sqrt[n]{a_n} \to \tfrac12$ olduğunu gösterin. $\sum a_n$ yakınsar mı?
2. $a_n > 0$ ve $0 < q < \infty$ olmak üzere $a_{n+1}/a_n \to q$ olsun. $\sqrt[n]{a_n} \to q$ olduğunu gösterin. Demek ki oran testi ne zaman karar verirse kök testi de aynı yönde karar verir.
:::

::: exercise exr:ser-rearrange-infinity {level=3}
$1 - \frac12 + \frac13 - \frac14 + \cdots$ serisinin, kısmi toplamları sonsuza ıraksayan bir yeniden düzenlemesini bulun. Her terimin bir kez ve yalnızca bir kez göründüğünü ve kısmi toplamların sonsuza ıraksadığını ispatlayın.
:::

::: exercise exr:ser-pos-neg-parts {level=3}
Bir $x$ gerçek sayısı için $x^+ = \max(x, 0)$ ve $x^- = \max(-x, 0)$ olsun; böylece $x = x^+ - x^-$ ve $|x| = x^+ + x^-$ olur. $\sum a_n$ serisinin ancak ve ancak $\sum a_n^+$ ve $\sum a_n^-$ serilerinin ikisi de yakınsıyorsa mutlak yakınsadığını ve bu durumda $\sum a_n = \sum a_n^+ - \sum a_n^-$ olduğunu gösterin. Koşullu yakınsak bir seri için $\sum a_n^+$ ve $\sum a_n^-$ serilerinin ikisinin de ıraksadığını gösterin.
:::

::: exercise exr:ser-sqrt-terms {level=3}
$a_n \ge 0$ olsun ve $\sum a_n$ yakınsasın. $\sum \frac{\sqrt{a_n}}{n}$ serisinin yakınsadığını gösterin. $\sum \sqrt{a_n}$ serisinin ıraksayabileceğini bir örnekle gösterin.
:::

::: exercise exr:ser-n-an {level=3}
$(a_n)$ azalan olsun, $a_n \ge 0$ olsun ve $\sum a_n$ yakınsasın. $n a_n \to 0$ olduğunu gösterin. “Azalan” koşulunun gerekli olduğunu bir örnekle gösterin.
:::

::: exercise exr:ser-primes {level=4 source=aigner2018}
$p_1 = 2, p_2 = 3, p_3 = 5, \dots$ asal sayılar olsun. Erdős'ün aşağıdaki sayma yöntemiyle $\sum_i \frac{1}{p_i}$ serisinin ıraksadığını gösterin. Serinin yakınsadığını varsayın. O zaman $\sum_{i > k} \frac{1}{p_i} < \frac12$ olacak şekilde bir $k$ vardır. $p_1, \dots, p_k$ asallarına küçük, diğerlerine büyük deyin ve büyük bir $N$ seçin.

1. $1, \dots, N$ sayılarından en çok $N/2$ tanesinin büyük bir asal çarpanı olduğunu gösterin.
2. Yalnızca küçük asal çarpanları olan her $n \le N$ sayısını, $r$ farklı küçük asalların çarpımı olmak üzere $n = m^2 r$ biçiminde yazın. Böyle en çok $2^k \sqrt{N}$ sayı olduğunu gösterin.
3. Madde 1 ve 2'nin birbiriyle çeliştiği bir $N$ bulun.
:::

## Konuşalım

- Sonsuz sayıda sayıyı toplamanın ne anlama geldiğini bir arkadaşınızla tartışın. $0.999\ldots = 1$ eşitliği sayılar hakkında bir gerçek midir, yoksa bir tanım tercihi midir?
- Harmonik seri ıraksar, ama terimlerini kayan noktalı sayılarla toplayan bir bilgisayar bir noktadan sonra büyümeyi bırakır. Bunun nedenini ve bunun yakınsaklık için sayısal kanıt hakkında ne söylediğini tartışın.
- $1 - \frac12 + \frac13 - \cdots$ serisinde terimlerin sırasının neden önemli olduğunu, ama $1 - \frac14 + \frac19 - \cdots$ serisinde neden önemli olmadığını tartışın. @fig:ser-rearrangement içindeki resmi kullanın.
- @fig:ser-harmonic-blocks içindeki resimle, terimleri 0'a yakınsasa da $1 + \frac12 + \frac13 + \cdots$ toplamının neden her sınırı aştığını bir arkadaşınıza açıklayın.
- Küçük bir proje: kullanıcının seçtiği bir $c$ hedefi için @thm:riemann-rearrangement içindeki açgözlü kuralı çalıştıran bir program yazın ve kısmi toplamları çizin. $c = 2$ değerinin $0.01$ yakınında kalmak için kaç terim gerekir? $c = -1$ ile karşılaştırın.
