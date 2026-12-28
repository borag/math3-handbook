---
title: Deformasyon farkıyla uzaylar
source: content/G5-algebraic-topology/01-homotopy/01-htpy-examples.md
source_hash: "c65730ae"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Tırnaksız (sans serif) bir yazı tipinin büyük harflerini düzlemde doğru parçalarının ve yayların birleşimi olarak çizin. N3, bunlardan bazılarını kesim noktalarıyla homeomorfizma farkıyla birbirinden ayırdı (@ex:mcon-letters). Şimdi çizgilerin bükülmesine, uzamasına ve kısalmasına izin verin ama kesmeyi ve yapıştırmayı yasaklayın. O zaman T ve X bir noktaya büzülebilir, O ve B ise büzülemiyor gibi görünür. Hangi harfler bu anlamda birbirine benzer? Kısım 1.3 cevabı verir: üç sınıf vardır. Bölüm 2 bu üç sınıfın birbirinden farklı olduğunu ispatlar.

“Benzer” sözünü kesinleştirmek için deformasyon yapan dönüşümlere ihtiyacımız var. Bu, G1, Kısım 12.4'teki homotopi kavramıdır; bu kısım onu hatırlatır. Önce, cildin üzerinde hesap yaptığı uzayları hatırlayalım.

## Altı uzay

G5'teki her yeni değişmez önce altı uzayda hesaplanır. Her biri, kenarları yapıştırılmış bir çokgen ya da disktir, bu yüzden parçaları azdır.

1. $S^1$ çemberi: $[0, 1]$ aralığında $0$ ile $1$ yapıştırılır (@prop:spq-circle).
2. $S^1 \vee S^1$ sekiz şekli: iki çember tek bir noktada yapıştırılır (@def:spq-wedge).
3. $S^n = \{ x \in \mathbb{R}^{n+1} : |x| = 1 \}$ küreleri. $n \ge 1$ için $S^n$, $\mathbb{R}^n$'nin tek nokta kompaktlaştırmasıdır (@prop:tcpt-sphere). Her $S^n$, $D^{n+1} = \{ x \in \mathbb{R}^{n+1} : |x| \le 1 \}$ kapalı diskinin sınırıdır.
4. $T^2$ simidi: $a b a^{-1} b^{-1}$ kelimesiyle verilen kare.
5. $\mathbb{R}P^2$ projektif düzlemi: $abab$ kelimesiyle verilen kare. Aynı zamanda sınırında $aa$ kelimesi olan $D^2$ diskidir: her sınır noktası $z$, $-z$ ile yapıştırılır.
6. $K$ Klein şişesi: $a b a b^{-1}$ kelimesiyle verilen kare.

Kelimeler @fig:spq-gluing-words içindeki gibi okunur. Bu resim Klein şişesini, başka bir köşeden okunan $a b a^{-1} b$ olarak verir: $a b a b^{-1}$ kelimesinde ikinci kenardan başlayın ve $a$ ile $b$ adlarını değiştirin, $a b a^{-1} b$ elde edersiniz. Yani iki kelime aynı kareyi verir. $\mathbb{R}P^2$ karesinin iki köşe sınıfı vardır, $T^2$ ve $K$ karelerinin ise bir tane. Bu fark Bölüm 3'te önem kazanır ve orada $aa$ kelimesiyle verilen disk daha iyi bir modeldir.

## Homotopiler

Bu ciltte dönüşüm, sürekli dönüşüm demektir ve $I = [0, 1]$'dir. $f \colon X \to Y$ dönüşümünden $g \colon X \to Y$ dönüşümüne bir homotopi, $H(x, 0) = f(x)$ ve $H(x, 1) = g(x)$ olan bir $H \colon X \times I \to Y$ dönüşümüdür (@def:fsp-homotopy). $H_t = H(\cdot, t)$ yazarız ve $f$ ile $g$ homotop olduğunda $f \simeq g$ deriz. $t$'yi zaman olarak düşünün: $H_t$ dönüşümleri, $f$'de başlayıp $g$'de biten bir film oluşturur. Yerel kompakt bir Hausdorff uzayı $X$ için homotopi, kompakt-açık topolojili $C(X, Y)$ uzayında $f$'den $g$'ye giden bir yolla aynı şeydir (@prop:fsp-homotopy-paths). Örneğin $f, g \colon X \to \mathbb{R}^n$ olan herhangi iki dönüşüm şu formülle homotoptur:
$$ H(x, t) = (1 - t) f(x) + t g(x) . $$
Aynı formül bir dışbükey kümeye giden dönüşümler için de işler ve @sec:htpy-classes onu sık sık kullanır.

