---
title: Her büyüklükte diller
source: content/F2-logic/07-first-order-completeness/06-henk-uncountable.md
source_hash: "d600dd2b"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Listenin yerine Zorn lemması {#sec:henk-uncountable-link link=A2}

Bu kısım bölümü A2'deki [[zorns-lemma|Zorn lemmasına]] (@thm:fld-zorn) bağlar ve kitabın geri kalanı ona dayanmaz. Şimdiye kadar $\mathcal{L}$ dili sayılabilirdi. Bu yalnızca bir kez, @thm:henk-lindenbaum teoreminde $\mathcal{L}^{+}$ cümlelerini bir listeye dizmek için kullanıldı. Uygulamada her büyüklükte diller ortaya çıkar. Bölüm 8, bir yapının her elemanı için yeni bir sabit ekler ve yapı sayılamaz olabilir.

Her büyüklükteki bir $\mathcal{L}$ dili için öbür adımlara bakın. Tanık dili $\mathcal{L}^{+}$ ve tanık aksiyomlarının $W$ kümesi, her aşamanın her $\exists x \, \varphi$ cümlesi için bir yeni sabitle, @def:henk-witness tanımındaki gibi tanımlanır. @thm:henk-witness-conservative teoreminin ispatı her seferinde sonlu sayıda tanık aksiyomu alır ve dilin büyüklüğünü kullanmaz. Terim modeli, @prop:henk-well-defined ve @thm:henk-truth-lemma de cümle listesi kullanmaz. Yani yalnızca Lindenbaum lemması değişmelidir ve Bölüm 4'ün son kısmındaki gibi liste yerine Zorn lemması gelir.

::: proposition prop:henk-any-language (Her dil için tamlık)
$\mathcal{L}$ herhangi bir büyüklükte bir dil olsun. $\mathcal{L}$ içindeki her tutarlı $T$ teorisi, $\mathcal{L}^{+}$ içinde maksimal tutarlı bir Henkin teorisinin içinde yer alır. Böylece $T$'nin bir modeli vardır ve $\mathcal{L}$'nin her $\varphi$ formülü için $T \models \varphi$ ise $T \vdash \varphi$ olur.
:::

::: proof
$P$, $\mathcal{L}^{+}$ içinde $T \cup W$ kümesini içeren tutarlı teorilerin $\subseteq$ ile sıralanmış kümesi olsun. @thm:henk-witness-conservative gereğince $T \cup W \in P$ olduğundan $P$ boş değildir. $C$, $P$ içinde boş olmayan bir [[chain-in-order|zincir]] olsun (@def:fld-chain) ve $U$, $C$'nin üyelerinin birleşimi olsun. $U$'dan $\bot$'un bir türetimi, sonlu sayıda açık varsayıma sahip olurdu. Her biri $C$'nin bir üyesinde yer alır ve $C$ bir zincir olduğundan bu üyelerden biri hepsini içerir. Bu üye tutarsız olurdu. Yani $U \in P$ ve $U$, $C$'nin bir üst sınırıdır. Zorn lemması gereğince $P$'nin maksimal bir $T^{*}$ elemanı vardır. Bir $\sigma \notin T^{*}$ cümlesi için $T^{*} \cup \{\sigma\}$ tutarlı olsaydı, $P$'nin daha büyük bir üyesi olurdu. Yani $T^{*}$ maksimal tutarlıdır ve $W \subseteq T^{*}$ olduğundan bir Henkin teorisidir. Geri kalanı, @thm:henk-lindenbaum teoremindeki yerine bu $T^{*}$ alınarak, @thm:henk-model-existence ve @thm:henk-completeness teoremlerinin ispatıdır.
:::

İspat bir liste yapmaz ama seçim aksiyomunun bir biçimi olan Zorn lemmasını kullanır. Sayılabilir bir dil için @lem:henk-formulas-countable lemmasındaki liste bütün seçimleri bir kuralla yapıyordu ve hiçbir seçim biçimine gerek yoktu.

Modelin büyüklüğü dilin büyüklüğünü izler. Evreni, $\mathcal{L}^{+}$ dilinin kapalı terimleri kümesinin görüntüsüdür ve bunlar sembollerin sonlu dizgileridir. $\mathcal{L}$ sonsuzsa, $\mathcal{L}$ sembollerinin sonlu dizgilerinin kümesi $\mathcal{L}$ ile aynı büyüklüktedir ve $\mathcal{L}^{+}$ dilinin her aşaması en çok o kadar sabit ekler. Böylece terim modelinin en çok $|\mathcal{L}| + \aleph_0$ elemanı vardır. Burada $|\mathcal{L}| + \aleph_0$, $|\mathcal{L}|$ ve $\aleph_0$ büyüklüklerinden büyük olandır. Dizgiler hakkındaki bu olgu, bu cildin ispatlamadığı bir kardinal aritmetiği teoremidir. F3, Kümeler Teorisi, onu ispatlar ve Bölüm 8 bu sınırı kullanır.
