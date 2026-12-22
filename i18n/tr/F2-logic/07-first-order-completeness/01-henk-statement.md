---
title: İfade
source: content/F2-logic/07-first-order-completeness/01-henk-statement.md
source_hash: "8c7839e4"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bu kısım teoremi iki biçimde ifade eder, bu biçimlerin denk olduğunu ispatlar ve ispatın planını verir. @sec:henk-completeness kısmının sonuna kadar $\mathcal{L}$ dili sayılabilirdir: sabit, fonksiyon ve bağıntı sembollerinin kümesi sayılabilirdir. @sec:henk-uncountable kısmı bu koşulu kaldırır.

## Teoremin iki biçimi

$T$, $\mathcal{L}$ içinde bir teori (@def:fnd-consistent-theory) ve $\sigma$ da $\mathcal{L}$ içinde bir cümle olsun. $T \models \sigma$ ifadesinin, $T$'nin her modelinin $\sigma$'nın da modeli olduğu anlamına geldiğini (@def:fol-consequence) ve $T \vdash \sigma$ ifadesinin, bütün açık varsayımları $T$ içinde olan birinci mertebeden bir $\sigma$ türetiminin var olduğu anlamına geldiğini (@def:fnd-derivable) hatırlayın. Sağlamlık (@thm:fnd-soundness), $T \vdash \sigma$ olduğunda $T \models \sigma$ olduğunu söyler. Bu bölümün teoremi onun karşıtıdır ve iki biçimden biriyle ifade edilir:

- (A) her $T$ teorisi ve her $\sigma$ cümlesi için: $T \models \sigma$ ise $T \vdash \sigma$;
- (B) her tutarlı teorinin bir modeli vardır.

İki biçim aynı şeyi söyler. (B)'yi varsayın ve $T \models \sigma$ olsun. $T \nvdash \sigma$ ise @sec:fnd-theories kısmında teorilere taşınan @prop:psc-consistent-iff olguları gereğince $T \cup \{\neg \sigma\}$ tutarlıdır. (B) gereğince bu teorinin bir $\mathfrak{A}$ modeli vardır. O zaman $\mathfrak{A} \models T$ ve $\mathfrak{A} \models \neg \sigma$ olur. Bu, $T \models \sigma$ ile çelişir. Demek ki $T \vdash \sigma$. Tersine, (A)'yı varsayın ve $T$'nin modeli olmasın. O zaman hiç model olmadığı için $T$'nin her modeli $\bot$'un da modelidir, yani $T \models \bot$. (A) gereğince $T \vdash \bot$ olur ve $T$ tutarsızdır. Bu, (B)'nin karşıt tersidir.

\(A) biçimi serbest değişkenli formülleri de kapsar. $\varphi$'nin serbest değişkenleri $x_1, \dots, x_n$ ise $T \models \varphi$ ancak ve ancak $T \models \forall x_1 \cdots \forall x_n \, \varphi$ ise doğrudur, çünkü aksiyomlar cümledir ve $\forall$ için olan madde bütün değerleri tarar. Ayrıca @prop:fnd-closure $n$ kez kullanılınca $T \vdash \varphi$ ancak ve ancak $T \vdash \forall x_1 \cdots \forall x_n \, \varphi$ ise doğrudur. Böylece cümleler için (A), formüller için de (A)'yı verir.

\(A) biçimi, Gödel'in 1930'da kendi dönemindeki bir aksiyom ve kural sistemi için ifade ettiği biçimiyle Gödel'in tamlık teoremidir [@godel1930]. (B) biçimi model varlığı teoremidir ve ispatlayacağımız biçim budur. Sağlamlıkla birlikte iki yön, @fig:henk-two-directions içindeki resimde görüldüğü gibi, $\vdash$ ile $\models$ bağıntılarının aynı bağıntı olduğunu söyler.

::: figure fig:henk-two-directions {fig=f2-henk-two-directions width=0.85}
$T \vdash \sigma$ (türetimler, sonlu ağaçlar) ve $T \models \sigma$ (bütün modellerde doğruluk) bağıntıları. Sağlamlık soldan sağa gider (Bölüm 6), tamlık ise sağdan sola gider (bu bölüm). Alt satır (B) biçimi ve onun karşıtıdır: bir teori ancak ve ancak bir modeli varsa tutarlıdır. Orada tamlık soldan sağa, sağlamlık sağdan sola gider.
:::

