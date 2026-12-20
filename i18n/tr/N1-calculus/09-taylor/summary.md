---
title: Özet
source: content/N1-calculus/09-taylor/summary.md
source_hash: "4e5ed6fb"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- $T_n(x) = \sum_{k \le n} f^{(k)}(a)(x - a)^k/k!$ Taylor polinomu, derecesi en çok $n$ olan ve $a$ noktasında $n$. mertebeye kadar $f$ ile aynı türevlere sahip tek polinomdur (@def:taylor-polynomial). Kalan $R_n = f - T_n$'dir (@def:taylor-remainder).
- $f$, $n + 1$ kez türevlenebilirse, $a$ ile $x$ arasında bir $\xi$ için $R_n(x) = f^{(n+1)}(\xi)(x - a)^{n+1}/(n+1)!$ olur (@thm:taylor-lagrange). Cauchy biçimi $R_n(x) = f^{(n+1)}(\xi)(x - \xi)^n (x - a)/n!$ ile verilir (@thm:taylor-cauchy).
- $a$ ile $x$ arasında $|f^{(n+1)}| \le M$ ise $|R_n(x)| \le M |x - a|^{n+1}/(n+1)!$ olur (@cor:tay-bound). Bu, $e$ sayısını, karekökleri ve $\sin$ değerlerini ispatlanmış bir hata payıyla verir.
- $f'(c) = 0$ ve $f''(c) > 0$ ise $c$ bir kesin yerel minimum noktasıdır. $f''(c) < 0$ ise kesin yerel maksimum noktasıdır (@thm:second-derivative-test). $f''(c) = 0$ ise bu test bir şey söylemez.
- $x \to a$ iken $f(x) = o(g(x))$, $a$ yakınında $f$'nin $g$ ile karşılaştırıldığında küçük olduğu anlamına gelir (@def:little-o-at-point). $f^{(n)}(a)$ varsa $f(x) = T_n(x) + o\big((x - a)^n\big)$ olur (@thm:taylor-peano) ve $T_n$, derecesi en çok $n$ olan ve bu özelliğe sahip tek polinomdur (@prop:taylor-uniqueness).
- $\exp(-1/x^2)$ fonksiyonu pürüzsüzdür ve 0 noktasındaki bütün türevleri 0'dır (@ex:tay-flat). Bu fonksiyonun 0 noktasındaki Taylor serisi yakınsar ama fonksiyona yakınsamaz.

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $T_{n}$ | $f$'nin $a$ noktasındaki $n$. dereceden Taylor polinomu | @sec:tay-polynomial |
| $R_{n}$ | $f - T_n$ kalanı | @sec:tay-polynomial |
| $o(g)$ | bir nokta yakınında $g$ ile karşılaştırıldığında küçük olan fonksiyon | @sec:tay-little-o |
| $O(g)$ | bir nokta yakınında en çok $g$'nin bir sabit katı olan fonksiyon | @sec:tay-little-o |
