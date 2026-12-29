---
title: "Sonlu parçalar"
source: content/F8-model-theory/09-fraisse-limits/02-frai-age.md
source_hash: "9f9d873b"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Rastgele çizgeyi sonlu parçalarından bulduk: her sonlu çizge onun içinde bulunur ve her parça olanaklı bütün yollarla genişler. Bu kısım, herhangi bir yapının parçalarını toplar ve hangi parça sınıflarının ortaya çıkabildiğini sorar.

## Bölüm boyunca geçerli varsayımlar

Bu bölümde $\mathcal{L}$ sayılabilir bir dildir ve “sayılabilir”, sonlu ya da $\aleph_0$ büyüklüğünde demektir. F2'deki gibi, bir yapının evreni boş değildir. $\mathfrak{A}$'nın $\mathfrak{B}$ içine bir *gömme*si, Bölüm 1'deki gibi, $\mathfrak{A}$'dan $\mathfrak{B}$'nin bir alt yapısı üzerine bir izomorfizmadır.

$\mathfrak{M}$ bir yapı ve $X \subseteq M$ olsun. $X$ boş değilse ya da $\mathcal{L}$'nin bir sabiti varsa, $\mathfrak{M}$'nin $X$'i içeren bütün alt yapılarının kesişimi yine bir alt yapıdır. Buna *$X$'in ürettiği alt yapı* denir ve $\langle X \rangle$ yazılır. Elemanları, $\mathcal{L}$'nin $t$ terimlerinin $X$ içindeki $a$ sıralılarındaki $t(a)$ değerleridir, çünkü bu değerler bir alt yapı oluşturur ve $X$'i içeren her alt yapı onları içerir. Bir yapı sonlu bir küme tarafından üretiliyorsa *sonlu üreteçli*dir. Sayılabilir bir dilde sayılabilir sayıda terim vardır, bu yüzden sonlu üreteçli bir yapı sayılabilirdir.

Bir bağıntı dilinde $X$'in ürettiği alt yapı, üzerine kısıtlanan bağıntılarla $X$'tir. Demek ki sonlu üreteçli yapılar sonlu olanlardır ve en küçüklerinin bir elemanı vardır. Fonksiyonlar varsa iki kavram farklıdır. $(\mathbb{Z}, +, -, 0)$ grubu $1$ tarafından üretilir ve sonsuzdur. $q$ elemanlı $\mathbb{F}_q$ cismi üzerinde bir vektör uzayını; $+$, $0$ ve her skaler için tekli bir fonksiyon içeren dilde alın. Bu uzay ancak ve ancak boyutu sonluysa sonlu üreteçlidir ve o zaman sonludur. Boole cebirlerini Kısım 9.4'te ele alırız.

Bundan sonra $\mathcal{K}$, sonlu üreteçli $\mathcal{L}$-yapılarının bir sınıfıdır. Boş değildir ve izomorfizma altında kapalıdır: $\mathcal{K}$'nin bir üyesine izomorf olan bir yapı $\mathcal{K}$ içindedir. Sayılabilir bir alt sınıf $\mathcal{K}$'nin her üyesine izomorf olan bir yapı içeriyorsa, $\mathcal{K}$'nin *sayılabilir sayıda izomorfizma tipi* vardır deriz.

## Yaş

::: definition def:frai-age (Yaş)
Bir $\mathfrak{M}$ yapısının içine gömmesi olan bütün sonlu üreteçli $\mathcal{L}$-yapılarının sınıfına bu **yapının yaşı** (age of a structure) denir ve $\operatorname{Age}(\mathfrak{M})$ yazılır.
:::

::: example ex:frai-ages (Bazı yaşlar)

1. $(\mathbb{Q}, <)$'nun yaşı bütün sonlu doğrusal sıralamaların sınıfıdır. $n$ elemanlı her sonlu doğrusal sıralama, $\mathbb{Q}$'nun içinde bulunan $\{1, \dots, n\}$'ye izomorftur.
2. Boş dilde sonsuz bir kümenin yaşı bütün sonlu kümelerin sınıfıdır.
3. Rastgele çizgenin yaşı bütün sonlu çizgelerin sınıfıdır. $n$ köşeli sonlu bir çizge, Kısım 9.1'in adımlarıyla $\mathfrak{R}$ içine gömülür: her seferinde bir köşe ekleyin ve (*) özelliğini, önceden yerleştirilmiş köşeler arasında komşusu olanlar ve olmayanlar için kullanın.
4. $\mathbb{F}_q$ üzerinde boyutu $\aleph_0$ olan bir vektör uzayının yaşı, $\{\mathbf{0}\}$ uzayı da içinde olmak üzere, $\mathbb{F}_q$ üzerindeki sonlu boyutlu vektör uzaylarının sınıfıdır.

