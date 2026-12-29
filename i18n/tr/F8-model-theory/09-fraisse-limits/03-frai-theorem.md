---
title: "Fraïssé teoremi"
source: content/F8-model-theory/09-fraisse-limits/03-frai-theorem.md
source_hash: "c7f7d8f3"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

@thm:frai-age ispatı, yaşı verilmiş bir yapı kurar, ama yapı seçimlere bağlıdır. Sonlu doğrusal sıralamalar için $\mathbb{N}$, $\mathbb{Z}$ ya da $\mathbb{Q}$ verebilir. Bunların arasında en iyisi $\mathbb{Q}$'dur: her sonlu parça onun içinde olanaklı her yolla genişler. Sınıfın bir özelliği daha bu en iyi yapının var olmasını sağlar ve o zaman bu yapı tektir.

## Amalgamlama

::: definition def:frai-amalgamation (Amalgamlama ve Fraïssé sınıfları)
$\mathcal{K}$, sonlu üreteçli $\mathcal{L}$-yapılarının boş olmayan ve izomorfizma altında kapalı bir sınıfı olsun.

1. Herhangi $\mathfrak{A}, \mathfrak{B}_1, \mathfrak{B}_2 \in \mathcal{K}$ ve $f_1 \colon \mathfrak{A} \to \mathfrak{B}_1$ ve $f_2 \colon \mathfrak{A} \to \mathfrak{B}_2$ gömmeleri için, $g_1 \circ f_1 = g_2 \circ f_2$ olan bir $\mathfrak{C} \in \mathcal{K}$ ve $g_1 \colon \mathfrak{B}_1 \to \mathfrak{C}$ ve $g_2 \colon \mathfrak{B}_2 \to \mathfrak{C}$ gömmeleri varsa $\mathcal{K}$'nin **amalgamlama özelliği** (amalgamation property) vardır.
2. $\mathcal{K}$'nin sayılabilir sayıda izomorfizma tipi varsa ve kalıtsallık, ortak gömme ve amalgamlama özellikleri varsa $\mathcal{K}$ bir **Fraïssé sınıfı**dır (Fraïssé class).

:::

$\mathfrak{C}$ yapısı, $\mathfrak{B}_1$ ile $\mathfrak{B}_2$'nin $\mathfrak{A}$ üzerinde bir *amalgam*ıdır. Yeniden adlandırarak sık sık $\mathfrak{A}$'nın ikisinin de bir alt yapısı olduğunu ve $f_1$ ile $f_2$'nin içerme dönüşümleri olduğunu varsayabiliriz. Amalgam, $\mathfrak{A}$'nın dışında, $\mathfrak{B}_1$'in elemanlarını $\mathfrak{B}_2$'nin elemanlarıyla özdeşleştirebilir; tanım buna izin verir.

Ortak gömme özelliği, boş yapı üzerinde amalgamlama gibi görünür. $\mathcal{L}$'nin bir sabiti varsa ve boş kümenin ürettiği alt yapılar bütün üyeler için izomorfsa, bu ortak alt yapı üzerinde amalgamlama ortak gömmeyi verir. Sabitler yoksa boş yapı yoktur ve ortak gömme bundan çıkmaz.

::: example ex:frai-ap-not-jep (Ortak gömme olmadan amalgamlama)
$\mathcal{L}$'nin tekli bir $P$ yüklemi olsun ve $\mathcal{K}$, elemanlarının ya hepsi $P$ içinde olan ya da hiçbiri $P$ içinde olmayan sonlu yapıların sınıfı olsun. $\mathfrak{A} \subseteq \mathfrak{B}_1$ ve $\mathfrak{A} \subseteq \mathfrak{B}_2$ olsun. $\mathfrak{A}$'nın evreni boş değildir, dolayısıyla $\mathfrak{B}_1$'in ve $\mathfrak{B}_2$'nin bütün elemanlarının $P$ içinde olup olmadığına $A$'nın bir elemanı karar verir ve cevap ikisi için aynıdır. $B_1$ ile $B_2$'nin $A$ üzerindeki ayrık birleşimi, $P$ her yerde ya da hiçbir yerde geçerli olmak üzere, bir amalgamdır. Ama $P$ içindeki bir nokta ile $P$ dışındaki bir nokta ortak hiçbir üyenin içinde değildir. Bölüm 4'ün @ex:qelm-empty örneğindeki teorisinin modelleri de aynı iki türdendir.
:::

## Ultrahomojen yapılar

