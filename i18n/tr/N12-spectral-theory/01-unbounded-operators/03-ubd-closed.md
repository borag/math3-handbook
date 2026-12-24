---
title: "Kapalı operatörler ve grafik normu"
source: content/N12-spectral-theory/01-unbounded-operators/03-ubd-closed.md
source_hash: "30495fa2"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Sınırsız bir operatör sürekli değildir, dolayısıyla tanım kümesindeki bir $x_n \to x$ dizisinin yakınsak bir $A x_n$ dizisi vermesi gerekmez. İstenebilecek en iyi şey, limit var olduğunda doğru olmasıdır. Bu, N7'nin kapalı operatörüdür (@def:omap-closed-operator): $\Gamma(A)$, $\mathcal{H} \oplus \mathcal{H}$'de kapalıysa $A$ kapalıdır. Diziler cinsinden, $A$'nın kapalı olması şu demektir:
$$ x_n \in D(A) , \quad x_n \to x , \quad A x_n \to y \qquad \Longrightarrow \qquad x \in D(A) \text{ ve } A x = y . $$ {#eq:ubd-closed-sequences}
$\mathcal{H}$'nin tamamında tanımlı, sınırlı bir operatör kapalıdır. Kapalı grafik teoremi (@thm:omap-closed-graph) gereğince $D(A) = \mathcal{H}$ olan kapalı bir operatör sınırlıdır.

## Grafik normu

::: definition def:ubd-graph-norm (Grafik normu)
$A$, $\mathcal{H}$'de bir operatör olsun. $D(A)$ üzerinde şöyle verilen norma $A$'nın **grafik normu** (graph norm) denir:
$$ \lVert x \rVert_A^2 = \lVert x \rVert^2 + \lVert A x \rVert^2 , $$ {#eq:ubd-graph-norm}
iç çarpımı $\langle x, y \rangle_A = \langle x, y \rangle + \langle A x, A y \rangle$'dir.
:::

$x \mapsto (x, A x)$ dönüşümü, $(D(A), \lVert \cdot \rVert_A)$'dan, $\mathcal{H} \oplus \mathcal{H}$'nin normunu taşıyan $\Gamma(A)$ üzerine doğrusal bir izometridir. Grafik normunda $A$, $D(A)$'dan $\mathcal{H}$'ye, normu en çok $1$ olan sınırlı bir dönüşümdür.

::: proposition prop:ubd-closed-graph-norm (Kapalı olmak, grafik normunda tam olmak demektir)
Bir $A$ operatörü, ancak ve ancak $D(A)$ grafik normunda tamsa kapalıdır. O zaman $(D(A), \langle \cdot, \cdot \rangle_A)$ bir Hilbert uzayıdır.
:::

::: proof
$(D(A), \lVert \cdot \rVert_A)$'dan $\Gamma(A)$ üzerine $x \mapsto (x, A x)$ izometrisi, $D(A)$'nın ancak ve ancak $\Gamma(A)$ tamsa, yani tam olan $\mathcal{H} \oplus \mathcal{H}$ uzayında kapalıysa tam olduğunu gösterir. Grafik normu $\langle \cdot, \cdot \rangle_A$'dan gelir.
:::

@fig:ubd-graph, köşegen bir operatörün grafiğini her seferinde bir koordinat için çiziyor.

::: figure fig:ubd-graph {fig=n12-ubd-graph width=0.7}
$\ell^2$ üzerinde $A e_k = k e_k$ operatörünün grafiği, $x$ ile $A x$'in $k$-inci koordinatlarının düzleminde: $k = 1, 2, 4, 8$ için $y = k x$ doğrusu. Doğrular $\{0\} \oplus \mathcal{H}$ düşey eksenine doğru döner, dolayısıyla $A$ sınırlı değildir; ama her biri bu eksenle yalnızca $0$'da kesişir.
:::

## Kapalı operatörler

::: example ex:ubd-multiplication-closed
Her $M_g$ çarpma operatörü kapalıdır. $f_n \in D(M_g)$ olsun ve $L^2$'de $f_n \to f$ ve $g f_n \to h$ olsun. @thm:lsp-riesz-fischer gereğince bir $f_{n_k}$ alt dizisi hemen her yerde $f$'ye yakınsar ve aynı teorem gereğince bunun bir alt dizisi için hemen her yerde $g f_{n_k} \to h$ olur. Bu alt dizi boyunca hemen her noktada $g f_{n_k} \to g f$'dir, dolayısıyla hemen her yerde $h = g f$ olur. Buradan $g f \in L^2$, $f \in D(M_g)$ ve $M_g f = h$ çıkar.
:::

Türev için, $u$'nun değerlerinin grafik normu cinsinden bir sınırına ihtiyacımız var. $u \in H^1(0, 1)$ ve $x, t \in [0, 1]$ için @eq:ubd-ftc, $u(x) = u(t) + \int_t^x u'$ verir. $t \in [0, 1]$ üzerinden integral alın ve $(0, 1)$ üzerinde $\lVert w \rVert_1 \le \lVert w \rVert_2$ eşitsizliğini kullanın:
$$ \max_{0 \le x \le 1} |u(x)| \le \int_0^1 |u| + \int_0^1 |u'| \le \lVert u \rVert_2 + \lVert u' \rVert_2 \le \sqrt 2 \, \lVert u \rVert_{A_{max}} . $$ {#eq:ubd-sup-bound}

::: example ex:ubd-derivative-closed
@eq:ubd-four-domains ile verilen $A_{max}$, $A_0$ ve $A_{per}$ operatörleri kapalıdır. $u_n \in H^1(0, 1)$ olsun ve $L^2(0, 1)$'de $u_n \to u$ ve $u_n' \to v$ olsun. O zaman $(u_n)$ grafik normunda bir Cauchy dizisidir ve @eq:ubd-sup-bound gereğince $[0, 1]$ üzerinde sürekli bir $\tilde u$ fonksiyonuna düzgün yakınsar. $L^2$'de $u_n \to u$ olduğundan hemen her yerde $\tilde u = u$'dur. Her $x$ için $\big| \int_0^x (u_n' - v) \big| \le \lVert u_n' - v \rVert_2 \to 0$ olur, dolayısıyla $u_n(x) = u_n(0) + \int_0^x u_n'$ dizisinin limiti şudur:
$$ \tilde u(x) = \tilde u(0) + \int_0^x v(t) \, dt . $$
Demek ki $u \in H^1(0, 1)$ ve $u' = v$ olur ve $A_{max}$ kapalıdır. Noktalardaki değerler yakınsar; dolayısıyla bütün $n$'ler için $u_n(0) = 0$ olması $u(0) = 0$ verir, $u_n(0) = u_n(1)$ de $u(0) = u(1)$ verir. Demek ki $A_0$ ve $A_{per}$ de kapalıdır.
:::

N7, aynısını maksimum normuyla $C[0, 1]$'de $C^1[0, 1]$ üzerindeki türev için ispatladı (@prop:omap-derivative-closed). Uzay önemlidir: $C^1[0, 1]$ üzerindeki türev $L^2(0, 1)$'de kapalı değildir (@exr:ubd-c1-not-closed).

::: example ex:ubd-cc-not-closed
$A_c$ operatörü kapalı değildir. $u(x) = x(1 - x)$ olsun; $u$, $D(A_0) \cap D(A_{per})$'dedir ama $C_c^\infty(0, 1)$'de değildir. $(-\infty, 1]$ üzerinde $\chi = 0$ ve $[2, \infty)$ üzerinde $\chi = 1$ olan pürüzsüz bir $\chi \colon \mathbb{R} \to [0, 1]$ seçin; $\chi_n(x) = \chi(n x) \chi(n (1 - x))$ ve $u_n = \chi_n u \in C_c^\infty(0, 1)$ olsun. O zaman $L^2$'de $u_n \to u$ olur ve şu geçerlidir:
$$ u_n' - u' = (\chi_n - 1) u' + \chi_n' u . $$
Birinci terim baskın yakınsaklık gereğince $0$'a yakınsar. İkincisi, $|\chi_n'| \le n \max |\chi'|$ ve $|u| \le \frac2n$ olan $[\frac1n, \frac2n] \cup [1 - \frac2n, 1 - \frac1n]$'nin dışında sıfırdır. Demek ki $\lVert \chi_n' u \rVert_2^2 \le \frac2n \cdot (2 \max |\chi'|)^2 \to 0$ olur. Buradan $A_c u_n \to u'$ çıkar, oysa $u \notin D(A_c)$'dir.
:::

@exr:ubd-closure-cc gereğince $\Gamma(A_c)$'nin kapanışı, $u(0) = u(1) = 0$ olan bütün $u \in H^1(0, 1)$ fonksiyonları üzerindeki türevin grafiğidir.

::: pitfall
“Kapalı” sözcüğü tanım kümesiyle değil grafikle ilgilidir ve kapalı bir operatörün sınırlı olması gerekmez: $L^2(\mathbb{R})$ üzerindeki $M_x$ kapalı ve sınırsızdır.
:::

::: check chk:ubd-closed
1. $A$ kapalı olsun. $\ker A$ neden kapalı bir alt uzaydır? $\operatorname{ran} A$ her zaman kapalı mıdır?
2. $A_{max}$ için $u(x) = e^{x}$'in grafik normunu hesaplayın.
:::
