---
title: Tamlık teoremi
source: content/F2-logic/07-first-order-completeness/05-henk-completeness.md
source_hash: "e4c23311"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Elimizde artık maksimal tutarlı bir Henkin teorisi $T^{*}$ ve onun terim modeli var. Son adım, terim modelinin tam olarak $T^{*}$ içindeki cümleleri doğru yaptığını gösterir. Sonra önceki üç adım teoremi verir.

## Doğruluk lemması

::: theorem thm:henk-truth-lemma (Doğruluk lemması)
$T^{*}$, en az bir sabit sembolü olan bir $\mathcal{L}'$ dilinde maksimal tutarlı bir Henkin teorisi olsun ve $\mathfrak{A} = \mathfrak{A}_{T^{*}}$ onun terim modeli olsun. $\mathcal{L}'$ dilinin her $\sigma$ cümlesi için
$$ \mathfrak{A} \models \sigma \quad \text{ancak ve ancak} \quad \sigma \in T^{*} . $$
:::

::: proof
$\sigma$ içindeki bağlaçların ve niceleyicilerin $k$ sayısı üzerinde tümevarımla. İddianın bunlardan $k$'dan az içeren bütün cümleler için doğru olduğunu varsayarız ve @prop:henk-maximal-properties önermesinin maddelerini kullanırız. Tümevarım, $\sigma$'nın oluşumu üzerinden değil $k$ üzerindendir, çünkü niceleyici durumu $\varphi[t/x]$ cümlelerini kullanır. Bunlar $\sigma$'nın parçaları değildir ama $\exists x \, \varphi$ ve $\forall x \, \varphi$ cümlelerinden daha az bağlaç ve niceleyici içerirler.

1. Atomik cümleler. $\mathfrak{A} \not\models \bot$ ve madde 2 gereğince $\bot \notin T^{*}$. $\sigma$, $t = u$ ya da $R(t_1, \dots, t_n)$ olsun. @prop:henk-well-defined önermesinin 3. maddesi gereğince $\mathfrak{A} \models \sigma$ ancak ve ancak $T^{*} \vdash \sigma$ ise doğrudur. Madde 1 gereğince bu da ancak ve ancak $\sigma \in T^{*}$ ise doğrudur.
2. $\neg \sigma$. $\mathfrak{A} \models \neg \sigma$ ancak ve ancak $\mathfrak{A} \not\models \sigma$ ise, bu da ancak ve ancak $\sigma \notin T^{*}$ ise, bu da madde 3 gereğince ancak ve ancak $\neg \sigma \in T^{*}$ ise doğrudur.
3. $\sigma \wedge \tau$, $\sigma \vee \tau$ ve $\sigma \to \tau$. @lem:psc-truth-lemma lemmasındaki gibi, madde 4, 5 ve 6 ile üç bağlacın sağlama maddelerinden çıkar. $\sigma \leftrightarrow \tau$ cümlesi ile $(\sigma \to \tau) \wedge (\tau \to \sigma)$ cümlesi, Bölüm 3'ün kurallarıyla birbirini türetir ve aynı doğruluk değerine sahiptir. Bu yüzden madde 1 gereğince $\leftrightarrow$ durumu, $\wedge$ ve $\to$ durumlarından çıkar.
4. $\exists x \, \varphi$. @prop:henk-well-defined önermesinin 2. maddesi gereğince $\mathfrak{A}$'nın her elemanı, kapalı bir $t$ terimi için $[t] = t^{\mathfrak{A}}$ sınıfıdır. Kapalı bir terim $x$ için yerine konabilir, bu yüzden yerine koyma lemmasına (@thm:fol-substitution) göre $\mathfrak{A} \models \varphi[t/x]$ ancak ve ancak $x$'in değeri $[t]$ iken $\varphi$ formülü $\mathfrak{A}$'da sağlanıyorsa doğrudur. Dolayısıyla $\mathfrak{A} \models \exists x \, \varphi$ ancak ve ancak bir kapalı $t$ terimi için $\mathfrak{A} \models \varphi[t/x]$ ise doğrudur. Tümevarım hipotezine göre bu, ancak ve ancak bir kapalı $t$ terimi için $\varphi[t/x] \in T^{*}$ ise, madde 7 gereğince de ancak ve ancak $\exists x \, \varphi \in T^{*}$ ise doğrudur.
5. $\forall x \, \varphi$. Aynı biçimde $\mathfrak{A} \models \forall x \, \varphi$ ancak ve ancak her kapalı $t$ terimi için $\mathfrak{A} \models \varphi[t/x]$ ise, bu da ancak ve ancak her kapalı $t$ terimi için $\varphi[t/x] \in T^{*}$ ise, bu da madde 8 gereğince ancak ve ancak $\forall x \, \varphi \in T^{*}$ ise doğrudur.
:::

