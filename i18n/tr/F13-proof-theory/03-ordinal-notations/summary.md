---
title: Özet
source: content/F13-proof-theory/03-ordinal-notations/summary.md
source_hash: "fafcaa30"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- Bir kod, $0$'dır ya da üsleri artmayan kodlar olan, $\omega$'nın kuvvetlerinin sonlu bir toplamıdır (@def:onot-code). İki kod, üslerinin farklı olduğu ilk yerde karşılaştırılır (@alg:onot-compare). Kodların sıralamasının tipi $\varepsilon_0$'dır ve $\varepsilon_0$'ın altındaki her ordinalin tam olarak bir kodu vardır (@thm:onot-order-type).
- Doğal toplam iki kodun bütün terimlerini korur. Değişmeli ve birleşmelidir, her argümanda kesin artar ve $\omega^\gamma$'nın altındaki ordinaller ona göre kapalıdır (@prop:onot-natural-sum). İki kodu karşılaştırmak için, farklı sayıda geçen en büyük üsse bakın (@lem:onot-count).
- Norm, $\omega$ sembollerini sayar. Normu $n$ olan kodlar $n + 1$ köşeli köklü ağaçlardır, bu yüzden sonlu sayıdadırlar (@prop:onot-trees).
- Her $\lambda$ limitinin bir $\lambda[n]$ temel dizisi vardır (@def:onot-fundamental-sequence). $\alpha$'dan $n$ sayısıyla yürüyüş sonludur ve $N(\beta) \le n$ olan her $\beta < \alpha$'ya uğrar (@lem:onot-norm-step).
- $\mathsf{PRA}$ kodlarla hesap yapabilir ve sıralamanın ve işlemlerin yasalarını ispatlar (@prop:onot-arithmetization). Kodların iyi sıralı olduğunu ispatlamaz.
- Bir teori bunu iki yolla söyleyebilir: sonlu ötesi tümevarım şemasıyla (@def:onot-ti-schema) ve bir fonksiyon sembolüyle verilen diziler için iniş ilkesiyle (@def:onot-descent). Birincisi ikincisini gerektirir (@lem:onot-ti-descent).
- $\mathsf{PA}$ tutarlıysa, tipi $\omega$ olan ve iniş ilkesi $\mathsf{PRA}$ üzerinde $\mathrm{Con}_{\mathsf{PA}}$'yı gerektiren ilkel özyinelemeli bir sıralama vardır (@prop:onot-pathological). Demek ki sıralamanın nasıl verildiğini söylemezsek bir sıralamanın tipi bir teori hakkında hiçbir şey söylemez.
- Bir bağıntı iyi temelliyse çoklu küme sıralaması da öyledir (@thm:onot-multiset). Bir $\alpha$ ordinali üzerinde tip $\omega^\alpha$'dır (@prop:onot-multiset-type). Bekleyen bir çağrının yerine sonlu sayıda daha basit çağrı koyan bir program durur.

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $a < b$ | ifadelerin ve kodların sıralaması | @sec:onot-codes |
| $o(a)$ | $a$ ifadesinin değeri olan ordinal | @sec:onot-codes |
| $\alpha \oplus \beta$ | $\alpha$ ve $\beta$ kodlarının doğal toplamı | @sec:onot-natural-sum |
| $m_\alpha(\xi)$ | $\alpha$ kodundaki $\omega^\xi$ terimlerinin sayısı | @sec:onot-natural-sum |
| $N(\alpha)$ | $\alpha$'nın normu, yani $\omega$ sembollerinin sayısı | @sec:onot-norm |
| $\lambda[n]$ | $\lambda$'nın temel dizisinin $n$ yerindeki elemanı | @sec:onot-fundamental |
| $\# a$ | $a$ ifadesinin numarası | @sec:onot-arithmetic |
| $x \prec y$ | numaraları $x$ ve $y$ olan kodların sıralaması | @sec:onot-arithmetic |
| $\mathrm{Prog}(A)$ | $A$'nın ilerleyici olduğunu söyleyen formül | @sec:onot-arithmetic |
| $\mathrm{TI}(\alpha, A)$ | $A$ formülü için $\alpha$'ya kadar sonlu ötesi tümevarım | @sec:onot-arithmetic |
| $<_{\mathrm{m}}$ | çoklu küme sıralaması: sağ yandan sol yana bir ya da daha çok hamle götürür | @sec:onot-multisets |
