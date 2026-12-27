---
title: Ardışık minimumlar
source: content/T8-diophantine-approximation/01-dirichlet/04-dgeo-minima.md
source_hash: "dc955459"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Minkowski teoremi bir [[euclidean-lattice|kafes]]in kısa bir vektörünü bulur. Şimdi $n$ tane bağımsız kısa vektör istiyoruz. Bir dışbükey cismi, önce bir kafes vektörü, sonra iki bağımsız kafes vektörü içerene kadar büyütün ve böyle devam edin. Bunun gerçekleştiği büyüklükler ardışık minimumlardır.

## Bir dışbükey cismin normu

$K$, $\mathbb{R}^n$ içinde bir dışbükey cisim olsun. $x \in \mathbb{R}^n$ için $|x|_K = \min\{ t \geq 0 : x \in tK \}$ olsun. $|x_i| \leq 1$ küpü için bu $|x|_\infty$, birim yuvar için $|x|_2$ olur.

::: proposition prop:dgeo-gauge (Bir cismin normu) {lean="none: Mathlib has the gauge of a convex set, but not this statement"}
Minimum vardır ve $t \geq 0$ olmak üzere $x \in tK$ ancak ve ancak $|x|_K \leq t$ ise doğrudur. $x \mapsto |x|_K$ fonksiyonu $\mathbb{R}^n$ üzerinde bir normdur ve öyle $0 < r \leq R$ sayıları vardır ki bütün $x$ için $\frac1R|x|_2 \leq |x|_K \leq \frac1r|x|_2$ olur.
:::

::: proof
$K$, yarıçapı $r > 0$ ve merkezi $y$ olan yuvarı içersin. Simetri ve dışbükeylik gereğince $K$, yarıçapı $r$ ve merkezleri $-y$ ile $0$ olan yuvarları da içerir. $K$ sınırlı olduğundan, merkezi $0$ olan ve yarıçapı bir $R$ sayısı olan bir yuvarın içinde kalır. Bu, iki sınırı verir. $0 \in K$ ve $K$ dışbükey olduğundan, $t \leq t'$ için $tK \subseteq t'K$ olur. $x \neq 0$ olsun. $x/t \in K$ koşulunu sağlayan $t$ sayıları en az $|x|_2/R$ kadardır ve kapalı bir küme oluşturur. Demek ki minimum vardır ve daha büyük bütün $t$ sayıları bu kümededir.

Simetri $|sx|_K = |s|\,|x|_K$ eşitliğini verir. $x \in sK$ ve $y \in tK$ ise, dışbükeylik gereğince $x + y \in (s + t)K$ olur. Bu, üçgen eşitsizliğidir.
:::

## Minimumlar

::: definition def:dgeo-successive-minima (Ardışık minimumlar) {lean="none: Mathlib has no successive minima of a lattice"}
$K$ bir dışbükey cisim ve $\Lambda$, $\mathbb{R}^n$ içinde bir kafes olsun. $i = 1, \dots, n$ için $\lambda_i(K, \Lambda)$, $tK$ cismi $\Lambda$'nın $i$ tane doğrusal bağımsız vektörünü içerecek şekildeki en küçük $t > 0$ sayısı olsun. $\lambda_1(K, \Lambda) \leq \dots \leq \lambda_n(K, \Lambda)$ sayılarına $K$'nin $\Lambda$'ya göre **ardışık minimumlar**ı (successive minima) denir.
:::

Cisim ve kafes sabitse $\lambda_i$ yazarız. $\lambda(\alpha)$ üssünün indisi yoktur.

::: proposition prop:dgeo-minima-attained (Minimumlara ulaşan vektörler) {lean="none: Mathlib has no successive minima of a lattice"}
Minimumlar vardır ve öyle doğrusal bağımsız $v_1, \dots, v_n \in \Lambda$ vektörleri vardır ki bütün $i$ için $|v_i|_K = \lambda_i$ olur. Bu vektörler, $|x|_K < \lambda_i$ koşulunu sağlayan her $x \in \Lambda$ vektörü $v_1, \dots, v_{i-1}$ vektörlerinin bir doğrusal bileşimi olacak şekilde seçilebilir.
:::

