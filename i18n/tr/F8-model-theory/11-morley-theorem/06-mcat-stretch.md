---
title: "Bütün sayılamaz büyüklüklere"
source: content/F8-model-theory/11-morley-theorem/06-mcat-stretch.md
source_hash: "454e66a7"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Elimizde, sayılabilir sonsuz bir tanımlanabilir kümesi olan $\aleph_1$ büyüklüğünde bir model var. Şimdi daha büyük herhangi bir büyüklükte, aynı sayılabilir kümeyle, bir model istiyoruz. Bunun için $T$'nin ω-kararlı olduğunu kullanırız. Model büyümelidir, ama yalnızca sayılabilir formül kümeleri için yeni bir şey getirmeyen elemanlarla.

::: lemma lem:mcat-careful-extension (Özenli genişlemeler)
$T$ sayılabilir bir dilde ω-kararlı bir teori ve $\mathfrak{M}$, $T$'nin sayılamaz bir modeli olsun. O zaman $\mathfrak{M}$'nin $N \neq M$ ve $\lvert N \rvert = \lvert M \rvert$ olan ve şu özelliği taşıyan bir $\mathfrak{N}$ elemanter genişlemesi vardır: $w = (w_1, \dots, w_n)$ değişkenlerindeki $\mathcal{L}(M)$-formüllerinden oluşan sayılabilir bir $\Gamma(w)$ kümesi $\mathfrak{N}$ içinde gerçekleniyorsa $\mathfrak{M}$ içinde de gerçeklenir.
:::

::: proof
**Ayrılmayan bir formül.** Bu ispatta, tek değişkenli bir formülün $\mathfrak{M}$ içinde sayılamaz sayıda çözümü varsa ona *büyük* diyelim. Hiçbir $\psi(x)$ $\mathcal{L}(M)$-formülü için $\varphi \wedge \psi$ ile $\varphi \wedge \neg \psi$'nin ikisi birden büyük olmayacak biçimde büyük bir $\varphi(x)$ $\mathcal{L}(M)$-formülü olduğunu öne sürüyoruz.

Böyle olmadığını varsayalım. O zaman her büyük formül iki büyük formüle ayrılır. $M$ sayılamaz olduğundan büyük olan $x = x$ ile başlarız ve sıfır ve birlerden oluşan her sonlu $s$ dizisi için büyük bir $\varphi_s$ formülü elde ederiz; bu formüller şunları sağlar:
$$ \varphi_{s0} = \varphi_s \wedge \psi_s \quad\text{ve}\quad \varphi_{s1} = \varphi_s \wedge \neg \psi_s . $$
Sayılabilir sayıda $s$ dizisi vardır, dolayısıyla bütün $\varphi_s$'lerin parametreleri sayılabilir bir $A \subseteq M$ kümesinin içindedir. $\operatorname{Th}(\mathfrak{M}_A)$ teorisi için @lem:omty-binary-tree gereğince $\lvert S_1(A) \rvert = 2^{\aleph_0}$ olur. Bu, $T$'nin ω-kararlı olmasıyla çelişir.

**Yeni elemanın tipi.** Böyle bir $\varphi$ formülünü sabit tutalım. $p$, $\varphi \wedge \neg \psi$ büyük olmayacak biçimdeki bütün $\psi(x)$ $\mathcal{L}(M)$-formüllerinin kümesi olsun. Sözle: $\psi$, en çok sayılabilir sayıda istisna dışında, $\varphi$'nin $\mathfrak{M}$ içindeki bütün çözümleri için doğrudur.

*(+) Her sayılabilir $\Delta \subseteq p$ kümesi için, $\varphi$'yi ve $\Delta$'nın bütün formüllerini sağlayan bir $c' \in M$ vardır.* Her $\psi \in \Delta$, $\varphi$'nin sayılabilir sayıda çözümünü dışlar, dolayısıyla hepsi birlikte sayılabilir sayıda çözüm dışlar. Ama $\varphi$'nin sayılamaz sayıda çözümü vardır.

(+) gereğince $p$'nin her sonlu parçasının bir çözümü vardır. Her $\psi$ için $\varphi \wedge \psi$ ile $\varphi \wedge \neg \psi$'den en az biri büyük değildir, dolayısıyla $\psi$ ya da $\neg \psi$, $p$ içindedir. Dolayısıyla $p \in S_1(M)$ olur. Her $m \in M$ için $x \neq m$ formülü $p$ içindedir.

