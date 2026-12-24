---
title: "Özet"
source: content/C5-data-analysis/12-matrix-completion/summary.md
source_hash: "108e5f12"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- Matris tamamlama, düşük ranklı bir matrise yakın olan bir matrisin gizli elemanlarını bulur. Piksellerinin yarısı gizlenmiş rakamlarda gizli elemanlardaki hatayı, sütun ortalamalarının 0.555'inden 0.406'ya düşürür (@sec:mcp-opening).
- Nükleer norm tekil değerlerin toplamıdır. Spektral normun dualidir (@eq:mcp-dual) ve spektral birim yuvar üzerinde rankın dışbükey zarfıdır (@prop:mcp-fazel). $U_r \Sigma_r V_r^{\mathsf T}$'deki alt gradyanları, $W$ iki uzaya da ortogonal ve $\lVert W \rVert_2 \le 1$ olmak üzere $U_r V_r^{\mathsf T} + W$'dir (@thm:mcp-subdifferential). $Z = U V^{\mathsf T}$ üzerinde $\frac12 (\lVert U \rVert_F^2 + \lVert V \rVert_F^2)$'nin en küçük değeridir (@thm:mcp-variational).
- $\mathcal{D}_\lambda$ tekil değer eşiklemesi, $\lambda \lVert \cdot \rVert_*$'ın proksimal operatörüdür (@thm:mcp-svt). Sert eşikleme, rankın bulunduğu problemi çözer (@sec:mcp-svt).
- Kütlesi az sayıda elemanda olan bir matris ya da boş satırı olan bir maskeyle örneklenen bir matris tamamlanamaz (@prop:mcp-unrecoverable). Eşevresiz matrislerde nükleer norm minimizasyonu için $r (n_1 + n_2) \log^2 n_2$ mertebesinde düzgün dağılımlı örnek yeter (@thm:mcp-recovery).
- Soft-impute gizli elemanları doldurur ve eşikler. Cezalı amaç fonksiyonunu her adımda azaltır ve yinelemelerinin her yığılma noktası onun bir minimum noktasıdır (@thm:mcp-soft-impute, @alg:mcp-soft-impute).
- $U V^{\mathsf T}$ üzerinde alterne en küçük kareler, her satır için bir ridge regresyonu çözer (@prop:mcp-als-ridge). Kendi amaç fonksiyonunu azaltır; bu fonksiyon hiçbir zaman dışbükey olanın altında değildir ve $k$ yeterince büyük olduğunda en küçük değerleri aynıdır (@thm:mcp-als-descent).
- Temel bileşen takibi, bir matrisi düşük ranklı bir parça ile seyrek bir parçaya ayırır (@prop:mcp-rpca).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\lVert A \rVert_*$ | $A$'nın nükleer normu | @sec:mcp-nuclear |
| $\langle A, B \rangle$ | matrislerin $\operatorname{tr}(A^{\mathsf T} B)$ iç çarpımı | @sec:mcp-nuclear |
| $\mathcal{D}_\lambda(A)$ | $A$'nın $\lambda$'daki tekil değer eşiklemesi | @sec:mcp-svt |
| $H_\tau(A)$ | $A$'nın $\tau$'daki sert eşiklemesi | @sec:mcp-svt |
| $\Omega$ | gözlenen konumların kümesi | @sec:mcp-problem |
| $P_\Omega$ | örnekleme operatörü | @sec:mcp-problem |
| $\mu(\mathcal{U})$ | bir alt uzayın eşevreliliği | @sec:mcp-problem |
| $f(Z)$ | soft-impute'un cezalı amaç fonksiyonu | @sec:mcp-soft-impute |
| $F(U, V)$ | alterne en küçük karelerin amaç fonksiyonu | @sec:mcp-als |
