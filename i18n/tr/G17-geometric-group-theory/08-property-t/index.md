---
title: "Kazhdan (T) özelliği"
source: content/G17-geometric-group-theory/08-property-t/index.md
source_hash: "a46ec000"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir grup bir Hilbert uzayı üzerinde, bazı vektörler az hareket edecek ve $\neq 0$ olan hiçbir vektör sabit kalmayacak şekilde etki edebilir. $\mathbb{Z}$ için bunu yapmak kolaydır (@fig:kazh-opening). (T) özelliğine sahip bir grup için bu olanaksızdır: grubun elemanlarının sonlu bir kümesi bir vektörü az hareket ettiriyorsa, grubun tamamı o vektörün yakınındaki bir vektörü sabit bırakır. Bu, grubun Hilbert uzayları üzerindeki bütün etkileri hakkında bir koşuldur, ama yine de sonlu bir hesap onu ispatlayabilir. Böyle bir grup, bir ağaç üzerindeki her etkisinde bir noktayı sabit bırakır. Sonlu bölümleri, az ayrıtlı olan ve iki büyük parçaya kesilmesi zor olan çizgeler verir.

::: figure fig:kazh-opening {fig=g17-kazh-opening width=0.9}
$\mathbb{Z}$ üzerinde, $0, 1, \dots, 24$ noktalarında $\frac15$ değerini alan $f_{25}$ fonksiyonunun (dolu noktalar) uzunluğu $1$'dir. Ötelenmişi $\pi(2)f_{25}$ (çemberler) ondan, ikisi bir uçta ikisi öbür uçta olmak üzere dört noktada farklıdır. Dolayısıyla $\| \pi(2)f_{25} - f_{25} \|^2 = \frac{4}{25}$.
:::

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir $(S, \varepsilon)$ çiftini bir grubun temsilleri üzerinde test etmek;
- (T) özelliğini bir bölüm, bir ağaç ya da sonlu indeksli amenabl bir alt grup yardımıyla dışlamak;
- hemen hemen değişmez vektörlerden sabit noktalı etkilere geçmek ve geri dönmek;
- (T) özelliğini sonlu bir çizgenin özdeğerleriyle ispatlamak;
- $SL(3, \mathbb{Z})$'nin neden (T) özelliğine sahip olduğunu ve sonlu bölümlerinin neden bir genişletici ailesi oluşturduğunu açıklamak;
- bir grup halkasındaki bir kareler toplamını kesin kesirlerle kontrol etmek.

## Ön koşullar

Cayley çizgelerine (@def:wmet-word-metric), FA özelliğine (@def:bsth-fa) ve Bölüm 7'deki ortalama alma operatörü ile amenabl gruplara (@def:amen-group, @thm:amen-kesten) ihtiyacınız var. Analizden Hilbert uzaylarına (@thm:hilb-decomposition), öz-eşlenik operatörlere (@thm:sptr-self-adjoint), değişmeli C*-cebirlerine (@thm:gelf-naimark) ve fonksiyonellerin ölçülerle temsiline (@thm:rmk-riesz) ihtiyacınız var.

Bir Cayley çizgesinin ayrıtları $x$'ten $xs$'ye gider. Bütün iç çarpımlar birinci yerde doğrusaldır. *Simetrik* bir küme, elemanlarının her birinin tersini içerir.
