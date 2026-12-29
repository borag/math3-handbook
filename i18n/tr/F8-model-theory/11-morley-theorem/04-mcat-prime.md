---
title: "Bir küme üzerinde asal modeller"
source: content/F8-model-theory/11-morley-theorem/04-mcat-prime.md
source_hash: "aafe6726"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$T$'nin bir asal modeli, $T$'nin her modeli içine elemanter olarak gömülür (@def:omty-prime). Morley teoreminin ispatı için daha fazlasına ihtiyacımız var. Büyük bir $A$ kümesinden, yani bir modelin güçlü minimal kümesinden, başka bir modele bir dönüşümümüz olacak ve onu bütün modele genişletmek isteyeceğiz.

::: definition def:mcat-prime-over (Bir küme üzerinde asal model)
$T$ tam bir teori olsun. Bir $A$ kümesi için **küme üzerinde asal model** (prime model over a set), $T$'nin $A \subseteq M$ olan ve şu özelliği taşıyan bir $\mathfrak{M}$ modelidir: $T$'nin her $\mathfrak{N}$ modeli için, $\mathfrak{M}$'den $\mathfrak{N}$'ye her $f \colon A \to N$ kısmi elemanter dönüşümü, $\mathfrak{M}$'nin $\mathfrak{N}$ içine bir elemanter gömmesine genişler.
:::

$A = \emptyset$ için bu, $T$'nin asal modelidir: $T$ tam olduğundan boş dönüşüm kısmi elemanterdir.

Bu kısımda “$A$ üzerinde yalıtılmış”, parametreleri $A$'dan olan bir formülle yalıtılmış demektir. Demek ki bir $p \in S_n(A)$ tipi, her $\sigma \in p$ için $\mathfrak{M} \models \forall x \, (\theta(x) \to \sigma(x))$ olan bir $\theta \in p$ formülü varsa yalıtılmıştır. Bu, $\operatorname{Th}(\mathfrak{M}_A)$ teorisi için @def:omty-isolated tanımıdır.

## Yalıtılmış tipler her yerdedir

::: lemma lem:mcat-isolated-dense (Yalıtılmış tipler yoğundur)
$T$ sayılabilir bir dilde ω-kararlı bir teori, $\mathfrak{M} \models T$ ve $A \subseteq M$ olsun. $n$ değişkenli olan ve $\mathfrak{M}$ içinde bir çözümü bulunan her $\psi(x)$ $\mathcal{L}(A)$-formülü, yalıtılmış bir $p \in S_n(A)$ tipinin içindedir.
:::

::: proof
$\mathfrak{M}$ içinde bir çözümü olan ve $\mathfrak{M} \models \forall x \, (\theta \to \psi)$ koşulunu sağlayan bütün $\theta(x)$ $\mathcal{L}(A)$-formüllerini alın. Her birinin bir ordinal olan bir rankı ve bir derecesi vardır (@thm:morr-totally-transcendental, @thm:morr-degree). Bunların en küçük rankı $\alpha$, rankı $\alpha$ olanların en küçük derecesi de $d$ olsun; rankı $\alpha$ ve derecesi $d$ olan bir $\theta$ seçin.

$\sigma(x)$ herhangi bir $\mathcal{L}(A)$-formülü olsun. $\theta \wedge \sigma$ ile $\theta \wedge \neg \sigma$ formüllerinden en az birinin çözümü olmadığını öne sürüyoruz. İkisinin de çözümü olduğunu varsayalım. İkisi de adaydır ve rankları en çok $\alpha$'dır, dolayısıyla $\theta$'nın seçimi gereğince ikisinin de rankı $\alpha$ ve derecesi en az $d$'dir. Ama $\theta$'nın kümesinin ayrık alt kümelerini tanımlarlar, dolayısıyla derecelerinin toplamı en çok $d$'dir. $d \geq 1$ olduğundan bu olanaksızdır.

