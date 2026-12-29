---
title: "Serre dualitesi"
source: content/G14-cohomology-of-schemes/05-serre-duality/index.md
source_hash: "3bfd9156"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$k$ bir cisim ve $C$, $k$ üzerinde, derecesi $4$ olan bir düzlem eğrisi olsun. Her $m$ tam sayısı için $H^0(C, \mathcal{O}_C(m))$ ve $H^1(C, \mathcal{O}_C(m))$'nin boyutlarını hesaplarız. Bu sayıları iki satıra yazarız (@fig:sdua-quartic). İkinci satır, birinci satırın sağdan okunmuş hâlidir. Neden?

::: figure fig:sdua-quartic {fig=g14-sdua-quartic width=0.95}
Derecesi $4$ olan bir düzlem eğrisinin $h^0(\mathcal{O}_C(m))$ ve $h^1(\mathcal{O}_C(m))$ sayıları. $m = 0$ ile $m = 1$ arasında bulunan merkezin çevresinde yarım dönüş, satırların yerini değiştirir.
:::

$C$ pürüzsüz ise kanonik demeti $\mathcal{O}_C(1)$'dir. Demek ki resim, $H^1(\mathcal{O}_C(m))$'nin boyutunun $H^0(\omega_C \otimes \mathcal{O}_C(-m))$'ninkine eşit olduğunu söyler. Bu, boyutların bir rastlantısı değildir. İki uzay, sonunda bir $H^1(C, \omega_C) \to k$ dönüşümü, yani iz bulunan bir eşlemeyle birbirinin dualidir. Üstelik $C$ eğrisi pürüzsüz olmak zorunda değildir. Dört doğru için ya da dört kez sayılan bir doğru için, orada diferansiyellerin kanonik demeti bulunmasa da, sayılar aynıdır.

Bu bölümde kanonik demetin yerine neyin geçtiğini buluruz. Boyutu $n$ olan projektif bir $X$ şeması için, her $\mathcal{F}$ koherent demetinde $H^n(X, \mathcal{F})$'nin $\operatorname{Hom}(\mathcal{F}, \omega^\circ_X)$'e dual olduğu bir $\omega^\circ_X$ koherent demeti ararız. Böyle bir demet her zaman vardır. En üst dereceyi o yönetir. Daha düşük derecelerde dualite geçerli olmayabilir. Dualite, bütün derecelerde ancak ve ancak $X$'in bütün bileşenlerinin boyutu $n$ ise ve $X$'in yerel halkaları cebirsel bir koşulu, Cohen ve Macaulay'in koşulunu, sağlıyorsa geçerlidir.

Önce düşük derecelerin gerektirdiği aracı, $\operatorname{Ext}^i(\mathcal{F}, \mathcal{G})$ gruplarını ve $\mathcal{E}xt^i(\mathcal{F}, \mathcal{G})$ demetlerini kurarız. Sonra $\mathbb{P}^n$ için dualiteyi ispatlar ve onu kapalı bir $X \subseteq \mathbb{P}^N$ alt şemasına taşırız. Ardından $\omega^\circ_X$'i hesaplarız: pürüzsüz şemalar için kanonik demettir, tam kesişimler için ise $\mathcal{O}_X$'in bir burgusudur. Eğriler için iz dönüşümünü yeniden, bu kez rezidülerin toplamı olarak buluruz.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- koherent demetlerin $\operatorname{Ext}$ gruplarını yerel $\operatorname{Ext}$ modüllerinden ve çözülümlerden hesaplamak;
- bütün koherent demetler için $\mathbb{P}^n_k$ üzerindeki dualiteyi ifade etmek ve ispatlamak;
- bir projektif şemanın dualleyici demetini bir gömmeden kurmak ve gömmeye bağlı olmadığını ispatlamak;
- bir halkanın Cohen-Macaulay olup olmadığına düzenli dizilerle ya da $\operatorname{Ext}$ ile karar vermek;
- dualitenin bütün derecelerde ancak ve ancak $X$ Cohen-Macaulay ise ve bütün bileşenlerinin boyutu aynı ise geçerli olduğunu ispatlamak ve bundan bol bölenlerin bağlantılı olduğunu çıkarmak;
- bir tam kesişimin, pürüzsüz bir şemanın ve tekil bir eğrinin dualleyici demetini bulmak;
- eğriler için rezidü teoremini her karakteristikte ispatlamak ve onu $H^1$'i esas kısımlarla betimlemek için kullanmak.

## Ön koşullar

