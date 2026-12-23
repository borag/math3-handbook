---
title: "Alıştırmalar"
source: content/T3-analytic-number-theory/11-bombieri-vinogradov/exercises.md
source_hash: "20cd7258"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:anbv-trivial {level=1}
$x \ge 3$ ve $Q \le \sqrt x$ olsun.

1. Her sınıftaki terimleri sayın ve $\sum_{q \le Q} E^*(x, q) = O(x \log^2 x)$ olduğunu gösterin.
2. @thm:anls-brun-titchmarsh teoremini kullanın ve toplamın $O(x \log x)$ olduğunu gösterin. @thm:anbv-bombieri-vinogradov ne kadar kazandırmalıdır?
:::

::: exercise exr:anbv-from-grh {level=1}
Genelleştirilmiş Riemann hipotezinin, $B = A + 2$ ve mutlak bir sabit ile @eq:anbv-bombieri-vinogradov eşitliğini gerektirdiğini gösterin.
:::

::: exercise exr:anbv-totient-sum {level=1}
$Q \ge 2$ için $\sum_{q \le Q} \frac{1}{\varphi(q)} = O(\log Q)$ olduğunu, $p \le Q$ asalları üzerinden bir Euler çarpımı ve Mertens formülü ile gösterin. @lem:anbv-phi-sum lemmasını kullanmayın.
:::

::: exercise exr:anbv-zeta-product {level=1}
$\prod_p \big( 1 + \frac{1}{p(p - 1)} \big) = \frac{\zeta(2) \zeta(3)}{\zeta(6)}$ olduğunu gösterin ve $p \le 7$ üzerinden çarpımı hesaplayın.
:::

::: exercise exr:anbv-theta-cost {level=2}
1. Asal kuvvetlerini sayın ve $2 \le y \le x$ ile bütün $q$ ve $a$ için $0 \le \psi(y; q, a) - \theta(y; q, a) = O(\sqrt x \log x)$ olduğunu gösterin. Logaritmayı nerede kazanabilirsiniz?
2. Bu fark $q = 8$ ve $a = 1$ için neden neredeyse $q = 1$ için olduğu kadar büyüktür? $q = 8$ ve $a = 3$ için yaklaşık olarak nedir?
:::

::: exercise exr:anbv-abel {level=2}
$f(q) \ge 0$ ve $F(t) = \sum_{q \le t} \frac{q}{\varphi(q)} f(q)$ olsun. $\sum_{R < q \le Q} \frac{f(q)}{\varphi(q)}$ toplamını $F$ ve bir integral ile yazın. @eq:anbv-large-conductors sınırını @thm:anbv-vaughan-mean teoreminden, bloklar kullanmadan çıkarın.
:::