Demek ki her $\sigma$ için $\mathfrak{M}$ içinde $\sigma$ ile $\neg \sigma$'dan tam olarak biri $\theta$'dan çıkar. $\mathfrak{M} \models \forall x \, (\theta \to \sigma)$ olan bütün $\sigma$'ların $p$ kümesi $S_n(A)$ içinde bir tiptir. $\theta$ onu yalıtır ve $p$, $\psi$'yi içerir.
:::

Lemma, büyüklüğü ne olursa olsun her $A$ kümesi için geçerlidir. Sayılabilir bir $A$ için @lem:omty-binary-tree lemmasındaki ağaç da kullanılabilir: hiçbir yalıtılmış tipin içinde olmayan bir formül tekrar tekrar ayrılır. Rank ve dereceyle yapılan akıl yürütme daha kısadır ve bu örüntüyü Kısım 11.7'de yeniden kullanırız.

## Adım adım kurma

Şimdi $A$'ya birer birer eleman ekleriz; her birinin, o ana kadar orada olanlar üzerindeki tipi yalıtılmıştır.

::: definition def:mcat-constructed (Kurulmuş model)
$\mathfrak{M} \models T$ ve $A \subseteq M$ olsun. Şu özellikleri taşıyan bir $\delta$ ordinali ve $\alpha < \delta$ için $a_\alpha \in M$ elemanları varsa $\mathfrak{M}$, *$A$ üzerinde kurulmuştur* deriz. $\alpha \leq \delta$ için $A_\alpha = A \cup \{a_\beta : \beta < \alpha\}$ olsun. O zaman $M = A_\delta$ olur ve her $\alpha < \delta$ için $\operatorname{tp}(a_\alpha / A_\alpha)$ yalıtılmıştır.
:::

::: theorem thm:mcat-prime-over (Kümeler üzerinde asal modeller)
$T$ sayılabilir bir dilde ω-kararlı bir teori, $\mathfrak{M} \models T$ ve $A \subseteq M$ olsun.

1. $\mathfrak{M}$'nin $A$'yı içeren ve $A$ üzerinde kurulmuş olan bir $\mathfrak{M}_1$ elemanter alt yapısı vardır.
2. $A$ üzerinde kurulmuş her model, $A$ üzerinde bir asal modeldir.
3. $\mathfrak{M}_1$, $A$ üzerinde kurulmuş olsun. O zaman $M_1$ içindeki her sonlu $b$ sıralısı için $\operatorname{tp}(b / A)$ yalıtılmıştır.
4. $A$ üzerindeki her asal modelin en çok $\lvert A \rvert + \aleph_0$ elemanı vardır.
:::

