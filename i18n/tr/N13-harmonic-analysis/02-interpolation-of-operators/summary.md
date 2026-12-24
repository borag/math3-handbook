---
title: "Özet"
source: content/N13-harmonic-analysis/02-interpolation-of-operators/summary.md
source_hash: "fb862c75"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- $L^p$'den $L^q$'ya bir sınır, tip diyagramının bir $(\frac1p, \frac1q)$ noktasıdır (@def:hip-type).
- Bir şeritte sınırlı olan analitik bir fonksiyon için, düşey bir doğru üzerindeki supremumun logaritması dışbükeydir (@thm:hip-three-lines). $a < \pi$ ile $\exp(A e^{a|y|})$'ye kadar büyümeye izin vardır (@prop:hip-growth).
- Karmaşık fonksiyonlar üzerinde, iki noktada sınırı olan doğrusal bir operatörün, $M_0^{1-\theta} M_1^\theta$ sabitiyle, aralarındaki bütün sınırları vardır (@thm:hip-riesz-thorin). Bu, Hausdorff-Young ve Young eşitsizliklerini ispatlar (@cor:hip-hausdorff-young, @cor:hip-young).
- Schur testi bir operatörü çekirdeğiyle ve iki ağırlıkla sınırlar (@prop:hip-schur) ve $\frac{1}{x + y}$ için kesin normu verir (@prop:hip-hilbert-kernel).
- $p_j \le q_j$ ve $q_0 \ne q_1$ olan iki noktada zayıf sınırları olan alt doğrusal bir operatörün, bunların arasında güçlü sınırları vardır (@thm:hip-marcinkiewicz).
- $f^*$ yeniden düzenlemesinin dağılım fonksiyonu $f$'ninkiyle aynıdır ve $t^{1/p} f^*(t)$ Lorentz uzaylarını tanımlar (@def:hip-rearrangement, @def:hip-lorentz).
- Doğrusal bir operatör için, $p_0 \ne p_1$, $q_0 \ne q_1$, $q_j > 1$ ve $p \le q$ ise gösterge fonksiyonları üzerindeki zayıf sınırlar yeter (@thm:hip-restricted).
- Kesirli integrasyon, $\frac1q = \frac1p - \frac an$ ve $1 < p < \frac na$ için $L^p$'yi $L^q$'ya götürür (@thm:hip-hls).
- Riesz-Thorin, analitik bir $T_z$ ailesi için de geçerlidir (@thm:hip-stein).
- Kuvvet yöntemi bir matrisin normu için alt sınırlar, elemanlar pozitif ve $p \ge q$ ise normun kendisini verir (@alg:hip-norm, @prop:hip-power).

## Semboller

| Sembol | Anlamı | Kısım |
| --- | --- | --- |
| $S$ | $\operatorname{Re} z$'nin 0 ile 1 arasında olduğu kapalı şerit | @sec:hip-three-lines |
| $M_0, M_1$ | iki uç noktadaki sınırlar | @sec:hip-riesz-thorin |
| $f^*$ | $f$'nin azalan yeniden düzenlemesi | @sec:hip-lorentz |
| $L^{p,q}(\mu)$ | Lorentz uzayı | @sec:hip-lorentz |
| $T_a$ | $x$'in uzunluğunun $a - n$ kuvvetiyle evrişim | @sec:hip-fractional |
| $T_z$ | analitik bir operatör ailesi | @sec:hip-stein |