::: exercise exr:anbv-sieve-weight {level=2}
1. $q$ karesiz olsun. En küçük ortak katı $q$ olan kaç $(d, d')$ pozitif tam sayı ikilisi vardır?
2. $A > 0$ ve $B = 2A + 15$ olsun. $x \ge 3$ ve $Q \le \sqrt x \, (\log x)^{-B}$ için $\sum_{q \le Q} \mu(q)^2 3^{\omega(q)} E^*(x, q) = O_A\big( x (\log x)^{-A} \big)$ olduğunu gösterin.
:::

::: exercise exr:anbv-squarefree-shift {level=2}
$p - 1$'in karesiz olduğu $p \le x$ asallarının sayısının $\operatorname{li}(x) \prod_p \big( 1 - \frac{1}{p(p - 1)} \big) + O_A\big( x (\log x)^{-A} \big)$ olduğunu @cor:anbv-pi-form ile gösterin. Hangi modüller ortaya çıkar?
:::

::: exercise exr:anbv-omega-shift {level=2}
$x \ge 3$ için $\sum_{p \le x} \omega(p - 1) = \pi(x) \log\log x + O(\pi(x))$ olduğunu gösterin. $x^{1/3}$'ten büyük asal çarpanlar için bir teorem gerekmez.
:::

::: exercise exr:anbv-phi-shift {level=2}
Her $A > 0$ ve $x \ge 3$ için şunu gösterin:
$$ \sum_{p \le x} \frac{\varphi(p - 1)}{p - 1} = \operatorname{li}(x) \prod_p \Big( 1 - \frac{1}{p(p - 1)} \Big) + O_A\Big( \frac{x}{(\log x)^A} \Big) . $$
:::

::: exercise exr:anbv-almost-all {level=2}
$A \ge 1$, $x \ge 3$ ve $Q \le \sqrt x \, (\log x)^{-2A - 5}$ olsun. En çok $O_A\big( Q (\log x)^{-A} \big)$ istisna dışında, bütün $q \le Q$'lar için $E^*(x, q) \le \frac{x}{\varphi(q) (\log x)^A}$ olduğunu gösterin.
:::

::: exercise exr:anbv-fixed-class {level=2}
@thm:anbv-bombieri-vinogradov içindeki toplamın size yalnızca $a = 1$ için gerektiğini varsayın. İspatın üzerinden gidin. Hangi adım kolaylaşır? $a$ üzerinden maksimum nerede kaybolur ve orada neden hiçbir maliyeti yoktur?
:::

::: exercise exr:anbv-least-prime {level=3}
$P(q)$, $q$ ile aralarında asal her sınıfın bir $p \le P(q)$ asalı içermesini sağlayan en küçük sayı olsun. Şu koşulu sağlayan bir $B$ bulunduğunu gösterin: en çok $O\big( \frac{Q}{\log^2 Q} \big)$ istisna dışında, bütün $q \le Q$'lar için $P(q) \le q^2 (\log q)^B$'dir. $Q_1$ ile $2Q_1$ arasındaki $q$'ler için @exr:anbv-almost-all alıştırmasını $A = 2$ ile kullanın.
:::

::: exercise exr:anbv-prime-plus-product {level=3}
$R(n)$, $p$ bir asal ve $a, b \ge 1$ tam sayılar olmak üzere, $n = p + ab$ yazmanın yollarının sayısı olsun. $n \ge 16$ için şunu gösterin:
$$ R(n) = C(n) \, n + O\Big( \frac{n (\log\log n)^2}{\log n} \Big) , \qquad C(n) = \prod_{p \nmid n} \Big( 1 + \frac{1}{p(p - 1)} \Big) \prod_{p \mid n} \Big( 1 - \frac1p \Big) . $$
İspat, @cor:anbv-pi-form içindeki $y$ üzerinden maksimumu nerede kullanır?
:::

::: exercise exr:anbv-bdh-asymptotic {level=3}
$V(x)$, @eq:anbv-bdh eşitliğinin $Q = x$ için sol tarafı olsun. $x \ge 10$ için $V(x) = x^2 \log x + O(x^2 \log\log x)$ olduğunu şu adımlarla gösterin.

1. Kareyi açın. $V(x)$'in, $O(x^2)$ farkıyla, $q \le x$ ve $m, n \le x$ üzerinden, $m \equiv n \pmod q$ ve $\gcd(mn, q) = 1$ koşullarıyla alınan $\sum \Lambda(m) \Lambda(n)$ eksi $C x^2 \log x$ olduğunu gösterin.
2. $m = n$ olan terimlerin $x^2 \log x + O(x^2)$ verdiğini gösterin.
3. $m \ne n$ olan terimlerin, $O(x)$ farkıyla, $2 \sum_{m < n} \Lambda(m) \Lambda(n) \tau(n - m)$ verdiğini gösterin.
4. Bu toplamı, her $m$ için @thm:anbv-titchmarsh yöntemiyle hesaplayın.
:::

::: exercise exr:anbv-gallagher {level=4 source=gallagher1968}
Gallagher'ın notu, teoremi sıfırlar olmadan ve Vaughan özdeşliği olmadan ispatlar.

1. $L = L(s, \chi)$ olsun ve $G$ herhangi bir fonksiyon olsun. $\frac{L'}{L} = \frac{L'}{L} (1 - LG)^2 + 2L'G - L' L G^2$ olduğunu kontrol edin.
2. $x \ge 3$, $1 \le z \le x$ ve $G(s, \chi) = \sum_{n \le z} \mu(n) \chi(n) n^{-s}$ olsun. $\operatorname{Re} s = 1 + \frac{1}{\log x}$ ve $R \ge 1$ için şunu gösterin:
$$ \sum_{r \le R} \frac{r}{\varphi(r)} {\sum_{\chi \bmod r}}^{\!\!*} \, |1 - L(s, \chi) G(s, \chi)|^2 = O\Big( \Big( 1 + \frac{R^2}{z} \Big) \log^5 x \Big) . $$
3. Notu okuyun. Üç parçanın her birini hangi doğru üzerinde integrallemektedir ve orada hangi ortalama değerlere gereksinimi vardır? Kısım 11.3'teki dört toplamla karşılaştırın.
:::

::: exercise exr:anbv-compute {level=2 compute=true}
Kısım 11.1'deki tabloyu $x = 10^7$ ve $Q = 10, 100, 1000, 3162$ için yapın. Payları $x = 10^6$ için olanlarla karşılaştırın.
:::

::: exercise exr:anbv-lean {level=2 lean=true}
@lem:anbv-reduction içindeki ilk sınırı Lean'de ifade edin ve ispatlayın. $\chi$, $q \ge 1$ modülünde bir Dirichlet karakteri olsun. $\sum_{n \le N} \Lambda(n) \chi(n)$ ile $\sum_{n \le N} \Lambda(n) \chi^*(n)$ toplamlarının farkı en çok, $q$ ile aralarında asal olmayan $n \le N$'ler üzerinden $\Lambda(n)$'nin toplamıdır.
:::

## Konuşalım

- “$q$ üzerinden ortalama olarak” sözü tek bir kötü modülü gizleyebilir. Kötü bir modül hangi uygulamaları bozar, hangilerini bozmaz?
- Genelleştirilmiş Riemann hipotezi ile teorem, hataların toplamı için aynı $\frac12$ üssüne ulaşır. Her biri, öbürünün söylemediği neyi söyler?
- Proje: hataları yalnızca $a = 1$ için, $\sqrt x$'in ötesindeki modüllerde hesaplayın. Toplam, en büyük hataların toplamına kıyasla nasıl büyür?
