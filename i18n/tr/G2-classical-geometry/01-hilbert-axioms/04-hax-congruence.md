---
title: Eşlik
source: content/G2-classical-geometry/01-hilbert-axioms/04-hax-congruence.md
source_hash: "1305f6a3"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Aksiyomların üçüncü grubunda iki tanımsız bağıntı daha vardır: doğru parçalarının eşliği ve açıların eşliği. İkisi de $\cong$ ile yazılır. Doğru parçaları için $AB \cong CD$, açılar için $\angle ABC \cong \angle DEF$ yazarız.

::: definition def:hax-congruence (Eşlik aksiyomları)
Eşlik aksiyomları şu altı önermedir.

- C1: her $AB$ doğru parçası ve köşesi $C$ olan her $r$ ışını için, $r$ üzerinde $AB \cong CD$ olan, $C$'den farklı tek bir $D$ noktası vardır.
- C2: doğru parçalarının eşliği bir denklik bağıntısıdır.
- C3: $B$, $A$ ile $C$ arasındaysa, $E$, $D$ ile $F$ arasındaysa, $AB \cong DE$ ve $BC \cong EF$ ise $AC \cong DF$ olur.
- C4: $\angle BAC$ bir açı, $r$ köşesi $D$ olan bir ışın ve $H$, $r$'nin doğrusunun bir tarafı olsun. O zaman köşesi $D$ olan, $H$ tarafında bulunan ve $r$ ile oluşturduğu açı $\angle BAC$'ye eş olan tek bir $s$ ışını vardır.
- C5: açıların eşliği bir denklik bağıntısıdır.
- C6 ([KAK]{.idx}): $AB \cong DE$, $AC \cong DF$ ve $\angle BAC \cong \angle EDF$ ise $BC \cong EF$, $\angle ABC \cong \angle DEF$ ve $\angle ACB \cong \angle DFE$ olur.
:::

::: lean def:hax-congruence
:::

C1 ve C4, bir ışın üzerine bir doğru parçasını, bir ışının yanına da bir açıyı taşıyabileceğimizi ve sonucun tek olduğunu söyler. C3 doğru parçalarını toplar. $ABC$ ve $DEF$ üçgenlerinin üç kenar çifti ve üç açı çifti bu sırayla eşse, iki üçgen eştir ve $ABC \cong DEF$ yazılır. Böylece C6, @fig:hax-sas içindeki resimdeki gibi, iki kenarın ve aralarındaki açının bir üçgeni eşlik açısından belirlediğini söyler.

::: figure fig:hax-sas {fig=g2-hax-sas width=1}
KAK aksiyomu. İşaretler $AB \cong DE$, $AC \cong DF$ ve $\angle BAC \cong \angle EDF$ olduğunu gösterir. Aksiyom bu durumda $BC \cong EF$ sonucunu ve diğer iki açı çiftinin eşliğini verir.
:::

Öklid KAK'ı, bir üçgeni diğerinin üzerine taşıyarak ispatlar. Hilbert onu aksiyom olarak alır; @sec:hax-cartesian kısmında bunun gerekli olduğu gösterilir: KAK'ın geçersiz olduğu bir düzlemde öbür aksiyomlar geçerlidir.

::: definition def:hax-hilbert-plane (Hilbert düzlemi)
Bir arasında olma bağıntısı ve iki eşlik bağıntısıyla donatılmış, I1'den I3'e, B1'den B4'e ve C1'den C6'ya kadar olan aksiyomları sağlayan bir geliş geometrisine **Hilbert düzlemi** (Hilbert plane) denir.
:::

::: lean def:hax-hilbert-plane
:::

Bir Hilbert düzleminde okul geometrisinin birçok bilgisinin ispata ihtiyacı vardır ve bu ispatların bazıları uzundur. Aşağıdaki bilgileri kullanırız; ispatları için [@hartshorne2000, Bölüm 2] kaynağına bakın. Açılar, doğru parçalarında olduğu gibi toplanabilir ve karşılaştırılabilir. $\angle BAC$'nin iç bölgesindeki bir $D$ noktası için $\angle \alpha \cong \angle BAD$ ise $\angle \alpha$ açısı $\angle BAC$'den küçüktür. İki açıdan ya tek biri öbüründen küçüktür ya da açılar eştir. $B$, $A$ ile $C$ arasındayken $\angle ABD$ ve $\angle DBC$ gibi bir doğru oluşturan iki açı bütünler açılardır. Eş açıların bütünleri eştir ve ters açılar eştir. Dik açı, kendi bütünlerine eş olan açıdır. Her doğru parçasının bir orta noktası vardır ve her noktadan verilen bir doğruya dik bir doğru vardır [@hartshorne2000, Kısım 10].

