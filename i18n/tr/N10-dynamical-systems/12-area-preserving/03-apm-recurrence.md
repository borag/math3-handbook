---
title: Tekrarlama
source: content/N10-dynamical-systems/12-area-preserving/03-apm-recurrence.md
source_hash: "ef72a944"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

@fig:apm-area içindeki (a) panelinde daire $(\pi, 0)$ noktası etrafında döner ve başladığı yere yakın bir yere geri gelir; (b) panelindeki daire ise $(0, 0)$ noktasından geçen bir eğri boyunca uzar. Simit üzerinde (b) panelindeki iğne de geri döner, çünkü alanını korur ve simidin alanı sonludur. Poincaré bunu bir teoreme dönüştürdü.

::: theorem thm:apm-recurrence (Poincaré tekrarlama teoremi)
$f \colon W \to \mathbb{R}^2$ alanı korusun, $D \subseteq W$ kompakt ve Jordan ölçülebilir olsun ve $f(D) \subseteq D$ sağlansın; $U \subseteq D$ de kompakt ve Jordan ölçülebilir olsun ve $v(U) > 0$ olsun.

1. $1 \le n \le v(D)/v(U)$ koşulunu sağlayan bir $n$ ve $f^n(\mathbf{x}) \in U$ olacak biçimde bir $\mathbf{x} \in U$ vardır.
2. $U$'nun iç noktaları varsa, sonsuz sayıda $n$ için $f^n(\mathbf{y}) \in U$ olan bir $\mathbf{y} \in U$ vardır.
:::

::: proof
1. $N$, $v(D)/v(U)$ sayısının tam kısmı olsun. @thm:change-of-variables gereğince $U, f(U), \dots, f^N(U)$ kümeleri kompakt ve Jordan ölçülebilirdir ve her birinin alanı $v(U)$'dur. Bu kümeler $D$ içinde yer alır. İkişer ikişer ayrık olsalardı @prop:volume-additive gereğince $v(D) \ge (N + 1) v(U) > v(D)$ olurdu. Demek ki bazı $0 \le i < j \le N$ için $f^i(U) \cap f^j(U)$ boş değildir. $f^i$ bire bir olduğundan $U \cap f^{j - i}(U)$ boş değildir ve $n = j - i$ işe yarar.
2. $B_0 \subseteq U$, yarıçapı pozitif olan kapalı bir daire olsun. Bir $k \ge 0$ için yarıçapı pozitif olan kapalı bir $B_k$ dairesinin bulunduğunu varsayalım. $B'_k$, aynı merkezli ve yarıçapı bunun yarısı olan kapalı daire olsun. $g = f^{k+1}$ dönüşümü alanı korur ve $D$'yi $D$'nin içine götürür. Bu yüzden 1. madde, $g$ ve $B'_k$ için, bir $\mathbf{x} \in B'_k$ ve $j \ge 1$ olmak üzere bir $n_k = (k + 1) j$ verir; öyle ki $f^{n_k}(\mathbf{x}) \in B'_k$ olur. İki nokta da $B_k$'nin içindedir. Bu yüzden süreklilik gereğince $\mathbf{x}$ merkezli, yarıçapı pozitif olan bir $B_{k+1}$ kapalı dairesi için $B_{k+1} \subseteq B_k$ ve $f^{n_k}(B_{k+1}) \subseteq B_k$ olur. İç içe geçmiş kompakt $B_k$ dairelerinin ortak bir $\mathbf{y}$ noktası vardır. Her $k$ için $f^{n_k}(\mathbf{y}) \in B_k \subseteq U$ ve $n_k \ge k + 1$ olur; bu yüzden $n_k$ zamanları sınırsızdır.
:::

Aynı ispat, $D$ alanı $4\pi^2$ olan simidin tamamı olmak üzere $\mathbb{S} \times \mathbb{S}$ simidi üzerinde de işler. Böylece $K$ ne olursa olsun, $T_K$ altında simidin her dairesi görüntülerinden biriyle kesişir ve noktalarının bir kısmı ona tekrar tekrar geri döner. Teorem, tek bir nokta için bunun ne kadar sürdüğü hakkında hiçbir şey söylemez; öbür noktalar hakkında da hiçbir şey söylemez.

::: proposition prop:apm-no-attractor (Çekici yoktur)
Alan koruyan bir $f \colon W \to \mathbb{R}^2$ dönüşümünün çeken sabit noktası yoktur (@def:orb-attracting-point).
:::

