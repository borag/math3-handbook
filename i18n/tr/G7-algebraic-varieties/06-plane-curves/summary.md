---
title: "Özet"
source: content/G7-algebraic-varieties/06-plane-curves/summary.md
source_hash: "1f257b91"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- Bir cebirsel düzlem eğrisi, sabit bir çarpan farkıyla, sıfırdan farklı bir $F$ formudur ve katlı çarpanlara izin verilir (@def:pcrv-curve). Derecesi $d$ olan eğriler, boyutu $\frac{1}{2}d(d + 3)$ olan bir projektif uzay oluşturur.
- Denklemin $p$'deki en düşük dereceli kısmı $m_p(F)$ katlılığını ve teğet doğruları verir (@def:pcrv-multiplicity). Bunlar koordinatlara bağlı değildir (@prop:pcrv-invariant).
- $m_p(F) = 1$ ise nokta $F$ üzerinde pürüzsüzdür. O zaman yerel halkası bir ayrık değerleme halkasıdır ve $p$'den geçen, teğet dışındaki her doğru bir yerel üreteç verir (@thm:pcrv-dvr).
- $p$'den geçen bir doğru $F$ ile $p$'de en az $m_p(F)$ mertebesiyle kesişir; mertebe ancak ve ancak doğru bir teğet doğruysa daha büyüktür (@prop:pcrv-lines).
- $\operatorname{char} k \ne 2$ ise, hiçbir katlı bileşenin üzerinde olmayan çift katlı bir nokta, tek bir $n \ge 1$ için $y^2 = x^{n + 1}$ üzerindeki orijine formal denktir (@thm:pcrv-double-points). $n$ sayısı tam kareye tamamlamadan gelir.
- $k$'de $2(d - 1) \ne 0$ ise büküm noktaları, Hesse determinantının $0$ olduğu pürüzsüz noktalardır (@thm:pcrv-hessian). O zaman derecesi en az $3$ olan pürüzsüz bir eğrinin bir büküm noktası vardır (@cor:pcrv-flex).
- $\operatorname{char} k \ne 2, 3$ ise her indirgenemez kübik uygun koordinatlarda $y^2z = x^3 + axz^2 + bz^3$'tür ve ancak ve ancak $4a^3 + 27b^2 \ne 0$ ise pürüzsüzdür. Koordinatlar farkıyla, düğümü olan yalnız bir ve sivri noktası olan yalnız bir indirgenemez kübik vardır (@thm:pcrv-cubics).
- Katlılığı $m$ olan bir nokta $\frac{1}{2}m(m + 1)$ koşul getirir. Birden çok nokta için bu bir üst sınırdır (@prop:pcrv-conditions).
- Derecesi $d$ olan ve katlılığı $d - 1$ olan bir noktası bulunan indirgenemez bir eğri rasyoneldir (@prop:pcrv-monoid).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $m_p(F)$, $m_p(f)$ | $p$ noktasının eğri üzerindeki katlılığı | @sec:pcrv-multiplicity |
| $\operatorname{ord}_p(G)$ | bir fonksiyonun ya da bir formun, bir eğrinin pürüzsüz bir $p$ noktasındaki mertebesi | @sec:pcrv-order |
| $A_n$ | $y^2 = x^{n + 1}$ gibi görünen çift katlı bir noktanın tipi | @sec:pcrv-double |
| $H(F)$, $h_F$ | $F$'nin ikinci türevlerinin matrisi ve determinantı | @sec:pcrv-hessian |
| $S_d$ | $x, y, z$'nin derecesi $d$ olan formlarının, $0$ ile birlikte, uzayı | @sec:pcrv-systems |
