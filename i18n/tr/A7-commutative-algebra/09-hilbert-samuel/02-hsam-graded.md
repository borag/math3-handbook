---
title: "Dereceli halkalar ve modüller"
source: content/A7-commutative-algebra/09-hilbert-samuel/02-hsam-graded.md
source_hash: "b3ba64bc"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir polinom, derecesi $0, 1, 2, \dots$ olan parçalarının toplamıdır ve çarpma altında dereceler toplanır. Bu iki olgu bir derecelendirmenin tanımıdır.

::: definition def:hsam-graded-ring (Dereceli halka)
$S_0, S_1, S_2, \dots$ toplamsal alt grupları olan ve $S = \bigoplus_{n \ge 0} S_n$ ile her $m, n \ge 0$ için $S_m S_n \subseteq S_{m + n}$ koşullarını sağlayan bir $S$ halkasına **dereceli halka** (graded ring) denir. $S_n$'nin elemanları $n$. dereceden homojendir. $S$'nin her elemanı, $S_1$'in elemanlarının katsayıları $S_0$'da olan bir polinomu olduğunda $S$ halkası $1$. derecede üretilir.
:::

::: lean def:hsam-graded-ring
:::

$1$ birimi $S_0$'dadır. Bunu görmek için $e_i \in S_i$ olmak üzere $1 = \sum_i e_i$ yazın. $s \in S_n$ için $s = \sum_i s e_i$ eşitliğinde $n$ dereceli parçaları karşılaştırmak $s = se_0$ verir. Demek ki $e_0$, $S$'nin bir birim elemanıdır ve $e_0 = 1$ olur. O hâlde $S_0$ bir halkadır, $S$ bir $S_0$-cebiridir ve her $S_n$ bir $S_0$-modülüdür. $S_+ = \bigoplus_{n \ge 1} S_n$ kümesi, $S/S_+ \cong S_0$ olan bir idealdir.

Herhangi bir $A$ halkası üzerindeki $A[x_1, \dots, x_r]$ polinom halkası, $S_0 = A$ olmak üzere dereceye göre derecelidir ve $1$. derecede üretilir. @fig:hsam-graded iki değişken için parçaları gösterir.

::: figure fig:hsam-graded {fig=a7-hsam-graded width=0.5}
Bir ızgaranın $(a, b)$ noktaları olarak $k[x, y]$'nin $x^a y^b$ tek terimlileri. $n$ dereceli parça, $n + 1$ noktası olan $a + b = n$ köşegenidir.
:::

::: definition def:hsam-graded-module (Dereceli modül)
$S$ bir dereceli halka olsun. $M_0, M_1, \dots$ toplamsal alt grupları olan ve $M = \bigoplus_{n \ge 0} M_n$ ile her $m, n \ge 0$ için $S_m M_n \subseteq M_{m + n}$ koşullarını sağlayan bir $S$-modülü $M$'ye, $S$ üzerinde bir **dereceli modül** (graded module) denir. $N = \bigoplus_n (N \cap M_n)$ olduğunda $N$ alt modülü derecelidir.
:::

::: lean def:hsam-graded-module
:::

Her $M_n$ bir $S_0$-modülüdür. Dereceli bir $N$ alt modülü için $M/N$ bölüm modülü, parçaları $M_n/(N \cap M_n)$ olmak üzere derecelidir. Sıfırdan farklı bir $x \in S_1$, $M_n$'yi $M_{n + 1}$'e gönderen bir $M \to M$ dönüşümü verir; bunun çekirdeği ve görüntüsü dereceli alt modüllerdir.

::: definition def:hsam-homogeneous (Homojen ideal)
Bir $S$ dereceli halkasının, elemanlarının her birinin homojen parçalarını içeren, yani $I = \bigoplus_n (I \cap S_n)$ olan bir $I$ idealine **homojen ideal** (homogeneous ideal) denir.
:::

::: lean def:hsam-homogeneous
:::

Bir ideal ancak ve ancak homojen elemanlarla üretiliyorsa homojendir. $I$ homojen ise herhangi üreteçlerin parçaları onu üretir. Tersine, homojen $f_i$ elemanları $I$'yı üretsin ve $g = \sum_i h_i f_i$ olsun. $g$'nin $n$ dereceli parçası $\sum_i h_i' f_i$'dir; burada $h_i'$, $h_i$'nin $n - \deg f_i$ dereceli parçasıdır. Demek ki bu parça $I$ içindedir.

