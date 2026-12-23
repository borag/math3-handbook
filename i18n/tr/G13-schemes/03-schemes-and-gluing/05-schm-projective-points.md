---
title: "Projektif uzaya giden dönüşümler"
source: content/G13-schemes/03-schemes-and-gluing/05-schm-projective-points.md
source_hash: "e155f0b8"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Unimodüler vektörler

Bir cisim üzerinde $\mathbb{P}^n$'nin bir noktası, bir çarpan farkıyla, sıfırdan farklı bir vektördür. Bir halka üzerinde “sıfırdan farklı” fazla zayıftır. $\mathbb{Z}$ üzerindeki $(2, 0)$ vektörü sıfırdan farklıdır, ama $\mathbb{F}_2$ üzerinde $0$ olur ve orada bir nokta adlandırmaz. Doğru koşul, her asalda sıfırdan farklı bir vektör ister.

Bir $B$ halkası üzerindeki bir $a = (a_0, \dots, a_n) \in B^{n+1}$ vektörü, $(a_0, \dots, a_n)$ ideali $B$ ise *unimodülerdir*. Buna denk olarak, $B$'nin her $\mathfrak{p}$ asalı için bir $a_i$, $\mathfrak{p}$'de değildir. Demek ki $a$, ancak ve ancak $\operatorname{Spec} B = D(a_0) \cup \dots \cup D(a_n)$ ise unimodülerdir.

::: lemma lem:schm-vector-map (Bir unimodüler vektörün morfizması) {lean="none: the statement uses projective space over a ring as a scheme, which Mathlib does not have"}
$B$ bir halka olsun.

1. Bir $a \in B^{n+1}$ unimodüler vektörü için, bütün $i$'ler için $D(a_i)$'yi $x_j/x_i \mapsto a_j/a_i$ homomorfizmasıyla $U_i$'ye götüren yalnız bir $[a] : \operatorname{Spec} B \to \mathbb{P}^n_{\mathbb{Z}}$ morfizması vardır. $U_i$'nin ters görüntüsü $D(a_i)$'dir.
2. $[a] = [b]$, ancak ve ancak bir $v \in B^\times$ tersinir elemanı için $b = va$ ise geçerlidir.
3. Görüntüsü bir $U_i$'nin içinde olan bir $h : \operatorname{Spec} B \to \mathbb{P}^n_{\mathbb{Z}}$ morfizması, $a_i = 1$ olmak üzere $[a]$ biçimindedir.
:::

::: proof
1. Formül bir $h_i : D(a_i) \to U_i$ morfizması verir, çünkü $U_i$'nin halkası $j \ne i$ olan $x_j/x_i$'lerin bir polinom halkasıdır. $D(a_i) \cap D(a_j) = D(a_ia_j)$ üzerinde $x_j/x_i$ fonksiyonu $a_j/a_i$ tersinir elemanına gider. Demek ki $h_i$ bu kümeyi $U_{ij}$'ye götürür ve orada $h_i$ ile $h_j$ aynı $x_l/x_m \mapsto a_l/a_m$ homomorfizmasıyla verilir. @prop:lrs-glue-morphisms gereğince $h_i$'ler tek bir morfizmaya yapışır. $D(a_j)$'nin bir noktası, ancak ve ancak $a_i/a_j$ o noktada $0$ değilse $U_{ji} = D(x_i/x_j)$'ye gider. Demek ki $U_i$'nin ters görüntüsü $D(a_i)$'dir.
2. $b = va$ ise $D(b_i) = D(a_i)$ ve $b_j/b_i = a_j/a_i$'dir, dolayısıyla $[b] = [a]$'dır. Tersine, $[a] = [b]$ olsun. $U_i$'nin ters görüntüleri eşittir, dolayısıyla $D(a_i) = D(b_i)$'dir ve $v_i = b_i/a_i$ bu küme üzerinde bir tersinir elemandır. $D(a_i) \cap D(a_j)$ üzerinde $a_j/a_i = b_j/b_i$'dir, dolayısıyla $v_i = v_j$'dir. $D(a_i)$'ler $\operatorname{Spec} B$'yi örter, dolayısıyla $v_i$'ler bir $v \in B^\times$ tersinir elemanına yapışır. Her $j$ için $b_j = va_j$ eşitliği her $D(a_i)$ üzerinde geçerlidir, çünkü orada $b_j = (a_j/a_i)b_i = a_jv_i$'dir. Demek ki $B$'de geçerlidir.
3. $U_i$'ye giden morfizma bir halka homomorfizmasıdır. $a_i = 1$ olmak üzere, $a_j$, $x_j/x_i$'nin görüntüsü olsun.
:::

