---
title: Özet
source: content/A4-rings/06-irreducibility/summary.md
source_hash: "0b8ae695"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- Bir cisim üzerinde derecesi 2 ya da 3 olan bir polinom, ancak ve ancak kökü yoksa indirgenemezdir (@thm:irrt-degree-three). $\mathbb{Q}$ üzerinde ilkel bir polinomun rasyonel kökleri, $r \mid a_0$ ve $s \mid a_n$ olan $r/s$ kesirleri arasındadır. Dördüncü dereceden itibaren kökün olmaması indirgenemez olmak demek değildir: $x^4 + 4 = (x^2 + 2x + 2)(x^2 - 2x + 2)$.
- Bir $p$ asalı modülünde indirgeme, $\mathbb{Z}[x]$ halkasını $\mathbb{F}_p[x]$ halkasına örten biçimde gönderir (@def:irrt-reduction). $f$ ilkelse, $p$ onun baş katsayısını bölmüyorsa ve $\overline{f}$ polinomu $\mathbb{F}_p$ üzerinde indirgenemezse, $f$ polinomu $\mathbb{Q}$ üzerinde indirgenemezdir (@thm:irrt-mod-p). Birkaç asal modülündeki çarpan dereceleri, $\mathbb{Z}$ üzerindeki bir çarpanın derecesini sınırlar ve boş bir kesişim indirgenemezliği ispatlar (@prop:irrt-mod-p-degrees).
- Eisenstein ölçütü: $p$ asalı baş katsayı dışındaki her katsayıyı bölüyorsa ve $p^2$ sabit terimi bölmüyorsa, ilkel bir $f$ indirgenemezdir (@thm:irrt-eisenstein). İspat $p$ modülünde indirger; orada $\overline{f} = \overline{a_n} x^n$ olur. Böylece $x^n - p$ her $n$ için indirgenemezdir ve $x \mapsto x + a$ kaydırması testi genişletir (@prop:irrt-shift). Kaydırmayla, her $p$ asalı için $\Phi_p(x)$ indirgenemezdir (@prop:irrt-cyclotomic-prime).
- $\mathbb{F}_p$ üzerinde $x^{p^n} - x$ polinomu, derecesi $n$'yi bölen monik indirgenemez polinomların her birinin bir kez alındığı çarpımıdır (@prop:irrt-frobenius-product). Buradan $p^n = \sum_{d \mid n} d N_p(d)$ bulunur; bu Gauss formülüdür (@thm:irrt-count). Her derecede indirgenemez polinomlar vardır ve $n$ dereceli monik polinomların yaklaşık $n$'de biri indirgenemezdir (@cor:irrt-exists).
- $x^4 + 1$ polinomu $\mathbb{Q}$ üzerinde indirgenemezdir, ama her asal modülünde indirgenebilirdir (@prop:irrt-x4-plus-1). Tek sayı olan bir asal modülünde $-1$, $2$ ve $-2$ sayılarından biri bir karedir (@lem:irrt-squares) ve her durum bir çarpanlara ayırma verir. Bu yüzden asallar modülünde indirgeme, $x^4 + 1$ polinomunun indirgenemez olduğunu hiçbir zaman ispatlayamaz.
- $\mathbb{F}_p$ üzerinde çarpanlara ayırmak için tekrarlanan çarpanları $\gcd(f, Df)$ ile ayıklayın, dereceleri $\gcd(f, x^{p^d} - x)$ ile ayırın ve eşit dereceleri Berlekamp yöntemiyle ayırın. $\mathbb{Z}$ üzerinde çarpanlara ayırmak için bir asal modülünde çarpanlara ayırın, çarpanları $p^k$ modülüne yükseltin ve yükseltilmiş çarpanların çarpımlarını test edin. @prop:irrt-factor-bound ile verilen sınır, $p^k$ sayısının ne kadar büyük olması gerektiğini söyler.
- $n$'yi bölmeyen bir $q$ asalı modülünde, $\Phi_n(x)$ polinomunun her indirgenemez çarpanının derecesi, $q$'nun $n$ modülündeki mertebesine eşittir (@prop:irrt-cyclotomic-mod-q). Özellikle $\Phi_n$ polinomunun $q$ modülünde ancak ve ancak $q \equiv 1 \pmod n$ ise bir kökü vardır.

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\overline{f}$ | $\mathbb{Z}[x]$ içindeki $f$ polinomunun $p$ modülündeki indirgemesi | @sec:irrt-mod-p |
| $\Phi_p(x)$ | bir $p$ asalının $x^{p-1} + \dots + x + 1$ siklotomik polinomu | @sec:irrt-eisenstein |
| $N_p(n)$ | $\mathbb{F}_p$ üzerindeki $n$ dereceli monik indirgenemez polinomların sayısı | @sec:irrt-finite-fields |
| $\Phi_n(x)$ | $n$'nin siklotomik polinomu, T1'den | @sec:irrt-cyclotomic |
