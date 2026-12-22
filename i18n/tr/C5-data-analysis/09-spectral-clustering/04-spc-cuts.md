---
title: "Kesimler ve gevşetmeleri"
source: content/C5-data-analysis/09-spectral-clustering/04-spc-cuts.md
source_hash: "bed634db"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir çizgenin iki gruba iyi bir ayrımı az ağırlık keser. En küçük kesimi bir en büyük akışla bulmak kolaydır, ama bu kesim çoğu zaman tek bir köşeyi ayırır. Bu kısım kesimi grupların büyüklüklerine karşı dengeler ve @sec:spc-laplacians kısmındaki özvektörlerin, dengelenmiş problemin gevşetilmiş bir biçimini çözdüğünü gösterir.

## Dengeli kesimler

@fig:spc-cuts ağırlıksız küçük bir çizge gösterir. Beş köşeli iki tam çizge iki ayrıtla birleştirilmiştir ve bunlardan birine bir yaprak asılıdır. Ağırlığı 1 olan en küçük kesim yaprağı ayırır. Gördüğümüz ayrım ise 2 ayrıt keser.

::: definition def:spc-ratio-cut (Oran kesimi)
$V$'nin boş olmayan $A_1, \dots, A_k$ kümelerine bir bölüntüsü için **oran kesimi** (ratio cut) şudur:
$$ \operatorname{RatioCut}(A_1, \dots, A_k) = \sum_{j = 1}^k \frac{w(A_j, \bar A_j)}{\lvert A_j \rvert} . $$
:::

::: lean def:spc-ratio-cut
:::

::: definition def:spc-normalized-cut (Normalleştirilmiş kesim)
$V$'nin hacimleri pozitif olan $A_1, \dots, A_k$ kümelerine bir bölüntüsü için **normalleştirilmiş kesim** (normalized cut) şudur:
$$ \operatorname{Ncut}(A_1, \dots, A_k) = \sum_{j = 1}^k \frac{w(A_j, \bar A_j)}{\operatorname{vol} A_j} . $$
:::

::: lean def:spc-normalized-cut
:::

İki grup için ikisi de kesim ile bir cezanın çarpımıdır: $\operatorname{RatioCut}(A, \bar A) = w(A, \bar A) (1 / \lvert A \rvert + 1 / \lvert \bar A \rvert)$; $\operatorname{Ncut}$ için de hacimlerle aynısı geçerlidir. Sabit bir $\lvert A \rvert + \lvert \bar A \rvert = n$ toplamı için ceza, iki büyüklük eşit olduğunda en küçüktür, dolayısıyla küçük gruplar bedel öder. Oran kesimi bir grubun büyüklüğünü köşeleriyle, normalleştirilmiş kesim ayrıtlarıyla ölçer.

::: figure fig:spc-cuts {fig=c5-spc-cuts width=0.95}
İki ayrıtla birleştirilmiş, beş köşeli iki tam çizge; soldakinde bir yaprak vardır. Solda: ağırlığı 1 olan en küçük kesim yaprağı ayırır; oran kesimi 1.1, normalleştirilmiş kesimi $46/45 = 1.0222$'dir. Sağda: iki grup; kesimin ağırlığı 2, oran kesimi $11/15 = 0.7333$ ve normalleştirilmiş kesimi $23/132 = 0.1742$'dir. Dengeli kesimlerin ikisi de sağdaki ayrımı yeğler.
:::

En küçük normalleştirilmiş kesimi bulmak, ızgara çizgelerinde bile, NP-zordur [@shimalik2000]; en küçük oran kesimini bulmak da NP-zordur [@vonluxburg2007]. Bunun yerine problemi gevşetiriz: kesimi, iki değer alan bir vektörün kuadratik formu olarak yazarız ve sonra vektörün istediği değerleri almasına izin veririz.

## İki grup için gevşetmeler

::: theorem thm:spc-ratio-cut-relaxation (Oran kesiminin gevşetmesi)
$A \subset V$ için $A \ne \emptyset$ ve $\bar A \ne \emptyset$ olsun ve
$$ f_i = \sqrt{\lvert \bar A \rvert / \lvert A \rvert} \ \text{ şu köşeler için: } i \in A, \qquad f_i = - \sqrt{\lvert A \rvert / \lvert \bar A \rvert} \ \text{ şu köşeler için: } i \in \bar A . $$
O zaman $f^{\mathsf T} \mathbf{1} = 0$, $\lVert f \rVert^2 = n$ ve $f^{\mathsf T} L f = n \operatorname{RatioCut}(A, \bar A)$ olur. Demek ki böyle her $A$ için $\operatorname{RatioCut}(A, \bar A) \ge \lambda_2(L)$'dir.
:::

