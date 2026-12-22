---
title: "Özet"
source: content/G5-algebraic-topology/07-exact-sequences-excision/summary.md
source_hash: "00a329db"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- Zincir komplekslerinin bir kısa tam dizisi homolojide bir uzun tam dizi verir. Bağlantı homomorfizması bir çevrimi yukarı kaldırır, sınırını alır ve onu geri çeker; dizi doğaldır (@thm:exc-long-exact, @eq:exc-connecting).
- Beşer gruplu iki tam satırın bir dönüşümünde dıştaki dört dönüşüm izomorfizma ise ortadaki de öyledir (@prop:exc-five-lemma).
- $H_n(X, A)$ bağıl homolojisi, $C_\bullet(X) / C_\bullet(A)$'nın homolojisidir. Her çiftin ve her üçlünün bir uzun tam dizisi vardır ve $A \to X$ bir homotopi denkliği olduğunda $H_n(X, A) = 0$'dır (@def:exc-relative, @prop:exc-pair-sequence).
- Eksizyon: $Z$'nin kapanışı $A$'nın içinin içindeyse $H_n(X \setminus Z, A \setminus Z) \cong H_n(X, A)$'dır. İspat, simpleksleri her parça küçük olana kadar barisentrik altbölüntülere ayırır ve küçük simplekslerin zincirleri bütün zincirlerle aynı homolojiye sahiptir (@thm:exc-excision, @def:exc-subdivision, @lem:exc-diameter, @prop:exc-small-chains).
- Bir iyi çift için $H_n(X, A) \cong \tilde{H}_n(X / A)$'dır. Bununla simpleksel ve tekil homoloji, hem uzaylar hem çiftler için aynıdır (@def:exc-good-pair, @prop:exc-good-pair-quotient, @lem:exc-simplex-pair, @thm:shom-simplicial-singular, @prop:exc-simplicial-singular).
- Süspansiyon indirgenmiş homolojiyi bir kaydırır ve $\tilde{H}_k(S^n)$, $k = n$ için $\mathbb{Z}$, öteki durumlarda $0$'dır. Demek ki $D^n$'nin $S^{n-1}$ üzerine bir retraksiyonu yoktur, her $D^n \to D^n$ dönüşümünün bir sabit noktası vardır ve $m \ne n$ için $\mathbb{R}^m$ ve $\mathbb{R}^n$'nin açık kümeleri homeomorf değildir (@prop:exc-suspension, @thm:exc-spheres, @cor:exc-brouwer, @cor:exc-invariance-dimension).
- $A$ ve $B$'nin içleri $X$'i örtüyorsa homolojide Mayer-Vietoris dizisi $H_n(A \cap B)$, $H_n(A) \oplus H_n(B)$ ve $H_n(X)$'i birbirine bağlar. $H_n(M_g) \cong \mathbb{Z}, \mathbb{Z}^{2g}, \mathbb{Z}$ ve $H_n(N_h) \cong \mathbb{Z}, \mathbb{Z}^{h-1} \oplus \mathbb{Z}/2, 0$ gruplarını, kama toplamlarının homolojisini ve dört noktalı çember için $S^1$'in homolojisini verir (@thm:exc-mayer-vietoris, @eq:exc-two-cell, @eq:exc-wedge).
- $\mathbb{Q}$ üzerinde $X = A \cup B$'nin Betti sayıları, parçalarınkilerden ve $\varphi_n$ ranklarından çıkar ve Go paketi `mayervietoris` bunları hesaplar (@eq:exc-mv-ranks, @alg:exc-subdivide, @alg:exc-mv).
- $H_n(M, M - x)$ yerel homolojisi, bir $n$-manifoldun bir iç noktasında $\mathbb{Z}$, bir sınır noktasında $0$'dır, dolayısıyla sınır iyi tanımlıdır (@def:exc-local-homology, @prop:exc-manifold-local, @cor:exc-boundary).
- Gömülü bir disk $S^n$'yi ayırmaz; gömülü bir $(n-1)$-küre ise onu, her birinin sınırı bu küre olan iki parçaya ayırır. $\mathbb{R}^n$'nin bir açık kümesinden $\mathbb{R}^n$'ye sürekli ve birebir bir dönüşüm açıktır (@prop:exc-complements, @thm:exc-jordan-brouwer, @thm:exc-invariance-domain).
- Uzun tam dizi, A6'nın her derecede uygulanan yılan lemmasıdır (Kısım 7.7).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\partial_n$ | $\partial$ yazılan $H_n(C_\bullet) \to H_{n-1}(A_\bullet)$ bağlantı homomorfizması | @sec:exc-long-exact |
| $C_\bullet(X, A)$ | $C_\bullet(X) / C_\bullet(A)$ bağıl zincirleri | @sec:exc-long-exact |
| $H_n(X, A)$ | $(X, A)$ çiftinin bağıl homoloji grubu | @sec:exc-long-exact |
| $\operatorname{Sd}$ | zincirlerin, bir simpleksin ya da bir kompleksin barisentrik altbölüntüsü | @sec:exc-excision |
| $C^{\mathcal{U}}_\bullet(X)$, $H^{\mathcal{U}}_n(X)$ | $\mathcal{U}$ örtüsü için küçük olan simplekslerin zincirleri ve bunların homolojisi | @sec:exc-excision |
| $\Phi$, $\Psi$ | Mayer-Vietoris dizisinin $x \mapsto (i_* x, -j_* x)$ ve $(y, z) \mapsto k_* y + l_* z$ dönüşümleri | @sec:exc-mayer-vietoris |
| $\varphi_n$ | $\Phi$'nin $n$ derecesinde, $\mathbb{Q}$ üzerindeki rankı | @sec:exc-mayer-vietoris |
| $H_n(X, X - x)$ | $X$'in $x$'teki yerel homoloji grubu | @sec:exc-invariance |
| $\mathbb{H}^n$ | $\mathbb{R}^n$'nin $y_n \ge 0$ kapalı yarı uzayı | @sec:exc-invariance |
