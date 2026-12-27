---
title: Minkowski'nin ikinci teoremi
source: content/T8-diophantine-approximation/01-dirichlet/05-dgeo-second.md
source_hash: "26f3500b"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Minkowski'nin birinci teoremi $\lambda_1^n$ sayısını sınırlar. İkinci teorem $\lambda_1 \cdots \lambda_n$ çarpımını iki taraftan sınırlar. Demek ki ilk vektör olması gerekenden çok daha kısaysa bir başkası uzundur.

::: theorem thm:dgeo-second-theorem (Minkowski'nin ikinci teoremi) {lean="none: Mathlib has Minkowski's first theorem but no successive minima"}
$K$, $\mathbb{R}^n$ içinde bir dışbükey cisim ve $\Lambda$ bir kafes olsun; minimumlar $\lambda_1, \dots, \lambda_n$ olsun.

1. $\displaystyle \frac{2^n}{n!}\operatorname{covol}(\Lambda) \leq \lambda_1 \cdots \lambda_n\operatorname{vol} K$.
2. $K$ bir elipsoit ise $\lambda_1 \cdots \lambda_n\operatorname{vol} K \leq 2^n\operatorname{covol}(\Lambda)$ olur.
:::

Bu teoreme **Minkowski'nin ikinci teoremi** (Minkowski's second theorem) denir. Elipsoit, birim yuvarın tersinir bir doğrusal dönüşüm altındaki görüntüsüdür. Madde 2'nin planı şudur: minimumlara ulaşan vektörler bir alt uzaylar zinciri verir. @fig:dgeo-flag ile gösterildiği gibi, yuvarı bu zincirin $i$'inci yönünde $\lambda_i$ katına uzatırız. Yeni elipsoidin iç noktaları arasında yine $0$ dışında hiçbir kafes noktası yoktur, bu yüzden birinci teorem uygulanır.

::: proof
$v_1, \dots, v_n$, @prop:dgeo-minima-attained içindeki vektörler olsun.

*Madde 1.* $K$ cismi $\pm v_i/\lambda_i$ noktalarını içerir, bu yüzden $\sum|t_i| \leq 1$ koşulunu sağlayan bütün $\sum_i t_iv_i/\lambda_i$ noktalarını içerir. $\sum|t_i| \leq 1$ kümesinin hacmi $\frac{2^n}{n!}$ sayısıdır (T2, @lem:geon-volume, $r_2 = 0$ ve $t = 1$ ile). Dolayısıyla $\operatorname{vol} K \geq \frac{2^n}{n!} \cdot \frac{D}{\lambda_1 \cdots \lambda_n}$ olur; burada $D = |\det(v_1, \dots, v_n)|$. $D$ sayısı $\Lambda$'nın bir alt kafesinin eş hacmidir, bu yüzden $D \geq \operatorname{covol}(\Lambda)$ olur (T2, @prop:geon-index).

*Madde 2.* Tersinir bir doğrusal dönüşüm $\operatorname{vol} K$ ile $\operatorname{covol}(\Lambda)$ sayılarını aynı çarpanla değiştirir (N2, @thm:linear-change-volume) ve minimumları korur (@prop:dgeo-minima-rules). Bu yüzden $K$'nin birim yuvar olduğunu varsayabiliriz. $U_i$, $v_1, \dots, v_i$ vektörlerinin germesi olsun ve $u_1, \dots, u_n$, Gram-Schmidt yönteminin $v_1, \dots, v_n$ vektörlerinden kurduğu ortonormal taban olsun (A1, @thm:gram-schmidt). O zaman $u_1, \dots, u_i$, $U_i$'nin bir tabanıdır. $S$, her $i$ için $Su_i = u_i/\lambda_i$ olan doğrusal dönüşüm olsun; buna göre $\det S = (\lambda_1 \cdots \lambda_n)^{-1}$ olur.

