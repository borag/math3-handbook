---
title: Özet
source: content/N1-calculus/16-elementary-functions/summary.md
source_hash: "c3e34e59"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- Üstel fonksiyon $\exp x = \sum x^n/n!$ ile tanımlanır (@def:exp). Seri her $x$ için mutlak yakınsar. Cauchy çarpımı $\exp(x + y) = \exp x \exp y$ eşitliğini (@thm:exp-add), terim terim türev almak da $\exp' = \exp$ eşitliğini verir (@thm:exp-derivative). $\exp$ pozitiftir ve kesin artandır, $\exp x \ge 1 + x$ olur, $\exp 1 = e$ ve her rasyonel $r$ için $\exp r = e^r$ olur.
- Doğal logaritma, $\exp : \mathbb{R} \to (0, \infty)$ fonksiyonunun tersidir (@def:log). Çarpımları toplamlara çevirir (@prop:log-rules), $\ln' x = 1/x$ olur ve $\ln x = \int_1^x dt/t$ eşitliği geçerlidir (@prop:elem-log-integral).
- $a > 0$ için gerçek üslü kuvvet $a^x = \exp(x \ln a)$ ile tanımlanır (@def:real-power). Üs kurallarını sağlar (@prop:power-rules) ve her gerçek $r$ ile $x > 0$ için $(x^r)' = r x^{r-1}$ olur.
- $\exp$ her kuvvetten daha hızlı büyür, $\ln$ ise her pozitif kuvvetten daha yavaş büyür (@prop:exp-dominates-polynomials, @prop:elem-log-slow); $(1 + x/n)^n \to e^x$ olur (@prop:elem-exp-limit).
- Bir bilgisayar $e^x$ değerini $|r| \le (\ln 2)/2$ olacak biçimde $2^k e^r$ olarak ve $e^r$ için kısa bir seriyle bulur (@alg:exp-series). $\sin x$ değerini de aynı yolla, $|r| \le \pi/4$ alarak bulur (@alg:sin-series).
- Sinüs ve kosinüs, kendi serilerinin toplamlarıdır (@def:sin, @def:cos). $\sin' = \cos$, $\cos' = -\sin$ (@thm:sin-cos-derivatives), $\sin^2 + \cos^2 = 1$ (@prop:sin-sq-add-cos-sq) olur ve toplam formülleri geçerlidir (@prop:elem-addition).
- Kosinüsün $\sqrt2$ ile $1.5925$ arasında bir en küçük pozitif sıfırı vardır (@thm:pi-well-defined) ve $\pi$ bu sıfırın iki katıdır (@def:pi). $\sin$ ve $\cos$ fonksiyonlarının periyodu $2\pi$'dir, sıfırları okulda öğrenildiği yerlerdedir (@prop:elem-periodic) ve $t \mapsto (\cos t, \sin t)$, $[0, 2\pi)$ üzerinde birim çemberin çevresini bir kez dolaşır (@prop:elem-circle).
- $\tan = \sin/\cos$ için $\tan' = 1 + \tan^2$ olur (@def:tan). $(-\pi/2, \pi/2)$ üzerindeki tersi $\arctan$ fonksiyonudur (@def:arctan) ve $\arctan' x = 1/(1 + x^2)$ olur. Sonlu bir geometrik toplamın integrali $\pi/4 = 1 - 1/3 + 1/5 - \cdots$ eşitliğini verir (@prop:leibniz-pi). Hata en çok $1/(2n + 1)$ olur.
- $\sinh$ ve $\cosh$, $\exp$ fonksiyonunun tek ve çift kısımlarıdır (@def:sinh, @def:cosh). $\cosh^2 - \sinh^2 = 1$ eşitliğini sağlarlar ve bir hiperbol çizerler (@prop:elem-hyperbolic).
- $\sum_{k \le n} 1/k! < e < \sum_{k \le n} 1/k! + 1/(n!\,n)$ olur ve $e$ irrasyoneldir (@prop:e-irrational). $\sin x < x < \tan x$ eşitsizliğinden (@prop:elem-sin-x-tan) $n \sin(\pi/n) < \pi < n \tan(\pi/n)$ çıkar ve $\pi$ irrasyoneldir (@thm:pi-irrational).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\exp x$ | üstel fonksiyon, $x^n/n!$ serisinin toplamı | @sec:elem-exp |
| $\ln x$ | doğal logaritma, exp fonksiyonunun tersi | @sec:elem-log |
| $a^x$ | gerçek üslü kuvvet $\exp(x \ln a)$, $a > 0$ ve gerçek $x$ için | @sec:elem-powers |
| $\sin x$ | sinüs, kuvvet serisinin toplamı | @sec:elem-sin-cos |
| $\cos x$ | kosinüs, kuvvet serisinin toplamı | @sec:elem-sin-cos |
| $\pi$ | $\pi$ sayısı, $\cos$ fonksiyonunun en küçük pozitif sıfırının iki katı, yaklaşık 3.14159 | @sec:elem-pi |
| $\tan x$ | tanjant, $\sin x/\cos x$ | @sec:elem-tan-arctan |
| $\arctan x$ | arktanjant, $\tan$ fonksiyonunun $(-\pi/2, \pi/2)$ üzerindeki tersi | @sec:elem-tan-arctan |
| $\sinh x$ | hiperbolik sinüs, $(e^x - e^{-x})/2$ | @sec:elem-hyperbolic |
| $\cosh x$ | hiperbolik kosinüs, $(e^x + e^{-x})/2$ | @sec:elem-hyperbolic |