**Genişleme.** @prop:mtyp-realize gereğince bir $\mathfrak{M}^* \succcurlyeq \mathfrak{M}$'nin, $p$'yi gerçekleyen bir $c$ elemanı vardır. O zaman $c \notin M$ olur. @thm:mcat-prime-over gereğince $\mathfrak{M}^*$'nin $M \cup \{c\}$'yi içeren ve bu küme üzerinde kurulmuş olan bir $\mathfrak{N}$ elemanter alt yapısı vardır. $\mathfrak{M}$ ve $\mathfrak{N}$, $\mathfrak{M}^*$'nin elemanter alt yapıları olduğundan ve $M \subseteq N$ olduğundan $\mathfrak{M} \preccurlyeq \mathfrak{N}$ olur. Teoremin 4. maddesi gereğince $\lvert N \rvert \leq \lvert M \rvert + \aleph_0 = \lvert M \rvert$ olur.

**Sayılabilir kümeler için yeni bir şey yok.** $b \in N^n$, $\mathcal{L}(M)$-formüllerinden oluşan sayılabilir bir $\Gamma(w)$ kümesinin bütün formüllerini sağlasın. @thm:mcat-prime-over teoreminin 3. maddesi gereğince $b$'nin $M \cup \{c\}$ üzerindeki tipi yalıtılmıştır. Demek ki $\theta(w, c)$ onu yalıtacak biçimde bir $\theta(w, x)$ $\mathcal{L}(M)$-formülü vardır. O zaman şu $\mathcal{L}(M)$-formülleri $c$ hakkında doğrudur, dolayısıyla $p$ içindedir:
$$ \exists w \, \theta(w, x) \quad\text{ve}\quad \forall w \, (\theta(w, x) \to \gamma(w)) \text{, şunların her biri için: } \gamma \in \Gamma . $$
Bunlar sayılabilir sayıdadır. (+) gereğince bir $c' \in M$ hepsini sağlar. Birinci formül gereğince $M$ içinde $\mathfrak{M} \models \theta(b', c')$ olan bir $b'$ sıralısı vardır. Öbürleri gereğince $b'$, $\mathfrak{M}$ içinde her $\gamma \in \Gamma$'yı sağlar.
:::

$\aleph_0$ sayısı iki kez girer. $\Gamma$ kümesi sayılabilirdir ve $p$'deki her formülün istisnaları sayılabilirdir. @ex:mcat-pair-classes örneğinin $\lvert C_0 \rvert = \aleph_0$ ve $\lvert C_1 \rvert = \aleph_1$ olan iki sınıfı için bir formül, ancak ve ancak $C_1$'in sonlu sayıda elemanı dışında hepsi için geçerliyse büyüktür. Yeni $c$ elemanı, olması gerektiği gibi, $C_1$ sınıfına girer.

::: theorem thm:mcat-stretch (Bir modelin uzatılması)
$T$ sayılabilir bir dilde ω-kararlı bir teori olsun. $\mathfrak{M}$, $T$'nin sayılamaz bir modeli ve $\varphi(x)$, $\varphi(\mathfrak{M})$ sayılabilir sonsuz olan bir $\mathcal{L}(M)$-formülü olsun. O zaman her $\kappa \geq \lvert M \rvert$ kardinali için $\mathfrak{M}$'nin, $\kappa$ büyüklüğünde ve $\varphi(\mathfrak{K}) = \varphi(\mathfrak{M})$ olan bir $\mathfrak{K}$ elemanter genişlemesi vardır.
:::

::: proof
$\mathfrak{M}_0 = \mathfrak{M}$ olan bir $(\mathfrak{M}_\alpha)_{\alpha < \kappa}$ elemanter zinciri kurarız. $\mathfrak{M}_{\alpha + 1}$, $\mathfrak{M}_\alpha$'nın @lem:mcat-careful-extension lemmasındaki gibi bir genişlemesi olsun; limit ordinallerde birleşimi alın. Tümevarımla $\lvert M_\alpha \rvert \leq \lvert M \rvert + \lvert \alpha \rvert \leq \kappa$ olur.

*İddia: $\mathcal{L}(M)$-formüllerinden oluşan ve $\mathfrak{M}_\alpha$ içinde gerçeklenen her sayılabilir $\Gamma(w)$ kümesi $\mathfrak{M}$ içinde gerçeklenir.* $\alpha$ üzerinde tümevarım kullanırız. $\alpha = 0$ için gösterilecek bir şey yoktur. $\Gamma$, $\mathfrak{M}_{\alpha + 1}$ içinde gerçekleniyorsa lemma gereğince $\mathfrak{M}_\alpha$ içinde, dolayısıyla tümevarım gereğince $\mathfrak{M}$ içinde gerçeklenir. $\alpha$ bir limit ordinalse ve $b$, $\Gamma$'yı $\mathfrak{M}_\alpha$ içinde gerçekliyorsa, $b$ en az bir $\beta < \alpha$ için $M_\beta$ içindedir ve $\Gamma$'yı $\mathfrak{M}_\beta$ içinde gerçekler.

