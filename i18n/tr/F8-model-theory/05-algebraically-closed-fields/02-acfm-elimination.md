---
title: "Eleme"
source: content/F8-model-theory/05-algebraically-closed-fields/02-acfm-elimination.md
source_hash: "4fe7d52e"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu kısım, $\operatorname{ACF}$ teorisinde niceleyici eleme olduğunu ispatlar. Aynı ispat bütün karakteristikleri kapsar. Araç, Bölüm 4'teki testtir; cebir ise cebirsel kapanışın tekliğidir.

## Teorem

::: theorem thm:acfm-elimination (Cebirsel kapalı cisimler için eleme)
$\operatorname{ACF}$ teorisinde niceleyici eleme vardır. Yani her $\varphi(x)$ $\mathcal{L}_{\mathrm{ring}}$-formülü için $\operatorname{ACF} \models \forall x \, (\varphi(x) \leftrightarrow \theta(x))$ olacak biçimde niceleyicisiz bir $\theta(x)$ formülü vardır.
:::

@thm:qelm-test teoreminin 2. koşulunu kullanırız. $\mathfrak{M}$ ile $\mathfrak{N}$, ortak bir $\mathfrak{A}$ alt yapısı olan cebirsel kapalı cisimler olsun. $\varphi(x, a)$, bir $x$ değişkenindeki literallerin, $A$ içinde bir $a$ sıralısıyla yazılan bir tümel evetlemesi olsun. $M$ içindeki bir çözümün $N$ içinde bir çözüm verdiğini göstermeliyiz. Dilde $0$ ve $1$ sabitleri vardır, dolayısıyla $A$ boş değildir ve $A$ bir tamlık bölgesidir.

Karakteristiği $A$ tamlık bölgesi zaten belirler. $\chi_n$ cümlesinin niceleyicisi yoktur, dolayısıyla doğruluk değeri $\mathfrak{A}$, $\mathfrak{M}$ ve $\mathfrak{N}$ içinde aynıdır (@prop:fol-substructure-qf). Demek ki $\operatorname{ACF}$ karakteristiğe karar vermediği hâlde $M$ ile $N$'nin karakteristiği aynıdır.

Bölüm 4'ün @thm:qelm-test teoreminden sonra belirttiği gibi, $M$ ile $N$ daha büyük yapının $A$ üzerinde birer kopyasını içeriyorsa $\mathfrak{A}$'yı büyütebiliriz. @fig:acfm-test içindeki resmin gösterdiği gibi onu iki kez büyütürüz.

::: figure fig:acfm-test {fig=f8-acfm-test width=0.95}
Testin iki cismi. Her biri $A$ tamlık bölgesini, onun $k$ kesirler cismini ve $k$'nin $C$ cebirsel kapanışını içerir; $C$'nin iki kopyası özdeşleştirilmiştir. Aşikâr olmayan bir denklemin bir $b$ çözümü $C$ içindedir. Hiç denklemi olmayan bir sistemin bir çözümü $C$'nin dışında olabilir ve o zaman $N$ içinde başka bir çözüm vardır. Resim büyüklükleri göstermez: $M$ ile $N$ herhangi bir sonsuz büyüklükte olabilir.
:::

::: lemma lem:acfm-common-closure (Ortak bir cebirsel kapalı alt cisim)
$M$ ile $N$, ortak bir $A$ alt halkası olan cebirsel kapalı cisimler olsun. O zaman $M$'nin bir $C$ alt cismi ve $c \in A$ için $\tau(c) = c$ olan bir $\tau \colon C \to N$ gömmesi vardır; öyle ki $C$ cebirsel kapalıdır ve $M$'nin $A$ üzerinde cebirsel olan her elemanı $C$ içindedir.
:::

::: proof
$k_M$, $u, v \in A$ ve $v \neq 0$ olmak üzere $M$ içindeki $u / v$ oranlarının kümesi, $k_N$ de $N$ içindeki aynı küme olsun. @cor:idom-smallest-field gereğince ikisi de alt cisimdir ve @thm:idom-universal teoreminin $\operatorname{Frac} A \to k_M$ ile $\operatorname{Frac} A \to k_N$ dönüşümleri birer izomorfizmadır. Demek ki $\sigma(u / v) = u / v$ olan bir $\sigma \colon k_M \to k_N$ izomorfizması vardır.

