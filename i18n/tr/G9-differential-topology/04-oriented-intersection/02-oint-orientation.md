---
title: Bir ters görüntüyü yönlendirmek
source: content/G9-differential-topology/04-oriented-intersection/02-oint-orientation.md
source_hash: "952a0d4e"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

İşaretle ilgili bir teorem, uzlaşımlar hakkında bir önermedir. Uzlaşımları burada bir kez sabitliyoruz ve kısmın sonundaki tablo onları listeliyor. Bir $V$ vektör uzayının yönlendirmesi bir taban sınıfıdır; sınıfın iki tabanı arasındaki geçiş için $\det > 0$ olur (@def:stk-orientation). $V = \{\mathbf{0}\}$ için yönlendirme bir işarettir: $+1$ ya da $-1$. Ters yönlendirme için $-V$ ve $-M$ yazarız.

## Sıralı toplamlar

$V = A \oplus B$, $\dim A = a$ ve $\dim B = b$ olsun. $A$ ve $B$ yönlendirilmişse, $A$'nın pozitif bir tabanı ve ardından $B$'nin pozitif bir tabanı, $V$'nin pozitif bir tabanıdır. $A$'nın ya da $B$'nin boyutu $0$ ise onun işaretiyle çarpın. Böylece üç uzaydan ikisinin yönlendirmesi üçüncününkini belirler. Sıra önemlidir. $B$'yi $A$'nın önüne getirmek için $B$'nin $b$ vektöründen her biri $a$ vektörün üzerinden geçer, dolayısıyla
$$ B \oplus A = (-1)^{ab} \, A \oplus B . $$ {#eq:oint-swap}

## Kural

Bu kısımda $X$ sınırı olan ya da olmayan yönlendirilmiş bir manifold, $N$ sınırı olmayan bir manifold ve $Z \subseteq N$ koboyutu $k$ olan, sınırı olmayan bir altmanifolddur. $f \colon X \to N$ dönüşümü pürüzsüzdür, $f \pitchfork Z$ ve $\partial f \pitchfork Z$ sağlanır ve $W = f^{-1}(Z)$ olur. @thm:trnv-preimage-boundary gereğince $W$, $\partial W = W \cap \partial X$ olan bir manifolddur ve $T_xW$, $T_{f(x)}Z$'nin $df_x$ altındaki ters görüntüsüdür. Böylece $df_x$ birebir bir dönüşüm verir:
$$ T_xX / T_xW \longrightarrow T_{f(x)}N / T_{f(x)}Z . $$ {#eq:oint-normal-iso}
Bu dönüşüm transversallik gereğince örtendir. $T_zN / T_zZ$'ye $Z$'nin $z$ noktasındaki normal uzayı deriz. Normal demetin bir yönlendirmesi, her normal uzayın $z$ ile sürekli değişen bir yönlendirmesidir.

::: definition def:oint-preimage-orientation (Ters görüntü yönlendirmesi) {lean="none: Mathlib has no transversality of maps to a submanifold"}
$Z$'nin normal demeti yönlendirilmiş olsun. $x \in W$ noktasında $T_xW$'nin $T_xX$ içinde bir $H$ tümleyenini seçin. @eq:oint-normal-iso gereğince $df_x$, $H$'yi $Z$'nin normal uzayı üzerine izomorf olarak gönderir ve bu, $H$'ye bir yönlendirme verir. $W$'nin **ters görüntü yönlendirmesi** (preimage orientation), $T_xW$'nin şu eşitliği sağlayan yönlendirmesidir:
$$ T_xX = H \oplus T_xW . $$ {#eq:oint-normal-first}
$N$ ve $Z$ yönlendirilmişse, $z$ noktasındaki normal uzay, $T_zZ$'nin bir $\nu$ tümleyeninin $T_zN = \nu \oplus T_zZ$ eşitliğini sağlayan yönlendirmesini alır.
:::

Sözle: normal uzay önce gelir. *$H$'nin seçimi önemli değildir.* $h_1, \dots, h_k$, $H$'nin bir tabanı ve $H'$ ikinci bir tümleyen olsun. Normal uzaydaki görüntüleri aynı olan $h_i' \in H'$ vektörleri, $w_i \in T_xW$ olmak üzere $h_i' = h_i + w_i$ biçimindedir. Bu yüzden $(h, w)$'den $(h', w)$'ye geçişin determinantı $1$'dir. Aynı şekilde normal uzayın yönlendirmesi $\nu$'ye bağlı değildir. *Yönlendirme sürekli değişir.* $z \in Z$ yakınında, $Z \cap U = \Phi^{-1}(\mathbf{0})$ olan ve bir yansımadan sonra normal uzaylar üzerinde pozitif olan bir $\Phi \colon U \to \mathbb{R}^k$ batırması vardır; $k = 0$ için işaret yerel olarak sabittir. $x$ yakınında $W = (\Phi \circ f)^{-1}(\mathbf{0})$ olur ve $d(\Phi \circ f)(h_i) = \mathbf{e}_i$ eşitliğini sağlayan pürüzsüz $h_i$ alanları vardır. Bu alanlar $x$ yakınındaki her noktada bir $H$ tümleyenini gerer.

En önemli durum $\dim X = k$ durumudur. O zaman $W$ noktalardan oluşur, $H = T_xX$ olur ve bir noktanın yönlendirmesi bir işarettir. $T_zZ$'nin bir tümleyeni olan $\nu = df_x(T_xX)$'i alın. $N$ ve $Z$ yönlendirilmişse kural şu hâle gelir: $x$ noktasının
$$ \text{işareti } +1 \text{ olur, ancak ve ancak } df_x(T_xX) \oplus T_zZ = T_zN \text{ yönlendirilmiş uzaylar olarak sağlanıyorsa,} \qquad z = f(x) . $$ {#eq:oint-sign}
Yani önce $df_x(T_xX)$'in pozitif bir tabanını, sonra $T_zZ$'nin pozitif bir tabanını yazın ve determinantın işaretini alın. @fig:oint-orientation (a) bunu düzlemde gösteriyor.

::: figure fig:oint-orientation {fig=g9-oint-orientation width=0.95}
(a) $Z$'nin $\mathbf{n}$ normal vektörü ile $\mathbf{z}$ teğet vektörü, düzlemin pozitif bir $(\mathbf{n}, \mathbf{z})$ tabanını oluşturur. $X$, $+1$ noktasında $\mathbf{n}$ yönünde, $-1$ noktasında ise ona ters yönde geçer. (b) $W$ ters görüntüsü $\partial X$ üzerinde biter. Yönlendirmesi okun yönlendirmesidir, çünkü $(H, W)$ pozitiftir. Dışa doğru olan $\mathbf{n}$ vektörü $W$'ye teğettir ama okun tersini gösterir, bu yüzden uç noktanın $\partial W$ içindeki işareti $-1$'dir. $\partial X$ içindeki işareti $+1$'dir, çünkü $(\mathbf{n}, H)$ pozitiftir.
:::

::: example ex:oint-sphere (Küre)
$f \colon \mathbb{R}^{n} \to \mathbb{R}$, $f(\mathbf{x}) = |\mathbf{x}|^2$ ve işareti $+1$ olmak üzere $Z = \{1\}$ olsun. O zaman $W = S^{n-1}$ olur ve $H$, $\mathbf{x}$ tarafından gerilir, çünkü $df_{\mathbf{x}}(\mathbf{x}) = 2 > 0$. Böylece $T_{\mathbf{x}}S^{n-1}$'in bir $w$ tabanı, ancak ve ancak $(\mathbf{x}, w)$ $\mathbb{R}^n$ içinde pozitif ise pozitiftir. $\mathbf{x}$ vektörü yuvarın dışını gösterir, bu yüzden ters görüntü yönlendirmesi, $S^{n-1}$'in yuvarın sınırı olarak yönlendirmesidir. Bu bölümde kürelerin yönlendirmesi her zaman budur.
:::

## Bir ters görüntünün sınırı

$\partial W$ kümesinin iki yönlendirmesi vardır. Bu küme $W$'nin sınırıdır ve aynı zamanda $Z$'nin $\partial f \colon \partial X \to N$ altındaki ters görüntüsüdür. @fig:oint-orientation (b) bu ikisinin farklı olduğu bir durumu gösteriyor.

::: lemma lem:oint-boundary-sign (Bir ters görüntünün sınırı) {lean="none: Mathlib has no transversality of maps to a submanifold and no orientation of a manifold with boundary"}
$Z$'nin normal demeti yönlendirilmiş, $k = \operatorname{codim} Z$ ve $W = f^{-1}(Z)$ yukarıdaki gibi olsun. O zaman yönlendirilmiş manifoldlar olarak şu eşitlik sağlanır:
$$ \partial \bigl( f^{-1}(Z) \bigr) = (-1)^k \, (\partial f)^{-1}(Z) $$ {#eq:oint-boundary-sign}
Solda ters görüntü yönlendirmesinin sınır yönlendirmesi, sağda ise $\partial X$'in sınır yönlendirmesi için ters görüntü yönlendirmesi vardır.
:::

::: proof
$x \in \partial W$ olsun. $\partial f \pitchfork Z$ olduğundan $T_x\partial W$'nin $T_x\partial X$ içinde bir $H$ tümleyeni vardır ve $\dim H = k$ olur. $T_xW \cap T_x\partial X = T_x \partial W$ eşitliği sağlanır, çünkü her ikisi de $T_x\partial X$ içindeki, $df_x$'in $T_{f(x)}Z$ içine gönderdiği vektörlerden oluşur. Böylece $H \cap T_xW = \{\mathbf{0}\}$ olur ve boyutlar gereğince $H$, $T_xW$'nin $T_xX$ içinde de bir tümleyenidir. $h$, $H$'nin pozitif bir tabanı olsun.

$n \in T_xW$, $W$ için dışa doğru olsun. Bu vektör, $W \subseteq X$ içinde $x$ noktasında biten bir eğrinin hızıdır ve $\partial X$'e teğet değildir. Bu yüzden $n$, $X$ için de dışa doğrudur. $a$, $T_x\partial W$'nin, $\partial W$'nin sınır yönlendirmesi için pozitif olan bir tabanı olsun. O zaman $(n, a)$ $T_xW$ içinde pozitiftir ve @eq:oint-normal-first gereğince $(h, n, a)$ $T_xX$ içinde pozitiftir. $n$'yi $h$'nin $k$ vektörünün üzerinden geçirin. Böylece $(n, h, a)$'nın $T_xX$ içindeki işareti $(-1)^k$, $(h, a)$'nın $T_x\partial X$ içindeki işareti de $(-1)^k$ olur. Dolayısıyla $a$'nın, $(\partial f)^{-1}(Z)$'nin ters görüntü yönlendirmesi için işareti $(-1)^k$'dir. $\partial W$ noktalardan oluşuyorsa $a$ boştur ve onun yerini işareti alır.
:::

Lemma en çok eğriler için kullanışlıdır. Boyutu $1$ olan kompakt, yönlendirilmiş bir $W$ manifoldu çemberlerden ve yaylardan oluşur (@prop:pou-one-manifolds). Bir yayın yönü vardır ve sınır kuralı gereğince bitiş noktasının işareti $+1$, başlangıç noktasının işareti $-1$'dir. Dolayısıyla
$$ \sum_{x \in \partial W} \operatorname{sign}(x) = 0 . $$ {#eq:oint-sum-zero}
$W = f^{-1}(Z)$ böyle bir eğriyse, @lem:oint-boundary-sign $(\partial f)^{-1}(Z)$'nin işaretlerinin toplamının da $0$ olduğunu gösterir, çünkü ortak $(-1)^k$ çarpanı önemli değildir.

## Cildin uzlaşımları

| Nesne | Uzlaşım | Yer |
| --- | --- | --- |
| $A \oplus B$ toplamı | önce $A$'nın, sonra $B$'nin bir tabanı | @eq:oint-swap |
| $X \times Y$ çarpımı | önce $X$; dolayısıyla $[0, 1] \times X$ için önce $\partial_t$ | @eq:oint-swap |
| sınır | önce dışa doğru vektör; $\partial([0, 1] \times X) = \{1\} \times X - \{0\} \times X$, eğer $\partial X = \emptyset$ ise | @def:stk-boundary-orientation |
| ters görüntü | önce normal uzay | @def:oint-preimage-orientation |
| $f$ ile $Z$'nin kesişmesi | önce $df(TX)$, sonra $TZ$ | @eq:oint-sign |
| $f$'nin derecesi | $f$ ile bir noktanın sayısı, yani $\det df$ işaretlerinin toplamı | @lem:oint-degree-homology |
| iki dönüşüm: $f$, $g$ | önce $df(TX)$, sonra $dg(TY)$ | @prop:oint-symmetry |
| $\eta_S$ dual formu | $\int_S \omega = \int_M \eta_S \wedge \omega$ | @prop:oint-dual-form |
| bir demetin toplam uzayı | önce lif, sonra taban | @def:oint-euler-number |
| $f$'nin sabit noktası | $\det(1 - df)$'nin işareti | @thm:oint-lefschetz-count |
| $K$ ile $L$'nin kenetlenmesi | $(x, y) \mapsto (y - x)/\lvert y - x \rvert$ dönüşümünün $K \times L$ üzerindeki derecesi | @def:oint-linking-number |

Sınır kuralı G4'teki kuraldır. G5'teki simpleks için de aynı kural geçerlidir. @eq:shom-boundary sınır formülü, ilk köşenin karşısındaki yüze $+1$ işaretini verir ve dışa doğru bir vektör ile ardından bu yüzün ayrıtları pozitif bir taban oluşturur. Kitaplar öteki satırlarda birbirinden ayrılır. Bott ve Tu [@bott1982] lifi sona koyar ve $\omega \wedge \eta_S$'nin integralini alır. Kısım 4.6 bunun neyi değiştirdiğini söyler.

::: check chk:oint-orientation
1. $N = \mathbb{R}^3$, $Z$ yukarı doğru yönlendirilmiş $z$ ekseni ve $X$, $(\mathbf{e}_2, \mathbf{e}_1)$ tabanıyla $z = 0$ düzlemi olsun. Kesişmenin işareti nedir?
2. $X$'in yönlendirmesini tersine çevirirseniz, @fig:oint-orientation (b) içindeki $W$'nin uç noktası hangi işareti alır? $\partial W$ içinde ve $(\partial f)^{-1}(Z)$ içinde?
3. $X$, $(\mathbf{e}_1, \mathbf{e}_2)$ ile kapalı üst yarı düzlem olsun. $\partial X$ hangi yönde ilerler?
:::
