---
title: "Bir limitin teorisi"
source: content/F8-model-theory/09-fraisse-limits/05-frai-theory.md
source_hash: "69941d6c"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir sınıfın limiti, sonlu parçalarıyla ve bir genişletme özelliğiyle tanımlanır. Sonlu bir bağıntı dilinde ikisi de birinci mertebeden cümlelerle yazılabilir. Sonuç, tek bir sayılabilir modeli ve niceleyici elemesi olan tam bir teoridir.

## Aksiyomlar

Bu kısımda $\mathcal{L}$ sonlu bir bağıntı dilidir: sonlu sayıda yüklem sembolü vardır, sabiti ve fonksiyonu yoktur. O zaman her sonlu üreteçli yapı sonludur ve her $n$ için, evreni $\{1, \dots, n\}$ olan sonlu sayıda $\mathcal{L}$-yapısı vardır. Demek ki sonlu $\mathcal{L}$-yapılarının her sınıfında sayılabilir sayıda izomorfizma tipi vardır.

Evreni $\{1, \dots, n\}$ olan sonlu bir $\mathfrak{D}$ yapısı için $\delta_{\mathfrak{D}}(x_1, \dots, x_n)$ şu formüllerin tümel evetlemesi olsun. İlk olarak, $\mathfrak{D}$ içinde $(i_1, \dots, i_r)$ için doğru olan $R(x_{i_1}, \dots, x_{i_r})$ atomik formülleri gelir; sonra öbür atomik formüllerin değillemeleri ve $i < j$ için $x_i \neq x_j$ gelir. Bu sonlu bir tümel evetlemedir. Bir $\mathfrak{N}$ yapısının bir $c_1, \dots, c_n$ sıralısı, ancak ve ancak $i \mapsto c_i$, $\mathfrak{D}$'nin $\mathfrak{N}$ içine bir gömmesiyse $\delta_{\mathfrak{D}}$'yi sağlar.

$\mathcal{K}$, sonlu $\mathcal{L}$-yapılarının bir Fraïssé sınıfı olsun ve $\mathcal{K}_n$ onun evreni $\{1, \dots, n\}$ olan üyelerinden oluşsun. $T_{\mathcal{K}}$ aşağıdaki cümlelerden oluşsun.

1. Her $n \geq 1$ için $\forall x_1 \cdots \forall x_n \, \big( \bigwedge_{i < j} x_i \neq x_j \to \bigvee_{\mathfrak{D} \in \mathcal{K}_n} \delta^{-}_{\mathfrak{D}} \big)$ cümlesi; burada $\delta^{-}_{\mathfrak{D}}$, $x_i \neq x_j$ koşulları olmadan $\delta_{\mathfrak{D}}$'dir. Bu cümle, $n$ elemanlı her alt yapının $\mathcal{K}$ içinde olduğunu söyler. $\mathcal{K}_n$ boşsa tikel evetleme $\bot$'tur ve cümle $n$'den az eleman olduğunu söyler.
2. $n \geq 1$ ve $\mathfrak{A} \subseteq \mathfrak{B}$ olan her $\mathfrak{A} \in \mathcal{K}_n$ ve $\mathfrak{B} \in \mathcal{K}_{n+1}$ için $\forall x_1 \cdots \forall x_n \, \big( \delta_{\mathfrak{A}}(x) \to \exists y \, \delta_{\mathfrak{B}}(x, y) \big)$ *genişletme aksiyomu*.

Sonlu çizgeler için birinci türden aksiyomlar $E$'nin simetrik ve yansımasız olduğunu söyler. Genişletme aksiyomları, farklı köşelerden oluşan her sıralı $n$-li ve bunların arasından her komşu seçimi için, bunların arasındaki komşuları tam olarak seçilenler olan yeni bir köşe bulunduğunu söyler. Bu, Kısım 9.1'in (*) özelliğidir.

## Teorem

::: theorem thm:frai-theory (Bir limitin teorisi)
$\mathcal{L}$ sonlu bir bağıntı dili, $\mathcal{K}$ sonlu $\mathcal{L}$-yapılarının bir Fraïssé sınıfı ve $\mathfrak{M}$ onun limiti olsun.

1. Bir $\mathfrak{N}$ yapısı, ancak ve ancak $\operatorname{Age}(\mathfrak{N}) = \mathcal{K}$ ise ve $\mathfrak{N}$, $\mathcal{K}$ için genişletme özelliğini taşıyorsa $T_{\mathcal{K}}$'nin bir modelidir.
2. $T_{\mathcal{K}}$'nin her sayılabilir modeli $\mathfrak{M}$'ye izomorftur.
3. $T_{\mathcal{K}}$ tamdır ve $\mathfrak{M}$'nin teorisidir.
4. $T_{\mathcal{K}}$'de niceleyici eleme vardır.