$C$, $M$'nin $k_M$ üzerinde cebirsel olan elemanlarının kümesi, $C'$ de $N$ içinde $k_N$ üzerindeki aynı küme olsun. @prop:aclo-qbar-closed gereğince ikisi de cebirsel kapalı cisimdir. Demek ki $C$, $k_M$'nin, $C'$ ise $k_N$'nin bir cebirsel kapanışıdır. @thm:aclo-uniqueness gereğince $\sigma$ izomorfizması bir $\tau \colon C \to C'$ izomorfizmasına genişler. $M$'nin $A$ üzerinde cebirsel olan bir elemanı $k_M$ üzerinde de cebirseldir, dolayısıyla $C$ içindedir.
:::

::: proof (@thm:acfm-elimination teoreminin ispatı)
Lemma gereğince $C'$'nün elemanlarını yeniden adlandırabilir ve $C$'nin hem $M$'nin hem de $N$'nin $A$'yı içeren bir alt cismi olduğunu varsayabiliriz. $\varphi(x, a)$'nın her literali, $g \in A[x]$ olmak üzere $g(x) = 0$'a ya da $g(x) \neq 0$'a denktir. $g$'nin sıfır polinomu olduğu denklemleri atarız, çünkü bunlar her $x$ için geçerlidir. $b \in M$ bir çözüm olsun.

*1. durum: geriye en az bir $g(x) = 0$ denklemi kalır.* O zaman $g$, katsayıları $A$ içinde olan, sıfırdan farklı bir polinomdur ve $g(b) = 0$'dır. Demek ki $b$, $A$ üzerinde cebirseldir ve $b \in C$'dir. Parametreleri $C$ içinde olan bir literaller tümel evetlemesinin doğruluk değeri $C$, $M$ ve $N$ içinde aynıdır. Demek ki $b$, $N$ içinde bir çözümdür.

*2. durum: geriye yalnızca $g_1(x) \neq 0, \dots, g_s(x) \neq 0$ koşulları kalır.* $g_j(b) \neq 0$ olduğundan hiçbir $g_j$ sıfır polinomu değildir. Sıfırdan farklı bir polinomun $N$ tamlık bölgesinde sonlu sayıda kökü vardır (@prop:idom-roots). $N$ cismi sonsuzdur, çünkü sonlu bir $\{c_1, \dots, c_n\}$ cismi cebirsel kapalı değildir: $(x - c_1) \cdots (x - c_n) + 1$'in kökü yoktur. Demek ki $N$'nin, hiçbir $g_j$'nin kökü olmayan bir elemanı vardır ve bu eleman $N$ içinde bir çözümdür.

O hâlde @thm:qelm-test teoreminin 2. koşulu sağlanır ve $\operatorname{ACF}$'de niceleyici eleme vardır.
:::

İspat, $N$'nin bir elemanter genişlemesine gerek duymaz. Hiç literal yoksa 2. durum $s = 0$ ile uygulanır.

::: example ex:acfm-small-eliminations (Üç eleme)
Her cebirsel kapalı cisimde şu denklikler bütün $a, b, c, d$ için geçerlidir.

1. $\exists x \, (a x = 1)$, $a \neq 0$'a denktir.
2. $\exists x \, (x^2 = a)$, $0 = 0$'a denktir.
3. $\exists x \, (x^2 + ax + b = 0 \wedge x^2 + cx + d = 0)$, @prop:acfm-common-root gereğince $R(a, b, c, d) = 0$'a denktir.

Birincisi her cisimde geçerlidir. İkincisi $\mathbb{R}$ içinde $a = -1$ için, $\mathbb{F}_3$ içinde ise $a = 2$ için geçerli değildir.
:::

## Sonuçlar

