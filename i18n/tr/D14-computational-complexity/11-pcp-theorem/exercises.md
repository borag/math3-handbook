---
title: Alıştırmalar
source: content/D14-computational-complexity/11-pcp-theorem/exercises.md
source_hash: "a9900a2b"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:pcpg-log-questions {level=1}
$\mathrm{PCP}(0, O(\log n))$, $\mathrm{PCP}(0, c \lceil \log_2(n + 2) \rceil)$ sınıflarının bütün $c \geq 1$ sabitleri üzerinden birleşimi olsun. $\mathrm{PCP}(0, O(\log n)) = \mathrm{P}$ olduğunu gösterin.
:::

::: exercise exr:pcpg-log-coins {level=1}
$\mathrm{PCP}(O(\log n), 0) = \mathrm{P}$ olduğunu gösterin. $\mathrm{PCP}(\mathrm{poly}(n), 0)$ için ne değişir?
:::

::: exercise exr:pcpg-small-cycles {level=1}
$n \geq 1$ olsun. $n$ köşeli döngü, $n = 1$ için bir ilmek, $n = 2$ için bir paralel ayrıt çiftidir. “Farklı” kısıtıyla iki ve üç renk için sağlanmama değerini bulun.
:::

::: exercise exr:pcpg-four-ones {level=1}
$\mathbb{F}_2$ üzerindeki $x_1 + x_2 + x_3 + x_4 = 1$ denklemini, bir $z$ değişkeni daha kullanarak bir $3$-CNF formülü olarak yazın. Bir atama denklemi ihlal ediyorsa tümcelerin en az ne kadarlık bir oranını ihlal eder?
:::

::: exercise exr:pcpg-length {level=1}
$V$, $A$ kümesi için $r$ paralı ve $q$ sorulu bir doğrulayıcı olsun. Nondeterministik bir makinenin, bir $p$ polinomu için $2^{r(n)} \cdot p(n)$ zamanda $A$'ya karar verdiğini gösterin. Bu, $\mathrm{PCP}(\mathrm{poly}(n), O(1))$ hakkında ne söyler?
:::

::: exercise exr:pcpg-constants {level=1}
(a) Bir tur için $\log_{10} \kappa$'yı, $\log_{10} \beta$'yı ve $t$'nin basamak sayısını hesaplayın. (b) $\log_{10} h > 10^{388}$ ve $K > 2^{2^h}$ olduğunu gösterin. (c) $\beta$, $1$ olsaydı $t$ ne kadar büyük olurdu?
:::

::: exercise exr:pcpg-two-queries {level=2}
(a) $I$, her kısıtında $q$ bit olan bir örnek olsun. Sabit $q$ için polinom zamanda, alfabesi $\{0, 1\}^q$ olan öyle bir $G$ kısıt çizgesi kurun ki $\mathrm{val}(I) = 1$ ise $\mathrm{UNSAT}(G) = 0$ ve $\mathrm{val}(I) \leq 1 - \varepsilon$ ise $\mathrm{UNSAT}(G) \geq \frac{\varepsilon}{q}$ olsun. ($q \geq 1$ varsayın; alfabeye iki harf gerekir.) (b) $2$ bitli ve herhangi bir $0 < \varepsilon < 1$ aralıklı aralık probleminin polinom zamanda çözüldüğünü gösterin.
:::

::: exercise exr:pcpg-three-bits {level=2}
(a) Her $A \in \mathrm{NP}$ için, $x \notin A$ iken her ispatı en az $\frac{\varepsilon}{2}$ olasılıkla reddeden, $O(\log n)$ paralı, $3$ sorulu ve tamlığı $1$ olan bir doğrulayıcı olduğunu gösterin. Burada $\varepsilon$, @cor:pcpg-max-three-sat içindeki sabittir. (b) Her $A \in \mathrm{NP}$ için, $x \notin A$ iken her ispatı $\frac18$'den küçük olasılıkla kabul eden, $O(\log n)$ paralı, $3$ sorulu ve tamlığı $1$ olan bir doğrulayıcı olduğunu varsayın. $\mathrm{P} = \mathrm{NP}$ olduğunu gösterin.
:::