$\mathfrak{M}$ yapısının sonlu üreteçli iki alt yapısı arasındaki her izomorfizma $\mathfrak{M}$'nin bir otomorfizmasına genişliyorsa $\mathfrak{M}$ bir **ultrahomojen yapı**dır (ultrahomogeneous structure). Bölüm 7, kısmi elemanter dönüşümler genişliyorsa bir yapıya homojen der; o dönüşümler bütün formülleri korur, bizimkiler ise yalnızca niceleyicisiz olanları korur. $(\mathbb{Z}, <)$ sıralaması farkı gösterir. $0 \mapsto 0$, $2 \mapsto 1$ dönüşümü sonlu alt yapılar arasında bir izomorfizmadır ve hiçbir otomorfizma onu genişletmez, çünkü $0$ ile $1$ arasında hiçbir şey yoktur. Demek ki $(\mathbb{Z}, <)$ ultrahomojen değildir; $\mathbb{Z}$'nin bir kısmi elemanter dönüşümü ise uzaklıkları korur ve bir kaydırmanın kısıtlamasıdır.

$\mathfrak{M}$ bir yapı, $\mathcal{K}$ yukarıdaki gibi bir sınıf olsun. Aşağıdaki geçerliyse $\mathfrak{M}$'nin $\mathcal{K}$ için *genişletme özelliği* vardır deriz. $\mathfrak{A} \subseteq \mathfrak{B}$, $\mathcal{K}$ içinde ve $f \colon \mathfrak{A} \to \mathfrak{M}$ bir gömme olduğunda, $f$'yi genişleten bir $g \colon \mathfrak{B} \to \mathfrak{M}$ gömmesi vardır.

::: lemma lem:frai-extension-homogeneous (Ultrahomojen olmak genişletme özelliği demektir)
$\mathfrak{M}$ sayılabilir bir yapı olsun.

1. $\mathfrak{M}$, ancak ve ancak $\operatorname{Age}(\mathfrak{M})$ için genişletme özelliğini taşıyorsa ultrahomojendir.
2. $\mathfrak{N}$, $\operatorname{Age}(\mathfrak{N}) \subseteq \operatorname{Age}(\mathfrak{M})$ olan sayılabilir bir yapı olsun ve $\mathfrak{M}$, $\operatorname{Age}(\mathfrak{M})$ için genişletme özelliğini taşısın. O zaman $\mathfrak{N}$'nin $\mathfrak{M}$ içine bir gömmesi vardır.
3. $\mathfrak{M}$ ve $\mathfrak{N}$ sayılabilir ve ultrahomojense ve yaşları aynıysa izomorfturlar.

:::

::: proof
*Ultrahomojenlikten genişletme özelliğine.* $\mathfrak{A} \subseteq \mathfrak{B}$ yaşın içinde ve $f \colon \mathfrak{A} \to \mathfrak{M}$ bir gömme olsun. $\mathfrak{B}$ yaşın içinde olduğundan bir $h \colon \mathfrak{B} \to \mathfrak{M}$ gömmesi vardır. $h(A)$ ve $f(A)$ görüntüleri $\mathfrak{M}$'nin sonlu üreteçli alt yapılarıdır ve $f \circ h^{-1}$, $h(A)$'dan $f(A)$ üzerine bir izomorfizmadır. $\sigma$, $\mathfrak{M}$'nin onu genişleten bir otomorfizması olsun. O zaman $g = \sigma \circ h$, $\mathfrak{B}$'yi gömer ve $a \in A$ için $g(a) = \sigma(h(a)) = f(a)$ elde ederiz.

*Bir adım.* $\mathfrak{M}$'nin $\mathcal{K} = \operatorname{Age}(\mathfrak{M})$ için genişletme özelliğini taşıdığını varsayalım. $\mathfrak{N}$, $\operatorname{Age}(\mathfrak{N}) \subseteq \mathcal{K}$ olan bir yapı, $p$, $\mathfrak{N}$'nin sonlu üreteçli bir $\mathfrak{A}$ alt yapısının $\mathfrak{M}$ içine bir gömmesi ve $n \in N$ olsun. O zaman $\mathfrak{A}' = \langle A \cup \{n\} \rangle$ sonlu üreteçlidir, dolayısıyla $\mathfrak{A} \subseteq \mathfrak{A}'$, $\mathcal{K}$ içindedir. Genişletme özelliği, $\mathfrak{A}'$'nün $\mathfrak{M}$ içine $p$'yi genişleten bir gömmesini verir.

*Madde 2.* $N = \{n_0, n_1, \dots\}$ biçiminde listeleyin. $\langle n_0 \rangle$ alt yapısı $\mathcal{K}$ içindedir, dolayısıyla $\mathfrak{M}$ içine bir $p_0$ gömmesi vardır. Tanım kümesi sonlu üreteçli bir $p_k$ verildiğinde, $n = n_{k+1}$ ile yukarıdaki adım $p_{k+1}$'i verir. $p_k$ dönüşümlerinin birleşimi bütün $N$ üzerinde tanımlıdır. $N$'nin her sıralısı bir $p_k$'nin tanım kümesindedir, dolayısıyla birleşim, fonksiyonları, sabitleri ve bağıntıları korur ve birebirdir.

