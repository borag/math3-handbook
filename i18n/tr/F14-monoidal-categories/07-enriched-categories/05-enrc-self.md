---
title: Kendi içinde zenginleştirilmiş bir kategori
source: content/F14-monoidal-categories/07-enriched-categories/05-enrc-self.md
source_hash: "4669dab6"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$V$'den $W$'ye doğrusal dönüşümler bir vektör uzayı oluşturur, dolayısıyla $\mathsf{Vect}_K$, $\mathsf{Vect}_K$ üzerinde zenginleştirilmiştir. Kümeler, kümeler üzerinde zenginleştirilmiştir. $[0, \infty]$ üzerinde $(v - u)^+$ sayısı $u$'dan $v$'ye bir uzaklıktır. Bu üç tabanın ortak yanı nedir? Her biri kapalıdır.

## Zenginleştirilmiş kategori olarak taban

$\mathcal{V}$ bir kapalı monoidal kategori olsun (@def:mcc-closed). @eq:mcc-closed gereğince bir $f \colon X \to [Y, Z]$ morfizmasının bir $X \otimes Y \to Z$ devriği vardır. Şöyle yazarız:
$$ f^\flat = \operatorname{ev} \circ (f \otimes 1_Y) \colon X \otimes Y \to Z . $$ {#eq:enrc-flat}
O zaman $f \mapsto f^\flat$ birebir örten bir $\mathcal{V}(X, [Y, Z]) \cong \mathcal{V}(X \otimes Y, Z)$ fonksiyonudur ve $(f \circ u)^\flat = f^\flat \circ (u \otimes 1_Y)$ olur.

::: theorem thm:enrc-self (Kapalı bir kategori kendi içinde zenginleştirilmiştir)
$\mathcal{V}$ bir kapalı monoidal kategori olsun. $\mathcal{V}$'nin nesneleri, $\mathcal{V}(Y, Z) = [Y, Z]$ hom nesneleriyle bir $\mathcal{V}$-kategorisi oluşturur. Bileşkesi $M \colon [Z, W] \otimes [Y, Z] \to [Y, W]$ ve birimleri $j_Y \colon I \to [Y, Y]$ şöyle verilir:
$$ M^\flat = \operatorname{ev} \circ (1 \otimes \operatorname{ev}) \colon [Z, W] \otimes [Y, Z] \otimes Y \to [Z, W] \otimes Z \to W , \qquad j_Y^\flat = \lambda_Y . $$
Altta yatan kategorisi, $f \colon I \to [Y, Z]$ için $f \mapsto f^\flat$ ile $\mathcal{V}$'ye izomorftur.
:::

::: proof
$f \colon X \to [Z, W]$ ve $g \colon X' \to [Y, Z]$ olsun. $M \circ (f \otimes g)$ için @eq:enrc-flat ve yer değiştirme yasası gereğince
$$ (f \cdot g)^\flat = \operatorname{ev} \circ (1 \otimes \operatorname{ev}) \circ (f \otimes g \otimes 1_Y) = \operatorname{ev} \circ \bigl( f \otimes g^\flat \bigr) = f^\flat \circ (1_X \otimes g^\flat) . $$ {#eq:enrc-flat-dot}
olur. Bunu $h \colon X'' \to [U, Y]$ için iki kez kullanın. O zaman $((f \cdot g) \cdot h)^\flat$ ve $(f \cdot (g \cdot h))^\flat$'nin ikisi de $f^\flat \circ (1_X \otimes g^\flat) \circ (1_X \otimes 1_{X'} \otimes h^\flat)$'dir. $\flat$ birebir örten olduğundan nokta işlemi birleşmelidir. Birimler yazılmadığında $j_Y^\flat = 1_Y$'dir, dolayısıyla $(j_Z \cdot g)^\flat = g^\flat$ ve $(f \cdot j_Z)^\flat = f^\flat$ olur. Bunlar @eq:enrc-dot-laws yasalarıdır. $X = X' = I$ için @eq:enrc-flat-dot, $(f \cdot g)^\flat = f^\flat \circ g^\flat$ olduğunu söyler, dolayısıyla $\flat$, altta yatan kategoriden $\mathcal{V}$'ye bir funktördür ve nesneler ile morfizmalar üzerinde birebir örtendir.
:::