::: proof
$a = \lvert A \rvert$ ve $b = \lvert \bar A \rvert$ yazın, dolayısıyla $a + b = n$'dir. O zaman $f^{\mathsf T} \mathbf{1} = a \sqrt{b / a} - b \sqrt{a / b} = \sqrt{ab} - \sqrt{ab} = 0$ ve $\lVert f \rVert^2 = a (b / a) + b (a / b) = n$ olur. @prop:spc-quadratic-forms içinde $A$'nın içindeki ya da $\bar A$'nın içindeki ayrıtlar 0 verir. Aralarındaki her ayrıt şunu verir:
$$ \Big( \sqrt{b / a} + \sqrt{a / b} \Big)^2 = \frac{b}{a} + 2 + \frac{a}{b} = \frac{n}{a} + \frac{n}{b} . $$
Demek ki $f^{\mathsf T} L f = w(A, \bar A) \, n \, (1/a + 1/b) = n \operatorname{RatioCut}(A, \bar A)$'dır. $\mathbf{1}$ vektörü $L$'nin $\lambda_1 = 0$ için bir özvektörüdür ve $f$ ona ortogonaldir. Minimaks ilkesi (@thm:man-courant-fischer) $\lambda_2(L) \le f^{\mathsf T} L f / f^{\mathsf T} f = \operatorname{RatioCut}(A, \bar A)$ verir.
:::

::: lean thm:spc-ratio-cut-relaxation
:::

::: theorem thm:spc-ncut-relaxation (Normalleştirilmiş kesimin gevşetmesi)
$A \subset V$ için $\operatorname{vol} A > 0$ ve $\operatorname{vol} \bar A > 0$ olsun ve
$$ f_i = \sqrt{\operatorname{vol} \bar A / \operatorname{vol} A} \ \text{ şu köşeler için: } i \in A, \qquad f_i = - \sqrt{\operatorname{vol} A / \operatorname{vol} \bar A} \ \text{ şu köşeler için: } i \in \bar A . $$
O zaman $f^{\mathsf T} D \mathbf{1} = 0$, $f^{\mathsf T} D f = \operatorname{vol} V$ ve $f^{\mathsf T} L f = \operatorname{vol} V \operatorname{Ncut}(A, \bar A)$ olur. Demek ki böyle her $A$ için $\operatorname{Ncut}(A, \bar A) \ge \lambda_2(L_{\mathrm{sym}})$'dir.
:::

::: proof
@thm:spc-ratio-cut-relaxation teoreminin ispatı $a = \operatorname{vol} A$, $b = \operatorname{vol} \bar A$ ve $a + b = \operatorname{vol} V$ ile uygulanır. Bir kümenin köşeleri üzerinden her toplam şimdi $i$ köşesini $d_i$ ağırlığıyla sayar, dolayısıyla $f^{\mathsf T} D \mathbf{1} = a \sqrt{b / a} - b \sqrt{a / b} = 0$ ve $f^{\mathsf T} D f = a (b / a) + b (a / b) = \operatorname{vol} V$ olur. Kümeler arasındaki ayrıtlar $f^{\mathsf T} L f = w(A, \bar A) \operatorname{vol} V (1 / a + 1 / b)$ verir. Demek ki $R(f) = \operatorname{Ncut}(A, \bar A)$'dır ve @eq:spc-lambda2 sınırı verir.
:::

::: lean thm:spc-ncut-relaxation
:::

İki teorem ayrık bir problemi kuadratik formların bir oranına dönüştürür. En küçük oran kesimi, özel iki değerli biçimdeki $f \perp \mathbf{1}$ vektörleri üzerinde $f^{\mathsf T} L f / f^{\mathsf T} f$'nin en küçük değeridir. Biçimi bırakın; bütün $f \perp \mathbf{1}$'ler üzerindeki en küçük değer $\lambda_2(L)$'dir ve ona bir Fiedler vektöründe ulaşılır. Aynı yolla en küçük normalleştirilmiş kesim @eq:spc-lambda2 problemine gevşetilir; bunun çözümü $L_{\mathrm{rw}}$'nin bir $u$ özvektörü, yani $L u = \lambda D u$'nun bir çözümüdür. Bu, Shi ve Malik'in yöntemidir [@shimalik2000].

