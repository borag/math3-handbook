---
title: "Özet"
source: content/G7-algebraic-varieties/09-blowing-up/summary.md
source_hash: "c826639a"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- Bir noktanın patlatılması, noktanın yerine oradaki yönlerin kümesini koyar. Düzlem için iki haritası vardır: $(x, y_1) \mapsto (x, xy_1)$ ve $(x_1, y) \mapsto (x_1y, y)$ (@def:blw-plane, @def:blw-variety).
- Bir yüzeyin pürüzsüz bir noktasında patlatma yine pürüzsüzdür ve $E$, $\mathbb{P}^1$'e izomorftur (@prop:blw-local).
- $f$'nin öz dönüşüğü $f_1 = f(x, xy_1)/x^m$'dir. $E$ ile, teğet doğruların yönlerinde kesişir (@prop:blw-strict).
- $X \subseteq \mathbb{A}^n$ için istisnai küme, teğet koninin doğrularından oluşur. Koni, $I(X)$'in bütün elemanlarının en düşük dereceli kısımlarını kullanır (@thm:blw-tangent-cone).
- Sonlu sayıda patlatma, katlı çarpanı olmayan bir düzlem eğrisini her karakteristikte pürüzsüz yapar. Her adım $\delta$'yı $m(m - 1)/2$ kadar azaltır (@thm:blw-resolution). $\operatorname{char} k \ne 2$ ise $A_n$ tipi $A_{n - 2}$ olur (@prop:blw-double).
- $F$ ve $G$'nin $p$'den geçen ortak bir bileşeni yoksa, $p$ ve ona sonsuz yakın noktalar üzerinden $i_p(F, G) = \sum_q m_q(F)m_q(G)$'dir (@thm:blw-noether).
- Karakteristik $0$'da derecesi $d$ olan indirgenemez bir eğrinin geometrik cinsi $(d - 1)(d - 2)/2 - \sum_q m_q(m_q - 1)/2$'dir (@thm:blw-genus).
- Kuadratik Cremona dönüşümü, üç patlatma ve ardından üç büzmedir (@prop:blw-cremona). Tek bir noktada patlatılmış bir kuadrik, iki noktada patlatılmış bir düzlemdir (@prop:blw-quadric).
- $r$ noktada patlatılmış bir düzlem üzerinde ortak bileşeni olmayan iki eğrinin, katlılıklarıyla sayıldığında, $dd' - \sum_i m_im_i'$ ortak noktası vardır (@thm:blw-classes).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\widetilde{X}$, $\sigma$ | bir $X$ varyetesinin bir noktadaki patlatması ve onun $X$ üzerine dönüşümü | @sec:blw-point |
| $E$, $E_i$ | bir patlatmanın istisnai eğrisi ve $p_i$'nin üzerindeki istisnai eğri | @sec:blw-point |
| $\widetilde{C}$ | bir $C$ eğrisinin öz dönüşüğü | @sec:blw-strict |
| $C_0X$ | $X$'in $0$'daki teğet konisi | @sec:blw-strict |
| $f_*$ | $f$'nin orijindeki en düşük dereceli kısmı | @sec:blw-strict |
| $\delta(p)$ | bir eğrinin $p$'deki $\mathcal{O}$ yerel halkası ve onun $\mathcal{O}'$ tam kapanışı için $\mathcal{O}'/\mathcal{O}$'nun boyutu | @sec:blw-resolution |
| $m_q(F)$ | $F$'nin sonsuz yakın bir $q$ noktasındaki katlılığı | @sec:blw-noether |
| $(d; m_1, \dots, m_r)$ | $r$ noktada patlatılmış düzlem üzerindeki bir eğrinin sınıfı | @sec:blw-classes |
