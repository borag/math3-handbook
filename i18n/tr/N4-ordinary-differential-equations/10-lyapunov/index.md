---
title: "Kararlılık ve Lyapunov fonksiyonları"
source: content/N4-ordinary-differential-equations/10-lyapunov/index.md
source_hash: "94175d9d"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Sürtünmeli bir sarkaç gitgide küçülen salınımlarla ileri geri gider ve aşağıda asılı hâlde durur. Denklemini çözemeyiz ama neden durduğunu görebiliriz: sürtünme enerji alır ve en az enerjili tek durum, en alttaki durgunluk hâlidir. @fig:lyap-opening bunu gösteriyor. Yörünge enerjinin düzey eğrilerini içe doğru keser ve enerji $0$'a düşer. Bu bölüm bu düşünceyi bir yönteme dönüştürür. Bir denge noktasının yakınında çözümler boyunca azalan bir fonksiyon, denge noktasının kararlı olduğunu ve çoğu zaman yakındaki çözümleri çektiğini ispatlar. Hiçbir çözümü hesaplamayız.

::: figure fig:lyap-opening {fig=n4-lyap-opening width=1.0}
$(0, 1.9)$ noktasından başlayan sönümlü sarkaç $x_1' = x_2$, $x_2' = -\sin x_1 - \frac14 x_2$. Solda: yörünge (vurgu renginde) ve $E = \frac12 x_2^2 + 1 - \cos x_1$ enerjisinin $E = 0.25, 0.75, 1.25, 1.75$ düzey eğrileri. Sağda: çözüm boyunca $E$. $\dot E = -\frac14 x_2^2$ olduğundan enerji azalır ve yörünge $x_1$ eksenini her kestiğinde bir an için düzleşir.
:::

Aleksandr Lyapunov bu tür fonksiyonları 1892 tarihli tezinde ortaya koydu [@lyapunov1992]. Bölüm 9, doğrusallaştırmanın özdeğerleri sanal eksenin dışında kaldığında kararlılığa doğrusallaştırmadan karar verir. Lyapunov yöntemi, özdeğerler sanal eksen üzerinde olduğunda da işe yarar ve yalnızca küçük komşuluklar değil, bir denge noktasının çekim havzası içinde kalan bölgeler de verir. Doğrusal sistemlerde, orijin asimptotik kararlı olduğunda her zaman kuadratik bir Lyapunov fonksiyonu vardır ve Lyapunov denklemi onu hesaplar. LaSalle'ın değişmezlik ilkesi [@lasalle1960], fonksiyon sarkaçta olduğu gibi yalnızca zayıf biçimde azaldığında çekimi ispatlar. Gradyan sistemleri ve Hamilton sistemleri doğal bir Lyapunov fonksiyonuyla gelir. Chetaev teoremi, artan bir fonksiyonla kararsızlığı ispatlar.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- kararlı, asimptotik kararlı ve kararsız denge noktalarını tanımlamak ve düzlemdeki doğrusal sistemler için bunlara karar vermek;
- çözümler boyunca $\dot V$ türevini hesaplamak ve bir Lyapunov fonksiyonuyla kararlılığı ve asimptotik kararlılığı ispatlamak;
- bir alt düzey kümesinden çekim havzası içinde kalan bir bölge bulmak ve havzayı bir ızgara üzerinde tahmin etmek;
- $A^{\mathsf T} P + PA = -Q$ Lyapunov denklemini çözmek ve doğrusallaştırmadan asimptotik kararlılığı ispatlamak için kullanmak;
- LaSalle'ın değişmezlik ilkesini ispatlamak ve $\dot V$ denge noktasından daha büyük bir küme üzerinde sıfır olduğunda kullanmak;
- kararlılığa karar vermek için bir gradyan sisteminin $V$ fonksiyonunu ve bir Hamilton sisteminin $H$ Hamiltonyenini kullanmak;
- Chetaev teoremiyle kararsızlığı ispatlamak.

## Ön koşullar

Bölüm 3'ten akışı (@def:exu-flow) ve grup özelliğini (@thm:exu-flow), değişmez kümeleri (@def:exu-invariant), ilk integralleri (@def:exu-first-integral) ve sınırlı bir maksimal çözümün her zaman için var olduğunu (@thm:exu-blowup) bilmeniz gerekir. Bölüm 4'ten akışın sürekli olduğunu (@prop:dep-flow-continuous), Bölüm 2'den matris üstelini ve düzlemdeki doğrusal sistemlerin sınıflandırmasını (@thm:lsys-classification) bilmeniz gerekir. A1'den pozitif tanımlı matrisleri ve testlerini (@thm:positive-definite-tests) bilmeniz gerekir. N2'den zincir kuralını ve ikinci türev testini (@thm:second-derivative-test-rn) bilmeniz gerekir. Bölüm 9 yardımcı olur ama gerekli değildir: çekici denge noktaları hakkındaki teoremini sözle aktarırız.
