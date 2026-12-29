---
title: Elemanter olan gömmeler
source: content/F8-model-theory/04-quantifier-elimination/04-qelm-model-complete.md
source_hash: "8f3e75cc"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

@prop:qelm-elementary gereğince, niceleyici eleme olan bir teoride modeller arasındaki her gömme elemanterdir. Birçok sonucun yalnızca bu özelliğe ihtiyacı vardır. Bu özellik, tanımlanabilir kümeler için adların seçimine eleme kadar güçlü bağlı değildir ve kendi testi vardır.

## Model tam teoriler

::: definition def:qelm-model-complete (Model tam teori)
Bir **model tam teori** (model complete theory), $T$'nin bütün $\mathfrak{M} \subseteq \mathfrak{N}$ modelleri için $\mathfrak{M} \preccurlyeq \mathfrak{N}$ olan bir $T$ teorisidir.
:::

Demek ki sonsuz kümelerin ve uç noktasız yoğun sıralamaların teorileri model tamdır. $(\mathbb{Z}, <)$ teorisi tamdır, ama model tam değildir, çünkü $2\mathbb{Z} \subseteq \mathbb{Z}$ elemanter değildir. Model tam bir teorinin tam olması da gerekmez: Kısım 4.2'deki soruda geçen iki sabitli sonsuz kümeler bir örnektir. Ad, denk bir biçimden gelir. Bir $T$ teorisi, ancak ve ancak $T$'nin her $\mathfrak{M}$ modeli için $T \cup \operatorname{Diag}(\mathfrak{M})$, $\mathcal{L}(M)$ dilinde tam bir teoriyse model tamdır. Bu kümenin modelleri, elemanların adları farkıyla, $T$'nin $\mathfrak{M}$'yi genişleten modelleridir (@prop:mstr-diagram). Bunların hepsi, ancak ve ancak $\mathfrak{M}$'nin $T$'nin modellerine bütün genişlemeleri elemanterse $\mathcal{L}(M)$'nin $\mathfrak{M}$ ile aynı cümlelerini sağlar.

::: proposition prop:qelm-submodel (Ortak bir alt model)
$T$ model tam olsun ve $\mathfrak{A}$, $T$'nin, $T$'nin her modeline gömülebilen bir modeli olsun. O zaman $T$ tamdır.
:::

::: proof
$T$'nin her $\mathfrak{M}$ modeli $\mathfrak{A}$'nın bir kopyasını içerir ve bu kopya $T$'nin bir modelidir. Dolayısıyla kopya bir elemanter alt yapıdır ve $\mathfrak{M} \equiv \mathfrak{A}$ olur.
:::

Burada, @prop:qelm-complete önermesinden farklı olarak, $\mathfrak{A}$, $T$'nin bir modeli olmalıdır.

## Daha büyük modellerdeki çözümler

$\mathfrak{M} \subseteq \mathfrak{N}$ olsun. $\mathfrak{M}$'de doğru olan bir varlıksal formül $\mathfrak{N}$'de de doğrudur, çünkü tanıklar hâlâ oradadır. Öbür yön, daha büyük bir yapının sunduğu çözümlerin $\mathfrak{M}$'de zaten bulunup bulunmadığını sorar. Literal sistemlerine bakmak yeter.

::: definition def:qelm-existentially-closed (Varlıksal kapalı yapı)
Bir **ilkel formül** (primitive formula), $\psi$'nin literallerin bir tümel evetlemesi ve $y$'nin değişkenlerin sonlu bir sıralısı olduğu bir $\exists y \, \psi(x, y)$ formülüdür. $\mathfrak{M} \subseteq \mathfrak{N}$ olsun. Her $\varphi(x)$ ilkel formülü ve $M$ içindeki her $a$ sıralısı için $\mathfrak{N} \models \varphi(a)$ ise $\mathfrak{M} \models \varphi(a)$ oluyorsa $\mathfrak{M}$'ye $\mathfrak{N}$ *içinde varlıksal kapalı* deriz.

