---
title: Çok doğrusal dönüşümler
source: content/A2-advanced-linear-algebra/12-exterior-algebra/01-wedge-multilinear.md
source_hash: "d19d02ce"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bölüm 11, iki vektörün dönüşümlerini doğrusal dönüşümlere çevirdi. Bir $n \times n$ matrisin determinantı $n$ vektörün, yani sütunlarının bir dönüşümüdür; A1'deki $u \cdot (v \times w)$ karma çarpımı da üç vektörün bir dönüşümüdür. Bu kısım önce genel kavramı, sonra determinantı içeren özel dönüşüm sınıfını verir.

::: definition def:wedge-multilinear (Çok doğrusal dönüşüm)
$V_1, \dots, V_k$ ve $W$ bir $F$ cismi üzerinde vektör uzayları olsun. Bir $f : V_1 \times \dots \times V_k \to W$ dönüşümü, diğer argümanlar sabit tutulduğunda her argümanında doğrusal ise, ona **çok doğrusal dönüşüm** (multilinear map) ya da $k$-doğrusal dönüşüm denir: her $i$ için
$$ f(\dots, v_i + v_i', \dots) = f(\dots, v_i, \dots) + f(\dots, v_i', \dots), \qquad f(\dots, c\, v_i, \dots) = c\, f(\dots, v_i, \dots), $$
burada noktalar üç yerde de aynı vektörleri gösterir. $W = F$ ise çok doğrusal dönüşüme çok doğrusal form denir. Bütün $V_i$'ler aynı $V$ uzayı ise $V \times \dots \times V$ yerine $V^k$ yazarız.
:::

::: lean def:wedge-multilinear
:::

@def:tp-bilinear içindeki bir çift doğrusal dönüşüm, 2-doğrusal bir dönüşümdür. Aşağıda, her biri bir $F$ cismi üzerinde olan başka örnekler var.

::: example ex:wedge-multilinear-maps (Çok doğrusal dönüşümler)
1. $V$ üzerindeki $\varphi_1, \dots, \varphi_k$ doğrusal formları için $(v_1, \dots, v_k) \mapsto \varphi_1(v_1) \varphi_2(v_2) \cdots \varphi_k(v_k)$ dönüşümü, $V^k$ üzerinde $k$-doğrusal bir formdur.
2. Sütunları $v_1, \dots, v_n$ olan matrisin determinantı, $(F^n)^n$ üzerinde $n$-doğrusal bir formdur. Bu, @def:determinant içindeki ilk kuralın devriğe uygulanmasıdır (@prop:det-transpose).
3. Bölüm 11'deki $(u, v) \mapsto u \otimes v$ dönüşümü çift doğrusaldır; $(v_1, \dots, v_k) \mapsto v_1 \otimes \dots \otimes v_k$ dönüşümü de değerlerini $V_1 \otimes \dots \otimes V_k$ tensör çarpımında alan $k$-doğrusal bir dönüşümdür.
:::

Son örnek evrensel olandır. @sec:tp-construction içindeki kuruluş $k$ çarpan için de hiç değişmeden çalışır. $V_1 \times \dots \times V_k$ üzerindeki her $k$-doğrusal $f$ dönüşümü, tek bir $L$ doğrusal dönüşümü için $L(v_1 \otimes \dots \otimes v_k)$ biçimindedir ve taban vektörlerinden oluşan $e^{(1)}_{i_1} \otimes \dots \otimes e^{(k)}_{i_k}$ tensörleri bir taban oluşturur. Bu yüzden $\dim V = n$ için $V^k$ üzerindeki $k$-doğrusal formlar, boyutu $n^k$ olan bir uzay oluşturur.

## Alterne dönüşümler

Determinantın iki özelliği daha vardır: iki sütunu eşitse sıfırdır ve iki sütun yer değiştirirse işaret değiştirir. A1 birincisini kural olarak aldı ve ikincisini ondan türetti. Biz de öyle yapıyoruz.

::: definition def:wedge-alternating (Alterne dönüşüm)
$k$-doğrusal bir $f : V^k \to W$ dönüşümü, bazı $i \ne j$ için $v_i = v_j$ olduğunda her zaman $f(v_1, \dots, v_k) = 0$ oluyorsa, ona **alterne dönüşüm** (alternating map) denir.
:::

::: lean def:wedge-alternating
:::

::: proposition prop:wedge-alternating-rules (Alterne dönüşümlerin kuralları)
$f : V^k \to W$ alterne olsun.

1. İki argüman yer değiştirirse $f$ işaret değiştirir: $f(\dots, v_j, \dots, v_i, \dots) = -f(\dots, v_i, \dots, v_j, \dots)$.
2. $\{1, \dots, k\}$ kümesinin her $\sigma$ permütasyonu için $f(v_{\sigma(1)}, \dots, v_{\sigma(k)}) = \operatorname{sgn} \sigma \; f(v_1, \dots, v_k)$ olur.
3. Bir argümanın bir katı başka bir argümana eklenirse $f$ değişmez.
4. $v_1, \dots, v_k$ doğrusal bağımlı ise $f(v_1, \dots, v_k) = 0$ olur.
:::

