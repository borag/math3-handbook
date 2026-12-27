---
title: Özet
source: content/T8-diophantine-approximation/05-gelfond-schneider/summary.md
source_hash: "6ab8df4f"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- Cebirsel $\alpha \neq 0, 1$ ve cebirsel irrasyonel $\beta$ için $\alpha^\beta$ ifadesinin her değeri aşkındır (@thm:dgsc-main). Logaritmalı biçimde koşul $\lambda \neq 0$ koşuludur ve $e^\lambda = 1$ olmasına izin verilir (@prop:dgsc-logarithms).
- Derecesi $d$ olan bir cismin sıfırdan farklı bir $x$ cebirsel sayısı $\lvert x\rvert \geq \operatorname{den}(x)^{-d}\operatorname{house}(x)^{-(d-1)}$ eşitsizliğini sağlar (@lem:dgsc-liouville).
- Katsayıları en çok $A$ olan tam sayılar olmak üzere, $N > M$ bilinmeyenli $M$ homojen doğrusal denklemin, büyüklüğü en çok $(NA)^{M/(N-M)}$ olan sıfırdan farklı bir çözümü vardır (@lem:dgsc-siegel). Bir sayı cismi üzerinde buna bir sabit eklenir (@cor:dgsc-siegel-number-field).
- Büyüklüğü $L$ olan bir interpolasyon determinantında bir $E^{-L(L-1)/2}$ çarpanı vardır (@lem:dgsc-small). Farklı gerçek noktalarda $x^i\alpha^{jx}$ için bu determinant sıfır değildir (@lem:dgsc-nonzero). Bu, gerçek durumu ispatlar (@prop:dgsc-real-case).
- Gelfond'un fonksiyonunun $m = 2d + 2$ noktada mertebesi $n$ olan sıfırları vardır (@prop:dgsc-auxiliary). Sıfır olmayan ilk türevinin sınırları, $r$ kuvvetine yükseltilmiş sabitler farkıyla, $r^{-(d-1)r}$ ve $r^{-(d-\frac12)r}$ olur (@lem:dgsc-lower, @lem:dgsc-upper).
- Cebirsel sayıların iki logaritmasının bölümü ya rasyoneldir ya da aşkındır (@cor:dgsc-quotient).
- Altı $e^{x_iy_j}$ sayısından en az biri aşkındır (@thm:dgsc-six). Dört sayı için olan önerme bir sanıdır (@rem:dgsc-four). Aralık 2026 tarihli bir ön baskı bir ispat verdiğini öne sürmektedir ve bu ön baskı hakem denetiminden geçmemiştir.

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\operatorname{house}(x)$ | $x$'in eşleniklerinin mutlak değerlerinin en büyüğü | @sec:dgsc-sizes |
| $\operatorname{den}(x)$ | $mx$ bir cebirsel tam sayı olacak şekildeki en küçük $m \geq 1$ tam sayısı | @sec:dgsc-sizes |
| $c_K$ | Siegel lemmasında $K$ cisminin sabiti | @sec:dgsc-siegel |
| $\Delta$ | interpolasyon determinantı | @sec:dgsc-real |
| $\Psi(z)$ | bütün noktaları $z$ ile çarpılmış determinant | @sec:dgsc-real |
| $\eta_{ab}$ | Gelfond'un fonksiyonunun katsayıları | @sec:dgsc-gelfond |
| $\rho_r(l)$ | $R^{(r)}(l)$ türevinin $\lambda^r$ ile bölümü | @sec:dgsc-gelfond |
