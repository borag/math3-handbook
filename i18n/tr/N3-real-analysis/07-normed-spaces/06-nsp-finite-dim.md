---
title: Sonlu boyutlu normlu uzaylar
source: content/N3-real-analysis/07-normed-spaces/06-nsp-finite-dim.md
source_hash: "349ee304"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Fonksiyon uzaylarında iki norm farklı yakınsak diziler verebilir ve bir doğrusal dönüşüm sürekli olmayabilir. $\mathbb{R}^n$ üzerinde bunların hiçbiri olamaz. Bu kısım bunun nedenini, yani kürenin kompaktlığını ispatlar ve birim yuvarın ancak ve ancak boyut sonlu ise kompakt olduğunu gösterir.

$V$ içindeki $e_1, \dots, e_n$ vektör listesi, her $x \in V$ için $x = c_1 e_1 + \dots + c_n e_n$ olacak biçimde tek bir $c_1, \dots, c_n$ gerçek sayı listesi varsa, $V$ için bir [taban]{.idx} olur. Bu sayılar $x$'in koordinatlarıdır. Sonlu tabanı olan bir vektör uzayı sonlu boyutlu bir uzaydır ve bütün tabanlarında aynı sayıda, yani $n$ vektör bulunur. Bu sayı uzayın [boyut]{.idx}udur. Koordinatlar $V$'yi $\mathbb{R}^n$'ye çevirir: $c \mapsto \sum c_k e_k$ dönüşümü, $\mathbb{R}^n$'den $V$ üzerine bir doğrusal birebir örten dönüşümdür. $\ell^1$ ve $C[0, 1]$ uzayları sonlu boyutlu değildir. Örneğin $C[0, 1]$ içindeki $1, x, x^2, \dots$ fonksiyonları doğrusal bağımsızdır: $\sum_{k \le n} c_k x^k$ toplamı yalnızca bütün $c_k$ sayıları $0$ olduğunda sıfır fonksiyonudur.

::: proposition prop:nsp-norms-equivalent (Sonlu boyutta normlar)
Sonlu boyutlu bir vektör uzayında herhangi iki norm denktir.
:::