::: exercise exr:pcpg-no-expander {level=2}
@thm:pcpg-powering teoreminin $\lambda < d$ koşuluna gerek duyduğunu gösterin. $m \geq 2$ için $G_m$, her köşesinde bir ilmek daha olan $m$ ayrık üçgenden oluşsun ve alfabenin iki harfi olsun. İlmekler her zaman sağlanır. Birinci üçgenin ayrıtları farklı harfler, öbür ayrıtlar eşit harfler ister. (a) $d$, $\lambda(G_m)$ ve $\mathrm{UNSAT}(G_m)$'yi hesaplayın. (b) Bütün $t \geq 1$ için $\mathrm{UNSAT}(G_m^t) \leq \frac1m$ olduğunu gösterin. (c) Hiçbir $\beta > 0$'ın @eq:pcpg-powering eşitsizliğini bütün $G_m$'ler ve bütün $t$'ler için sağlamadığını gösterin.
:::

::: exercise exr:pcpg-self-correction {level=2}
$f \colon \mathbb{F}_2^k \to \mathbb{F}_2$ ve $\mathrm{dist}(f) \leq \frac18$ olsun. (a) $f$'ye uzaklığı $\mathrm{dist}(f)$ olan yalnızca bir $\ell$ doğrusal fonksiyonu olduğunu gösterin. (b) $0 < \varepsilon < 1$ olsun. Verilen bir $x$ için $\ell(x)$'i, $f$'ye $2 \lceil 8 \ln \frac1\varepsilon \rceil$ soruyla, en az $1 - \varepsilon$ olasılıkla bulun. (c) $\ell$ fonksiyonunun tamamını en az $0.99$ olasılıkla bulmak için kaç soru yeterlidir?
:::

::: exercise exr:pcpg-tensor-rank {level=2}
$f(y) = u \cdot y$ ve $g(B) = w \cdot B$ doğrusal tablolar ve $M = w - u u^T$ matrisinin rankı $r$ olsun. @sec:pcpg-exponential kısmındaki Test 2'nin tam olarak $\frac12 (1 - 2^{-r})$ olasılıkla reddettiğini gösterin. $M \neq 0$ için hangi değerler ortaya çıkabilir ve bu, @ex:pcpg-two-equations ile nasıl uyuşur?
:::

::: exercise exr:pcpg-random-functions {level=2 compute=true}
(a) Reddetme olasılığının bütün $f \colon \mathbb{F}_2^k \to \mathbb{F}_2$ fonksiyonları üzerinden ortalamasının tam olarak $\frac12$ olduğunu gösterin. (b) Her $k = 4, 6, 8, 10$ için $20$ rastgele fonksiyon seçin. Ortalama reddetme olasılığını ve doğrusal fonksiyonlara ortalama uzaklığı yazdırın. (c) Uzaklığın neden $\frac12$'ye yakınsadığını Hoeffding eşitsizliğiyle açıklayın.
:::

::: exercise exr:pcpg-parseval {level=2 lean=true}
@eq:pcpg-parseval içindeki kareler toplamını, $2^{-k}$ çarpanı olmadan, Lean'de ispatlayın. $\mathbb{F}_2^n$ üzerinde gerçek değerli bir $f$ fonksiyonu için $\bigl( \sum_x f(x) \chi_\alpha(x) \bigr)^2$'nin $\alpha$ üzerinden toplamı $2^n \sum_x f(x)^2$'dir.

```lean
import Mathlib.Data.ZMod.Basic
import Mathlib.Algebra.BigOperators.Fin
import Mathlib.Basic.Real.Basic
import Mathlib.Tactic

open Finset

def chi {n : ℕ} (a x : Fin n → ZMod 2) : ℝ := if ∑ i, a i * x i = 0 then 1 else -1

theorem parseval {n : ℕ} (f : (Fin n → ZMod 2) → ℝ) :
    ∑ a, (∑ x, f x * chi a x) ^ 2 = 2 ^ n * ∑ x, f x ^ 2 := by
  sorry
```
:::