Böylece $(xz - y^2)$ ve $(x^2, xy)$ homojendir, $(y^2 - x^3)$ ise değildir. Homojen bir ideale göre $S/I$ bölüm halkası bir dereceli halkadır ve @sec:hsam-opening kısmındaki koni halkası bunlardan biridir.

::: proposition prop:hsam-graded-noetherian (Dereceli Noether halkaları)
$S$ bir dereceli halka olsun.

1. $S$ ancak ve ancak $S_0$ Noether halkası ise ve $S$, $S_0$-cebiri olarak sonlu sayıda elemanla üretiliyorsa Noether halkasıdır.
2. $S$ Noether halkası ve $M$ sonlu üreteçli bir dereceli $S$-modülü ise her $M_n$ sonlu üreteçli bir $S_0$-modülüdür.
:::

::: proof
1. Koşul sağlanıyorsa $S$, A4, @cor:noeth-polynomials gereğince Noether halkası olan bir $S_0[T_1, \dots, T_r]$ polinom halkasının bir bölüm halkasıdır. Tersine, $S$ Noether halkası olsun. O zaman $S_0 \cong S/S_+$ Noether halkasıdır. $S_+$ ideali sonlu üreteçlidir ve dereceleri $c_1, \dots, c_r \ge 1$ olan homojen $s_1, \dots, s_r$ elemanlarıyla üretilir. $n$ üzerinde tümevarımla $S_n \subseteq S_0[s_1, \dots, s_r]$ olduğunu gösteririz. $n = 0$ için bu doğrudur. $n \ge 1$ için $s \in S_n$'yi $\sum_i h_i s_i$ olarak yazın. $n$ dereceli parçaları alarak $h_i \in S_{n - c_i}$ olduğunu ve $c_i > n$ ise $h_i = 0$ olduğunu varsayabiliriz. Tümevarım gereğince her $h_i$, $S_0[s_1, \dots, s_r]$ içindedir, $s$ de öyledir.
2. $s_1, \dots, s_r$'yi 1. maddedeki gibi, $M$'nin homojen üreteçlerini de $u_1, \dots, u_l$ olarak alın. O zaman $M_n$, $S_0$ üzerinde toplam derecesi $n$ olan $s_1^{a_1} \cdots s_r^{a_r} u_j$ çarpımlarıyla üretilir. Her $c_i \ge 1$ olduğundan bunların sayısı sonludur.
:::

::: lean prop:hsam-graded-noetherian
:::

## İlişkili dereceli halka

$k[x, y]_{(x, y)}/(y^2 - x^3)$ gibi bir yerel halkanın yararlı bir derecelendirmesi yoktur, çünkü denklemi homojen değildir. Ama bir idealin kuvvetleri halkayı süzer ve filtrasyonun katmanları bir dereceli halka oluşturur.

::: definition def:hsam-associated-graded (İlişkili dereceli halka)
$I$, bir $A$ halkasının bir ideali olsun. $I^0 = A$ olmak üzere $I$'nın **ilişkili dereceli halka**sı (associated graded ring), $a \in I^m$ ve $b \in I^n$ için şudur:
$$ \operatorname{gr}_I(A) = \bigoplus_{n \ge 0} I^n/I^{n + 1}, \qquad (a + I^{m + 1})(b + I^{n + 1}) = ab + I^{m + n + 1} $$
Bir $A$-modülü $M$ için $\operatorname{gr}_I(M) = \bigoplus_{n \ge 0} I^nM/I^{n + 1}M$ koyun; bu, aynı kuralla $\operatorname{gr}_I(A)$ üzerinde bir dereceli modüldür.
:::

::: lean def:hsam-associated-graded
:::

Çarpım iyi tanımlıdır. $a$, $I^{m + 1}$'in bir elemanı kadar değişirse $ab$, $I^{m + n + 1}$'in bir elemanı kadar değişir; aynısı $b$ için de geçerlidir.