::: proof
$V$ için bir $e_1, \dots, e_n$ tabanı seçin ve $x = \sum_k c_k e_k$ için $\lVert x \rVert_1 = \sum_k |c_k|$ olsun. Bu, $V$ üzerinde bir normdur. Normların denkliği bir denklik bağıntısıdır, bu yüzden $V$ üzerindeki her $\lVert \cdot \rVert$ normunun $\lVert \cdot \rVert_1$ ile denk olduğunu göstermek yeterlidir. $B = \max_k \lVert e_k \rVert$ olsun. Üçgen eşitsizliği şunu verir:
$$ \lVert x \rVert \le \sum_k |c_k| \, \lVert e_k \rVert \le B \lVert x \rVert_1 . $$
Öbür sınır için $c \in \mathbb{R}^n$ olmak üzere $\varphi(c) = \lVert \sum_k c_k e_k \rVert$ olsun. Aynı eşitsizlik ve @prop:nsp-norm-metric gereğince $|\varphi(c) - \varphi(c')| \le B \sum_k |c_k - c_k'|$ olur. Yani $\varphi$, $\lVert \cdot \rVert_1$ normuyla $\mathbb{R}^n$ üzerinde süreklidir. $S = \{ c \in \mathbb{R}^n : \sum_k |c_k| = 1 \}$ küresi kapalı ve sınırlıdır; $\mathbb{R}^n$ üzerindeki $\lVert \cdot \rVert_1$ ve $\lVert \cdot \rVert_2$ normları da denktir. Bu yüzden $S$, @thm:cpt-heine-borel gereğince kompakttır. @thm:mcont-extreme-value gereğince $\varphi$, $S$ üzerinde bir $c$ noktasında bir $a$ minimumuna sahiptir. O zaman $a > 0$ olur, çünkü $c \ne 0$ için $\sum_k c_k e_k \ne 0$ olur. $x \ne 0$ için $x/\lVert x \rVert_1$ vektörünün koordinatları $S$ içindedir, dolayısıyla $\lVert x \rVert \ge a \lVert x \rVert_1$ olur.
:::

::: corollary cor:nsp-finite-dim (Sonuçlar)
$V$ sonlu boyutlu bir normlu uzay olsun.

1. $V$ uzayı tamdır.
2. Bir $W$ normlu uzayının her sonlu boyutlu alt uzayı, $W$ içinde kapalı bir kümedir.
3. $V$'den bir normlu uzaya giden her doğrusal dönüşüm sınırlıdır.
4. $V$'nin bir alt kümesi ancak ve ancak kapalı ve sınırlı ise kompakttır.
:::

::: proof
$V$'nin bir tabanı için $\Phi(c) = \sum_k c_k e_k$ olsun. @prop:nsp-norms-equivalent gereğince $a \lVert c \rVert_1 \le \lVert \Phi(c) \rVert \le b \lVert c \rVert_1$ olacak biçimde $a, b > 0$ vardır. Dolayısıyla $\Phi$ ve tersi Lipschitz dönüşümleridir. Cauchy dizilerini Cauchy dizilerine, yakınsak dizileri yakınsak dizilere ve sınırlı kümeleri sınırlı kümelere gönderirler. Madde 1, $\mathbb{R}^n$'nin tamlığından (@prop:cmpl-rm-complete) çıkar. Madde 2, madde 1'den ve @thm:cmpl-closed-subspace sonucundan çıkar. Madde 3 için $T$ doğrusal olsun. O zaman şu geçerlidir:
$$ \lVert Tx \rVert \le \sum_k |c_k| \, \lVert Te_k \rVert \le \Big( \max_k \lVert Te_k \rVert \Big) \lVert x \rVert_1 \le \frac{\max_k \lVert Te_k \rVert}{a} \lVert x \rVert . $$
Madde 4 için $A \subseteq V$ kapalı ve sınırlı olsun. $\Phi$ altındaki ters görüntüsü $\mathbb{R}^n$ içinde kapalı ve sınırlıdır, dolayısıyla @thm:cpt-heine-borel gereğince kompakttır. $\Phi$ altındaki görüntüsü olan $A$, @thm:mcont-compact-image gereğince kompakttır. Kompakt kümeler her metrik uzayda kapalı ve sınırlıdır; bu @prop:cpt-closed-bounded sonucudur.
:::

::: lean cor:nsp-finite-dim
:::

## Riesz lemması

Sonsuz boyutta madde 4 bozulur. $\ell^2$ içinde $e_k$ birim vektörleri için $j \ne k$ olduğunda $d_2(e_j, e_k) = \sqrt 2$ olur ve bu yüzden kapalı birim yuvar kompakt değildir (@prop:cpt-l2-ball). Bu ispat, $e_k$ vektörleri arasındaki dik açıları kullanır. Genel bir normlu uzayda açı yoktur ve bir sonraki lemma onların yerini alır.

::: theorem thm:nsp-riesz-lemma (Riesz lemması)
$V$ bir normlu uzay, $Y$ de $Y \ne V$ olan kapalı bir alt uzay olsun ve $0 < \theta < 1$ olsun. O zaman $\lVert x \rVert = 1$ olan ve bütün $y \in Y$ için $\lVert x - y \rVert \ge \theta$ olan bir $x \in V$ vardır.
:::

::: proof
$Y$ dışında bir $v \in V$ alın ve $d = \inf_{y \in Y} \lVert v - y \rVert$ sayısı $v$'nin $Y$'ye uzaklığı olsun. O zaman $d > 0$ olur: aksi hâlde $Y$'nin noktaları $v$'ye istenildiği kadar yaklaşır ve $v$, $Y$'nin kapanışında, yani $Y$ içinde bulunur. $d/\theta > d$ olduğundan $\lVert v - y_0 \rVert \le d/\theta$ olan bir $y_0 \in Y$ vardır. $x = (v - y_0)/\lVert v - y_0 \rVert$ olsun; böylece $\lVert x \rVert = 1$ olur. $y \in Y$ için $y' = y_0 + \lVert v - y_0 \rVert \, y$ vektörü $Y$ içindedir ve
$$ \lVert x - y \rVert = \frac{\lVert v - y' \rVert}{\lVert v - y_0 \rVert} \ge \frac{d}{d/\theta} = \theta . $$
:::

::: lean thm:nsp-riesz-lemma
:::

@fig:nsp-riesz-lemma, ispatı birim kürenin bir kare olduğu $\lVert \cdot \rVert_\infty$ normlu düzlemde gösteriyor.

::: figure fig:nsp-riesz-lemma {fig=n3-nsp-riesz-lemma width=0.55}
Riesz lemmasının ispatı, maksimum normlu $\mathbb{R}^2$ içinde, bir $Y$ doğrusu ve $\theta = 0.6$ için. Gölgeli bant, $Y$'ye uzaklığı $\theta$'dan küçük olan noktaları içerir. $y_0 \in Y$ noktası $\lVert v - y_0 \rVert \le d/\theta$ koşulunu sağlar ve $v - y_0$ yönündeki $x$ birim vektörü karenin üzerinde, bandın dışında yer alır.
:::

::: corollary cor:nsp-compact-ball (Kompakt birim yuvar)
Bir $V$ normlu uzayının $\{ x \in V : \lVert x \rVert \le 1 \}$ kapalı birim yuvarı ancak ve ancak $V$ sonlu boyutlu ise kompakttır.
:::

::: proof
$V$ sonlu boyutluysa yuvar kapalı ve sınırlıdır ve @cor:nsp-finite-dim gereğince kompakttır. $V$ sonsuz boyutlu olsun. $\lVert x_1 \rVert = 1$ olan herhangi bir $x_1$ alın. $x_1, \dots, x_n$ seçilmiş olsun. Bunların gerçek katsayılı toplamları sonlu boyutlu bir $Y_n$ alt uzayı oluşturur; bu alt uzay @cor:nsp-finite-dim gereğince kapalıdır ve $Y_n \ne V$ olur. $\theta = \tfrac12$ ile Riesz lemması, $\lVert x_{n+1} \rVert = 1$ olan ve bütün $y \in Y_n$ için, özellikle $y = x_1, \dots, x_n$ için $\lVert x_{n+1} - y \rVert \ge \tfrac12$ olan bir $x_{n+1}$ verir. Birim yuvardaki $(x_n)$ dizisi için $m \ne n$ olduğunda $\lVert x_n - x_m \rVert \ge \tfrac12$ olur; bu yüzden hiçbir alt dizi Cauchy dizisi değildir ve hiçbiri yakınsamaz. @thm:cpt-sequential-equivalence gereğince yuvar kompakt değildir.
:::

::: lean cor:nsp-compact-ball
:::

Demek ki $C[0, 1]$, $\ell^1$ ve $c_0$ uzaylarının kapalı sınırlı kümeleri kompakt olmak zorunda değildir ve böyle bir küme üzerindeki sürekli bir fonksiyonun maksimumu olmayabilir. Bölüm 10, $C(K)$ uzayının kompakt kümelerini betimler: Arzelà-Ascoli teoremine göre bunlar kapalı, sınırlı ve eş sürekli kümelerdir.

::: check chk:nsp-finite-dim
1. $\mathbb{R}^3$ üzerinde $a \lVert x \rVert_1 \le \lVert x \rVert_\infty \le b \lVert x \rVert_1$ koşulunu sağlayan en iyi $a$ ve $b$ sabitlerini bulun.
2. $V$, $[0, 1]$ üzerinde derecesi en çok $2$ olan polinomlar olsun. $p \mapsto p'$ dönüşümü, sup normuyla $V$ üzerinde sınırlı mıdır?
3. $\ell^\infty$ içinde $Y$, $x_1 = 0$ olan dizilerin alt uzayı olsun. $\lVert x - y \rVert_\infty \ge 1$ eşitsizliğini bütün $y \in Y$ için sağlayan bir $x$ birim vektörü bulun.
:::

## R^n üzerindeki normlar ve matrisler {#sec:nsp-link-n2 link=N2,A1}

Bu bölüm, N2'deki Bölüm 1'i genel uzaylar için yineler. N2, $\mathbb{R}^n$ üzerinde bir [[norm]] (@def:rn-norm) ve denk normlar (@def:equivalent-norms) tanımlar. $\mathbb{R}^n$ üzerindeki bütün normların denk olduğunu (@thm:norms-equivalent) Bolzano-Weierstrass teoremiyle, koordinat koordinat ispatlar. @prop:nsp-norms-equivalent bunu, dizilerin yerine bir kürenin kompaktlığını kullanarak her sonlu boyutlu uzaya taşır. Bir matrisin [[operator-norm]] değeri (@def:operator-norm), $\lVert Ax \rVert \le \lVert A \rVert \, \lVert x \rVert$ sınırı (@prop:operator-norm-bound) ve $\mathbb{R}^n$ üzerindeki doğrusal dönüşümlerin sürekliliği (@prop:linear-maps-continuous), @def:nsp-operator-norm ve @cor:nsp-finite-dim sonuçlarının $V = \mathbb{R}^n$ durumudur. N2 bunları $\mathbb{R}^n$ içindeki bir dönüşümün türevi için kullanır, bu cildin Bölüm 11'i de Banach uzayları arasındaki bir dönüşümün türevi için $L(V, W)$ uzayını kullanır.

Bu bölümün vektör uzayları, A1'in [[vector-space]] kavramıdır (@def:vector-space) ve cisim olarak $\mathbb{R}$ alınır. A1 alt uzayları (@def:subspace), tabanları (@def:basis) ve boyutu (@def:dimension) tanımlar ve sonlu boyutlu bir uzayın bütün tabanlarının aynı büyüklükte olduğunu ispatlar. A1'in [[linear-map]] kavramı (@def:linear-map), @sec:nsp-operators içindeki doğrusal dönüşümdür. A1 bütün doğrusal dönüşümlerle çalışır. Sonsuz boyutta yararlı olan sınıf sınırlı olanlardır, çünkü yalnızca onlar süreklidir.
