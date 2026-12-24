---
title: "Özet"
source: content/A8-representations-of-finite-groups/04-character-tables/summary.md
source_hash: "fcbe3a3d"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- Karakter tablosu, satırları indirgenemez karakterler, sütunları sınıflar olan, $\chi_i(g_j)$ değerlerinin kare matrisidir (@def:ctab-table).
- Sütunlar da ortogonaldir: $\sum_\chi \chi(g)\overline{\chi(h)}$, $g$ ile $h$ eşlenik ise $|C_G(g)|$, değilse $0$'dır. Demek ki tablo sınıf büyüklüklerini verir ve eksik bir satır ötekilerden çıkar (@thm:ctab-column-orthogonality).
- $\ker\chi = \{g : \chi(g) = \chi(1)\}$ çekirdeği satırdan okunur ve normal alt gruplar çekirdeklerin kesişimleridir. Tablo, $G$'nin basit olup olmadığını gösterir (@prop:ctab-kernel, @thm:ctab-normal-subgroups, @cor:ctab-simple).
- Merkez, her $\chi$ için $|\chi(g)| = \chi(1)$ olan $g$'lerin kümesidir ve $G'$, doğrusal karakterlerin çekirdeklerinin kesişimidir (@prop:ctab-centre, @prop:ctab-derived).
- $G$'nin, çekirdeği $N$'yi içeren karakterleri, $G/N$'nin karakterlerinin yükseltmeleridir (@prop:ctab-lift).
- $G \times H$'nin tablosu, iki grubun tablolarının çarpımıdır; $D_4$ ile $Q_8$'in tablosu aynıdır (@prop:ctab-direct-product, @prop:ctab-d4-q8).
- $A_5$'in tablosunda $\varphi = (1 + \sqrt{5})/2$ ve $1 - \varphi$ elemanları vardır ve tablo $A_5$'in basit olduğunu yeniden gösterir (@thm:ctab-a5).
- $a_{ijk}$ sınıf sabitleri, $xy = g_k$'nin iki sınıftaki çözümlerini sayar ve tablo bunları verir. Birbiriyle değişmeli $k|G|$ ikili vardır (@thm:ctab-class-constants, @prop:ctab-commuting-pairs).
- Sınıf matrisleri birbiriyle değişmelidir ve ortak özvektörleri satırları verir. Dixon'ın yöntemi bir $p \equiv 1 \pmod e$ asalı modülünde çalışır ve kesin değerleri geri elde eder (@alg:ctab-dixon, @alg:ctab-check).
- Tablo elemanların mertebelerini ve kuvvet dönüşümlerini vermez; bunu $D_4$ ile $Q_8$ gösterir (@sec:ctab-limits).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $U_{\chi C}$ | ağırlıklı tablo, $\chi(g_C)$ çarpı $C$'nin büyüklüğünün $G$'nin mertebesine oranının karekökü; üniter bir matris | @sec:ctab-columns |
| $\ker\chi$ | bir $\chi$ karakterinin çekirdeği, $\chi(g) = \chi(1)$ olan $g$ elemanları | @sec:ctab-kernels |
| $\tilde{\chi}$ | $G/N$'nin bir $\psi$ karakterinin yükseltmesi, $\psi$'nin $G \to G/N$ ile bileşkesi | @sec:ctab-kernels |
| $\varphi$ | altın oran, $(1 + \sqrt{5})/2$ | @sec:ctab-small |
| $a_{ijk}$ | sınıf sabiti, $z_i z_j$'de $z_k$'nin katsayısı | @sec:ctab-class-algebra |
