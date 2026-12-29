---
title: "Modül demetleri"
source: content/N15-several-complex-variables/09-coherent-sheaves/02-ochr-coherent.md
source_hash: "869cf8d4"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir [[sheaf|demet]] ve onun [[stalk|sapları]] F6'da tanımlanır (@def:shv-sheaf, @def:shv-stalk). $X$ bir topolojik uzay ve $\mathcal{A}$, $X$ üzerinde bir değişmeli halka demeti olsun. Çoğu durumda $X$ bir karmaşık manifold ve $\mathcal{A} = \mathcal{O}_X$'tir. Tanımları genel bir $\mathcal{A}$ için ifade ediyoruz, çünkü onlara pürüzsüz fonksiyonlar ve karmaşık analitik uzaylar için de ihtiyacımız var.

Bir *$\mathcal{A}$-modülleri demeti*, her $\mathcal{F}(U)$'nun $\mathcal{A}(U)$ üzerinde bir modül olduğu ve kısıtlamaların çarpımlarla uyumlu olduğu bir $\mathcal{F}$ değişmeli grup demetidir. O zaman $\mathcal{F}_x$ sapı $\mathcal{A}_x$ halkası üzerinde bir modüldür. Bir $\mathcal{F} \to \mathcal{G}$ homomorfizması, her $U$ üzerinde $\mathcal{A}(U)$'ya göre doğrusal olan bir demet morfizmasıdır. Çekirdeği, görüntüsü ve koçekirdeği $\mathcal{A}$-modülleri demetleridir. Bir demet dizisi ancak ve ancak her sap üzerinde tamsa tamdır (@thm:shv-abelian). $\mathcal{A}$'nın $p$ kopyasının toplamı, $e_1, \dots, e_p$ kesitleriyle, $\mathcal{A}^p$'dir ve $\mathcal{A}_U$, $\mathcal{A}$'nın açık bir $U$ kümesine kısıtlamasıdır.

*“Üretmek” ne demektir?* Her $x \in U$ için $s_1, \dots, s_p \in \mathcal{F}(U)$ kesitlerinin filizleri $\mathcal{F}_x$ modülünü $\mathcal{A}_x$ üzerinde üretiyorsa bu kesitler $\mathcal{F}$'yi $U$ üzerinde *üretir*. Başka bir deyişle, $e_i \mapsto s_i$ olan $\mathcal{A}_U^p \to \mathcal{F}|_U$ homomorfizması, demet morfizması olarak, örtendir. Demek ki $\mathcal{F}$'nin açık bir $V \subseteq U$ kümesi üzerindeki her $s$ kesiti, $V$'nin her noktasının yakınında bir $\sum_i a_is_i$ bileşimidir. Bütün $V$ üzerinde böyle bir bileşim olması gerekmez: örten bir morfizma, $V$ üzerindeki kesitler üzerinde örten olmayabilir. Üstel dizi bunun bir örneğidir (@prop:shv-exponential).

::: definition def:ochr-relations (Sonlu tip ve bağıntılar) {lean="none: rests on def:shv-sheaf"}
$\mathcal{F}$, $X$ üzerinde bir $\mathcal{A}$-modülleri demeti olsun.

