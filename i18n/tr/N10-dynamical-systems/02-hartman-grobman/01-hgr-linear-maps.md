---
title: Doğrusal dönüşümler
source: content/N10-dynamical-systems/02-hartman-grobman/01-hgr-linear-maps.md
source_hash: "83d244c0"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$\mathbb{R}^n$'nin bir $x \mapsto Ax$ doğrusal dönüşümü, sabit noktası olan en basit dönüşümdür ve $A^k x$ yörüngeleri hesaplanabilir. Bu kısım doğrusal dönüşümleri, N4'ün doğrusal akışları gerçek kısımlarına göre ayırdığı gibi, özdeğerlerinin modüllerine göre ayırır. Bir $e^{tA}$ akışının yörüngeleri $e^{t \operatorname{Re} \lambda}$ gibi büyür ya da küçülür. Bir dönüşümün yörüngeleri ise $|\lambda|^k$ gibi büyür ya da küçülür, bu yüzden sanal eksenin yerini birim çember alır.

## Büzen, genişleten ve hiperbolik dönüşümler

::: definition def:hgr-hyperbolic-linear (Hiperbolik doğrusal dönüşüm)
$A$, tersinir bir gerçek $n \times n$ matris olsun. $A$'nın her özdeğerinin modülü $1$'den küçükse $x \mapsto Ax$ doğrusal dönüşümü *büzendir*, her özdeğerinin modülü $1$'den büyükse *genişletendir*. $A$'nın hiçbir özdeğerinin modülü $1$ değilse bu dönüşüme **hiperbolik doğrusal dönüşüm** (hyperbolic linear map) denir.
:::

Buradaki özdeğerler karmaşık özdeğerlerdir. Bu yüzden özdeğerleri $e^{\pm i\theta}$ olan, düzlemin $\theta$ açısı kadar dönmesi, gerçek özdeğeri olmasa da hiperbolik değildir. Büzen ya da genişleten bir dönüşüm hiperbolik olur.

$A$ hiperbolik olsun. Modülü $1$'den küçük özdeğerlerin genelleştirilmiş özuzaylarının (@def:jor-generalized-eigenspace) toplamına $A$'nın **kararlı alt uzay**ı (stable subspace) denir ve bu alt uzay $E^s$ ile gösterilir. Modülü $1$'den büyük özdeğerlerinkinin toplamına ise **kararsız alt uzay** (unstable subspace) denir ve $E^u$ ile gösterilir. Karmaşık bir özdeğer çifti için, N4'te olduğu gibi, genelleştirilmiş özvektörlerin gerçek ve sanal kısımlarını alırız. Böylece ikisi de gerçek alt uzaylar olur.

::: proposition prop:hgr-splitting (Ayrışım)
$A$ hiperbolik olsun. O zaman $\mathbb{R}^n = E^s \oplus E^u$ olur, iki alt uzay da $A$ altında değişmezdir ve

1. ancak ve ancak $x \in E^s$ ise $k \to \infty$ iken $A^k x \to 0$ olur;
2. ancak ve ancak $x \in E^u$ ise $k \to \infty$ iken $A^{-k} x \to 0$ olur;
3. $x \notin E^s \cup E^u$ ise hem $k \to \infty$ hem de $k \to -\infty$ iken $|A^k x| \to \infty$ olur.
:::

::: proof
Toplam ve değişmezlik @thm:jor-decomposition teoreminden gelir, çünkü her özdeğer iki gruptan birindedir. $E^s$ üzerinde $A$'nın kısıtlaması $A_s$'nin spektral yarıçapı $\rho_s < 1$'dir. Gelfand formülü (@thm:man-gelfand) gereğince $\lVert A_s^k \rVert^{1/k} \to \rho_s$ olur. Bu yüzden bir $c < 1$ ve yeterince büyük her $k$ için $\lVert A_s^k \rVert \le c^k$ olur ve $x \in E^s$ için $A^k x \to 0$ olur. Aynı biçimde, $E^u$ üzerinde $A^{-1}$'in spektral yarıçapı $1$'den küçüktür ve $x \in E^u$ için $A^{-k} x \to 0$ olur. $x = x_s + x_u$ yazalım. $x_u \ne 0$ ise $x_u = A^{-k}(A^k x_u)$ olur ve büyük $k$ ile bir $c < 1$ için $|A^{-k}(A^k x_u)| \le c^k |A^k x_u|$ olur. Bu yüzden $|A^k x_u| \to \infty$ olurken $A^k x_s \to 0$ olur. Dolayısıyla $A^k x \to 0$ ise $x_u = 0$ olmalıdır; bu madde 1'i ispatlar, madde 2 ise aynı önermenin $A^{-1}$ için söylenmesidir. $x$ iki alt uzayın hiçbirinde değilse $x_s$ ve $x_u$ ikisi de sıfırdan farklıdır ve aynı akıl yürütme madde 3'ü verir.
:::

