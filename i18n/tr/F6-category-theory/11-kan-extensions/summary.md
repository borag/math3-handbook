---
title: "Özet"
source: content/F6-category-theory/11-kan-extensions/summary.md
source_hash: "fa2934b7"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- $G$'nin bir $H$ alt grubu için, $G$-kümelerinin $H$-kümelerine kısıtlamasının sol eşleniği $X \mapsto G \times_H X$, sağ eşleniği $X \mapsto \operatorname{Hom}_H(G, X)$'tir (@thm:kan-induced). Bunların $[G : H] \, |X|$ ve $|X|^{[G : H]}$ elemanı vardır (@prop:kan-counts).
- $F$'nin $K$ boyunca bir sol Kan genişlemesi, evrensel bir $\eta \colon F \Rightarrow (\operatorname{Lan}_K F) K$ dönüşümü olan bir $\operatorname{Lan}_K F$ funktörüdür (@def:kan-left); sağ Kan genişlemesi bunun dualidir (@def:kan-right). Bütün $F$'ler için var olduklarında, $K^\ast$ kısıtlamasının sol ve sağ eşlenikleridir (@thm:kan-adjoint).
- Kolimitler ve limitler, $\mathsf{1}$'e giden funktör boyunca Kan genişlemeleridir (@prop:kan-limits); indüklenmiş $G$-kümeleri de $\mathsf{B}H \to \mathsf{B}G$ boyunca Kan genişlemeleridir.
- Noktasal formül $(\operatorname{Lan}_K F)(d)$'yi $(K \downarrow d)$ virgül kategorisi üzerinden bir kolimit olarak, $(\operatorname{Ran}_K F)(d)$'yi de $(d \downarrow K)$ üzerinden bir limit olarak hesaplar (@thm:kan-pointwise). Demek ki kotam bir kategoriye giden Kan genişlemeleri, küçük bir kategoriden yerel olarak küçük bir kategoriye giden funktörler boyunca vardır ve $\eta$, tam sadık bir $K$ boyunca bir izomorfizmadır.
- $F \dashv G$ ise $G \cong \operatorname{Lan}_F 1$ ve $F \cong \operatorname{Ran}_G 1$ olur (@thm:kan-adjoints) ve sol eşlenikler sol Kan genişlemelerini korur (@prop:kan-preserve).
- Her ön demet, elemanlar kategorisi üzerinden temsil edilebilir $\mathsf{y}(c)$ ön demetlerinin kolimitidir (@thm:kan-density). Küçük bir kategoriden kotam bir kategoriye giden bir $F$ funktörü, $\mathsf{y}$ boyunca bir sol eşleniğe genişler; bu, kolimitleri koruyan tek genişlemedir (@thm:kan-yoneda-extension).
- Bir $\int^{c} H(c, c)$ koucu evrensel bir kokamadır (@def:kan-coend). Bir grubun eşlenik sınıfları ve $A \times_H X$ dengeli çarpımları kouçlardır, $\operatorname{Nat}(F, G)$ bir uçtur (@prop:kan-end-nat) ve noktasal formül bir kouçtur (@prop:kan-coend-formula).
- `kan` paketi, sonlu kategoriler ve gruplar için Lan, Ran ve indüklenmiş $G$-kümelerini hesaplar (@alg:kan-lan, @alg:kan-ran).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $G \times_H X$ | bir $X$ $H$-kümesinin indüklenmiş $G$-kümesi, $(g h, x) \sim (g, h x)$ farkıyla $(g, x)$ ikilileri | @sec:kan-induced |
| $\operatorname{Hom}_H(G, X)$ | bir $X$ $H$-kümesinin koindüklenmiş $G$-kümesi, $G$'den $X$'e giden ve $\varphi(h g) = h \varphi(g)$ olan $\varphi$ fonksiyonları | @sec:kan-induced |
| $\operatorname{Lan}_{K} F$ | bir $F$ funktörünün bir $K$ funktörü boyunca sol Kan genişlemesi | @sec:kan-definition |
| $\operatorname{Ran}_{K} F$ | bir $F$ funktörünün bir $K$ funktörü boyunca sağ Kan genişlemesi | @sec:kan-definition |
| $K^\ast$ | bir $K$ funktörü boyunca kısıtlama, funktör kategorileri arasında $S \mapsto S K$ funktörü | @sec:kan-definition |
| $(K \downarrow d)$ | $a$, $K(c)$'den $d$'ye bir morfizma olmak üzere $(c, a)$ ikililerinin virgül kategorisi | @sec:kan-pointwise |
| $(d \downarrow K)$ | $a$, $d$'den $K(c)$'ye bir morfizma olmak üzere $(c, a)$ ikililerinin virgül kategorisi | @sec:kan-pointwise |
| $\int^{c} H(c, c)$ | $\mathcal{C}$'nin karşıtı ile $\mathcal{C}$'nin çarpımı üzerindeki bir $H$ funktörünün koucu | @sec:kan-coends |
| $\int_{c} H(c, c)$ | $\mathcal{C}$'nin karşıtı ile $\mathcal{C}$'nin çarpımı üzerindeki bir $H$ funktörünün ucu | @sec:kan-coends |
