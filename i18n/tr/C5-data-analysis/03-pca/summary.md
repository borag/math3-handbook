---
title: "Özet"
source: content/C5-data-analysis/03-pca/summary.md
source_hash: "ccf9790f"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- Yükler, merkezlenmiş $X_c = U \Sigma V^{\mathsf T}$ verisinin sağ tekil vektörleridir, skorlar $X_c V_k = U_k \Sigma_k$'dir ve $\lambda_j = \sigma_j^2 / (n - 1)$'dir (@def:eym-scores, @eq:eym-s-from-svd).
- $k$ bileşenden yeniden oluşturma, karesel hatası $(n - 1) \sum_{j > k} \lambda_j$ olan kesik tekil değer ayrışımıdır (@prop:eym-reconstruction-error).
- Bir program $X_c$'nin tekil değer ayrışımını hesaplar ve $\sigma_1 / \sigma_j$ oranının karesini alacak olan $S$'yi hiç oluşturmaz (@alg:eym-pca). Satırdan çok değişken varsa $X_c X_c^{\mathsf T}$ Gram matrisini kullanabilir (@prop:eym-gram-trick).
- Bileşenlerin sayısı varyansın payından, yamaç birikinti grafiğinden (@def:eym-scree), Kaiser kuralından ya da paralel analizden (@alg:eym-parallel) gelir. Rakamlar için $\%80$'lik pay 13, Kaiser kuralı 14, paralel analiz 9 verir ve yamaç birikinti grafiğinin belirgin bir dirseği yoktur.
- Üniter değişmez bir norm, tekil değerlerin simetrik bir ayar fonksiyonudur (@def:eym-symmetric-gauge, @prop:eym-ui-gauge) ve bir ayar fonksiyonu mutlak değerlere göre monotondur (@prop:eym-gauge-monotone).
- Eckart-Young-Mirsky teoremi: her üniter değişmez normda $A_k$ kesik tekil değer ayrışımı, rankı $k$ olan bir en iyi yaklaşımdır. Hatası, tekil değerlerin kuyruğunun normudur (@thm:eym-mirsky-approximation, @cor:eym-ky-fan, @cor:eym-nuclear). Frobenius normunda $\sigma_k > \sigma_{k+1}$ iken tek en iyi yaklaşım odur (@thm:eym-frobenius-unique).
- Örneklemin temel alt uzayı, en büyük kanonik açının sinüsü bakımından, gerçeğinden en çok $\lVert S - \Sigma \rVert_2 / \delta$ uzaktır (@thm:eym-direction-stability).
- Bir uzaklık kareleri matrisi ancak ve ancak çift merkezlemesi pozitif yarı tanımlı ise noktalardan gelir (@def:eym-double-centring, @thm:eym-torgerson). Klasik ölçekleme $B$'nin en üstteki özvektörlerini tutar, Frobenius normunda optimaldir ve uzaklıklar noktalardan geldiğinde temel skorları verir (@def:eym-classical-mds, @thm:eym-mds-optimal, @alg:eym-mds).
- Biplot, skorları ve yükleri tek bir düzlemde çizer. Olasılıksal temel bileşenlerin en çok olabilirlik kestirimi tekil değer ayrışımıdır (@def:eym-ppca, @thm:eym-ppca). Bir aykırı değer bileşenleri çok döndürebilir.

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $V_k$ | ilk $k$ yükün $p$'ye $k$ boyutlu matrisi | @sec:eym-svd |
| $A_k$ | bir $A$ matrisinin $k$ ranklı kesik tekil değer ayrışımı | @sec:eym-svd |
| $\Phi(x)$ | simetrik bir ayar fonksiyonu, $\mathbb{R}^\nu$ üzerinde permütasyonlar ve işaret değişiklikleri altında değişmez bir norm | @sec:eym-milestone |
| $\lVert A \rVert_*$ | bir matrisin nükleer normu, tekil değerlerinin toplamı | @sec:eym-milestone |
| $B$ | uzaklıkların karelerinden oluşan bir $D$ matrisinin çift merkezlenmiş $-JDJ/2$ matrisi | @sec:eym-mds |