:::

::: proof
*Madde 1.* Birinci türden aksiyomlar tam olarak $\operatorname{Age}(\mathfrak{N}) \subseteq \mathcal{K}$ olduğunu söyler. Bunların geçerli olduğunu varsayalım. $\mathfrak{A} \subseteq \mathfrak{B}$, $\mathcal{K}$ içinde ve $B$'nin bir elemanı fazla olsun; $f \colon \mathfrak{A} \to \mathfrak{N}$ bir gömme olsun. Bu çift için genişletme aksiyomu, ikisi $\{1, \dots, n\}$ ve $\{1, \dots, n+1\}$ olarak yeniden adlandırıldıktan sonra, öyle bir $y$ elemanı verir ki yeni elemanı $y$'ye götürerek genişletilen $f$ bir gömmedir. Demek ki genişletme aksiyomları yeni bir eleman için genişletme özelliğini söyler. Tam genişletme özelliğini elde etmek için bunu $B \setminus A$'nın her elemanı için yineleyin; aradaki yapılar için kalıtsallık özelliğini kullanın.

Genişletme özelliğinin $\mathcal{K} \subseteq \operatorname{Age}(\mathfrak{N})$ verdiğini görmek kalıyor. $\mathfrak{B} \in \mathcal{K}$ olsun ve herhangi bir $c \in N$ alın. $\{c\}$ alt yapısı $\mathcal{K}$ içindedir. Ortak gömme ve bir yeniden adlandırma, $\{c\} \subseteq \mathfrak{D}$ olan ve içine $\mathfrak{B}$'nin bir gömmesi bulunan bir $\mathfrak{D} \in \mathcal{K}$ verir. $\{c\} \subseteq \mathfrak{D}$ için genişletme özelliği $\mathfrak{D}$'yi $\mathfrak{N}$ içine gömer ve böylece $\mathfrak{B}$'yi de gömer. Tersine, $\mathfrak{M}$ limitinin yaşı $\mathcal{K}$'dir ve genişletme özelliği vardır, dolayısıyla $\mathfrak{M} \models T_{\mathcal{K}}$ olur.

*Madde 2.* Sayılabilir bir modelin yaşı, madde 1 gereğince, $\mathcal{K}$'dir ve genişletme özelliği vardır; dolayısıyla @lem:frai-extension-homogeneous lemmasının 3. maddesi ve @thm:frai-fraisse gereğince $\mathfrak{M}$'ye izomorftur.

*Madde 3.* $\varphi$ bir cümle olsun. $T_{\mathcal{K}}$'den ne $\varphi$ ne de $\neg \varphi$ çıksaydı $\mathfrak{N}_1 \models \varphi$ ve $\mathfrak{N}_2 \models \neg \varphi$ modelleri olurdu. Dil sayılabilirdir, dolayısıyla @thm:lsk-downward gereğince ikisinin de sayılabilir elemanter alt yapıları vardır ve bunlar $T_{\mathcal{K}}$'nin modelleridir. Madde 2 gereğince ikisi de $\mathfrak{M}$'ye izomorftur ve $\varphi$ üzerinde uyuşmamaları olanaksızdır. $\mathfrak{M} \models T_{\mathcal{K}}$ olduğundan, tam $T_{\mathcal{K}}$ teorisi $\mathfrak{M}$'nin teorisidir. Bu akıl yürütme $\mathfrak{M}$ sonlu olduğunda da işler.

*Madde 4.* @thm:qelm-test teoreminin 2. koşulunu kontrol ederiz. $\mathfrak{N}_1$ ve $\mathfrak{N}_2$, $T_{\mathcal{K}}$'nin ortak bir $\mathfrak{A}$ alt yapısı olan modelleri olsun; $\mathcal{L}$'nin sabiti olmadığından $A$ boş olabilir. $\varphi(x, a)$, $\mathfrak{N}_1$ içinde bir $b$ çözümü olan, literallerin bir tümel evetlemesi olsun ve $A_0$, $a$'nın elemanlarının sonlu kümesi olsun. $b \in A_0$ ise $\varphi(b, a)$ niceleyicisizdir ve $\mathfrak{A}$ içinde doğrudur, dolayısıyla $\mathfrak{N}_2$ içinde de doğrudur. $A_0$ boşsa $\{b\}$ yapısı $\mathcal{K}$ içindedir, dolayısıyla $\mathfrak{N}_2$ içine gömülür ve $b$'nin görüntüsü orada bir çözümdür. Diğer durumda $A_0 \subseteq A_0 \cup \{b\}$, $\mathfrak{N}_1$'in alt yapılarıdır, dolayısıyla $\mathcal{K}$ içindedir. $\mathfrak{N}_2$'nin genişletme özelliği, $A_0$'ın içerme dönüşümünü, $b$'yi bir $b'$'ye gönderen bir gömmeye genişletir. O zaman $b'$, $a$ üzerinde $b$ ile aynı literalleri sağlar, dolayısıyla $\mathfrak{N}_2 \models \varphi(b', a)$ olur.
:::