::: proof
Madde 1 için yalnızca $i$ ve $j$ yerlerini yazın ve ikisine de $v_i + v_j$ koyun. Dönüşüm alterne olduğundan bu 0 verir ve iki yerin her birindeki doğrusallık şunu verir:
$$ 0 = f(v_i + v_j, v_i + v_j) = f(v_i, v_i) + f(v_i, v_j) + f(v_j, v_i) + f(v_j, v_j) = f(v_i, v_j) + f(v_j, v_i) . $$
Madde 2 için $\sigma$'yı transpozisyonların çarpımı olarak yazın. 1. madde gereğince her biri işareti değiştirir ve transpozisyonların sayısı ancak ve ancak $\operatorname{sgn} \sigma = 1$ ise çifttir (@def:permutation-sign). 3. madde için $f(\dots, v_i + c v_j, \dots, v_j, \dots) = f(\dots, v_i, \dots, v_j, \dots) + c f(\dots, v_j, \dots, v_j, \dots)$ olur ve son terim 0'dır. 4. madde için vektörlerden biri, örneğin $v_i$, diğerlerinin bir $\sum_{j \ne i} c_j v_j$ bileşimidir. $i$ yerindeki doğrusallık $f(v_1, \dots, v_k) = \sum_{j \ne i} c_j f(\dots, v_j, \dots)$ verir; burada $v_j$, $i$ yerinde durur. Her terimde $v_j$ iki yerde bulunduğundan her terim 0'dır.
:::

::: lean prop:wedge-alternating-rules
:::

@fig:wedge-dependent içindeki resim 4. maddeyi uzaydaki hacim için gösteriyor: bir kutunun üçüncü ayrıtı diğer ikisinin düzlemine düştüğünde kutu yassılaşır. 4. madde ayrıca, boyutu $n < k$ olan bir uzay üzerindeki alterne $k$-doğrusal bir dönüşümün sıfır olduğunu söyler, çünkü böyle bir uzayda $k$ vektör her zaman bağımlıdır.

::: figure fig:wedge-dependent {fig=a2-wedge-dependent width=0.95}
$h = 1.2$, $0.6$ ve $0$ için $u = (1.4, 0, 0)$, $v = (0.4, 1.3, 0)$ ve $w = (0.3, 0.4, h)$ üzerine kurulan kutular. $\det[u \; v \; w] = 1.82 h$ determinantı, üç ayrıtın alterne bir formudur. (c) içinde üç vektör tek bir düzlemdedir, bağımlıdır ve hacim 0'dır.
:::

::: pitfall pit:wedge-antisymmetric (Karakteristik 2'de işaret değişimi alterne dönüşüm vermez)
Madde 1'deki özelliği taşıyan $k$-doğrusal bir dönüşüme çarpık simetrik denir. $F$ içinde $1 + 1 \ne 0$ ise böyle bir dönüşüm alternedir, çünkü $f(v, v) = -f(v, v)$ eşitliği $2 f(v, v) = 0$ verir. $\mathbb{F}_2$ üzerinde $f(x, y) = x_1 y_1$ formu $-1 = 1$ olduğu için çarpık simetriktir, ama $f(e_1, e_1) = 1$ olur. @def:wedge-alternating bu yüzden işaret değişimini değil, eşit argümanlarda sıfır olmayı ister.
:::

## Alterne form olarak determinant

$F^n$ üzerindeki alterne $n$-doğrusal formların hepsi, bunlardan birinin katıdır. Bu, A1'deki teklik teoreminin yeni bir biçimidir.

::: proposition prop:wedge-top-forms ($F^n$ içinde $n$ vektörün alterne formları)
$D$, $(F^n)^n$ üzerinde alterne bir $n$-doğrusal form olsun. Bu durumda her $v_1, \dots, v_n$ için $D(v_1, \dots, v_n) = D(e_1, \dots, e_n) \det[v_1 \; \cdots \; v_n]$ olur. Dolayısıyla bu formlar, determinantın gerdiği 1 boyutlu bir uzay oluşturur.
:::

::: proof
$v_j = \sum_i a_{ij} e_i$ yazın. $D(v_1, \dots, v_n)$ ifadesini her yerdeki doğrusallıkla açın:
$$ D(v_1, \dots, v_n) = \sum_{i_1, \dots, i_n} a_{i_1 1} a_{i_2 2} \cdots a_{i_n n} \, D(e_{i_1}, \dots, e_{i_n}) . $$
İki indisi eşit olan bir terim 0'dır, çünkü $D$ alternedir. Diğer terimlerde $j \mapsto i_j$ bir $\sigma$ permütasyonudur ve @prop:wedge-alternating-rules önermesinin 2. maddesi $D(e_{\sigma(1)}, \dots, e_{\sigma(n)}) = \operatorname{sgn} \sigma \, D(e_1, \dots, e_n)$ verir. Böylece şu elde edilir:
$$ D(v_1, \dots, v_n) = D(e_1, \dots, e_n) \sum_{\sigma} \operatorname{sgn} \sigma \; a_{\sigma(1) 1} \cdots a_{\sigma(n) n} , $$
ve @thm:det-formula ile @prop:det-transpose gereğince bu toplam $A = [a_{ij}]$ matrisinin determinantıdır.
:::

::: lean prop:wedge-top-forms
:::

İspat her cisim üzerinde geçerlidir ve permütasyonlu formülün nereden geldiğini gösterir: açılımın $n^n$ terimi, indisleri farklı olan $n!$ terime iner. Sonraki kısım bu hesabı bir uzaya dönüştürür.

::: check chk:wedge-multilinear
1. $(\mathbb{R}^3)^3$ üzerinde $(u, v, w) \mapsto u \cdot (v \times w)$ alterne midir? $(u, v) \mapsto u \times v$ alterne midir?
2. $f$, $f(e_1, e_2, e_3) = 2$ olan alterne 3-doğrusal bir form olsun. $f(e_3, e_1, e_2)$ ve $f(e_1 + e_2, e_2, e_3)$ değerlerini bulun.
3. $(F^2)^3$ üzerindeki bütün 3-doğrusal formların uzayının boyutu kaçtır? Alterne olanların uzayınınki kaçtır?
:::
