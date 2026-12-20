---
title: Özet
source: content/C3-numerical-linear-algebra/08-sparse-direct/summary.md
source_hash: "c7979a6e"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- Sıkıştırılmış seyrek satır biçimi (@def:spm-csr), $\operatorname{nnz}(A)$ değer, $\operatorname{nnz}(A)$ indis ve $n + 1$ gösterici saklar. $Ax$ çarpımı $2 \operatorname{nnz}(A)$ flop tutar (@prop:spm-csr-matvec).
- $G(A)$ çizgesinden (@def:spm-matrix-graph) bir köşeyi yok etmek, onun komşularını birleştirir. Dolgu yolu teoremi (@thm:spm-fill-path) gereğince $l_{ij} \ne 0$ olur ancak ve ancak $i$ köşesinden $j$ köşesine, bütün iç köşeleri $j$'nin altında olan bir yol varsa. $c_j$ sıfır olmayan elemanı olan bir sütun $c_j^{2}$ flop tutar.
- $L$'nin satırları yok etme ağacının (@def:spm-elimination-tree, @thm:spm-etree-rows) alt ağaçlarıdır. Sembolik ayrışım $O(\operatorname{nnz}(A) + \operatorname{nnz}(L))$ tutar (@prop:spm-symbolic) ve ağaç, paralel işler için bir çizelgedir.
- Izgaranın doğal sıralamasında $\operatorname{nnz}(L) = k^{3} + k - 1$ olur (@prop:spm-band-grid). Çarpan zarfın içinde kalır (@thm:spm-envelope-fill) ve ters Cuthill-McKee zarfı küçültür.
- En küçük derece sıralaması için ispatlanmış bir sınır yoktur, ama bizim ızgaralarımızda en az sıfır olmayan elemanı verir (@prop:spm-arrow).
- İç içe bölme (@def:spm-nested-dissection), ızgarada $O(k^{2} \log k)$ sıfır olmayan eleman ve $O(k^{3})$ flop verir (@thm:spm-nested-dissection-grid). Hiçbir sıralama $c k^{3}$ floptan daha iyisini yapamaz (@thm:spm-hmr-lower). Düzlemsel ayırıcılar bunu bütün düzlemsel çizgelere genişletir (@prop:spm-planar-separator).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\operatorname{nnz}(A)$ | bir matrisin sıfır olmayan elemanlarının sayısı | @sec:spm-storage |
| $G(A)$ | simetrik desenli bir matrisin çizgesi | @sec:spm-graph |
| $\operatorname{parent}(j)$ | yok etme ağacında $j$ sütununun ebeveyni | @sec:spm-etree |
| $\operatorname{Env}(A)$ | simetrik bir matrisin zarfı | @sec:spm-rcm |
