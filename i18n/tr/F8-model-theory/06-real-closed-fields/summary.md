---
title: "Özet"
source: content/F8-model-theory/06-real-closed-fields/summary.md
source_hash: "7d3af238"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- $x^3 - 3x + 1$'in Sturm zinciri, bir kök hesaplamadan üç gerçek kök olduğunu gösterir (@ex:rcfm-chain). Dördüncü dereceden $x^4 + ax + b$ polinomu, ancak ve ancak $b \geq 0$ ve $256 b^3 \geq 27 a^4$ ise hiçbir yerde negatif değildir (@ex:rcfm-quartic).
- $-1$ bir kareler toplamı değilse cisim biçimsel olarak gerçektir. Bir cismin ancak ve ancak biçimsel olarak gerçek ise bir sıralaması vardır (@thm:rcfm-orderable). $2$'den farklı karakteristikte bir eleman, ancak ve ancak her sıralamada $\geq 0$ ise bir kareler toplamıdır (@cor:rcfm-positive).
- Gerçek kapalı bir cisim, kendisinden başka biçimsel olarak gerçek cebirsel genişlemesi olmayan biçimsel olarak gerçek bir cisimdir (@def:rcfm-real-closed). Denk koşullar: kareler, bir sıralamanın $\geq 0$ olan elemanlarıdır ve derecesi tek sayı olan her polinomun bir kökü vardır; ya da $-1$ bir kare değildir ve $R(i)$ cebirsel kapalıdır (@thm:rcfm-equivalents). O zaman sıralama tektir ve polinomlar ara değer özelliğini taşır (@cor:rcfm-intermediate).
- Sturm teoremi: gerçek kapalı bir cisim üzerinde, $p(a), p(b) \neq 0$ ise $p$'nin $(a, b)$ içindeki farklı köklerinin sayısı $V(a) - V(b)$'dir (@thm:rcfm-sturm). Köklerin sayısı, katsayıları içeren gerçek kapalı cisme bağlı değildir (@cor:rcfm-sturm-line).
- Her sıralı cismin bir gerçek kapanışı vardır ve iki gerçek kapanış, cisim üzerinde tam olarak bir izomorfizmayla izomorftur (@thm:rcfm-real-closure). Gerçek cebirsel sayılar $\mathbb{Q}$'nun gerçek kapanışıdır (@cor:rcfm-algebraic-part).
- Tarski: $\operatorname{RCF}$ teorisinde $\mathcal{L}_{\mathrm{or}}$ dilinde niceleyici eleme vardır (@thm:rcfm-tarski). Demek ki teori tamdır, model tamdır ve karar verilebilirdir; sıralı $\mathbb{R}$ cisminin teorisidir (@cor:rcfm-decidable). Yarı cebirsel bir kümenin izdüşümü yarı cebirseldir (@cor:rcfm-tarski-seidenberg).
- Doğrunun tanımlanabilir bir alt kümesi, noktaların ve açık aralıkların sonlu bir birleşimidir (@cor:rcfm-line). Yarı cebirsel bir kümenin kapanışı ve içi yarı cebirseldir. Tek değişkenli tanımlanabilir bir fonksiyon en çok bir kuvvet gibi büyür (@prop:rcfm-growth), dolayısıyla üstel fonksiyon ve sinüs tanımlanabilir değildir (@ex:rcfm-not-definable).
- Artin: gerçek kapalı bir cisim üzerinde hiçbir yerde negatif olmayan bir polinom, rasyonel fonksiyonların karelerinin bir toplamıdır (@thm:rcfm-hilbert). Motzkin polinomu hiçbir yerde negatif değildir ve polinomların karelerinin toplamı değildir (@prop:rcfm-motzkin). $n$ değişkende en çok $2^n$ kare gerekir (@thm:rcfm-pfister, yalnızca ifade).
- Cohen ve Hörmander'in algoritması, bir polinomlar listesinin işaret tablosunu yalnızca cisim işlemleriyle ve işaretlerle hesaplar (@alg:rcfm-cohen-hormander, @thm:rcfm-cohen-hormander). Gerçek niceleyici eleme çift üsteldir (@thm:rcfm-doubly-exponential, yalnızca ifade).

## Semboller

| Sembol | Anlam | Kısım |
|---|---|---|
| $V(a)$ | Sturm zincirinin $a$'daki işaret değişimlerinin sayısı | 6.1, 6.4 |
| $V(\pm\infty)$ | doğrunun iki ucundaki işaret değişimlerinin sayısı | 6.4 |
| $R(i)$ | içinde $-1$'in bir kare olmadığı $R$ için $R[x]/(x^2 + 1)$ cismi | 6.3 |
| $K^{\mathrm{a}}$ | gerçek kapalı bir cismin, $K$ alt cismi üzerinde cebirsel olan elemanları | 6.5 |
| $\mathcal{L}_{\mathrm{or}}$ | sıralı halkaların $\{0, 1, +, -, \cdot, <\}$ dili | 6.6 |
| $\operatorname{RCF}$ | gerçek kapalı sıralı cisimlerin teorisi | 6.6 |
| $\operatorname{int} A$ | $A$ kümesinin içi | 6.7 |
| $\operatorname{sgn} a$ | $a$'nın $-1$, $0$ ya da $1$ işareti | 6.9 |