@fig:henk-truth-lemma içindeki resimde görüldüğü gibi, tanıkların işe yaradığı yer $\exists$ durumudur. Onlar olmadan madde 7 bozulur ve teori $\exists x \, \varphi$ cümlesini içerirken terim modelinin hiçbir elemanı $\varphi$'yi sağlamayabilir. $\forall$ durumu, terim modelinin her elemanının kapalı bir terimle adlandırıldığı olgusunu kullanır. Hiçbir kapalı terimin adlandırmadığı bir eleman içeren bir yapı, her $\varphi[t/x]$ cümlesini doğru, $\forall x \, \varphi$ cümlesini yanlış yapabilir.

::: figure fig:henk-truth-lemma {fig=f2-henk-truth-lemma width=0.9}
Doğruluk lemmasında $\exists x \, \varphi$ durumu, soldan sağa. $\exists x \, \varphi$ cümlesi $T^{*}$ içindedir. Tanık aksiyomu $\varphi[c/x] \in T^{*}$ sonucunu verir. Tümevarım hipotezi $\mathfrak{A} \models \varphi[c/x]$ sonucunu verir. Yerine koyma lemması $[c]$ elemanının $\varphi$'yi sağladığını verir, yani $\mathfrak{A} \models \exists x \, \varphi$. Sağdan sola dönüş yolu, tanık aksiyomu yerine ${\exists}\mathrm{I}$ kuralını kullanır.
:::

## Teorem

::: theorem thm:henk-model-existence (Model varlığı)
$\mathcal{L}$ sayılabilir bir dil olsun. $\mathcal{L}$ dilindeki her tutarlı teorinin bir modeli vardır.
:::

::: proof
$T$ tutarlı olsun. @thm:henk-lindenbaum gereğince, $\mathcal{L}^{+}$ dilinde maksimal tutarlı bir $T^{*}$ Henkin teorisi için $T \subseteq T^{*}$ olur. $\mathcal{L}^{+}$ dilinin sabit sembolleri vardır, örneğin $\exists x \, (x = x)$ cümlesinin tanığı. $\mathfrak{A}$, $T^{*}$ teorisinin terim modeli olsun. @thm:henk-truth-lemma gereğince her $\sigma \in T^{*}$ için, özellikle her $\sigma \in T$ için $\mathfrak{A} \models \sigma$ olur. $\mathfrak{A}$, $\mathcal{L}^{+}$ için bir yapıdır. Onun $\mathcal{L}$ diline $\mathfrak{A}_0$ indirgemesi tanıkları unutur (@sec:fol-structures). $\mathcal{L}$ dilinin bir formülü için sağlama maddeleri yalnızca $\mathcal{L}$ dilinin sembollerini kullanır. Bu yüzden formüller üzerinde tümevarımla, $\mathfrak{A}_0$ ve $\mathfrak{A}$ yapıları her atama altında $\mathcal{L}$ dilinin aynı formüllerini sağlar. Böylece $\mathfrak{A}_0$, $T$ teorisinin bir modelidir.
:::

Bu teoreme **model varlığı teoremi** (model existence theorem) denir: tutarlı bir teorinin bir modeli vardır. Bu, @sec:henk-statement kısmındaki (B) biçimidir ve (A) biçimi orada gösterildiği gibi ondan çıkar.

::: theorem thm:henk-completeness (Gödel'in tamlık teoremi)
$\mathcal{L}$ sayılabilir bir dil, $T$ bu dilde bir teori ve $\varphi$ bu dilin bir formülü olsun. $T \models \varphi$ ise $T \vdash \varphi$ olur.
:::

::: proof
Bir $\varphi$ cümlesi için $T \nvdash \varphi$ olduğunu varsayalım. O zaman $T \cup \{\neg \varphi\}$ tutarlıdır ve @thm:henk-model-existence gereğince bir $\mathfrak{B}$ modeli vardır. O zaman $\mathfrak{B} \models T$ ve $\mathfrak{B} \not\models \varphi$, yani $T \not\models \varphi$. Serbest değişkenli bir formül için, @sec:henk-statement kısmındaki gibi onun evrensel kapanışını kullanın.
:::

Bu teoreme **Gödel'in tamlık teoremi** (Gödel's completeness theorem) denir. Sağlamlıkla birlikte, @cor:psc-strong-completeness sonucunun birinci mertebeden biçimi olan bir sonraki sonucu verir.

