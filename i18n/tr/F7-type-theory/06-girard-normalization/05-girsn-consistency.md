---
title: "Tutarlılık"
source: content/F7-type-theory/06-girard-normalization/05-girsn-consistency.md
source_hash: "cc820e3a"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Curry-Howard eşlemesi gereğince, $\forall X.X$ tipindeki kapalı bir terim, ikinci mertebeden önerme mantığında yanlışın bir ispatıdır (@sec:sysf-logic). Bu kısımda böyle bir terimin olmadığını gösteriyoruz, sonra ispatın neye mal olduğunu soruyoruz.

## Boş tipin kapalı terimi yoktur

::: proposition prop:girsn-no-closed-normal (Kapalı normal terimler)
Normal biçimdeki her kapalı saf terim bir soyutlamadır.
:::

::: proof
Soyutlama olmayan normal biçimdeki bir terim, bir değişken ya da bir uygulamadır. Dolayısıyla terim, $k \ge 0$ olmak üzere $y\,P_1 \cdots P_k$ biçimindedir, çünkü başta duran $(\lambda z.Q)\,P_1$ uygulaması bir redeks olurdu. Baştaki $y$ değişkeni serbesttir, bu yüzden terim kapalı değildir.
:::

::: lean prop:girsn-no-closed-normal
:::

::: theorem thm:girsn-consistency (Tutarlılık)
Church ya da Curry biçimindeki F sisteminin hiçbir kapalı terimi $\forall X.X$ tipine sahip değildir. Bu nedenle ikinci mertebeden önerme mantığı $\bot$ türetmez: tutarlıdır.
:::

::: proof
$\forall X.X$ tipindeki Church biçimindeki kapalı bir terim silindiğinde, aynı tipte Curry biçimindeki kapalı bir terim elde edilir. Bu yüzden Curry biçimini ele almak yeter. $M$ kapalı olmak üzere $\vdash M : \forall X.X$ olsun. Hiç değişken olmadan uygulanan @thm:girsn-adequacy, her $\rho$ değerlemesi için $M \in [\![\forall X.X]\!]\rho$ verir ve bu küme $\mathrm{N}_0$'dır (@sec:girsn-interpretation). Dolayısıyla $M \in \mathrm{SN}$ olur ve $M$'nin hiçbir indirgemesi bir soyutlamayla bitmez. İndirgeme serbest değişken eklemediği için $M$'nin normal biçimi kapalıdır ve bir soyutlama değildir. Bu, @prop:girsn-no-closed-normal ile çelişir. İkinci mertebeden önerme mantığında hiçbir varsayım olmadan $\bot = \forall X.X$ için bir türetim olsaydı, @sec:sysf-logic gereğince bu tipte bir kapalı terim elde edilirdi.
:::

::: lean thm:girsn-consistency
:::

İspat, yeterliliği tek bir değerleme ve en küçük aday için kullanır ve hiçbir indirgeme stratejisine dayanmaz. @sec:sysf-logic normal biçimlerden giden ikinci bir yol vermişti: $\forall X.X$ tipindeki kapalı bir normal terim, $N$ tipi $X$ olan kapalı bir normal terim olmak üzere $\Lambda X.N$ olurdu ve böyle bir terim yoktur. @thm:girsn-girard ile bu yol da tamamlanır.

## İspatın neye ihtiyacı var

İkinci mertebeden aritmetik $\mathsf{PA}_2$; sayılar ve sayı kümeleri için değişkenlere, her küme için tümevarımlı Peano aritmetiği aksiyomlarına ve kavrama aksiyomlarına sahiptir. Kümeler üzerinde niceleme yapabilen her $\varphi(n)$ formülü için $\{ n \mid \varphi(n) \}$ kümesi vardır. Terimler sayılarla kodlanır, bu yüzden bir terim kümesi bir sayı kümesidir. Bir adayın tanımı $\mathsf{PA}_2$'nin bir formülüdür. Sabit bir $A$ tipi için $[\![A]\!]\rho$ kümesi kavrama aksiyomu gereğince vardır; bunu veren formül, tanımlanan kümenin de aralarında bulunduğu bütün adaylar üzerinde niceleme yapar. Sabit bir tipli $M$ terimi için yeterlilik ispatı sonlu sayıda tip kullanır ve $\mathsf{PA}_2$, $M$'nin güçlü normalleşen olduğunu ispatlar. @sec:girsn-interpretation içinde belirtildiği gibi, bütün terimler için tek biçimli ifade bütün tiplerin aynı anda yorumlanmasını gerektirir ve bu, $\mathsf{PA}_2$'nin bir formülü değildir.

Bu sınır kaldırılamaz. Girard'ın 1971 tarihli makalesi ve tezi, Gödel'in birinci mertebeden aritmetiğin T sistemindeki Dialectica yorumuna benzer biçimde, $\mathsf{PA}_2$'nin F sisteminde bir yorumunu verir. $\mathsf{PA}_2$'nin her teoremi F sisteminin terimleri hakkında bir ifade olur ve $0 = 1$ için bir ispat, normal biçimi imkânsız olan bir terim verirdi [@girard1971; @girard1972]. Bu argüman $\mathsf{PA}_2$ içinde yürütülebilir.

::: theorem thm:girsn-unprovable (Girard'ın teoreminin gücü) {lean="none: the statement needs second-order arithmetic and its consistency, which are not defined in Lean"}
$\mathsf{PA}_2$ şunu ispatlar: F sisteminin her terimi güçlü normalleşense $\mathsf{PA}_2$ tutarlıdır. Bu yüzden $\mathsf{PA}_2$ tutarlıysa @thm:girsn-girard teoremini ispatlamaz.
:::

İlk cümle Girard'ın teoremidir ve burada ispatsız verilmiştir [@girard1972; @girard1989]. İkincisi, ondan ve Gödel'in ikinci eksiklik teoreminden çıkar. @thm:inc-second aritmetik dilindeki teoriler için ifade edilmiştir, ama ispatı yalnızca türetilebilirlik koşullarını kullanır. Bu koşullar, formülleri sayılarla kodlanmış $\mathsf{PA}_2$ için geçerlidir, çünkü $\mathsf{PA}_2$, $\mathsf{PA}$'yı içerir ve aksiyomlarının kümesi karar verilebilirdir. $\mathsf{PA}_2$ içinde bir normalleşme ispatı, $\mathsf{PA}_2$ içinde kendi tutarlılığının bir ispatını verirdi. @fig:girsn-strength sonucu, T sistemi ve Peano aritmetiği için aynı sonucun yanına yerleştirir.

::: figure fig:girsn-strength {fig=f7-girsn-strength width=1.0}
İki normalleşme teoremi ve onları ispatlayamayan teoriler. Solda, Tait yönteminin normalleştirdiği, @exr:stlc-tait1967 içindeki Gödel'in T sistemi: Peano aritmetiği her bir terimin normalleşmesini ayrı ayrı ispatlar ama bütün terimlerin normalleştiğini tek bir önerme olarak ispatlamaz, çünkü T sistemi Peano aritmetiğini yorumlar. Sağda, F sistemi: ikinci mertebeden aritmetik her bir terimin normalleşmesini ayrı ayrı ispatlar ama bütün terimlerin normalleştiğini tek bir önerme olarak ispatlamaz, çünkü F sistemi ikinci mertebeden aritmetiği yorumlar. Her sütunda teori, bütün terimlerin normalleşmesinin kendi tutarlılığını gerektirdiğini ispatlar, bu yüzden Gödel'in ikinci eksiklik teoremi gereğince bütün terimlerin normalleşmesini ispatlamaz.
:::
