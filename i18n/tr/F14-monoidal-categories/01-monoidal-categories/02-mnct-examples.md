---
title: Tanım ve örnekleri
source: content/F14-monoidal-categories/01-monoidal-categories/02-mnct-examples.md
source_hash: "24d80ae1"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

F6'daki tanımı hatırlıyoruz ve on bir örneği gözden geçiriyoruz. Bunlardan üçü bu ciltte tekrar tekrar karşımıza çıkar: çift modüller, temsiller ve dereceli uzaylar.

## Tanım

Bir monoidal kategori (@def:mcc-monoidal), bir $\mathcal{C}$ kategorisi ile birlikte bir $\otimes \colon \mathcal{C} \times \mathcal{C} \to \mathcal{C}$ funktörü, bir $I$ birim nesnesi ve şu doğal izomorfizmalardır:
$$ \alpha_{A, B, C} \colon (A \otimes B) \otimes C \to A \otimes (B \otimes C) , \qquad \lambda_A \colon I \otimes A \to A , \qquad \rho_A \colon A \otimes I \to A . $$
$\alpha$ birleştiricisi ile $\lambda$ ve $\rho$ birim dönüşümleri iki denklemi sağlar. @eq:mcc-pentagon beşgeni, $((A \otimes B) \otimes C) \otimes D$ nesnesinden $A \otimes (B \otimes (C \otimes D))$ nesnesine giden iki yolu karşılaştırır. @eq:mcc-triangle üçgeni şunu söyler:
$$ (1_A \otimes \lambda_B) \circ \alpha_{A, I, B} = \rho_A \otimes 1_B . $$

