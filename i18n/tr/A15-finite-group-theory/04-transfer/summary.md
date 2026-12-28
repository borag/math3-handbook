---
title: Özet
source: content/A15-finite-group-theory/04-transfer/summary.md
source_hash: "e6d12ffc"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- $G$'nin sonlu indeksli bir $H$ alt grubu için $gt_i = t_{i'}h_i$ eşitliğindeki $h_i$ düzeltmelerinin çarpımı bir $G \to H/H'$ homomorfizması, yani transferdir. Temsilcilere bağlı değildir (@thm:tnsf-homomorphism).
- $g$'nin transferi, $g$'nin yan kümeler üzerindeki her devri için bir $s_j^{-1}g^{r_j}s_j$ çarpanı olan bir çarpımdır (@lem:tnsf-evaluation).
- İndeksi $n$ olan merkezî bir alt gruba transfer $g \mapsto g^n$'dir. Merkezin indeksi sonluysa komütatör alt grubu sonludur. $p$ modülündeki kareler üzerine Gauss lemması, bir transferi hesaplamanın iki yolunu karşılaştırır (@thm:tnsf-center, @thm:tnsf-schur, @prop:tnsf-gauss).
- $Z(P)$'nin $G$'de eşlenik olan elemanları $N_G(P)$'de eşleniktir. $P$, $N_G(P)$'nin merkezindeyse $G$'nin bir normal $p$-tümleyeni vardır (@lem:tnsf-burnside-fusion, @thm:tnsf-burnside).
- En küçük asal için devirli bir Sylow alt grubunun normal bir tümleyeni vardır. Mertebesi çift sayı olan, değişmeli olmayan bir basit grubun mertebesi 8'e ya da 12'ye bölünür (@cor:tnsf-smallest-prime, @cor:tnsf-eight-or-twelve).
- $G$'nin bütün Sylow alt grupları devirliyse $G$, mertebeleri aralarında asal olan iki devirli grubun bir yarı direkt çarpımıdır. Karesiz bir mertebedeki grupların sayısı için bir formül vardır (@thm:tnsf-metacyclic, @thm:tnsf-holder).
- Değişmeli bir Sylow alt grubu, $N = N_G(P)$ olmak üzere $P = (P \cap G') \times (P \cap Z(N))$'dir ve $P \cap G' = P \cap N'$ olur (@thm:tnsf-abelian-sylow).
- Beş testli bir elek, 1000'e kadar basit grupların 21 olası mertebesini bırakır ve bunların beşi ortaya çıkar. Mertebesi 168'den küçük olan, değişmeli olmayan bir basit grup $A_5$'tir (@alg:tnsf-sieve, @thm:tnsf-below-168).
- Sonlu bir grupta, komütatör alt grubunun içindeki merkezî bir alt grup, bir $P$ Sylow alt grubuyla $P'$'nin bir alt grubunda kesişir. Sonlu bir mükemmel grubun sonlu bir evrensel merkezî genişlemesi vardır. $A_5$ için bu $\mathrm{SL}_2(5)$'tir (@thm:tnsf-stem, @thm:tnsf-universal, @prop:tnsf-a5-cover).
- Bir Sylow $p$-alt grubuna transferin görüntüsü, değişmeli bir $p$-grubu olan en büyük bölüm grubudur. Bir program onu yan kümelerin temsilcilerinden bulur (@prop:tnsf-largest-quotient, @alg:tnsf-transfer).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $V_{G \to H}$ | $G$'den $H/H'$'ye transfer | @sec:tnsf-transfer |
| $h_i(g)$, $\sigma_g$ | $gt_i = t_{\sigma_g(i)}h_i(g)$ eşitliğindeki düzeltme ve yan kümelerin permütasyonu | @sec:tnsf-transfer |
| $f(n)$ | mertebesi karesiz $n$ olan grupların sayısı | @sec:tnsf-cyclic-sylow |
| $c_d(p)$ | $d$'nin, $p \mid q - 1$ olan $q$ asal bölenlerinin sayısı | @sec:tnsf-cyclic-sylow |
| $n_p$ | Sylow $p$-alt gruplarının sayısı | @sec:tnsf-sieve |
| $\hat G$ | mükemmel bir $G$ grubunun evrensel merkezî genişlemesinin grubu | @sec:tnsf-multiplier |
| $M(G)$ | $G$'nin Schur çarpanı | @sec:tnsf-multiplier |
| $O^p(G)$ | mertebesi $p$ ile aralarında asal olan elemanların ürettiği alt grup | @exr:tnsf-kernel |
