---
title: Alan formülü
source: content/N20-geometric-measure-theory/03-area-coarea/03-arco-area.md
source_hash: "8ef92d13"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\int_A Jf$ integralinin, görüntünün katlılıkla sayılan alanı olduğunu ispatlıyoruz. Plan, $A$'yı üzerlerinde $f$'nin neredeyse doğrusal olduğu parçalara bölmek ve her parçada @prop:arco-linear sonucunu kullanmaktır. Önce formülün sağ tarafının bir anlamı olduğunu görmeliyiz.

## Görüntüler ve katlılıklar

$A \subset \mathbb{R}^m$ ve $y \in \mathbb{R}^N$ için $f(x) = y$ olan $x \in A$ noktalarının sayısı $\mathcal{H}^0(A \cap f^{-1}(y)) \in \{0, 1, \dots, \infty\}$ olur.

::: lemma lem:arco-images (Görüntüler ölçülebilirdir)
$1 \le m \le N$ olsun ve $f \colon \mathbb{R}^m \to \mathbb{R}^N$ dönüşümünün sabiti $L$ olsun.

1. Her $A \subset \mathbb{R}^m$ kümesi için $\mathcal{H}^m(f(A)) \le L^m |A|$ olur. Özel olarak $f$, ölçüsü $0$ olan kümeleri $\mathcal{H}^m$-ölçüsü $0$ olan kümelere götürür.
2. $A$ Lebesgue ölçülebilir ise $f(A)$ kümesi $\mathcal{H}^m$-ölçülebilirdir ve $y \mapsto \mathcal{H}^0(A \cap f^{-1}(y))$ fonksiyonu da öyledir.
:::

::: proof
Madde 1, @prop:haus-lipschitz ile $\mathcal{H}^m(A) = |A|$ eşitliğinin (@thm:hcov-lebesgue) birlikte verdiği sonuçtur.

Madde 2 için, $K_j$ kümeleri kompakt ve $|Z| = 0$ olmak üzere $A = K_1 \cup K_2 \cup \dots \cup Z$ yazalım. $f(K_j)$ kümeleri kompakttır ve $\mathcal{H}^m(f(Z)) = 0$ olur. Demek ki $f(A)$ ölçülebilirdir.

