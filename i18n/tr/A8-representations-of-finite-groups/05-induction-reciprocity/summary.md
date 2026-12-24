---
title: "Özet"
source: content/A8-representations-of-finite-groups/05-induction-reciprocity/summary.md
source_hash: "901af860"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- Kısıtlama uzayı korur ve $H$'nin dışındaki elemanları unutur; indirgenemez $\chi$ için $\langle \operatorname{Res}\chi, \operatorname{Res}\chi \rangle_H \le [G : H]$ olur (@def:indr-restriction, Kısım 5.1).
- İndüklenmiş temsilin matrisleri blok monomiyaldir ve karakteri $\operatorname{Ind}\psi(g) = \frac{1}{|H|}\sum_x \psi^{\circ}(x^{-1}gx)$, bir $C$ sınıfı üzerinde ise $\frac{|G|}{|H||C|}\sum_{h \in C \cap H}\psi(h)$'dir (@thm:indr-induced-character).
- Frobenius karşılıklılığı: $\langle \operatorname{Ind}\psi, \varphi \rangle_G = \langle \psi, \operatorname{Res}\varphi \rangle_H$ (@thm:indr-frobenius-reciprocity). Demek ki $\operatorname{Ind}(\psi \cdot \operatorname{Res}\varphi) = \operatorname{Ind}\psi \cdot \varphi$ olur ve her indirgenemez $\chi$ bir $\operatorname{Ind}\psi$'de geçer (@prop:indr-push-pull, @cor:indr-constituent).
- Bir permütasyon karakteri $\operatorname{Ind}_H^G 1$'dir, normu ranktır ve $\pi - 1$ ancak ve ancak etki iki kat geçişli ise indirgenemezdir (@prop:indr-rank, @thm:indr-doubly-transitive).
- Değişmeli alt gruplardan indüksiyon dereceleri indeksle sınırlar ve $A_4$, $S_4$, $D_n$ ve $F_{20}$'nin tablolarını verir (@prop:indr-abelian-subgroup).
- Her karakter, devirli alt gruplardan indüklenmiş karakterlerin rasyonel katsayılı bir bileşimi (@thm:indr-artin), elemanter alt gruplardan indüklenmiş karakterlerin ise tam sayı katsayılı bir bileşimidir (@thm:indr-brauer).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\operatorname{Res}^G_H$ | bir temsilin ya da bir sınıf fonksiyonunun $G$'den bir $H$ alt grubuna kısıtlaması | @sec:indr-opening |
| $\operatorname{Ind}_H^G$ | bir temsilin ya da bir sınıf fonksiyonunun bir $H$ alt grubundan $G$'ye indüksiyonu | @sec:indr-induced |
| $\psi^{\circ}$ | $H$ üzerindeki $\psi$ fonksiyonunun, $H$'nin dışında 0 alınarak $G$'ye genişletilmesi | @sec:indr-induced |
| $\pi$ | $G$'nin sonlu bir küme üzerindeki bir etkisinin permütasyon karakteri; $\pi(g)$, $g$'nin sabit bıraktığı noktaların sayısı | @sec:indr-permutation |
