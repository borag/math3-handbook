---
title: Suslin'in doğrusu
source: content/F9-forcing/03-choice-gch-in-l/07-gchl-suslin.md
source_hash: "5883897a"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Gerçek sayı doğrusu, sıralamasıyla betimlenebilir. Yoğundur, uç noktası yoktur, tamdır ve sayılabilir yoğun bir alt kümesi vardır. Cantor'un bir teoremine göre bu dört özellik onu izomorfizma farkıyla belirler (@exr:gchl-dense-orders). Suslin 1920'de son özelliğin yerine daha zayıf bir özelliğin konup konamayacağını sordu: *ayrık açık aralıklardan oluşan her aile sayılabilirdir* [@suslin1920]. Böyle bir sıralama yine gerçek sayı doğrusu mudur?

Cevap ZFC tarafından belirlenmez. Bu kısım, doğrular hakkındaki soruyu ağaçlar hakkında bir soruya dönüştürür ve sonra $\mathbf{L}$'de hayır cevabını veren bir ağaç kurar.

Bir $(K, <)$ doğrusal sıralamasında iki nokta arasında hep üçüncü bir nokta varsa bu sıralamaya *yoğun* denir. *Açık aralık*, $a < b$ olmak üzere $(a, b) = \{x : a < x < b\}$ biçiminde bir kümedir. Bir $D \subseteq K$ kümesi boş olmayan her açık aralıkla kesişiyorsa bu kümeye *$K$'de yoğun* denir. Sayılabilir yoğun bir alt kümesi olan sıralamaya *ayrılabilir* denir. İkişer ikişer ayrık, boş olmayan açık aralıklardan oluşan her aile sayılabilirse sıralama *sayılabilir zincir koşulunu* (ccc) sağlar. Ayrılabilir bir sıralama ccc'yi sağlar: ailenin her aralığı sayılabilir yoğun kümenin bir noktasını içerir ve farklı aralıklar farklı noktalar içerir.

::: definition def:gchl-suslin-line (Suslin doğrusu)
Uç noktası olmayan, ccc'yi sağlayan ve ayrılabilir olmayan yoğun bir doğrusal sıralamaya **Suslin doğrusu** (Suslin line) denir. Hiçbir Suslin doğrusunun var olmadığını söyleyen önermeye **Suslin hipotezi** (Suslin's hypothesis) (SH) denir.
:::

Sıralamanın tam olmasını istemiyoruz. Bu hiçbir şeyi değiştirmez. $K$ bir Suslin doğrusu olsun ve $\bar{K}$ onun kesimlerle elde edilen tamlaması olsun. $\bar{K}$'nin boş olmayan her açık aralığı $K$'nin noktalarını içerir, bu yüzden $\bar{K}$ de ccc'yi sağlar. $\bar{K}$'nin sayılabilir yoğun bir $\bar{D}$ kümesi olsaydı, $\bar{D}$'nin herhangi iki noktası arasında $K$'nin bir noktasını seçebilirdik. Bu, $K$'nin sayılabilir yoğun bir kümesi olurdu. O hâlde $\bar{K}$ tam bir Suslin doğrusudur. SH, ancak ve ancak Suslin'in sorusunun cevabı evet ise doğrudur.

## Sayılamaz yükseklikte ağaçlar

::: definition def:gchl-tree (Ağaçlar)
Bir $(T, <_T)$ kısmi sıralı kümesinde her $x \in T$ için $\{y \in T : y <_T x\}$ kümesi $<_T$ ile iyi sıralanmışsa, bu kısmi sıralı kümeye **kümeler kuramında ağaç** (tree in set theory) denir. Elemanlarına *düğüm* denir.

1. $x$'in *yüksekliği*, $\{y : y <_T x\}$ kümesinin sıra tipidir. $T_\alpha$ *düzeyi*, yüksekliği $\alpha$ olan düğümlerin kümesidir. *Ağacın yüksekliği*, $T_\alpha = \emptyset$ olan en küçük $\alpha$'dır. Yüksekliği $\alpha$'dan küçük olan bütün düğümlerin kümesi için $T \restriction \alpha$ yazarız.
2. *Zincir*, herhangi iki düğümü karşılaştırılabilir olan bir alt kümedir. *Dal*, maksimal bir zincirdir. Bir dal, $\alpha$'nın $T$'nin yüksekliğinden küçük olduğu her $T_\alpha$ düzeyiyle kesişiyorsa bu dala *kofinal* denir.
3. *Antizincir*, hiçbir iki düğümü karşılaştırılabilir olmayan bir düğüm kümesidir. (İki düğüm eşitse ya da biri öbürünün altındaysa bu iki düğüm karşılaştırılabilirdir.)
4. Yüksekliği $\omega_1$ olan, düzeyleri sayılabilir olan ve sayılamaz zinciri olmayan bir ağaca **Aronszajn ağacı** (Aronszajn tree) denir.
5. Yüksekliği $\omega_1$ olan, sayılamaz zinciri ve sayılamaz antizinciri olmayan bir ağaca **Suslin ağacı** (Suslin tree) denir.
:::