::: proof
Her $tK$ sınırlıdır, bu yüzden $\Lambda$'nın sonlu sayıda noktasını içerir. $v_1, v_2, \dots$ vektörlerini sırayla seçin: $v_i$, $\Lambda$'nın $v_1, \dots, v_{i-1}$ vektörlerinin $U_{i-1}$ germesi dışında kalan ve $|v_i|_K$ normu olabilecek en küçük değerde olan bir vektörüdür. $i \leq n$ için böyle bir vektör vardır, çünkü $\Lambda$, $\mathbb{R}^n$ uzayını gerer. $v_{i+1}$ de $U_{i-1}$ dışında olduğundan $|v_i|_K \leq |v_{i+1}|_K$ olur. Demek ki $t = |v_i|_K$ için $tK$ cismi $i$ tane bağımsız vektör içerir. $t < |v_i|_K$ için, $v_i$'nin seçimi gereğince $\Lambda$'nın $tK$ içindeki bütün vektörleri $U_{i-1}$ içindedir, bu yüzden bunların hiçbir $i$ tanesi bağımsız değildir. Bu, $\lambda_i = |v_i|_K$ eşitliğini ve son iddiayı ispatlar.
:::

::: example ex:dgeo-minima-plane (Düzlemde iki minimum)
$\Lambda = \mathbb{Z}(2, -1) + \mathbb{Z}(3, 1)$ kafesinin eş hacmi $5$'tir. $K$, $\frac{x^2}4 + y^2 \leq 1$ elipsi olsun. Buna göre $|(x, y)|_K^2 = \frac{x^2}4 + y^2$ olur. $\Lambda$'nın sıfırdan farklı noktalarındaki en küçük değerler, $\pm(2, -1)$ noktalarında $2$ ve $\pm(3, 1)$ noktalarında $3.25$ değerleridir. Demek ki $\lambda_1 = \sqrt2 = 1.41\ldots$ ve $\lambda_2 = \sqrt{3.25} = 1.80\ldots$ olur.
:::

@fig:dgeo-minima iki elipsi gösteriyor. Burada iki vektör $\Lambda$'nın bir tabanıdır ve bu, düzlemdeki her kafes ve her elips için doğrudur (@exr:dgeo-plane-basis). $4$ ve daha yüksek boyutlarda ise doğru olmaz (@exr:dgeo-four).

::: figure fig:dgeo-minima {fig=t8-dgeo-minima width=0.8}
@ex:dgeo-minima-plane içindeki kafes ve $K$ elipsi. $\lambda_1K$ elipsi bir çift kafes noktasına, $\lambda_2K$ ise yeni bir yönde ikinci bir çifte değer.
:::

::: example ex:dgeo-not-a-basis (Taban olmayan minimal vektörler)
$h = (\frac12, \dots, \frac12)$ olmak üzere $\Lambda = \mathbb{Z}^5 + \mathbb{Z}h$ olsun ve $K$ birim yuvar olsun. $\mathbb{Z}^5 + h$ içindeki bir vektörün, mutlak değeri en az $\frac12$ olan beş koordinatı vardır, bu yüzden uzunluğu en az $\frac{\sqrt5}2 > 1$ olur. Demek ki beş minimumun hepsi $1$'dir ve bunlara yalnızca $\pm e_i$ vektörleri ulaşır. Bu vektörler, indeksi $2$ olan bir alt grubu, $\mathbb{Z}^5$ grubunu üretir. $\Lambda$'nın hiçbir tabanı minimumlara ulaşmaz.
:::

## Minimumlar nasıl değişir