Şimdi $\Gamma(x)$, $\varphi(x)$'ten ve bütün $b \in \varphi(\mathfrak{M})$ için $x \neq b$ formüllerinden oluşsun. Bu küme sayılabilirdir ve $\mathfrak{M}$ içinde gerçeklenmez. Demek ki hiçbir $\mathfrak{M}_\alpha$ içinde gerçeklenmez ve $\varphi(\mathfrak{M}_\alpha) = \varphi(\mathfrak{M})$ olur. $\mathfrak{K}$ zincirin birleşimi olsun. O zaman $\varphi(\mathfrak{K}) = \varphi(\mathfrak{M})$ olur. $\kappa$ adım vardır ve her adım bir eleman ekler, dolayısıyla $\lvert K \rvert = \kappa$ olur.
:::

## Vaught çifti yok

Geriye, $\kappa$ büyüklüğünde, karşıt türden bir model bulmak kalır.

::: lemma lem:mcat-large-sets (Büyük tanımlanabilir kümeleri olan bir model)
$T$, sayılabilir bir dilde sonsuz modelleri olan tam bir teori ve $\kappa$ sayılamaz bir kardinal olsun. O zaman $T$'nin $\kappa$ büyüklüğünde, her sonsuz tanımlanabilir kümesinin büyüklüğü $\kappa$ olan bir $\mathfrak{M}$ modeli vardır.
:::

::: proof
$\kappa$ büyüklüğündeki modellerden, limit ordinallerde birleşimlerle, bir $(\mathfrak{M}_\alpha)_{\alpha < \kappa}$ elemanter zinciri kurarız. $\mathfrak{M}_\alpha$ verilmişse, $\varphi(\mathfrak{M}_\alpha)$ sonsuz olan her $\varphi(x)$ $\mathcal{L}(M_\alpha)$-formülü için, $\varphi(x)$'ten ve $M_\alpha$ içindeki bütün $b$ sıralıları için $x \neq b$ formüllerinden oluşan kümeyi alın. Bunlardan alınan herhangi sonlu sayıda formülün ortak bir çözümü vardır. Böyle en çok $\kappa$ küme vardır, dolayısıyla @prop:mtyp-realize önermesinin 2. maddesi gereğince hepsi $\kappa$ büyüklüğünde bir $\mathfrak{M}_{\alpha + 1}$ elemanter genişlemesinde gerçeklenir.

$\mathfrak{M}$ birleşim olsun. Büyüklüğü $\kappa \cdot \kappa = \kappa$'dır. $\varphi(\mathfrak{M})$ sonsuz olsun. $\varphi$'nin parametreleri bir $M_\alpha$ içindedir ve her $\beta \geq \alpha$ için $\varphi(\mathfrak{M}_\beta)$ sonsuzdur. Demek ki $\varphi$, $\alpha \leq \beta < \kappa$ olan her $\beta$ adımında yeni bir çözüm alır. Bunlar $\kappa$ tane çözümdür.
:::

::: corollary cor:mcat-no-pair (Vaught çifti yok)
$T$, sayılabilir bir dilde sonsuz modelleri olan tam bir teori olsun. $T$ en az bir sayılamaz $\kappa$ için $\kappa$-kategorik ise $T$'nin Vaught çifti yoktur.
:::

::: proof
@thm:mcat-omega-stable gereğince $T$ ω-kararlıdır. $T$'nin bir Vaught çifti olduğunu varsayalım. @thm:mcat-two-cardinal gereğince sayılabilir sonsuz bir tanımlanabilir kümesi olan $\aleph_1$ büyüklüğünde bir model vardır. @thm:mcat-stretch gereğince $\kappa$ büyüklüğünde böyle bir $\mathfrak{K}$ modeli vardır. $\mathfrak{M}$, @lem:mcat-large-sets lemmasının modeli olsun. Bir $\mathfrak{K} \to \mathfrak{M}$ izomorfizması tanımlanabilir kümeleri tanımlanabilir kümelere götürür, ama $\mathfrak{M}$'nin sayılabilir sonsuz bir tanımlanabilir kümesi yoktur. Demek ki $\kappa$ büyüklüğündeki bu iki model izomorf değildir.
:::

İspatın kategorikliği kullanan kısmı burada biter. Bundan sonra $T$'nin ω-kararlı olduğunu ve Vaught çifti olmadığını biliriz ve $\kappa$ büyüklüğünü unuturuz.

::: check chk:mcat-stretch

1. @lem:mcat-careful-extension ispatında her $m \in M$ için $x \neq m$ neden $p$ içindedir?
2. Lemmada $\mathfrak{M}$ neden sayılamaz olmak zorundadır?
3. @cor:mcat-no-pair ispatında neden, parametreleri ne olursa olsun, *her* sonsuz tanımlanabilir kümenin büyük olduğu bir modele ihtiyacımız vardır?
:::
