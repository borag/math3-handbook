---
title: Bir küme eklemek
source: content/F9-forcing/02-constructible-universe/07-cstr-relative.md
source_hash: "fc4f873c"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$x$, $\mathbf{L}$'de olmayan bir doğal sayılar kümesi olsun. $x$'i içeren bir iç model istiyoruz ve bunun olabildiğince küçük olmasını istiyoruz. Bu yüzden $\mathbf{L}$'nin inşasını yeniden yapar ve $x$'in buna katılmasına izin veririz. Bunu yapmanın iki yolu vardır. Birincisinde $x$, her formülün sorabileceği bir sorudur: “$n$ sayısı $x$'te mi?” İkincisinde $x$, baştan beri orada olan bir nesnedir. Bir sayı kümesi için her iki yol da aynı sınıfı verir. Başka kümeler için farklı olabilirler.

$A$ ve $X$ kümeleri için $\operatorname{Def}_A(X)$, $X$'in $(X, \in, A \cap X)$ yapısı üzerinde parametrelerle tanımlanabilir olan alt kümelerinin kümesi olsun. Formüllerin bir bağıntı işareti daha vardır ve bu işaret $b \in X$ için, $b \in A$ ise doğrudur. $A = \emptyset$ için yeniden $\operatorname{Def}(X)$ elde ederiz.

::: definition def:cstr-relative (Göreli inşa edilebilirlik)
$A$ bir küme olsun. $\mathbf{L}[A]$ ve $\mathbf{L}(A)$ **göreli inşa edilebilirlik** (relative constructibility) sınıfları, limit ordinal $\lambda$'larda birleşim alınarak kurulan şu aşamaların birleşimleridir:
$$ \begin{aligned} L_0[A] &= \emptyset, & L_{\alpha + 1}[A] &= \operatorname{Def}_A(L_\alpha[A]), & L_\lambda[A] &= \bigcup_{\alpha < \lambda} L_\alpha[A] ; \\ L_0(A) &= \{A\} \cup \operatorname{TC}(A), & L_{\alpha + 1}(A) &= \operatorname{Def}(L_\alpha(A)), & L_\lambda(A) &= \bigcup_{\alpha < \lambda} L_\alpha(A) . \end{aligned} $$
:::

Köşeli parantez $A$'nın bir soru olduğu, yuvarlak parantez ise $A$'nın bir eleman olduğu anlamına gelir. Başlangıç olan $L_0(A)$, $A$'yı içeren en küçük geçişken kümedir. $A \in \mathbf{L}$ ise yeni bir şey gelmez ve her iki sınıf da $\mathbf{L}$'dir.

::: theorem thm:cstr-l-of-a (İki sınıf neyin en küçüğüdür)
$A$ bir küme olsun. ZF, bir şema olarak, aşağıdakileri ispatlar.

1. $\mathbf{L}[A]$ bir iç modeldir, $A \cap \mathbf{L}[A] \in \mathbf{L}[A]$ olur ve seçim aksiyomu $\mathbf{L}[A]$'da doğrudur. $N$, $A \cap N \in N$ olan bir iç model ise $\mathbf{L}[A] \subseteq N$ olur.
2. $\mathbf{L}(A)$ bir iç modeldir ve $A \in \mathbf{L}(A)$ olur. $N$, $A \in N$ olan bir iç model ise $\mathbf{L}(A) \subseteq N$ olur.
:::

::: proof
*Her iki sınıf da iç modeldir.* Aşamalar, @prop:cstr-levels önermesindeki gibi, geçişkendir ve büyür. $L_\alpha[A]$ için aynı ispatla $L_\alpha[A] \cap \mathbf{Ord} = \alpha$ ve sonsuz $\alpha$ için $|L_\alpha[A]| = |\alpha|$ eşitliklerini de elde ederiz. $L_\alpha(A)$'daki ordinaller bir $o_\alpha$ ordinali oluşturur, çünkü aşama geçişkendir. Bu ordinal $L_\alpha(A)$ üzerinde tanımlanabilirdir, dolayısıyla $o_\alpha \in L_{\alpha + 1}(A)$ ve $o_{\alpha + 1} > o_\alpha$ olur. Demek ki $\mathbf{L}(A)$ bütün ordinalleri içerir. @lem:cstr-reflection lemmasının $\theta = \mathbf{Ord}$ için ispatı ve @thm:cstr-zf teoreminin ispatı yalnızca dört olgu kullanır. Bir aşama geçişken bir kümedir, aşamalar büyür, limitler birleşimdir ve yeni bir aşama önceki aşamanın tanımlanabilir alt kümelerini içerir. Demek ki bu ispatlar her iki sınıfta da ZF'nin aksiyomlarını verir.

*$B = A \cap \mathbf{L}[A]$ kümesi $\mathbf{L}[A]$'dadır.* $B$, $A$ kümesinin bir alt kümesidir. Yerine koyma aksiyomu gereğince $B \subseteq L_\alpha[A]$ olan bir $\alpha$ vardır. O hâlde $B = \{x \in L_\alpha[A] : x \in A\}$ olur ve bu küme $\operatorname{Def}_A(L_\alpha[A])$'dadır.

*$C = A \cap N \in N$ ise $\mathbf{L}[A] \subseteq N$ olur.* Bir $C \in N$ parametresi için $\alpha \mapsto L_\alpha[C]$ fonksiyonu $N$ için mutlaktır. İspat, @prop:cstr-l-absolute önermesinin ispatıdır; yalnızca doğruluk bağıntısında bir atomik formül daha vardır. Demek ki her $\alpha$ için $L_\alpha[C] \in N$ olur. Şimdi $\alpha$ üzerinde tümevarımla $L_\alpha[A] = L_\alpha[C]$ elde edilir: $X = L_\alpha[A] = L_\alpha[C]$ ise $X \subseteq N$ olur, dolayısıyla $A \cap X = C \cap X$ olur ve sonraki aşamalar eşittir. Demek ki $\mathbf{L}[A] \subseteq N$ olur.