İspat örgü gerektirmez. $\mathcal{V} = [0, \infty]$ için teorem, $d(u, v) = (v - u)^+$'nın bir Lawvere metriği olduğunu söyler.

Artık $F \colon \mathcal{A} \to \mathcal{V}$ $\mathcal{V}$-funktörlerinden söz edebiliriz. $f \colon X \to \mathcal{A}(a, b)$ ve $x \colon Y \to F(a)$ için şöyle tanımlayın:
$$ f \cdot x = F(f)^\flat \circ (1_X \otimes x) \colon X \otimes Y \to F(b) , \quad \text{böylece} \quad (f \cdot g) \cdot x = f \cdot (g \cdot x) , \quad j_a \cdot x = x . $$ {#eq:enrc-action}
Bu iki yasa, @eq:enrc-flat-dot gereğince, $F(f \cdot g) = F(f) \cdot F(g)$ ve $F(j_a) = j_{F(a)}$ eşitlikleridir. Demek ki $\mathcal{V}$'ye giden bir $\mathcal{V}$-funktörü, bu yasaları sağlayan bir $\mathcal{A}(a, b) \otimes F(a) \to F(b)$ morfizmaları ailesidir. Bir cebirin $\mathsf{B}A$ kategorisi için bu, bir sol $A$-modüldür. Bir Lawvere metrik uzayı için bu, $g(y) \le g(x) + d(x, y)$ olan bir $g$ fonksiyonudur. $\mathcal{A}$'nın bileşkesi, $F(b) = \mathcal{A}(a, b)$ için böyle bir ailedir. Demek ki $\mathcal{A}(a, -)$ bir $\mathcal{A} \to \mathcal{V}$ $\mathcal{V}$-funktörüdür ve $f \cdot x$, @eq:enrc-dot içindeki nokta işlemidir.

## Tensörler ve kotensörler

*Buradan bölümün sonuna kadar $\mathcal{V}$ bir kapalı simetrik monoidal kategoridir.* Bir $S$ kümesi ve bir $V$ vektör uzayı, bütün $S \to V$ fonksiyonlarının $V^S$ uzayını verir. Bir $W \to V^S$ doğrusal dönüşümü, bir $S \to \operatorname{Hom}(W, V)$ fonksiyonudur. Bu bir kotensördür.

::: definition def:enrc-tensored (Tensörler ve kotensörler)
$\mathcal{B}$ bir $\mathcal{V}$-kategorisi, $b$, $\mathcal{B}$'nin bir nesnesi, $X$ de $\mathcal{V}$'nin bir nesnesi olsun.

$b$'nin $X$ ile bir *kotensörü*, bir $\varepsilon \colon X \to \mathcal{B}(X \pitchfork b, b)$ morfizmasıyla birlikte öyle bir $X \pitchfork b$ nesnesidir ki her $c$ nesnesi için $(\varepsilon \cdot 1) \circ \sigma$'nın devriği bir izomorfizmadır:
$$ \mathcal{B}(c, X \pitchfork b) \cong [X, \mathcal{B}(c, b)] . $$ {#eq:enrc-cotensor}
$b$'nin $X$ ile bir *tensörü*, bir $\eta \colon X \to \mathcal{B}(b, X \odot b)$ morfizmasıyla birlikte öyle bir $X \odot b$ nesnesidir ki her $c$ için $1 \cdot \eta$'nın devriği bir $\mathcal{B}(X \odot b, c) \cong [X, \mathcal{B}(b, c)]$ izomorfizmasıdır.

Bir $\mathcal{V}$-kategorisine, bütün tensörler varsa **tensörlü kategori** (tensored category), bütün kotensörler varsa **kotensörlü kategori** (cotensored category) denir.
:::

Morfizmalar diliyle, bir $Y \to \mathcal{B}(c, X \pitchfork b)$ morfizması bir $Y \otimes X \to \mathcal{B}(c, b)$ morfizmasıyla aynı şeydir.

::: example ex:enrc-cotensors (Kotensörler)
1. *Kümeler ve uzaylar.* $\mathcal{V} = \mathsf{Set}$ ve $\mathcal{B} = \mathsf{Vect}_K$ için $S \pitchfork V = V^S$ ve $S \odot V = \bigoplus_{s \in S} V$ olur. Kendi üzerinde $\mathsf{Vect}_K$ için $U \pitchfork V = [U, V]$ ve $U \odot V = U \otimes V$ olur.
2. *Taban.* Aynı biçimde her $\mathcal{V}$ içinde, $\varepsilon^\flat = \operatorname{ev} \circ \sigma$ ve $\eta^\flat = 1$ ile $X \pitchfork Y = [X, Y]$ ve $X \odot Y = X \otimes Y$ olur. Tensör için, $U$'dan her iki tarafa giden morfizmalar $U \otimes X \otimes Y \to c$ morfizmalarıdır. Kotensör için bunlar $U \otimes c \otimes X \to Y$ ve $U \otimes X \otimes c \to Y$ morfizmalarıdır ve simetri onları eşleştirir.
3. *Tek yönlü doğru.* $d(x, y) = (y - x)^+$ ile $\mathbb{R}$ üzerinde $0 \le r < \infty$ olsun. O zaman $r \pitchfork b = b - r$ olur, çünkü $((b - x)^+ - r)^+ = (b - r - x)^+$, $x$'ten $b - r$'ye uzaklıktır. Aynı biçimde $r \odot b = b + r$ olur. $r = \infty$ için bir kotensörün her $x$'ten uzaklığı $0$ olurdu ve böyle bir gerçek sayı yoktur.
:::

## Dönüşümlerin nesnesi

İki doğrusal funktör arasındaki doğal dönüşümler bir vektör uzayı oluşturur. Genel olarak onlar için $\mathcal{V}$'nin bir nesnesini isteriz. $X$'ten ona giden bir morfizma ne olmalıdır?

::: definition def:enrc-family ($X$ biçimli dönüşümler)
$F, G \colon \mathcal{A} \to \mathcal{B}$ birer $\mathcal{V}$-funktörü, $X$ de $\mathcal{V}$'nin bir nesnesi olsun. $F$'den $G$'ye *$X$ biçimli bir dönüşüm*, şu eşitliği sağlayan bir $\theta_a \colon X \to \mathcal{B}(F(a), G(a))$ ailesidir:
$$ \theta_b \cdot F_{a, b} = (G_{a, b} \cdot \theta_a) \circ \sigma_{X, \mathcal{A}(a, b)} \colon X \otimes \mathcal{A}(a, b) \to \mathcal{B}(F(a), G(b)) . $$ {#eq:enrc-family}
:::

$X = I$ için bu, bir $\mathcal{V}$-doğal dönüşümdür, çünkü $\sigma_{I, Y} = 1_Y$'dir.

::: proposition prop:enrc-functor-category (Zenginleştirilmiş funktör kategorisi)
$\mathcal{V}$ bütün küçük limitleri olan bir kapalı simetrik monoidal kategori, $\mathcal{A}$ küçük bir $\mathcal{V}$-kategorisi, $\mathcal{B}$ de bir $\mathcal{V}$-kategorisi olsun.

1. $F, G \colon \mathcal{A} \to \mathcal{B}$ $\mathcal{V}$-funktörleri için $\mathcal{V}$'nin öyle bir $[\mathcal{A}, \mathcal{B}](F, G)$ nesnesi ve $F$'den $G$'ye bu biçimde öyle bir $\omega$ dönüşümü vardır ki her $X$ biçimli dönüşüm, tam olarak bir $u \colon X \to [\mathcal{A}, \mathcal{B}](F, G)$ için $(\omega_a \circ u)_a$'dır. Bu nesne bir eşitleyicidir:
$$ [\mathcal{A}, \mathcal{B}](F, G) \to \prod_a \mathcal{B}(F(a), G(a)) \rightrightarrows \prod_{a, b} \, [\mathcal{A}(a, b), \mathcal{B}(F(a), G(b))] . $$ {#eq:enrc-equalizer}
2. $\mathcal{A} \to \mathcal{B}$ $\mathcal{V}$-funktörleri, bu hom nesneleriyle bir $[\mathcal{A}, \mathcal{B}]$ $\mathcal{V}$-kategorisi oluşturur. Bunun altta yatan kategorisi, $\mathcal{V}$-funktörlerinin ve $\mathcal{V}$-doğal dönüşümlerin kategorisidir.
:::

::: proof
İki okun $(a, b)$'deki bileşenleri, $\mathcal{B}(F(b), G(b))$ ve $\mathcal{B}(F(a), G(a))$ üzerine izdüşümlerden sonra, $1 \cdot F_{a, b}$ ve $(G_{a, b} \cdot 1) \circ \sigma$'nın devrikleri olsun. $X$'ten birinci çarpıma bir $\theta$ morfizması bir $\theta_a$ ailesidir. Onun iki bileşkesinin devrikleri, @eq:enrc-family eşitliğinin iki tarafıdır. Demek ki eşitleyiciye giden morfizmalar $X$ biçimli dönüşümlerdir ve bu, madde 1'dir.

Madde 2 için $\theta$, $F$'den $G$'ye $X$ biçimli, $\kappa$ da $G$'den $H$'ye $Y$ biçimli olsun. $\mathcal{A}(a, b)$ için $A$ yazarız. O zaman
$$ \begin{aligned} (\kappa_b \cdot \theta_b) \cdot F_{a, b} &= (\kappa_b \cdot G_{a, b} \cdot \theta_a) \circ (1_Y \otimes \sigma_{X, A}) \\ &= (H_{a, b} \cdot \kappa_a \cdot \theta_a) \circ (\sigma_{Y, A} \otimes 1_X) \circ (1_Y \otimes \sigma_{X, A}) = (H_{a, b} \cdot (\kappa_a \cdot \theta_a)) \circ \sigma_{Y \otimes X, A} , \end{aligned} $$
olur; son adım ikinci altıgendir. Demek ki $\kappa_a \cdot \theta_a$, $Y \otimes X$ biçimli bir dönüşümdür. İki evrensel aile için bu, madde 1 gereğince, $\omega_a \circ M = \omega_a \cdot \omega_a$ olan bir tek $M \colon [\mathcal{A}, \mathcal{B}](G, H) \otimes [\mathcal{A}, \mathcal{B}](F, G) \to [\mathcal{A}, \mathcal{B}](F, H)$ morfizması verir. $j_{F(a)}$ ailesi birimi verir. Aksiyomlar her $\omega_a$ ile bileşkeden sonra geçerlidir, çünkü $\mathcal{B}$ içinde geçerlidirler; dolayısıyla madde 1'deki teklik gereğince geçerlidirler. $X = I$ için madde 1 son ifadeyi verir.
:::

Çarpımlar nesneler ve nesne ikilileri üzerinden alınır, bu yüzden $\mathcal{A}$'nın küçük olması gerekir. Bölüm 8 bu nesneyi bir $\int_a \mathcal{B}(F(a), G(a))$ ucu olarak yazar. Lawvere metrik uzayları için eşitleyici bir koşul getirmez ve uzaklığı büyütmeyen iki $h, k \colon X \to Y$ dönüşümünün uzaklığı şudur:
$$ [X, Y](h, k) = \sup_{x \in X} d(h(x), k(x)) . $$ {#eq:enrc-sup}
Sınırlı gerçek değerli fonksiyonlar için bu, N3'teki düzgün uzaklıktır (@thm:ms-uniform-distance).

::: check chk:enrc-self
1. $X = \{\ast\}$ ve herhangi bir $Y$ Lawvere metrik uzayı için $[X, Y]$ uzayını bulun.
2. Bir $u$ doğruluk değerinin bir $v$ doğruluk değeriyle kotensörünü ve tensörünü bulun.
:::