@fig:gchl-tree bu sözcükleri gösteriyor. Ağaçlar yukarı doğru büyür.

::: figure fig:gchl-tree {fig=f9-gchl-tree width=0.9}
Bir ağacın bir parçası. $T_2$ düzeyinin düğümleri bir sıradadır. Kalın yol bir dalın bir parçasıdır. İşaretli üç düğüm bir antizincir oluşturur: hiçbiri bir başkasının üstünde değildir. Farklı düzeylerdedirler.
:::

Çizgelerde bir ağacın böyle bir sıralaması yoktur ve bu bölümde “ağaç” her zaman tanımdaki anlamı taşır. Her düzey bir antizincirdir, çünkü karşılaştırılabilir ve farklı düğümlerin yükseklikleri farklıdır. O hâlde bir Suslin ağacının düzeyleri sayılabilirdir ve her Suslin ağacı bir Aronszajn ağacıdır (@exr:gchl-suslin-is-aronszajn).

$\omega$ yüksekliği için bu türden hiçbir şey yoktur. [[konig-lemma|König lemması]], yüksekliği $\omega$ olan ve düzeyleri sonlu olan bir ağacın kofinal bir dalı olduğunu söyler (@exr:gchl-konig). Aynısı, düzeyler sayılabilir olduğunda $\omega_1$ yüksekliği için de beklenir. Bu, ZFC'de yanlıştır.

::: theorem thm:gchl-aronszajn (Aronszajn)
Bir Aronszajn ağacı vardır.
:::

Fikir şudur. Düğümler rasyonel sayıların artan dizileridir ve $t$, $s$'yi genişletiyorsa $t$ düğümü $s$'nin üstündedir. Sayılamaz bir zincir, $\omega_1$ tane rasyonel sayıdan oluşan artan bir dizi verirdi ve böyle bir dizi yoktur. Düzeylerin sayılabilir kalmasını ve ağacın bir limit düzeyde durmamasını sağlamalıyız. İlk okumada (a) ile (c) arasındaki koşullara dikkat edin ve limit adımının kontrolünü atlayın.

::: proof
Bir $s : \alpha \to \mathbb{Q}$ fonksiyonu için $\sup s$, değerlerinin $\mathbb{R} \cup \{\infty\}$ içindeki supremumu olsun ve $\sup \emptyset = -\infty$ olsun. $T_\alpha$ kümelerini $\alpha < \omega_1$ için özyinelemeyle, şu koşullarla kurarız.

- (a) $T_\alpha$, kesin artan $s : \alpha \to \mathbb{Q}$ fonksiyonlarından oluşan sayılabilir bir kümedir. $\alpha > 0$ için $\sup s$ sayısı rasyoneldir.
- (b) $s \in T_\alpha$ ve $\beta < \alpha$ ise $s \restriction \beta \in T_\beta$ olur.
- (c) $\beta < \alpha$, $s \in T_\beta$ ve $q > \sup s$ rasyonel ise, $s \subseteq t$ ve $\sup t = q$ olan bir $t \in T_\alpha$ vardır.

*Başlangıç.* $T_0 = \{\emptyset\}$.

*Ardıl adımı.* $T_{\alpha + 1}$, $s \in T_\alpha$ ve $r \in \mathbb{Q}$, $r > \sup s$ olmak üzere bütün $s^\frown r$'lerin kümesi olsun. Burada $s^\frown r$, yeni son değeri $r$ olan $s$'dir. (a) ve (b) koşulları doğrudur ve $\sup s^\frown r = r$ olur. (c) için $s \in T_\beta$ ve $q > \sup s$ olsun. $\beta = \alpha$ ise $t = s^\frown q$ alın. $\beta < \alpha$ ise $\sup s < q' < q$ olan bir $q'$ rasyonel sayısı alın. $\alpha$ için (c) gereğince $s \subseteq t'$ ve $\sup t' = q'$ olan bir $t' \in T_\alpha$ vardır. $t = t'^\frown q$ alın.

*Limit adımı.* $\alpha$ sayılabilir bir limit ordinal olsun. Her $\beta < \alpha$, her $s \in T_\beta$ ve her $q > \sup s$ rasyonel sayısı için bir $t = t(s, q)$ fonksiyonu kurarız. Supremumu $\alpha$ olan $\beta = \alpha_0 < \alpha_1 < \alpha_2 < \dots$ ordinallerini ve supremumu $q$ olan $\sup s < q_1 < q_2 < \dots$ rasyonel sayılarını seçin. $s_0 = s$ olsun. $s_n \in T_{\alpha_n}$ biliniyorsa ve $\sup s_n < q_{n+1}$ ise, (c) gereğince $s_n \subseteq s_{n+1}$ ve $\sup s_{n+1} = q_{n+1}$ olan bir $s_{n+1} \in T_{\alpha_{n+1}}$ vardır. $t = \bigcup_n s_n$ olsun. Bu, $\alpha$'dan $\mathbb{Q}$'ya kesin artan bir fonksiyondur ve $\sup t = q$ olur. $T_\alpha$, bütün bu $t(s, q)$'ların kümesi olsun. Sayılabilir sayıda $(s, q)$ ikilisi vardır, bu yüzden $T_\alpha$ sayılabilirdir. (c) koşulu kuruluş gereği doğrudur. (b) için $\gamma < \alpha$ olsun. O zaman en az bir $n$ için $\gamma < \alpha_n$ olur ve $t \restriction \gamma = s_n \restriction \gamma \in T_\gamma$ elde edilir.

