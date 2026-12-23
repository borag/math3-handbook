---
title: "Has ama projektif değil"
source: content/G13-schemes/07-proj/08-prj-chow.md
source_hash: "624bc1ef"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kuazi projektif morfizmalar

Bir cisim üzerinde sonlu tipli bir afin şema genelde projektif değildir, ama projektif bir şemanın açık bir parçasıdır.

::: definition def:prj-quasi-projective (Kuazi projektif morfizma) {lean="none: the definition uses projective morphisms, which this library has not stated yet"}
Bir $X \to S$ morfizması, bir $n \ge 0$ için, kuazi kompakt bir $X \to \mathbb{P}^n_S$ daldırması ile izdüşümün bileşkesi ise bir **kuazi projektif morfizma**dır (quasi-projective morphism).
:::

$S$ yerel Noether ise $\mathbb{P}^n_S$ de öyledir ve ona giden her daldırma kuazi kompakttır. Genelde koşul gereklidir: onunla bir kuazi projektif morfizma ayrılmış ve sonlu tiplidir. Bir $\operatorname{Spec} A[t_1, \dots, t_n]/J$ şeması, $\mathbb{A}^n_A = D_+(x_0) \subseteq \mathbb{P}^n_A$ ile, $A$ üzerinde kuazi projektiftir.

::: proposition prop:prj-quasi-proper (Kuazi projektif ve has) {lean="none: the statement uses quasi-projective morphisms, which this library has not stated yet"}
Bir $X \to S$ morfizması, ancak ve ancak kuazi projektif ve has ise projektiftir.
:::

::: proof
Bir projektif morfizma @thm:prj-projective-proper gereğince hastır ve kapalı daldırmalar kuazi kompakttır. Tersine $X$, $S$ üzerinde has olmak üzere, $i : X \to \mathbb{P}^n_S$, $S$ üzerinde bir daldırma olsun. $\mathbb{P}^n_S$, $S$ üzerinde ayrılmış olduğundan $i$ morfizması hastır (@prop:vlc-proper-rules), dolayısıyla $i(X)$ kapalıdır. Tanım gereğince $i$, bir $U$ açık kümesine bir kapalı daldırma ve ardından $U$'nun kapsamasıdır. $U$ ve $\mathbb{P}^n_S \setminus i(X)$ kümeleri bir açık örtü oluşturur ve $i$, ikisinin üzerinde de bir kapalı daldırmadır. Demek ki $i$ bir kapalı daldırmadır.
:::

## Chow lemması

Her has morfizma projektif midir? Hayır, ama $X$'te, iç noktası olmayan kapalı bir küme üzerindeki bir değişiklikten sonra cevap evettir. Bu, **Chow lemması**dır (Chow's lemma).

::: theorem thm:prj-chow (Chow lemması) {lean="none: stated here, not proved"}
$S$ bir Noether şeması ve $X \to S$ sonlu tipli, ayrılmış bir morfizma olsun. O zaman $S$ üzerinde kuazi projektif bir $X'$ şeması, has ve örten bir $\pi : X' \to X$ $S$-morfizması ve $\pi^{-1}(U) \cong U$ olan yoğun bir açık $U \subseteq X$ vardır. $X$, $S$ üzerinde has ise $X'$, $S$ üzerinde projektiftir.
:::

Genel durumu ispatlamıyoruz, bkz. [@grothendieck1961a, Teorem 5.6.1] ve [@stacksproject2026, Etiket 0200]. Son cümle @prop:prj-quasi-proper gereğince ötekilerden çıkar, çünkü o zaman $X' \to X \to S$ hastır. @exr:prj-chow, $X$ bir tamlık şeması iken ispatı verir. Fikir, $X$'i $S$ üzerinde kuazi projektif olan sonlu sayıda açık kümeyle örtmek, bunların kesişimini projektif uzayların çarpımına gömmek ve kapanışı almaktır. Lemmanın kullanımı hep aynıdır: bir ifadeyi projektif morfizmalar için koordinatlarla ispatlayın, sonra onu $\pi$ boyunca $X$'e taşıyın.

## Hironaka'nın örneği

::: example ex:prj-hironaka (Projektif olmayan bir has şema)
$k$ cebirsel kapalı ve $P = \mathbb{P}^3_k$ olsun. $P$'de, tam olarak iki $p_1$ ve $p_2$ noktasında, orada farklı teğet doğrularıyla, kesişen iki pürüzsüz $C_1$ ve $C_2$ koniğini alın.