*$\mathbf{L}[A]$'da seçim.* Son adımı $N = \mathbf{L}[A]$ ve $C = B$ için kullanırız. Bu adım $\mathbf{L}[A] = \mathbf{L}[B]$ olduğunu ve “her küme bir $L_\alpha[B]$'dedir” cümlesinin $\mathbf{L}[A]$'da doğru olduğunu gösterir. Artık $\mathbf{L}[A]$'da, @cor:cstr-v-equals-l sonucunun 2. maddesindeki gibi akıl yürütebiliriz. Her küme, sonsuz bir $\alpha$ ile bir $L_\alpha[B]$'nin alt kümesidir ve bu kümeden bir ordinale birebir örten bir fonksiyon vardır. Demek ki her kümenin bir iyi sıralaması vardır.

*$A \in N$ ise $\mathbf{L}(A) \subseteq N$ olur.* $L_0(A)$ kümesi, @prop:absm-recursive-notions önermesinin 1. maddesi gereğince $N$'dedir. Bu başlangıçtan yapılan özyineleme $N$ için mutlaktır. Demek ki bütün aşamalar $N$'dedir ve $N$ geçişkendir.
:::

$\mathbf{L}[A]$ sınıfının $A$'yı içermesi gerekmez. Yalnızca $A \cap \mathbf{L}[A]$ parçasını içerir ve formüllerinin sorabileceği her şey bundan ibarettir. Bir $x \subseteq \omega$ kümesi için bu bir fark yaratmaz: $\omega \subseteq \mathbf{L}[x]$, dolayısıyla $x \cap \mathbf{L}[x] = x$ olur.

::: example ex:cstr-real (Bir gerçek sayı eklemek)
$x \subseteq \omega$ ve $x \notin \mathbf{L}$ olsun. $\mathbf{L}[x]$'in ilk aşamaları $n \le \omega$ için $L_n[x] = V_n$ ile verilir. $x$ kümesi, “$b \in x$” formülü sayesinde $L_{\omega + 1}[x]$'tedir. Demek ki $\mathbf{L}[x]$'in $\omega + 1$ aşamasında, $\mathbf{L}$'de olmayan bir küme vardır. $\mathbf{L}[x]$, ZFC'nin bir modelidir ve teorem gereğince $x$'i içeren en küçük iç modeldir.

Çift sayılardan oluşan sonsuz bir $x$ kümesini ve $y = \{n : 2n \in x\}$ kümesini eklersek $\mathbf{L}[x] = \mathbf{L}[y]$ olur. İki kümenin her biri ötekinin modelindedir, çünkü ötekinden hesaplanabilir.
:::

## Seçim nerede kaybolabilir

Seçimin ispatı $\mathbf{L}(A)$ için neden işlemez? $\mathbf{L}[A]$'da her aşamanın, sıra tipi bir ordinal olan bir listesi vardır ve sonraki listeyi ondan elde ederiz. $\mathbf{L}(A)$'da $\{A\} \cup \operatorname{TC}(A)$ kümesiyle başlarız ve kimse bize bu kümenin bir listesini vermez. Bu kümenin $\mathbf{L}(A)$'da bir iyi sıralaması varsa bütün aşamalar için listeler elde ederiz ve seçim $\mathbf{L}(A)$'da doğrudur. Yoksa seçim yanlıştır.

En önemli durum $A = \mathbb{R}$ durumudur. Bu bağlamda $\mathbb{R} = \mathcal{P}(\omega)$ alırız. Demek ki $\mathbf{L}(\mathbb{R})$, bütün gerçek sayıları içeren en küçük iç modeldir. Seçim $\mathbf{L}(\mathbb{R})$'de ancak ve ancak $\mathbb{R}$'nin $\mathbf{L}(\mathbb{R})$'de bir iyi sıralaması varsa doğrudur. $\mathbf{V} = \mathbf{L}$ ise durum budur ve o zaman $\mathbf{L}(\mathbb{R}) = \mathbf{L}$ olur. Genel olarak bu sağlanmayabilir ve [@jech2003] böyle modelleri ele alır. Daha zayıf bir ilke güvendedir: bağımlı seçim aksiyomu $\mathbf{V}$'de geçerliyse $\mathbf{L}(\mathbb{R})$'de de geçerlidir (@exr:cstr-dc). Bu nedenle $\mathbf{L}(\mathbb{R})$, gerçek sayı kümelerinin iyi davranan bir teorisiyle analiz yapmak için iyi bir yerdir. Bölüm 11, doğal sayılar üzerindeki her sonsuz oyunda oyunculardan birinin bir kazanma stratejisinin olduğu bir dünyayı orada arar.

::: check chk:cstr-relative
1. $\mathbf{L}[\omega]$ nedir? $\mathbf{L}(\{\omega, 5\})$ nedir?
2. $x, y \subseteq \omega$ ve $y \in \mathbf{L}[x]$ olsun. $\mathbf{L}[y] \subseteq \mathbf{L}[x]$ olduğunu gösterin.
3. Öyle bir $z \subseteq \omega$ kümesi bulun ki $\mathbf{L}[z]$, verilen iki $x, y \subseteq \omega$ kümesini içersin.
4. Hangi iç modeller $\omega$'nın bütün alt kümelerini içerir? En küçüğünün adını verin.
:::