## Uyarlanmış bir norm

Öklid normu bir büzülmeyi gizleyebilir. Satırları $(0.5, 1)$ ve $(0, 0.5)$ olan matris büzendir, ama $(0, 1)$ vektörünü daha uzun olan $(1, 0.5)$ vektörüne gönderir. Kuvvetleri her vektörü ancak birkaç adım sonra küçültür. Başka bir norm, büzülmeyi ilk adımda görünür kılar.

::: theorem thm:hgr-adapted-norm (Uyarlanmış norm)
$A$ hiperbolik olsun. $\rho_s < 1$, $A$'nın $E^s$ üzerindeki spektral yarıçapı, $\rho_u < 1$ ise $A^{-1}$'in $E^u$ üzerindeki spektral yarıçapı olsun. $\max(\rho_s, \rho_u) < \lambda < 1$ koşulunu sağlayan her $\lambda$ için $E^s$ ve $E^u$ üzerinde şu koşulu sağlayan normlar vardır:
$$ \lVert A x \rVert \le \lambda \lVert x \rVert \ (x \in E^s), \qquad \lVert A^{-1} x \rVert \le \lambda \lVert x \rVert \ (x \in E^u) . $$ {#eq:hgr-adapted}
$x = x_s + x_u$ için $\lVert x \rVert = \max(\lVert x_s \rVert, \lVert x_u \rVert)$ olarak tanımlanırsa bu, $\mathbb{R}^n$ üzerinde bir normdur.
:::

::: proof
$E^s$ için bir taban seçin ve $A_s$'yi gerçek bir $k \times k$ matris olarak düşünün. @lem:man-norm-near-rho lemması $\varepsilon = \lambda - \rho_s$ ile uygulanırsa, $\mathbb{C}^k$ üzerinde operatör normu $\lVert A_s \rVert \le \lambda$ veren bir norm bulunur. Bu normun $\mathbb{R}^k$ üzerindeki kısıtlaması bir normdur ve gerçek $x$ için de $\lVert A_s x \rVert \le \lambda \lVert x \rVert$ olur. $E^u$ üzerinde $A^{-1}$ ile aynı argüman ikinci eşitsizliği verir. Bir direkt toplamın iki parçası üzerindeki iki normun maksimumu bir normdur.
:::

@eq:hgr-adapted koşulunu sağlayan bir norma $A$ için bir *uyarlanmış norm* denir. Bu normda $x \mapsto x_s$ ve $x \mapsto x_u$ izdüşümlerinin normu en çok $1$'dir. $\mathbb{R}^n$ üzerindeki bütün normlar denktir. Bu yüzden yakınsaklık ya da sınırlılık hakkındaki bir önerme normdan bağımsızdır, tek bir adım hakkındaki bir önerme ise bağımsız değildir. @fig:hgr-adapted-norm içindeki resim, bir Jordan bloğu olan bir matris için iki normun birim yuvarlarını gösterir. N4, @lem:lzn-adapted ile akışlar için uyarlanmış bir iç çarpım kurmuştu. Burada bir norm yeterlidir ve iki parçanın maksimumuyla çalışmak bir iç çarpımla çalışmaktan daha kolaydır.

::: figure fig:hgr-adapted-norm {fig=n10-hgr-adapted-norm panels=2 width=1.0}
Satırları $(0.5, 1)$ ve $(0, 0.5)$ olan büzen matris. (a) Öklid birim diski ve görüntüsü olan, diskten dışarı taşan bir elips. (b) $\max(|x|/4, |y|)$ normunun birim yuvarı olan $|x| \le 4$, $|y| \le 1$ dikdörtgeni ve görüntüsü olan, $\lambda = 0.75$ çarpanıyla küçültülmüş dikdörtgenin (kesik çizgi) içinde kalan bir paralelkenar.
:::

## Düzlemsel doğrusal dönüşümler

Düzlemde özdeğerler resmi belirler. $A$'nın gerçek özdeğerleri $\lambda_1$ ve $\lambda_2$, özvektörleri $v_1$ ve $v_2$ olsun. $x = a v_1 + b v_2$ koordinatlarında dönüşüm $(a, b) \mapsto (\lambda_1 a, \lambda_2 b)$ olur. Yörüngeleri şu eğriler üzerinde yer alır:
$$ |b| = C \, |a|^{\gamma}, \qquad \gamma = \frac{\log |\lambda_2|}{\log |\lambda_1|} , $$ {#eq:hgr-invariant-curves}
çünkü $|\lambda_2 b| = |\lambda_1|^{\gamma} |b|$ olur. İki modül de $1$'den küçükse orijin bir *çukur*dur ve eğriler orijinden geçen parabollerdir. İkisi de $1$'den büyükse orijin bir *kaynak*tır. Biri $1$'den küçük, öbürü büyükse orijin bir *eyer*dir, $\gamma < 0$ olur ve eğriler hiperbollerdir. Negatif bir özdeğer bir yansıma ekler: yörünge her adımda eksenin bir yanından öbür yanına sıçrar ve noktaları sırayla eğrinin iki kolu üzerinde yer alır. $r e^{\pm i\theta}$ biçiminde karmaşık bir özdeğer çifti, uygun koordinatlarda $\theta$ kadar bir dönmeyi $r$ ile bir ölçeklemeyle birleştirir ve yörüngeler sarmallar üzerinde yer alır. @fig:hgr-linear-types içindeki resim altı durumu gösterir.

::: figure fig:hgr-linear-types {fig=n10-hgr-linear-types panels=6 width=1.0}
Altı düzlemsel doğrusal dönüşümün yörüngeleri. Her noktadan görüntüsüne bir ok çizilmiştir ve @eq:hgr-invariant-curves eğrileri ((f) için bir sarmal) kesik çizgiyle çizilmiştir. (a) Bir çukur, $\operatorname{diag}(0.8, 0.5)$. (b) Bir kaynak, $\operatorname{diag}(1.25, 2)$. (c) Yörüngeleri hiperboller üzerinde olan bir eyer, $\operatorname{diag}(0.6, 1.5)$. (d) Yansımalı bir çukur, $\operatorname{diag}(-0.8, 0.5)$, yörüngeler bir yandan öbür yana sıçrar. (e) Yansımalı bir eyer, $\operatorname{diag}(0.6, -1.5)$. (f) Sarmal bir çukur, $\pi/6$ dönmesinin $0.9$ katı.
:::

Bir dönüşümün resmi eğrilerden değil, noktalardan oluşur. @eq:hgr-invariant-curves eğrileri yalnızca gözü yönlendirir. $A = e^{B}$ bir doğrusal akışın birim zaman dönüşümü ise dönüşümün yörüngesi, $x' = Bx$ çözümünün tam sayı zamanlarda geçtiği noktaların kümesidir. Negatif özdeğerli bir dönüşüm genel olarak böyle bir birim zaman dönüşümü değildir, çünkü $e^{B}$'nin katlılığı tek sayı olan negatif bir gerçek özdeğeri yoktur. Bu, @sec:orb-systems kısmındaki akıl yürütmenin doğrusal biçimidir.

::: check chk:hgr-linear-maps
1. $\operatorname{diag}(2, 1)$, $\operatorname{diag}(3, \frac13)$ ve satırları $(1, 1)$ ile $(1, 0)$ olan matristen hangileri hiperboliktir? Hiperbolik olanlar için $E^s$ ve $E^u$'yu bulun.
2. $A = \operatorname{diag}(\frac12, 4)$ için @eq:hgr-invariant-curves içindeki $\gamma$ üssünü ve $(1, 1)$ noktasından geçen eğriyi bulun.
3. $(x, y) \mapsto (y, -x/4)$ dönüşümü neden bir çukurdur? Yörüngelerini betimleyin.
:::