$T$ bir teori olsun. $T$ için bir **varlıksal kapalı yapı** (existentially closed structure) ya da $T$'nin bir *varlıksal kapalı modeli*, $T$'nin, $T$'nin her $\mathfrak{N} \supseteq \mathfrak{M}$ modeli içinde varlıksal kapalı olan bir $\mathfrak{M}$ modelidir.
:::

Her niceleyicisiz formül, literallerin tümel evetlemelerinin bir tikel evetlemesine denktir ve $\exists y$, $\vee$ üzerine dağılır. Dolayısıyla koşul o zaman bütün varlıksal formüller için geçerlidir. Cisimler için bir ilkel formül, parametreli polinom denklemlerinin ve “eşit değildir” koşullarının sonlu bir sistemidir. $\mathbb{Q}$ cismi, $\exists y \, (y^2 = 2)$ nedeniyle, $\mathbb{R}$ içinde varlıksal kapalı değildir. $(\mathbb{Q}, <)$ sıralaması $(\mathbb{R}, <)$ içinde varlıksal kapalıdır. Varlıksal kapalı kümeler sonsuz kümelerdir: $n$ elemanlı bir küme için “$n + 1$ farklı eleman vardır” ilkel formülü o kümede yanlış, daha büyük bir kümede doğrudur.

::: lemma lem:qelm-ec-sandwich (Varlıksal kapalı, arada kalmış demektir)
$\mathfrak{M} \subseteq \mathfrak{N}$ olsun. $\mathfrak{M}$, ancak ve ancak $\mathfrak{M}^*$'ın $M$ dışındaki elemanlarının adları farkıyla $\mathfrak{M} \subseteq \mathfrak{N} \subseteq \mathfrak{M}^*$ olan, $\mathfrak{M}$'nin bir $\mathfrak{M}^*$ elemanter genişlemesi varsa $\mathfrak{N}$ içinde varlıksal kapalıdır.
:::

::: proof
$\mathfrak{N} \subseteq \mathfrak{M}^*$ ve $\mathfrak{M} \preccurlyeq \mathfrak{M}^*$ olsun. $a$, $M$ içinde olmak üzere, $\mathfrak{N}$'de doğru olan bir $\varphi(a)$ ilkel formülü $\mathfrak{M}^*$'da doğrudur, dolayısıyla $\mathfrak{M}$'de doğrudur.

Tersine, $\mathfrak{M}$, $\mathfrak{N}$ içinde varlıksal kapalı olsun. *Adım 1, yeni semboller:* $N$'nin her elemanı için bir sabit. *Adım 2, cümleler:* $\Sigma = \operatorname{Diag}_{\mathrm{el}}(\mathfrak{M}) \cup \operatorname{Diag}(\mathfrak{N})$; burada $M$'nin bir elemanının iki kümede de aynı adı vardır. *Adım 3, sonlu bir parça:* bunun içindeki, $\operatorname{Diag}(\mathfrak{N})$'den gelen cümlelerin, $M$ içindeki bir $a$ sıralısı ve $N \setminus M$'nin farklı elemanlarından oluşan bir $b$ sıralısıyla, literallerden oluşan bir $\psi(a, b)$ tümel evetlemesi vardır. *Adım 4, sonlu parçanın bir modeli:* $\mathfrak{N} \models \exists y \, \psi(a, y)$ olur, dolayısıyla $M$ içindeki bir $b'$ sıralısı için $\mathfrak{M} \models \psi(a, b')$ olur. $b$'nin sabitlerinin değerleri $b'$ olsun. O zaman $\mathfrak{M}$ sonlu parçayı sağlar.

Kompaktlık gereğince $\Sigma$'nın bir modeli vardır. $\mathfrak{N}$ için @prop:mstr-diagram gereğince onu $\mathfrak{N}$'nin, her sabitin kendi elemanını adlandırdığı bir $\mathfrak{M}^*$ genişlemesi olarak alabiliriz. $\mathfrak{M}$'nin elemanter diyagramı onda doğrudur, dolayısıyla $\mathfrak{M} \preccurlyeq \mathfrak{M}^*$ olur.
:::

