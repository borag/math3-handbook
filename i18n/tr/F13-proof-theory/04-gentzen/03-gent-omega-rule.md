---
title: Sonsuz sayıda öncülü olan bir kural
source: content/F13-proof-theory/04-gentzen/03-gent-omega-rule.md
source_hash: "1f59011a"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Şimdi sonsuz kuralı olan hesabı tanımlıyoruz. Bu hesapta yalnızca kapalı formüller vardır ve hesap her kapalı terimin değerini bilir. F3'teki gibi kümeler teorisinde çalışırız, çünkü türetimler sonsuz nesnelerdir. Kısım 4.8 onların yerine sonlu adlar koyacak.

## Kapalı formüller ve değerler

$\mathcal{L}_A(X)$'in kapalı bir $t$ teriminin bir değeri, yani bir doğal sayı vardır. $S(0) + S(0)$ ve $S(S(0))$ terimleri farklıdır, ama aritmetikte onları ayırmak istemeyiz. Bu yüzden her kapalı terimin yerine sayı terimini koyarız. Kapalı bir $A$ formülünün *değer biçimi*, daha büyük bir kapalı terimin parçası olmayan her kapalı terimin yerine, değerinin sayı teriminin konduğu formüldür. Örneğin,
$$ \forall x \, \bigl( (\bar{1} + \bar{1}) \cdot x = x + x \bigr) \quad \text{formülünün değer biçimi:} \quad \forall x \, ( \bar{2} \cdot x = x + x ) . $$
Bir formül ile değer biçimi aynı $(\mathbb{N}, M)$ yapılarında doğrudur ve rankları aynıdır. $\neg A$'nın değer biçimi, $A$'nın değer biçiminin değillemesidir.

$A(x)$, başka serbest değişkeni olmayan bir formül olsun. $A(\bar{n})$'nin değer biçimi için $A(n)$ yazarız. $t$, değeri $n$ olan kapalı bir terimse $A(t)$'nin değer biçimi $A(n)$'dir, çünkü bir terimin değeri yalnızca parçalarının değerlerine bağlıdır. Demek ki değerleri eşit olan terimler aynı formülü verir ve eşitlik için kurallara ihtiyacımız yoktur.

Bu bölümün geri kalanında sonsuz dallı türetimlerdeki formüller, değer biçimindeki kapalı formüllerdir. Literalleri iki türdendir. $\bar{2} = \bar{3}$, $\bar{0} < \bar{1}$ ya da $\top$ gibi $X$'siz bir literal doğrudur ya da yanlıştır ve bir makine hangisi olduğunu görebilir. $X(n)$ ve $\neg X(n)$ literalleri ne doğrudur ne yanlıştır, çünkü $X$ herhangi bir kümedir.

## Kurallar

::: definition def:gent-omega-rule (Sonsuz dallı hesap) {lean="none: planned in math3-lean for a calculus as an inductive type"}
*Sekuent*, $\mathcal{L}_A(X)$'in değilleme normal biçiminde ve değer biçiminde olan kapalı formüllerinin sonlu bir $\Gamma$ kümesidir. *Sonsuz dallı hesabın* kuralları şunlardır.

1. *Aksiyom.* $\Gamma$, $X$'siz bir doğru literal içeriyorsa ya da bir $n$ için $X(n)$ ve $\neg X(n)$'yi içeriyorsa bir aksiyomdur.
2. *Ve.* $\Gamma, A$ ve $\Gamma, B$'den $\Gamma, A \wedge B$'yi çıkarın.
3. *Veya.* $\Gamma, A$'dan $\Gamma, A \vee B$'yi, $\Gamma, B$'den de $\Gamma, A \vee B$'yi çıkarın.
4. *Adı* **ω-kuralı** (ω-rule). Bütün $n \in \mathbb{N}$ için $\Gamma, A(n)$'den $\Gamma, \forall x \, A(x)$'i çıkarın.
5. *Vardır.* Tek bir $n$ sayısı için $\Gamma, A(n)$'den $\Gamma, \exists x \, A(x)$'i çıkarın.
6. *Kesme.* $\Gamma, C$ ve $\Gamma, \neg C$'den $\Gamma$'yı çıkarın.