Bu bölümdeki uzayların çoğu, yukarıdaki altı uzay gibi bölüm uzaylarıdır ve bir $Y$ bölüm uzayı üzerindeki homotopi, $Y \times I$ üzerinde bir dönüşümdür. Bunun sürekli olduğunu kontrol etmek için $Y \times I$'nın $X \times I$'nın bir bölüm uzayı olmasını isteriz. G1 bunu ispatlamaz; biz burada üstel yasayla ispatlıyoruz (@thm:fsp-exponential-law).

::: lemma lem:htpy-quotient-product (Bir bölüm dönüşümünün aralıkla çarpımı)
$q \colon X \to Y$ bir bölüm dönüşümü olsun. O zaman $q \times \mathrm{id} \colon X \times I \to Y \times I$, $(x, t) \mapsto (q(x), t)$, bir bölüm dönüşümüdür.
:::

::: proof
$p = q \times \mathrm{id}$ dönüşümü sürekli ve örtendir. $W$, $p$'nin bölüm topolojisiyle donatılmış $Y \times I$ kümesi olsun. $p$ sürekli olduğu için $Y \times I$'nın her açık kümesi $W$'de açıktır. Karşıtını gösterelim: $j \colon Y \times I \to W$ birim dönüşümü süreklidir.

$p \colon X \times I \to W$ dönüşümü süreklidir. İkinci çarpan olarak $I$ alınırsa, @thm:fsp-exponential-law içindeki 1. madde gereğince $\hat{p}(x)(t) = (q(x), t)$ ile verilen $\hat{p} \colon X \to C(I, W)$ dönüşümü süreklidir. $q(x) = q(x')$ olduğunda $\hat{p}$, $x$ ve $x'$ noktalarında aynı değeri alır. Bu yüzden @thm:spq-quotient-universal gereğince, $h(y)(t) = (y, t)$ olan sürekli bir $h \colon Y \to C(I, W)$ dönüşümü vardır. $I$ yerel kompakt bir Hausdorff uzayıdır, bu yüzden @thm:fsp-exponential-law içindeki 2. madde gereğince $Y \times I$'dan $W$'ye giden $(y, t) \mapsto h(y)(t) = (y, t)$ dönüşümü süreklidir. Bu dönüşüm $j$'dir.
:::

::: lean lem:htpy-quotient-product
:::

::: corollary cor:htpy-quotient-homotopy (Bir bölüm üzerinde homotopiler)
$q \colon X \to Y$ bir bölüm dönüşümü olsun ve $J \colon X \times I \to Z$, $q(x) = q(x')$ olduğunda her zaman $J(x, t) = J(x', t)$ olan bir dönüşüm olsun. O zaman $H(q(x), t) = J(x, t)$ bir $H \colon Y \times I \to Z$ dönüşümü tanımlar.
:::

::: proof
$J$, her $(q \times \mathrm{id})^{-1}(y, t)$ kümesinde sabittir, bu yüzden @thm:spq-quotient-universal ve @lem:htpy-quotient-product sürekli $H$ dönüşümünü verir.
:::

::: lean cor:htpy-quotient-homotopy
:::

Demek ki simidi deforme etmek için kareyi deforme ederiz ve formülün, kelimenin yapıştırdığı noktalarda aynı değeri vermesini sağlarız. Altı uzayın bütün homotopileri böyle kurulur.

## Cildin planı

Bir homotopi denkliği (@sec:htpy-equivalence), iki uzayın benzer olduğunu gösterir. İki uzayın benzer olmadığını göstermek için değişmezlere ihtiyacımız var: homotopi denkliği altında değişmeyen nesneler. Kesim I, ilk değişmezi, yani temel grubu, Bölüm 2 ile 4 arasında kurar. Kesim II homolojiyi hücrelerden ve tekil simplekslerden Bölüm 5 ile 8 arasında, Kesim III ise kohomolojiyi, çarpımlarını ve Poincaré dualitesini Bölüm 9 ile 12 arasında kurar. Her değişmez altı uzaydan bazılarını birbirinden ayırır. Bu bölümde yalnızca sonlu uzaylar için böyle bir ispat vardır: Stong testi homotopi tipine karar verir (@sec:htpy-finite).

::: check chk:htpy-examples
1. $\mathbb{R}$'nin $x \mapsto x^2$ dönüşümünden $0$ sabit dönüşümüne bir homotopi yazın.
2. Simitte karenin hangi noktası $(0, 0)$ köşesine yapıştırılır? $abab$ kelimesi $(0, 0)$'dan başlayarak saat yönünün tersine okunduğunda, projektif düzlemde hangisi yapıştırılır?
3. $q \colon [0, 1] \to S^1$, $0$ ile $1$'i yapıştırsın. @cor:htpy-quotient-homotopy gereğince $J(s, t) = (1 - t) s$ ifadesi $S^1$ üzerinde bir homotopi tanımlar mı?
:::
