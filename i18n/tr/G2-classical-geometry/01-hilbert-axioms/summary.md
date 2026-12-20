---
title: Özet
source: content/G2-classical-geometry/01-hilbert-axioms/summary.md
source_hash: "dedfd799"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- Öklid'in postulatları rasyonel düzlemde geçerlidir. Bu düzlemde onun ilk önermesindeki iki çember kesişmez (@ex:hax-rational-plane). Playfair aksiyomu, bir doğrunun dışındaki bir noktadan bu doğruya en çok bir paralel geçtiğini söyler (@def:hax-playfair).
- Bir geliş geometrisinde noktalar ve doğrular vardır ve I1'den I3'e kadar olan aksiyomlar geçerlidir (@def:hax-incidence-geometry). Bir model, aksiyomların geçerli olduğu bir yapıdır (@def:hax-model). Fano düzleminde paralel yoktur (@prop:hax-fano-no-parallels), bu yüzden Playfair aksiyomu I1, I2 ve I3'ten çıkmaz (@prop:hax-parallels-independent).
- B1'den B4'e kadar olan sıralama aksiyomları ve Pasch aksiyomu (@def:hax-betweenness, @def:hax-pasch) düzlemin ayrılmasını verir: her doğru düzlemi iki tarafa ayırır (@thm:hax-plane-separation). Bir açının köşesinden çıkıp iç bölgesine giden bir ışın, karşıdaki doğru parçasıyla kesişir (@thm:hax-crossbar).
- C1'den C6'ya kadar olan eşlik aksiyomları KAK ile biter (@def:hax-congruence); bir Hilbert düzlemi geliş, sıralama ve eşlik aksiyomlarını sağlar (@def:hax-hilbert-plane). Bir Hilbert düzleminde ikizkenar bir üçgenin taban açıları eştir, AKA ve KKK geçerlidir ve bir dış açı, komşu olmayan her iç açıdan büyüktür (@thm:hax-isosceles, @thm:hax-asa, @thm:hax-sss, @thm:hax-exterior-angle).
- Arşimet aksiyomuyla (@def:hax-archimedes) her üçgenin açı toplamı en çok $180$'dir (@thm:hax-saccheri-legendre). Şu önermeler denktir: Playfair aksiyomu geçerlidir; açı toplamı $180$'dir; bir dikdörtgen vardır; benzer olup eş olmayan iki üçgen vardır (@thm:hax-parallel-equivalents).
- Kartezyen düzlem, Playfair aksiyomunu sağlayan bir Hilbert düzlemidir (@thm:hax-cartesian-model); Arşimet ve tamlık aksiyomlarıyla birlikte tek modeldir (@thm:hax-categorical). Rasyonel düzlem bir Hilbert düzlemi değildir (@ex:hax-rational-not-hilbert) ve taksi düzlemi KAK'ın bağımsız olduğunu gösterir (@prop:hax-taxicab-sas).
- $q$ elemanlı bir sonlu cisim üzerindeki düzlem, $q^2$ noktalı bir sonlu afin düzlemdir (@prop:hax-plane-over-field). Her sonlu afin düzlemde bir $n$ mertebesi vardır: her doğru üzerinde $n$ nokta, düzlemde toplam $n^2$ nokta bulunur (@prop:hax-finite-affine-counts). @alg:hax-check-axioms, sonlu bir yapı için aksiyomları test eder.

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\ell \parallel m$ | $\ell$ ve $m$ doğruları paraleldir | @sec:hax-incidence |
| $\angle BAC$ | köşesi $A$ olan ve $AB$ ile $AC$ ışınlarından oluşan açı | @sec:hax-betweenness |
| $AB \cong CD$ | iki doğru parçası, açı ya da üçgen eştir | @sec:hax-congruence |
| $d_T(P, Q)$ | $P$ ve $Q$ noktalarının taksi uzaklığı | @sec:hax-cartesian |