::: proof
$\mathbf{p}$ çeken bir nokta olsun; $f(U) \subseteq U$ olan ve her $\mathbf{x} \in U$ için $f^n(\mathbf{x}) \to \mathbf{p}$ olan bir $U$ komşuluğu bulunsun. $B \subseteq U$, $\mathbf{p}$ merkezli ve yarıçapı $\rho > 0$ olan kapalı daire olsun. Her $\mathbf{x} \in B$ için, $f^{n_{\mathbf{x}}}(\mathbf{x})$ noktasının $\mathbf{p}$ merkezli ve yarıçapı $\rho/2$ olan açık dairenin içinde olduğu bir $n_{\mathbf{x}} \ge 1$ vardır ve süreklilik gereğince $\mathbf{x}$'e yakın her nokta için de aynısı geçerlidir. Bu komşulukların sonlu tanesi $B$'yi örter. Dolayısıyla $B$'den başlayan her yörüngenin en çok $N$ adımda $B$'ye geri geldiği bir $N$ vardır.

$D = B \cup f(B) \cup \dots \cup f^N(B)$ olsun; bu, $U$'nun kompakt ve Jordan ölçülebilir bir alt kümesidir. $B$'den başlayan bir yörünge, aralarındaki farklar en çok $N$ olan $0 = t_0 < t_1 < \cdots$ zamanlarında $B$'ye uğrar. Bu yüzden bütün noktaları $D$ içindedir ve $f(D) \subseteq D$ olur. $E \subseteq B$, $\mathbf{p}$'ye uzaklığı $3\rho/4$ olan bir nokta merkezli, yarıçapı $\rho/4$ olan kapalı daire olsun. @thm:apm-recurrence teoreminin 2. maddesi gereğince bir $\mathbf{y} \in E$ için sonsuz sayıda $n$ ile $f^n(\mathbf{y}) \in E$ olur. Ama $E$ kapalıdır ve $\mathbf{p}$'yi içermez, bu yüzden $f^n(\mathbf{y}) \not\to \mathbf{p}$.
:::

Aynı argüman, $f^n$ dönüşümüne uygulanarak çeken periyodik yörüngeleri de dışlar. Yani alan koruyan bir dönüşümün faz portresinde çukur yoktur. Yörüngeleri ya @fig:apm-opening içindeki halkalarda olduğu gibi değişmez eğriler üzerinde kalır ya da denizdeki gibi dolaşıp geri döner.

::: remark rem:apm-elliptic-stability (Eliptik noktaların kararlılığı)
$\mathbf{p}$ sabit noktasının her komşuluğu, noktaları sonsuza kadar ilk komşulukta kalan daha küçük bir komşuluk içeriyorsa $\mathbf{p}$ kararlıdır. Eliptik bir noktanın yakınında türev, noktaları @prop:apm-trace önermesindeki $\beta$ açısı kadar döndürür ve doğrusal terimler bundan fazlasını söylemez. $\mathbf{p}$'yi keyfî küçüklükte değişmez kapalı eğriler çevreliyorsa kararlılık geçerlidir. Böyle her eğri, $f$'nin kendi üzerine götürdüğü bir daireyi sınırlar; bu yüzden içeriden başlayan yörüngeler içeride kalır. Moser, $f$ yeterince pürüzsüzse ve $e^{i\beta}$ mertebesi $3$ ya da $4$ olan bir birim kök değilse böyle eğrilerin var olduğunu ispatladı [@moser1973]. Bunun için $f$'nin Taylor serisinin bir katsayısının, yani burulmasının, sıfırdan farklı olması da gerekir. İspatı @thm:apm-kam teoreminin ispatı gibidir. @fig:apm-opening içindeki $(\pi, 0)$ etrafındaki halkalar böyle eğrilerdir.
:::

::: check chk:apm-recurrence
1. Kapalı birim dairenin $(x, y) \mapsto (x/2, y/2)$ dönüşümünü ve $U$ olarak $\frac34 \le |\mathbf{x}| \le 1$ halkasını alın. @thm:apm-recurrence teoreminin sonucunun geçersiz olduğunu gösterin. Hangi varsayım bozuluyor?
2. Düzlemin $(x, y) \mapsto (x + 1, y)$ ötelemesi için hangi varsayım bozuluyor?
3. Determinantı $1$ olan, düzlemin doğrusal bir dönüşümünün çeken sabit noktası olmadığını doğrudan gösterin.
:::
