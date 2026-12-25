---
title: "Bir cisim üzerinde kuadratik formlar"
source: content/T5-local-fields/11-hilbert-symbol/02-lqfm-forms.md
source_hash: "b6ee4dab"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu kısımda $K$, karakteristiği $2$'den farklı olan bir cisim ve $V$, $K$ üzerinde sonlu $n$ boyutlu bir vektör uzayıdır. @thm:form-polarization gereğince $V$ üzerindeki bir $Q$ [[quadratic-form-field|kuadratik formu]], $Q(x) = B(x, x)$ olan tam olarak bir simetrik çift doğrusal $B$ formuna aittir ve
$$ Q(x + y) = Q(x) + 2B(x, y) + Q(y) . $$ {#eq:lqfm-polar}
$n$ boyutu $Q$'nun *rankıdır*. Bu bölümde her kuadratik form dejenere olmayan bir formdur, yani $B$ dejenere değildir (@def:form-nondegenerate). Demek ki bütün $y \in V$ için $B(x, y) = 0$ olan biricik vektör $x = 0$'dır.

Formlar denkse, yani $Q'(\varphi(x)) = Q(x)$ olan bir $\varphi : V \to V'$ doğrusal izomorfizması varsa $Q \cong Q'$ yazıyoruz. *Ortogonal toplam* için, yani $V \oplus V'$ üzerindeki $Q(x) + Q'(x')$ formu için $Q \perp Q'$ yazıyoruz. $a_1, \dots, a_n \in K^\times$ için $\langle a_1, \dots, a_n \rangle$, $a_1x_1^2 + \dots + a_nx_n^2$ formu olsun. @thm:form-orthogonal-basis gereğince her form böyle bir *köşegen forma* denktir. $d(Q)$ *diskriminantı*, $B$'nin matrisinin determinantının $K^\times/K^{\times 2}$ grubundaki sınıfıdır. @def:form-congruent gereğince tabana bağlı değildir. Köşegen form için $a_1a_2 \cdots a_n$'nin sınıfıdır. $K^\times/K^{\times 2}$'deki bir sınıfı ve onun bir elemanını aynı harfle yazıyoruz, dolayısıyla $d(Q) = -1$, $-1$'in sınıfının diskriminant olması demektir.