::: lemma lem:hsam-associated-graded (İlişkili dereceli halkanın sonluluğu)
$A$ bir Noether halkası, $I = (a_1, \dots, a_r)$ bir ideal ve $M$ sonlu üreteçli bir $A$-modülü olsun. O zaman $a_1, \dots, a_r$'nin $I/I^2$ içindeki sınıfları $\operatorname{gr}_I(A)$'yı $A/I$ üzerinde bir cebir olarak üretir. Demek ki $\operatorname{gr}_I(A)$ Noether halkasıdır ve $1$. derecede üretilir. $\operatorname{gr}_I(M)$ modülü onun üzerinde sonlu üreteçlidir.
:::

::: proof
$I^n$ ideali, $a_1, \dots, a_r$'nin derecesi $n$ olan tek terimlileriyle üretilir, dolayısıyla bunların sınıfları $I^n/I^{n + 1}$'i $A/I$ üzerinde üretir. Bu sınıflar, $a_i$'lerin $I/I^2$ içindeki sınıflarının çarpımlarıdır. $A/I$ Noether halkası olduğundan şimdi @prop:hsam-graded-noetherian önermesinin 1. maddesi uygulanır. $I^nM/I^{n + 1}M$ parçası, $I^n/I^{n + 1}$ ile $M/IM$'nin çarpımıdır. Demek ki $M$'nin üreteçlerinin $M/IM$ içindeki sınıfları $\operatorname{gr}_I(M)$'yi üretir.
:::

::: lean lem:hsam-associated-graded
:::

## Teğet koni

