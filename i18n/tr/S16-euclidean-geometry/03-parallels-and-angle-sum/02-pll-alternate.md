---
title: Eşit iç ters açılar paralel doğrular verir
source: content/S16-euclidean-geometry/03-parallels-and-angle-sum/02-pll-alternate.md
source_hash: "9d611e32"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Düzlemdeki iki doğrunun ortak noktası yoksa bu doğrular paraleldir. S7'deki [[parallel]] kavramının anlamı budur ve bizim tanımımız da budur. @thm:prf-lines-meet-once gereği iki farklı doğru ya tek bir noktada kesişir ya da hiç kesişmez. Bu yüzden paralel olmayan iki farklı doğru tek bir noktada kesişir.

İki doğrunun hiç kesişmediğini nasıl bilebiliriz? Onları sonuna kadar izleyemeyiz. Tek bir yerde kontrol edebileceğimiz bir ölçüte ihtiyacımız var ve bu ölçüt üçüncü bir doğru kullanır.

::: definition def:pll-transversal-angles (Bir kesenin oluşturduğu açılar)
$\ell$ ve $m$ iki doğru olsun. Üçüncü bir $t$ doğrusu $\ell$ doğrusunu $P$ noktasında, $m$ doğrusunu $Q$ noktasında kessin ve $P \ne Q$ olsun. $t$ doğrusu, $\ell$ ve $m$ doğrularının bir kesenidir. $P$ noktasında dört, $Q$ noktasında dört açı oluşturur.

- Biri $P$ noktasında, biri $Q$ noktasında olan iki açının ikisi de $\ell$ ile $m$ arasında ve $t$ doğrusunun farklı taraflarındaysa, bunlar iç ters açılardır.
- Biri $P$ noktasında, biri $Q$ noktasında olan iki açı $t$ doğrusunun aynı tarafındaysa ve $P$ noktasındaki açı $\ell$ doğrusuna göre hangi taraftaysa $Q$ noktasındaki açı da $m$ doğrusuna göre o taraftaysa, bunlar yöndeş açılardır.
- Biri $P$ noktasında, biri $Q$ noktasında olan iki açının ikisi de $\ell$ ile $m$ arasında ve $t$ doğrusunun aynı tarafındaysa, bunlar karşı durumlu açılardır.
:::

Bunlar S12, Bölüm 1'deki adlardır; orada Z ve F harflerinin biçimi göze yardım eder. @fig:pll-angle-names bir iç ters açı çiftini ve bir yöndeş açı çiftini gösteriyor. Tanım, $\ell$ ve $m$ doğrularının paralel olmasını gerektirmez: şekilde paralel değildirler.

::: figure fig:pll-angle-names {fig=s16-pll-angle-names width=0.91}
Burada paralel olmayan $\ell$ ve $m$ doğrularının bir $t$ keseni. (a) $\ell$ ile $m$ arasında ve $t$ doğrusunun farklı taraflarında bir iç ters açı çifti. (b) $P$ ve $Q$ noktalarında aynı konumda bir yöndeş açı çifti.
:::

Sekiz açı, ters açı çiftleri ve komşu bütünler açı çiftleri oluşturur. Bu yüzden bir iç ters açı çiftinin eşit olması, öbür çiftleri de belirler.

::: lemma lem:pll-angle-pairs (Bir eşit çift diğerlerini verir)
$t$, $\ell$ ve $m$ doğrularının bir keseni olsun. Aşağıdaki ifadeler denktir: her biri diğerlerini gerektirir.

(a) Bir iç ters açı çifti eşittir.

(b) Diğer iç ters açı çifti eşittir.

(c) Her yöndeş açı çifti eşittir.

(d) Her karşı durumlu açı çiftinin toplamı $180^\circ$ eder.
:::

::: proof
\(a) içindeki iki iç ters açıya, $P$ noktasındakine $\alpha$, $Q$ noktasındakine $\alpha'$ diyelim. $P$ noktasındaki öbür iç ters açı $\alpha$ ile komşu bütünler açılardır, bu yüzden @def:prf-axiom-protractor gereği $180^\circ - \alpha$ olur. $Q$ noktasındaki diğeri de $180^\circ - \alpha'$ olur. Bu ikisi ancak ve ancak $\alpha = \alpha'$ ise eşittir. Demek ki (a) ve (b) denktir. $Q$ noktasında $\alpha$ açısına yöndeş olan açı, $\alpha'$ açısının ters açısıdır, bu yüzden @thm:prf-vertical-angles gereği $\alpha'$ açısına eşittir. Böylece bu yöndeş açı çifti ancak ve ancak $\alpha = \alpha'$ ise eşittir. Diğer yöndeş açı çiftleri de komşu bütünler açı çiftleriyle ve ters açılarla aynı biçimde ele alınır. Son olarak $P$ noktasında $\alpha'$ ile aynı tarafta olan karşı durumlu açı $180^\circ - \alpha$ olur ve $Q$ noktasındaki eşi $\alpha'$ olur. Toplamları ancak ve ancak $\alpha = \alpha'$ ise $180^\circ$ eder.
:::