Bölüm 1'den yeterince injektif modül demeti bulunduğu (@thm:shfc-injectives), sıfırla genişletme (@prop:shfc-extension-zero, @eq:shfc-open-closed) ve demetlerin genişlemeleri (@prop:shfc-ext-one) gerekir. Ayrıca bir demetin kapalı bir alt küme üzerindeki kohomolojisi (@eq:shfc-closed) ve boyutun üstündeki derecelerde sıfırlanma (@thm:shfc-vanishing) gerekir.

Bölüm 2'den afin şemalar (@thm:cech-affine), az sayıda afin kümeyle örtüler (@cor:cech-bound), afin morfizmalar (@cor:cech-affine-morphism) ve çarpımlar (@thm:cech-kunneth) gerekir. Bir çözüm izdüşüm formülünü (@prop:cech-projection) kullanır.

Bölüm 3'ten $\mathcal{O}(m)$'nin kohomolojisi (@thm:cpsp-cohomology), $\mathbb{P}^n$ üzerindeki iz ve eşleme (@prop:cpsp-trace, @thm:cpsp-pairing, @cor:cpsp-duality) ve $\mathbb{P}^n$'nin Hodge sayıları (@thm:cpsp-bott) gerekir. Bir örnek burulmuş kübiğe (@ex:cpsp-twisted-cubic) geri döner. Çözümler ayrıca $\mathbb{P}^n$'nin sayılarını (@cor:cpsp-numbers), tam kesişimleri (@prop:cpsp-hypersurface, @thm:cpsp-intersection) ve $\mathbb{P}^1$ üzerindeki demetlerin parçalanmasını (@thm:cpsp-splitting) kullanır.

Bölüm 4'ten Serre teoremleri (@thm:sfin-serre) ve global fonksiyonlar (@cor:sfin-functions) gerekir. Çözümler ayrıca @prop:sfin-ample-finite önermesini, @eq:sfin-gap eşitliğini ve Kısım 4.1'in $C_4$ eğrisini kullanır.

G13'ten afin ve projektif şemalar üzerindeki koherent demetler (@prop:qcoh-tilde-rules, @thm:qcoh-serre, @cor:qcoh-graded-presentation) ve kapalı noktalar (@prop:mph-closed-points) gerekir. Ayrıca bol demetler (@thm:lbd-ample) ve ilişkili noktalar (@lem:lbd-associated) gerekir. Diferansiyeller için @prop:smo-sheaf-rules, @prop:smo-locally-free, @thm:smo-regular, @lem:smo-det, @cor:smo-hypersurface ve @prop:smo-fields, çözümlerde de @prop:smo-permanence ve @exr:smo-products gerekir. Eğriler ayrıca @thm:vlc-proper, @thm:vlc-extend ve @prop:vlc-image, bağlantılı şemalar da @prop:lrs-idempotents ister.

A10'dan türetilmiş funktörler (@thm:drvf-universal, @thm:drvf-flasque, @prop:drvf-closed), çözülümler (@thm:resl-comparison, @thm:resl-horseshoe) ve modüllerin $\operatorname{Ext}$'i (@def:exto-ext, @thm:exto-ext-balance, @thm:exto-extensions) gerekir. Ayrıca Koszul kompleksi (@eq:exto-koszul-d, @thm:exto-koszul-regular), Grothendieck spektral dizisi (@thm:grss-grothendieck) ve beş lemması (@thm:chcx-five) gerekir.

A7'den ilişkili asallar (@prop:pdec-ass-nonempty, @prop:pdec-ass-finite, @thm:pdec-zero-divisors), asaldan kaçınma (@prop:kpit-avoidance) ve boyut (@prop:nlst-catenary, @prop:hsam-hypersurface, @prop:hsam-parameters-exist) gerekir. Ayrıca düzenli yerel halkalar (@thm:rlr-domain, @prop:rlr-quotient, @prop:rlr-polynomial, @prop:rlr-polynomial-local) ve eğriler için tamlamalar (@prop:acmp-tensor) ile tam kapanış (@prop:dede-closure) gerekir. A6'dan Nakayama lemması (@thm:jrad-nakayama) ve determinantlar (@prop:talg-det-top) gerekir.

Kısım 5.8, sonuçlarını G7'nin repartisyonları, rezidüleri ve Riemann-Roch teoremiyle karşılaştırır (@def:cdiv-repartition, @prop:cdiv-residues, @thm:cdiv-riemann-roch). O kısmı bunlar olmadan da okuyabilirsiniz.
