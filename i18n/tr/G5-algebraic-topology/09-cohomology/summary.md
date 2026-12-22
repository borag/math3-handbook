---
title: "Özet"
source: content/G5-algebraic-topology/09-cohomology/summary.md
source_hash: "2ef48dca"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- Bir $n$-kozincir, kosınırı $\delta \varphi = \varphi \circ \partial$ olan bir $\varphi \colon C_n \to G$ homomorfizmasıdır. Bir koçevrimin kosınır olması gerekmez ve engel bir deliktir (@eq:coh-annulus, @eq:coh-coboundary).
- Tensör çarpımı $\mathbb{Z}/n \otimes B \cong B / n B$'yi sağlar ve sağdan tamdır. Katsayılı homoloji $C_\bullet \otimes G$'nin homolojisidir (@def:coh-tensor, @lem:coh-tensor-rules, @lem:coh-right-exact, @eq:coh-coefficients, @prop:coh-rp2).
- Serbest Abel gruplarının alt grupları serbesttir, dolayısıyla her değişmeli grubun bir $0 \to F_1 \to F_0 \to A \to 0$ serbest çözülümü vardır (@def:coh-resolution, @prop:coh-subgroup-free).
- Çözülüme bağlı olmaksızın, $\operatorname{Ext}(A, G)$, $\operatorname{Hom}(F_0, G) \to \operatorname{Hom}(F_1, G)$'nin koçekirdeği, $\operatorname{Tor}(A, G)$ ise $F_1 \otimes G \to F_0 \otimes G$'nin çekirdeğidir. $\operatorname{Ext}(\mathbb{Z}/n, G) \cong G / n G$'dir ve $\operatorname{Tor}(\mathbb{Z}/n, G)$, $G$'nin $n$-burulmasıdır (@def:coh-ext, @def:coh-tor, @thm:coh-ext-well-defined, @prop:coh-ext-cyclic, @prop:coh-tor-cyclic).
- $H^n(X; G)$ tekil kohomolojisi $\operatorname{Hom}(C_\bullet(X), G)$'nin kohomolojisidir ve homolojinin aksiyomlarının duallerini sağlar. Simpleksel, hücresel ve tekil kohomoloji aynıdır (@def:coh-cochain, @lem:coh-dual, @def:coh-cohomology, @thm:coh-cohomology-axioms, @prop:coh-cellular).
- Evrensel katsayı teoremi: serbest bir $C$ zincir kompleksi için $0 \to \operatorname{Ext}(H_{n-1}(C), G) \to H^n(C; G) \to \operatorname{Hom}(H_n(C), G) \to 0$ tamdır ve doğaldır; parçalanır, ama doğal olarak değil. $G = \mathbb{Z}$ ile serbest parça $n$ derecesinde kalır ve burulma bir derece yukarı çıkar (@thm:coh-uct, @eq:coh-uct-space, @eq:coh-uct-z).
- Homoloji için terimler $H_n(C) \otimes G$ ve $\operatorname{Tor}(H_{n-1}(C), G)$'dir. Serbest komplekslerin, homoloji üzerinde izomorfizma olan bir zincir dönüşümü bütün katsayılarla da izomorfizmadır (@thm:coh-uct-homology, @cor:coh-quasi-iso, @alg:coh-coboundary, @alg:coh-uct).
- $H^k(\mathbb{R}P^n)$, $0 < k \le n$ olan çift derecelerde $\mathbb{Z}/2$'dir, Klein şişesi için $H^* = \mathbb{Z}, \mathbb{Z}, \mathbb{Z}/2$ ve $L(m, r)$ için $H^* = \mathbb{Z}, 0, \mathbb{Z}/m, \mathbb{Z}$'dir. Serbest homoloji $H^n(X; G) \cong G^{b_n}$ verir (@prop:coh-rpn, @eq:coh-klein-boundary, @eq:coh-lens, @prop:coh-free-case).
- $H^1(X; G) \cong \operatorname{Hom}(\pi_1(X, x_0), G)$'dir ve bağlantılı bir CW kompleksi için $[f] \mapsto f^* u$ ile $[X, S^1] \cong H^1(X; \mathbb{Z})$'dir. Çember $H^1(\cdot; \mathbb{Z})$'yi temsil eder (@prop:coh-h1-hom, @thm:coh-circle-maps, Kısım 9.8).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\delta$ | kozincirlerin $\varphi \mapsto \varphi \circ \partial$ kosınırı ve kohomolojide uzun bir tam dizinin bağlantı homomorfizması | @sec:coh-examples |
| $A \otimes B$, $a \otimes b$ | değişmeli grupların tensör çarpımı ve elemanları | @sec:coh-coefficients |
| $H_n(X; G)$ | katsayıları $G$'de olan homoloji | @sec:coh-coefficients |
| $\operatorname{Ext}(A, G)$ | $A$ ve $G$'nin Ext grubu | @sec:coh-ext |
| $\operatorname{Tor}(A, G)$ | $A$ ve $G$'nin Tor grubu | @sec:coh-ext |
| $Z^n(C)$, $B^n(C)$ | bir kozincir kompleksinin koçevrimleri ve kosınırları | @sec:coh-cohomology |
| $C^n(X; G)$ | $X$'in değerleri $G$'de olan tekil $n$-kozincirleri | @sec:coh-cohomology |
| $H^n(X; G)$, $H^n(X, A; G)$ | bir uzayın ve bir çiftin tekil kohomolojisi | @sec:coh-cohomology |
| $f^\sharp$ | bir $f$ dönüşümünün indüklediği $\varphi \mapsto \varphi \circ f_\sharp$ kozincir dönüşümü | @sec:coh-cohomology |
| $\operatorname{Hom}(A, G)$ | $A$'dan $G$'ye giden homomorfizmaların grubu | @sec:coh-ext |
| $\operatorname{ev}$ | $H^n(C; G) \to \operatorname{Hom}(H_n(C), G)$ değerlendirmesi, $\operatorname{ev}[\varphi]([z]) = \varphi(z)$ | @sec:coh-uct |
| $[X, S^1]$ | $X$'ten çembere giden dönüşümlerin homotopi sınıflarının grubu | @sec:coh-circle-maps |
| $u$ | $H^1(S^1)$'de her ilmeğin derecesini veren sınıf | @sec:coh-circle-maps |
| $\Theta$ | $[X, S^1] \to H^1(X; \mathbb{Z})$, $[f] \mapsto f^* u$ izomorfizması | @sec:coh-circle-maps |