$\mathfrak{M}$ sonsuzsa 2. madde $T_{\mathcal{K}}$'nin $\aleph_0$-kategorik olduğunu söyler (@def:dfn-categorical). Ryll-Nardzewski teoremi (@thm:omty-ryll-nardzewski) gereğince böyle bir teorinin her $n$ için sonlu sayıda $n$-tipi vardır. Burada onları sayabiliriz.

::: example ex:frai-types (Rastgele çizgenin tipleri)
$\mathcal{K}$ sonlu çizgelerin sınıfı olsun; o zaman $T_{\mathcal{K}}$, $\mathfrak{R}$'nin teorisidir. Niceleyici eleme gereğince tam bir $n$-tipi, içindeki niceleyicisiz formüllerle belirlenir. Bunlar $x_1, \dots, x_n$ değişkenlerinden hangilerinin eşit olduğunu ve hangi blokların bağlı olduğunu söyler: ilki $\{1, \dots, n\}$'nin $p$ bloğa bir bölüntüsüdür, ikincisi $p$ blok üzerinde bir çizgedir. Her sonlu çizge gömüldüğünden böyle her seçim $\mathfrak{R}$ içinde gerçeklenir. $p$ bloğa $S(n, p)$ bölüntü olmak üzere $n$-tiplerinin sayısı şudur:
$$ \sum_{p=1}^{n} S(n, p) \, 2^{\binom{p}{2}} . $$
$n = 1, 2, 3, 4, 5$ için bu $1$, $3$, $15$, $127$ ve $1895$ verir. $n = 3$ için: tek bloklu bir bölüntü, iki bloklu ve her biri $2$ çizgeli üç bölüntü ve üç bloklu ve $8$ çizgeli bir bölüntü vardır, dolayısıyla $1 + 6 + 8 = 15$ olur.
:::

## Sonlu bir dil gereklidir

::: example ex:frai-infinite-language (Sonsuz sayıda tekli yüklem)
$\mathcal{L}$'nin $P_0, P_1, P_2, \dots$ tekli yüklemleri olsun ve $\mathcal{K}$, her elemanı tam olarak bir $P_i$ içinde olan sonlu yapıların sınıfı olsun. Üyeleri, her elemanının üzerinde $\mathbb{N}$'den bir etiket olan sonlu kümelerdir. Sayılabilir sayıda tip vardır, kalıtsallık özelliği geçerlidir, ayrık birleşim ortak gömmeyi verir ve ortak bir parça üzerinde ayrık birleşim amalgamlamayı verir. $\mathfrak{M}$ limitinde her elemanın bir etiketi vardır ve genişletme özelliği gereğince her etiket sonsuz kez geçer.

$\{\neg P_i(x) : i \in \mathbb{N}\}$ kümesi $\mathfrak{M}$ içinde sonlu sağlanabilirdir: formüllerinden alınan herhangi sonlu sayıda formül, etiketi büyük bir eleman için geçerlidir. Kompaktlık ve @thm:lsk-downward gereğince etiketi olmayan bir elemanı bulunan sayılabilir bir $\mathfrak{N} \equiv \mathfrak{M}$ yapısı vardır. O zaman $\mathfrak{N}$, $\mathfrak{M}$'ye izomorf değildir. Demek ki bu limitin teorisinin, limite izomorf olmayan sayılabilir bir modeli vardır ve @thm:frai-theory teoreminin 2. maddesi onun için geçerli değildir.
:::

::: check chk:frai-theory

1. Sonlu doğrusal sıralamalar için $n = 1$ olan genişletme aksiyomlarını yazın.
2. $(\mathbb{Q}, <)$ teorisinin kaç $2$-tipi vardır?
3. 4. maddenin ispatı $\mathcal{L}$'nin fonksiyonu olmadığını nerede kullanır?

:::