::: proof
1. Elemanları $\alpha$ üzerinde özyinelemeyle seçeriz. $A_\alpha$ verilmişse $a_\alpha$ olarak $M \setminus A_\alpha$'nın, $A_\alpha$ üzerindeki tipi yalıtılmış olan herhangi bir elemanını alın. Böyle bir eleman yoksa durun ve $\delta = \alpha$ alın. $a_\alpha$'lar $M$'nin farklı elemanlarıdır, dolayısıyla özyineleme durur. $A_\delta$'nın $\mathfrak{M}$ içinde Tarski ile Vaught'un testini geçtiğini gösteririz. $\psi(y)$, $\mathfrak{M}$ içinde bir çözümü olan bir $\mathcal{L}(A_\delta)$-formülü olsun. @lem:mcat-isolated-dense gereğince yalıtılmış bir $p \in S_1(A_\delta)$ tipinin içindedir. $p$'yi yalıtan formülün $\mathfrak{M}$ içinde bir $c$ çözümü vardır ve $c$, $p$'yi gerçekler. Demek ki $\operatorname{tp}(c / A_\delta)$ yalıtılmıştır. Özyineleme $\delta$'da durduğundan $c \in A_\delta$ olur. Demek ki $\psi$'nin $A_\delta$ içinde bir çözümü vardır. Özel olarak $A_\delta$ boş değildir, sabitleri içerir ve $\mathfrak{M}$'nin fonksiyonları altında kapalıdır: $\psi$ olarak $y = y$, $y = c_0$ ve $y = g(a)$'yı alın. Böylece $A_\delta$, bir $\mathfrak{M}_1 \preccurlyeq \mathfrak{M}$ elemanter alt yapısının evrenidir. $A_\alpha$ üzerindeki tipler iki modelde de aynıdır, dolayısıyla $\mathfrak{M}_1$, $A$ üzerinde kurulmuştur.
2. $\mathfrak{M}$, $(a_\alpha)_{\alpha < \delta}$ ile $A$ üzerinde kurulmuş olsun ve $f \colon A \to N$ kısmi elemanter olsun. $\alpha \leq \delta$ için, her biri öncekileri genişleten ve $f_0 = f$ olan $f_\alpha \colon A_\alpha \to N$ kısmi elemanter dönüşümlerini kurarız. Bir limit ordinalde birleşimi alın. Birleşim kısmi elemanterdir, çünkü bir formül yalnızca sonlu sayıda eleman kullanır. $\alpha$'dan $\alpha + 1$'e geçiş adımı için, $d$ $A_\alpha$ içinde olmak üzere $\theta(x, d)$, $\operatorname{tp}(a_\alpha / A_\alpha)$'yı yalıtsın. $\exists x \, \theta(x, d)$ cümlesi $\mathfrak{M}$ içinde doğrudur, dolayısıyla $\exists x \, \theta(x, f_\alpha(d))$ $\mathfrak{N}$ içinde doğrudur. $f_{\alpha + 1}(a_\alpha)$ bir $c$ çözümü olsun. Şimdi, $e$ $A_\alpha$ içinde olmak üzere $\mathfrak{M} \models \sigma(a_\alpha, e)$ olsun. O zaman
   $$ \mathfrak{M} \models \forall x \, (\theta(x, d) \to \sigma(x, e)), \quad\text{dolayısıyla}\quad \mathfrak{N} \models \forall x \, (\theta(x, f_\alpha(d)) \to \sigma(x, f_\alpha(e))) , $$
   ve $\mathfrak{N} \models \sigma(c, f_\alpha(e))$ olur. Aynısı $\neg \sigma$ için de geçerlidir. Demek ki $f_{\alpha + 1}$ kısmi elemanterdir. $f_\delta$ dönüşümü bütün $M$ üzerinde tanımlıdır ve bir elemanter gömmedir.
