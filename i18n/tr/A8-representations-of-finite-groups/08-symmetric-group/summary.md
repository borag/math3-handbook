---
title: "Özet"
source: content/A8-representations-of-finite-groups/08-symmetric-group/summary.md
source_hash: "878c8901"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- $S_n$'nin sınıfları $n$'nin bölüntüleriyle eşleşir, dolayısıyla $S_n$'nin $p(n)$ indirgenemez karakteri vardır. Devir tipi $\lambda$ olan bir permütasyonun merkezleyeninin mertebesi $z_\lambda = \prod_k k^{m_k} m_k!$'dir (@prop:symr-class-count, @prop:symr-centralizer-order).
- $M^\lambda = \operatorname{Ind}_{S_\lambda}^{S_n} 1$ Young permütasyon modülü tabloitler üzerindeki etkiden gelir ve $\xi^\lambda$ karakteri devirleri satırlara koyma yollarını sayar (@def:symr-young-subgroup, @def:symr-tabloid, @def:symr-permutation-module).
- Ancak ve ancak $\lambda' \trianglerighteq \mu'$ ise $\mu \trianglerighteq \lambda$ olur. $\lambda$'nın bir doldurmasının her satırı, $\mu$'nün bir doldurmasının her sütunuyla en çok bir sayıda kesişiyorsa $\mu \trianglerighteq \lambda$ olur (@prop:symr-dominance-transpose, @lem:symr-row-column).
- $S_\nu \backslash S_n / S_\lambda$ çift yan kümeleri, satır toplamları $\lambda$ ve sütun toplamları $\nu$ olan matrislerle eşleşir (@lem:symr-double-cosets).
- $\xi^\lambda$ ile $\varepsilon\xi^{\lambda'}$'nın tam olarak bir ortak indirgenemez karakteri, $\chi^\lambda$, vardır ve bunlar $S_n$'nin bütün indirgenemez karakterleridir. $\chi^{\lambda'} = \varepsilon\chi^\lambda$ olur (@thm:symr-unique-common, @thm:symr-irreducibles, @prop:symr-conjugate).
- $\xi^\lambda = \chi^\lambda + \sum_{\mu \triangleright \lambda} m_{\lambda\mu}\chi^\mu$'dür, dolayısıyla azalan sözlük sırasında Gram-Schmidt yöntemi tabloyu verir ve $S_n$'nin bütün karakterleri tam sayı değerlidir (@prop:symr-triangular, @prop:symr-gram, @cor:symr-rational).
- $A_n$ üzerinde $\chi^\lambda$, $\lambda \ne \lambda'$ olduğunda indirgenemez kalır, $\lambda = \lambda'$ olduğunda iki karaktere ayrılır (@prop:symr-alternating-split).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\lambda'$ | eşlenik bölüntü; parçaları, $\lambda$'nın diyagramının sütun uzunluklarıdır | @sec:symr-opening |
| $z_\lambda$ | devir tipi $\lambda$ olan bir permütasyonun merkezleyeninin mertebesi | @sec:symr-opening |
| $S_\lambda$ | $\lambda$'nın her bloğunu koruyan permütasyonların Young alt grubu | @sec:symr-young-modules |
| $\{t\}$ | bir $t$ doldurmasının tabloidi | @sec:symr-young-modules |
| $M^\lambda$ | şekli $\lambda$ olan tabloitler üzerindeki Young permütasyon modülü | @sec:symr-young-modules |
| $\xi^\lambda$ | $M^\lambda$'nın karakteri, sabit kalan tabloitlerin sayısı | @sec:symr-young-modules |
| $\mu \trianglerighteq \lambda$ | $\mu$, $\lambda$'ya baskındır | @sec:symr-dominance |
| $\mu \triangleright \lambda$ | bölüntülerin kesin baskınlığı; $\mu$, $\lambda$'ya baskındır ve $\lambda$'dan farklıdır | @sec:symr-dominance |
| $\chi^\lambda$ | $S_n$'nin $\lambda$ bölüntüsüne ait indirgenemez karakteri | @sec:symr-characters |
| $f^\lambda$ | Young kafesinde boş diyagramdan $\lambda$'ya giden yolların sayısı | @sec:symr-lattice |