## Robinson testi

::: theorem thm:qelm-robinson-test (Robinson testi)
Bir $T$ $\mathcal{L}$-teorisi için aşağıdakiler denktir.

1. $T$ model tamdır.
2. $\mathfrak{M} \subseteq \mathfrak{N}$, $T$'nin modelleriyse $\mathfrak{M}$, $\mathfrak{N}$ içinde varlıksal kapalıdır.
3. Her $\varphi(x)$ $\mathcal{L}$-formülü, $T$ modülünde bir $\psi(x)$ evrensel formülüne denktir.
4. Her $\varphi(x)$ $\mathcal{L}$-formülü, $T$ modülünde bir $\psi(x)$ varlıksal formülüne denktir.
:::

::: proof
*1'den 3'e.* $\varphi(x)$ bir formül olsun. $\mathfrak{M} \subseteq \mathfrak{N}$, $T$'nin modelleriyse ve $a$, $M$ içinde olmak üzere $\mathfrak{N} \models \varphi(a)$ ise $\mathfrak{M} \models \varphi(a)$ olur, çünkü $\mathfrak{M} \preccurlyeq \mathfrak{N}$'dir. @thm:cpct-los-tarski teoreminin 2. maddesi gereğince $\varphi$, $T$ modülünde bir evrensel formüle denktir.

*3 ile 4 arasında.* Bir evrensel formülün değillemesi bir varlıksal formüle denktir. Bu yüzden 3'ü ya da 4'ü $\neg \varphi$'ye uygulayın.

*3 ve 4'ten 2'ye.* $M$ içindeki bir sıralı için $\mathfrak{N}$'de doğru olan bir evrensel formül $\mathfrak{M}$'de de doğrudur. 3 gereğince bu bütün formüller için, dolayısıyla ilkel olanlar için geçerlidir.

*2'den 1'e.* $\mathfrak{M} \subseteq \mathfrak{N}$, $T$'nin modelleri olsun. Şu zinciri kurarız:
$$ \mathfrak{M} = \mathfrak{M}_0 \subseteq \mathfrak{N}_0 \subseteq \mathfrak{M}_1 \subseteq \mathfrak{N}_1 \subseteq \mathfrak{M}_2 \subseteq \cdots $$
Burada $\mathfrak{N}_0 = \mathfrak{N}$'dir ve her $i$ için $\mathfrak{M}_i \preccurlyeq \mathfrak{M}_{i + 1}$ ve $\mathfrak{N}_i \preccurlyeq \mathfrak{N}_{i + 1}$ olur. O zaman bütün üyeler $T$'nin modelleridir. $\mathfrak{M}_i \subseteq \mathfrak{N}_i$ elimizde olsun. 2 gereğince $\mathfrak{M}_i$, $\mathfrak{N}_i$ içinde varlıksal kapalıdır. Dolayısıyla @lem:qelm-ec-sandwich, $\mathfrak{N}_i \subseteq \mathfrak{M}_{i + 1}$ ve $\mathfrak{M}_i \preccurlyeq \mathfrak{M}_{i + 1}$ olan bir $\mathfrak{M}_{i + 1}$ verir. Şimdi $\mathfrak{N}_i \subseteq \mathfrak{M}_{i + 1}$, $T$'nin modelleridir ve aynı argüman $\mathfrak{N}_{i + 1}$'i verir.

$\mathfrak{K}$ zincirin birleşimi olsun. $\mathfrak{K}$, $\mathfrak{M}_i$'lerin elemanter zincirinin birleşimidir, $\mathfrak{N}_i$'lerin elemanter zincirinin de birleşimidir. @thm:mstr-elementary-chain gereğince $\mathfrak{M} \preccurlyeq \mathfrak{K}$ ve $\mathfrak{N} \preccurlyeq \mathfrak{K}$ olur. $\mathfrak{M} \subseteq \mathfrak{N}$ olduğundan $\mathfrak{M} \preccurlyeq \mathfrak{N}$ elde ederiz (@prop:lsk-elementary-chain).
:::

