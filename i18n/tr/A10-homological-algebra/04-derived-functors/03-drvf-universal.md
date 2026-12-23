---
title: "Evrensel delta funktörleri"
source: content/A10-homological-algebra/04-derived-functors/03-drvf-universal.md
source_hash: "968150ec"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Uzun tam dizisi olan teoriler

@sec:drvf-opening kısmındaki $T^1(A)$ grubu bir formülden, değişmezlerin $R^1$'i ise bir injektif çözülümden gelir. İkisi de yitirilen elemanları alır. Onları karşılaştırmak için ortak yönlerini kullanırız: bir uzun tam dizi.

::: definition def:drvf-delta-functor (Delta funktörü) {lean="none: Mathlib has no delta functors and their universality"}
$\mathcal{A}$'dan $\mathcal{B}$'ye bir $T$ **delta funktörü** (delta functor), $i \geq 0$ için $T^i\colon \mathcal{A} \to \mathcal{B}$ toplamsal funktörlerinden ve her $i$ ile her $0 \to A \to B \to C \to 0$ kısa tam dizisi için bir $\delta\colon T^i(C) \to T^{i+1}(A)$ morfizmasından oluşur; şunlar sağlanır:

1. $0 \to T^0(A) \to T^0(B) \to T^0(C) \xrightarrow{\delta} T^1(A) \to T^1(B) \to \cdots$ dizisi tamdır;
2. kısa tam dizilerin her morfizması için $\delta$'lı kareler değişmelidir.

Delta funktörlerinin bir $T \to S$ morfizması, her $\delta$ ile değişmeli olan bir $f^i\colon T^i \to S^i$ doğal dönüşümler ailesidir. Her $S$ delta funktörü için her $T^0 \to S^0$ doğal dönüşümü tek bir $T \to S$ morfizmasına genişliyorsa $T$ delta funktörüne *evrensel* denir.
:::

Demek ki $T^0$ soldan tamdır. İki evrensel delta funktörünün $T^0$ funktörleri izomorf ise kendileri de, verilen izomorfizmayı genişleten tek bir izomorfizmayla, izomorftur. @thm:drvf-long-exact gereğince $R^iF$ funktörleri bir delta funktörü oluşturur. Bunun evrensel olduğunu görmek istiyoruz ve başka delta funktörleri için bir test istiyoruz.

::: definition def:drvf-effaceable (Silinebilir funktör) {lean="none: the definition uses delta functors and their universality, which Mathlib does not have"}
Her $A$ nesnesi için $T(u) = 0$ olan bir $u\colon A \to B$ monosu varsa $T\colon \mathcal{A} \to \mathcal{B}$ toplamsal funktörüne **silinebilir funktör** (effaceable functor) denir.
:::

Sözcük, $T(A)$'nın her elemanının daha büyük bir nesnede silindiğini söyler. Her $I$ injektif nesnesi için $T(I) = 0$ ise ve $\mathcal{A}$'da yeterince injektif nesne varsa $T$ silinebilirdir. Demek ki $i > 0$ olan her $R^iF$ silinebilirdir.

::: theorem thm:drvf-universal (Silinebilir delta funktörleri evrenseldir) {lean="none: the statement uses delta functors and their universality, which Mathlib does not have"}
$T$, $\mathcal{A}$'dan $\mathcal{B}$'ye bir delta funktörü olsun. Her $i > 0$ için $T^i$ silinebilir ise $T$ evrenseldir.
:::

::: proof
$S$ bir delta funktörü olsun ve $i$ derecesine kadar (o da içinde) $\delta$ ile değişmeli olan $f^0, \dots, f^i$ doğal dönüşümlerinin verildiğini varsayın. Bunları sürdüren tek bir $f^{i+1}$ olduğunu gösteriyoruz.