$A$'nın birim morfizması için $1_A$, nesne belli olduğunda da $1$ yazarız. Çoğu zaman bütün $(\mathcal{C}, \otimes, I, \alpha, \lambda, \rho)$ listesi için $\mathcal{C}$ yazarız. $\otimes$'in bir funktör olması, $1_A \otimes 1_B = 1_{A \otimes B}$ olması ve şu eşitliğin sağlanması demektir:
$$ (f' \circ f) \otimes (g' \circ g) = (f' \otimes g') \circ (f \otimes g) . $$ {#eq:mnct-interchange}
Bu, *yer değiştirme yasası*dır. İki yerde birim morfizma alınınca $f \otimes g = (f \otimes 1) \circ (1 \otimes g) = (1 \otimes g) \circ (f \otimes 1)$ verir.

## On bir örnek

Tabloda ilk on örnek, uzayı ya da grubu üreten elemanlar üzerindeki dönüşümlerle birlikte yer alıyor.

| Kategori | Çarpım | Birim | $\alpha$ | $\lambda$ ve $\rho$ |
| --- | --- | --- | --- | --- |
| kümeler | $X \times Y$ | $\{\ast\}$ | $((x, y), z) \mapsto (x, (y, z))$ | $(\ast, x) \mapsto x$, $(x, \ast) \mapsto x$ |
| kümeler | $X + Y$ | $\varnothing$ | etiketleri taşır, bkz. @ex:mnct-union | etiketi kaldırır |
| $K$-uzayları | $V \otimes W$ | $K$ | $(u \otimes v) \otimes w \mapsto u \otimes (v \otimes w)$ | $c \otimes v \mapsto cv$, $v \otimes c \mapsto cv$ |
| $R$-modülleri, $R$ değişmeli | $M \otimes_R N$ | $R$ | aynısı | aynısı |
| $(R, R)$-çift modülleri | $M \otimes_R N$ | $R$ | aynısı | $r \otimes m \mapsto rm$, $m \otimes r \mapsto mr$ |
| $\mathcal{C} \to \mathcal{C}$ funktörleri | $F \circ G$ | $1_{\mathcal{C}}$ | birim morfizma | birim morfizmalar |
| $G$'nin temsilleri | $V \otimes W$ | $K$ | $K$-uzaylarındaki gibi | $K$-uzaylarındaki gibi |
| $G$-dereceli uzaylar | $V \otimes W$ | $1$ derecesinde $K$ | $K$-uzaylarındaki gibi | $K$-uzaylarındaki gibi |
| matrisler | $m \cdot n$ | $1$ | birim morfizma | birim morfizmalar |
| bağıntılar | $X \times Y$ | $\{\ast\}$ | kümeler için $\alpha$'nın grafiği | kümeler için $\lambda$, $\rho$ grafikleri |

On birincisi küçüktür. Her $M$ monoidi bir monoidal kategoridir: nesneleri $M$'nin elemanlarıdır, çarpımı $M$'nin çarpımıdır ve morfizmaları yalnızca birim morfizmalardır. $\alpha$, $\lambda$ ve $\rho$'nun birim morfizma olduğu bir monoidal kategoriye katı denir.

F6; kümeler, uzaylar, funktörler ve matrisler içeren satırları kontrol eder (@sec:mcc-monoidal). Biz diğerlerine bakıyoruz.

::: example ex:mnct-union (Ayrık birleşimin birim dönüşümleri)
$X + Y$, $x \in X$ olmak üzere $(0, x)$ ikililerinin ve $y \in Y$ olmak üzere $(1, y)$ ikililerinin kümesi olsun. $(X + Y) + Z \to X + (Y + Z)$ birleştiricisi şudur:
$$ (0, (0, x)) \mapsto (0, x) , \qquad (0, (1, y)) \mapsto (1, (0, y)) , \qquad (1, z) \mapsto (1, (1, z)) . $$
Birim boş kümedir. $\varnothing + X$ kümesinin yalnızca $(1, x)$ elemanları vardır ve $\lambda_X(1, x) = x$. $X + \varnothing$ kümesinin elemanları $(0, x)$ biçimindedir ve $\rho_X(0, x) = x$. Üçgen için $(X + \varnothing) + Y$ kümesinin elemanlarını izleriz. Önce $\alpha$, sonra $1_X + \lambda_Y$ altında
$$ (0, (0, x)) \mapsto (0, x) \mapsto (0, x) , \qquad (1, y) \mapsto (1, (1, y)) \mapsto (1, y) , $$
elde edilir ve $\rho_X + 1_Y$ aynı değerleri alır. Beşgende her iki yol da dört kümeden birinin bir elemanını, $X + (Y + (Z + T))$ kümesinin etiketlerini taşıyan aynı elemana gönderir.
:::

*Çift modüller.* $R$ bir halka olsun. $M$ ve $N$ $(R, R)$-çift modülleri için $M \otimes_R N$ grubu, $r(m \otimes n)s = rm \otimes ns$ ile bir çift modüldür (@prop:tnsm-bimodule). Birleştiriciyi tanımlamak için $p \in P$ elemanını sabit tutalım. $(m, n) \mapsto m \otimes (n \otimes p)$ dönüşümü $m$'ye göre ve $n$'ye göre toplamsaldır, $(mr, n)$ ile $(m, rn)$ ikililerini de aynı elemana gönderir. Böylece bir $M \otimes_R N \to M \otimes_R (N \otimes_R P)$ homomorfizması verir (@thm:tnsm-universal). Bu homomorfizma $p$'ye göre toplamsaldır ve $t = m \otimes n$ için $(t r, p)$ ile $(t, rp)$ ikililerini aynı elemana götürür, çünkü $nr \otimes p = n \otimes rp$. Aynı teorem gereğince $(M \otimes_R N) \otimes_R P$ üzerinde $\alpha$'yı elde ederiz. Tersi de aynı biçimde kurulur. $\alpha$ dönüşümü bir çift modül dönüşümüdür, çünkü $r$ yalnızca $m$ üzerinde, $s$ yalnızca $p$ üzerinde etki eder. Doğaldır: $M$, $N$ ve $P$ üzerindeki $f$, $g$ ve $h$ morfizmaları için karenin her iki yolu da $(m \otimes n) \otimes p$ elemanını $f(m) \otimes (g(n) \otimes h(p))$ elemanına gönderir. Beşgeni ve üçgeni $(m \otimes r) \otimes n$ gibi elemanlar üzerinde kontrol etmek yeterlidir ve orada üçgen $m \otimes rn = mr \otimes n$ biçimini alır. Değişmeli bir $R$ halkası için her $R$-modül, $mr = rm$ ile bir çift modüldür, dolayısıyla bu, $R$-modüllerinin satırını da kapsar.

*Bağıntılar.* $\mathsf{Rel}$ kategorisinin nesneleri kümelerdir ve bir $X \to Y$ morfizması bir $S \subseteq X \times Y$ alt kümesidir. $S \subseteq X \times Y$ ile $T \subseteq Y \times Z$ bağıntılarının bileşkesi, en az bir $y$ için $(x, y) \in S$ ve $(y, z) \in T$ koşulunu sağlayan $(x, z)$ ikililerinin kümesidir. Bir dönüşüm, grafiği yoluyla bir bağıntıdır. $S \subseteq X \times Y$ ve $S' \subseteq X' \times Y'$ için $S \otimes S'$, $(x, y) \in S$ ve $(x', y') \in S'$ koşullarını sağlayan $((x, x'), (y, y'))$ ikililerinin kümesi olsun. Yer değiştirme yasası geçerlidir, çünkü iki ara eleman $y$ ve $y'$, bir ara eleman $(y, y')$ ile aynı şeydir. Kümeler için $\alpha$, $\lambda$ ve $\rho$'nun grafikleri bütün bağıntılar için doğaldır, çünkü bir karenin her iki yolu da aynı bileşenleri karşılaştırır. Beşgen ve üçgen, dönüşümlerin grafikleri arasındaki eşitliklerdir ve orada geçerlidirler.

## Temsiller

Temsilleri A8'den hatırlıyoruz, ama grubun sonsuz olmasına izin veriyoruz.

::: definition def:mnct-rep (Temsiller kategorisi)
$G$ bir grup ve $K$ bir cisim olsun. $\operatorname{Rep}_K(G)$ kategorisinin nesneleri, $G$'nin $K$ üzerindeki sonlu boyutlu temsilleridir. Bir $f \colon V \to W$ morfizması, bütün $g \in G$ ve $v \in V$ için $f(gv) = g f(v)$ koşulunu sağlayan bir doğrusal dönüşümdür. $V \otimes W$ çarpımı, uzayların tensör çarpımıdır ve etki şudur:
$$ g(v \otimes w) = gv \otimes gw , $$
birim nesne ise bütün $g \in G$ ve $c \in K$ için $gc = c$ olan $K$'dir. $\alpha$, $\lambda$ ve $\rho$ dönüşümleri vektör uzaylarınınkilerdir.
:::

$f$ ve $f'$ morfizma ise $f \otimes f'$ de bir morfizmadır, çünkü $(f \otimes f')(gv \otimes gw) = g f(v) \otimes g f'(w)$. $\alpha$, $\lambda$ ve $\rho$ dönüşümleri $G$ ile değişmeli olmalıdır. $\alpha$ için her iki yol da $gu \otimes (gv \otimes gw)$ verir. $\lambda$ için $\lambda(gc \otimes gv) = c \cdot gv = g(cv)$ olur. Beşgen ve üçgen geçerlidir, çünkü vektör uzayları için geçerlidirler. Bu argüman, nesnelere yapı eklediğimiz her seferde işe yarar: dönüşümler yapıya saygı gösteriyorsa denklemler kendiliğinden gelir.

## Dereceli uzaylar

::: definition def:mnct-graded (Dereceli vektör uzayları)
$G$, etkisiz elemanı $1$ olan bir grup olsun. Bir $G$-dereceli vektör uzayı, her $a \in G$ için bir tane olmak üzere $V_a$ alt uzayları verilmiş ve $V = \bigoplus_{a \in G} V_a$ koşulunu sağlayan bir $V$ vektör uzayıdır. $V_a$'nın elemanlarının derecesi $a$'dır. Bir $f \colon V \to W$ morfizması, bütün $a$ için $f(V_a) \subseteq W_a$ koşulunu sağlayan bir doğrusal dönüşümdür. Bu kategori $\mathsf{Vect}_K(G)$ ile gösterilir. Şu çarpımla monoidaldir:
$$ (V \otimes W)_c = \bigoplus_{ab = c} V_a \otimes W_b , $$
burada toplam $ab = c$ olan bütün $(a, b)$ ikilileri üzerindendir, birim nesne $1$ derecesindeki $K$'dir ve $\alpha$, $\lambda$ ve $\rho$ dönüşümleri vektör uzaylarınınkilerdir.
:::

Dereceleri $a$, $b$ ve $c$ olan $u$, $v$ ve $w$ için $(u \otimes v) \otimes w$ ve $u \otimes (v \otimes w)$ vektörlerinin dereceleri $(ab)c$ ve $a(bc)$'dir ve bunlar eşittir. Yani $\alpha$ bir morfizmadır, çünkü $G$'nin çarpımı birleşmelidir.

$K_a$, $a$ derecesinde $K$ cismi, diğer bütün derecelerde $0$ olsun. $c \otimes d \mapsto cd$ dönüşümü bir $K_a \otimes K_b \to K_{ab}$ izomorfizmasıdır. Yani $K_a$ nesneleri grubun elemanları gibi çarpılır. Her dereceli uzay böyle nesnelerin bir direkt toplamıdır.

::: example ex:mnct-basis (İki terimli bir vektör üzerinde birleştirici)
$U$, $V$ ve $W$ uzaylarının tabanları $e_1, e_2$ ve $f_1, f_2$ ve $g_1, g_2$ olsun. Birleştirici, $(e_i \otimes f_j) \otimes g_k$ taban vektörünü $e_i \otimes (f_j \otimes g_k)$ vektörüne gönderir. Doğrusallık gereğince
$$ (e_1 \otimes f_2 + 2 e_2 \otimes f_1) \otimes g_1 \mapsto e_1 \otimes (f_2 \otimes g_1) + 2 e_2 \otimes (f_1 \otimes g_1) . $$
Soldaki ilk çarpan $u \otimes v$ biçiminde değildir, bu yüzden parantezleri taşımadan önce vektörü bir toplam olarak yazarız. Şimdi $x$, dördüncü bir uzayın bir vektörü olsun. Beşgenin kısa yolu $((e_1 \otimes f_2) \otimes g_1) \otimes x$ vektörünü önce $(e_1 \otimes f_2) \otimes (g_1 \otimes x)$ vektörüne, sonra $e_1 \otimes (f_2 \otimes (g_1 \otimes x))$ vektörüne gönderir. Uzun yol $(e_1 \otimes (f_2 \otimes g_1)) \otimes x$ ve $e_1 \otimes ((f_2 \otimes g_1) \otimes x)$ vektörlerine uğrar ve aynı vektörde biter.
:::

@fig:mnct-examples örnekleri bir haritaya yerleştiriyor. Funktörlerin çarpımlara hangi anlamda saygı gösterdiği, @sec:mnct-functors kısmının sorusudur.

::: figure fig:mnct-examples {fig=f14-mnct-examples width=0.95}
Sekiz örnek ve aralarındaki funktörler. Düz çizgili bir ok, çarpımı bir izomorfizma farkıyla korur. Kesikli okun yalnızca $U(V) \times U(W)$ kümesinden $U(V \otimes W)$ kümesine giden $(v, w) \mapsto v \otimes w$ dönüşümü vardır. Kümelerden uzaylara giden funktör, bir kümeyi tabanı bu küme olan uzaya gönderir; bağıntılara giden funktör ise bir dönüşümü grafiğine gönderir. Bir $M$ çift modülü, sol $R$-modüllerinden kendilerine giden $M \otimes_R -$ funktörünü verir.
:::

## Doğrusal monoidal kategoriler

Birçok örnekte morfizmaları toplayabilir ve bir cismin sayılarıyla çarpabiliriz.

::: definition def:mnct-linear (Doğrusal monoidal kategori)
$K$ bir cisim olsun. Her $\operatorname{Hom}(A, B)$ kümesi $K$ üzerinde bir vektör uzayı ve bileşke çift doğrusal ise kategoriye $K$-doğrusal denir. $K$-doğrusal olan ve $\otimes$'in morfizmalar üzerinde çift doğrusal olduğu bir $\mathcal{C}$ monoidal kategorisine $K$ üzerinde bir **doğrusal monoidal kategori** (linear monoidal category) denir; bu çift doğrusallık şudur:
$$ (cf + f') \otimes g = c (f \otimes g) + f' \otimes g , \qquad f \otimes (cg + g') = c (f \otimes g) + f \otimes g' $$
burada $c \in K$ ile $f, f' \colon A \to B$ ve $g, g' \colon C \to D$ morfizmaları keyfîdir.
:::

Vektör uzayları, temsiller, dereceli uzaylar ve matrisler doğrusal monoidal kategorilerdir. $K$-doğrusal bir kategori ön toplamsaldır (@def:abc-preadditive). $\otimes$ üzerindeki koşul ikinci bir koşuldur: karmaşık vektör uzayları $V \oplus W$ çarpımıyla monoidal ve $\mathbb{C}$-doğrusal bir kategori oluşturur, ama $g \neq 0$ için $2f \oplus g \neq 2 (f \oplus g)$ olur.

::: check chk:mnct-examples
1. $\mathsf{Rel}$ içinde birim $I = \{\ast\}$'dır. $I \to I$ morfizmalarını listeleyin ve bileşkelerini alın.
2. $G = \mathbb{Z}/2$ olsun ve $V$'nin boyutu $0$ derecesinde $2$, $1$ derecesinde $1$ olsun. $V \otimes V$'nin iki parçasının boyutlarını bulun.
3. $V$, $G$'nin $\operatorname{Rep}_K(G)$ içinde $1$ boyutlu bir temsili olsun. O zaman bir $\chi \colon G \to K^\times$ homomorfizması için $gv = \chi(g) v$ olur. $W$'nin boyutu $1$ ve homomorfizması $\psi$ ise $V \otimes W$'ye hangi homomorfizma karşılık gelir?
:::