::: corollary cor:acfm-complete (Tamlık ve model tamlık)
1. $p = 0$ ve her $p$ asalı için $\operatorname{ACF}_p$ teorisinde niceleyici eleme vardır ve teori tamdır.
2. $\operatorname{ACF}$ teorisi model tamdır. $K \subseteq L$ cebirsel kapalı cisimler ise $K \preccurlyeq L$ olur.
3. $\operatorname{ACF}$, cisimler teorisinin bir model eşlikçisidir. Bir cisim, ancak ve ancak cebirsel kapalı ise cisimler teorisi için varlıksal kapalıdır.
:::

::: proof
1. $\operatorname{ACF}_p$'nin bir modeli $\operatorname{ACF}$'nin de modelidir. Demek ki @thm:acfm-elimination teoreminin her denkliği $\operatorname{ACF}_p$'ye göre de geçerlidir ve $\operatorname{ACF}_p$'de niceleyici eleme vardır. Bu teorinin bir modeli vardır: $\mathbb{F}_p$'nin ya da $\mathbb{Q}$'nun bir cebirsel kapanışı (@thm:aclo-existence). Bir $p$ asalı için $\mathbb{F}_p$ cismi, karakteristiği $p$ olan her cisme gömülür. $p = 0$ için $\mathbb{Z}$ halkası, bir $\mathcal{L}_{\mathrm{ring}}$-yapısı olarak, karakteristiği $0$ olan her cisme gömülür. Demek ki @prop:qelm-complete önermesinin 1. maddesi gereğince $\operatorname{ACF}_p$ tamdır.

2. Bu, @def:qelm-model-complete ile birlikte @prop:qelm-elementary önermesinin 2. maddesidir.

3. @def:qelm-model-companion tanımını kontrol ederiz. $\operatorname{ACF}$, 2. madde gereğince model tamdır. Her cisim cebirsel kapalı bir cismin içindedir (@thm:aclo-existence). Her cebirsel kapalı cisim bir cisimdir. Cisimler teorisi, aksiyomları $\forall\exists$-cümleleri olduğundan tümevarımsaldır (@def:cpct-inductive-theory). Demek ki @thm:qelm-companion teoreminin 2. maddesi gereğince $\operatorname{ACF}$'nin modelleri tam olarak varlıksal kapalı cisimlerdir.
:::

1\. madde, @prop:dfn-acf-complete önermesinin ikinci bir ispatıdır. Oradaki ispat modelleri sayıyordu: aynı karakteristikte ve aynı sayılamaz büyüklükte olan iki cebirsel kapalı cismin izomorf olduğunu cebirden alıyor, sonra Vaught testini kullanıyordu. Buradaki ispat daha azını kullanır. Cebirsel kapanışın tekliğini gerektirir, aşkınlık tabanlarını ise hiç gerektirmez.

3\. madde, Bölüm 4'teki, varlıksal kapalıdan cebirsel kapalıya giden yönü ispatlayan @exr:qelm-fields alıştırmasını tamamlar. Sözle: katsayıları cebirsel kapalı bir $K$ cisminde olan polinom denklemlerinden ve “eşit değildir” koşullarından oluşan bir sistemin daha büyük bir cisimde çözümü varsa $K$ içinde de çözümü vardır. Kısım 5.4 bunu kullanır.

::: pitfall pit:acfm-not-complete (Tamlık olmadan eleme)
Niceleyici eleme bulunan bir teori tam olmayabilir. $\operatorname{ACF}$ için bir $\sigma$ cümlesi niceleyicisiz bir cümleye denktir. Böyle bir cümle, kapalı terimler arasındaki eşitliklerden kurulur ve bunlar $n$ ve $m$ tam sayıları için $n \cdot 1 = m \cdot 1$ der. Demek ki $\sigma$, $\chi_n$ cümlelerinin bir Boole bileşimine denktir. Doğruluğu karakteristiğe ve yalnızca ona bağlıdır.
:::

::: check chk:acfm-elimination
1. İspatta 1. durumda neden $b \in C$'dir? $C$'nin hangi özelliğini kullanıyorsunuz?
2. $\operatorname{ACF}$ içinde $\exists x \, (x^2 = a \wedge x \neq 0)$'a denk olan niceleyicisiz bir formül bulun.
3. $\overline{\mathbb{Q}}$, $\mathbb{C}$'nin bir elemanter alt yapısı mıdır? $\mathbb{Q}$ öyle midir?
:::