İddiamız şudur: $|Sx|_2 \geq 1$ eşitsizliği, $x \neq 0$ olan her $x \in \Lambda$ için geçerlidir. $i$, $x \in U_i$ olan en küçük indis olsun ve $x = t_1u_1 + \dots + t_iu_i$ yazalım. $x \notin U_{i-1}$ olduğundan, @prop:dgeo-minima-attained gereğince $|x|_2 \geq \lambda_i$ olur. $\lambda_j \leq \lambda_i$ eşitsizliği $j \leq i$ için geçerli olduğundan şunu buluruz:
$$ |Sx|_2^2 = \sum_{j=1}^{i} \frac{t_j^2}{\lambda_j^2} \geq \frac{1}{\lambda_i^2}\sum_{j=1}^{i} t_j^2 = \frac{|x|_2^2}{\lambda_i^2} \geq 1 . $$
Demek ki açık birim yuvar, $S\Lambda$'nın $0$ dışında hiçbir noktasını içermez. [[minkowski-convex-body-theorem]] gereğince (T2, @thm:geon-minkowski) bu yuvarın $V_n$ hacmi en çok $2^n\operatorname{covol}(S\Lambda) = 2^n\operatorname{covol}(\Lambda)/(\lambda_1 \cdots \lambda_n)$ olur. Bu, madde 2'dir.
:::

::: figure fig:dgeo-flag {fig=t8-dgeo-flag width=0.85}
Birim disk için $\lambda_1 = 1$ ve $\lambda_2 = 2.02\ldots$ olan bir düzlem kafesi. Elipsin $v_1$ boyunca yarı ekseni $\lambda_1$, buna dik açı yapan yarı ekseni $\lambda_2$'dir. Elipsin iç noktaları arasında $0$ dışında hiçbir kafes noktası yoktur.
:::

@ex:dgeo-minima-plane içindeki elips için $\lambda_1\lambda_2\operatorname{vol} K = 16.0\ldots$ olur ve iki sınır $10$ ile $20$'dir.

## Her dışbükey cisim

Genel bir cismi, yalnızca $n$'ye bağlı bir kayıpla iki elipsoidin arasına koyarız. Bu elipsoitleri $K$ içindeki en büyük hacimli sekizyüzlü verir (@fig:dgeo-octahedron).

::: lemma lem:dgeo-octahedron (İki elipsoit arasında) {lean="none: Mathlib has no such approximation of a convex body by ellipsoids"}
$\mathbb{R}^n$ içindeki her $K$ dışbükey cismi için öyle bir $E$ elipsoidi ve öyle bir $P$ paralelyüzü vardır ki $E \subseteq K \subseteq P \subseteq nE$ ve $\operatorname{vol} P = 2^nn^{n/2}\operatorname{vol} E/V_n$ olur.
:::

::: proof
$|\det(x_1, \dots, x_n)|$ fonksiyonu $K^n$ kompakt kümesi üzerinde süreklidir, bu yüzden bir $(x_1, \dots, x_n)$ noktasında maksimuma ulaşır (N2, @thm:extreme-value-rn). Maksimum pozitiftir, çünkü $K$, $0$ çevresinde bir yuvar içerir. Dolayısıyla $x_1, \dots, x_n$, $\mathbb{R}^n$'nin bir tabanıdır. Dışbükeylik ve simetri gereğince $K$, $\{\sum t_ix_i : \sum|t_i| \leq 1\}$ sekizyüzlüsünü içerir.

$x = \sum t_ix_i$, $K$'nin bir noktası olsun. $x_i$ yerine $x$ koyarsak determinant $t_i$ ile çarpılır. Determinant en büyük olduğundan $|t_i| \leq 1$ olur. Demek ki $K$, $P = \{\sum t_ix_i : |t_i| \leq 1 \text{ her indis için: } i\}$ paralelyüzünün içindedir.

