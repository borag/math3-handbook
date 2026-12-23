---
title: "Fark bölümleriyle L²'de düzenlilik"
source: content/N11-elliptic-equations/04-l2-regularity/index.md
source_hash: "b76bed34"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$-\Delta u = f$ denklemi $\partial_{11} u + \dots + \partial_{nn} u$ toplamı hakkında bir şey söyler. Terimlerin her biri hakkında da karışık türevler hakkında da hiçbir şey söylemez. $x^2 - y^2$ fonksiyonunun Laplasyeni $0$'dır, oysa ikinci türevleri küçük değildir. İki büyük ikinci türev küçük bir toplamın arkasına gizlenemez mi?

Tek bir noktada gizlenebilir. Ortalamada gizlenemez. Kompakt destekli fonksiyonlar için $|D^2 u|^2$'nin integrali $(\Delta u)^2$'nin integraline eşittir. Nokta başına tek bir sayı, $L^2$ anlamında, bütün ikinci türevleri denetler.

::: figure fig:edq-opening {fig=n11-edq-opening width=0.95}
$(-1, 1)^2$ karesinde $u = (1 - x^2)^2 (1 - y^2)^2$ için düzey eğrileri; pozitif düzeyler kesiksiz, negatif olanlar kesikli çizilmiştir. Düzeyler dört haritanın hepsinde $\pm 0.7$, $\pm 2.1$, $\pm 3.5$ ve böyle devam eder. (a) $\Delta u$, (b) $\partial_{11} u$, (c) $\partial_{12} u$, (d) $\partial_{22} u$. Karelerin integralleri $53.50$, $20.81$, $5.94$ ve $20.81$'dir ve $53.50 = 20.81 + 2 \cdot 5.94 + 20.81$'dir.
:::

Bu bölüm bu özdeşliği zayıf çözümler üzerine bir teoreme dönüştürür. İkinci türevlerin yerine fark bölümlerini koyarız. Sonuç düzenliliktir: verilerin pürüzsüz olduğu yerde çözüm pürüzsüzdür. Sınırın köşelerinde teorem bozulur ve nasıl bozulduğunu tam olarak hesaplarız.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- $1 < p < \infty$ için $L^p$'deki bir zayıf türevi fark bölümlerinden tanımak;
- bir çözümün bir yuvardaki enerjisini, daha büyük bir yuvardaki büyüklüğüyle sınırlamak;
- bir zayıf çözümün, içeride ve pürüzsüz bir sınıra kadar, $L^2$'de iki türevi olduğunu ispatlamak;
- adımı yinelemek ve pürüzsüz verilerden pürüzsüz çözümler elde etmek;
- bir köşenin açısından, çözümün orada ne kadar tekil olduğunu öngörmek;
- doğrusal sonlu elemanların $L^2$'deki ikinci mertebeden yakınsamasını ispatlamak ve bir köşede mertebeyi onarmak.

## Ön koşullar

Bölüm 1'den: yaklaştırma (@prop:esb-local-approximation), değişken değiştirme (@prop:esb-change), izler ve çekirdekleri (@thm:esb-trace-kernel). Bölüm 2'den: gömme teoremi (@thm:esm-embedding). Bölüm 3'ten: zayıf çözümler (@def:ewk-weak-solution), varlıkları (@thm:ewk-existence) ve sonlu elemanlar (@thm:ewk-fem). N7'den: $L^p$'nin duali (@thm:refl-lp-dual) ve alt dizilerin zayıf limitleri (@thm:wtop-reflexive-ball).

$U$, $\mathbb{R}^n$'nin boştan farklı bir açık alt kümesidir ve $V \Subset U$, $\bar V$'nin $U$'nun kompakt bir alt kümesi olması demektir. $L^2(U)$'nun normu için $\lVert \cdot \rVert$, ikinci türevlerin matrisi için $D^2 u$ ve $|D^2 u|^2 = \sum_{i,j} (\partial_{ij} u)^2$ yazarız. $L$, $A$, $b$, $c$ katsayılı, $a_0$ ve $a_1$ sınırlarıyla düzgün eliptik olan @eq:ewk-operator operatörüdür.