$R = k[x_1, \dots, x_r]_{(x_1, \dots, x_r)}$ ve maksimal ideali $\mathfrak{M}$ olsun. Sıfırdan farklı bir polinomun mertebesi, terimlerinin en küçük derecesidir; en düşük dereceli formu ise o dereceden terimlerinin toplamıdır. Bir çarpımın en düşük dereceli formu, çarpanların en düşük dereceli formlarının çarpımıdır, çünkü $k[x_1, \dots, x_r]$ bir tamlık bölgesidir. $u(0) \ne 0$ olan bir $g = p/u$ kesri için $\operatorname{ord}(g) = \operatorname{ord}(p)$ koyun ve en düşük dereceli formunu, $p$'ninkinin $u(0)$'a bölünmüşü olarak alın. Bu, kesre bağlı değildir. Çünkü $p/u = p'/u'$ ise $pu' = p'u$ olur ve $p$'nin $p_0$ ile $p'$'nün $p_0'$ en düşük dereceli formları $u'(0)p_0 = u(0)p_0'$ eşitliğini sağlar. $\mathfrak{M}^n$ ideali, $0$'dan ve mertebesi en az $n$ olan elemanlardan oluşur. $\mathfrak{M}^n$'nin bir elemanını, mertebesi $n$ ise en düşük dereceli formuna, değilse $0$'a gönderin. Bu dönüşüm toplamsaldır, çekirdeği $\mathfrak{M}^{n + 1}$'dir ve görüntüsü derecesi $n$ olan formların uzayıdır. En düşük dereceli formlar çarpılır, dolayısıyla bu dönüşümler birlikte çarpımlara uyar ve şu elde edilir:
$$ \operatorname{gr}_{\mathfrak{M}}(R) \cong k[x_1, \dots, x_r] . $$ {#eq:hsam-gr-regular}

::: lemma lem:hsam-lowest-form (Bir hiperyüzeyin en düşük dereceli formu)
$f \in k[x_1, \dots, x_r]$ sıfırdan farklı ve $f(0) = 0$ olsun; $f_s$, onun derecesi $s \ge 1$ olan en düşük dereceli formu, $A = R/(f)$ ve maksimal ideali $\mathfrak{m}$ olsun. O zaman $\operatorname{gr}_{\mathfrak{m}}(A) \cong k[x_1, \dots, x_r]/(f_s)$ olur.
:::

::: proof
$\mathfrak{M}^n/\mathfrak{M}^{n + 1} \to \mathfrak{m}^n/\mathfrak{m}^{n + 1}$ dönüşümü örtendir. Çekirdeği, $\mathfrak{M}^n \cap (fR + \mathfrak{M}^{n + 1})$'in elemanlarının sınıflarından, dolayısıyla mertebesi en az $n$ olan $fh$ çarpımlarının sınıflarından oluşur. @eq:hsam-gr-regular gereğince böyle bir $fh$'nin sınıfı ya sıfırdır ya da $f_s$ ile $h$'nin en düşük dereceli formunun çarpımıdır. Tersine, $p$ derecesi $n - s$ olan bir form olmak üzere her $f_s p$, $fp$'nin sınıfıdır. Demek ki çekirdek, $(f_s)$'nin $n$ dereceli parçasıdır.
:::

::: lean lem:hsam-lowest-form
:::

$y^2 = x^2 + x^3$ düğümünün en düşük dereceli formu $y^2 - x^2$, $y^2 = x^3$ sivri noktasınınki ise $y^2$'dir. $f_s = 0$ eğrisi, orijindeki teğet konidir; @fig:hsam-tangent-cone içinde çizilmiştir. $2 \ne 0$ olan bir cisim üzerinde düğüm için bu, iki $y = \pm x$ teğetinden oluşur. Sivri nokta için iki kez sayılan $y = 0$ doğrusudur ve $A$ bir tamlık bölgesi olduğu hâlde $\operatorname{gr}_{\mathfrak{m}}(A) \cong k[x, y]/(y^2)$ halkasının nilpotent elemanları vardır. $xz = y^2$ konisi için denklem kendi en düşük dereceli formudur.

Aynısı her koni için geçerlidir. Sıradaki lemma, tepe noktasındaki yerel halkanın dereceli halkayı hatırladığını söyler.

::: lemma lem:hsam-vertex (Bir koninin tepe noktası)
$S$, $S_0 = k$ bir cisim olan ve $S_1$'in sonlu sayıda elemanıyla üretilen bir dereceli halka olsun. O zaman $S_+$ bir maksimal idealdir. Maksimal ideali $\mathfrak{m}$ olan $A = S_{S_+}$ için, her $n \ge 0$ için $A/\mathfrak{m}^n \cong S/S_+^n$ ve $\operatorname{gr}_{\mathfrak{m}}(A) \cong S$ olur.
:::

::: proof
$S/S_+ \cong k$ olduğundan $S_+$ ideali maksimaldir. $S_+$'nın dışındaki bir $s \in S$ elemanı, sıfırdan farklı bir $b \in k$ ve $s' \in S_+$ ile $b + s'$ biçimindedir. $s'$'nün $S/S_+^n$ içindeki sınıfı nilpotenttir, dolayısıyla $s$'nin sınıfı orada tersinirdir. Demek ki $S_+$'da yerelleştirme $S/S_+^n$'yi değiştirmez. Yerelleştirme bölüm almayla değişmelidir (@prop:lclz-operations), dolayısıyla $A/\mathfrak{m}^n \cong S/S_+^n$ ve ayrıca $\mathfrak{m}^n/\mathfrak{m}^{n + 1} \cong S_+^n/S_+^{n + 1}$ olur. $S_1$, $S$'yi $k$ üzerinde ürettiğinden $S_+^n = \bigoplus_{i \ge n} S_i$ olur. Demek ki $n$. katman, $S$'nin çarpımıyla birlikte $S_n$'dir.
:::

::: lean lem:hsam-vertex
:::

::: figure fig:hsam-tangent-cone {fig=a7-hsam-tangent-cone width=0.85}
Solda $y^2 = x^2 + x^3$ düğümü ve onun teğet konisi $y^2 = x^2$, yani iki doğru. Sağda $y^2 = x^3$ sivri noktası ve onun teğet konisi $y^2 = 0$, yani çift katlı bir doğru.
:::

Birkaç üreteci olan bir ideal için bunların en düşük dereceli formları yetmez. $k[x, y]_{(x, y)}$'nin $(x, x + y^2)$ ideali $(x, y^2)$'ye eşittir ve bölüm halkasının ilişkili dereceli halkası $k[x, y]/(x, y^2)$'dir. Ama verilen iki üretecin her ikisinin de en düşük dereceli formu $x$'tir.

::: check chk:hsam-graded
1. $(x + y^2, y^2)$, $k[x, y]$'nin bir homojen ideali midir? $(x + y^2)$ öyle midir?
2. Bir $p$ asal sayısı için $\operatorname{gr}_{(p)}(\mathbb{Z})$'yi betimleyin.
3. $y = x^2$'nin ve $x^2 y = x^4 + y^4$'ün orijindeki teğet konisini bulun.
:::