Alt uzaylar üzerine iki olgu sürekli kullanılır. $W \subseteq V$, üzerinde $B$'nin dejenere olmadığı bir alt uzay ve $W^\perp$, bütün $w \in W$ için $B(x, w) = 0$ olan bütün $x$'lerin uzayı olsun. O zaman $W \cap W^\perp = 0$ ve $\dim W + \dim W^\perp = n$'dir (@exr:form-perp-dim). Demek ki $V = W \oplus W^\perp$'dir ve $Q$, $W$ ve $W^\perp$'ye kısıtlanışlarının ortogonal toplamıdır; bunların ikisi de dejenere değildir. Özel olarak $Q(v) = a \neq 0$ ise
$$ Q \cong \langle a \rangle \perp Q' , \qquad d(Q') = a\,d(Q) . $$ {#eq:lqfm-split}
Burada $Q'$, $Q$'nun $v^\perp$ uzayına kısıtlanışıdır.

## Sıfırı olan formlar

::: definition def:lqfm-isotropic (İzotrop, evrensel, hiperbolik)
$Q$, $V$ üzerinde dejenere olmayan bir kuadratik form olsun.

1. $Q$'nun bir *sıfırı*, $Q(x) = 0$ olan bir $x \neq 0$ vektörüdür. Bir sıfırı olan forma **izotrop form** (isotropic form) denir. Hiçbir sıfırı olmayan bir form *anizotroptur*.
2. Bir $x \in V$ için $Q(x) = a$ ise $Q$, $a \in K^\times$'i *temsil eder*. $K^\times$'in her elemanını temsil eden forma **evrensel form** (universal form) denir.
3. $H$, $K^2$ üzerindeki $xy$ formu olsun. $H$'nin $m \geq 0$ kopyasının $H^m = H \perp \dots \perp H$ ortogonal toplamına denk olan forma **hiperbolik form** (hyperbolic form) denir.
:::

::: lean def:lqfm-isotropic
:::

$H$ formunun matrisinde köşegende $0$, öteki iki konumda $\frac12$ vardır. Demek ki $d(H) = -\frac14 = -1$'dir. $xy = \bigl(\frac{x + y}2\bigr)^2 - \bigl(\frac{x - y}2\bigr)^2$ eşitliğinden $H \cong \langle 1, -1 \rangle$ olduğunu görürüz.

::: proposition prop:lqfm-isotropic (Bir sıfır, hiperbolik bir kısım verir) {lean="none: Mathlib has isotropic and anisotropic forms, but not the splitting of a hyperbolic plane"}
$Q$, karakteristiği $2$ olmayan bir $K$ cismi üzerinde dejenere olmayan bir kuadratik form olsun.

1. $Q$ izotropsa, rankı $n - 2$ olan bir $Q'$ formu için $Q \cong H \perp Q'$'dür ve $Q$ evrenseldir.
2. Rankı $2$ olan bir form ancak ve ancak diskriminantı $-1$ ise izotroptur. Rankı $2$ olan bütün izotrop formlar $H$'ye denktir.
:::

::: proof
1. $e \neq 0$ ve $Q(e) = 0$ olsun. $B$ dejenere olmadığından $B(e, w) \neq 0$ olan bir $w$ vardır ve $w$'yi bir sayıyla, $B(e, w) = \frac12$ olacak biçimde çarpabiliriz. $f = w - Q(w)e$ koyun. O zaman $B(e, f) = \frac12$ ve $Q(f) = Q(w) - 2Q(w)B(e, w) = 0$ olur. Demek ki $Q(xe + yf) = 2xyB(e, f) = xy$'dir. $B(e, e) = 0$ ve $B(e, f) \neq 0$ olduğundan $e$ ve $f$ vektörleri bağımsızdır. Bunların gerdiği $W$ uzayı üzerinde $Q$, dejenere olmayan $H$ formudur. Demek ki $V = W \oplus W^\perp$'dir. $H$ formu $(a, 1)$'de $a$ değerini alır, dolayısıyla $Q$ evrenseldir.

2. $Q$'nun rankı $2$ ise ve $Q$ izotropsa 1. madde gereğince $Q \cong H$ ve $d(Q) = -1$'dir. Şimdi $ab = -c^2$ ile $Q = \langle a, b \rangle$ olsun. O zaman $Q(c, a) = ac^2 + ba^2 = a(c^2 + ab) = 0$'dır.
:::

@fig:lqfm-hyperbolic, $\mathbb{R}$ üzerinde $H$'yi gösterir. İki sıfır doğrusu her cisim üzerinde oradadır ve her cisim üzerinde yalnızca onlar sıfırdır.

::: figure fig:lqfm-hyperbolic {fig=t5-lqfm-hyperbolic width=0.62}
$H = xy$ formunun, koordinatları $-3$'ten $3$'e kadar tam sayılar olan $(x, y)$ noktalarındaki değerleri. Form iki doğru üzerinde $0$'dır ve başka hiçbir yerde $0$ değildir. Eğriler $xy = 2$ ve $xy = -2$'dir. Her $a \neq 0$ değeri alınır, örneğin $(a, 1)$'de.
:::

::: corollary cor:lqfm-represents (Değerler, bir değişken daha eklenince sıfırlardır) {lean="none: the proof needs the splitting of a hyperbolic plane, which Mathlib does not have"}
$Q$ dejenere olmayan bir form ve $a \in K^\times$ olsun. O zaman $Q$, ancak ve ancak $Q \perp \langle -a \rangle$ izotropsa $a$'yı temsil eder.
:::

::: proof
$Q(x) = a$ ise $(x, 1)$, $Q(x) - ay^2$'nin bir sıfırıdır. $(x, y)$ bu formun bir sıfırı olsun. $y \neq 0$ ise $Q(y^{-1}x) = a$'dır. $y = 0$ ise $x$, $Q$'nun bir sıfırıdır ve @prop:lqfm-isotropic gereğince $Q$ evrenseldir.
:::

::: pitfall pit:lqfm-universal (Evrensel, izotrop demek değildir)
$\mathbb{F}_3$ üzerindeki $x^2 + y^2$ formu $1 = 1 + 0$ ve $2 = 1 + 1$ değerlerini alır. Demek ki evrenseldir, ama hiçbir sıfırı yoktur. Diskriminantı $1$'dir ve $-1$, $\mathbb{F}_3$'te bir kare değildir. İkinci bir tuzak işarettir: rank $2$'de bir sıfır için koşul $d = -1$'dir, $d = 1$ değildir.
:::

## Sadeleştirme

Denk iki formdan aynı kısmı çıkarabilir miyiz? Tam sayılar için bu geçersizdir (@exr:lqfm-cancellation-integers). Witt 1937'de, bir cisim üzerinde buna izin olduğunu ispatladı [@witt1937]. A2'de bu bir alıştırmadır (@exr:form-witt-cancellation) ve burada onu ispatlıyoruz.

::: theorem thm:lqfm-cancellation (Witt sadeleştirme teoremi) {lean="none: Mathlib has no Witt cancellation theorem"}
$K$, karakteristiği $2$ olmayan bir cisim ve $Q$, $Q_1$, $Q_2$, $K$ üzerinde dejenere olmayan kuadratik formlar olsun. $Q_1 \perp Q \cong Q_2 \perp Q$ ise $Q_1 \cong Q_2$'dir.
:::

Bu teoreme **Witt sadeleştirme teoremi** (Witt's cancellation theorem) denir.

::: proof
*Plan.* Her seferinde bir değişken sadeleştiriyoruz. Bunun için $V$'nin, formu koruyan ve verilen bir vektörü aynı değerdeki başka bir vektöre götüren bir izomorfizması gerekir. Bunu bir yansıma yapar.

*Adım 1: bir değişken yeter.* $Q \cong \langle a_1, \dots, a_r \rangle$ olsun. Rankı $1$ olan formları sadeleştirebiliyorsak $\langle a_r \rangle$'yi, sonra $\langle a_{r - 1} \rangle$'i ve böyle devam ederek ötekileri sadeleştiririz. Demek ki $Q = \langle a \rangle$ olsun. O zaman bir $V$ uzayı üzerinde bir $F$ formu ve $F(v) = F(w) = a \neq 0$ olan $v, w \in V$ vektörleri vardır, öyle ki $F$, $v^\perp$ üzerinde $Q_1$'e ve $w^\perp$ üzerinde $Q_2$'ye denktir. $\sigma : V \to V$ doğrusalsa, $F(\sigma(x)) = F(x)$ ve $\sigma(v) = w$ ise $\sigma$, $v^\perp$'yi $w^\perp$'nin üzerine götürür ve $Q_1 \cong Q_2$ olur.

*Adım 2: yansımalar.* $B$, $F$'nin çift doğrusal formu olsun. $F(u) \neq 0$ olan $u \in V$ için şöyle olsun:
$$ s_u(x) = x - \frac{2B(x, u)}{F(u)}u . $$ {#eq:lqfm-reflection}
O zaman $F(s_u(x)) = F(x) - \frac{4B(x, u)^2}{F(u)} + \frac{4B(x, u)^2}{F(u)} = F(x)$'tir. Demek ki $s_u$ formu korur.

*Adım 3: $u$ vektörü.* @eq:lqfm-polar gereğince $F(v + w) + F(v - w) = 2F(v) + 2F(w) = 4a \neq 0$'dır. Demek ki iki sayıdan biri $0$ değildir.

$F(v - w) \neq 0$ ise $u = v - w$ alın. $F(u) = 2a - 2B(v, w) = 2B(v, u)$'dur. Demek ki $s_u(v) = v - u = w$'dir ve $\sigma = s_u$ istenen özelliği taşır.

$F(v + w) \neq 0$ ise $u = v + w$ alın. Şimdi $F(u) = 2a + 2B(v, w) = 2B(v, u)$'dur. Demek ki $s_u(v) = v - u = -w$'dir ve $\sigma = -s_u$ istenen özelliği taşır.
:::

::: theorem thm:lqfm-decomposition (Witt ayrışımı) {lean="none: Mathlib has no Witt decomposition"}
$Q$, karakteristiği $2$ olmayan bir $K$ cismi üzerinde dejenere olmayan bir kuadratik form olsun. O zaman, bir $m \geq 0$ sayısı ve rankı $0$ olabilen anizotrop bir $Q_0$ formu ile
$$ Q \cong H^m \perp Q_0 $$ {#eq:lqfm-decomposition}
olur. $m$ sayısını ve $Q_0$'ın sınıfını $Q$ belirler. $m$ sayısı, $V$'nin, üzerinde $Q$'nun $0$ olduğu bir alt uzayının en büyük boyutudur.
:::

$m = m(Q)$ sayısına $Q$'nun **Witt indeksi** (Witt index) denir ve $Q_0$, *anizotrop kısımdır*.

::: proof
*Varlık.* $Q$ anizotropsa $m = 0$ alın. Değilse @prop:lqfm-isotropic gereğince $Q \cong H \perp Q'$'dür ve $Q'$ ile devam ediyoruz. Rank küçülür, dolayısıyla bu durur.

*Biriciklik.* $m \leq m'$ ile $H^m \perp Q_0 \cong H^{m'} \perp Q_0'$ olsun. $H^m$'yi sadeleştiriyor ve $Q_0 \cong H^{m' - m} \perp Q_0'$ elde ediyoruz. $m' > m$ ise sağ tarafın bir sıfırı vardır ve sol tarafın hiç sıfırı yoktur. Demek ki $m' = m$ ve $Q_0 \cong Q_0'$'dür.

*Alt uzaylar.* $H^m$'de $y_1 = \dots = y_m = 0$ olan vektörler, üzerinde $Q$'nun $0$ olduğu, $m$ boyutlu bir alt uzay oluşturur. Şimdi $W$, üzerinde $Q$'nun $0$ olduğu, boyutu $r \geq 1$ olan bir alt uzay olsun. $m \geq r$ olduğunu gösteriyoruz. $e_1, \dots, e_r$, $W$'nin bir tabanı olsun. $B$ dejenere olmadığından $V$ üzerindeki $r$ tane $B(e_i, \cdot)$ doğrusal formu bağımsızdır. Demek ki $B(e_1, w) = \frac12$ ve $i > 1$ için $B(e_i, w) = 0$ olan bir $w$ vardır. $f = w - Q(w)e_1$ koyun. @prop:lqfm-isotropic önermesindeki gibi $e_1$ ve $f$, formu $H$ olan bir uzay gerer. @eq:lqfm-polar gereğince $B$, $W$ üzerinde $0$'dır, dolayısıyla $e_2, \dots, e_r$ hem $e_1$'e hem $f$'ye ortogonaldir. Böyle $r$ adımdan sonra $Q \cong H^r \perp Q'$ olur. $Q'$ için varlık kısmı ve biriciklik gereğince $m \geq r$'dir.
:::

@fig:lqfm-decomposition böyle bir ayrışımı gösterir.

::: figure fig:lqfm-decomposition {fig=t5-lqfm-decomposition width=0.95}
Witt indeksi $3$ olan bir form. Üç düzlemin her birinin, sıfırlardan oluşan ve $B(e_i, f_i) = \frac12$ olan bir $e_i, f_i$ tabanı vardır. $e_1, e_2, e_3$ vektörleri, üzerinde formun $0$ olduğu bir alt uzay gerer. Son kutuda $Q_0$ anizotrop kısmı vardır.
:::

::: example ex:lqfm-four-squares-index (Üç cisim üzerinde dört kare)
$Q = \langle 1, 1, 1, 1 \rangle$, üç cisim üzerinde bir form olarak alınsın.

$\mathbb{R}$ üzerinde anizotroptur, dolayısıyla $m = 0$'dır. $\mathbb{Q}_5$ üzerinde $i^2 = -1$ olan bir $i$ vardır. Demek ki $\langle 1, 1 \rangle$'in diskriminantı $1 = -1$'dir ve bu form $H$'ye denktir. Dolayısıyla $Q \cong H^2$ ve $m = 2$'dir.

$\mathbb{Q}_3$ üzerinde $-1$ sayısı bir kare değildir ve $\langle 1, 1 \rangle$ anizotroptur. Ama $1 + 1 = 2$'dir ve bir $c \in \mathbb{Z}_3$ için $2 = -c^2$'dir, çünkü $-2 \equiv 1 \pmod 3$'tür. Demek ki $\langle 1, 1 \rangle$, $-1$'i temsil eder. @eq:lqfm-split gereğince $\langle 1, 1 \rangle \cong \langle -1, -1 \rangle$ ve $Q \cong \langle 1, 1, -1, -1 \rangle \cong H^2$'dir. Demek ki, $Q$ iki anizotrop düzlemin toplamı olduğu hâlde yine $m = 2$'dir.
:::

Demek ki anizotrop formları biliyorsak $K$ üzerindeki bütün formları biliriz. $\mathbb{R}$ üzerinde her $n \geq 1$ rankı için iki tane vardır: $n$ karenin toplamı ve onun negatifi. $\mathbb{Q}_p$ üzerinde bunlardan sonlu sayıda vardır ve hepsinin rankı en çok $4$'tür (@sec:lqfm-classification).

## Köşegen formlar arasında bir zincir

Bir formun birçok köşegen biçimi vardır. Bunlar birbirine nasıl bağlanır? Rank $2$'de basit bir kural vardır. $c = ax^2 + by^2 \neq 0$ ise @eq:lqfm-split gereğince
$$ \langle a, b \rangle \cong \langle c, abc \rangle . $$ {#eq:lqfm-two-entries}
Daha yüksek rankta, tekrar tekrar kullanılan bu kural yeter.

::: lemma lem:lqfm-chain (Zincir lemması) {lean="none: the proof is long and is left to a later pass"}
Karakteristiği $2$ olmayan bir cisim üzerinde $\langle a_1, \dots, a_n \rangle \cong \langle b_1, \dots, b_n \rangle$ olsun. O zaman köşegen formların, birincisiyle başlayan ve ikincisiyle biten öyle bir zinciri vardır ki her adım, en çok iki $c_i, c_j$ elemanının yerine $\langle c_i, c_j \rangle \cong \langle c_i', c_j' \rangle$ olan $c_i', c_j'$ elemanlarını koyar. Bir elemanlı bir adımda $c_i$ bir kareyle çarpılır.
:::

::: proof
$n$ üzerinde tümevarım kullanıyoruz. $n = 1$ için $b_1 = a_1c^2$'dir ve bir adım yeter. $n \geq 2$ olsun.

*$b_1$'i birinci konuma getirmek.* $b_1$ sayısını birinci form temsil eder. $\langle a_1, \dots, a_n \rangle$'den bir zincirle ulaşabildiğimiz bütün $\langle c_1, \dots, c_n \rangle$ köşegen formlarına bakın. Bunların her biri $b_1$'i temsil eder. Bunlardan birini ve indisleri farklı olan bir $b_1 = c_{i_1}x_1^2 + \dots + c_{i_r}x_r^2$ toplamını, $r$ olabildiğince küçük olacak biçimde seçin. İki elemanın yerini değiştirmek bir adımdır, dolayısıyla $i_j = j$ alabiliriz. $r \geq 2$ olduğunu varsayın. O zaman $c = c_1x_1^2 + c_2x_2^2$, $0$ değildir. Yoksa bu iki terimi atabilirdik ya da $r = 2$ için $b_1 = 0$ olurdu. @eq:lqfm-two-entries gereğince $c_1, c_2$ yerine $c, c_1c_2c$ koyabiliriz. Şimdi $b_1 = c \cdot 1^2 + c_3x_3^2 + \dots + c_rx_r^2$'nin yalnızca $r - 1$ terimi vardır. Bu, $r$'nin seçimiyle çelişir. Demek ki $r = 1$ ve $b_1 = c_1x_1^2$'dir. Bir adım daha, $c_1$ yerine $b_1$ koyar.

*Geri kalanla devam etmek.* Şimdi $\langle b_1, c_2, \dots, c_n \rangle \cong \langle b_1, b_2, \dots, b_n \rangle$'dir. @thm:lqfm-cancellation gereğince $\langle c_2, \dots, c_n \rangle \cong \langle b_2, \dots, b_n \rangle$'dir. Tümevarım varsayımı bu formlar için bir zincir verir ve bu zincir $b_1$'e dokunmaz.
:::

::: example ex:lqfm-chain ($\mathbb{Q}$ üzerinde bir zincir)
@fig:lqfm-chain üç kareyle başlar. $1 + 1 = 2$ olduğundan ilk adım $\langle 1, 1 \rangle \cong \langle 2, 2 \rangle$'dir. Sonra $2 + 1 = 3$ eşitliği $\langle 2, 1 \rangle \cong \langle 3, 6 \rangle$'yı, $2 + 3 = 5$ eşitliği ise $\langle 2, 3 \rangle \cong \langle 5, 30 \rangle$'u verir. Sonunda $30 + 6 = 36$ bir karedir, dolayısıyla $\langle 30, 6 \rangle \cong \langle 1, 180 \rangle \cong \langle 1, 5 \rangle$'tir. $\langle 1, 1, 1 \rangle \cong \langle 5, 1, 5 \rangle$ olduğunu bulduk. Bunu bir bakışta da görebiliriz, çünkü $1 + 4 = 5$ eşitliği $\langle 1, 1 \rangle \cong \langle 5, 5 \rangle$'i verir.
:::

::: figure fig:lqfm-chain {fig=t5-lqfm-chain width=0.95}
$\mathbb{Q}$ üzerinde denk köşegen formların bir zinciri. İşaretli elemanlar, bir önceki adımın değiştirdiği iki elemandır. Okun altında, bir kare çarpanı farkıyla birinci yeni elemanı veren toplam vardır. Elemanların çarpımı yalnızca bir kareyle çarpılarak değişir.
:::

$a_1, \dots, a_n$ elemanlarındaki bir ifadenin böyle bir zincirin bir adımında değişmediğini varsayın. O zaman bu ifade yalnızca formun sınıfına bağlıdır. @sec:lqfm-hasse kısmında bunu sembollerin bir çarpımı için kullanıyoruz.

::: check chk:lqfm-forms
1. $\langle 1, 1, -1 \rangle$ ve $\langle 1, 2, 3 \rangle$ formlarının $\mathbb{R}$ üzerindeki ve $\mathbb{Q}_5$ üzerindeki Witt indeksini bulun.
2. $Q$'nun rankı $n$, Witt indeksi $m$ olsun. $2m \leq n$ ve $d(Q) = (-1)^m d(Q_0)$ olduğunu gösterin.
3. $\mathbb{Q}$ üzerinde $\langle 2, 3 \rangle \cong \langle 5, 30 \rangle$ mudur? $\mathbb{Q}$ üzerinde $\langle 2, 3 \rangle \cong \langle 1, 6 \rangle$ mıdır?
:::