$E = \{\sum t_ix_i : \sum t_i^2 \leq \frac1n\}$ olsun. Bunun noktaları için $\sum|t_i| \leq \sqrt n\,(\sum t_i^2)^{1/2} \leq 1$ olur, bu yüzden $E$ sekizyüzlünün içindedir. Bütün $|t_i| \leq 1$ ise $\sum t_i^2 \leq n = \frac{n^2}n$ olur, bu yüzden $P \subseteq nE$. $D = |\det(x_1, \dots, x_n)|$ ile $\operatorname{vol} P = 2^nD$ ve $\operatorname{vol} E = V_nn^{-n/2}D$ olur.
:::

::: figure fig:dgeo-octahedron {fig=t8-dgeo-octahedron width=0.62}
Düzlemde bir dışbükey cisim. En büyük alanlı sekizyüzlüsü, köşeleri $\pm x_1$ ve $\pm x_2$ olan paralelkenardır. Dıştaki paralelkenar $P$, kesikli çizgili elips $E$'dir.
:::

::: corollary cor:dgeo-second-general (Her cisim için ikinci teorem) {lean="none: Mathlib has no successive minima"}
$\mathbb{R}^n$ içindeki her $K$ dışbükey cismi ve her $\Lambda$ kafesi için $\lambda_1 \cdots \lambda_n\operatorname{vol} K \leq C_n\operatorname{covol}(\Lambda)$ olur; burada $C_n = 4^nn^{n/2}/V_n$.
:::

::: proof
$E$ ve $P$'yi @lem:dgeo-octahedron ile alalım. $E \subseteq K$ olduğundan $\lambda_i(K, \Lambda) \leq \lambda_i(E, \Lambda)$ olur. $\lambda_i(E, \Lambda)$ sayılarının çarpımını @thm:dgeo-second-theorem madde 2 ile sınırlayalım ve $\operatorname{vol} K \leq \operatorname{vol} P$ eşitsizliğini kullanalım.
:::

$C_1 = 2$, $C_2 = 10.1\ldots$ ve $C_3 = 79.3\ldots$ olur. Sonraki bölümler yalnızca $C_n$'nin $n$'ye bağlı olmasına ve başka hiçbir şeye bağlı olmamasına ihtiyaç duyar. Minkowski, $2^n$'nin her dışbükey cisim için doğru olduğunu ispatladı [@minkowski1896]. Bunu ispatsız ifade ediyoruz ve sonraki hiçbir ispat bunu kullanmaz. Bir ispatı [@cassels1997, Bölüm VIII] içindedir. $2^n$ sabiti keskindir: $|x|_\infty \leq 1$ küpü ve $\mathbb{Z}^n$ için bütün $\lambda_i = 1$ olur. Alt sınır da keskindir (@exr:dgeo-equality).

::: pitfall pit:dgeo-product (Çarpım sınırlıdır, tek başına bir minimum ise sınırlı değildir)
Hacimler $\lambda_n$ için bir üst sınır vermez. Eş hacmi $1$ olan $\mathbb{Z}(s, 0) + \mathbb{Z}(0, \frac1s)$ kafesi ve birim disk için $\lambda_2 = s$ istediğimiz kadar büyüktür. $\lambda_n$ için bir sınır, $\lambda_1$ için bir alt sınır gerektirir.
:::

::: check chk:dgeo-second
1. Birim disk ve $s \geq 1$ olan $\mathbb{Z}(s, 0) + \mathbb{Z}(0, \frac1s)$ kafesi için her iki sınırı kontrol edin.
2. $\operatorname{covol}(\Lambda) = 1$, $\operatorname{vol} K = 2^n$ ve $\lambda_1 \geq \delta$ olsun. $\lambda_n$'yi $C_n$ ile üstten sınırlayın.
3. Madde 2'nin ispatında neden $x \in U_i$ olan en küçük $i$'yi alıyoruz da bütün $x$ için $i = n$ almıyoruz?
:::
