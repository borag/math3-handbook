---
title: Nötr geometri
source: content/G2-classical-geometry/01-hilbert-axioms/05-hax-neutral.md
source_hash: "3be26b26"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Her Hilbert düzleminde geçerli olan teoremlerin incelenmesine **nötr geometri** (neutral geometry) denir. Nötr geometri paralellerle ilgili hiçbir aksiyom kullanmaz, bu yüzden teoremleri Öklid düzleminde de, Bölüm 10 ve Bölüm 11'deki hiperbolik düzlemde de geçerlidir. @sec:hax-incidence kısmından @sec:hax-congruence kısmına kadar her şey nötr geometridir. Bu kısımda nötr geometrinin, Öklid'in $180^\circ$ açı toplamına doğru ne kadar ilerleyebildiğini soruyoruz.

## Ölçüler

Bir üçgenin açılarını toplamak için sayılara ihtiyacımız var. Bir Hilbert düzleminde doğru parçalarını sayılarla ölçmemizi sağlayan özellik şudur.

::: definition def:hax-archimedes (Arşimet aksiyomu)
Şu önermeye **Arşimet aksiyomu** (axiom of Archimedes) denir: herhangi iki $AB$ ve $CD$ doğru parçası için şu özelliği olan bir $n$ doğal sayısı vardır. $A$'dan çıkıp $B$'den geçen ışın üzerine $CD$'ye eş $n$ doğru parçasını art arda koyun; o zaman son uç nokta $B$'nin ötesinde kalır.
:::

::: lean def:hax-archimedes
:::

Açılar için derece cinsinden bir ölçü sabitleriz. Bir Hilbert düzleminde bir derece ölçüsü, her açıya $(0, 180)$ aralığından bir gerçek sayıyı şu koşullar sağlanacak biçimde verir:

- eş açıların ölçüsü aynıdır;
- $D$ noktası $\angle BAC$ açısının iç bölgesindeyse $\angle BAC$ açısının ölçüsü, $\angle BAD$ ve $\angle DAC$ açılarının ölçülerinin toplamıdır;
- bütünler açıların ölçüleri toplamı $180$'dir, bu yüzden bir dik açının ölçüsü $90$'dır;
- $(0, 180)$ aralığındaki her $x$ sayısı, her ışın ve ışının doğrusunun her tarafı için, o ışında ve o tarafta ölçüsü $x$ olan bir açı vardır.

Bir açının ölçüsünü, açıyla aynı adla yazarız. $\mathbb{R}^2$ düzleminin bir derece ölçüsü vardır (@sec:hax-cartesian). @exr:hax-non-archimedean alıştırmasında Arşimet aksiyomunun geçersiz olduğu ve derece ölçüsü bulunmayan bir Hilbert düzlemi verilir. Bu kısmın geri kalanında derece ölçüsü olan bir Hilbert düzleminde çalışırız. Bir üçgenin açı toplamı, üç açısının ölçüleri toplamıdır. @prop:hax-two-angles gereğince, bir üçgenin herhangi iki açısının toplamı $180$'den küçüktür.

## Saccheri-Legendre teoremi

::: lemma lem:hax-legendre-halving (Bir üçgenin açısını yarılamak) {lean="none: the proof is long and is left to a later pass"}
Her $ABC$ üçgeni için, aynı açı toplamına sahip ve bir açısı $A$ açısının en çok yarısı kadar olan bir üçgen vardır.
:::

::: proof
$M$, $BC$'nin orta noktası olsun. $E$ de $M$'nin $A$ ile $E$ arasında olduğu ve $ME \cong AM$ olan nokta olsun. $\angle AMB$ ve $\angle EMC$ açıları ters açılardır, bu yüzden KAK gereğince $AMB \cong EMC$ olur. Böylece $\angle BAM \cong \angle CEM$ ve $\angle ABM \cong \angle ECM$ olur.

Şimdi $AEC$ üçgeninin açılarını $ABC$ üçgeninin açılarıyla karşılaştıralım. Bu üçgenin $A$ köşesindeki açısı $\angle CAM$'dir, $E$ köşesindeki açısı da $\angle BAM$'ye eştir; bu ikisinin toplamı $ABC$ üçgeninin $A$ açısıdır. $C$ köşesindeki açısı $\angle ACM + \angle MCE$'dir, çünkü $M$ noktası $\angle ACE$ açısının iç bölgesindedir. Bu açı $C + B$'dir. Demek ki $AEC$ üçgeninin açı toplamı $ABC$ ile aynıdır. $A$ açısının $\angle CAM$ ve $\angle BAM$ parçalarından biri, en çok onun yarısı kadardır.
:::

::: theorem thm:hax-saccheri-legendre (Saccheri-Legendre teoremi) {lean="none: the statement uses a degree measure, which this library has not defined yet"}
Derece ölçüsü olan bir Hilbert düzleminde her üçgenin açı toplamı en çok $180$'dir.
:::