::: corollary cor:henk-strong-completeness (Sağlamlık ve tamlık)
$\mathcal{L}$ sayılabilir olsun. Her $T$ teorisi ve $\mathcal{L}$ dilinin her $\varphi$ formülü için $T \vdash \varphi$ ancak ve ancak $T \models \varphi$ ise doğrudur. Bir teori ancak ve ancak bir modeli varsa tutarlıdır. Özel olarak $\vdash \varphi$ ancak ve ancak $\varphi$ geçerliyse doğrudur.
:::

::: proof
İlk önerme, @thm:fnd-soundness ile @thm:henk-completeness teoremlerinden çıkar. İkincisi, @cor:fnd-consistent-if-model ile @thm:henk-model-existence teoreminden çıkar. Son önerme $T = \varnothing$ durumudur.
:::

$T \models \varphi$ bağıntısı, her büyüklükteki bütün yapılar hakkında konuşur ve hepsine bakmanın bir yolu yoktur. $T \vdash \varphi$ bağıntısı ise sembollerden oluşan sonlu ağaçlar hakkında konuşur. Sonuç, iki bağıntının aynı olduğunu söyler. Bu yüzden anlamsal sonuçla ilgili her olgunun, yazılabilen ve Bölüm 6'daki denetleyici gibi bir program tarafından denetlenebilen bir ispatı vardır.

## Modelin büyüklüğü

İspat bir modelden fazlasını verir. Sembollerden kurulmuş bir model verir ve sembollerin sayısı onun büyüklüğünü sınırlar.

::: corollary cor:henk-countable-model (Sayılabilir modeller)
$\mathcal{L}$ sayılabilir olsun. $\mathcal{L}$ dilindeki her tutarlı teorinin, evreni sayılabilir olan bir modeli vardır.
:::

::: proof
@thm:henk-model-existence teoreminin ispatındaki $\mathfrak{A}_0$ modelinin evreni, $\mathcal{L}^{+}$ dilinin kapalı terimleri kümesinin bölüm kümesidir. Kapalı terimler $\mathcal{L}^{+}$ dilinin sembollerinden oluşan dizgilerdir, bu yüzden @lem:henk-formulas-countable lemmasının ispatı gereğince sayılabilir bir küme oluştururlar. $t \mapsto [t]$ dönüşümü evrene örtendir, bu yüzden @cor:card-image-countable gereğince evren sayılabilirdir.
:::

Bu sonuçtan şaşırtıcı bir şey çıkar. $\mathfrak{R}$, sıralamasıyla birlikte gerçek sayılar cismi olsun ve dil $\{0, 1, +, \cdot, <\}$ olsun. $T$ de $\mathfrak{R}$'de doğru olan bütün cümlelerin kümesi olsun. O zaman $T$ tutarlıdır, çünkü bir modeli vardır ve dolayısıyla evreni sayılabilir bir modeli vardır. Bu model, $\mathbb{R}$'nin sağladığı her birinci mertebeden cümleyi sağlar ama $\mathbb{R}$ değildir, çünkü $\mathbb{R}$ sayılamazdır (F1, Bölüm 10). Yani $\mathbb{R}$'de doğru olan birinci mertebeden cümleler $\mathbb{R}$'yi izomorfizma farkıyla belirlemez: başka büyüklükte bir yapı hepsini sağlar. Bölüm 8 bunu Löwenheim ve Skolem teoremi olarak geliştirir.

Model sonlu da olabilir. $T = \{\forall x \, \forall y \, (x = y)\}$ için her modelin tek bir elemanı vardır ve terim modelinin tek bir sınıfı vardır. Yalnızca sonsuz modelleri olan bir teori için sonuç, sayılabilir sonsuz bir model verir.

::: check chk:henk-completeness
1. @thm:henk-truth-lemma teoreminin ispatında $\forall x \, \varphi$ durumu, @prop:henk-maximal-properties önermesinin 8. maddesini kullanır. 8. madde kendi ispatında hangi maddeyi kullanır?
2. $T$, sabit sembolü olmayan sayılabilir bir dilde tutarlı olsun. @thm:henk-model-existence teoreminin ispatı kapalı terimleri nereden alır?
3. Sayılabilir bir dilin bir $\sigma$ cümlesi her sayılabilir yapıda doğru olsun. @cor:henk-countable-model sonucunu kullanarak $\sigma$'nın geçerli olduğunu gösterin.
:::