## İspatın planı

Bölüm 4'teki önerme mantığı teoreminin ispatı üç adımdan oluşuyordu. Tutarlı bir küme maksimal tutarlı bir kümeye genişletildi, bu kümedeki değişkenlerden bir atama okundu ve doğruluk lemması bu atamanın bütün kümeyi doğru yaptığını gösterdi. Birinci mertebeden mantıkta üçüncü adımın yeni bir sorunu vardır: bir yapı, teorideki her $\exists$ cümlesine onu doğru yapan bir eleman vermelidir. Aşağıdaki ispat, @fig:henk-plan içindeki resimde gösterilen dört adımdan oluşur.

::: figure fig:henk-plan {fig=f2-henk-plan width=0.95}
İspatın dört adımı. $\mathcal{L}$ içindeki tutarlı bir $T$ teorisi, daha büyük bir $\mathcal{L}^{+}$ dilinde $W$ tanık aksiyomlarını alır (@sec:henk-witnesses). $T \cup W$ teorisi maksimal tutarlı bir $T^{*}$ teorisine genişletilir (@sec:henk-maximal). $T^{*}$'nin terim modeli, $\mathcal{L}^{+}$'nın kapalı terimlerinden kurulur (@sec:henk-term-model). Doğruluk lemması bu yapının $T^{*}$'nin, dolayısıyla $T$'nin bir modeli olduğunu gösterir (@sec:henk-completeness).
:::

1. Tanıklar. Her $\exists x \, \varphi$ cümlesi için yeni bir $c$ sabiti ve $\exists x \, \varphi \to \varphi[c/x]$ aksiyomunu ekleyin. Yeni teori hâlâ tutarlıdır.
2. Maksimal teori. Lindenbaum lemmasının ispatıyla, teoriyi daha büyük dilin her $\sigma$ cümlesi için $\sigma$'yı ya da $\neg \sigma$'yı içeren tutarlı bir teoriye genişletin.
3. Terim modeli. Evren kapalı terimlerin kümesi olsun. Teori iki terimin eşitliğini içeriyorsa bu iki terimi özdeş sayın. Her sembolü teoriye göre yorumlayın.
4. Doğruluk lemması. Terim modelinin, cümleler üzerinde tümevarımla, maksimal teorinin cümlelerini ve yalnızca onları sağladığını ispatlayın. Tanıklar $\exists$ durumunu verir.

Adım 2 ve 4, Bölüm 4'ü tekrarlar. Adım 1 ve 3 yenidir ve Bölüm 6'nın $\exists$ ve $=$ kuralları burada devreye girer. Adım 1 ${\exists}\mathrm{E}$ kuralını ve özdeğişken koşulunu kullanır, adım 3 ise bölüm kümesini iyi tanımlı yapmak için eşitlik kurallarını kullanır.

İspat bize, verilen bir sonucun türetimini nasıl bulacağımızı söylemez. Bölüm 4'ün ispatında olduğu gibi, hiçbir türetim yoksa bir karşı modelin var olduğunu gösterir. @sec:henk-consequences kısmı bu noktaya döner: teorem, türetim varsa başarıya ulaşan bir türetim araması verir, ama hiçbir arama türetimin olmadığı durumları da ayrıca saptayamaz.

::: check chk:henk-statement
1. \(B) biçimini kullanarak $\{\forall x \, P(x), \exists x \, \neg P(x)\}$ teorisinin tutarsız olduğunu, türetim yazmadan gösterin.
2. Bir $T$ teorisinin iki elemanlı bir modeli ve üç elemanlı bir modeli vardır. $T$, $\forall x \, \forall y \, (x = y)$ cümlesini türetebilir mi? $T$ bunun değillemesini türetebilir mi?
3. Bir $c$ sabiti, bir tekli $f$ fonksiyon sembolü ve bir tekli $P$ bağıntı sembolü olan dilde $\{\exists x \, P(x)\} \cup \{\neg P(t) : t \text{ kapalı terim}\}$ teorisi için adım 1'i atlarsak planın hangi adımı bozulur?
:::
