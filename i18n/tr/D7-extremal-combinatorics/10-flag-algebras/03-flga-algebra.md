---
title: Cebir ve limitleri
source: content/D7-extremal-combinatorics/10-flag-algebras/03-flga-algebra.md
source_hash: "8989cb23"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Zincir kuralı modunda doğrusal bileşimler

Bir $F$ bayrağı çok büyük bir çizgedeki yoğunluğunun yerine geçiyorsa, zincir kuralı $F$ ile $\sum_M p(F; M)\, M$ ifadesinin aynı sayının yerine geçtiğini söyler. Bu yüzden bunların eşit olduğunu kabul ederiz.

::: definition def:flga-algebra (Bayrak cebiri)
$\sigma$, büyüklüğü $k$ olan bir tip olsun. $\mathbb{R}\mathcal{F}^\sigma$, tabanı izomorfizma farkıyla bütün büyüklüklerdeki bütün $\sigma$-bayraklarının kümesi olan gerçek vektör uzayı olsun. Bu uzayın elemanları bayrakların sonlu doğrusal bileşimleridir. $\mathcal{K}^\sigma$, şu biçimdeki bütün elemanların gerdiği alt uzay olsun:
$$ F - \sum_{M \in \mathcal{F}^\sigma_m} p(F; M)\, M , \qquad F \in \mathcal{F}^\sigma_\ell , \quad k \le \ell \le m . $$ {#eq:flga-relations}
$\sigma$ tipinin **bayrak cebiri** (flag algebra), $\mathcal{A}^\sigma = \mathbb{R}\mathcal{F}^\sigma / \mathcal{K}^\sigma$ bölüm uzayıdır; buradaki çift doğrusal çarpım, büyüklükleri $\ell_1, \ell_2$ olan $F_1, F_2$ bayrakları için şöyle verilir:
$$ F_1 \cdot F_2 = \sum_{M \in \mathcal{F}^\sigma_m} p(F_1, F_2; M)\, M , \qquad m \ge \ell_1 + \ell_2 - k . $$ {#eq:flga-product}
:::

Bir bayrağı ve onun $\mathcal{A}^\sigma$ içindeki sınıfını aynı harfle yazarız. Çarpım $m$'ye ve temsilcilere bağlı gibi görünür, bu yüzden ispatlanacak bir şey vardır.

::: proposition prop:flga-well-defined (Çarpım iyi tanımlıdır)
@def:flga-algebra içindeki çarpım $m$'ye bağlı değildir, temsilcilere de bağlı değildir. Bu çarpımla $\mathcal{A}^\sigma$ değişmeli ve birleşmeli bir cebirdir ve $1_\sigma$ bayrağı onun birimidir.
:::

::: proof
*$m$ büyüklüğü.* $\ell_1 + \ell_2 - k \le m \le m'$ olsun. @eq:flga-product içindeki her $M \in \mathcal{F}^\sigma_m$ yerine, $M' \in \mathcal{F}^\sigma_{m'}$ olmak üzere $\sum_{M'} p(M; M')\, M'$ yazarız. Bu, toplamı $\mathcal{K}^\sigma$'nın bir elemanı kadar değiştirir. $M'$'nün katsayısı $\sum_M p(F_1, F_2; M)\, p(M; M')$ olur ve @eq:flga-chain-pairs gereğince bu, $p(F_1, F_2; M')$ sayısıdır. Demek ki $m$ ve $m'$ için toplamlar $\mathcal{A}^\sigma$ içinde eşittir.

*Temsilciler.* Çarpım $\mathbb{R}\mathcal{F}^\sigma$ üzerinde çift doğrusal ve simetriktir. Bu yüzden, @eq:flga-relations içindeki $F = F_1$ ve $m = m_1$ olan bir eleman ile bir $F_2$ bayrağının çarpımının $\mathcal{A}^\sigma$ içinde 0 verdiğini göstermek yeter. $m \ge m_1 + \ell_2 - k$ alalım. Her $M \in \mathcal{F}^\sigma_m$ için şuna ihtiyacımız var:
$$ p(F_1, F_2; M) = \sum_{N \in \mathcal{F}^\sigma_{m_1}} p(F_1; N)\, p(N, F_2; M) . $$
$M$'nin kök olmayan köşelerinden oluşan, $m_1 - k$ ve $\ell_2 - k$ elemanlı ayrık kümelerin rastgele bir $(T, S_2)$ ikilisini seçelim, sonra da $\ell_1 - k$ elemanlı rastgele bir $S_1 \subseteq T$ kümesi seçelim. $(S_1, S_2)$ ikilisi, ayrık kümelerin rastgele bir ikilisidir. Sağ taraf seçimleri, $T$'nin köklerle birlikte gerdiği $N$ bayrağına göre sınıflandırır, sol taraf ise sınıflandırmaz.

*Cebir yasaları.* $p(F_1, F_2; M) = p(F_2, F_1; M)$ olduğundan çarpım değişmelidir. Birleşme yasası için $p(F_1, F_2, F_3; M)$, kök olmayan köşelerden oluşan rastgele üç ayrık kümenin bu üç bayrağı verme olasılığı olsun. $M$'nin büyüklüğü $m \ge \ell_1 + \ell_2 + \ell_3 - 2k$ olsun. Son adımdaki gibi, $(F_1 \cdot F_2) \cdot F_3$ çarpımının katsayısı şudur:
$$ \sum_{N} p(F_1, F_2; N)\, p(N, F_3; M) = p(F_1, F_2, F_3; M) $$
Bu, $M$'deki katsayıdır ve burada $N$, $\mathcal{F}^\sigma_{\ell_1 + \ell_2 - k}$ kümesini dolaşır. Sağ taraf üç bayrağın sırasına bağlı değildir.

*Birim.* $1_\sigma$ bayrağına ait küme boştur, bu yüzden $p(1_\sigma, F; M) = p(F; M)$ olur. Demek ki $\mathcal{A}^\sigma$ içinde $1_\sigma \cdot F = \sum_M p(F; M)\, M = F$ olur.
:::

$F = 1_\sigma$ için @eq:flga-relations bağıntısı şunu söyler:

$$ 1_\sigma = \sum_{M \in \mathcal{F}^\sigma_m} M \qquad \text{her sayı için: } m \ge k . $$ {#eq:flga-unit-sum}

Demek ki aynı büyüklükteki bütün bayrakların yoğunluklarının toplamı 1'dir. Bütün çizgelerin sınıfında ve $\sigma = 1$ için $e + \bar e = 1_\sigma$ elde ederiz. @ex:flga-products şu çarpımları verir:

$$ e^2 = \alpha_3 + \alpha_5 , \qquad e \bar e = \tfrac12 (\alpha_1 + \alpha_4) , \qquad \bar e^2 = \alpha_0 + \alpha_2 . $$ {#eq:flga-edge-products}

Bir deneme olarak, $e^2 + 2 e \bar e + \bar e^2$ büyüklüğü 3 olan altı bayrağın hepsinin toplamıdır ve bu, $1_\sigma = (e + \bar e)^2$ olur. @fig:flga-product daha büyük bir çarpımı gösteriyor.

::: figure fig:flga-product {fig=d7-flga-product width=1}
Üçgen içermeyen çizgelerin sınıfında $\alpha_1 \cdot \alpha_2$ çarpımı. İki bayrak yalnızca kökü, yani kareyi paylaşır. $\alpha_1$'de kökün tek bir komşusu vardır, $\alpha_2$'de ise ayrıt kökten geçmez. Çarpım, büyüklüğü 5 olan beş bayrak üzerinden bir toplamdır. Bunların üçünün katsayısı $\frac16$, ikisinin katsayısı $\frac13$'dir.
:::

::: example ex:flga-five-terms (Şekildeki beş terim)
$\alpha_2$'nin ayrıtı $xy$ olsun, $z, w$ de $\alpha_1$'in öbür köşeleri olsun ve $rz$ ayrıtı bulunsun. Üçgen içermeyen bir çizgede $z$, $x$ ve $y$ köşelerinin en çok birine komşudur ve $w$ için de aynısı geçerlidir. $x$ ve $y$'yi adlandırmazsak beş durum vardır: yeni ayrıt yok; $zx$; $wx$; $zx$ ve $wx$; $zx$ ve $wy$. Bunlar, büyüklüğü 5 olan ve $p(\alpha_1, \alpha_2; M) > 0$ koşulunu sağlayan beş $M$ bayrağıdır.

$\alpha_2$ için $S_2$ kümesinin $\binom42 = 6$ seçimi vardır ve $S_1$ geriye kalandır. $S_2$ kümesi, $r$'nin komşusu olmayan iki köşe arasındaki bir ayrıt olmalıdır. $wx$ ve $zx, wx$ durumlarında $xy$ ve $xw$ ayrıtlarının her ikisi de olabilir ve geriye kalan her seferinde $\alpha_1$'dir. Bu yüzden katsayı $\frac26$'dir. $zx, wy$ durumunda $\alpha_2$ için $yw$ ayrıtı olabilir, ama geriye kalan $\{z, x\}$ kümesidir ve bu küme $\alpha_4$'ü gerer. Bu yüzden bu katsayı, ilk iki durumdaki gibi $\frac16$'dir.
:::

## Çizgelerin limitleri

::: definition def:flga-homomorphism (Pozitif homomorfizma)
Bütün $f, g$ için $\varphi(fg) = \varphi(f)\varphi(g)$, ayrıca $\varphi(1_\sigma) = 1$ ve her $\sigma$-bayrağı $F$ için $\varphi(F) \ge 0$ koşullarını sağlayan bir $\varphi \colon \mathcal{A}^\sigma \to \mathbb{R}$ doğrusal dönüşümüne **pozitif homomorfizma** (positive homomorphism) denir.
:::

@eq:flga-unit-sum gereğince $M \in \mathcal{F}^\sigma_m$ için $\varphi(M)$ değerlerinin toplamı 1'dir. Bu yüzden her bayrak için $0 \le \varphi(F) \le 1$ olur. $\varphi$'yi, içinde $F$'nin yoğunluğu $\varphi(F)$ olan ideal bir sonsuz çizge olarak okuyabiliriz.

::: proposition prop:flga-limit-homomorphism (Limitler pozitif homomorfizmalardır)
$G_1, G_2, \dots$, büyüklükleri sonsuza ıraksayan bir $\sigma$-bayrakları dizisi olsun.

1. Öyle bir alt dizi vardır ki her $\sigma$-bayrağı $F$ için $p(F; G_i)$ yakınsar.
2. Her $\sigma$-bayrağı $F$ için $p(F; G_i)$ yakınsıyorsa, $\varphi(F) = \lim_{i \to \infty} p(F; G_i)$ bir $\varphi \colon \mathcal{A}^\sigma \to \mathbb{R}$ pozitif homomorfizması tanımlar.
:::

::: proof
*Madde 1.* Her büyüklük için sonlu sayıda $\sigma$-bayrağı vardır, bu yüzden bütün bayraklar sayılabilir bir $F_1, F_2, \dots$ listesi oluşturur. Bütün yoğunluklar $[0, 1]$ içindedir. Bu yüzden $(G_i)$ dizisinin, $F_1$'in yoğunluklarının yakınsadığı bir alt dizisi vardır. Onun da $F_2$'nin yoğunluklarının da yakınsadığı bir alt dizisi vardır ve böyle devam ederiz. Şimdi birinci alt dizinin ilk terimini, sonra ikincinin daha sonraki bir terimini, sonra üçüncünün ondan da sonraki bir terimini alalım ve böyle sürdürelim. Bu köşegen dizi, $j$'inci teriminden başlayarak $j$'inci alt dizinin bir alt dizisidir. Bu yüzden her $F_j$'nin yoğunlukları bu dizi boyunca yakınsar.

*Madde 2.* $\varphi(F)$ sayıları $\mathbb{R}\mathcal{F}^\sigma$ üzerinde bir doğrusal dönüşüme genişler. @eq:flga-relations içindeki elemanlardan birini alalım. @lem:flga-chain gereğince, $G_i$'nin en az $m$ köşesi olduğu anda $p(F; G_i) = \sum_M p(F; M)\, p(M; G_i)$ olur. Toplam sonludur, bu yüzden limite geçebiliriz ve $\varphi$ bu elemanda 0'dır. Demek ki $\varphi$, $\mathcal{K}^\sigma$ üzerinde 0'dır ve $\mathcal{A}^\sigma$ üzerinde bir doğrusal dönüşüm verir.

$F_1, F_2$, büyüklükleri $\ell_1, \ell_2$ olan bayraklar olsun, $k$ sayısı $\sigma$'nın büyüklüğü olsun ve $m = \ell_1 + \ell_2 - k$ olsun. @lem:flga-product gereğince $p(F_1; G_i)\, p(F_2; G_i)$ ve $p(F_1, F_2; G_i)$ sayılarının limiti aynıdır. Birinci limit $\varphi(F_1) \varphi(F_2)$'dir. @eq:flga-chain-pairs gereğince ikincisi $\sum_M p(F_1, F_2; M)\, \varphi(M) = \varphi(F_1 \cdot F_2)$ olur. Her iki taraf da çift doğrusal olduğundan $\varphi(fg) = \varphi(f)\varphi(g)$ eşitliği bütün $f, g$ için geçerlidir. Son olarak, $p(1_\sigma; G_i) = 1$ eşitliği bütün $i$ için geçerlidir ve bütün yoğunluklar en az 0'dır.
:::

$\varphi$'ye dizinin *limiti* deriz. Karşıtı da doğrudur: her $\mathcal{A}^\sigma \to \mathbb{R}$ pozitif homomorfizması, $\sigma$-bayraklarından oluşan bir dizinin limitidir [@razborov2007]. Bunu ispatsız ifade ediyoruz ve kullanmıyoruz.

::: example ex:flga-blowup-limit (Bir şişirmenin limiti)
$H$, $[h]$ üzerinde üçgen içermeyen bir çizge olsun ve $G_t = H(t)$, parçalarının büyüklüğü $t$ olan şişirme olsun (@def:esst-blowup). $G_t$'nin $\ell$ rastgele köşesini seçelim. $t \to \infty$ iken bunların parçalarının ortak dağılımı, $[h]$'nin bağımsız düzgün rastgele $x_1, \dots, x_\ell$ elemanlarının ortak dağılımına yakınsar, çünkü $\ell$ bağımsız düzgün rastgele köşenin hepsinin farklı olma olasılığı 1'e yakınsar. Bu yüzden bütün yoğunluklar yakınsar ve $\varphi(F)$, $x_i x_j \in E(H)$ için $i \sim j$ olan çizgenin $F$'ye izomorf olma olasılığıdır.

$H$ için $C_5$ beşgenini ve $F = C_5$ alalım. Örneklem ancak beş eleman farklıysa bir beşgendir. (Aynı parçadaki iki köşenin komşuları aynıdır ve bir beşgende hiçbir iki köşe için bu olmaz.) Buna göre
$$ \varphi(C_5) = \frac{5!}{5^5} = \frac{24}{625} = 0.0384 . $$ {#eq:flga-pentagon-density}
:::

$k \ge 1$ köşeli bir tip için biraz dikkat gerekir. Bir $G_i$ çizgesi $\sigma$'nın hiçbir kopyasını içermeyebilir ve o zaman hiçbir $\sigma$-bayrağının çizgesi $G_i$ değildir. Bu yüzden hiçbir zaman $\mathcal{A}^\sigma$ üzerindeki bir limitle başlamayız. $\mathcal{A}^\emptyset$ üzerindeki bir $\varphi$ limitiyle başlarız; bu limit her çizge dizisinin bir alt dizisi için vardır. Sonraki kısım $\mathcal{A}^\sigma$'nın elemanlarını $\mathcal{A}^\emptyset$'ye indirir ve $\sigma$'yı germeyen rastgele kökler 0 sayılır.

::: check chk:flga-algebra
1. Bütün çizgelerin sınıfında $e$'yi $\alpha_0, \dots, \alpha_5$ bayraklarının bir bileşimi olarak yazın.
2. $\varphi$, $\mathcal{A}^1$ üzerinde $\varphi(e) = \frac13$ olan bir pozitif homomorfizma olsun. $\varphi(\bar e)$ ve $\varphi(\alpha_3 + \alpha_5)$ nedir?
3. @ex:flga-blowup-limit içinde $H = K_2$ olsun. Üç köşeli dört çizge için $\varphi(F)$ değerini bulun.
:::