1. $X$'in her noktasının, açık bir $U$ komşuluğu ve $\mathcal{F}(U)$'da $\mathcal{F}$'yi $U$ üzerinde üreten sonlu sayıda kesit varsa $\mathcal{F}$ *sonlu tiplidir*.
2. $s_1, \dots, s_p \in \mathcal{F}(U)$ olsun. $\mathcal{R}(s_1, \dots, s_p)$ **bağıntılar demeti** (sheaf of relations), $\mathcal{A}_U^p$'nin şu alt demetidir:
$$ \mathcal{R}(s_1, \dots, s_p)(V) = \Bigl\{ (a_1, \dots, a_p) \in \mathcal{A}(V)^p : \sum_i a_is_i = 0 \text{, şurada: } \mathcal{F}(V) \Bigr\} $$ {#eq:ochr-relations}
burada $V \subseteq U$ herhangi bir açık kümedir.
:::

Bağıntılar demeti, $e_i \mapsto s_i$ olan $\mathcal{A}_U^p \to \mathcal{F}|_U$ homomorfizmasının çekirdeğidir. Demek ki $x$'teki sapı, $s_i$'lerin $x$'teki filizleri arasındaki bağıntıların modülüdür.

::: definition def:ochr-coherent (Koherent demet) {lean="none: rests on def:ochr-relations"}
Bir $\mathcal{F}$ $\mathcal{A}$-modülleri demetinin iki özelliği varsa bu demet *koherenttir*.

1. $\mathcal{F}$ sonlu tiplidir.
2. Her açık $U \subseteq X$ kümesi ve sonlu sayıda $s_1, \dots, s_p \in \mathcal{F}(U)$ kesiti için $U$ üzerindeki $\mathcal{R}(s_1, \dots, s_p)$ demeti sonlu tiplidir.

Bir $X$ karmaşık manifoldu üzerindeki bir **koherent analitik demet** (coherent analytic sheaf), koherent bir $\mathcal{O}_X$-modülleri demetidir.
:::

İki özellik de yereldir. $X$'in her noktasının, üzerinde $\mathcal{F}$'nin koherent olduğu açık bir komşuluğu varsa $\mathcal{F}$ koherenttir.

$\mathcal{F}$ koherent ve $a \in X$ olsun. $a$ yakınında $\mathcal{F}$'nin $s_1, \dots, s_p$ üreteçleri, yine $a$ yakınında bunların bağıntılar demetinin $m_1, \dots, m_q$ üreteçleri vardır. Demek ki $a$'nın bir açık $U$ komşuluğu üzerinde şu tam dizi vardır:

$$ \mathcal{A}_U^q \xrightarrow{\ M\ } \mathcal{A}_U^p \longrightarrow \mathcal{F}|_U \longrightarrow 0 . $$ {#eq:ochr-presentation}

Burada $M$, elemanları $\mathcal{A}(U)$'da ve sütunları $m_1, \dots, m_q$ olan bir matristir. Demek ki koherent bir demet, her noktanın yakınında, bir matrisin koçekirdeğidir. @cor:ochr-calculus gereğince $\mathcal{A} = \mathcal{O}$ için karşıtı da doğrudur.

Birinci özelliğin bile güçlü bir sonucu vardır. Bir noktadaki sonlu sayıda filiz, demeti bir komşulukta denetler.

::: lemma lem:ochr-near (Bir noktadaki üreteçler onun yakınında da üretir) {lean="none: rests on def:ochr-relations"}
$\mathcal{F}$ bir $\mathcal{A}$-modülleri demeti ve $a \in X$ olsun.

1. $\mathcal{F}$ sonlu tipli olsun ve $s_1, \dots, s_p$, $\mathcal{F}$'nin $a$ yakınında, filizleri $\mathcal{F}_a$'yı üreten kesitleri olsun. O zaman $s_1, \dots, s_p$, $a$'nın bir komşuluğu üzerinde $\mathcal{F}$'yi üretir.
2. $\mathcal{F}$ sonlu tipli ve $\mathcal{F}_a = 0$ olsun. O zaman $a$ yakınında $\mathcal{F} = 0$'dır.
3. $\mathcal{G}$ ve $\mathcal{H}$, $\mathcal{F}$'nin alt demetleri olsun ve $\mathcal{G}$ sonlu tipli olsun. $\mathcal{G}_a \subseteq \mathcal{H}_a$ ise $a$ yakınında $\mathcal{G} \subseteq \mathcal{H}$'dir. Demek ki ikisi de sonlu tipliyse ve $\mathcal{G}_a = \mathcal{H}_a$ ise $a$ yakınında $\mathcal{G} = \mathcal{H}$'dir.
:::

::: proof
1. $t_1, \dots, t_m$, $\mathcal{F}$'yi $a$'nın bir komşuluğu üzerinde üretsin. $a$'da, $a_{ji} \in \mathcal{A}_a$ filizleriyle, $t_j = \sum_i a_{ji}s_i$'dir. Bunlar filizler arasında sonlu sayıda denklemdir. Demek ki $a_{ji}$'ler $a$ yakınında kesitlerdir ve denklemlerin hepsi $a$'nın ortak bir $U$ komşuluğu üzerinde geçerlidir. $x \in U$'da $s_i$'lerin filizleri $t_j$'lerin filizlerini, dolayısıyla $\mathcal{F}_x$'i üretir.
2. Bu, 1. maddenin $p = 0$ durumudur.
3. $t_1, \dots, t_m$, $\mathcal{G}$'yi $a$ yakınında üretsin. Bunların $a$'daki filizleri $\mathcal{H}_a$'dadır, dolayısıyla $t_j$'ler $a$'nın bir komşuluğu üzerinde $\mathcal{H}$'nin kesitleridir. Orada her $x$ için $\mathcal{G}_x \subseteq \mathcal{H}_x$'tir. Son ifade için iki kapsamayı da kullanın.
:::

Üç örnek, neyin geçerli olmayabileceğini gösterir.

::: example ex:ochr-not-coherent (Koherent olmayan üç demet)
1. *Sonlu tipli olmayan.* Açık bir $U \subseteq \mathbb{C}$ için $\mathcal{F}(U)$, $0 \in U$ ise $0$ yakınında $0$ olan bütün $f \in \mathcal{O}(U)$'ların kümesi olsun. Bu, $\mathcal{O}$'nun, $\mathcal{F}_0 = 0$ ve $x \ne 0$ için $\mathcal{F}_x = \mathcal{O}_x$ olan bir alt demetidir. $\mathcal{F}$ sonlu tipli olsaydı @lem:ochr-near lemmasının 2. maddesi gereğince $0$ yakınında $\mathcal{F} = 0$ olurdu. Ama $x \ne 0$ için $\mathcal{F}_x \ne 0$'dır.
2. *Sonlu tipli, ama kötü bağıntıları olan.* 1\. maddedeki $\mathcal{F}$ demetiyle $\mathcal{G} = \mathcal{O}/\mathcal{F}$ olsun. $1$'in $s$ sınıfı $\mathcal{G}$'yi üretir. $s$'nin bağıntıları $hs = 0$ olan $h$ fonksiyonlarıdır, dolayısıyla $\mathcal{R}(s) = \mathcal{F}$'dir. Bu, sonlu tipli değildir. Demek ki @def:ochr-coherent içindeki ikinci özellik birincisinden çıkmaz. $\mathcal{G}_0$ sapı $\mathcal{O}_0$'dır ve öteki bütün saplar $0$'dır.
3. *Pürüzsüz fonksiyonlar.* $\mathcal{E}$, kendi üzerinde bir modül demeti olarak, $\mathbb{R}$ üzerindeki pürüzsüz fonksiyonların demeti olsun. $1$ ile üretilir. $\varphi$, @ex:ochr-smooth örneğindeki fonksiyon olsun. $\mathcal{R}(\varphi)$ sonlu tipli olsaydı $0$'daki $J$ sapı sonlu üreteçli olurdu. Demek ki $\mathcal{E}$ koherent değildir.
:::

::: check chk:ochr-coherent
1. $\mathcal{F}$, @ex:ochr-not-coherent örneğinin 1. maddesindeki demet olsun. Boş liste $\mathcal{F}_0$'ı üretir. $0$ yakınında $\mathcal{F}$'yi üretir mi? Bu neden @lem:ochr-near lemmasının 1. maddesiyle çelişmez?
2. $\mathbb{C}$ üzerinde $\mathcal{G} = \mathcal{O}/z\mathcal{O}$ olsun. Saplarını, bir $s$ üretecini ve $\mathcal{R}(s)$ demetini bulun.
:::