Bir $\alpha$ ordinali ve bir $\rho$ sayısı için $\vdash^{\alpha}_{\rho} \Gamma$'yı $\alpha$ üzerinde özyinelemeyle tanımlarız. $\Gamma$ bir aksiyomsa geçerlidir. $\Gamma$, 2-6 kurallarından birinin sonucuysa ve her $\Gamma_i$ öncülünün $\vdash^{\alpha_i}_{\rho} \Gamma_i$ olan bir $\alpha_i < \alpha$ ordinali varsa yine geçerlidir. Bu kural bir kesmeyse kesme formülünün rankı $\rho$'dan küçük olmalıdır.
:::

$\vdash^{\alpha}_{\rho} \Gamma$'yı “$\Gamma$'nın, yüksekliği en çok $\alpha$, kesme rankı en çok $\rho$ olan bir türetimi vardır” diye okuruz. Esas formüller, yardımcı formüller ve kesme formülleri @def:focl-calculus içindeki gibi adlandırılır. @fig:gent-omega-rule, ω-kuralıyla bir adımı gösterir.

::: figure fig:gent-omega-rule {fig=f13-gent-omega-rule width=0.95}
ω-kuralı. Bir sonucun, her sayı için bir tane olmak üzere sonsuz sayıda öncülü vardır. Burada $n$ numaralı öncülün yüksekliği $2n$ olan bir türetimi vardır. Hiçbir sonlu sayı bütün bu yüksekliklerin üstünde değildir ve onların üstündeki en küçük ordinal $\omega$'dır.
:::

Bu bağıntıya ait bir ağaca **sonsuz dallı türetim** (infinitary derivation) denir. Her köşede bir sekuent vardır, yapraklar aksiyomdur ve öbür her köşe, üstündeki köşelerden bir kuralla çıkar. Köşenin bir ordinali vardır ve üstündeki köşelerin ordinalleri daha küçüktür. Demek ki hiçbir dal sonsuza kadar yukarı gitmez ve ağaç iyi temellidir. $\vdash^{\alpha}_{\rho} \Gamma$'dan, kökten başlayan bir özyinelemeyle böyle bir ağaç elde ederiz. Formüller bir listeye dizilebilir, kuralların örnekleri de öyle. $\vdash^{\beta}_{\rho} \Delta$ olan bir köşede, listede bunu gösteren ilk örneği alın ve her öncüle olabilecek en küçük ordinalini verin. Seçimleri liste yapar, bu yüzden seçim aksiyomuna gerek yoktur. Bağıntının tanımı sonlu ötesi özyineleme kullanır (@thm:tfr-recursion). Onun hakkındaki ispatlar $\alpha$ üzerinde tümevarımlardır.

::: example ex:gent-left-identity ($\forall x \, (0 + x = x)$ formülü)
$\mathsf{PA}$'da bu cümle bir tümevarım gerektirir. Sonsuz dallı hesapta ω-kuralının $n$ numaralı öncülü $\bar{n} = \bar{n}$'dir, çünkü $\bar{0} + \bar{n}$'nin değeri $n$'dir. Bu doğru bir literaldir, dolayısıyla her öncül bir aksiyomdur. Şunu elde ederiz:
$$ \vdash^{1}_{0} \forall x \, (0 + x = x) . $$
Türetimin sonsuz sayıda yaprağı vardır ve yüksekliği 1'dir. Tümevarım da kesme de kullanılmaz. Q4 ve Q5 aksiyomları da kullanılmaz, çünkü hesap $+$ ile kendiliğinden hesap yapar.
:::

Sonlu bir varlık, yeni bir şey bulmak için ω-kuralını kullanamaz. Bu kuralla yapılan tek bir adımı kontrol etmek için sonsuz sayıda öncülü kontrol etmek gerekir. Sonsuz dallı hesap ispatları incelemek için bir araçtır, ispat yapmak için bir yöntem değildir.

## İlk özellikler

::: lemma lem:gent-inversion (Zayıflatma ve terslenme) {lean="none: planned in math3-lean for a calculus as an inductive type"}
$\alpha$ bir ordinal ve $\rho$ bir sayı olsun.