Şimdi ölçüte gelelim. Ölçüt dış açı eşitsizliğini kullanır, bu yüzden yalnızca ilk beş aksiyoma ihtiyaç duyar.

::: theorem thm:pll-alternate-parallel (Eşit iç ters açılar paralel doğrular verir)
İki doğrunun bir keseni eşit bir iç ters açı çifti oluşturuyorsa bu iki doğru paraleldir.
:::

::: proof
Olmayana ergi yoluyla ispatlarız. $t$, $\ell$ doğrusunu $P$ noktasında, $m$ doğrusunu $Q$ noktasında kessin ve iç ters açılar eşit olsun. $\ell$ ve $m$ doğrularının paralel olmadığını varsayalım. O zaman bu doğrular, $t$ doğrusunun bir tarafında bulunan bir $R$ noktasında kesişir. @fig:pll-alternate-proof $PQR$ üçgenini gösteriyor. $S$, $m$ doğrusunun $t$'nin öbür tarafındaki bir noktası olsun; böylece $Q$ noktası $R$ ile $S$ arasında kalır.

$\angle SQP$ açısı, $PQR$ üçgeninin $Q$ noktasındaki bir dış açısıdır ve $\angle QPR$ onun komşu olmayan iç açılarından biridir. Bu iki açı, $t$ kesenine göre bir iç ters açı çiftidir. Bu yüzden ya varsayım gereği eşittirler ya da öbür çift eşittir ve o zaman @lem:pll-angle-pairs gereği bunlar da eşittir. Oysa @thm:pll-exterior-inequality gereği $\angle SQP > \angle QPR$ olur. Bu bir çelişkidir. Demek ki $\ell$ ve $m$ paraleldir.
:::

::: figure fig:pll-alternate-proof {fig=s16-pll-alternate-proof width=0.57}
$\ell$ ve $m$ doğruları $R$ noktasında kesişseydi, $Q$ noktasındaki iç ters açı $PQR$ üçgeninin bir dış açısı, $P$ noktasındaki iç ters açı ise komşu olmayan bir iç açısı olurdu. Bunlar eşit olamaz.
:::

@lem:pll-angle-pairs sayesinde ölçüt üç biçim alır.

::: corollary cor:pll-corresponding-parallel (Paralellik için üç ölçüt)
Bir kesen eşit bir yöndeş açı çifti ya da eşit bir iç ters açı çifti ya da toplamı $180^\circ$ olan bir karşı durumlu açı çifti oluşturuyorsa iki doğru paraleldir. Özellikle, bir doğruya dik olan iki farklı doğru paraleldir.
:::

Son cümle için, ikisinin de dik olduğu doğruyu kesen olarak alın: yöndeş açıların ikisi de $90^\circ$ olur.

## Bir noktadan inen dikme

@ex:pll-no-two-perpendiculars, bir $\ell$ doğrusunun üzerinde olmayan bir $P$ noktasından $\ell$ doğrusuna en fazla bir dikme olduğunu gösterdi. Şimdi bir dikmenin var olduğunu gösteriyoruz.

::: theorem thm:pll-perpendicular-exists (Bir noktadan bir doğruya dikme)
$\ell$ bir doğru, $P$ de $\ell$ üzerinde olmayan bir nokta olsun. $P$ noktasından geçen ve $\ell$ doğrusuna dik olan tek bir doğru vardır.
:::

::: proof
Teklik @ex:pll-no-two-perpendiculars örneğinden gelir. Varlık için $\ell$ doğrusunun iki noktasını, $A$ ve $B$ noktalarını alın (@def:prf-axiom-incidence). @fig:pll-perpendicular çizimi gösteriyor. @def:prf-axiom-protractor gereği $A$ noktasından, $\ell$ doğrusunun $P$ noktasına göre öbür tarafında, $AB$ ışınıyla $\angle PAB$ açısını yapan bir ışın vardır. @def:prf-axiom-ruler gereği bu ışın üzerinde $AQ = AP$ olan bir $Q$ noktası vardır.