*Ağaç.* $T = \bigcup_{\alpha < \omega_1} T_\alpha$ olsun ve sıralaması “$s \subset t$” olsun. (b) gereğince $t \in T_\alpha$'nın altındaki düğümler, $\beta < \alpha$ olmak üzere $t \restriction \beta$ fonksiyonlarıdır. O hâlde $t$'nin yüksekliği $\alpha$'dır ve $T_\alpha$, $\alpha$'nın düzeyidir. (c) gereğince hiçbir düzey boş değildir. O hâlde $T$, yüksekliği $\omega_1$ olan ve düzeyleri sayılabilir olan bir ağaçtır.

*Sayılamaz zincir yoktur.* $B$ sayılamaz bir zincir olsun. Düzeyler sayılabilirdir ve her biri $B$'nin en çok bir elemanını içerir. O hâlde $B$, tanım kümeleri $\omega_1$'de sınırsız olan fonksiyonlar içerir ve $\bigcup B$, $\omega_1$'den $\mathbb{Q}$'ya kesin artan bir fonksiyondur. Bu fonksiyon birebirdir ve $\mathbb{Q}$ sayılabilirdir. Bu bir çelişkidir.
:::

Bir limit düzeyde kuruluş, dalların büyük bölümünü atmak zorundadır. $T \restriction \omega$ boyunca $2^{\aleph_0}$ dal vardır ve bunların yalnızca sayılabilir sayıda olanı tepesine bir düğüm alır. Böylece ağaç sayılamaz zincirleri kaybedebilir ve yine de devam eder.

::: example ex:gchl-aronszajn-levels (İlk düzeyler)
Bu ağacın ilk dört düzeyi şunlardır:

| Düzey | Düğümler | Bunlardan biri |
| --- | --- | --- |
| $T_0$ | boş dizi | $\emptyset$ |
| $T_1$ | $r_0 \in \mathbb{Q}$ olmak üzere bütün $(r_0)$'lar | $(0)$ |
| $T_2$ | $r_0 < r_1$ olmak üzere bütün $(r_0, r_1)$'ler | $(0, \tfrac{1}{2})$ |
| $T_3$ | $r_0 < r_1 < r_2$ olmak üzere bütün $(r_0, r_1, r_2)$'ler | $(0, \tfrac{1}{2}, \tfrac{2}{3})$ |

Sonlu bir düzeyde bütün artan diziler vardır. $T_\omega$ düzeyi, bir seçimin yapıldığı ilk yerdir. $s = (0)$ ve $q = 1$ için $\alpha_n = n + 1$ ve $q_n = n/(n+1)$ alın. Şunu seçebiliriz:
$$ t = \left(0, \tfrac{1}{2}, \tfrac{2}{3}, \tfrac{3}{4}, \dots\right), \qquad \sup t = 1 . $$
Bu, $\omega$ düzeyinin bir düğümüdür. Sonraki düzey, her $r > 1$ rasyonel sayısı için $t^\frown r$'yi içerir. $\sum 1/n!$ serisinin kısmi toplamlarının $(1, 1 + \tfrac{1}{2}, 1 + \tfrac{1}{2} + \tfrac{1}{6}, \dots)$ dizisi de bütün sonlu düzeylerden geçen bir dal verir. Bu dizinin supremumu olan $e - 1$ rasyonel değildir, bu yüzden bu dalın üstünde bir düğüm yoktur.
:::

Bu ağacın sayılamaz bir antizinciri vardır (@exr:gchl-special ve @exr:gchl-union-antichains). O hâlde bir Suslin ağacı değildir. Sayılamaz antizincirlerden kaçınmak için çok daha ince bir kuruluş gerekir.

## Doğrulardan ağaçlara ve geriye

::: theorem thm:gchl-suslin-line (Doğrular ve ağaçlar)
Bir Suslin doğrusu ancak ve ancak bir Suslin ağacı varsa vardır.
:::

İspatın üç parçası vardır. Bir doğrudan, aralıklardan oluşan bir ağaç elde ederiz. Sonra bir Suslin ağacının yerine düzgün biçimli bir Suslin ağacının konabileceğini gösteririz. Son olarak düzgün ağacın dalları bir doğru oluşturur. Birinci parça kısadır. İlk okumada ondan sonra durabilirsiniz. @fig:gchl-line-tree birinci ve son parçayı gösteriyor.