D3'ün $\mu_2 \le 2 h(G)$ sınırı (@thm:gmx-cheeger) aynı gevşetmedir. Ağırlıksız bir çizge ve $s = \lvert X \rvert \le n/2$ olan bir $X$ kümesi için $\operatorname{RatioCut}(X, \bar X) = w(X, \bar X) (1/s + 1/(n - s)) \le 2 w(X, \bar X) / s$'dir, dolayısıyla @thm:spc-ratio-cut-relaxation $\mu_2 = \lambda_2(L) \le 2 h(G)$ verir.

Gevşetilmiş vektör iki değer almaz ve onu bir ayrıma yuvarlamamız gerekir. En basit yuvarlama elemanların işaretidir; @sec:spc-cheeger kısmı ise güvencesi olan bir yuvarlama verir. Gevşetme kötü olabilir: sınırlar geçerlidir, ama en iyi ayrım $\lambda_2$'nin çok üstünde olabilir.

## Yine karate kulübü

Tablo kulübün iki ayrımını karşılaştırır: @sec:spc-opening kısmındaki, $L$'nin Fiedler vektörünün işaretine göre ayrım ve üyelerin seçtiği ayrım. Büyüklüklerde ve hacimlerde önce üye 1'in tarafı yazılmıştır.

| ayrım | kesim | büyüklükler | hacimler | RatioCut | Ncut |
| --- | --- | --- | --- | --- | --- |
| Fiedler vektörünün işareti | 10 | 15, 19 | 66, 90 | 1.1930 | 0.2626 |
| kulüpler | 11 | 17, 17 | 81, 75 | 1.2941 | 0.2825 |

Teoremlerin sınırları $\lambda_2(L) = 0.4685$ ve $\lambda_2(L_{\mathrm{sym}}) = 0.1323$'tür; ikisinin de çok altındadırlar. Üyeler en küçük kesimi seçmedi: onların ayrımı, işarete göre ayrımdan bir bağ fazla keser. İşarete göre ayrım üye 3 ve 9'da, @sec:spc-cheeger kısmının tarama kümesi ise yalnızca üye 9'da yanılır; bu iki üyenin de iki grupla birçok bağı vardır.

## İkiden çok grup

Bir $A_1, \dots, A_k$ bölüntüsü için $H$, $i \in A_j$ için $h_{ij} = 1 / \sqrt{\lvert A_j \rvert}$, diğer durumlarda $h_{ij} = 0$ olan $n \times k$ boyutlu matris olsun. Sütunları ortonormaldir ve @thm:spc-ratio-cut-relaxation teoreminin akıl yürütmesi $\operatorname{RatioCut}(A_1, \dots, A_k) = \operatorname{tr}(H^{\mathsf T} L H)$ verir. $H$, $H^{\mathsf T} H = I_k$ olan herhangi bir matris olsun. O zaman izin en küçük değeri, $L$'nin $\lambda_1 + \dots + \lambda_k$ toplamıdır ve ona, $H$'nin sütunları bu özdeğerlerin özvektörleri olduğunda ulaşılır ($-L$ için @eq:eym-trace-max ve @exr:spc-kway-ratio).

Bunun yerine $h_{ij} = 1 / \sqrt{\operatorname{vol} A_j}$ alınırsa $H^{\mathsf T} D H = I_k$ ve $\operatorname{Ncut}(A_1, \dots, A_k) = \operatorname{tr}(H^{\mathsf T} L H)$ olur. $T = D^{1/2} H$ koyun. O zaman $T^{\mathsf T} T = I_k$'dir ve iz $\operatorname{tr}(T^{\mathsf T} L_{\mathrm{sym}} T)$'dir. Gevşetilmiş problem, $L_{\mathrm{sym}}$'nin en küçük $k$ özdeğeri için $k$ özvektörünü ister (@exr:spc-kway-ncut). Gevşetilmiş $H$ ya da $T$, gösterge vektörlerinin bir matrisi değildir ve @sec:spc-algorithm kısmı onu satırları üzerinde k-ortalamalarla yuvarlar.

::: check chk:spc-cuts
1. Dört köşeli bir yolun iki yarıya ayrımının oran kesimini ve normalleştirilmiş kesimini hesaplayın.
2. Cezasız en küçük kesim neden bu kadar sık tek bir köşeyi ayırır?
3. İki grup için gevşetilmiş normalleştirilmiş kesim problemini hangi özvektör çözer ve bu özvektör hangi denklemi sağlar?
:::
