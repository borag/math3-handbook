---
title: Kartezyen model
source: content/G2-classical-geometry/01-hilbert-axioms/06-hax-cartesian.md
source_hash: "691959ac"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Şimdiye kadar aksiyomların küçük modelleri vardı, büyük bir modeli yoktu. Bu kısım $\mathbb{R}^2$'nin bir Hilbert düzlemi olduğunu kontrol eder. Bu, gerçek sayılar tutarlıysa aksiyomların da tutarlı olduğunu ispatlar. Sonra tek bir bağıntıyı değiştirerek KAK'ın diğer aksiyomlardan çıkmadığını gösterir.

::: theorem thm:hax-cartesian-model (Kartezyen düzlem) {lean="none: the proof needs a check of each axiom of a Hilbert plane in coordinates, and it is long"}
Noktalar $\mathbb{R}^2$'nin elemanları, doğrular da $(a, b) \ne (0, 0)$ olmak üzere $\{ (x, y) : ax + by = c \}$ kümeleri olsun. $B$, bir $0 < t < 1$ için $B = A + t(C - A)$ ise $A$ ile $C$ arasında olsun. Aynı $\lVert B - A \rVert$ uzunluğuna sahip doğru parçaları eş, aynı ölçüye sahip açılar da eş olsun; burada $\angle BAC$ açısının derece cinsinden ölçüsü $\arccos \frac{(B - A) \cdot (C - A)}{\lVert B - A \rVert \, \lVert C - A \rVert}$ olur. Bu yapı, derece ölçüsü olan bir Hilbert düzlemidir ve bu düzlemde Playfair aksiyomu ve Arşimet aksiyomu geçerlidir.
:::

::: proof
Geliş. Birbirinden farklı iki nokta tek bir doğru üzerindedir: $(a, b, c)$ katsayıları iki doğrusal denklemi sağlar ve çözümler $\mathbb{R}^3$'ün orijininden geçen bir doğru oluşturur, bu da tek bir küme verir. Bir doğru sonsuz sayıda nokta içerir ve $(0, 0)$, $(1, 0)$, $(0, 1)$ doğrusal değildir.

Sıralama. Bir doğru, üzerindeki bir $P$ noktası ve $\mathbf{v} \ne \mathbf{0}$ vektörü için $s \mapsto P + s\mathbf{v}$ fonksiyonunun görüntüsüdür. Bir nokta, ancak ve ancak $s$ değeri diğer ikisinin değerleri arasındaysa onların arasındadır. Bu yüzden B1, B2 ve B3, $\mathbb{R}$'nin sıralaması hakkındaki olgulardır. Pasch aksiyomu için $\ell$, $f(x, y) = ax + by - c$ olmak üzere $f(x, y) = 0$ doğrusu olsun. O zaman şu eşitlik geçerlidir:
$$f(A + t(C - A)) = (1 - t) f(A) + t f(C),$$
bu yüzden $A$ ve $C$ noktaları $\ell$ üzerinde değilse, $AC$ doğru parçası ancak ve ancak $f(A)$ ile $f(C)$ zıt işaretliyse $\ell$ ile kesişir. $\ell$, $AB$ ile kesişirse $f(A)$ ve $f(B)$ zıt işaretlidir ve $f(C) \ne 0$ değeri birinin işaretini taşır, ötekinin ise zıt işaretini taşır. Dolayısıyla $\ell$, $AC$ ile ya da $BC$ ile kesişir.

Eşlik. C1 için ışının köşesi $C$, yönü de $\mathbf{u}$ birim vektörü olsun. Işının noktaları $s \ge 0$ için $C + s\mathbf{u}$ biçimindedir ve $C$'ye uzaklıkları $s$'tir, bu yüzden $s = \lVert B - A \rVert$ tek noktayı verir. C2 ve C5 geçerlidir, çünkü eşlik sayıların eşitliği demektir. C3 için $B = A + t(C - A)$ ise $\lVert B - A \rVert = t \lVert C - A \rVert$ ve $\lVert C - B \rVert = (1 - t)\lVert C - A \rVert$ olur, yani uzunluklar bir doğru parçası boyunca toplanır. C4 için ışının yönünü $+\theta$ ve $-\theta$ açısıyla döndürün; $0 < \theta < 180$ için iki yeni ışından tek biri verilen taraftadır. C6 için iç çarpım şu kosinüs teoremini verir:
$$\lVert C - B \rVert^2 = \lVert B - A \rVert^2 + \lVert C - A \rVert^2 - 2 \lVert B - A \rVert \, \lVert C - A \rVert \cos \angle BAC.$$
Yani iki kenar ve aralarındaki açı üçüncü kenarı belirler. Sonra üç kenar, aynı teorem gereğince öbür iki açının kosinüslerini belirler.

Teoremdeki ölçü, bir derece ölçüsünün dört özelliğine sahiptir. $ax + by = c$ doğrusuna paralel olanlar, $c' \ne c$ olmak üzere $ax + by = c'$ doğrularıdır. Doğru üzerinde olmayan verilen bir noktadan bunlardan tek biri geçer, bu yüzden Playfair aksiyomu geçerlidir. Arşimet aksiyomu geçerlidir, çünkü gerçek sayılar aynı özelliğe sahiptir.
:::

İspatın ikinci bir yararı vardır: her aksiyomun gerçek sayılara nasıl bağlı olduğunu gösterir. C1'de $\lVert B - A \rVert$ uzunluğuna ışın üzerinde bir koordinat olarak ihtiyacımız vardır ve bunun için karekök gerekir.