## Eşlik kuralları

::: theorem thm:hax-isosceles (İkizkenar üçgenler)
$AB \cong AC$ olan bir $ABC$ üçgeninde $B$ ve $C$ köşelerindeki açılar eştir.
:::

::: proof
KAK'ı $ABC$ üçgenine ve aynı üçgenin $ACB$ olarak okunmuş hâline uygulayın. $AB \cong AC$ ve $AC \cong AB$ olur ve $\angle BAC$, $\angle CAB$ ile aynı açıdır. Böylece KAK, $\angle ABC \cong \angle ACB$ sonucunu verir.
:::

::: lean thm:hax-isosceles
:::

Öklid'in bu teorem için verdiği ispat, yani I.5 önermesi, ek doğrular ve daha çok üçgen gerektirir. Yukarıdaki ispat üçgeni kendisiyle karşılaştırır.

::: theorem thm:hax-asa (AKA) {lean="none: the proof is long and is left to a later pass"}
$\angle BAC \cong \angle EDF$, $AB \cong DE$ ve $\angle ABC \cong \angle DEF$ ise $ABC$ ve $DEF$ üçgenleri eştir.
:::

::: proof
C1 gereğince $D$'den çıkıp $F$'den geçen ışın üzerinde $DF' \cong AC$ olan bir $F'$ noktası vardır. $\angle EDF'$ açısı $\angle EDF$ açısı olduğundan $ABC$ ve $DEF'$ üçgenleri KAK'ı sağlar. Böylece $\angle DEF' \cong \angle ABC \cong \angle DEF$ olur. $F$ ve $F'$ noktaları $D$'den çıkan tek bir ışın üzerinde olduğu için $DE$ doğrusunun aynı tarafındadır. C4'teki teklik gereğince $E$'den çıkıp $F$'den geçen ışın ile $E$'den çıkıp $F'$'den geçen ışın aynıdır. Böylece $F'$ hem $EF$ doğrusu hem de $DF$ doğrusu üzerindedir. Bu doğrular yalnızca $F$'de kesişir, yani $F' = F$ ve $DF \cong AC$ olur. Şimdi geri kalanı KAK verir.
:::

::: theorem thm:hax-sss (KKK) {lean="none: the proof is long and is left to a later pass"}
$AB \cong DE$, $BC \cong EF$ ve $CA \cong FD$ ise $ABC$ ve $DEF$ üçgenleri eştir.
:::

::: proof
$AB$ doğrusunun $C$'yi içermeyen tarafında C4 ve C1, $\angle BAG \cong \angle EDF$ ve $AG \cong DF$ olan bir $G$ noktası verir. KAK gereğince $ABG \cong DEF$ olur, yani $BG \cong EF \cong BC$ ve $AG \cong DF \cong AC$ olur. $CG$ doğru parçası $AB$ doğrusuyla bir $H$ noktasında kesişir. $H$'nin $A$ ile $B$ arasında olduğu durumu ele alırız; öbür durumlar, toplam yerine açıların farkıyla aynı adımları gerektirir [@hartshorne2000, Kısım 10].

$ACG$ ve $BCG$ üçgenleri ikizkenardır, bu yüzden @thm:hax-isosceles teoremi $\angle ACG \cong \angle AGC$ ve $\angle BCG \cong \angle BGC$ sonucunu verir. $H$ noktası $\angle ACB$ ve $\angle AGB$ açılarının iç bölgesindedir, bu yüzden bu açılar eş çiftlerin toplamıdır ve $\angle ACB \cong \angle AGB$ olur. $ACB$ ve $AGB$ üçgenleri için KAK'tan $\angle CAB \cong \angle GAB \cong \angle EDF$ elde ederiz. Şimdi $ABC$ ve $DEF$ için KAK ispatı bitirir.
:::

## Dış açı teoremi