3. $A_\alpha$ içindeki her sonlu sıralının $A$ üzerindeki tipinin yalıtılmış olduğunu $\alpha$ üzerinde tümevarımla gösteririz. $\alpha = 0$ için $y = b$ formülü $\operatorname{tp}(b / A)$'yı yalıtır ($b$ boşsa bu, doğru bir cümledir). Bir limit ordinalde her sonlu sıralı daha önceki bir $A_\beta$ içindedir. Adım için $b$, $A_\alpha$ içinde, $\operatorname{tp}(a_\alpha / A_\alpha)$'yı yalıtan bir formülün $A_\alpha \setminus A$'dan olan parametrelerini içeren bir sıralı olsun. $b$'yi $A_\alpha$'nın verilen herhangi elemanlarıyla büyütebiliriz. Demek ki bu formül, bir $\theta(x, y)$ $\mathcal{L}(A)$-formülü için $\theta(x, b)$'dir. Tümevarım gereğince bir $\chi(y)$ $\mathcal{L}(A)$-formülü $\operatorname{tp}(b / A)$'yı yalıtır.

   *$\theta(x, y) \wedge \chi(y)$ formülü $\operatorname{tp}(a_\alpha, b / A)$'yı yalıtır.* $\sigma(x, y)$, $\mathfrak{M}_1 \models \sigma(a_\alpha, b)$ olan bir $\mathcal{L}(A)$-formülü olsun. $\theta(x, b)$, $a_\alpha$'nın tipini yalıttığından $\forall x \, (\theta(x, y) \to \sigma(x, y))$ formülü $b$ hakkında doğrudur. Demek ki $\chi(y)$'den çıkar. Dolayısıyla $\sigma$, $\theta \wedge \chi$'den çıkar.

   *Bir sıralının bir parçası.* $\rho(u, v)$, $(b', b'')$'nün $A$ üzerindeki tipini yalıtıyorsa $\exists v \, \rho(u, v)$, $b'$'nün tipini yalıtır. $A_{\alpha + 1}$ içindeki her sonlu sıralı, bileşenlerinin sırası ve yinelenmesi farkıyla, yukarıdaki gibi bir $(a_\alpha, b)$ sıralısının bir parçasıdır.
4. $\mathfrak{M}$, $A$ üzerinde asal olsun. @thm:mstr-downward gereğince $A \subseteq N$ ve $\lvert N \rvert \leq \lvert A \rvert + \aleph_0$ olan bir $\mathfrak{N} \preccurlyeq \mathfrak{M}$ vardır. $A \to N$ içerme dönüşümü kısmi elemanterdir, dolayısıyla $\mathfrak{M}$, $\mathfrak{N}$ içine gömülür.
:::

@fig:mcat-prime kurmayı ve bir dönüşümün genişletilmesini gösterir.

::: figure fig:mcat-prime {fig=f8-mcat-prime width=0.95}
$A$ üzerinde bir modelin adım adım kurulması ve bir $f$ dönüşümünün adımlar boyunca genişletilmesi. Her yeni $a_\alpha$ elemanının, solundaki parça üzerindeki tipi yalıtılmıştır, dolayısıyla görüntüsü $\mathfrak{N}$ içinde bulunabilir. Resim üç adım gösterir. Kurma, limit ordinallerin içinden geçerek sürebilir.
:::

Şeklin alt satırı $\mathfrak{N}$'nin bir parçasını dışarıda bırakabilir: dönüşüm bir gömmedir ve örten olmayabilir. Ayrıca 1. maddenin kurulmuş modeli verilen bir modelin *içinde* bulduğuna dikkat edin. $\mathfrak{M}$'nin hiçbir has elemanter alt yapısı $A$'yı içermiyorsa $\mathfrak{M}$'nin kendisi $A$ üzerinde kurulmuştur. Kısım 11.8 bunu kullanır.

::: example ex:mcat-acf-prime (Bir cisimde bağımsız sayılar)
$K$ karakteristiği $0$ olan cebirsel kapalı bir cisim ve $A = \{t_1, \dots, t_n\} \subseteq K$ cebirsel bağımsız olsun. $k = \mathbb{Q}(t_1, \dots, t_n)$ ve $k^{\mathrm{alg}}$, bunun $K$ içindeki cebirsel kapanışı olsun.

*Her adım.* $b \in k^{\mathrm{alg}}$'nin $k$ üzerindeki minimal polinomu $m(X)$ olsun. Onu ortak bir paydayla çarptıktan sonra $m(b) = 0$, parametreleri $t_1, \dots, t_n$ olan bir $\theta(x)$ formülüne dönüşür. $\{h \in k[X] : h(b) = 0\}$ kümesi $m$'nin ürettiği idealdir. @prop:mtyp-prime-ideals gereğince $k$ üzerindeki bir tipi böyle bir ideal belirler, dolayısıyla $\theta$, $\operatorname{tp}(b / A)$'yı yalıtır. Örneğin $x^2 = t_1$, $t_1$'in bir karekökünün tipini yalıtır ve iki kökün tipi aynıdır.

*Model.* $k^{\mathrm{alg}}$ cismi cebirsel kapalıdır, dolayısıyla $K$'nin bir elemanter alt yapısıdır. Sayılabilirdir. $A$ dışındaki elemanlarını $a_0, a_1, a_2, \dots$ olarak listeleyin. Her $a_i$, $k$ üzerinde, dolayısıyla $A \cup \{a_0, \dots, a_{i-1}\}$'in ürettiği daha büyük cisim üzerinde de cebirseldir. Yukarıdaki akıl yürütme, bu küme üzerindeki tipinin yalıtılmış olduğunu gösterir. Demek ki $k^{\mathrm{alg}}$, $A$ üzerinde kurulmuştur ve $A$ üzerindeki asal modeldir.

*Neyin girmediği.* $s \in K$, $k$ üzerinde aşkınsa $s$, $A$ üzerinde tanımlanan hiçbir sonlu kümenin içinde değildir (@thm:acfm-closure). Demek ki $A$ üzerinde $s$ hakkında doğru olan her formül sonlu tümleyenli bir küme tanımlar (@cor:acfm-line). Bu formül $k^{\mathrm{alg}}$'nin bazı elemanları hakkında da doğrudur, dolayısıyla hiçbir formül $s$'nin tipini yalıtmaz.
:::

## Doygun modeller

Tiplerin sayısı doygun modellerin büyüklüğünü de sınırlar. Düzenli sayılamaz büyüklükler için her zaman bir tane vardır.

::: theorem thm:mcat-saturated (Doygun modeller)
$T$ sayılabilir bir dilde ω-kararlı bir teori ve $\kappa$ düzenli bir sayılamaz kardinal olsun. O zaman $T$'nin $\kappa$ büyüklüğünde doygun bir modeli vardır.
:::

::: proof
@thm:morr-totally-transcendental gereğince $T$ $\kappa$-kararlıdır. $\kappa$ büyüklüğündeki modellerden bir $(\mathfrak{M}_\alpha)_{\alpha < \kappa}$ elemanter zinciri kurarız. $\mathfrak{M}_0$, $\kappa$ büyüklüğünde herhangi bir model olsun. $\mathfrak{M}_\alpha$ verilmişse $\lvert S_1(M_\alpha) \rvert \leq \kappa$ olur. Demek ki @prop:mtyp-realize önermesinin 2. maddesi gereğince $\mathfrak{M}_\alpha$'nın, $S_1(M_\alpha)$ içindeki bütün tipleri gerçekleyen, $\kappa$ büyüklüğünde bir $\mathfrak{M}_{\alpha + 1}$ elemanter genişlemesi vardır. Bir limit ordinalde birleşimi alın. Büyüklüğü en çok $\kappa \cdot \kappa = \kappa$'dır.

$\mathfrak{M}$ zincirin birleşimi olsun. $T$'nin $\kappa$ büyüklüğünde bir modelidir (@thm:mstr-elementary-chain). $B \subseteq M$, $\lvert B \rvert < \kappa$ ve $p \in S_1(B)$ olsun. Her $b \in B$ bir $M_{\alpha(b)}$ içindedir. $\kappa$ düzenli olduğundan $\alpha(b)$ ordinallerinin bir $\alpha < \kappa$ sınırı vardır (@lem:cof-bounded). Demek ki $B \subseteq M_\alpha$ olur. $p$ tipi $S_1(M_\alpha)$ içinde bir tipe genişler ve bu tip $\mathfrak{M}_{\alpha + 1}$ içinde gerçeklenir. Demek ki $\mathfrak{M}$ doygundur.
:::

$T$ düzenli bir sayılamaz $\kappa$ için $\kappa$-kategorik ise $\kappa$ büyüklüğündeki tek modeli doygundur. Morley teoreminin aşağıdaki ispatının bu teoreme ihtiyacı yoktur. O ispat, düzenli olmayanlar da içinde olmak üzere bütün sayılamaz $\kappa$'ları ele almak zorundadır.

::: check chk:mcat-prime

1. $T$ sonsuz kümelerin teorisi ve $A$, bir modelin sonsuz bir alt kümesi olsun. $A$ üzerindeki asal model nedir?
2. Dönüşümlerin genişletilmesi için $a_\alpha$'nın tipi neden yalnızca $A$ üzerinde değil de $A_\alpha$ üzerinde yalıtılmış olmak zorundadır?
3. @thm:mcat-saturated ispatı $\kappa$'nın düzenli olduğunu nerede kullanır?
:::
