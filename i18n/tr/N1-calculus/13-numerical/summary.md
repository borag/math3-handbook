---
title: Özet
source: content/N1-calculus/13-numerical/summary.md
source_hash: "2065b9e2"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- Kayan noktalı sayının ikili basamak sayısı sabittir ve bir üssü vardır (@def:num-float). En yakın kayan noktalı sayıya yuvarlamanın bağıl hatası en çok $u = 2^{-53}$ birim yuvarlaması kadardır (@prop:num-rounding), ama birbirine yakın sayıların farkı basamak kaybettirir.
- İkiye bölme yöntemi $n$ adımdan sonra $(b - a)/2^{n+1}$ sınırıyla bir kök bulur (@prop:bisection-rate). $f$ değerlerindeki yuvarlama hataları $\eta$ ve $\lvert f' \rvert \ge \mu$ ise ulaşılabilir doğruluk $\eta/\mu$ olur (@prop:num-bisection-rounding).
- $q$ mertebesinden yakınsama, $\lvert e_{n+1} \rvert \le C \lvert e_n \rvert^q$ demektir (@def:order-of-convergence). Doğrusal yakınsama her adımda sabit sayıda basamak ekler, karesel yakınsama basamak sayısını iki katına çıkarır.
- Kapalı bir aralığın bir büzülme dönüşümünün tek bir sabit noktası vardır ve yineleme her başlangıçtan bu noktaya yakınsar. Hata için önsel ve sonsal sınırlar vardır (@thm:contraction-fixed-point). $\lvert g' \rvert \le L < 1$ sınırı bir büzülme dönüşümü verir (@prop:num-derivative-contraction).
- Newton yöntemi $x_{n+1} = x_n - f(x_n)/f'(x_n)$ (@def:newton-iteration), basit bir kökün yakınında $\lvert e_{n+1} \rvert \le K e_n^2$ ile karesel yakınsar (@thm:newton-quadratic). Kökten uzakta çevrime girebilir ya da kaçabilir, çift katlı bir kökte ise yalnızca doğrusal yakınsar.
- Yamuk kuralı için hata sınırı $(b - a) h^2 M_2/12$'dir (@thm:trapezoidal-error). Üçüncü derece polinomlar için kesin sonuç veren Simpson kuralı için hata sınırı $(b - a) h^4 M_4/180$'dir (@thm:simpson-error).
- Yamuk kuralının hatası $\tfrac{h^2}{12}(f'(b) - f'(a)) + O(h^4)$ biçimindedir (@prop:num-trapezoid-expansion). Richardson ekstrapolasyonu bu terimi ortadan kaldırır. Tekrarlandığında Romberg yöntemini verir (@alg:romberg).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\operatorname{fl}(x)$ | $x$'e en yakın kayan noktalı sayı | @sec:num-floating |
| $T_n(f)$ | $n$ dilimli yamuk kuralı | @sec:num-quadrature |
| $S_n(f)$ | $n$ dilimli Simpson kuralı, $n$ çift | @sec:num-quadrature |
| $R(k, j)$ | Romberg tablosunun $k$'inci satırındaki ve $j$'inci sütunundaki değer | @sec:num-richardson |