*Genişletme özelliğinden ultrahomojenliğe ve madde 3.* $\mathfrak{M}$ ve $\mathfrak{N}$, yaşları aynı $\mathcal{K}$ olan sayılabilir yapılar olsun ve ikisi de $\mathcal{K}$ için genişletme özelliğini taşısın. $p_0$, $\mathfrak{N}$'nin ve $\mathfrak{M}$'nin sonlu üreteçli alt yapıları arasında bir izomorfizma olsun. İki evreni de listeleyin. Çift numaralı adımlarda, $N$'nin henüz tanım kümesinde olmayan ilk elemanını, yukarıdaki adımla, tanım kümesine koyarız. Tek numaralı adımlarda aynısını $p_k^{-1}$ için ve $M$'nin görüntü kümesinde olmayan ilk elemanı için, $\mathfrak{M}$ ile $\mathfrak{N}$'nin rollerini değiştirerek, yaparız. Birleşim, $\mathfrak{N}$'den $\mathfrak{M}$ üzerine $p_0$'ı genişleten bir izomorfizmadır. $\mathfrak{N} = \mathfrak{M}$ ile bu, $\mathfrak{M}$'nin ultrahomojen olduğunu ispatlar. 3. madde için, ispatın ilk yarısı iki yapıya da genişletme özelliğini verir ve 2. maddedeki $p_0$'ın $\langle n_0 \rangle$'a kısıtlamasıyla başlarız.
:::

## Teorem

::: theorem thm:frai-fraisse (Fraïssé)
$\mathcal{K}$, sonlu üreteçli $\mathcal{L}$-yapılarının bir Fraïssé sınıfı olsun. O zaman $\operatorname{Age}(\mathfrak{M}) = \mathcal{K}$ olan sayılabilir bir ultrahomojen $\mathfrak{M}$ yapısı vardır ve bu yapı izomorfizma farkıyla tektir. Tersine, her sayılabilir ultrahomojen yapının yaşı bir Fraïssé sınıfıdır.
:::

$\mathfrak{M}$ yapısı $\mathcal{K}$'nin **Fraïssé limiti**dir (Fraïssé limit), kısaca limitidir.

::: proof
*Varlık.* $\mathcal{K}$ içinde, $\mathcal{K}$'nin her üyesi bunlardan birine izomorf olacak biçimde $\mathfrak{B}_0, \mathfrak{B}_1, \dots$ seçin. $\mathfrak{D}_0 = \mathfrak{B}_0$ ile başlayarak $\mathcal{K}$ içinde bir $\mathfrak{D}_0 \subseteq \mathfrak{D}_1 \subseteq \cdots$ zinciri kurarız. $\mathfrak{D}_n$ kurulunca onun *görevlerini* listeleriz. Bir görev; $\mathfrak{A}$, $\mathfrak{D}_n$'nin sonlu bir küme tarafından üretilen bir alt yapısı, $j \in \mathbb{N}$ ve $e \colon \mathfrak{A} \to \mathfrak{B}_j$ bir gömme olmak üzere bir $(\mathfrak{A}, j, e)$ üçlüsüdür. $D_n$ içinde sayılabilir sayıda sonlu küme vardır ve $\mathfrak{A}$'nın bir gömmesini, sonlu sayıda üretecin sayılabilir $B_j$ kümesindeki görüntüleri belirler. Demek ki $\mathfrak{D}_n$'nin görevleri sayılabilir bir $t_{n,0}, t_{n,1}, \dots$ listesi oluşturur; liste sonluysa yinelemelerle uzatılır.

$\pi(n, k) = (n + k)(n + k + 1)/2 + k$ dönüşümü $\mathbb{N} \times \mathbb{N}$'den $\mathbb{N}$ üzerine birebir örten bir dönüşümdür ve $\pi(n, k) \geq n$ olur. $\mathfrak{D}_s$'nin kurulduğunu varsayalım ve $s = \pi(n, k)$ olsun. O zaman $n \leq s$'dir ve $t_{n,k} = (\mathfrak{A}, j, e)$ görevi için $\mathfrak{A} \subseteq \mathfrak{D}_n \subseteq \mathfrak{D}_s$ olur. $\mathfrak{A}$'nın $\mathfrak{D}_s$ içine içerme dönüşümü ve $e$ için amalgamlama bir $\mathfrak{C} \in \mathcal{K}$ verir. Onu $\mathfrak{D}_s \subseteq \mathfrak{C}$ olacak biçimde yeniden adlandırırız; o zaman $a \in A$ için $h(e(a)) = a$ olan bir $h \colon \mathfrak{B}_j \to \mathfrak{C}$ gömmesi vardır. $\mathfrak{C}$ ile $\mathfrak{B}_{s+1}$'in ortak gömmesi, yeniden adlandırdıktan sonra, $\mathcal{K}$ içinde, içine $\mathfrak{B}_{s+1}$'in gömüldüğü bir $\mathfrak{D}_{s+1} \supseteq \mathfrak{C}$ verir. @fig:frai-steps sonlu çizgeler için ilk adımları gösterir.

