---
title: Borulama
source: content/G9-differential-topology/10-exotic-spheres/05-exot-plumbing.md
source_hash: "8d87e8a9"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Milnor'un demetleri için $H^4(W) = \mathbb{Z}$'dir, bu yüzden $W$'nin imzası yalnızca $\pm 1$'dir. İspatın, $7$ modülünde $0$ olmayan bir sayıya ulaşmak için $p_1$ sınıfına ihtiyacı vardı. Bu kısımda $p_1 = 0$ olan ve imzası $8$ olan bir $W$ manifoldu kuruyoruz. O zaman denklem $45 \cdot 8 = 360 = 7p_2$ der ve $7$, $360$'ı bölmez.

Bunun için imzası $8$ olan ve köşegeninde çift sayılar bulunan unimodüler bir form arıyoruz. Böyle bir formun rankı en az $8$'dir. Rankı $8$ olan böyle bir form biliyoruz: @ex:hndl-e8 içindeki $E_8$ matrisi. Orada sekiz düğümden oluşan bir diyagram, formu bu olan bir 4-manifold vermişti. Burada aynı şeyi 4-kürelerle yapıyoruz.

## İki demet ve bir kare

$E_1$ ve $E_2$, $S^m$ üzerinde rankı $m$ olan iki yönlendirilmiş vektör demetinin disk demetleri olsun, $m \geq 2$. Lif $D^m$'dir. Her tabanda bir disk seçin ve bu diskin üzerinde, tabanın ve lifin yönlendirmelerini ve lifteki uzunluğu koruyan koordinatlar seçin. Böylece $E_i$, noktaları $(x, y)$ olan bir $D^m \times D^m$ karesi içerir; burada $x$ tabanda, $y$ liftedir.

