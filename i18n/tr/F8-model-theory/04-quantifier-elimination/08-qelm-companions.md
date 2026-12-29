---
title: Bir teorinin üstündeki en iyi teori
source: content/F8-model-theory/04-quantifier-elimination/08-qelm-companions.md
source_hash: "14647175"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Varlıksal kapalı doğrusal sıralamalar $\operatorname{DLO}$'nun modelleridir. Demek ki bu durumda “olabilecek bütün çözümler vardır” özelliği birinci mertebeden aksiyomlarla yazılabilir. Bu ne zaman mümkündür ve ne kazanırız?

## Eşlikçiler

::: definition def:qelm-model-companion (Model eşlikçisi)
$T$ bir $\mathcal{L}$-teorisi olsun. $T$'nin bir **model eşlikçisi** (model companion), iki özelliği olan bir $T^*$ model tam $\mathcal{L}$-teorisidir. $T$'nin her modeli, $T^*$'ın bir modelinin alt yapısıdır. $T^*$'ın her modeli, $T$'nin bir modelinin alt yapısıdır.
:::

@thm:cpct-universal-part gereğince bu iki özellik, $T$ ve $T^*$'ın evrensel sonuçlarının aynı olduğunu söyler: $T_\forall = T^*_\forall$. Demek ki eşlikçi yeni bir evrensel önerme eklemez. Çözümler ekler.

::: example ex:qelm-companions (Üç eşlikçi)
1. $T_\infty$, sembolsüz dildeki boş teorinin bir model eşlikçisidir. Her küme sonsuz bir kümenin içindedir.
2. $\operatorname{DLO}$, doğrusal sıralamaların teorisinin bir model eşlikçisidir. Bir $L$ doğrusal sıralaması $L \times \mathbb{Q}$ yoğun sıralamasının içindedir ve $\operatorname{DLO}$ model tamdır.
3. $T_K$, $K$ üzerindeki bütün vektör uzaylarının teorisinin bir model eşlikçisidir.

Bölüm 5, cebirsel kapalı cisimlerin teorisinin cisimler teorisinin eşlikçisi olduğunu gösterir. Bölüm 6 aynısını gerçek kapalı cisimler ve sıralı cisimler için gösterir.
:::

::: theorem thm:qelm-companion (Eşlikçinin varlığı ve tekliği)
$T$ bir $\mathcal{L}$-teorisi olsun.

1. $T$'nin iki model eşlikçisinin modelleri aynıdır.
2. $T$ tümevarımsal olsun. $T^*$, $T$'nin bir model eşlikçisiyse $T^*$'ın modelleri tam olarak $T$'nin varlıksal kapalı modelleridir.
3. $T$ tümevarımsal olsun. Bir $T^*$ $\mathcal{L}$-cümleleri kümesinin modelleri $T$'nin varlıksal kapalı modelleriyse $T^*$, $T$'nin bir model eşlikçisidir.
:::

::: proof
Önce 2. maddeyi ispatlarız. Bu madde şu olguyu kullanır.

(∗) *$\mathfrak{M} \subseteq \mathfrak{N}$ olsun, $\mathfrak{M}$, $\mathfrak{N}$ içinde varlıksal kapalı olsun ve $\sigma$, $\mathfrak{N}$'de doğru olan bir $\forall\exists$-cümlesi olsun. O zaman $\sigma$, $\mathfrak{M}$'de doğrudur.* Gerçekten, $\sigma$, $\forall x \, \exists y \, \theta(x, y)$ olsun ve $a$, $M$ içinde bir sıralı olsun. $\exists y \, \theta(a, y)$ varlıksal formülü $\mathfrak{N}$'de doğrudur, dolayısıyla $\mathfrak{M}$'de doğrudur.

*Madde 2, $T^*$'ın modelleri $T$'nin varlıksal kapalı modelleridir.* $\mathfrak{M} \models T^*$ olsun. Önce $T$'nin herhangi bir $\mathfrak{N} \supseteq \mathfrak{M}$ modelini alır ve $\mathfrak{M}$'nin $\mathfrak{N}$ içinde varlıksal kapalı olduğunu gösteririz. $T^*$'ın bir $\mathfrak{M}' \supseteq \mathfrak{N}$ modeli vardır. $T^*$ model tam olduğundan $\mathfrak{M} \preccurlyeq \mathfrak{M}'$ olur. Dolayısıyla @lem:qelm-ec-sandwich gereğince $\mathfrak{M}$, $\mathfrak{N}$ içinde varlıksal kapalıdır. Şimdi $T$'nin $\forall\exists$-aksiyomları vardır ve $T$'nin en az bir $\mathfrak{N} \supseteq \mathfrak{M}$ modeli vardır. (∗) gereğince aksiyomlar $\mathfrak{M}$'de doğrudur. Demek ki $\mathfrak{M}$, $T$'nin bir modelidir ve varlıksal kapalıdır.

