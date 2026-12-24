---
title: Özet
source: content/P8-high-dimensional-probability/10-chaining/summary.md
source_hash: "acf1cefd"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- $\lVert X_s - X_t \rVert_{\psi_2} \le K d(s, t)$ ise süreç alt Gauss artışlıdır (@def:chn-process). $T$'nin sayılabilir yoğun bir alt kümesi varsa sürecin, supremumu bir rastgele değişken olan ayrılabilir bir versiyonu vardır (@prop:chn-separable).
- Merkezlenmiş bir süreç için $\mathbb{E} \sup_t X_t \le 8K \int_0^\infty \sqrt{\log N(T, d, \varepsilon)} \, d\varepsilon$ olur; @eq:chn-exponential koşulu altında ise aynı eşitsizlik $4 \sqrt2$ sabitiyle, $8K$ yerine bu sabit yazılarak geçerlidir (@thm:chn-dudley).
- En büyük artış, $19 K (I + u \Delta(T))$ değerini en çok $2 e^{-u^2}$ olasılıkla aşar (@thm:chn-tails).
- Sonlu bir $I$ integrali sürekli bir versiyon verir ve $\delta$'ya kadar alınan integral, bu versiyonun süreklilik modülünün beklenen değerini sınırlar (@thm:chn-continuity). Brown hareketi için mertebe $\sqrt{\delta \log(e/\delta)}$ olur (@cor:chn-brownian).
- $N$ noktalı bir örneklemin hatası, bütün $L$-Lipschitz fonksiyonlar için aynı anda, beklenen değerde en çok $20 L/\sqrt N$ olur; burada fonksiyonlar $[0, 1]$ üzerindedir (@thm:chn-lipschitz-law). $[0, 1]^n$ üzerinde, $n \ge 3$ iken, hata en çok $N^{-1/n}$ mertebesindedir ve düzgün dağılım için hata bu mertebededir (@prop:chn-higher-dimension).
- Boyutu $d$ olan bir VC sınıfı için beklenen hata en çok $48 \sqrt{d/N}$ olur (@thm:chn-vc).
- Entropi integrali, sınırlı bir Gauss süreci için sonsuz olabilir (@prop:chn-gap). $\mathbb{R}^n$ içinde bu integral, olması gerekenden en çok $\log n$ mertebesinde bir çarpan kadar büyüktür (@prop:chn-two-sided).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\Delta(T)$ | $T$'nin $d$ uzaklığına göre çapı | @sec:chn-dudley |
| $\pi_k(s)$ | $s$ noktasının ebeveyni; nokta $k$ ağında, ebeveyni $k - 1$ ağındadır | @sec:chn-dudley |
| $I$ | entropi integrali | @sec:chn-tails |
| $\omega(\delta)$ | sayılabilir yoğun bir küme üzerindeki süreklilik modülü | @sec:chn-continuity |
| $S$ | $\varepsilon \sqrt{\log N(T, \varepsilon)}$ ifadesinin en büyük değeri | @sec:chn-gap |
