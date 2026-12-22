---
title: Özet
source: content/N1-calculus/07-derivative/summary.md
source_hash: "2fc29609"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- $f$ fonksiyonunun $a$ noktasındaki türevi, fark bölümünün limitidir: $f'(a) = \lim_{h \to 0} \big(f(a + h) - f(a)\big)/h$ (@def:derivative). Bu, $y = f(a) + f'(a)(x - a)$ teğet doğrusunun eğimidir (@def:tangent-line) ve $f$'nin $a$ noktasındaki değişim hızıdır.
- $f$, ancak ve ancak $\varepsilon(h) \to 0 = \varepsilon(0)$ olmak üzere $f(a + h) = f(a) + Lh + h\,\varepsilon(h)$ ise $a$ noktasında türevlenebilir ve $f'(a) = L$ olur (@prop:linear-approximation). Teğet doğru, $(a, f(a))$ noktasından geçen ve hatası $h$'ye göre küçük olan tek doğrudur.
- Türevlenebilir bir fonksiyon süreklidir (@thm:differentiable-continuous). Karşıtı bir köşede ($|x|$), düşey bir teğette ($\sqrt[3]{x}$) ve bir salınımda ($x\sin(1/x)$) doğru değildir.
- Kurallar: $(f + g)' = f' + g'$, $(cf)' = cf'$, $(fg)' = f'g + fg'$ ve $(f/g)' = (f'g - fg')/g^2$ (@thm:derivative-rules); $(x^n)' = n x^{n - 1}$ (@prop:power-rule).
- Zincir kuralı: $(f \circ g)'(a) = f'(g(a))\,g'(a)$ (@thm:chain-rule).
- $f$ sürekli ve kesin monoton ise ve $f'(a) \ne 0$ ise $(f^{-1})'(f(a)) = 1/f'(a)$ olur (@thm:inverse-derivative). Bununla, rasyonel $r$ ve $x > 0$ için $(x^r)' = r x^{r - 1}$ elde edilir (@cor:der-rational-power).
- Yüksek mertebeden türevler: $f'' = (f')'$ ve $f^{(n)} = (f^{(n - 1)})'$ (@def:higher-derivative). $f^{(k)}$ var ve sürekli ise $f$, $C^k$ sınıfındandır (@def:class-ck); $x^k|x|$ fonksiyonu $C^k$ sınıfındandır ve $C^{k+1}$ sınıfından değildir.

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $f'$ | $f$'nin türevi; $a$ noktasındaki değeri $f'(a)$ | @sec:der-definition |
| $\frac{df}{dx}$ | $f$'nin türevi, Leibniz gösteriminde | @sec:der-definition |
| $f'_{+}$, $f'_{-}$ | $f$'nin $a$ noktasındaki sağ ve sol türevi | @sec:der-definition |
| $f''$, $f^{(n)}$ | ikinci türev ve $n$. mertebeden türev | @sec:der-higher |
| $C^k$, $C^\infty$ | $k$ sürekli türevi olan fonksiyonlar ve pürüzsüz fonksiyonlar | @sec:der-higher |
