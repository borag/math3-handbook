---
title: "Periyodik yörüngeler ve Poincaré-Bendixson teoremi"
source: content/N4-ordinary-differential-equations/12-poincare-bendixson/index.md
source_hash: "d0aab266"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

1926'da mühendis Balthasar van der Pol, kendiliğinden salınmayı sürdüren triyotlu bir elektrik devresini inceledi. Devrenin akımı, sabit bir $\mu > 0$ için $x'' - \mu (1 - x^2) x' + x = 0$ denklemine uyar. $-\mu (1 - x^2) x'$ terimi, $|x| < 1$ iken iten, $|x| > 1$ iken frenleyen bir sürtünmedir. @fig:pbt-opening sonucu gösteriyor: küçük salınımlar büyür, büyük salınımlar küçülür ve hepsi, başlangıç durumu ne olursa olsun, tek bir kapalı yörüngeye yerleşir. Böyle yalıtılmış bir kapalı yörüngeye limit çevrim denir. Denklemin çözümleri için bir formül yoktur. Öyleyse bu kapalı yörüngenin var olduğunu nasıl ispatlayabiliriz?

::: figure fig:pbt-opening {fig=n4-pbt-opening width=0.75}
$x' = y$, $y' = -x + (1 - x^2) y$ van der Pol sisteminin yörüngeleri, $\mu = 1$ durumu. Kararsız denge noktası $(0, 0)$'a yakın başlayan bir yörünge dışa doğru spiral çizer, uzakta başlayan bir yörünge ise içe doğru spiral çizer. İkisi de limit çevrime (vurgu renginde) yakınsar. Limit çevrim $|x| = 2.009$ değerine ulaşır ve periyodu $6.663$'tür.
:::

Bu bölümün cevabı, yalnızca düzlemde geçerli olan bir teoremdir. Sınırlı bir bölgede kalan ve denge noktalarına yakınsamayan bir çözüm, bir periyodik yörüngeye yakınsamak zorundadır. Bu, Poincaré ve Bendixson'un teoremidir. İspatı Jordan eğri teoremine dayanır: kapalı bir eğri düzlemi iki parçaya ayırır ve bir doğru parçasını geçmiş bir yörünge onu geri geçemez. Teoremi kullanmak için bir tuzak bölgesi kurarız. Bu, yörüngelerin içine girip bir daha çıkmadığı sınırlı bir kümedir. Bu bölgede hiç denge noktası olmadığını ya da yalnızca itici bir denge noktası olduğunu gösteririz. Bir doğru parçasına dönüş dönüşümünün türevi, periyodik yörüngenin çekip çekmediğine karar verir. Bu türevin, diverjansın bir periyot boyunca integralinin üstel fonksiyonu olduğu ortaya çıkar.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- periyodik yörüngeleri limit çevrimlerden ayırmak ve kutupsal biçimde verilen bir sistemin limit çevrimlerini bulmak;
- bir çözümün $\omega$-limit kümesini tanımlamak ve sınırlı bir çözüm için bu kümenin boş olmadığını, kompakt, bağlantılı ve değişmez olduğunu ispatlamak;
- bir yörüngenin bir transversal doğru parçasını monoton bir dizi içinde kestiğini ve bir $\omega$-limit kümesinin onu en çok bir kez kestiğini ispatlamak;
- Poincaré-Bendixson teoremini ifade etmek ve ispatlamak, denge noktası içeren limit kümelerini betimlemek;
- tuzak bölgeleri kurmak ve bunları kullanarak van der Pol denkleminin ve Sel'kov'un glikoliz modelinin periyodik yörüngeleri olduğunu ispatlamak;
- bir periyodik yörüngenin Poincaré dönüşümünü hesaplamak, türevini Floquet çarpanlarıyla ve diverjansla ilişkilendirmek ve bir limit çevrimin kararlılığına karar vermek;
- üç boyutta bu teoremin hiçbir benzerinin neden geçerli olmadığını açıklamak.

## Ön koşullar

Bölüm 3'ten akışları, yörüngeleri ve değişmez kümeleri (@def:exu-flow, @def:exu-orbit, @def:exu-invariant), Bölüm 4'ten akışın sürekliliğini ve türevlenebilirliğini (@prop:dep-flow-continuous, @thm:dep-differentiable) ve Liouville formülünü (@thm:dep-liouville) bilmeniz gerekir. Bölüm 5 Floquet çarpanlarını (@def:lvar-floquet-multiplier), Bölüm 9 itici denge noktalarını (@prop:lzn-repelling), Bölüm 10 ise limit noktalarının ilk özelliklerini (@lem:lyap-limit-set) verir. Bölüm 11'den denge noktaları çevresindeki kapalı yörüngeleri (@thm:phpl-orbit-encloses) ve Dulac ölçütünü (@thm:phpl-dulac) kullanırız. N2'den Jordan eğri teoremini (@thm:jordan-curve) ve kapalı fonksiyon teoremini (@thm:implicit-function) bilmeniz gerekir.