*Kuruluş.* $P \setminus \{p_2\}$ üzerinde önce $C_1$'i, sonra $C_2$'nin öz dönüşüğünü patlatırız. $P \setminus \{p_1\}$ üzerinde önce $C_2$'yi, sonra $C_1$'in öz dönüşüğünü patlatırız. $P \setminus \{p_1, p_2\}$ üzerinde eğriler ayrıktır ve sıranın etkisi yoktur. Demek ki iki parça, $P$ üzerindeki bir $X$ şemasına yapışır. $X$, $P$ üzerinde hastır, çünkü bu $P$ üzerinde yereldir (@prop:vlc-proper-rules) ve sonlu üreteçli ideallerin patlatmaları hastır. Demek ki $X$, $k$ üzerinde hastır.

*Eğriler.* $X$'in, $C_i$'nin genel bir noktası üzerindeki lifi bir $L_i$ projektif doğrusudur. $p_1$ üzerinde $C_1$ üzerindeki yüzey önce gelir ve sonra $C_2$'yi patlatmak onun lifinin yalnız bir noktasını değiştirir. Demek ki $C_1$'in bir noktası $p_1$'e hareket ederse $L_1$ doğrusu, bir $M_1$ doğrusu ile $L_2$ ailesinin bir doğrusunun birleşimine hareket eder. $p_2$ üzerinde roller değişir ve $L_2$, bir $M_2$ doğrusu ile $L_1$ ailesinin bir doğrusunun birleşimine hareket eder (@fig:prj-hironaka).

*Çelişki.* $X$'in bir $\mathbb{P}^N_k$'nin kapalı alt şeması olduğunu varsayın. O zaman $X$'teki her eğrinin bir derecesi, pozitif bir tam sayı, vardır. Derece böyle bir ailede değişmez, dolayısıyla
$$ \deg L_1 = \deg M_1 + \deg L_2 , \qquad \deg L_2 = \deg M_2 + \deg L_1 . $$ {#eq:prj-hironaka}
Toplam $\deg M_1 + \deg M_2 = 0$ verir ve bu mümkün değildir.
:::

::: figure fig:prj-hironaka {fig=g13-prj-hironaka width=0.95}
Solda: $\mathbb{P}^3$'teki $C_1$ ve $C_2$ eğrileri, her noktada patlatmaların sırasıyla. Sağda: onların üzerindeki doğrular. $p_1$'de $L_1$ doğrusu $M_1$'e ve $L_2$ ailesinin bir doğrusuna ayrılır. $p_2$'de $L_2$ doğrusu $M_2$'ye ve $L_1$ ailesinin bir doğrusuna ayrılır.
:::

Bu bir resimdir, ispat değildir. Derecenin iki ailede sabit olduğunu ispatlamadık ve $p_1$ ile $p_2$ üzerindeki lifleri hesaplamadık. Örnek Hironaka'nındır [@hironaka1962]. İki konik yerine üç doğruyla bir çeşitlemesi G7'deki @exr:vspc-hironaka alıştırmasıdır. Orada parçalar hesaplanır ve dereceler doğru demetlerinden gelir. İki konikli kuruluş [@vakil2025] kitabının düzlük üzerine bölümünde de vardır.

$X \to P$'nin, $P$'nin yeterince küçük her afin açık kümesi üzerinde projektif olduğu gösterilebilir. İspat, Bölüm 9'da gelen bol doğru demetlerini kullanır. $X \to P$ projektif olsaydı, @prop:prj-segre gereğince $X$, $k$ üzerinde projektif olurdu. Demek ki “projektif” hedef üzerinde yerel değildir, “has” ise yereldir. “Kuazi projektif” için bu, [@grothendieck1961a, Tanım 5.3.1] içinde söylenir.

::: check chk:prj-chow
1. $\mathbb{P}^1_k \setminus \{0\} \to \operatorname{Spec} k$ kuazi projektif midir? Projektif midir?
2. $X$, $k$ üzerinde has ve $U \subseteq X$, $k$ üzerinde projektif olan bir açık alt şema olsun. $X$'in bağlantılı olduğunu ve $U$'nun boş olmadığını varsayın. $U$ nedir?
3. @thm:prj-chow teoreminde, $X$, $S$ üzerinde kuazi projektif ise $X'$ olarak ne alabilirsiniz?
4. $P$'nin tamamı üzerinde önce $C_1$'i patlattığımızı varsayın. O zaman iki @eq:prj-hironaka denkleminden hangisi yanlıştır ve onun yerine ne gelir?
:::
