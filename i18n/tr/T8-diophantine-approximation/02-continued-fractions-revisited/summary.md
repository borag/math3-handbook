---
title: Özet
source: content/T8-diophantine-approximation/02-continued-fractions-revisited/summary.md
source_hash: "23ade947"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- İki irrasyonel sayı, ancak ve ancak kısmi bölümlerinin ortak bir kuyruğu varsa determinantı $\pm1$ olan tam sayı matrisleri altında denktir (@thm:dcfr-serret).
- $1/k(\xi)$ sabiti, $x_{n+1} + q_{n-1}/q_n$ ifadesinin üst limitidir (@prop:dcfr-constant). Karesel bir sayı için bu sabiti periyot verir (@prop:dcfr-period).
- Lagrange spektrumu $\sqrt5$ ve $\sqrt8$ ile başlar ve bunların arasında hiçbir şey yoktur (@thm:dcfr-first-two).
- Markov üçlüleri bir ağaç oluşturur (@thm:dcfr-markov-tree). Burada ifade edilen Markov teoremi, spektrumun $3$'ün altındaki kısmını verir (@thm:dcfr-markov).
- Küçük integraller $e = [2; 1, 2, 1, 1, 4, \dots]$ eşitliğini ispatlar (@thm:dcfr-e). Hatanın kesin mertebesini de verirler (@cor:dcfr-e-error).
- İrrasyonellik üssü $2 + \limsup\log a_{n+1}/\log q_n$ değerine eşittir (@thm:dcfr-exponent). $[2, \infty]$ içindeki her değer ortaya çıkar (@cor:dcfr-every-exponent).
- $\xi$'nin ilk katları çemberi en çok üç farklı uzunlukta yaylara böler (@thm:dcfr-three-distances). Uzunluklar yakınsayanlardan gelir (@prop:dcfr-arcs-convergents).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $k(\xi)$ | $\xi$'nin yaklaşım sabiti, $q\lVert q\xi\rVert$ ifadesinin alt limiti | @sec:dcfr-constant |
| $m(f)$ | $\lvert f\rvert$ değerlerinin $0$ dışındaki tam sayı noktalarındaki en büyük alt sınırı | @sec:dcfr-spectrum |
| $A_n$ | $x^n(x-1)^ne^x/n!$ ifadesinin $[0, 1]$ üzerindeki integrali | @sec:dcfr-e |
| $B_n$ | $x^{n+1}(x-1)^ne^x/n!$ ifadesinin $[0, 1]$ üzerindeki integrali | @sec:dcfr-e |
| $C_n$ | $x^n(x-1)^{n+1}e^x/n!$ ifadesinin $[0, 1]$ üzerindeki integrali | @sec:dcfr-e |
| $\mu(\xi)$ | $\xi$'nin irrasyonellik üssü | @sec:dcfr-exponent |
| $z(q)$ | paydası $q$ olan bir kesrin kısmi bölümlerinin en küçük sınırı | @sec:dcfr-small |
