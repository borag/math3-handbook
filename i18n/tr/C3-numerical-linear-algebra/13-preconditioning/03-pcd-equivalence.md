---
title: Spektral denklik ve köşegen ölçekleme
source: content/C3-numerical-linear-algebra/13-preconditioning/03-pcd-equivalence.md
source_hash: "bb3e6237"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$\kappa(M^{-1} A)$ değerini sınırlamak için özdeğerleri nadiren hesaplarız. Bunun yerine kuadratik formları karşılaştırırız, çünkü bunlar bir ağın ayrıtları ya da elemanları üzerindeki toplamlardır ve terim terim sınırlanabilir.

## Spektral denklik

::: definition def:pcd-spectral-equivalence (Spektral denklik)
$A$ ve $M$, $n$ mertebeli simetrik pozitif tanımlı matrisler olsun. $0 < c_1 \le c_2$ sabitleri için şu eşitsizlikler sağlanıyorsa $A$ ile $M$'ye bu sabitlerle **spektral denk** (spectrally equivalent) denir:
$$ c_1 \, x^{\mathsf T} M x \le x^{\mathsf T} A x \le c_2 \, x^{\mathsf T} M x \quad \text{şu değerlerin her biri için: } x \in \mathbb{R}^{n} . $$ {#eq:pcd-equivalence}
:::

::: lean def:pcd-spectral-equivalence
:::

Tek bir çift için bazı sabitler her zaman vardır. Tanım, ağ aralığıyla indekslenen bir $A_h$, $M_h$ ailesi için ve $c_1$ ile $c_2$ sabitleri $h$'ye bağlı olmadığında adını hak eder.

::: theorem thm:pcd-equivalence (Denklik koşul sayısını sınırlar)
$A$ ve $M$, @eq:pcd-equivalence koşulunu sağlıyorsa, $M^{-1} A$ matrisinin her özdeğeri $[c_1, c_2]$ aralığındadır ve $\kappa(M^{-1} A) \le c_2 / c_1$ olur. En iyi sabitler $c_1 = \lambda_{\min}(M^{-1} A)$ ve $c_2 = \lambda_{\max}(M^{-1} A)$ değerleridir.
:::

::: proof
$M = C C^{\mathsf T}$ diye çarpanlara ayırın ve $M^{-1} A$ ile benzer olan $\hat{A} = C^{-1} A C^{-\mathsf T}$ matrisini alın. $x \ne 0$ için $y = C^{\mathsf T} x$ olsun. O zaman şu eşitlik geçerlidir:
$$ \frac{x^{\mathsf T} A x}{x^{\mathsf T} M x} = \frac{y^{\mathsf T} \hat{A} y}{y^{\mathsf T} y} , $$
ve $x$ sıfırdan farklı bütün vektörleri dolaşırken $y$ de sıfırdan farklı bütün vektörleri dolaşır. Simetrik $\hat{A}$ matrisinin Rayleigh bölümü en küçük değeri $\lambda_{\min}(\hat{A})$'yı ve en büyük değeri $\lambda_{\max}(\hat{A})$'yı özvektörlerde alır. Yani @eq:pcd-equivalence ancak ve ancak $c_1 \le \lambda_{\min}(\hat{A})$ ve $\lambda_{\max}(\hat{A}) \le c_2$ ise sağlanır.
:::

::: lean thm:pcd-equivalence
:::

Örnek: $A$, $a_{\min} \le a(x, y) \le a_{\max}$ olan $-\nabla \cdot (a \nabla u)$ operatörünün 5 noktalı matrisinin $h^{2}$ katı olsun ve $a$ her ayrıtın orta noktasında alınsın. O zaman $x^{\mathsf T} A x$, $e$ ayrıtları üzerinden $a_e (x_i - x_j)^{2}$ terimlerinin toplamıdır; buna $a_e x_i^{2}$ sınır terimleri eklenir. $M$, $a = 1$ için olan matris ise her terim karşılaştırılır ve her $h$ için $\kappa(M^{-1} A) \le a_{\max} / a_{\min}$ olur. Laplace matrisi için hızlı bir çözücü, böyle her $A$ için bir ön koşullandırıcıdır.

Örnek olmayan durum: @sec:pcd-incomplete kısmındaki eksik ayrışımlar, $h$'ye göre düzgün biçimde $A$ ile spektral denk değildir. $h$ küçüldükçe $\kappa$ değerleri büyür (@fig:pcd-kappa-h). Çok ızgaralı yöntem düzgün sabitler verir ve C10 Sayısal KDD bunu kurar.

## Köşegen ölçekleme

En ucuz ön koşullandırıcı, köşegen bir $M = D$ matrisidir. PCG için $D^{-1/2} A D^{-1/2}$, $\hat{A}$ matrisinin yerini alır. $D = \operatorname{diag}(A)$ ise bu, Jacobi ölçeklemesidir ve birim köşegenli bir matris verir. Model problemde köşegen sabit olduğundan hiçbir şeyi değiştirmez (@pit:itm-jacobi-constant). Kötü ölçeklenmiş bir matriste ise her şeyi değiştirebilir. Van der Sluis, başka hiçbir köşegen matrisin çok daha iyisini yapmadığını ispatlamıştır [@vandersluis1969].

::: theorem thm:pcd-van-der-sluis (Van der Sluis) {lean="none: the proof bounds the extreme eigenvalues of the scaled matrix by the number of nonzero entries in a row, and Mathlib has no minimax characterization of the eigenvalues"}
$A$, her satırında en çok $q$ tane sıfırdan farklı eleman bulunan simetrik pozitif tanımlı bir matris olsun ve $D = \operatorname{diag}(A)$ olsun. O zaman şu eşitsizlik geçerlidir:
$$ \kappa ( D^{-1/2} A D^{-1/2} ) \le q \min_{E} \kappa ( E A E ) , $$ {#eq:pcd-van-der-sluis}
burada $E$, pozitif köşegen matrisler üzerinde dolaşır.
:::

::: proof
$\hat{A} = D^{-1/2} A D^{-1/2}$ olsun; böylece $\hat{a}_{ii} = 1$ olur. Onun $2 \times 2$ esas alt matrisleri pozitif tanımlıdır, bu yüzden $i \ne j$ için $\hat{a}_{ij}^{2} < \hat{a}_{ii} \hat{a}_{jj} = 1$ olur. Bir satırda en çok $q$ tane sıfırdan farklı eleman vardır ve her birinin büyüklüğü en çok 1'dir. Dolayısıyla $\lambda_{\max}(\hat{A}) \le \lVert \hat{A} \rVert_\infty \le q$ olur.

Pozitif bir köşegen $E$ seçin ve $B = E A E$ olsun. O zaman $F = D^{-1/2} E^{-1}$ ile $\hat{A} = F B F$ olur ve $b_{ii} = e_{ii}^{2} a_{ii}$ olduğundan $f_{ii} = b_{ii}^{-1/2}$ olur. $x \ne 0$ için şu eşitsizlik geçerlidir:
$$ \frac{x^{\mathsf T} \hat{A} x}{x^{\mathsf T} x} = \frac{(F x)^{\mathsf T} B (F x)}{(F x)^{\mathsf T} (F x)} \cdot \frac{\lVert F x \rVert^{2}}{\lVert x \rVert^{2}} \ge \lambda_{\min}(B) \min_i f_{ii}^{2} = \frac{\lambda_{\min}(B)}{\max_i b_{ii}} . $$
$b_{ii} = e_i^{\mathsf T} B e_i \le \lambda_{\max}(B)$ olduğundan bu, $\lambda_{\min}(\hat{A}) \ge 1 / \kappa(B)$ verir. İkisini birleştirince $\kappa(\hat{A}) \le q \kappa(B)$ olur ve $E$ keyfîydi.
:::

5 noktalı matris için $q = 5$ olur, yani Jacobi ölçeklemesi verdiği koşul sayısı en iyi köşegen ölçeklemeninkinin en çok 5 katıdır. Hatta Jacobi ölçeklemesi, her köşegen ölçeklemeyi kesin olarak geri alır. $A = S T S$ ise, $S$ köşegen ve pozitif olmak üzere, $D_T = \operatorname{diag}(T)$ ile $D^{-1/2} A D^{-1/2} = D_T^{-1/2} T D_T^{-1/2}$ olur. @fig:pcd-scaling bunu 50 mertebeli $T = \operatorname{tridiag}(-1, 2.5, -1)$ ve $i = 0, \dots, 49$ için $S = \operatorname{diag}(10^{s i / 49})$ matrisleriyle gösteriyor.

::: figure fig:pcd-scaling {fig=c3-pcd-scaling width=0.85}
$S T S$ matrisinin koşul sayısı, Jacobi ölçeklemesinden önce ve sonra, $s$ derecelenmesine göre. Önce, $s = 0, \dots, 4$ için 8.92, 457.0, $3.42 \times 10^{4}$, $2.81 \times 10^{6}$ ve $2.42 \times 10^{8}$ değerlerini alır. Sonra, her $s$ için 8.9247 olur.
:::

::: pitfall pit:pcd-scaling-not-enough
Ölçeklemeden sonra $\kappa$ değerinin küçük olması, problemin iyi koşullu olduğu anlamına gelmez. Kötü koşulluluk, köşegeni zaten sabit olan model problemde olduğu gibi operatörden geliyorsa, ölçeklenmiş sistem yine de zor olabilir. Köşegen ölçekleme kötü birimleri giderir, kötü geometriyi gidermez.
:::

::: check chk:pcd-equivalence
1. $0.5 \, x^{\mathsf T} M x \le x^{\mathsf T} A x \le 4 \, x^{\mathsf T} M x$ ise $\kappa(M^{-1} A)$ için hangi sınır çıkar?
2. $D^{-1/2} A D^{-1/2}$ matrisinin köşegen dışındaki her elemanının mutlak değeri neden 1'den küçüktür?
3. Jacobi ölçeklemesi neden $T$ için ve $S T S$ için aynı matrisi verir?
:::
