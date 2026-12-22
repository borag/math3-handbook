---
title: "Üç boyutlu Lie cebirleri"
source: content/A9-lie-algebras/03-nilpotent-solvable/07-nsol-low-dimension.md
source_hash: "1188a9bb"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bölüm 1, $2$ boyutlu iki Lie cebirini buldu: değişmeli olanı ve $[x, y] = y$ olan cebiri. İkisi de çözülebilirdir. $\mathbb{C}$ üzerinde $3$ boyutta, bu bölümün teoremleri bütün Lie cebirlerini $[L, L]$'nin boyutuna göre sıralar (@fig:nsol-dim-three). Listede, taban vektörlerinin verilmeyen parantezleri, $[u, v] = -[v, u]$ kuralından çıkanlar dışında, $0$'dır.

::: proposition prop:nsol-dim-three (Üç boyutlu Lie cebirleri) {lean="none: a classification up to isomorphism; Mathlib has no classification of Lie algebras of dimension three"}
$L$, $\mathbb{C}$ üzerinde $3$ boyutlu bir Lie cebiri olsun. O zaman $L$, her birinin tabanı $x, y, z$ olan aşağıdaki cebirlerden birine ve yalnız birine izomorftur.

1. $\dim [L, L] = 0$: değişmeli cebir.
2. $\dim [L, L] = 1$ ve $[L, L] \subseteq Z(L)$: $[x, y] = z$ olan Heisenberg cebiri.
3. $\dim [L, L] = 1$ ve $[L, L] \not\subseteq Z(L)$: $[x, y] = y$ olan cebir ile merkezî $\mathbb{C}z$ doğrusu.
4. $\dim [L, L] = 2$: ya bir $\mu \ne 0$ için $[x, y] = y$ ve $[x, z] = \mu z$ olan $L_\mu$ cebiri ya da $[x, y] = y$ ve $[x, z] = y + z$ olan cebir. Burada $L_\mu$, $L_\nu$'ye ancak ve ancak $\nu = \mu$ ya da $\nu = 1/\mu$ ise izomorftur.
5. $\dim [L, L] = 3$: $\mathfrak{sl}_2$ cebiri.
:::

::: figure fig:nsol-dim-three {fig=a9-nsol-dim-three width=0.95}
$\mathbb{C}$ üzerindeki $3$ boyutlu Lie cebirleri, $[L, L]$'nin $0$, $1$, $2$ ya da $3$ olan boyutuna göre beş sütunda; boyut $1$'in sütunu ikiye ayrılmıştır. Her kutu, bir $x, y, z$ tabanının sıfırdan farklı parantezlerini verir. Boyut $2$'nin sütununda, her $\{\mu, 1/\mu\}$ çifti için yalnız bir cebir içeren $L_\mu$ ailesi ve bir Jordan bloğu olan cebir vardır.
:::

::: proof
Her cebir vardır. Bölüm 1 değişmeli cebiri, $\mathfrak{sl}_2$'yi ve $\mathfrak{n}_3$ Heisenberg cebirini verir. Madde 3'ün cebiri, $\mathfrak{gl}_3$'te $E_{11}, E_{12}, E_{33}$'ün gerdiği uzaydır. Madde 4 için $\varphi$ tersinir bir $2 \times 2$ matris olsun ve $x$, $\mathfrak{gl}_3$'te, sol üst köşesinde $\varphi$, başka her yerde $0$ olan blok matris olsun. O zaman $[x, E_{13}]$ ve $[x, E_{23}]$, $3$. sütuna yerleştirilmiş $\varphi e_1$ ve $\varphi e_2$ sütunlarıdır. $\varphi = \operatorname{diag}(1, \mu)$ ile bu $L_\mu$'yü, $\varphi = \begin{pmatrix} 1 & 1 \\ 0 & 1 \end{pmatrix}$ ile de son cebiri verir. Her biri $\mathfrak{gl}_3$'ün bir alt cebiridir, dolayısıyla Jacobi özdeşliği geçerlidir. Bir izomorfizma $[L, L]$'yi $[L, L]$ üzerine, $Z(L)$'yi $Z(L)$ üzerine götürür, dolayısıyla farklı maddelerdeki cebirler izomorf değildir.

Madde 2 ve madde 3. $[L, L] = \mathbb{C}z$ olsun. $z$ merkezî ise onu bir $x, y, z$ tabanına genişletin. O zaman $c \ne 0$ olmak üzere $[x, y] = cz$'dir, yoksa bütün parantezler sıfır olurdu. $z$'nin yerine $cz$ koymak Heisenberg cebirini verir. $y$ merkezî olmamak üzere $[L, L] = \mathbb{C}y$ ise $[x, y] \ne 0$ olan bir $x$ seçin. O zaman $a \ne 0$ olmak üzere $[x, y] = ay$'dir ve $[x, y] = y$ olsun diye $x$'in yerine $x/a$ koyarız. $[x, w] = by$ ve $[y, w] = cy$ olmak üzere bir $x, y, w$ tabanına genişletin. O zaman $z = w + cx - by$ için $[x, z] = by - by = 0$ ve $[y, z] = cy + c[y, x] = cy - cy = 0$ olur. Demek ki $z$ merkezîdir.