## Değerleri bir yerel halkada olan noktalar

::: theorem thm:schm-local-points (Bir yerel halka üzerinde projektif uzayın noktaları) {lean="none: the statement uses projective space over a ring as a scheme, which Mathlib does not have"}
$R$ bir yerel halka olsun. $a \mapsto [a]$ dönüşümü şu birebir eşlemeyi indükler:
$$ \{ \text{unimodüler vektörler, şurada: } R^{n+1} \} / R^\times \ \longrightarrow \ \mathbb{P}^n_{\mathbb{Z}}(R) , $$ {#eq:schm-local-points}
ve bir vektör, ancak ve ancak bileşenlerinden en az biri tersinir ise unimodülerdir. $B = R_1 \times \dots \times R_m$ yerel halkaların sonlu bir çarpımı ise, $B^{n+1}$'deki unimodüler vektörlerin, tersinir eleman çarpanı farkıyla, $\mathbb{P}^n_{\mathbb{Z}}(B)$'ye dönüşümü de bir birebir eşlemedir ve
$$ \mathbb{P}^n_{\mathbb{Z}}(B) = \mathbb{P}^n_{\mathbb{Z}}(R_1) \times \dots \times \mathbb{P}^n_{\mathbb{Z}}(R_m) . $$ {#eq:schm-product-points}
:::

::: proof
@lem:schm-vector-map lemmasının 2. maddesi gereğince dönüşüm iyi tanımlı ve birebirdir. Örtenlik için $h : \operatorname{Spec} R \to \mathbb{P}^n_{\mathbb{Z}}$ bir morfizma olsun. $\operatorname{Spec} R$'nin kapalı noktası bir $U_i$'nin içine gider. @eq:schm-local-in-affine gereğince bütün $\operatorname{Spec} R$, $U_i$'nin içine gider ve lemmanın 3. maddesi gereğince $h = [a]$'dır. Hiçbir $a_i$ tersinir değilse bütün $a_i$'ler maksimal idealdedir ve $a$ unimodüler değildir. Bir $a_i$ tersinir ise $a$ unimodülerdir.

Çarpım için $\operatorname{Spec} B$, $\operatorname{Spec} R_i$ açık kümelerinin ayrık birleşimidir (@exr:aff-product, madde 1). Demek ki $\operatorname{Spec} B$ üzerindeki bir morfizma, $\operatorname{Spec} R_i$'ler üzerindeki bir morfizmalar ailesidir ve bu, @eq:schm-product-points eşitliğidir. $B$ üzerindeki bir vektör, $R_i$'ler üzerindeki bir vektörler ailesidir. Ancak ve ancak bunların hepsi unimodüler ise unimodülerdir ve ancak ve ancak bu her $i$ için geçerliyse başka bir vektörün bir tersinir eleman katıdır.
:::

Genel bir $B$ halkası üzerinde dönüşüm yine birebirdir, ama örten olmayabilir. Bir $h : \operatorname{Spec} B \to \mathbb{P}^n_{\mathbb{Z}}$ morfizması, $V_i = h^{-1}(U_i)$ açık kümeleriyle bir örtü ve her birinin üzerinde bir $a^{(i)}$ vektörü verir. $V_i \cap V_j$ üzerinde bu vektörlerin ikisi bir $v_{ij}$ tersinir eleman çarpanı farkıyla aynıdır. Bütün $\operatorname{Spec} B$ üzerinde tek bir vektör elde etmek için, $v_{ij} = v_j/v_i$ olacak biçimde $V_i$ üzerinde $v_i$ tersinir elemanları gerekir ve böyle elemanlar bulunmayabilir. @exr:schm-class-group alıştırmasında $B = \mathbb{Z}[\sqrt{-5}]$ için böyle bir morfizma bulursunuz. Nedeni, esas olmayan bir idealdir. Bölüm 9, $\mathbb{P}^n$'ye giden bütün morfizmaları doğru demetleriyle betimler.

::: example ex:schm-integer-points (Tam sayı noktaları ve rasyonel noktalar)
Bir $h : \operatorname{Spec}\mathbb{Z} \to \mathbb{P}^n_{\mathbb{Z}}$ morfizması, $\operatorname{Spec}\mathbb{Q} \to \operatorname{Spec}\mathbb{Z}$ ile bileşke alarak $\mathbb{P}^n_{\mathbb{Z}}(\mathbb{Q})$'nun bir noktasını verir. Şunun
$$ \mathbb{P}^n_{\mathbb{Z}}(\mathbb{Z}) \to \mathbb{P}^n_{\mathbb{Z}}(\mathbb{Q}) $$
bir birebir eşleme olduğunu gösteriyoruz. Sağdaki bir nokta, bir çarpan farkıyla, sıfırdan farklı bir rasyonel vektördür. Onu ortak bir paydayla çarparız ve en büyük ortak bölene böleriz. Bu, en büyük ortak böleni $1$ olan, işaret farkıyla biricik bir $a$ tam sayı vektörü verir. $a$, $\mathbb{Z}$ üzerinde unimodülerdir, dolayısıyla $[a]$ bir ters görüntüdür.

$h$ ve $h'$ rasyonel noktası aynı olan iki morfizma ve $p$ bir asal sayı olsun. $\mathbb{Z}_{(p)}$ yerel halkası üzerinde bunlar, $b' = vb$ ve $v \in \mathbb{Q}^\times$ olmak üzere $[b]$ ve $[b']$'dür. İki vektörün de $\mathbb{Z}_{(p)}$'nin bir tersinir elemanı olan bir bileşeni vardır, dolayısıyla $v$ ve $v^{-1}$, $\mathbb{Z}_{(p)}$'dedir. Demek ki $h$ ve $h'$, $\operatorname{Spec}\mathbb{Z}_{(p)}$ üzerinde uyuşur. Özel olarak $(p)$'yi aynı noktaya, bir $U_i$ parçasının içine gönderirler. $(p)$ çevresindeki küçük bir $D(f)$ temel açık kümesi üzerinde ikisi de $U_i$'nin halkasından $\mathbb{Z}_f \subseteq \mathbb{Q}$'ya giden homomorfizmalardır. $\mathbb{Q}$'da uyuşurlar, dolayısıyla eşittirler. @prop:lrs-glue-morphisms gereğince $h = h'$'dür.
:::

Demek ki $\mathbb{P}^n$'nin her rasyonel noktası, @fig:schm-opening içindeki gibi, bütün $\operatorname{Spec}\mathbb{Z}$ üzerinde bir yoldur. Bu, afin doğru için geçersizdir: $3/5$, $\mathbb{A}^1_{\mathbb{Z}}(\mathbb{Q})$'dadır ve $\mathbb{A}^1_{\mathbb{Z}}(\mathbb{Z})$'de değildir. Bölüm 6, $\mathbb{P}^n$'nin bu özelliğine *has* der.

## Sonlu halkalar üzerinde sayımlar

::: proposition prop:schm-counts (Sonlu bir halka üzerindeki noktalar) {lean="none: the statement uses projective space over a ring as a scheme, which Mathlib does not have"}
Bir $p$ asal sayısı ve $e \ge 1$ için
$$ |\mathbb{P}^n_{\mathbb{Z}}(\mathbb{Z}/p^e)| = p^{(e-1)n} (1 + p + \dots + p^n) . $$ {#eq:schm-count}
$m \ge 1$ için $|\mathbb{P}^n_{\mathbb{Z}}(\mathbb{Z}/m)|$ sayısı, $m$'deki asal kuvvetleri için bu sayıların çarpımıdır.
:::

::: proof
$\mathbb{Z}/p^e$ halkası, $p^{e-1}$ elemanlı $(p)$ maksimal idealiyle yereldir. Bir vektör, ancak ve ancak bütün bileşenleri $(p)$'de ise unimodüler değildir. Demek ki $p^{e(n+1)} - p^{(e-1)(n+1)} = p^{(e-1)(n+1)}(p^{n+1} - 1)$ unimodüler vektör vardır. $va = a$ olan bir $v$ tersinir elemanı $1$'dir, çünkü $a$'nın bir bileşeni tersinirdir. Demek ki her sınıfın eleman sayısı tersinir elemanların sayısıdır, yani $p^{e-1}(p - 1)$'dir. İkisinin oranı @eq:schm-count sayısıdır. Son iddia Çin kalan teoreminden (@thm:rcrt-crt) ve @eq:schm-product-points eşitliğinden çıkar. $m = 1$ için çarpım boştur ve boş şemanın $\mathbb{P}^n_{\mathbb{Z}}$'ye yalnız bir morfizması vardır.
:::

::: example ex:schm-counts (Altı, on iki, yirmi dört ve doksan bir nokta)
1. $\mathbb{P}^1$'in $\mathbb{Z}/4$ üzerinde $2 \cdot 3 = 6$ noktası vardır. Bunlar $(1 : 0)$, $(1 : 1)$, $(1 : 2)$, $(1 : 3)$, $(0 : 1)$ ve $(2 : 1)$'dir. $\mathbb{F}_2$ üzerindeki üç noktanın her birine bunların ikisi indirgenir.
2. $\mathbb{Z}/6$ üzerinde $3 \cdot 4 = 12$ noktası vardır (@fig:schm-unimodular). $(2 : 3)$ vektörü bunlardan biridir ve iki bileşeni de tersinir değildir. Demek ki yerel olmayan bir halka üzerinde bir nokta, tek bir $U_i$ parçasının içinde olmak zorunda değildir.
3. $\mathbb{Z}/12$ üzerinde $6 \cdot 4 = 24$ noktası vardır.
4. $\mathbb{P}^2$'nin $\mathbb{Z}/6$ üzerinde $7 \cdot 13 = 91$ noktası vardır.
:::

::: figure fig:schm-unimodular {fig=g13-schm-unimodular width=0.95}
$\mathbb{P}^1$'in $\mathbb{Z}/6$ üzerindeki 12 noktası, $\mathbb{F}_2$ üzerindeki 3 noktanın ve $\mathbb{F}_3$ üzerindeki 4 noktanın bir ızgarası olarak. Her hücre bir unimodüler vektör gösterir. İşaretli hücreler, bir vektörün hiçbir bileşeninin tersinir olmadığı noktalardır.
:::

::: check chk:schm-projective-points
1. $\mathbb{P}^1$'in $\mathbb{Z}/6$ üzerinde, $\mathbb{F}_2$ üzerinde $(0 : 1)$'e indirgenen noktalarını listeleyin.
2. $\mathbb{Z}$ üzerindeki $(6, 10, 15)$, $(2, 4)$ ve $(0, -1)$ vektörlerinden hangileri unimodülerdir?
3. $K$ bir cisim ve $a \in K^2$ sıfırdan farklı bir vektör olsun. $K = \mathbb{Q}$ ve $a = (5, 3)$ için $[a]$'nın görüntüsü $\mathbb{P}^1_{\mathbb{Z}}$ şemasının hangi noktasıdır? Kapalı bir nokta mıdır?
4. $\mathbb{P}^2$'nin $\mathbb{Z}/4$ üzerinde kaç noktası vardır ve bunların kaçı $\mathbb{F}_2$ üzerinde verilen bir noktaya indirgenir?
:::
