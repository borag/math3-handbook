---
title: "Oka teoremi"
source: content/N15-several-complex-variables/09-coherent-sheaves/03-ochr-oka.md
source_hash: "24309d51"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Filiz halkaları Noether halkalarıdır. Sıradaki teorem bu olgunun komşuluklar için olan biçimidir.

::: theorem thm:ochr-oka (Oka koherentlik teoremi) {lean="none: rests on def:ochr-coherent"}
$X$ bir karmaşık manifold ve $f_1, \dots, f_q \in \mathcal{O}(X)^p$ holomorf fonksiyon vektörleri olsun. O zaman $\mathcal{R}(f_1, \dots, f_q) \subseteq \mathcal{O}_X^q$ bağıntılar demeti sonlu tiplidir. Özel olarak $\mathcal{O}_X$ ve $\mathcal{O}_X^p$ demetleri koherenttir.
:::

Bu, **Oka koherentlik teoremi**dir (Oka's coherence theorem). Fonksiyonlar için olan $p = 1$ durumu, $\mathcal{O}_X$'in koherent olduğu ifadesidir. Yalnızca fonksiyonlar durumunu istesek bile ispat, vektörler durumunu gerektirir.

İki değişkenli iki fonksiyonla, ispatın bütün durumlarda izlediği yolla başlıyoruz.

::: example ex:ochr-oka ($w$'ye göre iki polinomun bağıntıları)
$\mathbb{C}^2$ üzerinde $W_1 = w^2 - z^2$ ve $W_2 = w^2 - zw$ olsun. İkisi de $w$'ye göre derecesi $k = 2$ olan bir Weierstrass polinomudur. Bir bağıntı her zaman vardır: aşikâr $T = (W_2, -W_1)$ bağıntısı.

*Derecesi 2'den küçük olan bağıntılar.* $\alpha, \beta, \gamma, \varepsilon$, $z$'nin fonksiyonları olmak üzere $a_1 = \alpha + \beta w$ ve $a_2 = \gamma + \varepsilon w$ olsun. $a_1W_1 + a_2W_2 = 0$ eşitliğinde $w^3, w^2, w, 1$'in katsayılarını karşılaştırırız:

$$ \beta + \varepsilon = 0 , \quad \alpha + \gamma - z\varepsilon = 0 , \quad -z^2\beta - z\gamma = 0 , \quad -z^2\alpha = 0 . $$ {#eq:ochr-example-system}

Bu, katsayıları *bir* değişkenin fonksiyonları olan $2k = 4$ doğrusal denklemden oluşan bir sistemdir. Son denklem $\alpha = 0$ verir. O zaman $\varepsilon = -\beta$ ve $\gamma = -z\beta$'dır; üçüncü denklem de sağlanır. Demek ki çözümler $B = (w, -z - w)$'nin katlarıdır.

*Bütün bağıntılar.* Aşağıdaki ispat, $T$ ve $B$'nin her noktada bağıntıları ürettiğini gösterir. Burada $T = (w - z) \cdot B$ bile geçerlidir, çünkü $W_1 = (w - z)(w + z)$ ve $W_2 = (w - z)w$'dir. Demek ki $B$ yeterlidir.
:::

İspatın planının dört adımı vardır.

1. $n$ üzerinden tümevarım kullanırız. Vektörler arasındaki bir bağıntı satır satır bulunur, dolayısıyla $p = 1$ durumu aynı $n$ için bütün $p$'lerin durumunu verir.
2. $p = 1$ için fonksiyonları, ortak bir polidisk üzerinde, $z_n$'ye göre $W_1, \dots, W_q$ Weierstrass polinomlarına dönüştürürüz.
3. Polidiskin bir $c$ noktasında bölme şunu gösterir: her bağıntı, aşikâr bağıntılar ile bileşenleri $z_n$'ye göre küçük dereceli polinomlar olan bir bağıntının bir bileşimidir.
4. Küçük dereceli bağıntılar, $n - 1$ değişkenli fonksiyonlar üzerinde bir doğrusal denklem sisteminin çözümleridir. Bu, vektörler ve $n - 1$ için teoremdir.

::: proof
İfade yereldir, dolayısıyla $X$, $\mathbb{C}^n$'de $0$'ın bir açık komşuluğu olsun. $0$ yakınında, $\mathcal{R}(f_1, \dots, f_q)$'yu $0$'ın bir komşuluğu üzerinde üreten sonlu sayıda bağıntı arıyoruz. $C(n, p)$, bütün $q$'lar ve bütün $f_1, \dots, f_q$'lar için bu ifade olsun. $n = 0$ için uzay bir noktadır ve $\mathcal{O} = \mathbb{C}$'dir. Bağıntılar $\mathbb{C}^q$'nun bir alt uzayıdır ve bunun sonlu bir tabanı vardır. Şimdi $n \ge 1$ olsun ve $C(n - 1, p)$ bütün $p$'ler için geçerli olsun.

*Adım 1. Satırlar.* $p \ge 2$ olsun ve $C(n, 1)$ ile $C(n, p - 1)$ geçerli olsun. $h_i$ son bileşen olmak ve $f'_i$'nin $p - 1$ bileşeni olmak üzere $f_i = (f'_i, h_i)$ yazarız. $C(n, 1)$ gereğince $h_1, \dots, h_q$'nun, $\mathcal{R}(h_1, \dots, h_q)$'yu $0$ yakınında üreten $g_1, \dots, g_s$ bağıntıları vardır. $g_l = (g_{l1}, \dots, g_{lq})$ olsun. $f_i$'lerin bir $x$ noktasındaki bir $a$ bağıntısı $h_i$'lerin bir bağıntısıdır, dolayısıyla, $b_l$ filizleriyle, $a = \sum_l b_lg_l$'dir. Tersine, böyle bir toplam ancak ve ancak şu geçerliyse $f_i$'lerin bir bağıntısıdır:

$$ 0 = \sum_i \sum_l b_l g_{li} f'_i = \sum_l b_l F_l , \qquad F_l = \sum_i g_{li}f'_i \in \mathcal{O}^{p - 1} . $$ {#eq:ochr-rows}

$C(n, p - 1)$ gereğince sonlu sayıda $b^{(1)}, \dots, b^{(t)}$ vektörü $\mathcal{R}(F_1, \dots, F_s)$'yi $0$ yakınında üretir. O zaman $j = 1, \dots, t$ için $\sum_l b^{(j)}_l g_l$ bağıntıları $\mathcal{R}(f_1, \dots, f_q)$'yu $0$ yakınında üretir. Demek ki geriye $C(n, 1)$'i ispatlamak kalır.

*Adım 2. Polidisk.* $f_1, \dots, f_q$, $0$ yakınında fonksiyonlar olsun. $f_i$'nin $0$'daki filizi $0$ ise $0$ yakınında $f_i = 0$'dır. O zaman $e_i$ bir bağıntıdır ve bir bağıntının öteki bileşenleri öteki fonksiyonların bir bağıntısıdır. Demek ki böyle fonksiyonları dışarıda bırakabiliriz ve hiçbir $f_i$'nin $0$'daki filizinin $0$ olmadığını varsayarız. Geriye hiç fonksiyon kalmazsa ispatlanacak bir şey yoktur.

Doğrusal bir koordinat değişimi bağıntıları bağıntılara taşır. Demek ki @lem:wprp-regular gereğince bütün $f_i$'lerin $z_n$'ye göre düzenli olduğunu varsayabiliriz. @lem:wprp-good gereğince bütün $f_i$'ler için iyi olan, $P' \subseteq \mathbb{C}^{n - 1}$ olmak üzere, bir $P = P' \times D$ polidiski vardır. @thm:wprp-preparation gereğince $P$ üzerinde $f_i = u_iW_i$'dir; burada $u_i$'nin sıfırı yoktur ve $W_i$, katsayıları $\mathcal{O}(P')$'de olan bir Weierstrass polinomudur. $(a_i) \mapsto (u_ia_i)$ dönüşümü, $P$ üzerinde, $f_i$'lerin bağıntılarından $W_i$'lerin bağıntılarına bir izomorfizmadır. Demek ki $f_i = W_i$ olduğunu varsayabiliriz. $W_q$'nun derecesi en büyük olsun ve $k$ bu derece olsun. *Aşikâr bağıntılar* şunlardır:

$$ T_i = W_qe_i - W_ie_q \qquad (i = 1, \dots, q - 1) . $$ {#eq:ochr-trivial}

*Adım 3. Bir noktada bölme.* $c = (c', c_n) \in P$ olsun ve $a = (a_1, \dots, a_q)$, $W_i$'lerin $c$'de bir bağıntısı olsun. $R = \mathcal{O}_{n - 1, c'}$ yazarız. $k'$, $W_q(c', \cdot)$'nun $c_n$'deki sıfırının mertebesi olsun; sıfır yoksa $k' = 0$'dır. $c$ noktasında @thm:wprp-preparation gereğince $W_q = W'W''$'dir; burada $W'$, $R$ üzerinde $z_n - c_n$'ye göre derecesi $k'$ olan bir Weierstrass polinomu, $W''$ ise $\mathcal{O}_{n, c}$'nin bir tersinir elemanıdır. @cor:wprp-polynomial-quotient gereğince $W''$, $R$ üzerinde $z_n$'ye göre bir polinomdur. $W_q$ ve $W'$ monik olduğundan $W''$ de moniktir ve derecesi $k - k'$'dir.

$i < q$ için $W'$'ye böleriz (@thm:wprp-division): $a_i = q_iW' + r_i$; burada $r_i \in R[z_n]$'nin derecesi $k'$'den küçüktür. $W''$, $c$'de tersinir olduğundan şunu oluşturabiliriz:

$$ b = a - \sum_{i < q} \frac{q_i}{W''} \, T_i . $$ {#eq:ochr-reduced}

Bu da bir bağıntıdır. $i < q$ numaralı bileşeni $a_i - q_iW_q/W'' = a_i - q_iW' = r_i$'dir. Demek ki $b = (r_1, \dots, r_{q - 1}, b_q)$'dur ve şu geçerlidir:

$$ b_qW'' \cdot W' = b_qW_q = -\sum_{i < q} r_iW_i . $$ {#eq:ochr-last}

Sağ taraf, $z_n$'ye göre derecesi en çok $(k' - 1) + k$ olan bir polinomdur; $k' = 0$ için $0$'dır. @cor:wprp-polynomial-quotient gereğince $W'$'ye bölme sonucu olan $b_qW''$, $R[z_n]$'de bir polinomdur ve derecesi en çok $k - 1$'dir. $i < q$ için $W''r_i$'nin derecesi en çok $(k - k') + (k' - 1) = k - 1$'dir. Buna göre $W''b$ bağıntısının bütün bileşenleri, $R$ üzerinde $z_n$'ye göre derecesi en çok $k - 1$ olan polinomlardır. $W''$ tersinir olduğundan şu geçerlidir:

$$ a = \sum_{i < q} \frac{q_i}{W''} \, T_i + \frac{1}{W''} \cdot W''b . $$ {#eq:ochr-decomposition}

@fig:ochr-degree dereceleri gösteriyor.

*Adım 4. Küçük dereceli bağıntılar.* $w_{il} \in \mathcal{O}(P')$ olmak üzere $W_i = \sum_{l = 0}^{k} w_{il}z_n^l$ olsun. $x_{ij} \in R$ ile bileşenleri $\sum_{j = 0}^{k - 1} x_{ij}z_n^j$ olan bir vektör ancak ve ancak şu geçerliyse $W_i$'lerin bir bağıntısıdır:

$$ \sum_{i = 1}^{q} \; \sum_{j + l = m} w_{il}x_{ij} = 0 \qquad \text{şunlar için: } m = 0, 1, \dots, 2k - 1 . $$ {#eq:ochr-linear}

Demek ki $(x_{ij})$, $\mathcal{O}(P')^{2k}$'deki $kq$ vektör arasında bir bağıntıdır. $w_{il}$ katsayıları $c$'ye bağlı değildir. $C(n - 1, 2k)$ gereğince sonlu sayıda bağıntı, $0$'ın $P'$ içindeki bir açık $Q'$ komşuluğunun her $c'$ noktasında, bunların hepsini üretir. Bunlar $W_i$'lerin, $Q' \times D$ üzerinde, bileşenleri $\mathcal{O}(Q')[z_n]$'de olan $B_1, \dots, B_t$ bağıntılarını verir. Her $c \in Q' \times D$'de $W''b$ bağıntısı $B_1, \dots, B_t$'nin bir bileşimidir. @eq:ochr-decomposition gereğince $T_1, \dots, T_{q - 1}, B_1, \dots, B_t$ bağıntıları $\mathcal{R}(W_1, \dots, W_q)$'yu $Q' \times D$ üzerinde üretir. Bu $C(n, 1)$'dir ve tümevarım tamamlanmıştır.

*Koherentlik.* $\mathcal{O}_X^p$ demeti $e_1, \dots, e_p$ ile üretilir. Bunun açık bir $U$ kümesi üzerindeki sonlu sayıda kesiti, $\mathcal{O}(U)^p$'deki vektörlerdir. Sonucu $U$ manifolduna uygularız.
:::

::: figure fig:ochr-degree {fig=n15-ochr-degree width=1.0 panels=2}
$k = 5$ ve $k' = 2$ için 3. adım. Solda: $W_q(c', \cdot)$'nun $D$ diskindeki sıfırları. Bunların ikisi $c_n$'dedir ve $W'$'ye aittir, öteki üçü $W''$'ye aittir. Sağda: $z_n$'ye göre dereceler için üst sınırlar.
:::

$W_q = W'W''$ ayrışımı $c$ noktasına bağlıdır, $q_i$ bölümleri de öyle. Üreteçler $c$'ye bağlı değildir. Aynı listenin bütün noktalar için işe yaramasının nedeni budur.

@ex:ochr-oka içinde $c = (1, 1)$ alın. Aşikâr bağıntıda $W_q = W_2 = w(w - z)$'dir. $c$ yakınında $W' = w - z$ çarpanı Weierstrass polinomudur ve $W'' = w$ tersinirdir. Demek ki $k' = 1$ ve $k - k' = 1$'dir.

::: check chk:ochr-oka
1. @ex:ochr-oka içinde $c = (1, 0)$ noktasını alın. $W_q = W_2$ için $W'$ ve $W''$'yi bulun. $a = B$'ye hangi $W''b$ bağıntısı aittir?
2. 3\. adım, $W_q$'nun derecesinin en büyük olmasını nerede kullanır?
:::