::: definition def:exot-plumbing (Borulama) {lean="none: Mathlib has no gluing of manifolds with boundary"}
$E_1$ ile $E_2$'nin **borulama**sı (plumbing), iki karenin şu kuralla özdeşleştirildiği $E_1 \cup E_2$ uzayıdır:
$$ (x, y) \in E_1 \quad \sim \quad (y, x) \in E_2 . $$ {#eq:exot-plumbing}
Her köşesinde $S^m$ üzerinde bir disk demeti bulunan bir ağaç için bunu her ayrıt için yaparız. Bir tabandaki, farklı ayrıtlara ait diskler ayrıktır.
:::

Demek ki @fig:exot-plumbing içindeki gibi, bir demetin taban yönleri öbürünün lif yönleridir. İki sıfır kesiti bir noktada, karenin merkezinde kesişir ve bu kesişim transversaldir.

::: figure fig:exot-plumbing {fig=g9-exot-plumbing width=1.0}
En düşük boyutta borulama; $m$-disklerin yerinde aralıklar var. (a) Her birinin tabanındaki bir diskin üzerinde bir kare bulunan iki disk demeti. (b) Kareler, iki çarpan yer değiştirdikten sonra özdeşleştirilir. $S_1$ ve $S_2$ sıfır kesitleri bir noktada buluşur. (c) İkinci demetin karenin dışında kalan bölümü, birinci demet üzerinde bir kulptur. Yapıştırma küresi bir lifin sınırıdır.
:::

*Pürüzsüz yapı.* Uzayın, sınırların buluştuğu yerde bir köşesi vardır. Yeni bir pürüzsüzleştirmeye ihtiyacımız yok, çünkü ikinci demet bir kulptur. Tabanı $S^m = D_- \cup D_+$ olur, burada $D_-$ karenin diskidir. O zaman $E_2$, bir $c \colon S^{m-1} \to SO(m)$ dönüşümü ile, $D_- \times D^m$ ve $D_+ \times D^m$ parçalarının $s \in S^{m-1}$ için $(s, z) \sim (s, c(s)z)$ kuralıyla yapıştırılmasıdır. Birinci parça karedir ve zaten $E_1$ içindedir. Böylece şunu elde ederiz:
$$ E_1 \cup E_2 = E_1 \cup_\varphi (D_+ \times D^m) , \qquad \varphi(s, c(s)z) = (x, y) = (z, s) . $$ {#eq:exot-plumbing-handle}
$\varphi$'nin görüntüsü $D^m \times S^{m-1}$'dir, yani $E_1$'in sınırının bir parçasıdır. Demek ki borulama, bir $m$-kulp eklenmiş $E_1$'dir ve pürüzsüz yapıyı @lem:hndl-side verir. $E_1$ içindeki yakayı liflerinin ışınları boyunca, kulptaki yakayı da $D_+$ diskinin ışınları boyunca alırız. $E_2$'nin sıfır kesiti, $E_1$'in diskin merkezi üzerindeki lifinden ve kulbun özünden oluşur. Bu yakalarla sıfır kesiti borulamada pürüzsüz bir küredir ve normal demeti, sınırı çıkarılmış $E_2$'dir. Yapıştırma küresi, diskin merkezi üzerindeki lifin sınırıdır.

*Yönlendirme.* $m$ çift olsun. $\mathbb{R}^m \times \mathbb{R}^m$ uzayının $(x, y) \mapsto (y, x)$ dönüşümü $m$ koordinat çiftinin yerlerini değiştirir, bu yüzden determinantı $(-1)^m = 1$'dir. Demek ki $E_1$ ve $E_2$ taban ve lif ile yönlendirilmişse, borulamanın her ikisiyle de uyuşan bir yönlendirmesi vardır.

*Ağaçlar.* Bir ağacın köşelerini, her yeni köşe kendinden önceki köşelerin tek birine bağlı olacak şekilde sıralayın. Birinci demet, bir $m$-kulp eklenmiş $D_- \times D^m$'dir. Sonraki her demet bir $m$-kulp daha demektir. @ex:tubn-disc-product gereğince, $r$ köşeli bir ağaç boyunca borulama, $m$ indeksli $r$ kulp eklenmiş bir $D^{2m}$ diskidir.

## Formu $E_8$ olan manifold

Şimdi @fig:exot-e8 içindeki $E_8$ çizgesi boyunca borulama yapıyoruz. Her köşedeki demet $S^4$'ün teğet demetidir. Euler sayısı $\chi(S^4) = 2$'dir. Bu demet aşikâr değildir, ama $TS^4 \oplus \varepsilon^1$ aşikârdır.

::: proposition prop:exot-e8-plumbing ($E_8$ borulaması) {lean="none: Mathlib has the determinant of the matrix but no plumbing of bundles"}
$W$, $TS^4$'ün birim disk demetinin sekiz kopyasının $E_8$ çizgesi boyunca, yukarıdaki yönlendirmeyle borulaması olsun. $\Sigma_E = \partial W$ olsun.

1. $W$ kompakt, basit bağlantılı bir 8-manifolddur. Sekiz sıfır kesiti $H_4(W)$'nin bir tabanıdır. Bu tabanda kesişim formunun matrisi $E_8$'dir ve $\sigma(W) = 8$'dir.
2. $p_1(TW) = 0$.
3. $\Sigma_E$, boyutu $7$ olan bir homotopi küresidir.
4. $\ell(\Sigma_E) = 6$. Demek ki $\Sigma_E$ bir egzotik küredir.
:::

::: proof
*Madde 1.* $W$, $4$ indeksli sekiz kulp eklenmiş $D^8$'dir. @lem:hndl-core gereğince basit bağlantılıdır ve $k \neq 0, 4$ için $H_k(W) = 0$'dır. $W_i$, ilk $i$ demetin borulaması olsun. $H_3(W_{i-1}) = 0$ olduğundan $H_4(W_i)/H_4(W_{i-1}) \cong H_4(W_i, W_{i-1}) \cong \mathbb{Z}$ olur ve yeni kulbun özü bir üreteçtir. $S_i$ sıfır kesiti bu kulpla tam olarak özde kesişir. Demek ki $S_i$'nin sınıfı bölümün bir üretecidir. Tümevarımla $[S_1], \dots, [S_8]$, $H_4(W)$'nin bir tabanıdır.

@lem:hndl-form-count gereğince form kesişme noktalarını sayar. $S_i$'yi $TS^4$'ün bir kesiti boyunca itmek, @eq:oint-euler-zeros ve @thm:oint-poincare-hopf gereğince $S_i \cdot S_i = \chi(S^4) = 2$ verir. $i$ ile $j$ arasındaki bir ayrıt için küreler bir kez, bir karenin merkezinde kesişir. Orada $S_i$ $x$-düzlemidir, $S_j$ $y$-düzlemidir ve $W$'nin yönlendirmesi $(x, y)$'nin yönlendirmesidir. Demek ki $S_i \cdot S_j = 1$. Ayrıt yoksa küreler ayrıktır. Bu, @ex:hndl-e8 içindeki matristir. Determinantı $1$'dir, bütün pivotları pozitiftir ve imza $8$'dir.

*Madde 2.* $H_3(W) = 0$ olduğundan $H^4(W) = \operatorname{Hom}(H_4(W), \mathbb{Z})$ olur. Demek ki derecesi $4$ olan bir sınıf, her $S_i$ üzerine kısıtlaması $0$ ise $0$'dır. $S_i$ boyunca $TW$ demeti, $TS_i$ ile normal demetin toplamıdır ve her ikisi de $TS^4$'tür. @exr:vbd-tsn-sum gereğince $TS^4$, aşikâr bir doğru demeti ekledikten sonra aşikârdır. Demek ki $p_1(TS^4 \oplus TS^4) = 0$.

*Madde 3, homoloji.* Dualite gereğince $H^k(W, \partial W) \cong H_{8-k}(W)$. Bu, $k = 4$ ve $k = 8$ dışında $0$'dır. $H^k(W)$ grupları $k = 0$ ve $k = 4$ dışında $0$'dır. @prop:hndl-radical gereğince $J \colon H^4(W, \partial W) \to H^4(W)$ dönüşümünün dual tabanlardaki matrisi formun matrisidir. Determinant $1$'dir, bu yüzden $J$ bir izomorfizmadır. Şimdi çiftin dizisi, $0 < k < 7$ için $H^k(\Sigma_E) = 0$ ve $H^7(\Sigma_E) \cong H^8(W, \partial W) = \mathbb{Z}$ verir. $H^0(\Sigma_E) = \mathbb{Z}$ ile birlikte, $\Sigma_E$ içindeki dualite onun homolojisinin $S^7$'nin homolojisi olduğunu gösterir.

*Madde 3, temel grup.* Ayrışımı ters çevirin. @prop:hndl-dual gereğince $W$, $\Sigma_E \times [0, 1]$'den $4$ indeksli sekiz kulp ve $8$ indeksli bir kulp ile elde edilir. @lem:hndl-core ve @thm:svk-van-kampen gereğince indeksi en az $3$ olan bir kulp temel grubu değiştirmez. Demek ki $\pi_1(\Sigma_E) \cong \pi_1(W) = 1$.

*Madde 4.* Madde 1 ve 2 gereğince, $7$ modülünde $\ell(\Sigma_E) = 2 \cdot 0 - 8 \equiv 6$ olur. Demek ki $\Sigma_E$, iki yönlendirmenin hiçbiriyle $S^7$'ye difeomorf değildir. @thm:hcob-poincare gereğince $S^7$'ye homeomorftur.
:::

::: figure fig:exot-e8 {fig=g9-exot-e8 width=0.9}
$E_8$ borulaması. (a) Çizge: bir orta köşe ve uzunlukları $1$, $2$ ve $4$ olan üç kol. Her köşedeki sayı, demetin Euler sayısıdır. (b) Sekiz sıfır kesiti. Bunlardan ikisi, köşeleri bir ayrıtla bağlıysa bir noktada buluşur.
:::

@fig:exot-e8 çizgeyi ve sekiz küreyi gösteriyor. $\ell$ sayısı olmadan da akıl yürütebiliriz. $\Sigma_E$, $S^7$'ye difeomorf olsun. O zaman bir $D^8$ diski $W$'yi, $\sigma(N) = 8$ olan pürüzsüz bir $N$ manifolduna kapatır. @lem:exot-signature-gluing gereğince $p_1^2[N] = 0$. İmza teoremi $360 = 45 \cdot 8 = 7p_2[N]$ der. Ama $360 = 7 \cdot 51 + 3$.

*Aynı çizge bir basamak aşağıda.* $TS^4$ yerine $TS^2$ alınınca bu kuruluş @ex:hndl-e8 içindeki 4-manifoldu verir. Sınırının homolojisi $S^3$'ün homolojisidir, ama sınırı basit bağlantılı değildir. İspatın son bölümü geçersiz kalır, çünkü $2$ indeksli bir kulp temel grubu değiştirir.

*Hangisi?* Böylece iki kuruluşumuz var ve $\Sigma_E$'nin Milnor'un demetlerinden biri olup olmadığını sorabiliriz. $\ell$ sayıları bunu dışlamaz: $k = 7$ ile $\ell(M_{4,-3}) = 48 \equiv 6$. @sec:exot-table kısmında daha ince bir sayı bu soruyu karara bağlar.

::: check chk:exot-plumbing
1. $TS^4$'ün disk demetinin iki kopyasını, bir ayrıtlı çizge boyunca borulayın. Formun matrisi nedir ve sınırın $H_3$ grubu nedir?
2. Döngü içeren bir çizge boyunca borulama neden basit bağlantılı değildir?
3. @prop:exot-e8-plumbing, $TS^4$ yerine $\varepsilon^4$'ün disk demetleri alınınca neden doğru değildir? Hangi maddeler geçersiz kalır?
:::