:::

Sayılabilir bir $\mathfrak{M}$ yapısının yaşında sayılabilir sayıda izomorfizma tipi vardır. Her üye, sonlu bir $X \subseteq M$ kümesi için bir $\langle X \rangle$ alt yapısına izomorftur ve $M$'nin sayılabilir sayıda sonlu alt kümesi vardır.

## İki özellik

::: definition def:frai-hp-jep (Kalıtsallık ve ortak gömme özellikleri)
$\mathcal{K}$ yukarıdaki gibi bir sınıf olsun.

1. $\mathcal{K}$'nin bir üyesinin her sonlu üreteçli alt yapısı $\mathcal{K}$ içindeyse $\mathcal{K}$'nin **kalıtsallık özelliği** (hereditary property) vardır.
2. Herhangi $\mathfrak{A}, \mathfrak{B} \in \mathcal{K}$ için, içine hem $\mathfrak{A}$'nın hem $\mathfrak{B}$'nin bir gömmesi olan bir $\mathfrak{C} \in \mathcal{K}$ varsa $\mathcal{K}$'nin **ortak gömme özelliği** (joint embedding property) vardır.

:::

Köşe sayısı çift olan sonlu çizgelerin sınıfının ortak gömme özelliği vardır, ama kalıtsallık özelliği yoktur. Tam olan ya da hiç ayrıtı olmayan sonlu çizgelerin sınıfının kalıtsallık özelliği vardır, ama ortak gömme özelliği yoktur: hiçbir üye hem bir ayrıt hem de aralarında ayrıt olmayan iki köşe içermez.

Parçalardan bir yapı kurmak için bir parçanın bir kopyasını bir başkasının üstüne yerleştirmemiz gerekir. Bölüm 1 bunun aracını verir (@prop:mstr-diagram, 3. madde): $h$, $\mathfrak{A}$'nın $\mathfrak{D}$ içine bir gömmesiyse, bir $\mathfrak{D}^* \supseteq \mathfrak{A}$ yapısı ve $a \in A$ için $k(h(a)) = a$ olan bir $k \colon \mathfrak{D} \to \mathfrak{D}^*$ izomorfizması vardır. $\mathfrak{D}$'nin elemanlarını *yeniden adlandırdığımızı* söyleriz.

::: theorem thm:frai-age (Hangi sınıflar yaştır)
$\mathcal{K}$, sonlu üreteçli $\mathcal{L}$-yapılarının boş olmayan, izomorfizma altında kapalı ve sayılabilir sayıda izomorfizma tipi olan bir sınıfı olsun. $\mathcal{K}$, ancak ve ancak kalıtsallık özelliğini ve ortak gömme özelliğini taşıyorsa sayılabilir bir yapının yaşıdır.
:::

::: proof
*Gereklilik.* $\mathcal{K} = \operatorname{Age}(\mathfrak{M})$ olsun. $\mathfrak{A} \in \mathcal{K}$'nin $\mathfrak{M}$ içine bir $f$ gömmesi varsa ve $\mathfrak{B}$, $\mathfrak{A}$'nın sonlu üreteçli bir alt yapısıysa, $f$'nin kısıtlaması $\mathfrak{B}$'nin $\mathfrak{M}$ içine bir gömmesidir, dolayısıyla $\mathfrak{B} \in \mathcal{K}$ olur. Ortak gömme için $f \colon \mathfrak{A} \to \mathfrak{M}$ ve $g \colon \mathfrak{B} \to \mathfrak{M}$ gömmeler olsun ve $\mathfrak{A}$ ile $\mathfrak{B}$ sırasıyla sonlu $X$ ve $Y$ kümeleri tarafından üretilsin. Bir gömme bir terimin değerini aynı terimin değerine götürür, dolayısıyla $f(A) = \langle f(X) \rangle$ ve $g(B) = \langle g(Y) \rangle$ olur. O zaman $\mathfrak{C} = \langle f(X) \cup g(Y) \rangle$ sonlu üreteçlidir, $\mathcal{K}$ içindedir ve hem $f(A)$ hem $g(B)$ onun içindedir.

