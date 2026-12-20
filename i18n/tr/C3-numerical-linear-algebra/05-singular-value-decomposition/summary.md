---
title: Özet
source: content/C3-numerical-linear-algebra/05-singular-value-decomposition/summary.md
source_hash: "d07fc852"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- $A$ matrisi $E$ kadar değiştiğinde tekil değerler en çok $\lVert E \rVert_2$ kadar kayar. Tekil vektörler yaklaşık olarak $\lVert E \rVert_2$ bölü bir boşluk kadar kayar (@prop:svdc-jordan-wielandt, @thm:svdc-perturbation, @thm:svdc-mirsky).
- Her iki yandan uygulanan yansımalar $A$ matrisini $4 m n^{2} - \tfrac43 n^{3}$ flop ile iki köşegenli bir $B$ matrisine indirger. $m > \tfrac53 n$ olduğunda önce QR yapmak daha ucuzdur (@thm:svdc-golub-kahan, @alg:svdc-bidiagonalize).
- Golub-Reinsch adımı, $B^{\mathsf T} B$ üzerinde bir kaydırmalı QR adımıdır. Bu adım, $B$ boyunca bir tümsek kovalayan dönmelerle uygulanır. Wilkinson kaydırması ile bir üst köşegen elemanı kübik hızla 0'a gider (@prop:svdc-implicit-shift, @alg:svdc-golub-reinsch, @fig:svdc-convergence).
- İki köşegenli bir matrisin tekil değerleri yüksek bağıl doğruluğa sahiptir ve sıfır kaydırmalı adım küçük olanları doğru hesaplar (@thm:svdc-demmel-kahan).
- Sayısal rank, $\sigma_i > \tau$ koşulunu sağlayanları sayar. $\tau$ çevresindeki boşluk belirsizlikten büyükse iyi tanımlıdır. Kesik tekil değer ayrışımı için hatalar $\sigma_{k + 1}$ ve $(\sum_{j > k} \sigma_j^{2})^{1/2}$ değerleridir ve görüntü kümesinden alınan rastgele bir örneklem onu hızlıca bulur (@def:svdc-numerical-rank, @prop:svdc-truncated-error, @prop:svdc-randomized).
- Kesik tekil değer ayrışımı ve Tikhonov düzenlileştirmesi, saf çözümü 0 ya da 1 çarpanlarıyla ve $\sigma^{2} / (\sigma^{2} + \lambda^{2})$ çarpanıyla filtreler. L-eğrisinin köşesi $\lambda$ değerini verir (@thm:svdc-filter, @prop:svdc-tikhonov-stacked, @alg:svdc-tikhonov).
- Toplam en küçük kareler, $\sigma_n(A) > \sigma_{n + 1}([A, b])$ olduğunda $x$ çözümünü $[A, b]$ matrisinin son sağ tekil vektöründen alır (@thm:svdc-tls).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $J(A)$ | 0, $A$, $A^{\mathsf T}$ ve 0 bloklarından oluşan simetrik matris | @sec:svdc-perturbation |
| $B$ | Golub-Kahan indirgemesinin üst iki köşegenli matrisi | @sec:svdc-bidiagonal |
| $d_i$ | üst iki köşegenli bir $B$ matrisinin $b_{ii}$ köşegen elemanı | @sec:svdc-bidiagonal |
| $f_i$ | üst iki köşegenli bir $B$ matrisinin $b_{i, i + 1}$ üst köşegen elemanı | @sec:svdc-bidiagonal |
| $\mu$ | bir Golub-Reinsch adımının kaydırması | @sec:svdc-golub-reinsch |
| $\operatorname{rank}_\tau(A)$ | $A$ matrisinin $\tau$ toleransı için sayısal rankı | @sec:svdc-rank |
| $A_k$ | bir $A$ matrisinin $k$ ranklı kesik tekil değer ayrışımı | @sec:svdc-rank |
| $\varphi_i$ | $i$-inci tekil bileşenin filtre çarpanı | @sec:svdc-regularization |
| $\lambda$ | Tikhonov düzenlileştirmesinin düzenlileştirme parametresi | @sec:svdc-regularization |
| $x_\lambda$ | $\lambda$ düzenlileştirme parametresi için Tikhonov çözümü | @sec:svdc-regularization |
| $x_{\mathrm{TLS}}$ | toplam en küçük kareler çözümü | @sec:svdc-tls |
