---
title: Özet
source: content/N1-calculus/08-mean-value/summary.md
source_hash: "efa56993"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- $c$ yakınındaki her $x$ için $f(x) \le f(c)$ ise $f$ fonksiyonunun $c$ noktasında yerel maksimumu vardır (@def:local-maximum). $f$, bir iç yerel ekstremum noktası $c$'de türevlenebilirse $f'(c) = 0$ olur (@thm:fermat-extremum). Bir $[a, b]$ aralığında sürekli bir fonksiyonun en büyük değeri bir uç noktada ya da bir kritik noktadadır.
- Rolle teoremi: $f$, $[a, b]$ üzerinde sürekli, $(a, b)$ üzerinde türevlenebilir ve $f(a) = f(b)$ ise bir $c \in (a, b)$ için $f'(c) = 0$ olur (@thm:rolle).
- Ortalama değer teoremi: $f(a) = f(b)$ koşulu olmadan aynı varsayımlar altında, bir $c \in (a, b)$ için $f(b) - f(a) = f'(c)(b - a)$ olur (@thm:mean-value). Cauchy biçimi $\big(f(b) - f(a)\big) g'(c) = \big(g(b) - g(a)\big) f'(c)$ eşitliğidir (@thm:cauchy-mean-value).
- Bir aralıkta: $f' = 0$ ise fonksiyon sabittir (@prop:zero-derivative-constant). $f' \ge 0$ ise fonksiyon artandır, $f' > 0$ ise kesin artandır (@prop:derivative-sign-monotone). $|f'| \le M$ ise $|f(x) - f(y)| \le M|x - y|$ olur (@prop:mvt-lipschitz).
- Bir türev, kendi iki değeri arasındaki bütün değerleri alır (@prop:darboux), bu yüzden sıçrama yapmaz (@cor:mvt-no-jump).
- L'Hôpital kuralı: $f(x) \to 0$, $g(x) \to 0$ ve $f'(x)/g'(x) \to L$ ise $f(x)/g(x) \to L$ olur (@thm:lhopital). Her kullanımdan önce varsayımlar kontrol edilmelidir.
- Grafiği her kirişin altında kalan $f$ fonksiyonu dışbükeydir (@def:convex-function). Türevlenebilir bir $f$, ancak ve ancak $f'$ artan ise dışbükeydir; iki kez türevlenebilir bir $f$ ise ancak ve ancak $f'' \ge 0$ ise dışbükeydir (@prop:convex-second-derivative). Jensen eşitsizliği, bir ortalamanın $f$ değerini, değerlerin ortalamasıyla sınırlar (@prop:jensen-finite).
- Bir grafiği çizmek için tanım kümesini, sıfırları, $f'$ ve $f''$ işaretlerini, ekstremumları, büküm noktalarını (@def:mvt-inflection-point) ve uçlardaki davranışı bulun.

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $f'$ | $f$ fonksiyonunun türevi; işareti $f$ fonksiyonunun nerede arttığını ve azaldığını söyler | @sec:mvt-consequences |
| $f''$ | $f$ fonksiyonunun ikinci türevi; işareti $f$ fonksiyonunun nerede dışbükey ve içbükey olduğunu söyler | @sec:mvt-convex |