::: figure fig:gchl-line-tree {fig=f9-gchl-line-tree width=0.95}
Sol: bir doğrunun aralıkları bir ağaç oluşturur. Sonraki bir aralık, önceki bir aralığın hiçbir uç noktasını içermez, bu yüzden iki aralık ya iç içedir ya da ayrıktır. Sağ: bir ağacın dalları bir doğru oluşturur. $b$ ve $b'$ dalları $x$ düğümünün üstünde ayrılır ve hangi dalın solda olduğunu $x$'in iki ardılının sıralaması belirler.
:::

::: proof
*Birinci parça: doğrudan ağaca.* $K$ bir Suslin doğrusu olsun. $\alpha < \omega_1$ üzerinde özyinelemeyle, $a_\alpha < b_\alpha$ olan $I_\alpha = [a_\alpha, b_\alpha]$ kapalı aralıklarını seçeriz. $I_\gamma$'nın $\gamma < \alpha$ için seçildiğini varsayalım. $E_\alpha = \{a_\gamma, b_\gamma : \gamma < \alpha\}$ kümesi sayılabilirdir. $K$ ayrılabilir olmadığından $E_\alpha$ yoğun değildir. O hâlde $E_\alpha$'nın hiçbir noktasını içermeyen, boş olmayan bir açık aralık vardır. $K$ yoğun olduğundan bu aralıkta $a_\alpha < b_\alpha$ seçebiliriz. O hâlde $I_\alpha$, önceki bir aralığın hiçbir uç noktasını içermez.

$\gamma < \alpha$ olsun. Ne $a_\gamma$ ne de $b_\gamma$, $I_\alpha$'dadır. O hâlde $I_\alpha$, $I_\gamma$'nın bir yanındadır ya da $a_\gamma < a_\alpha < b_\alpha < b_\gamma$ olur. Sözle: *sonraki bir aralık önceki bir aralıktan ayrıktır ya da onun içinin bir alt kümesidir.* $T = \{I_\alpha : \alpha < \omega_1\}$ olsun ve $J \subset I$ ise $I <_T J$ olsun.

*$T$ bir ağaçtır.* $I_\gamma <_T I_\alpha$ ise $\gamma < \alpha$ olur, çünkü sonraki bir aralık önceki bir aralığı kapsamaz. $I_\alpha$'nın altındaki iki aralık $I_\alpha$'nın noktalarını ortak olarak içerir, bu yüzden karşılaştırılabilirdir. $I_\alpha$'nın altındaki düğümler bir zincirdir ve indisleri gibi sıralanmışlardır. O hâlde iyi sıralanmışlardır.

*Sayılamaz antizincir yoktur.* Karşılaştırılamayan iki aralık ayrıktır. İçleri, boş olmayan ayrık açık aralıklardır. O hâlde ccc gereğince her antizincir sayılabilirdir.

*Sayılamaz zincir yoktur.* Sayılamaz bir zincirin var olduğunu varsayalım. Bu zincir iyi sıralanmıştır, bu yüzden $\xi < \omega_1$ olmak üzere $J_0 \supset J_1 \supset \dots \supset J_\xi \supset \dots$ biçiminde bir başlangıç parçası vardır. $c_\xi$, $J_\xi$'nin sol uç noktası olsun. O zaman $c_\xi < c_{\xi + 1}$ olur, çünkü $J_{\xi + 1}$, $J_\xi$'nin içinin bir alt kümesidir. $(c_\xi, c_{\xi+1})$ açık aralıkları boş değildir ve ikişer ikişer ayrıktır ve bunlardan $\aleph_1$ tane vardır. Bu, ccc ile çelişir.

*Yükseklik.* Yüksekliği $\omega_1$ olan bir düğümün altında sayılamaz bir zincir olurdu. O hâlde yükseklik en çok $\omega_1$'dir. Düzeyler antizincirdir, bu yüzden sayılabilirdir ve $T$ sayılamazdır. O hâlde yükseklik $\omega_1$'dir.
:::

Dönüş yolu için iyi biçimli bir ağaca ihtiyacımız var.

::: definition def:gchl-normal-tree (Normal ağaç)
Yüksekliği $\omega_1$ olan bir $T$ ağacı şu koşulları sağlıyorsa bu ağaca *normal* denir:

1. yüksekliği $0$ olan tek bir düğümü, yani *kökü* vardır ve düzeyleri sayılabilirdir;
2. her düğümün sonsuz sayıda dolaysız ardılı vardır;
3. her düğümün üstünde, daha yüksekteki her $T_\alpha$ düzeyinde, $\alpha < \omega_1$, bir düğüm vardır;
4. $x$ ve $y$'nin limit olan yükseklikleri aynıysa ve altlarındaki düğümler aynıysa $x = y$ olur.
:::

