---
title: Özet
source: content/N6-measure/10-differentiation/summary.md
source_hash: "632288ad"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- Bir fonksiyonun her kompakt küme üzerindeki integrali sonluysa, bu fonksiyona yerel integrallenebilir denir (@def:ldiff-locally-integrable). Yuvarlar üzerindeki $A_r f(x)$ ortalamaları $x$'e göre süreklidir ve sürekli bir $f$ için her noktada $f(x)$'e yakınsar (@prop:ldiff-continuous-averages).
- Sonlu sayıda yuvardan, yarıçapa göre açgözlü seçim, üç katları birleşimi örten ayrık yuvarlar verir. Böylece birleşimin ölçüsü, bu yuvarların toplam ölçüsünün en çok $3^n$ katıdır (@thm:ldiff-vitali-lemma, @alg:ldiff-vitali). Yarıçapları sınırlı sonsuz bir aile için, $5$ çarpanıyla, sayılabilir ayrık bir alt aile işe yarar.
- $Mf(x)$ maksimal fonksiyonu, $x$ çevresindeki yuvarlar üzerinde $|f|$'nin en büyük ortalamasıdır (@def:ldiff-maximal). Alttan yarı süreklidir ve hemen her yerde $f = 0$ olmadıkça integrallenebilir değildir (@prop:ldiff-maximal-not-integrable).
- $m\{ Mf > \alpha \} \le \frac{3^n}{\alpha} \lVert f \rVert_1$ maksimal eşitsizliği zayıf tiptendir (@thm:ldiff-maximal-inequality). $p > 1$ için $\lVert Mf \rVert_p \le C_p \lVert f \rVert_p$ eşitsizliğini verir (@prop:ldiff-maximal-lp). $N$ uzunluğunda bir dizi için, önek toplamları maksimal fonksiyonu $O(N^2)$ adımda verir (@alg:ldiff-maximal).
- $f \in L^1_{\mathrm{loc}}(\mathbb{R}^n)$ için hemen her nokta bir Lebesgue noktasıdır, dolayısıyla hemen her yerde $A_r f(x) \to f(x)$ olur (@thm:ldiff-lebesgue-differentiation, @def:ldiff-lebesgue-point). İspat, $f$'yi sürekli bir kısma ve $L^1$'de küçük bir kısma ayırır, ikinci kısmı da maksimal eşitsizlikle kontrol eder.
- Ölçülebilir bir kümenin hemen her noktası bir yoğunluk noktasıdır ve kümenin dışındaki hemen her noktanın yoğunluğu $0$'dır (@def:ldiff-density-point, @thm:ldiff-density).
- Ortalamalar, tek taraflı ve dyadik aralıklar gibi iyi biçimde büzülen kümeler üzerinde de Lebesgue noktalarında yakınsar (@def:ldiff-shrink-nicely, @prop:ldiff-nicely). Böylece Bölüm 9'daki dyadik oranlar hemen her yerde yoğunluğa yakınsar. Yumuşatmalar da Lebesgue noktalarında yakınsar (@prop:ldiff-approximate-identity).
- $f \in L^1[a, b]$ fonksiyonunun integralinin türevi hemen her yerde $f$'dir. Bir fonksiyon, ancak ve ancak mutlak sürekli ise türevinin integralidir (@def:ldiff-absolutely-continuous, @thm:ldiff-ftc). Cantor fonksiyonu süreklidir ve artandır ama mutlak sürekli değildir (@prop:ldiff-cantor). Volterra fonksiyonunun türevi gibi sınırlı bir türev için $\int_a^b F' = F(b) - F(a)$ olur (@cor:ldiff-bounded-derivative).
- $\mathbb{R}$ üzerinde $\lambda \perp m$ olmak üzere $\nu = g \cdot m + \lambda$ ölçüsü için, $\nu(E_k) / m(E_k)$ oranları hemen her yerde $g$'ye yakınsar ve $\lambda$ hiçbir şey eklemez (@prop:ldiff-measure-derivative). Böylece artan bir fonksiyon hemen her yerde türevlenebilirdir ve $\int_a^b F' \le F(b) - F(a)$ olur. Sınırlı değişimli bir fonksiyon için de aynısı geçerlidir (@thm:ldiff-monotone).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $L^1_{\mathrm{loc}}(\mathbb{R}^n)$ | $\mathbb{R}^n$ üzerindeki yerel integrallenebilir fonksiyonların uzayı | @sec:ldiff-averages |
| $A_r f$ | $f$'nin $B(x, r)$ yuvarı üzerindeki ortalaması, $x$'in fonksiyonu olarak | @sec:ldiff-averages |
| $Mf$ | $f$'nin Hardy-Littlewood maksimal fonksiyonu | @sec:ldiff-maximal |