1. $\vdash^{\alpha}_{\rho} \Gamma$, $\Gamma \subseteq \Delta$, $\alpha \le \beta$ ve $\rho \le \sigma$ ise $\vdash^{\beta}_{\sigma} \Delta$ olur.
2. $\vdash^{\alpha}_{\rho} \Gamma, A \wedge B$ ise $\vdash^{\alpha}_{\rho} \Gamma, A$ ve $\vdash^{\alpha}_{\rho} \Gamma, B$ olur.
3. $\vdash^{\alpha}_{\rho} \Gamma, \forall x \, A(x)$ ise her $n$ için $\vdash^{\alpha}_{\rho} \Gamma, A(n)$ olur.
4. $\vdash^{\alpha}_{\rho} \Gamma, A \vee B$ ise $\vdash^{\alpha}_{\rho} \Gamma, A, B$ olur.
5. $X$'siz yanlış bir $L$ literali için $\vdash^{\alpha}_{\rho} \Gamma, L$ ise $\vdash^{\alpha}_{\rho} \Gamma$ olur.
:::

::: proof
Bütün maddeler $\alpha$ üzerinde tümevarımdır. @lem:focl-inversion ispatını izlerler ve dikkat edilecek özdeğişken yoktur.

1. Bir aksiyom, formül eklenince aksiyom kalır. Bir kuralla yapılan adımda, hipotez gereğince $\Delta$'nın formüllerini her öncüle ekleyin. $\alpha_i < \beta$ koşulu $\alpha_i < \alpha$'dan çıkar.

2, 3 ve 4. Madde 3'ü ayrıntılı yazıyoruz. $\Gamma, \forall x \, A(x)$ bir aksiyomsa onu aksiyom yapan literaller $\Gamma$ içindedir, dolayısıyla $\Gamma, A(n)$ bir aksiyomdur. Sonra, son kuralın esas formülü $\forall x \, A(x)$ olan ω-kuralı olduğunu varsayalım. Zayıflatmayla, onun $n$ numaralı öncülü $\alpha_n < \alpha$ olmak üzere $\vdash^{\alpha_n}_{\rho} \Gamma, \forall x \, A(x), A(n)$ verir. Hipotez gereğince $\forall x \, A(x)$'in yerine, zaten orada olan $A(n)$'yi koyabiliriz. Demek ki $\vdash^{\alpha_n}_{\rho} \Gamma, A(n)$ olur ve madde 1, $\alpha$ yüksekliğini verir. Son durumda esas formül başka bir formüldür ya da kural bir kesmedir. O zaman hipotez gereğince her öncülde $\forall x \, A(x)$'in yerine $A(n)$ koyun ve aynı kuralı kullanın. $\alpha_i$ yükseklikleri değişmez. $A \wedge B$ ve $A \vee B$ için ispat aynıdır.

5. Hiçbir kuralın esas formülü bir literal değildir ve $L$ bir sekuenti aksiyom yapmaz. Bu yüzden hipotez gereğince $L$'yi her öncülden çıkarın ve aynı kuralı kullanın.
:::

ω-kuralının basit bir gerekçesi vardır.

::: proposition prop:gent-omega-sound (Kurallar doğruluğu korur) {lean="none: planned in math3-lean for a calculus as an inductive type"}
$\vdash^{\alpha}_{\rho} \Gamma$ ise her $M \subseteq \mathbb{N}$ için $\Gamma$'nın en az bir formülü $(\mathbb{N}, M)$'de doğrudur.
:::

::: proof
$M$'yi sabitleyip $\alpha$ üzerinde tümevarım kullanırız. Bir aksiyomun doğru bir literali vardır, çünkü $X(n)$ ile $\neg X(n)$'den biri doğrudur. ω-kuralı için $\Gamma$'nın hiçbir formülünün doğru olmadığını varsayalım. Hipotez gereğince her $\Gamma, A(n)$ öncülünün doğru bir formülü vardır, dolayısıyla $A(n)$ doğrudur. Bu, bütün $n$ için geçerlidir, dolayısıyla $\forall x \, A(x)$ doğrudur. $\exists$ kuralı için, $A(n)$ doğruysa $\exists x \, A(x)$ de doğrudur. $\wedge$ ve $\vee$ kuralları açıktır. Bir kesmede $C$ ile $\neg C$'den biri yanlıştır, bu yüzden yanlış olanı içeren öncülün $\Gamma$ içinde doğru bir formülü vardır.
:::

Örneğin, $0 = 1$'in sonsuz dallı hesapta türetimi yoktur. Şimdi $\mathsf{PA}$'nın her teoreminin sonsuz dallı bir türetimi olduğunu gösterirsek $\mathsf{PA}$ tutarlıdır. Sonraki kısım bunu yapar ve bu zor değildir. Ama bu argüman, @sec:gent-opening kısmındaki birinci planın, doğrulukla yapılan ispatın yeniden kendisidir. Sonsuz dallı türetimler bedellerine ancak yüksekliklerine ve kesmelerine bakarsak değer.