::: lemma lem:gchl-normal-tree (Suslin ağaçları normal olabilir)
Bir Suslin ağacı varsa normal bir Suslin ağacı vardır.
:::

::: proof
$T$ bir Suslin ağacı olsun. Düzeyleri sayılabilirdir.

*Adım 1: büyümeyeni çıkarın.* $T'$, üstünde sayılamaz sayıda düğüm bulunan $x \in T$ düğümlerinin kümesi olsun. $x \in T'$ ve $y <_T x$ ise $y \in T'$ olur. O hâlde $T'$ içindeki yükseklikler $T$'dekilerle aynıdır. $x \in T'$ olsun ve $\alpha < \omega_1$, $x$'in yüksekliğinden büyük olsun. $T \restriction (\alpha + 1)$ kümesi sayılabilirdir. O hâlde $x$'in üstündeki sayılamaz sayıda düğümün yüksekliği $\alpha$'dan büyüktür. Bunların her biri, $x <_T z$ olan sayılabilir sayıdaki $z \in T_\alpha$ düğümlerinden birinin üstündedir. O hâlde bu $z$'lerden birinin üstünde sayılamaz sayıda düğüm vardır. $\alpha$ düzeyinde, $x$'in üstünde bir $z \in T'$ bulduk. Aynı şekilde $T_0$ bir $x_0 \in T'$ düğümü içerir, çünkü $T$ sayılamazdır. $T^1 = \{x \in T' : x_0 \le_T x\}$ olsun. Bu ağaç 1 ve 3 koşullarını sağlar. $T$'nin bir parçasıdır, bu yüzden sayılamaz zinciri ve sayılamaz antizinciri yoktur.

*Adım 2: bazı düzeyleri tutun.* $x \in T^1$ olsun. $T^1$'de $x$'in üstündeki düğümler bir zincir oluşturmaz, çünkü böyle bir zincir sayılamaz olurdu. O hâlde $x$'in üstünde karşılaştırılamayan iki düğüm, $y_0$ ve $z_0$ vardır. Aynı şekilde $y_0$'ın üstünde karşılaştırılamayan $y_1$ ve $z_1$ düğümleri, sonra $y_1$'in üstünde $y_2$ ve $z_2$ düğümleri vardır ve bu böyle sürer. $z_0, z_1, z_2, \dots$ düğümlerinin herhangi ikisi karşılaştırılamaz. $\alpha$, bunların bütün yüksekliklerinin üstünde sayılabilir bir ordinal olsun. Her $z_n$'nin $\alpha$ düzeyinde üstünde bir düğüm vardır ve bu düğümler farklıdır. O hâlde $x$'in $\alpha$ düzeyinde, dolayısıyla $\alpha$'dan sonraki her düzeyde üstünde sonsuz sayıda düğüm vardır. $T^1 \restriction (\xi + 1)$ sayılabilir olduğundan, yüksekliği en çok $\xi$ olan bütün $x$ düğümleri için işe yarayan bir $g(\xi) > \xi$ ordinali vardır. Şöyle tanımlayalım:
$$ c_0 = 0, \qquad c_{\xi + 1} = g(c_\xi), \qquad c_\lambda = \sup_{\xi < \lambda} c_\xi \ \text{ şu limitler için: } \lambda < \omega_1 . $$
$T^2$, $T^1$'in yüksekliği bir $c_\xi$ olan düğümlerinin kümesi olsun. $T^2$'de böyle bir düğümün yüksekliği $\xi$'dir. Artık 1, 2 ve 3 koşulları doğrudur ve $T^2$ hâlâ $T$'nin bir parçasıdır.