::: proof
Bir üçgenin açı toplamının $\varepsilon > 0$ için $180 + \varepsilon$ olduğunu ve $A$ köşesindeki açısının $\alpha$ olduğunu varsayalım. @lem:hax-legendre-halving lemmasını $n$ kez uygulayın. Sonuç, açı toplamı $180 + \varepsilon$ olan ve bir açısı en çok $\alpha / 2^n$ olan bir üçgendir. $n$'yi $\alpha / 2^n < \varepsilon$ olacak kadar büyük seçin. O zaman bu üçgenin öbür iki açısının toplamı $180$'den büyük olur; bu, @prop:hax-two-angles önermesiyle çelişir.
:::

Teorem, açı toplamı $180$'den küçük olan üçgenler hakkında hiçbir şey söylemez. Bölüm 11'deki diskte her üçgenin açı toplamı böyledir. Bölüm 7'deki küre ise bir Hilbert düzlemi değildir ve onun üzerinde her üçgenin açı toplamı $180$'den büyüktür.

## Saccheri dörtgenleri

::: definition def:hax-saccheri (Saccheri dörtgeni)
$\angle DAB$ ve $\angle ABC$ dik açı, $AD \cong BC$ ve $C$ ile $D$ noktaları $AB$ doğrusunun aynı tarafında olacak biçimde dört noktanın oluşturduğu bir $ABCD$ dörtgenine **Saccheri dörtgeni** (Saccheri quadrilateral) denir. $AB$ doğru parçası bu dörtgenin tabanı, $CD$ üst kenarı, $C$ ve $D$ köşelerindeki açılar da üst açılarıdır.
:::

::: lean def:hax-saccheri
:::

Girolamo Saccheri bu şekilleri 1733'te inceledi [@saccheri1733]. Üst açılar eştir (@exr:hax-summit-angles). Saccheri üç hipotez adlandırdı: üst açılar diktir, geniştir ya da dardır. @fig:hax-saccheri içindeki resim üç durumu gösterir. Nötr geometride geniş açı durumu olanaksızdır (@exr:hax-summit-obtuse), öbür ikisi Öklid düzlemine ve hiperbolik düzleme götürür.

::: figure fig:hax-saccheri {fig=g2-hax-saccheri width=1}
Saccheri dörtgenleri. (a) Düzlemde bir dikdörtgen: üst açılar diktir. (b) Bölüm 11'deki diskte kenarlar çember yaylarıdır ve üst açılar dardır. (c) Bir küre üzerinde, tabanı ekvatorda ve kenarları meridyenlerde olan dörtgende üst açılar geniştir.
:::

## Paralellik aksiyomunun denkleri

İki üçgenin üç açı çifti de eşse bu üçgenler benzerdir. Dikdörtgen, dört dik açısı olan bir dörtgendir. Sonraki teorem, nötr geometriden ispatlamadığımız bir olguyu kullanır: bir üçgenin açı toplamı $180$ ise her üçgenin açı toplamı $180$'dir [@hartshorne2000, Bölüm 7].

::: theorem thm:hax-parallel-equivalents (Playfair aksiyomunun denkleri) {lean="none: the statement uses a degree measure, which this library has not defined yet"}
Derece ölçüsü olan bir Hilbert düzleminde şu önermeler denktir.

1. Playfair aksiyomu geçerlidir.
2. Her üçgenin açı toplamı $180$'dir.
3. Bir dikdörtgen vardır.
4. Benzer ve eş olmayan iki üçgen vardır.
:::

::: proof
(1) önermesi (2) önermesini gerektirir. $ABC$ bir üçgen olsun. @prop:hax-alternate-angles gereğince, $C$'den geçen ve $AC$ ile, $B$'den uzak tarafta, $\angle CAB$'ye eş bir açı yapan $m$ doğrusu, $AB$ doğrusuna paraleldir. $C$'den geçen ve $BC$ ile, $A$'dan uzak tarafta, $\angle CBA$'ye eş bir açı yapan doğru da paraleldir. Playfair aksiyomu gereğince bu doğrular aynı $m$ doğrusudur. $C$ köşesinde $m$, $CA$ doğru parçası, $CB$ doğru parçası ve yine $m$ arasındaki üç açı bir doğru açıyı doldurur. Bu açılar üçgenin $A$, $C$ ve $B$ açılarına eştir, bu yüzden açı toplamı $180$'dir.