::: example ex:hax-rational-not-hilbert (Rasyonel düzlem bir Hilbert düzlemi değildir)
@ex:hax-rational-plane örneğindeki rasyonel düzlemde, arasında olma $\mathbb{R}^2$'deki gibi tanımlanırsa geliş ve sıralama aksiyomları aynı ispatlarla geçerlidir. C1 geçersizdir: $(0, 0)$ noktasından çıkıp $(1, 1)$ noktasından geçen ışın üzerinde, $(0, 0)$'a uzaklığı $1$ olan nokta $(1/\sqrt{2}, 1/\sqrt{2})$'dir ve bu nokta rasyonel değildir.
:::

Hilbert'in geliş, sıralama ve eşlik aksiyomları da çemberlerin kesişmesini sağlamaz. Playfair aksiyomunu sağlayan ve bir çemberin içindeki bir noktadan geçen bir doğrunun çemberle kesişmediği, kesişmesi gereken iki çemberin de kesişmediği Hilbert düzlemleri vardır [@greenberg2010]. Hilbert'in beşinci aksiyom grubu bu boşlukları kapatır. Arşimet aksiyomu bunlardan biridir, öteki ise tamlık aksiyomudur. Tamlık aksiyomu, düzleme yeni noktalar ve doğrular ekleyip büyütülmüş sistemin diğer aksiyomları hâlâ sağlamasının mümkün olmadığını söyler. Beş grubun hepsiyle tek bir model vardır.

::: theorem thm:hax-categorical (Tek model) {lean="none: the statement uses the axiom of completeness, which this library has not defined yet"}
Playfair aksiyomunu, Arşimet aksiyomunu ve tamlık aksiyomunu sağlayan her Hilbert düzlemi, @thm:hax-cartesian-model teoremindeki Kartezyen düzlemle izomorftur.
:::

Bunu ispatlamıyoruz. İspat, doğru parçalarının bir çarpımını tanımlar ve bunu bir doğrunun doğru parçalarından bir cisim kurmak için kullanır [@hartshorne2000, Bölüm 4]. Arşimet aksiyomu bu cismi $\mathbb{R}$'nin bir alt cismi yapar, tamlık aksiyomu da onu $\mathbb{R}$'nin tamamı yapar.

## Taksi düzlemi

$\mathbb{R}^2$'nin noktalarını, doğrularını, arasında olma bağıntısını ve açıların eşliğini koruyun, doğru parçalarının eşliğini değiştirin: $d_T(A, B) = d_T(C, D)$ olduğunda $AB \cong CD$ olsun; burada $d_T$ şu [taksi uzaklığı]{.idx} fonksiyonudur:
$$d_T(P, Q) = \lvert p_1 - q_1 \rvert + \lvert p_2 - q_2 \rvert.$$
Bu, bir taksinin kare bloklardan oluşan bir şehirde kat ettiği uzaklıktır [@krause1975].

::: proposition prop:hax-taxicab-sas (KAK bağımsızdır) {lean="none: the statement uses the taxicab plane, which this library has not defined yet"}
Taksi düzlemi geliş ve sıralama aksiyomlarını ve C1'den C5'e kadar olan aksiyomları sağlar, ama KAK'ı sağlamaz.
:::

::: proof
Yalnızca doğru parçalarının eşliği değişti, bu yüzden yalnızca C1, C2 ve C3'ü kontrol etmek gerekir. $C + s\mathbf{u}$, $s \ge 0$ ışını üzerinde $d_T(C, C + s\mathbf{u}) = s (\lvert u_1 \rvert + \lvert u_2 \rvert)$ uzaklığı $0$'dan başlayarak $s$ ile orantılı büyür, bu yüzden C1 geçerlidir. C2 geçerlidir, çünkü eşlik yine sayıların eşitliğidir. C3 için bir doğru parçası üzerinde $d_T$ uzaklığı $t$ parametresiyle de orantılıdır, bu yüzden uzunluklar toplanır.

KAK için @fig:hax-taxicab içindeki üçgenleri alın. Birincisinde $A = (0, 0)$, $B = (-1, 1)$ ve $C = (1, 1)$ olsun. İkincisinde $A' = (0, 0)$, $B' = (0, 2)$ ve $C' = (2, 0)$ olsun. İkisinin de $A$ ve $A'$ köşelerinde dik açısı vardır ve $d_T(A, B) = d_T(A, C) = d_T(A', B') = d_T(A', C') = 2$'dir. Ama $d_T(B, C) = 2$ ve $d_T(B', C') = 4$'tür.
:::

::: figure fig:hax-taxicab {fig=g2-hax-taxicab width=1}
Taksi uzaklığı için KAK geçersizdir. (a) $A$ köşesindeki dik üçgenin dik kenarlarının taksi uzunluğu 2'dir, üçüncü kenarın da öyledir. (b) $A'$ köşesindeki dik üçgenin dik kenarlarının da uzunluğu 2'dir ama üçüncü kenarın uzunluğu 4'tür.
:::

Böylece KAK, bir Hilbert düzleminin diğer aksiyomlarından bağımsızdır: taksi düzleminde geçersizdir, $\mathbb{R}^2$'de geçerlidir. Hilbert bunu bu yüzden bir aksiyom yapmıştır.

::: check chk:hax-cartesian
1. $d_T((1, 2), (-2, 4))$ değerini ve aynı iki noktanın Öklid uzaklığını hesaplayın.
2. $2x - y = 1$ doğrusu, $(0, 0)$ ile $(2, 1)$ noktalarını birleştiren doğru parçasıyla kesişir mi? Pasch aksiyomunun ispatındaki işaret testini kullanın.
3. Taksi düzleminde, $(0, 0)$ noktasından çıkıp $(1, 2)$ noktasından geçen ışın üzerinde, $(0, 0)$'a taksi uzaklığı $6$ olan noktayı bulun.
:::
