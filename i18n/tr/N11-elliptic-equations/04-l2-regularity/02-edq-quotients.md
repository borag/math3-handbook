---
title: "Fark bölümleri"
source: content/N11-elliptic-equations/04-l2-regularity/02-edq-quotients.md
source_hash: "eaf8b87b"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kaydırılmış kopyalar

$e_k$, $k$ ekseninin birim vektörü ve $h \ne 0$ bir gerçek sayı olsun. Bir $u$ fonksiyonunun $k$ yönündeki, $h$ adımlı *fark bölümü* şudur:
$$ D_k^h u(x) = \frac{u(x + h e_k) - u(x)}{h} . $$ {#eq:edq-quotient}
İki noktanın da $u$'nun tanım kümesinde olduğu yerde tanımlıdır. $u$ fonksiyonunun türevi olması gerekmez. Kaydırılmış fonksiyon için $u^h(x) = u(x + h e_k)$ yazarız.

::: lemma lem:edq-rules (Fark bölümleri için kurallar)
1. $D_k^h (uv) = u^h \, D_k^h v + v \, D_k^h u$.
2. $u$'nun $\partial_i u$ zayıf türevi varsa, fark bölümlerinin tanımlı olduğu yerde $\partial_i (D_k^h u) = D_k^h (\partial_i u)$'dur.
3. $1 \le p \le \infty$, $u \in L^p(U)$ ve $v \in L^{p'}(U)$ olsun, $v$ kompakt bir $K \subset U$ kümesinin dışında $0$ olsun ve $0 < |h| < \operatorname{dist}(K, \partial U)$ olsun. $v$'yi $0$ ile genişletin. O zaman
$$ \int_U u \, D_k^h v \, dx = -\int_U v \, D_k^{-h} u \, dx . $$ {#eq:edq-parts}
:::

::: proof
*Madde 1.* $u^h v^h - uv = u^h (v^h - v) + v (u^h - u)$'dur. $h$ ile bölün.

*Madde 2.* Fonksiyonun kaydırılması zayıf türevini kaydırır.

*Madde 3.* $u(x) \, v(x + h e_k)$'nin integralinde $x \to x - h e_k$ yerine koymasını yapın. O zaman
$$ \int \frac{u(x) \, v(x + h e_k) - u(x) \, v(x)}{h} \, dx = \int v(x) \, \frac{u(x - h e_k) - u(x)}{h} \, dx = -\int v \, D_k^{-h} u \, dx . $$
Birinci integralde, $x$ ya da $x + h e_k$ noktası $K$'de olmadıkça hem $v$ hem $v^h$ $0$'dır; $K$'de olduğunda ise iki nokta da $U$'dadır.
:::

Kural 3, fark bölümleri için kısmi integrasyondur. Kural 1, çarpım kuralından yalnızca bir kaydırmayla ayrılır.

## Bir zayıf türev için bir test

::: proposition prop:edq-quotients (Fark bölümleri ve zayıf türevler)
1. $1 \le p < \infty$ ve $u \in W^{1,p}(U)$ olsun. $V \subset U$ açık ve $h \ne 0$ öyle olsun ki, her $x \in V$ için $x$'ten $x + h e_k$'ye giden doğru parçası $U$'nun içinde kalsın. O zaman
$$ \lVert D_k^h u \rVert_{L^p(V)} \le \lVert \partial_k u \rVert_{L^p(U)} . $$ {#eq:edq-easy}
2. $1 < p < \infty$ ve $u \in L^p(U)$ olsun. Öyle bir $K$ sabiti olduğunu varsayın ki, her açık $V \Subset U$ ve bütün küçük $|h| > 0$ için $\lVert D_k^h u \rVert_{L^p(V)} \le K$ olsun. O zaman $u$'nun bir $\partial_k u \in L^p(U)$ zayıf türevi vardır ve $\lVert \partial_k u \rVert_{L^p(U)} \le K$'dir.
:::

::: proof
*Madde 1.* $h$ sabit tutulduğunda iki taraf da $u \in W^{1,p}(U)$'ya göre süreklidir. Demek ki Meyers-Serrin teoremi (@thm:esb-meyers-serrin) gereğince $u \in C^\infty(U)$ olduğunu varsayabiliriz. $x \in V$ için, Hölder eşitsizliği gereğince
$$ D_k^h u(x) = \int_0^1 \partial_k u(x + t h e_k) \, dt , \qquad |D_k^h u(x)|^p \le \int_0^1 |\partial_k u(x + t h e_k)|^p \, dt $$
olur. $V$ üzerinden integral alın ve integrallerin sırasını değiştirin. Her $t$ için $V$ üzerindeki integral en çok $\lVert \partial_k u \rVert_{L^p(U)}^p$'dir.

*Madde 2.* $\varphi \in C_c^\infty(U)$ olsun ve $V \Subset U$, $\varphi$'nin desteğini içeren bir açık küme olsun. $h \to 0$ iken $D_k^{-h} \varphi$ fonksiyonları $\partial_k \varphi$'ye düzgün yakınsar ve $U$'nun ortak bir kompakt alt kümesinin dışında sıfırdır. Demek ki @eq:edq-parts gereğince
$$ \Big| \int_U u \, \partial_k \varphi \, dx \Big| = \lim_{h \to 0} \Big| \int_U u \, D_k^{-h} \varphi \, dx \Big| = \lim_{h \to 0} \Big| \int_V \varphi \, D_k^h u \, dx \Big| \le K \lVert \varphi \rVert_{L^{p'}(U)} . $$
$p' < \infty$ olduğundan $\varphi$ fonksiyonları $L^{p'}(U)$'da yoğundur. Demek ki $\varphi \mapsto -\int_U u \, \partial_k \varphi \, dx$, $L^{p'}(U)$ üzerinde, normu en çok $K$ olan sınırlı bir doğrusal fonksiyonele genişler. @thm:refl-lp-dual gereğince bu fonksiyonel, $g \in L^p(U)$ ve $\lVert g \rVert_{L^p(U)} \le K$ ile $\varphi \mapsto \int_U g \varphi \, dx$'tir. Bu, $g = \partial_k u$ demektir.
:::

Düzenliliğin bu önermeyle ispatlanmasına **fark bölümü yöntemi** (difference quotient method) denir: denklemi çözümün fark bölümleriyle test edin, $h$ içermeyen bir sınır elde edin ve 2. maddeyi kullanın.

::: example ex:edq-step (Bir köşe ve bir basamak)
$U = (-1, 1)$ üzerinde $u(x) = |x|$ olsun ve $x > 0$ için $s(x) = 1$, $x < 0$ için $s(x) = 0$ olsun. Küçük $h > 0$ için $D^h u$ fark bölümü $(-h, 0)$ aralığında $-1$'den $1$'e gider, dolayısıyla $1$ ile sınırlıdır. $p < \infty$ olan her $L^p$'de $\operatorname{sign} x$ zayıf türevine yakınsar. $D^h s$ fark bölümü $(-h, 0)$ üzerinde $\frac1h$, başka yerde $0$'dır (@fig:edq-quotient). Demek ki
$$ \lVert D^h s \rVert_{L^p} = h^{1/p - 1} . $$
$p > 1$ için bu sınırlı değildir ve gerçekten de $s \notin W^{1,p}$'dir. $p = 1$ için her $h$ için $1$'e eşittir. Ama $s$'nin $L^1$'de zayıf türevi yoktur. Demek ki 2. madde $p = 1$ için yanlıştır. İspata bakarsak, $L^\infty$ üzerindeki sınırlı fonksiyoneller $L^1$'deki fonksiyonlar olmak zorunda değildir.
:::

::: figure fig:edq-quotient {fig=n11-edq-quotient width=0.95}
Adımları $h = 0.4$, $0.2$ ve $0.1$ olan fark bölümleri. (a) $|x|$ için $-1$ ile $1$ arasında kalırlar ve işarete yakınsarlar. (b) Bir basamak için, yüksekliği $\frac1h$ ve genişliği $h$ olan dikdörtgenlerdir. Alan her zaman $1$'dir.
:::

$p = \infty$ için 2. madde doğrudur: fark bölümleri bütün yönlerde sınırlı olan bir fonksiyon, $U$ içindeki her yuvar üzerinde, bir Lipschitz fonksiyonuna hemen her yerde eşittir ve @prop:esb-lipschitz uygulanır.

::: pitfall pit:edq-one-sequence (Kümeye bağlı olan bir sınır)
2\. maddede $K$ sabiti $V$'ye bağlı olmamalıdır. Sınır $V$'ye bağlıysa her $V \Subset U$ için $\partial_k u \in L^p(V)$ elde ederiz ve $\partial U$'nun yakınındaki davranış hakkında hiçbir şey elde etmeyiz. $(0, 1)$ üzerinde $\log x$ fonksiyonu $p = 2$ için bir örnektir: fark bölümleri her $(\delta, 1 - \delta)$ aralığı üzerinde sınırlıdır.
:::

::: check chk:edq-quotients
1. $\mathbb{R}$ üzerinde $u(x) = x^2$ için $D^h u$'yu ve limitini hesaplayın.
2. 1\. maddede $U$, $\{ x_n > 0 \}$ yarı uzayı ve $k < n$ olsun. Hangi $V$ kümelerine izin vardır?
3. 2\. maddenin ispatı $p > 1$ olmasını nerede kullanır?
4. $u \in L^2(\mathbb{R}^n)$ olsun ve yalnızca $h = 1, \frac12, \frac14, \dots$ için $\lVert D_k^{h} u \rVert \le 5$ olsun. $\partial_k u \in L^2$ midir?
:::