*Adım 3: limitler.* Bir $\lambda$ limiti ve yüksekliği $\lambda$ olan bir $x \in T^2$ düğümü için $b_x$, $x$'in altındaki düğümlerin kümesi olsun. Limit yükseklikteki bütün düğümleri çıkarırız ve her $b_x$ kümesi için, $b_{x'} = b_x$ olan bütün $x'$ düğümlerinin yerine yeni bir $n(b_x)$ düğümü koyarız. Yeni düğüm, $b_x$'in hâlâ duran düğümlerinin üstünde ve $b_{x'} = b_x$ olan bir $x'$ düğümünün üstünde bulunmuş olan bütün düğümlerin altındadır. İki yeni düğümün sıralaması geçişkenlikten çıkar. $T^3$ yeni ağaç olsun. $T^2$'nin yüksekliği limit olmayan bir düğümünün $T^3$'teki yüksekliği aynıdır. O hâlde 1, 3 ve 4 koşulları doğrudur. 2 koşulu $n(b_x)$ için geçerlidir, çünkü $x$'in dolaysız ardılları $n(b_x)$'in dolaysız ardıllarıdır.

*$T^3$ bir Suslin ağacıdır.* Yüksekliği $\omega_1$'dir. $A$, $T^3$'te bir antizincir olsun. $A$'daki her yeni düğümün yerine onun dolaysız ardıllarından birini koyun. Sonuç aynı büyüklükte bir antizincirdir ve $T^2$'nin bir alt kümesidir. O hâlde $A$ sayılabilirdir. $B$, $T^3$'te sayılamaz bir zincir olsun. $B$'nin düğümlerinin altındaki bütün düğümlerin kümesi de bir zincirdir ve her ardıl yükseklikten bir düğüm içerir. O hâlde $T^2$'de sayılamaz bir zincir verir. Bu olanaksızdır.
:::

Sıradaki ispat, @thm:gchl-suslin-line için verilen ispatın son parçasıdır.

::: proof
*Son parça: ağaçtan doğruya.* @lem:gchl-normal-tree gereğince normal bir ağaçla başlayabiliriz. $T$ normal bir Suslin ağacı olsun. Her $x$ düğümü için, dolaysız ardıllarının kümesi üzerinde $\mathbb{Q}$'ya izomorf bir $<_x$ sıralaması seçin. Bu küme sayılabilir ve sonsuzdur, bu yüzden bu olanaklıdır. $K$, $T$'nin bütün dallarının kümesi olsun. Her dal sayılabilirdir ve son düğümü yoktur, çünkü her düğümün ardılları vardır.

*Sıralama.* $b \ne b'$ iki dal olsun. Bir dal maksimal bir zincirdir, bu yüzden ikisinden hiçbiri öbürünün alt kümesi değildir. O hâlde farklı düğümlere sahip oldukları en küçük bir yükseklik vardır. Bu yükseklik $0$ değildir, çünkü tek bir kök vardır. Limit de değildir, çünkü 4 koşulu gereğince alttaki düğümler düğümü belirler. O hâlde bir $\zeta$ için $\zeta + 1$'dir ve $b$ ile $b'$ dallarının $\zeta$ yüksekliğindeki $x$ düğümü aynıdır. $y \in b$ ve $y' \in b'$ sonraki düğümler olsun. $y <_x y'$ ise $b < b'$ olsun. Bu sözlük sıralamasıdır ve bu nedenle $K$'nin doğrusal bir sıralamasıdır.

*Yoğundur, uç noktası yoktur.* $b < b'$ olsun ve $x$, $y$, $y'$ yukarıdaki gibi olsun. $x$'in $y <_x z <_x y'$ olan bir $z$ dolaysız ardılı vardır. $\{x' : x' \le_T z\}$ kümesi bir zincirdir ve Zorn lemması gereğince bir dalın içinde kapsanır. Her $z$ düğümü için $K_z$, $z$'den geçen dalların kümesi olsun. Şunu gösterdik:
$$ \emptyset \ne K_z \subseteq (b, b') . $$ {#eq:gchl-cone}
O hâlde $K$ yoğundur. Aynı şekilde, kökün $b$'deki ardılının solunda kalan bir ardılı $b$'den küçük bir dal, sağında kalan bir ardılı da daha büyük bir dal verir.

*ccc.* Boş olmayan ayrık açık aralıklardan oluşan bir aile alalım. @eq:gchl-cone gereğince bunların her biri için, $K_z$ aralığın boş olmayan bir alt kümesi olacak şekilde bir $z$ düğümü buluruz. Bu düğümlerden ikisi karşılaştırılabilir olsaydı, iki $K_z$ kümesinden biri öbürünü kapsardı ve aralıklar ayrık olmazdı. O hâlde düğümler bir antizincir oluşturur ve aile sayılabilirdir.

*Ayrılabilir değildir.* $D \subseteq K$ sayılabilir olsun. $D$'deki her dal sayılabilirdir. O hâlde öyle bir $\alpha < \omega_1$ vardır ki $D$'deki hiçbir dalın $\alpha$ yüksekliğinde bir düğümü yoktur. $x$, yüksekliği $\alpha$ olan bir düğüm olsun. O zaman $K_x \cap D = \emptyset$ olur. $x$'in $y <_x y'$ olan iki dolaysız ardılını ve $b \in K_y$, $b' \in K_{y'}$ dallarını alın. $b$ ile $b'$ arasındaki bir dal $x$'ten geçer. O hâlde $(b, b')$, $K_x$ içinde boş olmayan bir açık aralıktır ve $D$'nin hiçbir noktasını içermez. O hâlde $D$ yoğun değildir ve $K$ bir Suslin doğrusudur.
:::

## Elmas bir Suslin ağacı verir

$\omega_1$ adımda bir ağaç kurarız. Düzeyleri sayılabilir olmalı ve her antizincir sonsuza kadar sayılabilir kalmalıdır. $2^{\aleph_1}$ olası antizincir vardır. Bir $\alpha$ limit adımında bir antizincir bulursak ve bu antizincir o ana kadar maksimalse, onu *mühürleyebiliriz*. Bunu yapmak için $\alpha$ düzeyinin düğümlerini, her biri antizincirin bir elemanının üstünde olacak şekilde seçeriz. O zaman sonraki her düğüm de bir elemanın üstündedir ve antizincire artık hiçbir şey eklenemez. $\Diamond$ ilkesi her adımda bize hangi antizinciri mühürlememiz gerektiğini söyler. @fig:gchl-seal böyle bir adımı gösteriyor.

::: figure fig:gchl-seal {fig=f9-gchl-seal width=0.95}
$\alpha$ limit adımı. $A_\alpha$ tahmini, ağacın $\alpha$'nın altındaki kısmının maksimal bir antizinciridir (halkalar). Her $x$ düğümü için $x$'ten geçen ve bir halka içeren bir dal seçeriz ve onun tepesine yeni bir düğüm koyarız. Sonraki bütün düğümler $\alpha$ düzeyinin üstündedir, bu yüzden bir halkanın üstündedirler.
:::

::: lemma lem:gchl-chain-antichain (Zincirler antizincir verir)
$T$, yüksekliği $\omega_1$ olan ve her düğümünün en az iki dolaysız ardılı bulunan bir ağaç olsun. $T$'nin sayılamaz antizinciri yoksa sayılamaz zinciri de yoktur.
:::

::: proof
$B$ sayılamaz bir zincir olsun. $B$'nin düğümlerinin altındaki bütün düğümleri eklersek $B$ yine bir zincirdir. O hâlde $B$'nin her düzeyde bir düğümü olduğunu varsayabiliriz. Her $x \in B$ için $z_x$, $x$'in $B$'de olmayan bir dolaysız ardılı olsun. $x <_T x'$ düğümleri $B$'de olsun. $z_x$ ve $z_{x'}$ karşılaştırılabilirse $z_x <_T z_{x'}$ olur, çünkü $z_x$'in yüksekliği daha küçüktür. $z_{x'}$'nün altındaki düğümler, $x'$ ve $x'$'nün altındaki düğümlerdir. O hâlde $z_x \le_T x'$ ve dolayısıyla $z_x \in B$ olur. Bu yanlıştır. O hâlde $\{z_x : x \in B\}$ sayılamaz bir antizincirdir.
:::

::: theorem thm:gchl-suslin-tree (Jensen)
$\Diamond$ geçerliyse bir Suslin ağacı vardır.
:::

::: proof
$(A_\alpha : \alpha < \omega_1)$ bir elmas dizisi olsun. Ağacımızın düğümleri sayılabilir ordinallerdir. $T_\alpha$ düzeyi $\{\omega \cdot \alpha + n : n \in \omega\}$ kümesidir. O hâlde küme olarak $T \restriction \alpha = \omega \cdot \alpha$ olur ve sıralamayı tanımlamamız gerekir. Bunu düzey düzey yaparız ve şu koşulu koruruz.

- (E) $x \in T_\beta$ ve $\beta < \alpha$ ise $T_\alpha$ düzeyinde $x$'in üstünde bir düğüm vardır.

*Ardıl adımı.* Sonsuz $T_{\alpha + 1}$ kümesini, her $x \in T_\alpha$ düğümü için bir parça olacak şekilde, sonsuz sayıda sonsuz parçaya ayırın. $x$'in parçasındaki düğümleri $x$'in ve $x$'in altındaki bütün düğümlerin üstüne koyun. (E) koşulu $\alpha + 1$ için doğrudur.

*Limit adımı.* $\alpha$ sayılabilir bir limit ordinal olsun. $T \restriction \alpha$ üzerindeki sıralama bilinmektedir. $A_\alpha \subseteq T \restriction \alpha$ ise ve $A_\alpha$, $T \restriction \alpha$ ağacında maksimal bir antizincirse *mühürleme durumunda* olduğumuzu söyleriz. Her $x \in T \restriction \alpha$ için $T \restriction \alpha$'nın $x \in b_x$ olan kofinal bir $b_x$ dalını şöyle seçeriz. Mühürleme durumunda $x$ ile karşılaştırılabilir bir $a \in A_\alpha$ vardır, çünkü $A_\alpha$ maksimaldir. $y_0$, $x$ ile $a$'nın büyük olanı olsun. Öbür durumda $y_0 = x$ olsun. Supremumu $\alpha$ olan ve hepsi $y_0$'ın yüksekliğinden büyük olan $\alpha_1 < \alpha_2 < \dots$ ordinallerini seçin. (E) gereğince, $n \ge 1$ için $y_n \in T_{\alpha_n}$ olacak şekilde $y_0 <_T y_1 <_T y_2 <_T \dots$ düğümleri vardır. $b_x$, en az bir $n$ için $z \le_T y_n$ olan bütün $z$ düğümlerinin kümesi olsun. Bu, $\alpha$'nın altındaki her düzeyle kesişen bir zincirdir.

$T \restriction \alpha = \omega \cdot \alpha$ kümesi sayılabilirdir. Elemanlarını tekrarsız bir $x_0, x_1, x_2, \dots$ listesi olarak yazın ve $\omega \cdot \alpha + n$ düğümünü $b_{x_n}$'nin bütün düğümlerinin üstüne koyun. Bu, $\alpha$ için (E)'yi verir.

*Bir mühürleme adımından sonra.* Mühürleme durumunda $T_\alpha$'nın her düğümü $A_\alpha$'nın bir elemanının üstündedir. Yüksekliği $\alpha$'dan büyük olan her düğüm $T_\alpha$'nın bir düğümünün üstündedir. O hâlde daha sonra ne yaparsak yapalım, *yüksekliği en az $\alpha$ olan her düğüm $A_\alpha$'nın bir elemanının üstündedir*.

*Sayılamaz antizincir yoktur.* Ağacın yüksekliği $\omega_1$'dir. $A$, $T$'de bir antizincir olsun. Zorn lemması gereğince maksimal bir antizincirin içinde kapsanır, bu yüzden $A$'nın maksimal olduğunu varsayabiliriz. $x \in \omega_1$ için $h(x)$, $x$ ile karşılaştırılabilir olan en küçük $a \in A$ olsun. $C$, $\omega \cdot \alpha = \alpha$ olan ve her $x < \alpha$ için $h(x) < \alpha$ olan $\alpha < \omega_1$ limit ordinallerinin kümesi olsun.

*$C$ bir clubdır.* Kapalıdır, çünkü her iki koşul da limitlere geçer. $\gamma_0 < \omega_1$ olsun. $\omega \cdot \gamma_n$'den büyük ve her $x < \gamma_n$ için $h(x)$'ten büyük olan, $\gamma_{n+1} > \gamma_n$ koşulunu da sağlayan bir $\gamma_{n + 1} < \omega_1$ seçin. Bu olanaklıdır, çünkü sayılabilir ordinallerden oluşan sayılabilir bir kümenin sayılabilir bir üst sınırı vardır. O zaman $\sup_n \gamma_n$, $C$'dedir. O hâlde $C$ sınırsızdır.

$\alpha \in C$ olsun. O zaman $T \restriction \alpha = \omega \cdot \alpha = \alpha$ olur. $A \cap \alpha$ kümesi $T \restriction \alpha$'da bir antizincirdir ve her $x \in T \restriction \alpha$, $h(x) \in A \cap \alpha$ ile karşılaştırılabilirdir. O hâlde $A \cap \alpha$, $T \restriction \alpha$'da *maksimal* bir antizincirdir.

$A$'nın yakalandığı yerler durağan bir küme oluşturduğundan, $A \cap \alpha = A_\alpha$ olan bir $\alpha \in C$ vardır. Bu adımda mühürleme durumundaydık. O hâlde yüksekliği en az $\alpha$ olan her düğüm $A \cap \alpha$'nın bir elemanının üstündedir. $A$'nın bir $a \ge \alpha$ elemanı olsaydı, $a$'nın yüksekliği en az $\alpha$ olurdu ve $a$, $A$'nın başka bir elemanının üstünde olurdu. Ama $A$ bir antizincirdir. O hâlde $A = A \cap \alpha$ sayılabilirdir.

*Sayılamaz zincir yoktur.* Bu, @lem:gchl-chain-antichain ile verilen sonuçtur.
:::

::: corollary cor:gchl-suslin-in-l (Suslin hipotezi L'de geçerli değildir)
$\mathbf{V} = \mathbf{L}$ ise bir Suslin doğrusu vardır. O hâlde ZF tutarlıysa ZFC, SH'yi ispatlamaz.
:::

::: proof
Birinci önerme @thm:gchl-diamond, @thm:gchl-suslin-tree ve @thm:gchl-suslin-line teoremlerinden çıkar. İkincisi, birincisinden ve @thm:gchl-consistency teoreminden çıkar.
:::

SH de tutarlı mıdır? Evet, tutarlıdır ve bunun için zorlama gerekir. Bir Suslin ağacı elde etmek için zorlamayı ilk olarak S. Tennenbaum ve ondan bağımsız olarak T. Jech kullandı [@tennenbaum1968; @jech1967]. Sonra R. Solovay ve Tennenbaum, içinde hiçbir Suslin ağacı olmayan bir model buldu [@solovaytennenbaum1971]. Kısım 7.6 bir Suslin ağacına kısmi sıralı küme olarak bakar ve Bölüm 9 Suslin ağacı olmayan bir model kurar.

::: check chk:gchl-suslin
1. $T$, sıfırlardan ve birlerden oluşan bütün sonlu dizilerin ağacı olsun. Yüksekliği nedir? Sonsuz bir antizincir ve kofinal bir dal bulun.
2. Bir Suslin ağacının bir düzeyinde neden $\aleph_1$ tane düğüm olamaz?
3. @thm:gchl-suslin-tree için verilen ispat, $\Diamond$'ın yalnızca bir yerde değil, durağan bir küme üzerinde tahmin ettiğini nerede kullanır?
4. Doğrudan ağaca geçen ispatta neden önceki bütün uç noktalardan kaçınan kapalı aralıklar alırız?
:::