$ABC$ bir üçgen ve $D$, $C$'nin $B$ ile $D$ arasında olduğu bir nokta olsun. $\angle ACD$ açısı üçgenin bir dış açısıdır ve $A$ ile $B$ köşelerindeki açılar onun komşu olmayan iç açılarıdır.

::: theorem thm:hax-exterior-angle (Dış açı teoremi) {lean="none: the proof is long and is left to a later pass"}
Bir üçgenin bir dış açısı, komşu olmayan iç açılarının her birinden büyüktür.
:::

::: proof
$E$, $AC$'nin orta noktası olsun. B2 ve C1 gereğince $E$'nin $B$ ile $F$ arasında olduğu ve $EF \cong BE$ olan bir $F$ noktası vardır. $\angle AEB$ ve $\angle CEF$ açıları ters açılardır, bu yüzden KAK, $AEB \cong CEF$ sonucunu verir ve $\angle BAC \cong \angle ECF$ olur.

$F$ noktası $\angle ACD$ açısının iç bölgesindedir. $F$, $AC$ doğrusunun $D$'yi içeren tarafındadır, çünkü $B$ ikisine göre de öbür taraftadır. Gerçekten, $BF$ doğru parçası $AC$ doğrusuyla $E$'de, $BD$ doğru parçası da $C$'de kesişir. $FE$ ve $EA$ doğru parçaları $CD$ doğrusuyla kesişmediği için $F$, $CD$ doğrusunun $A$'yı içeren tarafındadır. Böylece $\angle BAC$'ye eş olan $\angle ACF$, $\angle ACD$'den küçüktür. $B$ köşesindeki açı için $BC$'nin orta noktasını ve $\angle ACD$'nin ters açısını alın; aynı adımlar uygulanır.
:::

[Dış açı teoremi]{.idx} Öklid'in I.16 önermesidir ve Öklid'in ispatı yukarıdaki ispattır. Bu ispat beşinci postulatı kullanmaz. Teoremin sık kullandığımız iki sonucu vardır.

::: proposition prop:hax-alternate-angles (İç ters açılar) {lean="none: the proof needs the exterior angle theorem, which this library has not stated yet"}
Bir $t$ doğrusu $\ell$ ve $m$ doğrularıyla farklı $P$ ve $Q$ noktalarında kesişsin. $t$'nin $\ell$ ve $m$ ile yaptığı iç ters açılar eşse $\ell \parallel m$ olur. Böylece bir doğru üzerinde olmayan her noktadan bu doğruya paralel bir doğru geçer.
:::

::: proof
$\ell$ ve $m$ bir $R$ noktasında kesişseydi, $PQR$ bir üçgen olurdu ve iki iç ters açıdan biri dış açı, diğeri komşu olmayan iç açı olurdu. Bu iki açı eştir ve bu, @thm:hax-exterior-angle teoremiyle çelişir. İkinci iddia için $P$, $\ell$ üzerinde olmayan bir nokta ve $Q$, $\ell$'nin bir noktası olsun. C4 gereğince $P$ noktasında, $PQ$ doğrusunun öbür tarafına, $\ell$'nin $PQ$ ile yaptığı açıyı kopyalayabiliriz ve yeni doğru $\ell$'ye paraleldir.
:::

::: proposition prop:hax-two-angles (Bir üçgenin iki açısı) {lean="none: the proof needs the exterior angle theorem, which this library has not stated yet"}
Bir üçgenin her açısı, diğer her açının bütünlerinden küçüktür. Özel olarak bir üçgenin en çok bir dik açısı vardır.
:::

::: proof
$C$ köşesindeki açının bütünleri $C$ köşesindeki dış açıdır. @thm:hax-exterior-angle teoremini uygulayın. Dik açı kendi bütünleridir, bu yüzden ikinci bir dik açı bir dik açıdan küçük olurdu.
:::

::: check chk:hax-congruence
1. Bir ışın üzerinde $CD \cong AB$ olan $D$ noktasını hangi aksiyom verir? Bu tür noktaların sayısı hakkında ne söyler?
2. $AB \cong AC$ olan bir $ABC$ üçgeninde $M$, $BC$'nin orta noktası olsun. $ABM \cong ACM$ olduğunu ispatlayın.
3. @thm:hax-exterior-angle teoremini kullanarak, $C$ köşesinde dik açısı olan bir $ABC$ üçgeninde $A$ köşesindeki açının bir dik açıdan küçük olduğunu gösterin.
:::