*Tanım.* $u\colon A \to B$, $T^{i+1}(u) = 0$ olan bir mono ve $C$ onun koçekirdeği olsun. Şu diyagramın satırları tamdır:
$$ \begin{array}{ccccccc} T^i(B) & \to & T^i(C) & \xrightarrow{\delta_u} & T^{i+1}(A) & \to & 0 \\ \downarrow f^i & & \downarrow f^i & & & & \\ S^i(B) & \to & S^i(C) & \xrightarrow{\delta_u} & S^{i+1}(A) & & \end{array} $$
$T^i(B) \to T^i(C) \to S^i(C) \to S^{i+1}(A)$ bileşkesi $0$'dır. Demek ki $g_u \delta_u = \delta_u f^i$ olan tek bir $g_u\colon T^{i+1}(A) \to S^{i+1}(A)$ vardır. @fig:drvf-universal içindeki resmin gösterdiği gibi, $f^{i+1}$'in $A$'daki mümkün olan biricik değeri budur.

*Doğallık.* $a\colon A \to A'$ verilsin; $u\colon A \to B$ ve $u'\colon A' \to B'$, $T^{i+1}(u) = 0$ ve $T^{i+1}(u') = 0$ olan monolar olsun. $w = (u, u'a)\colon A \to B \oplus B'$ olsun. O zaman $w$ monodur ve $T^{i+1}(w) = 0$'dır. $B \oplus B' \to B$ izdüşümü, $w$'nin kısa tam dizisinden $u$'nunkine, $A$ üzerinde $1_A$ olan bir morfizma verir. $B'$ üzerine izdüşüm ise $u'$'nun dizisine, $A$ üzerinde $a$ olan bir morfizma verir. $c'\colon C_w \to C_{u'}$, bunun koçekirdekler üzerindeki kısmı olsun. $\delta$'lı bütün kareler değişmelidir ve $f^i$ doğaldır, dolayısıyla
$$ g_{u'}\, T^{i+1}(a)\, \delta_w = g_{u'}\, \delta_{u'} T^i(c') = \delta_{u'} f^i T^i(c') = \delta_{u'} S^i(c') f^i = S^{i+1}(a)\, \delta_w f^i = S^{i+1}(a)\, g_w\, \delta_w . $$
$\delta_w$ epi olduğundan $g_{u'} T^{i+1}(a) = S^{i+1}(a) g_w$ olur. $u'$ ve $a$ yerine $u$ ve $1_A$ ile yapılan aynı hesap $g_u = g_w$ verir. Demek ki $g_{u'} T^{i+1}(a) = S^{i+1}(a) g_u$'dur. $a = 1_A$ için bu, $g_u$'nun $u$'ya bağlı olmadığını söyler ve ona $f^{i+1}$ deriz. Genel olarak ise $f^{i+1}$'in doğal olduğunu söyler.

*Her dizi.* $0 \to A \xrightarrow{u_0} B_0 \to C_0 \to 0$ tam olsun. $T^{i+1}(v) = 0$ olan bir $v\colon B_0 \to B$ monosu seçin ve $u = v u_0$ olsun. O zaman $T^{i+1}(u) = 0$'dır ve $v$, verilen diziden $u$'nunkine, $A$ üzerinde $1_A$ olan ve bir $c\colon C_0 \to C$ içeren bir morfizma verir. Demek ki $f^{i+1} \delta_{u_0} = f^{i+1} \delta_u T^i(c) = \delta_u f^i T^i(c) = \delta_u S^i(c) f^i = \delta_{u_0} f^i$ olur.
:::

::: figure fig:drvf-universal {fig=a10-drvf-universal width=0.95}
İspatın bir adımı. Üst satır tamdır ve $0$ ile biter, çünkü $T^{i+1}(u) = 0$'dır. Demek ki $T^{i+1}(A)$'daki bir sınıf, $f^i$'nin bilindiği $T^i(C)$'den gelir ve renkli ok belirlenmiştir.
:::

::: corollary cor:drvf-universal (Özellikleriyle türetilmiş funktörler) {lean="none: the statement uses delta functors and their universality, which Mathlib does not have"}
$\mathcal{A}$'da yeterince injektif nesne bulunsun ve $F\colon \mathcal{A} \to \mathcal{B}$ soldan tam olsun. $R^iF$ funktörleri, $\delta$ morfizmalarıyla birlikte, evrensel bir delta funktörü oluşturur. $T^0 \cong F$ olan ve her $i > 0$ için $T^i$'si silinebilir olan bir $T$ delta funktörü buna, $T^0 \cong F$'yi genişleten tek bir izomorfizmayla, izomorftur.
:::

::: proof
@thm:drvf-universal gereğince iki delta funktörü de evrenseldir. Demek ki $T^0 \cong F$ izomorfizması ve tersi morfizmalara genişler ve bunların bileşkeleri birim dönüşümleri genişletir. Teklik gereğince bileşkeler birim dönüşümlerdir.
:::

Kısacası iki delta funktörü, $0$ derecesinde uyuşuyorsa ve ikisi de pozitif derecelerde silinebilirse uyuşur. Başka bir yerden gelen bir türetilmiş funktörü tanımanın yolu budur.

::: example ex:drvf-c2 (Değişmezlerin türetilmiş funktörleri)
$T^i(A)$, @eq:drvf-c2-complex kompleksinin kohomolojisi olsun. $\mathbb{Z}[C_2]$ üzerindeki modüllerin bir kısa tam dizisi bu komplekslerin bir kısa tam dizisini verir, dolayısıyla $T$, @thm:lexh-long-exact gereğince bir delta funktörüdür ve $T^0(A) = A^{C_2}$'dir.

Bu delta funktörü silinebilirdir. Bir $M$ değişmeli grubu için $E(M) = M^2$ olsun; burada $s$ iki koordinatın yerlerini değiştirir. $E(M)$ üzerinde $s - 1$ dönüşümü $(x, y) \mapsto (y - x, x - y)$, $s + 1$ ise $(x, y) \mapsto (x + y, x + y)$'dir. $s + 1$'in çekirdeği de $s - 1$'in görüntüsü de $(-z, z)$'lerin grubudur. $s - 1$'in çekirdeği de $s + 1$'in görüntüsü de $(z, z)$'lerin grubudur. Demek ki $i > 0$ için $T^i(E(M)) = 0$'dır. Ayrıca $A \to E(A)$, $a \mapsto (a, sa)$, modüllerin bir monosudur.

Demek ki $T^i$, değişmezlerin $i$ dereceli türetilmiş funktörüdür. $\mathbb{Z}^-$ için kompleks $\mathbb{Z} \xrightarrow{-2} \mathbb{Z} \xrightarrow{0} \mathbb{Z} \xrightarrow{-2} \cdots$ olur. Kohomoloji, çift sayı olan derecelerde $0$, tek sayı olan derecelerde $\mathbb{Z}/2$'dir. Bölüm 6 bu gruplara $H^i(C_2, \mathbb{Z}^-)$ der ve aynısını her grup için yapar.
:::

Teorem iki funktörü karşılaştırır, ayrıca doğal dönüşümler de kurar. $S$ herhangi bir delta funktörü ve $F \to S^0$ bir doğal dönüşüm ise bu dönüşüm bütün $R^iF \to S^i$'lere tek bir biçimde genişler. @sec:drvf-sheaf kısmı bunu, kohomoloji sınıflarını bir uzaydan ötekine taşımak için kullanır.

Sol türetilmiş funktörler için dual bir kavram vardır. $\delta$ morfizmaları $T_{i+1}(C)$'den $T_i(A)$'ya gider ve her $A$ nesnesinin, funktörün $0$'a gönderdiği bir $P \to A$ episi varsa funktöre *kosilinebilir* denir.

::: check chk:drvf-universal
1. $F$ iki yandan tam olsun. $T^0 = F$ olan hangi $T$ delta funktörlerinin her $i > 0$ için $T^i$ funktörleri silinebilirdir?
2. @ex:drvf-c2 örneğinde, aşikâr etkiyle $\mathbb{Z}$ üzerindeki türetilmiş funktörler nelerdir?
3. @thm:drvf-universal teoreminin ispatı, $S$'nin tam olduğunu nerede kullanır?
:::