## Yüksekliğin söylemediği

::: theorem thm:gent-omega-complete ($X$'siz doğru cümleler) {lean="none: planned in math3-lean for a calculus as an inductive type"}
$A$, değer biçiminde, $X$'siz ve $\mathbb{N}$'de doğru olan kapalı bir formül olsun. O zaman $\vdash^{\operatorname{rk}(A)}_{0} A$ olur.
:::

::: proof
Rank üzerinde tümevarım kullanırız. Doğru bir literal bir aksiyomdur. $B \wedge C$ doğruysa $B$ ve $C$ doğrudur ve hipotez, zayıflatmayla birlikte, yükseklikleri $\operatorname{rk}(B)$ ve $\operatorname{rk}(C)$ olan türetimler verir. İkisi de $\operatorname{rk}(B \wedge C)$'den küçüktür. $B \vee C$ doğruysa kuralı doğru bir parça için kullanın. $\exists x \, B(x)$ doğruysa bir $n$ için $B(n)$ doğrudur ve rankı $\operatorname{rk}(\exists x \, B(x)) - 1$'dir. $\forall x \, B(x)$ doğruysa her $B(n)$ doğrudur ve her birinin yüksekliği $\operatorname{rk}(B)$ olan bir türetimi vardır. ω-kuralı iddiayı verir.
:::

Demek ki sonsuz dallı hesap, aritmetiğin bütün doğru cümlelerini kesmesiz ve *sonlu* yükseklikli türetimlerle türetir. Sayılar teorisinin açık bir sorusunu alın. Cümlenin ya da değillemesinin yüksekliği 5 dolayında olan bir türetimi vardır ve ikisinden hangisinin olduğunu bilmeyiz. @thm:inc-first gereğince aksiyomlarının hesaplanabilir bir listesi olan hiçbir tutarlı teori bunu yapamaz. Bir çelişki yoktur, çünkü teoremdeki türetimler bir programla verilmiş değildir. Onları bulmak için hangi cümlelerin doğru olduğunu bilmek gerekir.

Yükseklik için bu kötü bir haberdir. $A$ doğruysa ve $X$'sizse, yükseklik olarak rankı yeter; rank ise yalnızca $A$'dan bir literale inen en uzun yoldaki niceleyicileri ve bağlaçları sayar. $A$'nın zorluğu hakkında hiçbir şey söylemez. $X$ varsa durum farklıdır: Bir yapıdaki doğruluk işe yaramaz ve bir türetimin bütün kümeler için geçerli olması gerekir. Kısım 4.6, $\sqsubset$ uzunsa $\mathrm{TI}_\sqsubset(X)$'in büyük bir yükseklik gerektirdiğini gösterir. Küme değişkeninin ikinci nedeni budur.

::: pitfall pit:gent-omega-rule (“Her sayı için” sözünün iki okunuşu)
$\mathsf{PA}$'da $A(\bar{0}), A(\bar{1}), A(\bar{2}), \dots$ formüllerinin hepsi teorem olup $\forall x \, A(x)$ teorem olmayabilir. $\mathsf{PA}$ tutarlıysa “$x$, $\bot$'nin $\mathsf{PA}$ içindeki bir ispatının kodu değildir” formülü bir örnektir. Demek ki ω-kuralı $\mathsf{PA}$'nın bir kuralı değildir ve $\mathsf{PA}$ onu kullanamaz. Bu kural, $\mathsf{PA}$'ya dışarıdan bakmak için kullandığımız hesaba aittir.
:::

::: check chk:gent-omega-rule

1. $\forall x \, \exists y \, (x < y)$'nin sonsuz dallı hesapta bir türetimini verin. Yüksekliği nedir?
2. $\forall x \, X(x), \; \exists x \, \neg X(x)$ kesmesiz türetilebilir mi? Bir yükseklik verin.
3. @lem:gent-inversion içindeki madde 5 neden yalnızca $X$'siz literallerden söz eder?
4. Her $n$ için $A(n)$'nin yüksekliği $n$ olan bir türetimi olsun ve daha küçük yükseklikli bir türetimi olmasın. ω-kuralıyla $\forall x \, A(x)$'in yüksekliği nedir?
:::