@fig:qelm-robinson, 2'den 1'e adımını gösterir.

::: figure fig:qelm-robinson {fig=f8-qelm-robinson width=0.95}
İspattaki iki zincir. Kapsamaların zikzağı iki satırı birleştirir. Her satırda bir yapı, bir sonrakinin elemanter alt yapısıdır. İki satırın birleşimi aynı $\mathfrak{K}$ yapısıdır. Resim sonsuz zincirlerin ilk üyelerini gösterir.
:::

2\. koşul yalnızca ilkel formüllerden söz eder ve zikzak onu bütün formüllere taşır. Teoremi @thm:qelm-test ile karşılaştırın. Eleme için iki model her ortak alt yapı üzerinde uyuşmalıdır. Model tamlık için, kendisi de bir model olan bir ortak parça üzerinde uyuşmalıdırlar.

## Varlıksal olan tanımlar

Bir teoride, bazı yüklemler ekledikten sonra niceleyici eleme olduğunu varsayalım. Bu yüklemleri yeniden atabilir miyiz? Genel olarak eleme kaybolur. Model tamlık kalabilir.

::: proposition prop:qelm-drop-names (Adları atmak)
$\mathcal{L}'$, daha çok yüklemle $\mathcal{L}$ olsun. $T$ bir $\mathcal{L}$-teorisi olsun ve $T'$, her yeni $R$ yüklemi için, bir $\rho_R$ $\mathcal{L}$-formülüyle $\forall x \, (R(x) \leftrightarrow \rho_R(x))$ aksiyomu eklenmiş $T$ olsun. $\rho_R$ ve $\neg \rho_R$'nin ikisinin de $T$ modülünde varlıksal $\mathcal{L}$-formüllerine denk olduğunu varsayalım. $T'$ model tamsa $T$ de model tamdır.
:::

::: proof
$\mathfrak{M} \subseteq \mathfrak{N}$, $T$'nin modelleri ve $a$, $M$ içinde bir sıralı olsun. Varlıksal formüller $\mathfrak{M}$'den $\mathfrak{N}$'ye geçer. Dolayısıyla $\mathfrak{M} \models \rho_R(a)$ ise $\mathfrak{N} \models \rho_R(a)$ olur ve aynısı $\neg \rho_R$ için de geçerlidir. Demek ki $\mathfrak{M}$ ve $\mathfrak{N}$'nin $T'$'nin modellerine zenginleştirmelerinden birincisi yine ikincisinin alt yapısıdır. $T'$ model tam olduğundan içerme dönüşümü $\mathcal{L}'$ için, dolayısıyla $\mathcal{L}$ için elemanterdir.
:::

::: example ex:qelm-real-field (Sıralamasız gerçek sayılar cismi)
$\mathbb{R}$ cisminde $x \leq y$ bağıntısı $\exists z \, (y = x + z^2)$'ye, değillemesi $\exists z \, (z \neq 0 \wedge x = y + z^2)$'ye denktir. İki formül de varlıksaldır. Bölüm 6, sıralı $\mathbb{R}$ cisminin teorisinde niceleyici eleme olduğunu ispatlar. Bunu oradan alırsak, önerme gereğince $\mathbb{R}$ cisminin teorisi model tamdır. Kısım 4.1'in yarım doğruyla gösterdiği gibi bu teoride niceleyici eleme yoktur. İspatı bu bölümde olan bir örnek için @ex:qelm-integers-without-names örneğine bakın.
:::

::: check chk:qelm-model-complete

1. $([0, 1], <)$ sıralamasının teorisi model tam mıdır? $[0, 1] \subseteq [0, 2]$'ye bakın.
2. $T$ model tam ve $\mathfrak{M}$, $T$'nin bir modeli olsun. $\mathfrak{M}$'nin, $T$'nin onu içeren her modeli içinde varlıksal kapalı olduğunu gösterin.
3. $\mathbb{Z}$ grubu $\mathbb{Q}$ grubu içinde varlıksal kapalı mıdır?
:::
