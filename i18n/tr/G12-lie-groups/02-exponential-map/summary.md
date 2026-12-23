---
title: "Özet"
source: content/G12-lie-groups/02-exponential-map/summary.md
source_hash: "27d2fdbe"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- $[X, Y] = 0$ ise $\exp X \exp Y = \exp(X + Y)$'dir (@lem:gexp-commuting). $\mathbb{R}^n$'nin ayrık bir alt grubunun bağımsız vektörlerden oluşan bir tabanı vardır (@lem:gexp-discrete). Demek ki bağlantılı değişmeli bir Lie grubu $T^k \times \mathbb{R}^{n - k}$'dir (@thm:gexp-abelian).
- $\exp X(t)$'nin sol hızı, $\beta(z) = (1 - e^{-z})/z$ olmak üzere $\beta(\operatorname{ad} X) X'$'dür (@thm:gexp-derivative). Demek ki $\exp$, ancak ve ancak $\operatorname{ad} X$'in, $k \ne 0$ bir tam sayı olmak üzere $2\pi i k$ özdeğeri yoksa $X$'te yerel difeomorfizmadır (@cor:gexp-regular).
- $|[X, Y]| \le C|X||Y|$ olan bir norm için $C(|X| + |Y|) < \ln 2$ ise $\exp X \exp Y = \exp(X * Y)$'dir. Burada $X * Y$ bir integraldir (@thm:gexp-bch-integral) ve kalan için bir sınırı olan bir parantezler serisidir (@thm:gexp-dynkin). @eq:gexp-low ile başlar. Nilpotent bir Lie cebiri için sonludur ve bütün $X$ ve $Y$ için geçerlidir (@prop:gexp-nilpotent).
- İki Lie grubu, ancak ve ancak Lie cebirleri izomorf ise yerel olarak izomorftur (@cor:gexp-local-group).
- Birinci ve ikinci tür koordinatlar $e$'nin yakınında haritalardır (@prop:gexp-coordinates). Birinci türde çarpım, ters ve bütün homomorfizmalar analitiktir (@prop:gexp-analytic).
- Sürekli bir homomorfizma pürüzsüzdür (@thm:gexp-continuous-smooth), dolayısıyla bir Lie grubunun pürüzsüz yapısı topolojisiyle belirlenir (@cor:gexp-unique-smooth).
- Bir Lie grubunun küçük alt grupları yoktur (@prop:gexp-no-small-subgroups). Yerel kompakt bir grup, açık bir alt grup üzerinde Lie gruplarının bir limitidir (@thm:gexp-gleason-yamabe).
- Bir özyineleme $X * Y$'nin kısımlarını hesaplar (@prop:gexp-recursion). Bir ayırma yönteminin hatası $h$ mertebesinde, simetrik bir yöntemin hatası $h^2$ mertebesindedir (@prop:gexp-splitting).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\exp X$ | $G$'nin $X \in \mathfrak{g}$'deki üstel dönüşümü | @sec:gexp-abelian |
| $g^{-1} g'$ | $G$ içindeki bir $g(t)$ eğrisinin sol hızı | @sec:gexp-derivative |
| $\beta(z)$ | $(1 - e^{-z})/z$'nin kuvvet serisi | @sec:gexp-derivative |
| $\ell(w)$ | $\log w/(w - 1)$'in $1$'deki kuvvet serisi | @sec:gexp-bch |
| $X * Y$ | $\mathfrak{g}$'nin, seriyle verilen $\log(\exp X \exp Y)$ elemanı | @sec:gexp-bch |
| $Z_n$ | $X * Y$'nin derecesi $n$ olan kısmı | @sec:gexp-bch |
| $\kappa(z)$ | $\frac{z}{2} \coth \frac{z}{2}$'nin kuvvet serisi | @sec:gexp-computing |
