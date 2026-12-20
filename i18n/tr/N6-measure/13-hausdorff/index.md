---
title: "Hausdorff ölçüsü ve boyutu"
source: content/N6-measure/13-hausdorff/index.md
source_hash: "408b9bee"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Lebesgue ölçüsü, Cantor kümesine ve düzlemdeki bir çembere $0$ ölçüsünü verir. Oysa bu kümeler boş değildir: çemberin bir uzunluğu vardır ve Cantor kümesi her sayılabilir kümeden daha çok nokta içerir. Böyle ince kümeleri nasıl ölçebiliriz? Kümeyi küçük kümelerle örtün ve çaplarının bir kuvvetini toplayın. @fig:haus-opening bunu bir eğri, Cantor kümesi ve bir kare için yapıyor. Her kümenin, toplamların sınırlı kaldığı ve $0$'a yakınsamadığı tek bir kuvveti vardır ve bu kuvvet kümenin boyutudur.

::: figure fig:haus-opening {fig=n6-haus-opening width=0.95}
Küçük kümelerle örtülmüş üç küme. Sol: birim çemberin dörtte biri, çapı $2 \sin(\pi/48)$ olan $12$ daireyle örtülmüş, $\sum d_j \approx 1.570$; bu, $\pi/2$ uzunluğuna yakındır. Orta: Cantor kümesinin $C_0, \dots, C_3$ aşamaları ve $C_3$'ün $8$ aralığı, $s = \log 2/\log 3$ için $\sum d_j^{\,s} = 1$. Sağ: birim kare, çapı $\sqrt2/4$ olan $16$ daireyle örtülmüş, $\sum d_j^{\,2} = 2$.
:::

Bu toplamlar her metrik uzayda işleyen bir ölçüye ihtiyaç duyar; bu yüzden metrik dış ölçüler için Carathéodory testiyle başlıyoruz (@sec:haus-metric-outer). Sonra $\mathcal{H}^s$ Hausdorff ölçüleri gelir (@sec:haus-measure) ve onlarla birlikte Hausdorff boyutu gelir (@sec:haus-dimension). Kendine benzer kümeler için boyut, tek bir denklemin köküdür (@sec:haus-self-similar). Kutu sayma boyutunu hesaplamak daha kolaydır ve bir bilgisayar onu noktalardan tahmin edebilir (@sec:haus-box). Son kısım cilde geriye dönüp bakar (@sec:haus-next).

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- Hausdorff ölçülerini tanımlamak ve Borel kümelerinin neden ölçülebilir olduğunu söylemek;
- $\mathcal{H}^s$ ölçüsünü sayma ölçüsüyle ve Lebesgue ölçüsüyle karşılaştırmak ve hangi sabitin ortaya çıktığını söylemek;
- sayılabilir kümelerin, açık kümelerin, eğrilerin ve kendine benzer kümelerin Hausdorff boyutunu bulmak;
- kütle dağılımı ilkesiyle alt sınırları ispatlamak;
- bir kümenin kutu sayma boyutunu noktalarından hesaplamak.

## Ön koşullar

Bölüm 3'ten dış ölçülere, Carathéodory teoremine, Lebesgue ölçüsünün tekliğine ve Cantor ölçüsü $\mu_c$'ye ihtiyacınız var (@def:omeas-outer-measure, @thm:omeas-caratheodory, @thm:omeas-translation-unique, @prop:omeas-cantor-measure). N3'ten metrik uzaylara, Cantor kümesine, yinelenen fonksiyon sistemlerine ve onların çekicilerine ihtiyacınız var (@def:cpt-cantor-set, @def:cmap-ifs, @thm:cmap-hutchinson).
