---
title: Gödel'in ispatladığı şey
source: content/F9-forcing/03-choice-gch-in-l/05-gchl-consistency.md
source_hash: "03527f1a"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Süreklilik hipotezi doğru mudur? Önceki kısım bunu söylemez. CH'nin bir dünyada doğru olduğunu söyler ve bu dünya bizimkinden küçük olabilir. Ama sorunun bir parçası artık sonsuza kadar karara bağlanmıştır. ZF'nin kendisinde bir çelişki yoksa, hiç kimse ZFC aksiyomlarından CH'nin bir çürütmesini bulamayacaktır.

## İspatların bir çevirisi

::: theorem thm:gchl-consistency (Gödel: AC ve GCH'nin göreli tutarlılığı)
ZF tutarlıysa, GCH ile birlikte ZFC de tutarlıdır. $\mathbf{V} = \mathbf{L}$ aksiyomunu eklersek teori tutarlı kalır.
:::

::: proof
$S$, ZF'ye $\mathbf{V} = \mathbf{L}$ aksiyomunun eklenmesiyle elde edilen teori olsun. @thm:gchl-choice ve @thm:gchl-gch gereğince $S$, seçim aksiyomunu ve GCH'yi ispatlar. Bu yüzden GCH ve $\mathbf{V} = \mathbf{L}$ ile birlikte ZFC'nin her teoremi $S$'nin bir teoremidir. @cor:cstr-v-equals-l gereğince $S$'deki bir çelişki ZF'de bir çelişki verir. O hâlde ZF tutarlıysa $S$ tutarlıdır; GCH ile birlikte ZFC ve $S$'nin bütün parçaları da tutarlıdır.
:::

Varsayım ZFC'nin değil, ZF'nin tutarlılığıdır. Özel olarak, *seçim aksiyomu ZF'ye bir çelişki eklemez*. ZF'ye güveniyorsanız ZFC'ye ve GCH'ye de güvenebilirsiniz.

Teorem, sonlu metinler hakkında bir önermedir. Birinin bize ZFC aksiyomlarından ve GCH'den $0 = 1$'in bir ispatını gösterdiğini varsayalım. O zaman şu adımları uygulayabiliriz:

1. seçim aksiyomunun ve GCH'nin her kullanımının yerine onun $\mathbf{V} = \mathbf{L}$'den ispatını koyarız; bu, $0 = 1$'in $S$ içinde bir ispatını verir;
2. bu ispatın her $\varphi$ satırının yerine $\varphi^{\mathbf{L}}$ yazarız; böylece mantığın her kuralı doğru kalır (@thm:absm-relative-consistency);
3. görelileştirilmiş her aksiyomun önüne onun ZF içindeki ispatını koyarız (@thm:cstr-zf ve @thm:cstr-minimal).

Son satır $(0 = 1)^{\mathbf{L}}$, yani $0 = 1$ olur. Böylece ZF içinde $0 = 1$'in bir ispatını elde ederiz. Hiçbir adım bir modelin var olup olmadığını ya da $\mathbf{V} = \mathbf{L}$'nin doğru olup olmadığını sormaz.

::: corollary cor:gchl-no-refutation (Çürütülemeyen şeyler)
ZF tutarlıysa, ZF seçim aksiyomunun yanlış olduğunu ispatlamaz ve ZFC $2^{\aleph_0} \ne \aleph_1$ olduğunu ispatlamaz.
:::

::: proof
ZF seçim aksiyomunun değillemesini ispatlarsa ZFC tutarsızdır ve teorem gereğince ZF de tutarsızdır. İkinci önerme aynı yolla ispatlanır.
:::

Bu, CH'nin bağımsızlığının bir yarısıdır. Öbür yarısı ZFC'nin CH'yi ispatlamadığını söyler. Bir iç model bunu, $\mathbf{L}$'nin burada yaptığı yolla gösteremez. ZFC'nin, bir formülün tanımladığı bir iç modelde CH'nin yanlış olduğunu ispatladığını varsayalım. O zaman $\mathbf{V} = \mathbf{L}$ ile birlikte ZFC de bunu ispatlar. Ama $\mathbf{V} = \mathbf{L}$ altında yalnız bir iç model vardır, o da $\mathbf{L}$'nin kendisidir (@thm:cstr-minimal) ve CH orada doğrudur. Yeni bir fikir gerekir ve bu fikir Bölüm 4-6'nın konusudur.

::: remark rem:gchl-true
$\mathbf{V} = \mathbf{L}$'yi yeni bir aksiyom olarak kabul etmeli miyiz? Birçok soruyu yanıtlar ve bütün kümelerin açık bir resmini verir. Birçok kümeler teorisi uzmanı hayır der. Aksiyom, tanımların verdiği kümelerden başka küme olmadığını söyler ve bu, keyfî alt küme fikrini sınırlar. Sonraki alt kısım ve Bölüm 10 büyük kardinallere bakar ve orada bir neden daha görürüz. Matematik bu soruyu bir ispatla karara bağlamaz.
:::

## L'deki büyük kardinaller

Bir [[inaccessible-cardinal|erişilemez kardinal]] sayılamazdır, düzenlidir ve güçlü limittir (@def:cum-inaccessible). Bir kardinal sayılamaz, düzenli ve bir limit kardinal ise zayıf erişilemezdir. Böyle kardinaller $\mathbf{L}$'de varlığını sürdürür mü?

::: proposition prop:gchl-inaccessible (Erişilemez kardinaller L'ye iner)
$\kappa$ zayıf erişilemez bir kardinal olsun. O zaman “$\kappa$ erişilemezdir” önermesi $\mathbf{L}$'de doğrudur ve $L_\kappa$, ZFC'nin ve $\mathbf{V} = \mathbf{L}$'nin bir modelidir.
:::

::: proof
*Düzenli.* $\mu < \kappa$ olsun ve $f \in \mathbf{L}$, $\mu$'den $\kappa$'ya bir fonksiyon olsun. O zaman $f$, $\mathbf{V}$'de de bir fonksiyondur ve $\kappa$ orada düzenlidir. Bu yüzden $f$'nin değerleri $\kappa$'da sınırlıdır. Bu mutlaktır, dolayısıyla $\kappa$, $\mathbf{L}$'de düzenlidir. Aynı yolla $\kappa$, $\mathbf{L}$'de bir kardinaldir. $\mathbf{L}$'de sayılamazdır, çünkü $\mathbf{L}$'de $\omega$'dan $\kappa$ üzerine örten bir fonksiyon $\mathbf{V}$'de de böyle bir fonksiyon olurdu.

*Limit.* $\mu < \kappa$, $\mathbf{L}$'nin sonsuz bir kardinali olsun. $\kappa$, $\mathbf{V}$'de bir limit kardinal olduğu için $\mathbf{V}$'nin $\mu < \nu < \kappa$ olan bir $\nu$ kardinali vardır. @ex:cstr-cardinals gereğince $\nu$, $\mathbf{L}$'nin bir kardinalidir. Bu yüzden $\mu$'nün $\mathbf{L}$ anlamındaki ardılı en çok $\nu$'dür ve $\kappa$'nın altındadır.

*Güçlü limit.* $\mathbf{L}$'de GCH geçerlidir (@thm:gchl-gch). Bu yüzden $\mathbf{L}$, $2^\mu = \mu^+$ olduğunu söyler ve bunun $\kappa$'nın altında olduğunu gördük. Dolayısıyla “$\kappa$ bir güçlü limittir” önermesi $\mathbf{L}$'de doğrudur.

*$L_\kappa$ modeli.* @prop:cstr-l-kappa gereğince $L_\kappa$, belki kuvvet kümesi aksiyomu dışında ZF'nin bütün aksiyomlarını ve $\mathbf{V} = \mathbf{L}$'yi sağlar. $\mathbf{L}$ içinde çalışalım ve $x \in L_\kappa$ olsun. O zaman $\mathbf{L}$'nin en az bir sonsuz $\alpha < \kappa$ kardinali için $x \subseteq L_\alpha$ olur. @ex:gchl-powers örneğindeki gibi, $L_\alpha$'nın her alt kümesi $\gamma = (\alpha^+)^{\mathbf{L}} < \kappa$ için $L_\gamma$'dadır. Bu yüzden $\{y \in L_\gamma : y \subseteq x\}$, $x$'in $L_\kappa$'daki kuvvet kümesidir ve $L_{\gamma + 1} \subseteq L_\kappa$'nın bir elemanıdır. @thm:gchl-choice gereğince seçim aksiyomu $L_\kappa$'da doğrudur.
:::

Demek ki $\mathbf{V} = \mathbf{L}$, büyük kardinallerin küçük olanlarını ortadan kaldırmaz. Bir erişilemez kardinalle birlikte ZFC tutarlıysa, bir erişilemez kardinal ve $\mathbf{V} = \mathbf{L}$ ile birlikte ZFC de tutarlıdır. Bölüm 10, bunun en geç ölçülebilir kardinallerde sona erdiğini gösterir. Bunlardan biri varsa $\mathbf{V} \ne \mathbf{L}$ olur.

Erişilemez kardinallerin var olduğunu ispatlayabilir miyiz? İspatlayamıyorsak, zarar vermediklerini ispatlayabilir miyiz? Bunlar iki ayrı sorudur. “Bir erişilemez kardinal vardır” cümlesi için I, $T$ teorisinin tutarlı olduğunu söyleyen aritmetik cümlesi için $\operatorname{Con}(T)$ yazalım.

::: proposition prop:gchl-inaccessible-strength (Varlık ve tutarlılık)
1. ZFC tutarlıysa, ZFC I cümlesini ispatlamaz.
2. I ile birlikte ZFC tutarlıysa, ZFC $\operatorname{Con}(\mathrm{ZFC}) \to \operatorname{Con}(\mathrm{ZFC} + \mathrm{I})$ cümlesini ispatlamaz.
:::

::: proof
I ile birlikte ZFC, $\operatorname{Con}(\mathrm{ZFC})$ cümlesini ispatlar. Gerçekten, $\kappa$ erişilemez olsun. O zaman $V_\kappa$ bir kümedir ve ZFC'nin bir modelidir (@thm:cum-inaccessible-model); modeli olan bir teori de tutarlıdır. @sec:cum-inaccessible kısmında açıklandığı gibi, ZFC bu akıl yürütmeyi gerçekleştirebilir. ZFC aritmetiği, toplamı ve çarpımıyla birlikte $\omega$ kümesi aracılığıyla yorumlar. Bu yüzden ikinci eksiklik teoremi ZFC için de I ile birlikte ZFC için de geçerlidir.

*Madde 1.* ZFC I cümlesini ispatlarsa, ZFC $\operatorname{Con}(\mathrm{ZFC})$ cümlesini ispatlar. O zaman Gödel'in ikinci eksiklik teoremi (@thm:inc-second) gereğince ZFC tutarsızdır.

*Madde 2.* ZFC'nin bu koşullu önermeyi ispatladığını varsayalım. I ile birlikte ZFC onun varsayımını ispatlar, bu yüzden I ile birlikte ZFC $\operatorname{Con}(\mathrm{ZFC} + \mathrm{I})$ cümlesini ispatlar. Bu, kendi tutarlılığını ispatlayan bir teoridir. İkinci eksiklik teoremi gereğince tutarsızdır.
:::

Madde 2'yi @thm:gchl-consistency ile karşılaştırın. AC, GCH ve $\mathbf{V} = \mathbf{L}$ için, yeni bir çelişki eklemediklerini ispatlayabiliriz. I için, I ile birlikte ZFC tutarsız olmadıkça, ZFC'nin tamamını kullanabilsek bile böyle bir ispat var olamaz. Demek ki I ile birlikte ZFC teorisi kesin bir anlamda daha güçlüdür. Bu teorinin *tutarlılık gücü*nün daha yüksek olduğu söylenir. Kısım 7.7'de ağaçlar hakkında en az bu güçte bir önermeyle, Bölüm 10'da ultrafiltreler hakkında önermelerle, Kısım 11.8'de de gerçek sayı kümeleri hakkında bir önermeyle karşılaşırız.

::: check chk:gchl-consistency
1. Biri, GCH ile birlikte ZFC'de bir çelişki buluyor. Bundan ZF için ne çıkar?
2. @thm:gchl-consistency ispatı neden ZF'nin küme olan bir modeline ihtiyaç duymaz?
3. $\kappa$, $\mathbf{L}$'de erişilemez olsun. $\kappa$, $\mathbf{V}$'de bir kardinal olmak zorunda mıdır?
4. @prop:gchl-inaccessible ispatının hangi parçası $\omega_1$ gibi bir ardıl kardinal için geçerli olmaz?
:::