::: exercise exr:pcpg-lower-curve {level=3}
$f \colon \mathbb{F}_2^k \to \mathbb{F}_2$'nin en yakın bir $\ell$ doğrusal fonksiyonuna uzaklığı $\eta$ olsun ve $S$, $f(x) \neq \ell(x)$ olan $x$ noktalarının kümesi olsun. (a) $T$, $x$, $y$ ve $x + y$'nin üçünün de $S$ içinde olma olasılığı olsun. Reddetme olasılığının, $0 \leq T \leq \eta^2$ olmak üzere, $\delta = 3 \eta - 6 \eta^2 + 4 T$ olduğunu gösterin. (b) Buradan $\delta \geq \max(\eta, 3 \eta - 6 \eta^2)$ sonucunu çıkarın. Hangi $\eta$ için ikinci sınır daha iyidir? (c) @ex:pcpg-linearity içindeki iki fonksiyon için $T$'yi bulun.
:::

::: exercise exr:pcpg-square-root {level=3}
Bu alıştırma, @sec:pcpg-powering kısmındaki pencerenin neden yaklaşık $\sqrt t$ adımı olduğunu gösterir. $M$ ve $M'$'nün dağılımları, $k, J \geq 1$ olmak üzere, $\frac12$ olasılıklı ve sırasıyla $k$ ve $k + J$ denemeli binom dağılımları olsun. (a) $\sum_m \min(\Pr[M = m], \Pr[M' = m]) \leq \frac{4 (2k + J)}{J^2}$ olduğunu gösterin. (b) $k \geq 100$ ve $J \geq 10 \sqrt k$ olsun. Toplamın en çok $0.12$ olduğunu gösterin. (c) Bu uzunlukta bir pencere için @lem:pcpg-loops ispatının hangi adımı geçersiz olur?
:::

::: exercise exr:pcpg-colour-gap {level=3}
@cor:pcpg-max-three-sat sonucunu kullanarak $3$ renkle boyama için bir aralık gösterin. Her biri üç farklı değişken üzerinde üç literalli $m \geq 1$ tümcesi olan bir $\varphi$ formülünden, bazıları paralel $24m$ ayrıtı olan ilmeksiz bir $H$ çizgesi kurun. $\varphi$ sağlanabilir ise $H$'nin üç renkle bir boyaması vardır. Her atama en az $\varepsilon m$ tümceyi ihlal ediyorsa, üç rengin her ataması en az $\varepsilon m$ ayrıtın uçlarına eşit renkler verir. (İpucu: “doğru”, “yanlış” ve “taban” renkleri için bir üçgen ve her değişken için bir üçgen kullanın. Bunların ayrıtlarını o kadar çok yineleyin ki oradaki bir ihlal, bozabileceği bütün tümceler kadar pahalı olsun.)
:::

::: exercise exr:pcpg-three-elements {level=3}
$f \colon \mathbb{F}_3^k \to \mathbb{F}_3$ olsun. Doğrusallık testi yine $f(x) + f(y) \neq f(x + y)$ ise reddeder. $\delta$ reddetme olasılığı olsun. Bir $x \mapsto \alpha \cdot x$ doğrusal fonksiyonunun, noktaların en az $1 - \delta$ oranında $f$ ile aynı olduğunu gösterin. (İpucu: $\omega = e^{2 \pi i / 3}$ ile $F(x) = \omega^{f(x)}$ koyun ve “test kabul eder” önermesini üç kuvvetin ortalaması olarak yazın.)
:::

::: exercise exr:pcpg-long-code {level=3}
Burada denklemsiz bir sınayıcı var. $k$ girdili bir $C$ devresi için eklenen ispat, her $\varphi \colon \{0, 1\}^k \to \mathbb{F}_2$ fonksiyonu için bir biti olan bir $L$ tablosudur. $a$ kelimesi için dürüst tablo $L(\varphi) = \varphi(a)$'dır. $C$'yi ve $x_i$ koordinatını da böyle fonksiyonlar olarak görün. Test, $\varphi, \psi, \chi$ fonksiyonlarını ve $i \leq k$'yi düzgün dağılımla seçer ve şunları kontrol eder:

1. $L(\varphi) + L(\psi) = L(\varphi + \psi)$;
2. $L(\varphi) L(\psi) = L(\chi + \varphi \psi) + L(\chi)$;
3. $L(\varphi + C) + L(\varphi) = 1$;
4. $L(\varphi + x_i) + L(\varphi) = a_i$.

Bunun $8$ bitli ve $\frac{1}{20}$ güçlü bir atama sınayıcısı olduğunu gösterin. Eklenen ispat ne kadar uzundur?
:::
