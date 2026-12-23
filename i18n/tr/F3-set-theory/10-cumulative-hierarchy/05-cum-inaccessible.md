---
title: Erişilemez kardinaller
source: content/F3-set-theory/10-cumulative-hierarchy/05-cum-inaccessible.md
source_hash: "6d8ddf1f"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$V_{\omega + \omega}$ aşaması değiştirme aksiyom şemasını sağlamaz, çünkü $\aleph_0$ büyüklüğündeki bir kümenin görüntü kümesi aşamanın üstüne çıkar. Bir $V_\kappa$ aşaması, içindeki kümeler küçükse ve $\kappa$ sayısına $\kappa$'dan az adımla ulaşılamıyorsa değiştirme altında kapalıdır. Bu özelliklere sahip kardinaller erişilemez kardinallerdir.

::: definition def:cum-inaccessible (Erişilemez kardinal)
Bir $\kappa$ kardinali, sayılamaz, düzenli (@def:cof-regular) ve güçlü limit (@def:cof-strong-limit) ise **erişilemez kardinal** (inaccessible cardinal) olarak adlandırılır: her $\mu < \kappa$ kardinali için $2^\mu < \kappa$ olmalıdır.
:::

::: lean def:cum-inaccessible
:::

$\aleph_0$ kardinali düzenlidir ve güçlü limittir, ama sayılabilirdir. Tanım daha fazlasını ister. Genelleştirilmiş süreklilik hipotezi altında her sonsuz $\mu$ için $2^\mu = \mu^+$ olur, bu yüzden her limit kardinal güçlü limittir. Bu hipotez olmadan, düzenli ve limit olan ama belki güçlü limit olmayan, sayılamaz bir kardinale *zayıf erişilemez* denir.

*Bir erişilemezin altındaki aşamalar küçüktür.* $\kappa$ erişilemez olsun. Her $\alpha < \kappa$ için $|V_\alpha| < \kappa$ olduğunu $\alpha$ üzerinde tümevarımla gösteririz. $\alpha = 0$ için aşama boştur. $|V_\alpha| = \mu < \kappa$ ise $\kappa$ güçlü limit olduğundan $|V_{\alpha + 1}| = 2^\mu < \kappa$ olur. $\alpha < \kappa$ bir limit ise $V_\alpha$, her birinin büyüklüğü $\kappa$'dan küçük olan $|\alpha| < \kappa$ tane kümenin birleşimidir. Büyüklüklerin $\kappa$'nın altında bir en küçük üst sınırı vardır (@lem:cof-bounded), bu yüzden @thm:crd-union-bound gereğince birleşimin büyüklüğü $\kappa$'dan küçüktür. Her $x \in V_\kappa$ elemanı, $\alpha < \kappa$ olan bir $V_\alpha$ içindedir. Bu yüzden $x \subseteq V_\alpha$ ve $|x| < \kappa$ olur. Son olarak $V_\kappa$, büyüklüğü $\kappa$'dan küçük $\kappa$ tane kümenin birleşimidir ve $\kappa$'yı kapsar, bu yüzden $|V_\kappa| = \kappa$ olur.

::: theorem thm:cum-inaccessible-model (Zermelo modelleri)
$\kappa$ bir erişilemez kardinal ise $V_\kappa$, ZFC'nin bir modelidir.
:::

::: proof
$\kappa$, $\omega$'nın üstünde bir limit ordinal olduğundan @prop:cum-zermelo-model, değiştirme dışındaki bütün aksiyomları verir. $x \in V_\kappa$ olsun ve $F$, $x$'ten $V_\kappa$'ya giden ve $V_\kappa$ içinde bir formülle tanımlanan bir fonksiyon olsun. $F$'nin görüntü kümesi, $V$ içindeki değiştirme gereğince bir kümedir ve bunun $V_\kappa$ içinde olduğunu göstereceğiz. Her $y \in x$ için $\alpha_y = \operatorname{rank}(F(y)) < \kappa$ olsun. Yukarıda gösterdiğimiz gibi $|x| < \kappa$ olur. $\kappa$ düzenli olduğundan, $\kappa$'nın altındaki $\kappa$'dan az sayıda ordinalden oluşan bir küme $\kappa$'nın altında sınırlıdır (@lem:cof-bounded). Böylece öyle bir $\beta < \kappa$ vardır ki her $y \in x$ için $\alpha_y < \beta$ olur. O zaman $F$'nin görüntü kümesi $V_\beta$'nın bir alt kümesidir ve $V_{\beta + 1} \subseteq V_\kappa$ kümesinin bir elemanıdır.
:::

@fig:cum-inaccessible resmi gösteriyor. $\kappa$'nın altında evren, bütünün küçük bir kopyasıdır: bir küme olan bir ZFC modeli. Bunun bir bedeli vardır.

::: figure fig:cum-inaccessible {fig=f3-cum-inaccessible width=0.75}
Bir erişilemez $\kappa$ kardinalinde kesilmiş evren. Renkli gösterilen $V_\kappa$ kısmı ZFC'nin bir modelidir. $\alpha < \kappa$ olan her $V_\alpha$ aşamasının $\kappa$'dan az elemanı vardır, bu yüzden $V_\kappa$'nın hiçbir kümesi $\kappa$ düzeyine ulaşmaz.
:::

*ZFC tutarlıysa, erişilemez kardinallerin var olduğunu ispatlamaz.* ZFC'nin bir erişilemez $\kappa$ kardinalinin var olduğunu ispatladığını varsayın. O zaman ZFC, @thm:cum-inaccessible-model gereğince $V_\kappa$ kümesinin ZFC'nin bir modeli olduğunu ispatlar. Modeli olan bir teori tutarlıdır ve ZFC bu olguyu da ispatlar. Böylece ZFC kendi tutarlılığını ispatlar. Gödel'in ikinci eksiklik teoremi (@thm:inc-second) gereğince ZFC o zaman tutarsızdır. Yani tutarlı bir ZFC, erişilemez kardinallerin var olduğunu ispatlamaz.

Hiçbir erişilemez kardinalin var olmadığı önermesi de, ZFC tutarlıysa, ZFC ile tutarlıdır. ZFC'nin bir modelinde erişilemez kardinal yoksa işimiz bitmiştir. Aksi hâlde $\kappa$, bu modelin en küçük erişilemez kardinali olsun. O zaman $V_\kappa$, elemanlarının bütün alt kümelerini içerir, bu yüzden $\kappa$'nın altındaki kuvvet kümelerini ve kofinaliteleri doğru hesaplar. Böylece $V_\kappa$, hiçbir kardinalin erişilemez olmadığı bir ZFC modelidir. “Bir erişilemez kardinal vardır” önermesi, *büyük kardinaller* (large cardinals) aksiyomlarının ilkidir. F9 bunlarla ZFC modelleri arasında yeniden karşılaşır.

::: check chk:cum-inaccessible
1. $\aleph_\omega$ neden erişilemez değildir? $\aleph_1$ neden erişilemez değildir?
2. $\kappa$ erişilemez ise $\mathbb{R}$, $V_\kappa$'nın bir elemanı mıdır? $V_{\omega + \omega}$ öyle midir?
3. @thm:cum-inaccessible-model ispatı $\kappa$'nın düzenli olduğunu nerede kullanır? Güçlü limit olduğunu nerede kullanır?
:::
