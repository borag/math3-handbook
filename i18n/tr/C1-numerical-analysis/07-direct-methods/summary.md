---
title: Özet
source: content/C1-numerical-analysis/07-direct-methods/summary.md
source_hash: "8b1d5783"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- Yok etme, $PA = LU$ ayrışımını $\frac{2}{3} n^{3}$ flopta hesaplar ve ayrışımın çarpanlarıyla yapılan her çözüm $2n^{2}$ flopa mal olur (@prop:dls-flops). İleri yerine koyma ve geriye doğru yerine koyma (@def:dls-forward-substitution) eleman eleman geriye doğru kararlıdır ve $\lvert \Delta L \rvert \le \gamma_n \lvert L \rvert$ sağlanır (@thm:dls-triangular-backward). Bir sistemi çözmek için $A^{-1}$ matrisini asla oluşturmayın.
- Kısmi pivotlama, her çarpanın büyüklüğünü en çok 1 yapar. Pivot büyüme çarpanı $\rho_n$ (@def:dls-growth-factor) yine de $2^{n - 1}$ olabilir (@prop:dls-growth-bound), ama rastgele matrislerde yaklaşık $\sqrt{n}$ gibi büyür. Tam pivotlamanın en kötü durumu çok daha küçüktür ve nadiren gerekir.
- Wilkinson teoremi: hesaplanan çözüm, $\lvert \Delta A \rvert \le \gamma_{3n} P^{\mathsf T} \lvert \hat{L} \rvert \lvert \hat{U} \rvert$ olan $(A + \Delta A)\hat{x} = b$ denklemini sağlar (@thm:dls-wilkinson) ve normlarda $\lVert \Delta A \rVert_\infty \le \gamma_{3n} n^{2} \rho_n \lVert A \rVert_\infty$ olur (@cor:dls-normwise). Bu durumda ileri hata, geri hatanın yaklaşık $\kappa(A)$ katıdır. Küçük bir artık, hatanın küçük olduğunu ispatlamaz.
- Yinelemeli iyileştirme (@def:dls-refinement), $\kappa(A)$ ile geri hatanın çarpımı $\frac{1}{2}$'nin altında olduğunda yakınsar. Yakınsadığı limiti artığın doğruluğu belirler (@thm:dls-refinement). Artık iki kat duyarlıkta hesaplanırsa çözüm çalışma duyarlığında elde edilir.
- Cholesky ayrışımı pivotlama gerektirmez ve geri hatası, 1'e yakın bir çarpan farkıyla $\gamma_{n + 1} \sqrt{a_{ii} a_{jj}}$ ile sınırlıdır (@thm:dls-cholesky-stable). LU ayrışımı bir bant matrisin bandını korur (@def:dls-band, @prop:dls-band-lu). Kesin olarak köşegen baskın bir matris pivotlama gerektirmez ve $\rho_n \le 2$ sağlar (@def:dls-diagonally-dominant, @thm:dls-diagonal-dominance). Thomas algoritması bir üç köşegenli sistemi $8n - 7$ flopta çözer (@prop:dls-thomas).
- Seyrek matris, sıfırdan farklı elemanlarıyla saklanır, örneğin sıkıştırılmış satırlarla. Yok etme dolgu oluşturur (@def:dls-fill-in): matrisin çizgesinde bir köşeyi yok etmek, onun bütün komşularını birbirine bağlar (@prop:dls-graph-elimination). Bilinmeyenlerin sırası dolguyu belirler ve en küçük derece sıralaması onu azaltır.
- Normal denklemler koşul sayısının karesini alır (@prop:dls-normal-equations-condition) ve tam ranklı matrislerde bile başarısız olabilir. Householder QR ayrışımı geriye doğru kararlıdır ve artık küçük olduğunda yaklaşık $\kappa_2(A) u$ kadar bir hata verir.

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\rho_{n}$ | $n$ mertebesinde bir matris üzerinde yok etmenin pivot büyüme çarpanı | @sec:dls-pivoting |
| $\gamma_{n}$ | $n$ yuvarlama çarpanının çarpımını sınırlayan $nu/(1 - nu)$ sabiti | @sec:dls-lu |
| $\kappa(A)$ | tersinir bir matrisin koşul sayısı | @sec:dls-backward |