$i \in \mathbb{N}$ için $\mathcal{Q}_i$, $\mathbb{R}^m$'nin kenarı $2^{-i}$ olan yarı açık dyadik küplerinin ailesi olsun. Şu fonksiyon,
$$ N_i(y) = \sum_{Q \in \mathcal{Q}_i} 1_{f(A \cap Q)}(y) $$ {#eq:arco-counting}
gösterdiklerimiz gereğince ölçülebilirdir. Bu fonksiyon, $\mathcal{Q}_i$'nin küplerinden, $A$'nın $y$ üzerinde bulunan bir noktasını içerenlerin sayısıdır. Bir küpü bölersek bu sayı küçülmez. $A$'nın $y$ üzerinde $q$ farklı noktası varsa, büyük $i$ için bu noktalar farklı küplerde bulunur, dolayısıyla $N_i(y) \ge q$ olur. Buna göre $N_i(y)$ artarak $\mathcal{H}^0(A \cap f^{-1}(y))$ değerine yakınsar ve bu yüzden bu fonksiyon ölçülebilirdir.
:::

## Teorem

::: theorem thm:arco-area (Alan formülü)
$1 \le m \le N$ olsun, $f \colon \mathbb{R}^m \to \mathbb{R}^N$ Lipschitz olsun ve $A \subset \mathbb{R}^m$ Lebesgue ölçülebilir olsun. O zaman şu eşitlik geçerlidir:
$$ \int_A Jf(x) \, dx = \int_{\mathbb{R}^N} \mathcal{H}^0 \big( A \cap f^{-1}(y) \big) \, d\mathcal{H}^m(y) . $$ {#eq:arco-area}
Her iki taraf da sonsuz olabilir ve o zaman birlikte sonsuzdurlar.
:::

Buna **alan formülü** (area formula) denir. $f$, $A$ üzerinde birebir ise sağ taraf $\mathcal{H}^m(f(A))$ olur.

::: proof
Sağ tarafa $\mu(A)$ diyelim. $A$, ölçülebilir $A_1, A_2, \dots$ kümelerinin ayrık birleşimi ise nokta sayıları toplanır ve monoton yakınsaklık gereğince $\mu(A) = \sum_j \mu(A_j)$ olur. Sol taraf da aynı özelliğe sahiptir. $|A| = 0$ ise her iki taraf $0$'dır: sağdaki integralin içindeki fonksiyon $f(A)$'nın dışında sıfırdır ve $f(A)$, @lem:arco-images gereğince ölçüsü $0$ olan bir kümedir. Bu yüzden $f$'nin türevlenebilir olmadığı sıfır ölçülü kümeyi dışarıda bırakabiliriz. $A$'nın geri kalanı, $Df$'nin birebir olduğu bir küme ile birebir olmadığı bir kümenin birleşimidir. Bunları sırayla ele alıyoruz.

*Adım 1: Bütün $x \in A$ için $Df(x)$ birebirdir.* $t > 1$ olsun. @lem:lipf-linearization içindeki $E_i$ Borel kümelerini ve $T_i$ matrislerini alalım ve $A_i = A \cap E_i$ koyalım (@fig:arco-pieces). $f$ dönüşümü $E_i$ üzerinde birebirdir, dolayısıyla $\mu(A_i) = \mathcal{H}^m(f(A_i))$ olur. @eq:lipf-linearization gereğince $f \circ T_i^{-1}$ dönüşümünün $T_i(A_i)$ kümesi üzerindeki sabiti $t$'dir ve tersinin sabiti de $t$'dir. @prop:haus-lipschitz ve $\mathcal{H}^m(T_i(A_i)) = \det T_i \, |A_i|$ ile şunu elde ederiz:
$$ t^{-m} \det T_i \, |A_i| \le \mu(A_i) \le t^m \det T_i \, |A_i| . $$ {#eq:arco-piece-image}
Şimdi $x \in A_i$ ve $M = Df(x) \, T_i^{-1}$ olsun. @eq:lipf-linearization-derivative gereğince bütün $w$'ler için $\frac1t |w| \le |Mw| \le t|w|$ olur. Demek ki $M^{\mathsf T} M$'nin özdeğerleri $t^{-2}$ ile $t^2$ arasındadır ve $t^{-m} \le J_M \le t^m$ olur. $J_M = Jf(x) / \det T_i$ olduğundan, $A_i$ üzerinde integral almak şunu verir:
$$ t^{-m} \det T_i \, |A_i| \le \int_{A_i} Jf \, dx \le t^m \det T_i \, |A_i| . $$ {#eq:arco-piece-integral}
Buna göre $t^{-2m} \int_{A_i} Jf \le \mu(A_i) \le t^{2m} \int_{A_i} Jf$ olur. $i$ üzerinden toplam, $A$ için aynı eşitsizliktir. $\int_A Jf$ ve $\mu(A)$ sayıları $t$'ye bağlı değildir. $t \to 1$ için bunlar eşittir.

*Adım 2: Hiçbir $x \in A$ için $Df(x)$ birebir değildir.* O zaman $A$ üzerinde $Jf = 0$ olur ve $\mu(A) = 0$ olduğunu göstermeliyiz. $\mathcal{H}^m(f(A)) = 0$ olduğunu göstermek yeter ve $|A| < \infty$ varsayabiliriz. $0 < \varepsilon \le 1$ için şu dönüşümü tanımlayalım:
$$ F(x) = (f(x), \varepsilon x) \in \mathbb{R}^N \times \mathbb{R}^m . $$ {#eq:arco-epsilon-map}
Bu dönüşüm Lipschitz ve birebirdir ve $x \in A$ için $DF(x)$ birebirdir. $DF^{\mathsf T} DF = Df^{\mathsf T} Df + \varepsilon^2 I$ olur. $Df(x)$'in bir çekirdeği olduğundan bu matrisin en küçük özdeğeri $\varepsilon^2$'dir. Diğerleri en çok $L^2 + \varepsilon^2$'dir; burada $L$, $f$'nin bir sabitidir. Demek ki $A$ üzerinde $JF \le \varepsilon \, (L^2 + 1)^{(m-1)/2}$ olur ve $F$ için Adım 1 şunu verir:
$$ \mathcal{H}^m(F(A)) = \int_A JF \, dx \le \varepsilon \, (L^2 + 1)^{(m-1)/2} |A| . $$
$(y, z) \mapsto y$ izdüşümünün sabiti $1$'dir ve bu izdüşüm $F(A)$'yı $f(A)$ üzerine örten olarak götürür. Demek ki $\mathcal{H}^m(f(A))$ için de aynı sınır geçerlidir. $\varepsilon \to 0$ için bu değer $0$'dır.
:::

::: figure fig:arco-pieces {fig=n20-arco-pieces width=0.95}
(a) $1 \le r \le 2$, $0 \le \theta \le \frac\pi2$ dikdörtgeni $24$ parça hâlinde. (b) Parçaların $f(r, \theta) = (r \cos \theta, r \sin \theta)$ altındaki görüntüleri. Her parçanın görüntüsü, bir doğrusal dönüşüm altındaki görüntüsüne yakındır (kesikli çizgi). Bu örnekte kesikli çizilen her dikdörtgenin alanı, halka parçasının alanına kesin olarak eşittir.
:::

Adım 2, kritik noktalar kümesinin görüntüsünün küçük olduğunu söyler: *$f \colon \mathbb{R}^m \to \mathbb{R}^N$ Lipschitz ve $m \le N$ ise $\{Jf = 0\}$ kümesinin görüntüsünün $\mathcal{H}^m$-ölçüsü $0$'dır*. $m = N$ için bu, yalnızca Lipschitz olan dönüşümler için Sard teoremidir.

## Açık kümeler üzerindeki dönüşümler

$U \subset \mathbb{R}^m$ açık olsun ve $f \colon U \to \mathbb{R}^N$, $U$'nun her kompakt alt kümesi üzerinde Lipschitz olsun. O zaman @eq:arco-area bütün ölçülebilir $A \subset U$ kümeleri için geçerlidir. Gerçekten de $U$, kapanışları $U$ içinde olan $B_j$ açık yuvarlarının sayılabilir bir birleşimidir. @thm:lipf-kirszbraun gereğince $\mathbb{R}^m$ üzerinde, $B_j$ üzerinde $f_j = f$ olan $f_j$ Lipschitz dönüşümleri vardır ve dolayısıyla $B_j$ üzerinde $Jf_j = Jf$ olur. $A$'yı ayrık ölçülebilir $A_j \subset B_j$ kümelerine bölün, teoremi $f_j$ ve $A_j$ için kullanın ve toplayın. Bu kısmın ve @sec:arco-coarea kısmının diğer sonuçları da böyle dönüşümler için aynı biçimde geçerlidir, ama bir noktaya dikkat etmek gerekir. $f$'nin $U$ üzerindeki Jacobi determinantı sınırsız olabilir, bu yüzden her iki işareti de alan bir $g$ fonksiyonu için $g \, Jf$'nin integrallenebilir olduğunu bilmeliyiz. $g$'nin integrallenebilirliği yetmez. @lem:arco-images içindeki madde 1'in kestirimi, $A$'nın tamamı üzerinde geçerli bir $L$ sabiti gerektirir. Bunu artık ayrıca belirtmeden kullanıyoruz. Açık bir küme üzerinde $C^1$ sınıfından her dönüşüm bu türdendir.

## Değişken değiştirme

::: corollary cor:arco-change (Değişken değiştirme)
$1 \le m \le N$ olsun ve $f \colon \mathbb{R}^m \to \mathbb{R}^N$ Lipschitz olsun. Her Lebesgue ölçülebilir $g \colon \mathbb{R}^m \to [0, \infty]$ fonksiyonu için şu eşitlik geçerlidir:
$$ \int_{\mathbb{R}^m} g(x) \, Jf(x) \, dx = \int_{\mathbb{R}^N} \Big( \sum_{x \in f^{-1}(y)} g(x) \Big) d\mathcal{H}^m(y) . $$ {#eq:arco-change}
$g$ gerçek değerli ve ölçülebilir ise ve $g \, Jf$ integrallenebilir ise, toplam $\mathcal{H}^m$-hemen her $y$ için mutlak yakınsar ve formül geçerlidir. $f$, ölçülebilir $A$ kümesi üzerinde birebir ise, $A$ üzerinde $h \circ f$ ölçülebilir olacak şekildeki her $h \colon \mathbb{R}^N \to [0, \infty]$ fonksiyonu için, örneğin her Borel fonksiyonu için, şu eşitlik geçerlidir:
$$ \int_A h(f(x)) \, Jf(x) \, dx = \int_{f(A)} h \, d\mathcal{H}^m . $$ {#eq:arco-change-injective}
:::

::: proof
$c_j > 0$ ve $A_j$ kümeleri ölçülebilir olmak üzere $g = \sum_j c_j 1_{A_j}$ yazalım. Bu, her ölçülebilir $g \ge 0$ için mümkündür, çünkü $g$ basit fonksiyonların artan bir dizisinin limitidir. $A_j$ için yazılan @eq:arco-area eşitliğini $c_j$ ile çarpın ve toplayın. Sağda $c_j \, \mathcal{H}^0(A_j \cap f^{-1}(y))$ terimlerinin $j$ üzerinden toplamı, $g(x)$'in $x \in f^{-1}(y)$ noktaları üzerinden toplamıdır. Bu, @eq:arco-change eşitliğidir.

Gerçek değerli bir $g$ fonksiyonu için sonucu $g^+$ pozitif kısmı ve $g^-$ negatif kısmı için kullanın. Her iki integral de sonludur. Demek ki hemen her $y$ için her iki toplam da sonludur ve çıkarma yapabiliriz. Son formül için $g = 1_A \cdot (h \circ f)$ alın. $y \in f(A)$ üzerinde toplamın yalnız bir terimi vardır, o da $h(y)$'dir; diğer noktalar üzerinde toplam $0$'dır.
:::

$m = N$ ve bir $f$ difeomorfizması için bu, @thm:cvar-change-of-variables sonucudur. Şimdi $f$'nin pürüzsüz ya da birebir olması gerekmez ve $\det Df = 0$ olan noktalar bir zarar vermez.

::: example ex:arco-square-map (İki kez sayan bir dönüşüm)
$D$ birim diski üzerinde $f(z) = z^2$ olsun ve $h \ge 0$, $D$ üzerinde bir Borel fonksiyonu olsun. Her $y \in D$, $y \ne 0$ noktasının üzerinde $\pm z$ gibi iki nokta vardır (@fig:arco-multiplicity). Demek ki @eq:arco-change, $g = h \circ f$ ile şunu verir:
$$ \int_D h(z^2) \, 4 |z|^2 \, dz = 2 \int_D h(y) \, dy . $$
$h(y) = |y|^{-1}$ ile sol taraf $4 \, |D| = 4\pi$ olur. Demek ki $\int_D |y|^{-1} dy = 2\pi$ olur ve kutupsal koordinatlar bunu doğrular.
:::

::: figure fig:arco-multiplicity {fig=n20-arco-multiplicity width=0.95}
Birim disk üzerinde $z \mapsto z^2$ dönüşümü. (a) Karşılıklı iki daire dilimi ile $z$ ve $-z$ noktaları. (b) Her iki dilimin görüntüsü aynıdır, açısı iki katı olan bir daire dilimidir ve her iki nokta da $z^2$ noktasının üzerindedir. Diskteki her $y \ne 0$ için $y$ üzerindeki noktaların sayısı $2$'dir.
:::

::: check chk:arco-area
1. @eq:arco-counting içindeki $N_i$ neden genel olarak $y$ üzerindeki noktaların sayısından küçüktür?
2. $f \colon \mathbb{R} \to \mathbb{R}$ Lipschitz ve $[0, 1]$ üzerinde sabit olsun. Alan formülü $A = [0, 1]$ için ne söyler? $\mathcal{H}^0(A \cap f^{-1}(y))$ ne kadar büyüktür?
3. İspat, $f$'nin hemen her yerde türevlenebilir olduğunu nerede kullanır?
:::
