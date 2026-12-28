---
title: Belirlenmişlik ne verir
source: content/F9-forcing/11-descriptive-determinacy/08-dsdt-determinacy.md
source_hash: "53143d3e"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Gerçek sayı kümelerini inceleyen biri oyunlarla neden ilgilensin? Bir $A$ kümesinin birçok özelliği için öyle bir oyun vardır ki, bir kazanma stratejisi $A$'nın bu özelliği taşıdığının *ispatıdır*. Bu kısım böyle iki oyun gösterir. Kısım, gerçek sayı kümeleri için sayılabilir seçimle birlikte ZF'de çalışır.

## Mükemmel kümeler için oyun

$A \subseteq \mathcal{C}$ olsun. *Mükemmel küme oyununda* oyuncu I, bitlerden oluşan sonlu bir $s_0$ dizisi yazar; bu dizi boş olabilir. Oyuncu II bir $b_0$ biti yazar. Sonra I sonlu bir $s_1$ dizisi, II de bir $b_1$ biti yazar ve oyun böyle sürer. Sonuç şudur:

$$ x = s_0{}^\frown b_0{}^\frown s_1{}^\frown b_1{}^\frown s_2{}^\frown \cdots \in \mathcal{C} , $$ {#eq:dsdt-perfect-play}

ve $x \in A$ ise I kazanır. Yani yolun nereye gideceğine tekrar tekrar II karar verir.

::: theorem thm:dsdt-perfect-set-game (Mükemmel küme oyunu)
1. Ancak ve ancak $A$'nın mükemmel bir alt kümesi varsa oyuncu I'in bir kazanma stratejisi vardır.
2. Ancak ve ancak $A$ sayılabilirse oyuncu II'nin bir kazanma stratejisi vardır.
:::

::: proof
1. $\tau$, I'in bir kazanma stratejisi olsun. Her $z \in \mathcal{C}$ için II, $z$'nin bitlerini oynasın ve sonuç $f(z)$ olsun. O zaman $f(z) \in A$ olur. $z$ ve $z'$ ilk kez $n$ yerinde ayrılıyorsa, oynanışlar $s_n$'ye kadar (o da içinde) aynıdır ve sonra ayrılır. Demek ki $f$ birebirdir ve süreklidir. Öyleyse $f(\mathcal{C})$, $A$'nın mükemmel bir alt kümesidir. Tersine, $P \subseteq A$ mükemmel olsun. Oyuncu I, her hamlesinden sonra $0$ ve $1$ cevaplarının her ikisinin de $[p] \cap P \ne \emptyset$ olan sonlu bir $p$ dizisine götürmesine dikkat eder. Bunu yapabilir: $[p] \cap P \ne \emptyset$ ise bu kümenin iki noktası vardır ve I, bunların ayrıldığı ilk yere kadar oynar. Sonunda $x$, kapalı $P$ kümesinin noktalarının bir limitidir, dolayısıyla $x \in P \subseteq A$ olur.

2. $A = \{a_0, a_1, \dots\}$ olsun. Oyuncu II, $b_n$ hamlesinde $a_n$'nin bu yerde taşımadığı biti yazar. Demek ki bütün $n$ için $x \ne a_n$ olur. Tersine, $\rho$, II'nin bir kazanma stratejisi olsun. $\rho$'ya uyan ve hamle sırasının I'de olduğu $p$ konumlarını ele alalım. $p$'de yazılmış bitler $x$'in bir başlangıç dilimini oluşturuyorsa $p$'ye $x$ için *iyi* diyelim. Boş konum her $x$ için iyidir. $x$ için iyi olan her konumun, onu bir tur uzatan ve $x$ için iyi olan daha uzun bir konumu olduğunu varsayalım. O zaman $x$, $\rho$'ya uyan bir oynanışın sonucudur, dolayısıyla $x \notin A$ olur. Demek ki her $x \in A$ için, $x$ için iyi olan öyle bir $p$ vardır ki $p$'nin bir turluk hiçbir uzatması $x$ için iyi değildir.

   Böyle bir $p$, $x$'i belirler. $n$, $p$'de yazılmış bitlerin sayısı olsun. Her $i \ge 0$ için oyuncu I, $x_n, \dots, x_{n + i - 1}$ yazabilirdi. $\rho$'nun $b$ cevabı $x_{n + i}$ değildir, çünkü öyle olsaydı yeni konum $x$ için iyi olurdu. Demek ki $x_{n + i} = 1 - b$ olur. Bu, $p$ ve $\rho$'dan $x_n, x_{n + 1}, \dots$ değerlerini birbiri ardına hesaplar. Yalnızca sayılabilir çoklukta $p$ konumu vardır, dolayısıyla $A$ sayılabilirdir.
:::

## Banach ve Mazur'un oyunu

$A \subseteq \mathcal{N}$ olsun. Şu oyuna **Banach-Mazur oyunu** (Banach-Mazur game) denir: oyuncular sırayla sayılardan oluşan, *boş olmayan* sonlu $s_0, s_1, s_2, \dots$ dizilerini yazar. Oyuncu I başlar. $x = s_0{}^\frown s_1{}^\frown s_2{}^\frown \cdots$ noktası $A$'da ise I kazanır. Başka bir deyişle: oyuncular, her biri bir öncekinin içinde olan temel açık kümeler seçer ve I, ortak noktanın $A$'da olmasını ister (@fig:dsdt-banach-mazur).

::: figure fig:dsdt-banach-mazur {fig=f9-dsdt-banach-mazur width=0.95}
Bir doğru üzerinde Banach ve Mazur'un oyunu. Aralıklar bir noktaya küçülür. II, hamlelerinin her birinde hiçbir yerde yoğun olmayan bir $F_n$ kümesinden (çarpılar) kaçınır, dolayısıyla nokta $\bigcup_n F_n$ kümesinin dışındadır.
:::

::: example ex:dsdt-bm-strategy (Birinci kategoriden bir küme için strateji)
$A$, içinde $0$'ın yalnızca sonlu kez geçtiği $x \in \mathcal{N}$ noktalarının kümesi olsun. O zaman $A = \bigcup_n F_n$ olur; burada $F_n$, bütün $i \ge n$ için $x_i \ne 0$ olan $x$'lerin kapalı kümesidir. Her $F_n$ hiçbir yerde yoğun değildir, dolayısıyla $A$ birinci kategoridendir. Oyuncu II her zaman $(0)$ dizisini yazar. O zaman $x$ sonsuz çoklukta sıfır içerir, dolayısıyla II kazanır.
:::

::: theorem thm:dsdt-banach-mazur (Banach ve Mazur)
1. Ancak ve ancak $A$ birinci kategoriden ise oyuncu II'nin bir kazanma stratejisi vardır.
2. Ancak ve ancak en az bir sonlu $s$ dizisi için $[s] \setminus A$ birinci kategoriden ise oyuncu I'in bir kazanma stratejisi vardır.
:::

::: proof
1. $F_n$ kümeleri kapalı ve hiçbir yerde yoğun olmayan kümeler olmak üzere $A \subseteq \bigcup_n F_n$ olsun. Oyuncu II, $n$ numaralı hamlesinde $p$ konumunu, $[p'] \cap F_n = \emptyset$ olan daha uzun bir $p'$ dizisine uzatır. Demek ki $x \notin A$ olur. Tersine, $\rho$, II'nin bir kazanma stratejisi olsun. Son ispattaki gibi, her $x \in A$ için, $x$ için iyi olan ve $x$ için iyi olan bir turluk hiçbir uzatması bulunmayan bir $p$ konumu vardır. $K_p$, $p$ için bu özelliği taşıyan bütün $x$'lerin kümesi olsun. Demek ki $A \subseteq \bigcup_p K_p$ olur ve bu sayılabilir bir birleşimdir. $K_p$'nin hiçbir yerde yoğun olmadığını gösterelim. $q$, $p$'de yazılmış dizi olsun. O zaman $K_p \subseteq [q]$ olur. $t$, $q$'nun herhangi bir öz uzatması olsun. I, $t$'nin geri kalanını yazarsa $\rho$ bir $u$ ile cevap verir. Yeni konum her $x \in [t^\frown u]$ için iyidir. Demek ki $[t^\frown u] \cap K_p = \emptyset$ olur. Öyleyse boş olmayan her açık küme, $K_p$ ile kesişmeyen, boş olmayan bir açık küme içerir.

2. $\tau$, I'in bir kazanma stratejisi, $s$ de onun ilk hamlesi olsun. Bundan sonra II başlar, I ise $\tau$ ile cevap verir ve her zaman $A$'nın bir noktasını elde eder. Demek ki $[s]$ içinde, II'nin başladığı ve $[s] \setminus A$ kümesinin bir noktasını istediği oyunda öbür oyuncunun bir kazanma stratejisi vardır. Madde 1 gereğince bu küme birinci kategoridendir. Tersine, $[s] \setminus A$ birinci kategoriden olsun. $s$'yi daha uzun alabiliriz, dolayısıyla $s \ne \emptyset$ olsun. Oyuncu I, $s$ yazar. Ondan sonra madde 1'deki stratejiyle $[s] \setminus A$ kümesinden kaçınır.
:::

Her iki oyun da $\omega$ üzerinde oyunlardır. Sonlu dizileri numaralarız ve oyuncu numarayı söyler. II'nin bir bit yazması gerekiyorsa herhangi bir sayı söyler ve yalnızca bu sayının tek mi çift mi olduğu önemlidir. Demek ki $A$ için mükemmel küme oyunu bir $G(B)$ oyunudur; burada $B$, $A$'nın sürekli bir dönüşüm altındaki ters görüntüsüdür. Aynısı öbür oyun için de doğrudur. Bu bir yöntem verir:

::: corollary cor:dsdt-regularity-from-games (Belirlenmişlik düzenlilik verir)
$\Gamma$, $n \ge 1$ olmak üzere $\boldsymbol{\Sigma}^1_n$ veya $\boldsymbol{\Pi}^1_n$ sınıflarından biri ya da bütün gerçek sayı kümelerinin sınıfı olsun. Her $B \in \Gamma$ için $G(B)$ belirlenmişse, $\Gamma$ içindeki her küme mükemmel küme özelliğini ve Baire özelliğini taşır.
:::

::: proof
*Mükemmel alt kümeler.* $A \subseteq \mathcal{C}$ için bu, @thm:dsdt-perfect-set-game ile verilir. Bir $A \subseteq \mathcal{N}$ kümesini $\mathcal{C}$ içine, $x$'i $x_0$ tane bir, bir sıfır, $x_1$ tane bir, bir sıfır ve böyle devam ederek yazan $e$ dönüşümüyle taşırız. Bu $e$, $\mathcal{N}$'den sonsuz çoklukta sıfır içeren bit dizilerinin kümesine bir homeomorfizmadır. @prop:dsdt-closure gereğince $e(A)$, $\Gamma$ içindedir. $e(A)$'nın mükemmel bir alt kümesi kompakttır, dolayısıyla $e$ altındaki ters görüntüsü $A$'nın mükemmel bir alt kümesidir.

*Baire özelliği.* $A \in \Gamma$ olsun ve $U$, $[s] \setminus A$ kümesi birinci kategoriden olan bütün $[s]$'lerin birleşimi olsun. O zaman $U \setminus A$, sayılabilir bir birleşim olarak birinci kategoridendir. $A \setminus U$ için Banach-Mazur oyununu oynarız. I'in bir kazanma stratejisi olsaydı, en az bir $s$ için $[s] \setminus (A \setminus U)$ birinci kategoriden olurdu. O zaman $[s] \setminus A$ birinci kategoridendir, dolayısıyla $[s] \subseteq U$ olur ve $[s] \setminus (A \setminus U) = [s]$ birinci kategoridendir; bu ise yanlıştır. Demek ki II'nin bir kazanma stratejisi vardır ve $A \setminus U$ birinci kategoridendir. Öyleyse $A \mathbin{\triangle} U$ birinci kategoridendir.
:::

::: definition def:dsdt-ad (Belirlenmişlik aksiyomu)
Her $A \subseteq \mathcal{N}$ kümesi için $G(A)$ oyununun belirlenmiş olduğunu söyleyen aksiyoma **belirlenmişlik aksiyomu** (axiom of determinacy) denir ve bu aksiyom $\mathsf{AD}$ ile gösterilir.
:::

::: theorem thm:dsdt-ad (Belirlenmişliğin sonuçları)
$\mathsf{AD}$ ile birlikte ZF şunları ispatlar:

1. boş olmayan gerçek sayı kümelerinin her sayılabilir ailesinin bir seçim fonksiyonu vardır;
2. her gerçek sayı kümesi mükemmel küme özelliğini ve Baire özelliğini taşır;
3. her $A \subseteq \mathcal{C}$ kümesi ölçülebilirdir;
4. bütün gerçek sayıların kümesinin hiçbir iyi sıralaması yoktur, dolayısıyla seçim aksiyomu yanlıştır.
:::

::: proof
Madde 1, @exr:dsdt-ad-choice alıştırmasıdır. Demek ki $\mathsf{AD}$ altında bu kısmın kullandığı sayılabilir seçim elimizdedir ve madde 2, @cor:dsdt-regularity-from-games ile verilir. Madde 3, @exr:dsdt-covering-game alıştırmasıdır: orada I, $A$'nın bir noktasını oynamaya çalışır, II ise noktaları küçük ölçülü açık kümelerle örter. Madde 4 için gerçek sayıların bir iyi sıralaması olduğunu varsayalım. O zaman @prop:dsdt-undetermined ispatındaki özyineleme çalışır, çünkü stratejiler gerçek sayılarla kodlanır ve her seçimde en küçük oynanış alınabilir. Demek ki belirlenmiş olmayan bir oyun vardır. Doğrudan akıl yürütme @exr:dsdt-ad-no-wellorder alıştırmasındadır.
:::

Madde 2'nin kardinaller için bir sonucu vardır. $\mathsf{AD}$ altında $\omega_1$'den gerçek sayılara birebir fonksiyon yoktur: görüntüsü sayılamaz olurdu, dolayısıyla mükemmel bir alt kümesi olurdu ve o zaman bütün gerçek sayıların bir iyi sıralaması olurdu. Demek ki $\omega_1$ ve $2^\omega$, karşılaştırılamayan iki sayılamaz kardinaldir.

Öyleyse $\mathsf{AD}$ iyi bir aksiyom mudur? Bütün kümeler için bir aksiyom olarak seçim aksiyomuna mal olur ve bu yüksek bir bedeldir. Bu yüzden Mycielski ve Steinhaus'un önerisi [@mycielskisteinhaus1962] bugün başka bir biçimde kullanılır. Evren için ZFC'yi koruruz ve belirlenmişliği yalnızca *tanımlanabilir* gerçek sayı kümeleri için isteriz. Projektif kümeler için onu $\mathbf{V}$ içinde okuruz. Ayrıca $\mathsf{AD}$'nin $\mathbf{L}(\mathbb{R})$ iç modelinde doğru olup olmadığını sorarız (@def:cstr-relative). Bu model bütün gerçek sayıları ve onlardan inşa edebildiğimiz bütün kümeleri içerir. $\mathsf{AD}$ orada doğruysa, model gerçek sayıların hiçbir iyi sıralamasını içermez.

## Solovay'ın modeli

Bütün gerçek sayı kümeleri için düzenlilik oyunlar olmadan da mümkündür. Bunu zorlama verir.

::: theorem thm:dsdt-solovay (Solovay)
ZFC'nin, erişilemez bir kardinal içeren sayılabilir geçişken bir modeli olduğunu varsayalım. O zaman:

1. ZFC'nin öyle bir sayılabilir geçişken modeli vardır ki içinde her projektif gerçek sayı kümesi ölçülebilirdir, Baire özelliğini taşır ve mükemmel küme özelliğini taşır;
2. bağımlı seçimle birlikte ZF'nin öyle bir sayılabilir geçişken modeli vardır ki içinde *her* gerçek sayı kümesi bu üç özelliği taşır.
:::

Bu teoremi yalnızca ifade ediyoruz [@solovay1970]. İlk model, Kısım 7.7'deki gibi, erişilemez kardinalin altındaki bütün ordinalleri sayılabilir yapan bir kısmi sıralı kümeyle elde edilen bir jenerik genişlemedir. İkincisi onun bir iç modelidir. Erişilemez kardinal atılamaz: bağımlı seçimle birlikte ZF'nin, her gerçek sayı kümesinin ölçülebilir olduğu bir modelinden, ZFC'nin erişilemez bir kardinal içeren bir modelini elde ederiz. Ama Baire özelliği için hiçbir büyük kardinal gerekmez. Her iki sonuç da Saharon Shelah'a aittir [@shelah1984].

::: check chk:dsdt-determinacy
1. $A = \mathcal{C}$ için mükemmel küme oyununda I'in bütün kazanma stratejilerini betimleyin.
2. Banach-Mazur oyununda diziler neden boş olmamalıdır?
3. $A$, Banach-Mazur oyunu belirlenmiş olmayan bir küme olsun. $A$ için Baire özelliği hakkında ne biliyorsunuz?
4. $\mathsf{AD}$, $G_X(A)$ oyununun her $X$ kümesi için belirlenmiş olduğunu söyler mi? $X$ üzerindeki bir oyunun bir seçim önermesi olduğu bir $X$ kümesi verin.
:::