::: proposition prop:dgeo-minima-rules (Minimumlar için kurallar) {lean="none: Mathlib has no successive minima of a lattice"}
$K$ ve $K'$ dışbükey cisimler ve $\Lambda$, $\mathbb{R}^n$ içinde bir kafes olsun.

1. $s > 0$ için $\lambda_i(sK, \Lambda) = \lambda_i(K, \Lambda)/s$ olur. $K \subseteq K'$ ise $\lambda_i(K', \Lambda) \leq \lambda_i(K, \Lambda)$ olur.
2. $\mathbb{R}^n$ uzayının her tersinir $S$ doğrusal dönüşümü için $\lambda_i(SK, S\Lambda) = \lambda_i(K, \Lambda)$ olur.
3. $K$'nin, bir kutu ya da bir yuvar gibi, her $x$ ile birlikte $0 \leq t_i \leq 1$ olan bütün $(t_1x_1, \dots, t_nx_n)$ noktalarını da içerdiğini varsayalım. $S$ bir koordinatı $s \geq 1$ ile çarpsın. O zaman $\frac1s\lambda_i(K, \Lambda) \leq \lambda_i(SK, \Lambda) \leq \lambda_i(K, \Lambda)$ olur.
4. $\lambda_1(K, \Lambda)^n\operatorname{vol} K \leq 2^n\operatorname{covol}(\Lambda)$.
:::

::: proof
1. Bu, $t(sK) = (ts)K$ ve $tK \subseteq tK'$ bağıntılarından çıkar.
2. $S$ dönüşümü, $\Lambda$'nın $tK$ içindeki bağımsız vektörlerini $S\Lambda$'nın $tSK$ içindeki bağımsız vektörlerine taşır; tersi yönde de aynısı olur.
3. $S^{-1}$ ve $\frac1sS$ dönüşümleri her koordinatı $1$ ya da $\frac1s$ ile çarpar, bu yüzden $K$'yi kendi içine götürür. Bu, $K \subseteq SK \subseteq sK$ demektir. Şimdi kural 1'i kullanın.
4. $0 < t < \lambda_1$ için $tK$ cismi $\Lambda$'nın $0$ dışında hiçbir noktasını içermez. Kompakt cisimler için Minkowski teoremi (T2, @cor:geon-compact) gereğince $t^n\operatorname{vol} K < 2^n\operatorname{covol}(\Lambda)$ olur. $t \to \lambda_1$ alın.
:::

@sec:dgeo-systems kısmındaki sistemler buraya uyar. Gerçek bir $n \times m$ matrisi $A$ için şunu tanımlayalım:
$$ \Lambda_A = \{ (q, Aq - p) : q \in \mathbb{Z}^m, \ p \in \mathbb{Z}^n \} \subset \mathbb{R}^{m+n} . $$ {#eq:dgeo-lattice-of-system}
Bu, eş hacmi $1$ olan bir kafestir. $\mathbb{R}^m \times \mathbb{R}^n$ içindeki $|x|_\infty \leq Q$, $|y|_\infty \leq Q^{-m/n}$ kutusunun hacmi $2^{m+n}$ olur. Demek ki kural 4, $\lambda_1 \leq 1$ eşitsizliğini verir. Bu da iki eşitsizliği katı olmayan biçimiyle @thm:dgeo-dirichlet ifadesidir.

::: check chk:dgeo-minima
1. $|x|_\infty \leq 1$ karesinin $\mathbb{Z}(3, 0) + \mathbb{Z}(1, 1)$ kafesine göre $\lambda_1$ ve $\lambda_2$ minimumlarını bulun.
2. Düzlemdeki bir kafes ve birim disk için $\lambda_1 = \lambda_2$ olabilir mi? Kare kafes olmayan bir örnek verin.
3. @ex:dgeo-not-a-basis içinde $5$ yerine $3$ koyun. Üç minimumu bulun.
:::