*Yeterlilik.* $\mathcal{K}$ içinde, $\mathcal{K}$'nin her üyesi bunlardan birine izomorf olacak biçimde $\mathfrak{A}_0, \mathfrak{A}_1, \mathfrak{A}_2, \dots$ yapılarını seçin. Yalnızca sonlu sayıda tip varsa bazılarını yineleriz. $\mathcal{K}$ içinde bir $\mathfrak{C}_0 \subseteq \mathfrak{C}_1 \subseteq \cdots$ zinciri kurarız. $\mathfrak{C}_0 = \mathfrak{A}_0$ olsun. $\mathfrak{C}_n$ verildiğinde ortak gömme özelliği, içine $\mathfrak{C}_n$'nin ve $\mathfrak{A}_{n+1}$'in gömmeleri olan bir $\mathfrak{D} \in \mathcal{K}$ verir. $\mathfrak{D}$'nin elemanlarını, $\mathfrak{C}_n$ bir alt yapı olacak biçimde yeniden adlandırır ve sonuca $\mathfrak{C}_{n+1}$ deriz. Bu yapı $\mathfrak{D}$'ye izomorftur, dolayısıyla $\mathcal{K}$ içindedir.

$\mathfrak{M}$, Bölüm 1'deki gibi, zincirin birleşimi olsun. Sayılabilir kümelerin sayılabilir bir birleşimidir, dolayısıyla sayılabilirdir. Her $\mathfrak{A}_n$, $\mathfrak{C}_n$ içine ve böylece $\mathfrak{M}$ içine gömülür. Dolayısıyla $\mathcal{K}$'nin her üyesi $\operatorname{Age}(\mathfrak{M})$ içindedir. Tersine, $\mathfrak{B}$ yaşın içinde olsun. Sonlu bir $X \subseteq M$ kümesi için $\langle X \rangle$'e izomorftur. $X$ kümesi bir $C_n$'nin içindedir. $\mathfrak{C}_n$, $\mathfrak{M}$'nin bir alt yapısı olduğundan bütün terimlerin $X$'teki değerlerini içerir, dolayısıyla $\langle X \rangle$, $\mathfrak{C}_n$'nin sonlu üreteçli bir alt yapısıdır. Kalıtsallık özelliği gereğince $\langle X \rangle \in \mathcal{K}$ ve böylece $\mathfrak{B} \in \mathcal{K}$ olur.
:::

İspatın kurduğu yapı tek olmaktan çok uzaktır. Sonlu doğrusal sıralamaların sınıfı için zincir $\mathbb{N}$'yi, $\mathbb{Z}$'yi ya da $\mathbb{Q}$'yu verebilir; bunların yaşı aynıdır. Kısım 9.3, en iyi seçimi tek kılan bir özellik ekler.

::: example ex:frai-uncountable (Neden sayılabilir sayıda tip)
$\mathcal{L}$'nin $P_0, P_1, P_2, \dots$ tekli yüklemleri olsun. Tek bir $a$ elemanı olan bir yapıyı, izomorfizma farkıyla, $\{i : P_i(a)\}$ kümesi belirler ve bu küme $\mathbb{N}$'nin herhangi bir alt kümesi olabilir. Bütün sonlu $\mathcal{L}$-yapılarının sınıfının kalıtsallık özelliği ve ortak gömme özelliği vardır ve bu sınıfta tek elemanlı yapıların $2^{\aleph_0}$ tipi vardır. Sayılabilir bir yapının sayılabilir sayıda elemanı vardır, dolayısıyla yaşında bu tiplerden sayılabilir sayıda bulunur. Demek ki bu sınıf sayılabilir bir yapının yaşı değildir.
:::

::: check chk:frai-age

1. Tam olarak iki sınıfı olan ve ikisi de sonsuz olan bir denklik bağıntısıyla verilen sayılabilir bir kümenin yaşı nedir?
2. Derecesi 0 olan köşesi bulunmayan sonlu çizgelerin sınıfı kalıtsal mıdır?
3. $(\mathbb{Z}, +, -, 0)$ içinde $1$'in ürettiği alt yapı neden bütün gruptur?

:::