$P$ ve $Q$ noktaları $\ell$ doğrusunun farklı taraflarındadır, bu yüzden @def:prf-axiom-plane gereği $PQ$ doğru parçası $\ell$ doğrusunu bir $F$ noktasında keser. $F = A$ ise $\angle PAB$ ve $\angle QAB$ eşittir ve komşu bütünler açılardır, bu yüzden her biri $90^\circ$ olur ve $PA$ doğrusu $\ell$ doğrusuna diktir. $F \ne A$ ise $PAF$ ve $QAF$ üçgenlerinde $AP = AQ$, ortak kenar $AF$ ve $\angle PAF = \angle QAF$ vardır. ($F$, $AB$ ışını üzerindeyse bunlar çizimdeki iki eşit açıdır. $F$ zıt ışın üzerindeyse bunlar o açıların bütünleridir ve onlar da eşittir.) KAK kuralı (@def:cgr-axiom-sas) gereği $\triangle PAF \cong \triangle QAF$ olur, dolayısıyla $\angle PFA = \angle QFA$. Bu iki açı komşu bütünler açılardır, bu yüzden her biri $90^\circ$ olur. $PF$ doğrusu $\ell$ doğrusuna diktir.
:::

::: figure fig:pll-perpendicular {fig=s16-pll-perpendicular width=0.49}
$P$ noktasından $\ell$ doğrusuna inen dikme. $Q$ noktası $\ell$ doğrusunun öbür tarafındadır ve $AQ = AP$, $\angle QAB = \angle PAB$ olur. $PQ$ doğru parçası $\ell$ doğrusunu $F$ noktasında dik açıyla keser.
:::

$F$ noktası, $P$ noktasından $\ell$ doğrusuna inen dikmenin ayağıdır. Bölüm 4, $P$ noktasını $\ell$ doğrusunun noktalarına birleştiren doğru parçalarının en kısasının $PF$ olduğunu ispatlar.

Bu iki teorem, her noktadan geçen bir paralel verir.

::: corollary cor:pll-parallel-exists (Bir paralel vardır)
$\ell$ bir doğru, $P$ de $\ell$ üzerinde olmayan bir nokta olsun. $P$ noktasından geçen ve $\ell$ doğrusuna paralel olan en az bir doğru vardır.
:::

::: proof
@thm:pll-perpendicular-exists gereği $P$ noktasından $\ell$ doğrusuna inen dikme $PF$ olsun. @thm:prf-perpendicular-unique gereği $m$, $P$ noktasından geçen ve $PF$ doğrusuna dik olan doğru olsun. $\ell$ ve $m$ doğrularının ikisi de $PF$ doğrusuna diktir; $P$ noktası $m$ üzerinde olup $\ell$ üzerinde olmadığı için bu doğrular farklıdır. @cor:pll-corresponding-parallel gereği paraleldirler.
:::

::: example ex:pll-test-parallel
Bir kesen, $\ell$ ve $m$ doğrularını kesiyor. Kesenin $\ell$ ile kesişme noktasındaki bir açı $64^\circ$, $m$ ile kesişme noktasında aynı taraftaki karşı durumlu açı $116^\circ$'dir. $64^\circ + 116^\circ = 180^\circ$ olduğu için doğrular @cor:pll-corresponding-parallel gereği paraleldir. İkinci açı $115^\circ$ olsaydı bu koşul hiçbir şey söylemezdi ve aslında doğrular kesişirdi. @sec:pll-postulate bunu ispatlar.
:::

::: pitfall pit:pll-converse-direction (Ölçüt tek yönlüdür)
@thm:pll-alternate-parallel şunu söyler: eşit iç ters açılar, dolayısıyla paralel doğrular. Karşıtı ise şunu söyler: paralel doğrular, dolayısıyla eşit iç ters açılar. Karşıtı da doğrudur ama farklı bir önermedir ve ilk beş aksiyom onu ispatlayamaz. Bir ispat “paralel, bu yüzden iç ters açılar eşit” diyorsa, sonraki kısımdaki ve Aksiyom 6'yı kullanan @thm:pll-parallel-alternate teoremini gerekçe olarak göstermelidir.
:::

::: check chk:pll-alternate
1. İki doğru ve bir kesen, ölçüleri $81^\circ$ ve $81^\circ$ olan yöndeş açılar oluşturuyor. Doğrular paralel mi? Hangi sonucu kullanırsınız?
2. @thm:pll-alternate-parallel ispatında neden $t$ doğrusunun öbür tarafında bir $S$ noktasına ihtiyaç var?
3. @thm:pll-perpendicular-exists ispatında $PQ$ doğru parçası ile $\ell$ doğrusu neden kesişir?
:::