::: figure fig:frai-steps {fig=f8-frai-steps width=0.95}
Sonlu çizgeler sınıfı için kuruluşun ilk adımları. Her adım bir görevi çözer: yeni bir köşe, görevin istediği komşuları alır ve eski köşeler ayrıtlarını korur. Resim ortak gömme adımlarını ve daha sonraki adımların hiçbirini göstermez.
:::

$\mathfrak{M}$ zincirin birleşimi olsun. Sayılabilirdir. @thm:frai-age ispatındaki gibi, kalıtsallık özelliği $\operatorname{Age}(\mathfrak{M}) \subseteq \mathcal{K}$ verir, ortak gömme adımları da $\mathcal{K} \subseteq \operatorname{Age}(\mathfrak{M})$ verir.

Genişletme özelliğini ispatlarız. $\mathfrak{A} \subseteq \mathfrak{B}$, $\mathcal{K}$ içinde ve $f \colon \mathfrak{A} \to \mathfrak{M}$ bir gömme olsun. $X$, $\mathfrak{A}$'yı üreten sonlu bir küme olsun. Sonlu $f(X)$ kümesi bir $D_n$'nin içindedir, dolayısıyla $f(A) = \langle f(X) \rangle$, $\mathfrak{D}_n$'nin sonlu bir küme tarafından üretilen bir alt yapısıdır. Bir $j$ ve bir $\varphi \colon \mathfrak{B} \to \mathfrak{B}_j$ izomorfizması seçin. O zaman $e = \varphi \circ f^{-1}$, $f(A)$'yı $\mathfrak{B}_j$ içine gömer ve $(f(A), j, e)$, $\mathfrak{D}_n$'nin bir $t_{n,k}$ görevidir. $s = \pi(n, k)$ adımında, $c \in f(A)$ için $h(e(c)) = c$ olan $h \colon \mathfrak{B}_j \to \mathfrak{D}_{s+1}$'i elde ettik. $g = h \circ \varphi$ olsun. $a \in A$ için $g(a) = h(e(f(a))) = f(a)$ elde ederiz. @lem:frai-extension-homogeneous gereğince $\mathfrak{M}$ ultrahomojendir.

*Teklik.* Bu, @lem:frai-extension-homogeneous lemmasının 3. maddesidir.

*Karşıt.* $\mathfrak{M}$, yaşı $\mathcal{K}$ olan sayılabilir ve ultrahomojen bir yapı olsun. Sayılabilir sayıda tip olduğunu ve ilk iki özelliği @thm:frai-age teoreminden biliyoruz. Amalgamlama için $f_i \colon \mathfrak{A} \to \mathfrak{B}_i$, $\mathcal{K}$ içinde gömmeler olsun. Yeniden adlandırdıktan sonra $\mathfrak{A} \subseteq \mathfrak{B}_2$ olur ve $f_2$ içerme dönüşümüdür. $h_1 \colon \mathfrak{B}_1 \to \mathfrak{M}$ bir gömme olsun. Lemma gereğince $h_1 \circ f_1$'i genişleten bir $g \colon \mathfrak{B}_2 \to \mathfrak{M}$ gömmesi vardır. $\mathfrak{C} = \langle h_1(B_1) \cup g(B_2) \rangle$ yapısı sonlu üreteçlidir, dolayısıyla $\mathcal{K}$ içindedir ve $h_1$ ile $g$, $h_1 \circ f_1 = g \circ f_2$ olacak biçimde $\mathfrak{B}_1$'i ve $\mathfrak{B}_2$'yi onun içine gömer.
:::

Limit sonlu olabilir. Boş dilde, en çok üç elemanlı kümeler bir Fraïssé sınıfı oluşturur: bir amalgam, iki yanın yeni noktalarını özdeşleştirebilir. Bu sınıfın limiti üç elemanlı bir kümedir.

::: check chk:frai-theorem

1. $(\mathbb{N}, <)$ ultrahomojen midir?
2. Neden $\pi(n, k) \geq n$ olur?
3. @lem:frai-extension-homogeneous lemmasının 3. maddesinin ispatı neden boş dönüşümle değil de bir $n_0$ elemanıyla başlar?

:::
