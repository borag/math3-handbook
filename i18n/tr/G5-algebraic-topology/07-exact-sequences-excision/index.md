---
title: "Tam diziler ve eksizyon"
source: content/G5-algebraic-topology/07-exact-sequences-excision/index.md
source_hash: "8d052640"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bölüm 6 tekil homolojiyi tanımladı ve onun bir homotopi değişmezi olduğunu ispatladı, ama yalnızca birkaç uzayın gruplarını hesapladı. $S^2$ küresi, bir kuşakta kesişen iki diskin birleşimidir ve disklerin hiç homolojisi yoktur. $H_2(S^2)$'nin sınıfı nereden gelir? Kuşaktan gelir: kürenin kuşak boyunca kesilen bir $2$-çevrimi, kuşakta bir $1$-çevrim bırakır (@fig:exc-opening). Bu bölüm bu kesimi tam dizilere dönüştürür ve onlarla kürelerin, yüzeylerin ve başka birçok uzayın homolojisini hesaplar.

::: figure fig:exc-opening {fig=g5-exc-opening width=0.8}
İki kalot olarak küre. $z = -\frac{1}{2}$ çemberinin üstündeki $U$ kalotu ile $z = \frac{1}{2}$ çemberinin altındaki $V$ kalotu, $U \cap V$ kuşağında örtüşür. Kürenin bir $z$ $2$-çevrimi, $u$ $U$'da ve $v$ $V$'de olmak üzere $u + v$ olarak ayrılır ve $\partial u = -\partial v$, kuşakta onun çevresinde bir kez dolanan bir $1$-çevrimdir.
:::

İşi iki araç yapar. Birincisi cebirdir: zincir komplekslerinin bir kısa tam dizisi homolojide bir uzun tam dizi verir. İkincisi geometridir: eksizyon teoremi, alt uzayın iyice içindeki bir küme kesilip çıkarıldığında bağıl homolojinin değişmediğini söyler. İspatı, tekil simpleksleri barisentrik altbölüntüyle küçük parçalara böler. İkisi birlikte Mayer-Vietoris dizisini, bütün boyutlardaki kürelerin homolojisini ve Brouwer'in sabit noktalar, boyut ve açık kümeler üzerine klasik teoremlerini verir.

Kısım 7.1 değişmeli grupların tam dizilerini hatırlatır ve $S^2$'nin homolojisini tahminle hesaplar. Kısım 7.2 uzun tam diziyi kurar, beş lemmasını ispatlar ve bağıl homolojiyi tanımlar. Kısım 7.3 eksizyonu ispatlar, iyi çiftleri tanıtır ve Kısım 6.7'nin vaat ettiği gibi, simpleksel ve tekil homolojinin aynı olduğunu ispatlar. Kısım 7.4 $\tilde{H}_k(S^n)$'yi hesaplar ve Brouwer sabit nokta teoremini ve boyutun değişmezliğini ispatlar. Kısım 7.5 Mayer-Vietoris dizisini kurar ve yüzeylerin, kama toplamlarının ve dört noktalı çemberin homolojisini hesaplar. Kısım 7.6 yerel homolojiyi tanıtır ve Jordan-Brouwer ayırma teoremini ve bölgenin değişmezliğini ispatlar. Kısım 7.7 uzun tam diziyi A6'nın yılan lemmasıyla karşılaştırır.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir tam diziler diyagramında elemanları takip etmek, bağlantı homomorfizmasını kurmak ve beş lemmasını kullanmak;
- bir çiftin ve bir üçlünün uzun tam dizisini yazmak ve bağıl homoloji gruplarını hesaplamak;
- eksizyon teoremini ifade etmek ve kullanmak ve iyi bir çiftin yerine bölüm uzayını koymak;
- kürelerin, süspansiyonların ve kama toplamlarının homolojisini hesaplamak ve Brouwer'in retraksiyonlar ve sabit noktalar üzerine teoremlerini ispatlamak;
- Mayer-Vietoris dizisiyle, simit, Klein şişesi ve $M_g$ ve $N_h$ yüzeyleri için elle, simpleksel kompleksler için Go paketi `mayervietoris` ile homoloji hesaplamak;
- yerel homolojiyle iç noktaları sınır noktalarından ayırt etmek ve Jordan-Brouwer teoremini ve bölgenin değişmezliğini uygulamak.

## Ön koşullar

Bölüm 6'dan zincir komplekslerine, zincir dönüşümlerine ve zincir homotopilerine (@def:shom-chain-complex, @def:shom-chain-map, @prop:shom-chain-homotopy) ihtiyacınız var. Ayrıca tekil ve indirgenmiş homolojiye (@def:shom-singular, @def:shom-reduced, @thm:shom-h0, @thm:shom-point), prizma operatörüyle homotopi değişmezliğine (@prop:shom-prism, @thm:shom-homotopy-invariance), Hurewicz teoremine (@thm:shom-hurewicz) ve Betti sayılarına (@def:shom-betti) ihtiyacınız var. Bölüm 1'den [[deformation-retraction|deformasyon retraksiyonlarına]], bölüm uzayları üzerindeki homotopilere (@cor:htpy-quotient-homotopy), koniye ve süspansiyona (@prop:htpy-suspension-sphere) ve dört noktalı çembere ihtiyacınız var. Bölüm 3'ten yüzeylerin gruplarına (@prop:svk-surfaces) ihtiyacınız var. A2 ve A4'ten [[exact-sequence|tam dizilere]] ve [[split-exact-sequence|parçalanan tam dizilere]] (@def:quo-exact-sequence, @thm:modh-split) ihtiyacınız var. N3'ten bir açık örtünün [[lebesgue-number|Lebesgue sayısına]] (@thm:cpt-lebesgue-number) ihtiyacınız var.