(2) önermesi (1) önermesini gerektirir. $\ell$ bir doğru, $P$ bu doğru üzerinde olmayan bir nokta ve $Q$, $P$'den $\ell$'ye indirilen dikmenin ayağı olsun. $P$'den geçen ve $PQ$'ya dik olan $m$ doğrusu, @prop:hax-alternate-angles gereğince $\ell$'ye paraleldir. $n$, $P$'den geçen başka bir doğru olsun. $n$ doğrusu $PQ$ doğrusuysa $\ell$ ile kesişir. Değilse $n$, $PQ$ doğrusunun bir tarafında, $P$'den çıkıp $Q$'dan geçen ışınla $\theta < 90$ olan bir açı yapar. $R_1$, $\ell$ üzerinde o tarafta bulunan ve $Q R_1 \cong Q P$ olan nokta olsun. $k \ge 1$ için $R_{k+1}$, $\ell$ üzerinde $R_k$'nın $Q$ ile $R_{k+1}$ arasında olduğu ve $R_k R_{k+1} \cong R_k P$ olan nokta olsun. $\angle Q P R_k = 90 - 90/2^k$ olduğunu gösterelim. $k = 1$ için $P Q R_1$ üçgeni $Q$'da dik açılı bir ikizkenar üçgendir, bu yüzden (2) gereğince diğer açıları $45$'tir. İddia $k$ için doğruysa, (2) gereğince $P Q R_k$ üçgeninin $R_k$'daki açısı $90/2^k$'dır. Bu durumda ikizkenar $P R_k R_{k+1}$ üçgeninin $R_k$'daki açısı $180 - 90/2^k$'dır ve diğer iki açısı, (2) ile @thm:hax-isosceles gereğince her biri $90/2^{k+1}$'dir. Böylece $\angle Q P R_{k+1} = 90 - 90/2^k + 90/2^{k+1} = 90 - 90/2^{k+1}$ olur. $90 - 90/2^k > \theta$ olacak şekilde $k$ seçin. O zaman $n$'nin ışını $\angle Q P R_k$ açısının iç bölgesinde kalır ve @thm:hax-crossbar gereğince $Q R_k$ doğru parçasıyla kesişir. Demek ki $P$'den geçen ve $m$'den farklı her doğru $\ell$ ile kesişir.

(2) ve (3) önermeleri @exr:hax-rectangle gereğince denktir.

(1) önermesi (4) önermesini gerektirir. $ABC$ bir üçgen, $M$ de $AB$'nin orta noktası olsun. $k$, $M$'den geçen ve $BC$'ye paralel olan doğru olsun. $ABC$ üçgeni için Pasch aksiyomu gereğince $k$ doğrusu $AC$ ile bir $N$ noktasında kesişir. İlk adımdaki gibi, Playfair aksiyomu $AMN$ üçgeninin $M$ ve $N$ köşelerindeki açılarını $ABC$ üçgeninin $B$ ve $C$ köşelerindeki açılarına eş yapar. Demek ki iki üçgen benzerdir. $AM$, $AB$'nin bir parçası olduğundan ve C1 $AM \cong AB$ olmasını yasakladığından, bu üçgenler eş değildir.

(4) önermesi (2) önermesini gerektirir. $ABC$ ve $DEF$ benzer ve eş olmayan üçgenler olsun. $AB \cong DE$ olsaydı AKA bunları eş yapardı, bu yüzden karşılıklı kenarların hiçbir çifti eş değildir. $A$'dan çıkıp $B$'den geçen ışın üzerinde $AB' \cong DE$ olan $B'$ noktasını, $A$'dan çıkıp $C$'den geçen ışın üzerinde $AC' \cong DF$ olan $C'$ noktasını alın. KAK gereğince $AB'C' \cong DEF$ olur, bu yüzden $AB'C'$ üçgeni $ABC$ üçgeninin açılarına sahiptir. $B'$ noktasının $A$ ile $B$ arasında olduğunu varsayın; öbür durum, üçgenlerin yerleri değiştirilerek aynı biçimde ele alınır. $C$ noktası $A$ ile $C'$ arasında olsaydı, $B'C'$ ve $BC$ doğru parçaları bir $X$ noktasında kesişirdi ve $B B' X$ üçgeninin $B'$ açısı $180 - B$, $B$ açısı $B$ olurdu; bu, @prop:hax-two-angles önermesiyle çelişir. Demek ki $C'$ noktası $A$ ile $C$ arasındadır. $B'BCC'$ dörtgeninin açıları $180 - B$, $B$, $C$ ve $180 - C$'dir ve toplamları $360$'tır. Bir köşegen onu iki üçgene böler. @thm:hax-saccheri-legendre gereğince her birinin açı toplamı en çok $180$'dir. Bu yüzden ikisinin de açı toplamı $180$'dir ve her üçgenin açı toplamı $180$'dir.
:::

Böylece, derece ölçüsü olan nötr geometride paralellik aksiyomu, tek bir üçgen hakkında bir önermedir. Saccheri de Legendre [@legendre1794] de onu öbür aksiyomlardan ispatlamayı umdu ve ikisi de bu yolda nötr geometrinin doğru teoremlerini ispatladı.

::: check chk:hax-neutral
1. Bir üçgenin $A$ ve $B$ açıları $40$ ve $75$'tir. Derece ölçüsü olan bir Hilbert düzleminde $C$ açısı hakkında ne söyleyebilirsiniz?
2. @lem:hax-legendre-halving lemmasında, açıları $60$, $60$, $60$ olan bir üçgenle başlayın. $\mathbb{R}^2$ düzleminde $AEC$ üçgeninin açıları nedir?
3. @thm:hax-saccheri-legendre ispatı için açı ölçüsünün gerçek değerler alması neden gerekir?
:::