*Madde 2, karşıt.* $\mathfrak{M}$, $T$'nin varlıksal kapalı bir modeli olsun. $T^*$'ın bir $\mathfrak{M}' \supseteq \mathfrak{M}$ modeli vardır. Birinci yarı gereğince $\mathfrak{M}'$, $T$'nin bir modelidir, dolayısıyla $\mathfrak{M}$, $\mathfrak{M}'$ içinde varlıksal kapalıdır. $T^*$ teorisi, model tam olduğu için tümevarımsaldır: modellerinin bir zinciri elemanter bir zincirdir, dolayısıyla birleşimi bir modeldir ve @thm:cpct-chang-los-suszko uygulanır (@exr:qelm-inductive). (∗) gereğince $T^*$'ın $\forall\exists$-aksiyomları $\mathfrak{M}$'de doğrudur.

*Madde 1.* $T^*$, $T$'nin bir model eşlikçisi olsun. $T_\forall$'in modelleri $T$'nin modellerinin alt yapılarıdır ve bunlar $T^*$'ın modellerinin alt yapılarıdır. Demek ki $T^*$ aynı zamanda $T_\forall$'in bir model eşlikçisidir. $T_\forall$ teorisi evrenseldir, dolayısıyla tümevarımsaldır. 2. madde gereğince $T^*$'ın modelleri $T_\forall$'in varlıksal kapalı modelleridir. Bu sınıf yalnızca $T$'ye bağlıdır.

*Madde 3.* $\mathfrak{M} \subseteq \mathfrak{N}$, $T^*$'ın modelleri olsun. İkisi de $T$'nin modelidir ve $\mathfrak{M}$, $T$'nin varlıksal kapalı bir modelidir. Demek ki $\mathfrak{M}$, $\mathfrak{N}$ içinde varlıksal kapalıdır ve @thm:qelm-robinson-test gereğince $T^*$ model tamdır. $T^*$'ın her modeli $T$'nin bir modelidir. @thm:qelm-existentially-closed gereğince $T$'nin her modeli $T^*$'ın bir modelinin içindedir.
:::

Demek ki tümevarımsal bir teorinin eşlikçisi, ancak ve ancak varlıksal kapalı modellerinin sınıfının birinci mertebeden aksiyomları varsa vardır. Model eşlikçisinin tam olması gerekmez. Cisimlerinki tam değildir, çünkü karakteristik serbesttir.

## Grupların eşlikçisi yoktur

Cisimler için bir denklem sisteminin daha büyük bir cisimde ne zaman çözülebildiğini söylemek kolaydır: sistem $1 = 0$'a götürmemelidir. Gruplar için bu türden bir koşul sonsuz sayıda formül gerektirebilir ve o zaman eşlikçi yoktur.

::: theorem thm:qelm-groups (Gruplar için eşlikçi yoktur)
$\{\cdot, {}^{-1}, 1\}$ dilindeki gruplar teorisinin model eşlikçisi yoktur.
:::

::: proof
$\chi(x, y)$, $\forall z \, (zx = xz \to zy = yz)$ formülü olsun. Bu formül, $y$'nin, $x$ ile değişmeli olan her şeyle değişmeli olduğunu söyler. @exr:qelm-groups alıştırmasındaki iki olguyu kullanırız ve alıştırmanın çözümü bunları ispatlar.

1. Varlıksal kapalı bir $G$ grubunun, $\chi(a, c)$ doğru olan ve $c$'nin $a$'nın bir kuvveti olmadığı $a \neq 1$ ve $c$ elemanlarını içeren bir $G'$ elemanter genişlemesi vardır.
2. Bir $G'$ grubunda $c$, $a \neq 1$'in bir kuvveti değilse $G'$, $a$ ile değişmeli olan ve $c$ ile değişmeli olmayan bir $t$ elemanı bulunan bir $H$ grubunun alt grubudur.

$T^*$'ın bir model eşlikçisi olduğunu varsayalım. Gruplar teorisi tümevarımsaldır, dolayısıyla @thm:qelm-existentially-closed gereğince varlıksal kapalı bir $G$ modeli vardır ve @thm:qelm-companion gereğince $G$, $T^*$'ın bir modelidir. 1. olgudan $a$ ve $c$ ile $G' \succcurlyeq G$'yi alın. O zaman $G'$, $G$ ile aynı cümleleri sağladığı için $T^*$'ın bir modelidir. 2. olgudan $H \supseteq G'$'nü ve $T^*$'ın bir $K \supseteq H$ modelini alın. $T^*$ model tam olduğundan $G' \preccurlyeq K$, dolayısıyla $\chi(a, c)$, $K$'de doğrudur. Ama $t \in K$, $a$ ile değişmelidir ve $c$ ile değişmeli değildir; bu bir çelişkidir.
:::

Başarısızlığın nedeni birinci olgudur. $a \neq 1$ olan varlıksal kapalı bir grupta, ikinci olgu gereğince $\chi(a, c)$ formülü, ancak ve ancak $c$, $a$'nın bir kuvvetiyse doğrudur. “$a$'nın kuvveti” sonsuz sayıda üsten söz eder ve kompaktlık, kuvvet olmayan bir eleman ekler.

::: check chk:qelm-companions

1. İlk elemanı olan doğrusal sıralamaların teorisinin, bu eleman için bir $c$ sabiti bulunan $\{<, c\}$ dilindeki model eşlikçisini bulun.
2. $T$ model tam olsun. Onun model eşlikçisi nedir?
3. $T_\infty$, en çok $5$ elemanlı kümelerin teorisinin bir model eşlikçisi midir?
:::
