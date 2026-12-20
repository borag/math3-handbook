---
title: Teoriler ve tutarlılık
source: content/F2-logic/06-first-order-deduction/06-fnd-theories.md
source_hash: "69b8de7a"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Matematikte aksiyomlardan türetiriz. @sec:fnd-practice kısmındaki grup aksiyomları, Bölüm 5'teki sıralama aksiyomları ve Bölüm 10'daki aritmetik aksiyomları birer cümledir. Bunlardan yapılan bir ispat, açık varsayımları aksiyom olan bir türetimdir.

::: definition def:fnd-consistent-theory (Teori, tutarlı teori)
$\mathcal{L}$ birinci mertebeden bir dil olsun. $\mathcal{L}$ içinde bir *teori*, $\mathcal{L}$ cümlelerinden oluşan bir $T$ kümesidir; elemanlarına $T$'nin *aksiyomları* denir. $T \vdash \sigma$ olduğunda $\sigma$ cümlesine $T$'nin bir *teoremi* denir. $T \nvdash \bot$ olan bir $T$ teorisine **tutarlı teori** (consistent theory) denir.
:::

::: lean def:fnd-consistent-theory
:::

Bir teori sonsuz olabilir ama bir türetim sonlu sayıda aksiyom kullanır. Bu yüzden, @prop:pnd-finite-assumptions önermesindeki gibi, $T \vdash \varphi$ olması için ancak ve ancak sonlu bir $T_0 \subseteq T$ için $T_0 \vdash \varphi$ olmalıdır. @prop:psc-consistent-iff önermesindeki olgular teoriler için aynı ispatlarla doğrudur, çünkü bu ispatlar yalnızca Bölüm 3'ün kurallarını kullanır. Yani $T$ ancak ve ancak her formülü türetiyorsa tutarsızdır; $T \nvdash \sigma$ ancak ve ancak $T \cup \{\neg \sigma\}$ tutarlıysa doğrudur; $T$ ancak ve ancak her sonlu alt kümesi tutarlıysa tutarlıdır.

Aksiyomlar cümle olduğu için hiçbir aksiyom ${\forall}\mathrm{I}$ adımını engellemez. Bu, $x \cdot e = x$ gibi serbest değişkenli bir teoremin her $x$ hakkında bir önerme olarak okunmasını, yani olağan okumayı haklı çıkarır.

::: proposition prop:fnd-closure (Teoremlerde serbest değişkenler)
$T$ bir teori, $\varphi$ bir formül ve $x$ bir değişken olsun. O zaman $T \vdash \varphi$ ancak ve ancak $T \vdash \forall x \, \varphi$ ise doğrudur.
:::

::: proof
$T \vdash \varphi$ ise bir $D$ türetimi vardır. $D$'nin açık varsayımları aksiyomdur ve $x$ bunlarda serbest değildir, bu yüzden ${\forall}\mathrm{I}$ bize $\forall x \, \varphi$ verir. Tersine, $x$ terimiyle ${\forall}\mathrm{E}$, $\forall x \, \varphi$ formülünden $\varphi$ formülünü verir.
:::

::: lean prop:fnd-closure
:::

## Modeller tutarlılık verir

Bir teorinin tutarsız olduğunu göstermek için $\bot$ sonucunu veren tek bir türetim veririz. Tutarlı olduğunu göstermek için bütün türetimleri dışlamamız gerekir; sağlamlık bunu tek bir yapıya indirger.

::: corollary cor:fnd-consistent-if-model (Modeli olan teori tutarlıdır)
Bir $T$ teorisinin modeli varsa $T$ tutarlıdır.
:::

::: proof
$\mathfrak{A} \models T$ olsun. $T \vdash \bot$ ise @thm:fnd-soundness gereğince $T \models \bot$ olur, dolayısıyla $\mathfrak{A} \models \bot$ olur. Bu yanlıştır.
:::

::: lean cor:fnd-consistent-if-model
:::