Madde 4. $D = [L, L]$'nin boyutu $2$ olsun. $2$ boyutlu iki Lie cebiri de çözülebilirdir ve $L/D$ değişmelidir, dolayısıyla @prop:nsol-solvable-closed gereğince $L$ çözülebilirdir. @cor:nsol-derived-nilpotent gereğince $D$ nilpotenttir. $[x, y] = y$ olan cebir nilpotent değildir, çünkü alt merkezî serisi $\mathbb{C}y$'de kalır. Demek ki $D$ değişmelidir. Bir $x \notin D$ seçin. O zaman $L = \mathbb{C}x + D$ olur ve $[L, L]$'yi $[x, D]$ ve $[D, D] = 0$ gerer. Demek ki $\varphi = \operatorname{ad} x|_D$, $D$'yi $D$ üzerine götürür ve tersinirdir. $s \ne 0$ ve $d \in D$ olmak üzere başka bir $x' = sx + d$ seçimi, $D$ değişmeli olduğundan, $\operatorname{ad} x'|_D = s\varphi$ verir. Jordan biçimi gereğince (A2, Bölüm 6), $D$'nin bir $y, z$ tabanı $\varphi$'ye $\operatorname{diag}(\alpha, \beta)$ matrisini ya da özdeğeri $\alpha$ olan tek bir Jordan bloğunu verir; burada $\alpha \ne 0$'dır. $x$'in yerine $x/\alpha$ koymak, $\mu = \beta/\alpha$ ile $L_\mu$'yü verir. Jordan durumunda $x$'in yerine $x/\alpha$, $z$'nin yerine $\alpha z$ koymak son cebiri verir. Şimdi $\theta \colon L_\mu \to L_\nu$ bir izomorfizma olsun. $D$'yi $D$ üzerine, $x$'i de bir $sx + d$'ye götürür, dolayısıyla $s\varphi_\nu$ ve $\varphi_\mu$ eşleniktir. Özdeğerleri aynıdır: $\{s, s\nu\} = \{1, \mu\}$. Demek ki ya $s = 1$ ve $\nu = \mu$'dür ya da $s = \mu$ ve $\nu = 1/\mu$'dür. Tersine, $L_\mu$'de $x/\mu, z, y$ tabanının parantezleri $L_{1/\mu}$'nünkilerdir. Jordan bloğu, eşleme ve ölçekleme altında bir Jordan bloğu olarak kalır, dolayısıyla son cebir hiçbir $L_\mu$ değildir.

Madde 5. $[L, L] = L$ olsun. O zaman $L^1 = L$'dir, dolayısıyla $L$ nilpotent değildir ve @thm:nsol-engel gereğince bir $x \in L$ için $\operatorname{ad} x$ nilpotent değildir. Her $\operatorname{ad} u$'nun izi $0$'dır, çünkü $\operatorname{ad}[a, b] = [\operatorname{ad} a, \operatorname{ad} b]$'nin izi $0$'dır ve parantezler $L$'yi gerer. Ayrıca $\operatorname{ad} x(x) = 0$'dır, dolayısıyla $\operatorname{ad} x$'in özdeğerleri, $\alpha + \beta = 0$ olmak üzere $0, \alpha, \beta$'dır. $\alpha = 0$ ise bütün özdeğerler $0$'dır ve Cayley-Hamilton teoremi gereğince $\operatorname{ad} x$ nilpotenttir. Demek ki $\alpha \ne 0$'dır ve $0, \alpha, -\alpha$ özdeğerlerinin üçü birbirinden farklıdır. $[x, y] = \alpha y$ ve $[x, z] = -\alpha z$ olan $x, y, z$ özvektörlerini alın. Jacobi özdeşliği gereğince

$$
[x, [y, z]] = [[x, y], z] + [y, [x, z]] = \alpha[y, z] - \alpha[y, z] = 0,
$$

olur, dolayısıyla $[y, z] \in \mathbb{C}x$ olur; bu doğru $\operatorname{ad} x$'in çekirdeğidir. $[y, z] = cx$ yazın. Burada $c \ne 0$'dır, yoksa $[L, L]$, $y$ ve $z$'nin gerdiği uzayın içinde olurdu. $h = 2x/\alpha$, $e = y$ ve $f = 2z/(c\alpha)$ alın. O zaman $[h, e] = 2e$, $[h, f] = -2f$ ve $[e, f] = 2cx/(c\alpha) = h$ olur; bunlar $\mathfrak{sl}_2$'nin parantezleridir.
:::

Demek ki $\mathfrak{sl}_2$, $\mathbb{C}$ üzerinde çözülebilir olmayan biricik $3$ boyutlu Lie cebiridir.

::: example ex:nsol-dim-three-examples (Bir cebiri listede bulma)
$\mathfrak{b}_2$ cebiri için $[\mathfrak{b}_2, \mathfrak{b}_2] = \mathbb{C}E_{12}$'dir ve $E_{12}$ merkezî değildir. Demek ki cebir madde 3'tedir. Madde 3'ün ispatı $x = E_{11}$ ve $y = E_{12}$ ile başlar. O zaman $w = E_{22}$ için $[x, w] = 0$ ve $[y, w] = E_{12}$'dir, dolayısıyla $b = 0$ ve $c = 1$'dir ve merkezî eleman $z = E_{22} + E_{11}$'dir.
:::

::: check chk:nsol-low-dimension
1. $L_1$, @prop:nsol-dim-three önermesinin hangi maddesindedir? Orada $D$ üzerinde $\operatorname{ad} x$ nedir?
2. $L_\mu$ cebiri için $Z(L)$'yi bulun.
3. Listedeki cebirlerin hangileri nilpotenttir?
:::
