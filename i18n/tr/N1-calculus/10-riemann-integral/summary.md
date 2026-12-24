---
title: Özet
source: content/N1-calculus/10-riemann-integral/summary.md
source_hash: "cf048b04"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- $[a, b]$ aralığının bir $P$ bölüntüsü onu parçalara ayırır. Sınırlı bir $f$ fonksiyonunun her parçadaki infimumu $m_k$ ve supremumu $M_k$, alt toplamı $L(f, P) = \sum m_k \Delta x_k$ ve üst toplamı $U(f, P) = \sum M_k \Delta x_k$ verir (@def:lower-sum, @def:upper-sum).
- Bir inceltme alt toplamı artırır ve üst toplamı azaltır (@lem:ri-refinement). Bu yüzden her alt toplam, iki farklı bölüntü için de olsa, her üst toplamdan küçük ya da ona eşittir (@lem:ri-lower-upper).
- Alt integral $L(f)$, alt toplamların supremumudur. Üst integral $U(f)$ ise üst toplamların infimumudur. Bunlar eşit olduğunda fonksiyon Riemann integrallenebilirdir ve ortak değer $\int_a^b f$ integralidir (@def:riemann-integrable, @def:riemann-integral).
- Riemann ölçütü: $f$, ancak ve ancak her $\varepsilon > 0$ için $U(f, P) - L(f, P) < \varepsilon$ olan bir $P$ bölüntüsü varsa integrallenebilirdir (@thm:riemann-criterion). Parçalar eşit olduğunda $\int_0^1 x^2 \, dx = \tfrac13$ sonucu, $\tfrac1n$ kadar bir farktan çıkar.
- Monoton fonksiyonlar (@thm:monotone-integrable) ve sürekli fonksiyonlar (@thm:continuous-integrable) integrallenebilirdir. İlk ispat teleskopik bir toplam kullanır, ikincisinde düzgün süreklilik kullanılır.
- İntegral doğrusaldır, aralıklar üzerinde toplamsaldır ve sıralamayı korur. Ayrıca $|f|$ integrallenebilirdir ve $|\int f| \le \int |f|$ olur (@thm:integral-properties). Yön kabulüyle $a$, $b$ ve $c$ hangi sırada olursa olsun $\int_a^b = \int_a^c + \int_c^b$ olur.
- Sürekli bir fonksiyon, $\frac{1}{b - a} \int_a^b f$ ortalama değerini bir noktada alır (@prop:mean-value-integral). Pozitif bir değer alan sürekli bir $f \ge 0$ fonksiyonunun integrali pozitiftir.
- Herhangi etiketlerle alınan $S(f, P, t) = \sum f(t_k) \Delta x_k$ Riemann toplamları, incelik 0'a yakınsarken integrale yakınsar (@thm:riemann-sums-converge). Bu yüzden $\sum_{k=1}^{n} k^2/n^3$ gibi toplamların limitleri integrallerdir.
- Dirichlet fonksiyonu sınırlıdır ve integrallenebilir değildir (@prop:ri-dirichlet). Sınırlı bir fonksiyon, ancak ve ancak süreksizlik noktaları sıfır ölçülü bir küme oluşturuyorsa integrallenebilirdir (@rem:ri-lebesgue).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $L(f, P)$ | sınırlı bir $f$ fonksiyonunun bir $P$ bölüntüsü için alt toplamı $L(f, P)$; yalnızca $f$ ile yazılırsa alt integral $L(f)$, yani alt toplamların supremumu | @sec:ri-darboux |
| $U(f, P)$ | sınırlı bir $f$ fonksiyonunun bir $P$ bölüntüsü için üst toplamı $U(f, P)$; yalnızca $f$ ile yazılırsa üst integral $U(f)$, yani üst toplamların infimumu | @sec:ri-darboux |
| $\int_{a}^{b} f$ | $f$ fonksiyonunun $a$'dan $b$'ye Riemann integrali; $\int_a^b f(x) \, dx$ olarak da yazılır | @sec:ri-definition |
| $S(f, P, t)$ | $f$ fonksiyonunun, $t$ etiketli bir $P$ bölüntüsü için Riemann toplamı | @sec:ri-riemann-sums |
| $\operatorname{mesh}(P)$ | bir bölüntünün inceliği, parçalarının en büyük genişliği | @sec:ri-riemann-sums |
