---
title: Akımlar
source: content/N20-geometric-measure-theory/08-currents/03-curr-currents.md
source_hash: "ca87e958"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu kısım işaretleri belirler, sınırı ve kütleyi tanımlar.

## Formlar ve işaretler

$U$ üzerinde $m$ dereceli bir form, pürüzsüz katsayılı $\omega = \sum_I \omega_I \, dx^I$ ifadesidir. $\mathcal{D}^m(U)$, $U$ içinde kompakt destekli $m$-formların uzayıdır. Bütün destekler $U$'nun bir kompakt alt kümesinde kalıyorsa ve katsayıların bütün türevleri düzgün yakınsıyorsa, $\mathcal{D}^m(U)$ içinde $\omega_j \to \omega$ deriz. $\lVert \omega(x) \rVert$ kokütlesinin maksimumunu $\sup \lVert \omega \rVert$ ile gösteririz.

İşaretler G4'teki işaretlerdir: bir $k$-form $\alpha$ için $d(\alpha \wedge \beta) = d\alpha \wedge \beta + (-1)^k \alpha \wedge d\beta$ olur ve sınırda dış normal önce gelir (@def:stk-boundary-orientation). Düzlemde bir diskin sınırı saat yönünün tersine dolanır.

En yüksek derecede bu işaretlerin şu biçimi kullanışlıdır. Bir $X$ vektör alanı için $\omega_X = \sum_i (-1)^{i-1} X_i \, dx^1 \wedge \dots \wedge \widehat{dx^i} \wedge \dots \wedge dx^n$ olsun. O zaman şunlar geçerlidir:
$$ d\omega_X = \operatorname{div} X \, dx^1 \wedge \dots \wedge dx^n , \qquad \lVert \omega_X \rVert = |X| , \qquad \langle \omega_X, \tau \rangle = X \cdot \nu $$ {#eq:curr-field-form}
Burada $\nu$ bir birim vektör, $\tau$ ise $\nu \wedge \tau = e_1 \wedge \dots \wedge e_n$ koşulunu sağlayan birim $(n-1)$-vektördür. İkinci eşitlik geçerlidir, çünkü bir $(n-1)$-kovektörün kokütlesi onun Öklid normudur. Üçüncüsü için $\omega_X(v_2, \dots, v_n) = \det(X, v_2, \dots, v_n)$ eşitliğini kullanırız. Her $(n-1)$-form, tek bir $X$ için $\omega_X$ biçimindedir.

::: definition def:curr-current (Akım)
$\mathcal{D}^m(U)$ içinde $\omega_j \to \omega$ olduğunda $T(\omega_j) \to T(\omega)$ koşulunu sağlayan bir $T \colon \mathcal{D}^m(U) \to \mathbb{R}$ doğrusal fonksiyoneline $U$ üzerinde $m$ boyutlu bir **akım** (current) denir. Bu akımların uzayı $\mathcal{D}_m(U)$ ile gösterilir.

$T$'nin *sınırı*, $\partial T(\omega) = T(d\omega)$ ile verilen $\partial T \in \mathcal{D}_{m-1}(U)$ akımıdır. $m = 0$ için $\partial T = 0$ alırız. $\operatorname{supp} T$ *desteği*, desteği $V$ içinde olan bütün $\omega$'lar için $T(\omega) = 0$ koşulunu sağlayan en büyük açık $V$ kümesinin $U$ içindeki tümleyenidir. Her $\omega \in \mathcal{D}^m(U)$ için $T_j(\omega) \to T(\omega)$ ise $T_j \to T$ yazarız.
:::

$m = 0$ için bir akım bir dağılımdır: @def:lcvx-distribution içindeki sınır, diziler üzerindeki koşulumuza denktir. $m > 0$ için bir akım, her $dx^I$ için bir tane olmak üzere $\binom{n}{m}$ dağılımdan oluşan sıralı bir listedir. En büyük açık $V$ kümesi, birimin ayrışımları sayesinde vardır. $dd = 0$ olduğundan $\partial \partial T = 0$ olur. $T$'nin desteği kompakt ise $T(\omega)$, $U$ üzerindeki her pürüzsüz $\omega$ formu için tanımlıdır: $\omega$'yı, $\operatorname{supp} T$ yakınında $1$ olan bir kesme fonksiyonuyla çarpın.

İlk örnekler yönlendirilmiş yüzeylerdir. $M \subset U$, $m$ boyutlu, sınıra sahip, yönlendirilmiş bir altmanifold olsun ve $U$'nun alt kümesi olarak kapalı olsun. O zaman $[\![M]\!](\omega) = \int_M \omega$ bir akımdır ve Stokes teoremi (@thm:stk-stokes) şunu söyler:
$$ \partial [\![M]\!] = [\![\partial M]\!] . $$ {#eq:curr-stokes}
Aynı formül, yönlendirilmiş yüzleriyle birlikte simpleksler ve küpler için de geçerlidir (ayrıtları yuvarlatın ve limite geçin). Bir nokta için $[\![p]\!](f) = f(p)$ olur. $p$'den $q$'ya giden bir $[\![p, q]\!]$ doğru parçasının sınırı $[\![q]\!] - [\![p]\!]$ akımıdır. Ölçülebilir bir $E \subset U$ kümesi $[\![E]\!](g \, dx^1 \wedge \dots \wedge dx^n) = \int_E g \, dx$ akımını verir. $L^1_{\mathrm{loc}}(U)$ içindeki bir $u$ fonksiyonu için $[\![U]\!] \llcorner u$ akımını $\int_U g u \, dx$ ile tanımlarız ve @eq:curr-field-form şunu verir:
$$ \partial \big( [\![U]\!] \llcorner u \big)(\omega_X) = \int_U u \operatorname{div} X \, dx . $$ {#eq:curr-top-boundary}
$E$'nin sınırı pürüzsüz ve dış normali $\nu_E$ ise bu, $u = \mathbf{1}_E$ için $\int_{\partial E} X \cdot \nu_E \, d\mathcal{H}^{n-1}$ integralidir. Demek ki $\partial [\![E]\!]$, $\partial E$ üzerinde, @eq:curr-field-form içindeki $\tau$ ile $\nu = \nu_E$ için integral almaktır. Bir aralık için $\partial [\![a, b]\!] = [\![b]\!] - [\![a]\!]$ olur.

::: example ex:curr-triangles (Ortak kenarlı üç üçgen)
$p, q, r$ noktaları için $[\![p, q, r]\!]$, yönlendirmesi $(q - p) \wedge (r - p)$ olan üçgen olsun. O zaman şu geçerlidir:
$$ \partial [\![p, q, r]\!] = [\![q, r]\!] - [\![p, r]\!] + [\![p, q]\!] . $$
$r_1, r_2, r_3$, $\mathbb{R}^3$ içinde $p$ ve $q$'dan geçen doğrunun çevresinde üç nokta olsun ve üç $[\![p, q, r_i]\!]$ üçgenini toplayın. $[\![p, q]\!]$ kenarı üç kez ortaya çıkar. @fig:curr-boundary (b) içindeki gibi, sınırdaki katlılığı $3$'tür. (a) içindeki gibi iki üçgen kenar boyunca zıt işaretlerle buluşursa kenar sınırdan kaybolur.
:::

::: figure fig:curr-boundary {fig=n20-curr-boundary width=0.95}
(a) İki üçgen: $[\![p, q, r_1]\!]$ ve $-[\![p, q, r_2]\!]$. Ortak kenar üzerindeki iki sıra birbirini götürür ve sınır, her ikisini çevreleyen eğridir. (b) Ortak kenar üzerinde aynı sıraya sahip üç $[\![p, q, r_i]\!]$ üçgeni. Sınır bu kenarı üç kez içerir.
:::

## Kütle

::: definition def:curr-mass (Kütle)
Bir $T \in \mathcal{D}_m(U)$ için **akımın kütlesi** (mass of a current) şudur:
$$ \mathbf{M}(T) = \sup \{ T(\omega) : \omega \in \mathcal{D}^m(U), \ \sup \lVert \omega \rVert \le 1 \} . $$ {#eq:curr-mass}
Açık bir $V \subset U$ kümesi için $\mathbf{M}_V(T)$, desteği $V$ içinde olan formlar üzerinden alınan aynı supremum olsun. $U$ içinde kompakt kapanışa sahip her açık $V$ için $\mathbf{M}_V(T) < \infty$ ise akım *yerel sonlu kütleli*dir.
:::

Limitte kütle yalnızca düşebilir: $T_j \to T$ ise şu geçerlidir:
$$ \mathbf{M}_V(T) \le \liminf_{j \to \infty} \mathbf{M}_V(T_j) , $$ {#eq:curr-lsc}
çünkü supremumdaki her $\omega$ için $T(\omega) = \lim_j T_j(\omega) \le \liminf_j \mathbf{M}_V(T_j)$ olur.

::: proposition prop:curr-finite-mass (Sonlu kütleli akımlar ölçüdür) {lean="none: Mathlib has no currents and no comass"}
$T \in \mathcal{D}_m(U)$ yerel sonlu kütleli olsun. O zaman $U$ üzerinde öyle bir $\lVert T \rVert$ Radon ölçüsü ve $\lVert T \rVert$'ye göre hemen her $x$ için kütle normu $\lVert \vec{T}(x) \rVert = 1$ olan öyle bir $\vec{T} \colon U \to \Lambda_m \mathbb{R}^n$ Borel dönüşümü vardır ki şu geçerlidir:
$$ T(\omega) = \int_U \langle \omega, \vec{T} \rangle \, d\lVert T \rVert \qquad \text{şunlar için: } \omega \in \mathcal{D}^m(U) . $$ {#eq:curr-representation}
Ölçü biriciktir, dönüşüm hemen her yerde biriciktir ve her açık $V \subset U$ için $\lVert T \rVert(V) = \mathbf{M}_V(T)$ olur.
:::

::: proof
*Varlık.* $V$, $U$ içinde kompakt kapanışa sahip bir açık küme olsun. Desteği $V$ içinde olan $\omega$ için $|T(\omega)| \le \mathbf{M}_V(T) \sup \lVert \omega \rVert$ olur. Yumuşatma yoluyla, $V$ içinde kompakt destekli her sürekli $m$-form, destekleri $V$'nin bir kompakt alt kümesinde kalan böyle $\omega$'ların düzgün limitidir. Böylece $T$, $U$ içinde kompakt destekli bütün sürekli $m$-formlara aynı sınırlarla genişler. @thm:hcov-vector-riesz ve @prop:hcov-polar gereğince öyle bir $\mu$ Radon ölçüsü ve Öklid normu $|\sigma| = 1$ olan öyle bir $\sigma$ Borel dönüşümü vardır ki $T(\omega) = \int \langle \omega, \sigma \rangle \, d\mu$ olur. $\lVert \sigma \rVert$ kütle normu $1$ ile bir sabit arasındadır. $\lVert T \rVert = \lVert \sigma \rVert \mu$ ve $\vec{T} = \sigma / \lVert \sigma \rVert$ alalım.

*Biriciklik.* $\vec{T} \, \lVert T \rVert$ vektör ölçüsü @thm:hcov-vector-riesz gereğince biriciktir. Bu ölçünün, toplam değişimi olan $\mu$'ye göre $\sigma$ yoğunluğu hemen her yerde biriciktir; $\lVert T \rVert$ ve $\vec{T}$ de yukarıdaki gibi $\mu$ ve $\sigma$'dan elde edilir.

*Kütle.* $\langle \omega, \vec{T} \rangle \le \lVert \omega \rVert$ olduğundan $\mathbf{M}_V(T) \le \lVert T \rVert(V)$ olur. Öbür eşitsizlik için $\varepsilon > 0$ ve $c < \lVert T \rVert(V)$ olsun. $\varphi_1, \varphi_2, \dots$, kokütlesi en çok $1$ olan $m$-kovektörlerin kümesinde yoğun olsun. Hemen her $x$ için $\langle \varphi_i, \vec{T}(x) \rangle$ değerlerinin $i$ üzerinden supremumu $\lVert \vec{T}(x) \rVert = 1$ olur. $A_i \subset V$, $\langle \varphi_i, \vec{T}(x) \rangle > 1 - \varepsilon$ koşulunu sağlayan ilk indisin $i$ olduğu $x$'lerin Borel kümesi olsun. Bu kümeler ayrıktır ve $V$'nin hemen hemen tamamını örter. Demek ki öyle bir $N$ ve $i \le N$ için öyle $K_i \subset A_i$ kompakt kümeleri vardır ki $\lVert T \rVert(K_1 \cup \dots \cup K_N) > c$ olur. $K$ bunların birleşimi olsun. $K_i$'lerin, kapanışları kompakt olan ve $\lVert T \rVert \big( \bigcup_i V_i \setminus K \big) < \varepsilon$ koşulunu sağlayan ayrık $V_i \subset V$ açık komşulukları vardır. $V_i$ içinde kompakt destekli ve $K_i$ üzerinde $\chi_i = 1$ olan $0 \le \chi_i \le 1$ pürüzsüz fonksiyonlarını seçelim. $\omega = \sum_i \chi_i \varphi_i$ formunun kokütlesi her noktada en çok $1$'dir ve şu geçerlidir:
$$ \mathbf{M}_V(T) \ge T(\omega) \ge (1 - \varepsilon) \lVert T \rVert(K) - \lVert T \rVert \Big( \bigcup_i V_i \setminus K \Big) > (1 - \varepsilon) c - \varepsilon . $$
$\varepsilon \to 0$ ve $c \to \lVert T \rVert(V)$ limitlerini alalım.
:::

Bir ölçü ve bir alandan oluşan böyle her ikili, @eq:curr-representation gereğince bir akım verir. Yönlendirilmiş bir $M$ yüzeyi için, $T_xM$'nin pozitif bir ortonormal tabanıyla $\tau(x) = u_1 \wedge \dots \wedge u_m$ olsun. O zaman $[\![M]\!](\omega) = \int_M \langle \omega, \tau \rangle \, d\mathcal{H}^m$ olur ve $\tau$ basittir, $\lVert \tau \rVert = 1$ sağlanır. Böylece $\lVert [\![M]\!] \rVert = \mathcal{H}^m \llcorner M$ olur ve kütle alandır. Aynı şekilde $\lVert [\![U]\!] \llcorner u \rVert$, Lebesgue ölçüsünün $|u|$ katıdır.

## Kısıtlama

@eq:curr-representation gösterimi, katsayıları sınırlı Borel fonksiyonları olan formlar için de anlamlıdır. Sınırlı bir $h$ Borel fonksiyonu için şöyle tanımlayalım:
$$ (T \llcorner h)(\omega) = \int_U h \, \langle \omega, \vec{T} \rangle \, d\lVert T \rVert , \qquad T \llcorner A = T \llcorner \mathbf{1}_A . $$
Derecesi $k \le m$ olan pürüzsüz bir $\alpha$ formu için $(T \llcorner \alpha)(\omega) = T(\alpha \wedge \omega)$ olsun. Bunun boyutu $m - k$'dir ve her akım için tanımlıdır. Pürüzsüz bir $h$ fonksiyonu için $h \, d\omega = d(h \omega) - dh \wedge \omega$ olur, dolayısıyla şu geçerlidir:
$$ \partial(T \llcorner h) = (\partial T) \llcorner h - T \llcorner dh . $$ {#eq:curr-product-rule}
@prop:curr-comass-rules önermesinin 4. maddesi gereğince $\mathbf{M}(T \llcorner dh) \le \sup |dh| \, \mathbf{M}(T)$ olur.

::: check chk:curr-currents
1. Pürüzsüz bir $h$ fonksiyonu için $\partial [\![0, 1]\!] \llcorner h$, $\mathbb{R}$ üzerinde hangi akımdır? @eq:curr-product-rule eşitliğini $T = [\![0, 1]\!]$ için kontrol edin.
2. $\mathbb{R}^2$ üzerinde $\omega = \omega_1 \, dx + \omega_2 \, dy$ için $T(\omega) = \omega_1(0)$ olsun. $\mathbf{M}(T)$, $\lVert T \rVert$ ve $\partial T$'yi bulun. $\partial T$'nin kütlesi sonlu mudur?
3. @prop:curr-finite-mass önermesinin son iddiasının ispatı neden $\langle \omega, \vec{T} \rangle = 1$ koşulunu sağlayan bir form almıyor?
:::
