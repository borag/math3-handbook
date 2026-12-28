---
title: Özet
source: content/D14-computational-complexity/11-pcp-theorem/summary.md
source_hash: "8fa5013b"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- Bir kümenin, $r(n)$ paralı ve bir ispatın $q(n)$ bitini okuyan polinom zamanlı bir doğrulayıcısı varsa küme $\mathrm{PCP}(r, q)$ içindedir. Doğrulayıcı, kümenin her elemanı için bir ispatı her zaman kabul eder ve öbür her kelime için her ispatı en az $\frac12$ olasılıkla reddeder (@def:pcpg-verifier).
- $\mathrm{NP} \subseteq \mathrm{PCP}(O(\log n), O(1))$ ancak ve ancak şu koşul sağlanıyor ise geçerlidir: bazı $q \geq 1$ ve $0 < \varepsilon < 1$ sabitleri için, $q$ bit üzerindeki kısıtlarda $\mathrm{val}(I) = 1$ durumunu $\mathrm{val}(I) \leq 1 - \varepsilon$ durumundan ayırt etmek $\mathrm{NP}$-zordur (@thm:pcpg-equivalence).
- En az bir ayrıtı olan ve ilmeği olmayan bir kısıt çizgesi, $\lambda \leq 122 + 5 \sqrt 2$ ve her köşede sağlanan $65$ ilmek ile $130$-düzenli yapılabilir. Sağlanmama değeri en çok $4200$ çarpanıyla küçülür ve $0$, $0$ olarak kalır (@lem:pcpg-degree, @lem:pcpg-expanderize).
- $G$, $\lambda(G) \leq \lambda < d$ olan, her köşesinde en az bir ilmek bulunan ve her harfin her ilmeği sağladığı $d$-düzenli bir kısıt çizgesi olsun. O zaman bütün $t \geq 1$ için $\mathrm{UNSAT}(G^t) \geq \beta \sqrt t \min(\mathrm{UNSAT}(G), \frac1t)$ olur; burada $\beta > 0$ yalnızca $d$'ye, $\lambda$'ya, ilmeklerin sayısına ve alfabenin büyüklüğüne bağlıdır (@thm:pcpg-powering).
- Doğrusallık testi $f$'yi $\delta$ olasılıkla reddediyorsa $1 - 2 \delta = \sum_\alpha \hat f(\alpha)^3$ olur ve doğrusal bir fonksiyon, noktaların en çok $\delta$ oranında $f$'den farklıdır (@thm:pcpg-blr).
- $\mathrm{NP}$ içindeki her kümenin, polinom sayıda parası ve $112$ sorusu olan bir doğrulayıcısı vardır (@thm:pcpg-exponential). İkinci dereceden denklemlerden oluşan bir sistem üzerinde bir çalıştırma $8$ bit okur ve çözüm yoksa her ispatı en az $\frac{1}{20}$ olasılıkla reddeder (@lem:pcpg-long-proof).
- Bütün devreler için $10$ bitli ve $\frac{1}{20}$ güçlü bir atama sınayıcısı vardır (@lem:pcpg-tester). Onunla, en çok $2^h$ harfli bir alfabe $1024$ harfli bir alfabe olur. Sağlanmama değeri en çok $1600$ çarpanıyla küçülür ve ayrıtların sayısı yalnızca $h$'ye bağlı bir çarpanla büyür (@thm:pcpg-composition).
- Bir tur, $\{0,1\}^{10}$ üzerinde en az bir ayrıtı olan ve ilmeği olmayan bir $G$ kısıt çizgesini, en çok $K |E|$ ayrıtı olan aynı türden bir çizgeye dönüştürür. Bunun sağlanmama değeri en az $\min(2 \, \mathrm{UNSAT}(G), \gamma)$'dır ve $0$, $0$ olarak kalır (@thm:pcpg-round).
- $\mathrm{NP} = \mathrm{PCP}(O(\log n), O(1))$ (@thm:pcpg-main).
- Bir $\varepsilon > 0$ için, sağlanabilir $3$-CNF formüllerini, her atamanın tümcelerin en az $\varepsilon$ oranını ihlal ettiği formüllerden ayırt etmek $\mathrm{NP}$-zordur. Bu, üç farklı değişken üzerinde tam olarak üç literali olan tümceler için geçerlidir (@cor:pcpg-max-three-sat).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\mathrm{PCP}(r, q)$ | $r$ paralı ve $q$ sorulu bir doğrulayıcısı olan kümeler | @sec:pcpg-verifiers |
| $\mathrm{val}(I)$ | $I$'nin kısıtlarının, bir atamanın sağladığı en büyük oranı | @sec:pcpg-verifiers |
| $G = (V, E, \Sigma, C)$ | alfabesi $\Sigma$ ve kısıtları $C$ olan bir kısıt çizgesi | @sec:pcpg-constraint-graphs |
| $\mathrm{UNSAT}(G)$ | $G$'nin ayrıtlarının, bir atamanın ihlal ettiği en küçük oranı | @sec:pcpg-constraint-graphs |
| $\lambda(G)$ | $G$'nin birinci dışındaki özdeğerlerinin en büyük mutlak değeri | @sec:pcpg-constraint-graphs |
| $G^t$ | $G$'nin kuvveti; $t$ adımlı her yürüyüş için bir ayrıt | @sec:pcpg-powering |
| $\beta$, $\kappa$ | aralık büyütmenin sabitleri | @sec:pcpg-powering |
| $\mathrm{dist}(f)$ | $f$'nin en yakın bir doğrusal fonksiyona uzaklığı | @sec:pcpg-linearity |
| $\chi_\alpha$ | $x$'in $(-1)^{\alpha \cdot x}$ fonksiyonu | @sec:pcpg-linearity |
| $\hat f(\alpha)$ | $f$'nin $\alpha$'daki Fourier katsayısı | @sec:pcpg-linearity |
| $\Sigma_0$ | $\{0, 1\}^{10}$ alfabesi | @sec:pcpg-testers |
| $H(a)$ | $a$ harfinin uzun kelimesi | @sec:pcpg-composition |
| $\gamma$, $K$ | turların durduğu aralık ve büyüklüğün bir turdaki büyüme çarpanı | @sec:pcpg-proof |