@sec:fnd-practice kısmındaki G1, G2 ve G3 aksiyomları tutarlı bir teori oluşturur: toplama işlemiyle ve $e$ için $0$ sabitiyle tam sayılar bir modeldir. Aynı yöntem, bir cümlenin bir teoriden bağımsız olduğunu da gösterir. $\forall x \, \forall y \, (x \cdot y = y \cdot x)$ cümlesi G1, G2 ve G3'ün bir teoremi değildir. $\{1, 2, 3\}$ kümesinin altı permütasyonu, $\cdot$ için bileşke ve $e$ için birim dönüşümle birlikte bu aksiyomların bir modelidir ve bu permütasyonlar arasında birbiriyle değişmeyen iki tane vardır. Değillemesi de bir teorem değildir, çünkü tam sayılar onun yanlış olduğu bir modeldir. Bir $\sigma$ cümlesi için ne $\sigma$'yı ne de $\neg \sigma$'yı türeten teoriye *eksik* denir ve grup teorisi bu anlamda eksiktir.

Bölüm 7'deki Gödel'in tamlık teoremi @cor:fnd-consistent-if-model sonucunun karşıtını verir: her tutarlı teorinin bir modeli vardır. Bölüm 11 bu yöntemin sınırını gösterir: aritmetik aksiyomları için tutarlılığın her ispatı aksiyomların kendisinden fazlasını kullanmak zorundadır.

## Çıkarım teoremi

Matematikte “$\sigma$ ise $\varphi$” önermesini, $\sigma$'yı yeni bir varsayım olarak ekleyerek aksiyomlardan ispatlarız. ${\to}\mathrm{I}$ kuralı bunu bir teorem yapar.

::: theorem thm:fnd-deduction (Çıkarım teoremi)
$T$ bir teori, $\sigma$ bir cümle ve $\varphi$ bir formül olsun. O zaman $T \cup \{\sigma\} \vdash \varphi$ ancak ve ancak $T \vdash \sigma \to \varphi$ ise doğrudur.
:::

::: proof
Bu, @sec:fnd-equality kısmında birinci mertebeden türetimlere taşınan @prop:pnd-move-assumption önermesidir. Açık varsayımları $T \cup \{\sigma\}$ içinde olan bir $\varphi$ türetiminden, $\sigma$ yapraklarını kapatan bir ${\to}\mathrm{I}$ adımı $\sigma \to \varphi$ verir ve ${\to}\mathrm{I}$ için bir koşul yoktur. Tersine, $\sigma$ varsayımıyla ${\to}\mathrm{E}$, $\sigma \to \varphi$ formülünden $\varphi$ formülünü verir.
:::

::: lean thm:fnd-deduction
:::

Bu hesapta ispat yalnızca cümleler için değil, her $\sigma$ formülü için çalışır. Serbest $x$ değişkenli bir varsayım, $x$'in tek bir değeri hakkında bir ifade olarak kalır, çünkü özdeğişken koşulu, onun üstünde $x$ üzerinden ${\forall}\mathrm{I}$ uygulanmasını engeller. Bazı metinler serbest değişkenli bir aksiyomu, @def:fol-model tanımından sonraki açıklamadaki gibi, evrensel kapanışı olarak okur ve bir türetimin her durumda $\varphi$ formülünden $\forall x \, \varphi$ formülünü çıkarmasına izin verir. @exr:fnd-hilbert alıştırmasındaki genelleme kurallı Hilbert sistemleri bu türdendir. O zaman $P(x)$, $\forall x \, P(x)$ formülünü “türetir” ama $P(x) \to \forall x \, P(x)$ geçerli değildir ve çıkarım teoremi $P(x)$ varsayımı için bozulur (@exr:fnd-deduction-free). Aksiyomlar cümle olunca iki okuma örtüşür ve teorilerin cümle kümeleri olmasının nedeni budur.

::: check chk:fnd-theories
1. $\{\forall x \, P(x), \exists x \, \neg P(x)\}$ teorisinin, $\bot$ sonucunu veren bir türetimle tutarsız olduğunu gösterin.
2. $\{\exists x \, \exists y \, \neg (x = y)\}$ teorisi tutarlı mıdır? $\forall x \, \forall y \, (x = y)$ formülünü türetir mi?
3. @thm:fnd-deduction ve RAA kullanarak şunu gösterin: her $\sigma$ cümlesi için $T \vdash \sigma$ ancak ve ancak $T \cup \{\neg \sigma\}$ tutarsız ise doğrudur.
:::
