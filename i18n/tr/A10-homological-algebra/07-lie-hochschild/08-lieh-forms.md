---
title: "Polinom halkaları ve formlar"
source: content/A10-homological-algebra/07-lie-hochschild/08-lieh-forms.md
source_hash: "675f9d81"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Hochschild homolojisi

Bir $M$ çift modülü, $m(a \otimes b) = bma$ ile bir sağ $A^e$-modülüdür de. $A$'nın **Hochschild homolojisi** (Hochschild homology) şudur:
$$ HH_n(A, M) = \operatorname{Tor}_n^{A^e}(M, A), \qquad HH_n(A) = HH_n(A, A) . $$ {#eq:lieh-homology}
@eq:lieh-bar çözülümüyle bu, terimleri $M \otimes_k A^{\otimes n}$ ve diferansiyeli aşağıdaki olan kompleksin homolojisidir:
$$ \begin{aligned} b(m \otimes a_1 \otimes \dots \otimes a_n) = {} & ma_1 \otimes a_2 \otimes \dots \otimes a_n + \sum_{i=1}^{n-1} (-1)^i m \otimes \dots \otimes a_ia_{i+1} \otimes \dots \\ & + (-1)^n a_nm \otimes a_1 \otimes \dots \otimes a_{n-1} . \end{aligned} $$ {#eq:lieh-b-homology}
$n = 1$ için bu, $m \otimes a \mapsto ma - am$'dir. Demek ki $HH_0(A) = A/[A, A]$'dır; burada $[A, A]$, bütün $ab - ba$'ların gerdiği uzaydır. Matrisler için bu, izdir (@exr:lieh-trace).

## Polinom halkaları

::: theorem thm:lieh-polynomial (Polinom halkaları) {lean="none: the statement uses Hochschild cohomology, which Mathlib does not have"}
$S = k[x_1, \dots, x_n]$ olsun. O zaman her $q$ için $HH_q(S)$ ve $HH^q(S)$, $S \otimes_k \Lambda^q(k^n)$'ye izomorftur. Demek ki bunlar, rankı $\binom{n}{q}$ olan serbest $S$-modülleridir.
:::

::: proof
$S^e = S \otimes_k S = k[x_1, \dots, x_n, y_1, \dots, y_n]$'dir; burada $y_i$, ikinci çarpandaki $x_i$'dir. $S^e \to S$ çarpımı örtendir ve çekirdeğini $x_1 - y_1, \dots, x_n - y_n$ üretir. Bu elemanlar ve $y_1, \dots, y_n$ yine bir polinom halkasının değişkenleridir, dolayısıyla bir düzenli dizidir. @thm:exto-koszul-regular gereğince bunların $K$ Koszul kompleksi, $K_q = S^e \otimes_k \Lambda^q(k^n)$ ile, $S$'nin serbest $S^e$-modülleriyle bir çözülümüdür. $S$ modülü üzerinde her $x_i - y_i$, $0$ olarak etki eder. Demek ki $S \otimes_{S^e} K$'nin ve $\operatorname{Hom}_{S^e}(K, S)$'nin bütün diferansiyelleri $0$'dır.
:::

Homoloji durumunda $k^n$'nin tabanı için $dx_1, \dots, dx_n$ yazın. O zaman $HH_q(S)$'nin bir elemanı, @fig:lieh-koszul içindeki gibi, $g \in S$ olmak üzere bir $\sum g\,dx_{i_1} \wedge \dots \wedge dx_{i_q}$ *diferansiyel formu*dur. $HH^1(S)$'nin tabanı $\partial/\partial x_i$ türetmelerinden oluşur.

::: figure fig:lieh-koszul {fig=a10-lieh-koszul width=0.9}
$S = k[x_1, x_2]$'nin $S \otimes_k S$ üzerindeki Koszul çözülümü; $u_i = x_i - y_i$'dir. $S$ ile tensör çarpımından sonra her $u_i$, $0$'dır ve terimler fonksiyonlar, $1$ dereceli formlar ve $2$ dereceli formlardır.
:::

Denklemlerin sıfırları pürüzsüz bir varyete oluşturduğunda da aynısı doğrudur. $A = k[x_1, \dots, x_n]/(f_1, \dots, f_c)$ olsun ve $(\partial f_i/\partial x_j)$ matrisinin $c$ boyutundaki minörlerinin $A$ idealini ürettiğini varsayın. $\Omega^1_A$, üreteçleri $dx_1, \dots, dx_n$ ve bağıntıları $\sum_j (\partial f_i/\partial x_j)\,dx_j = 0$ olan $A$-modülü olsun. $a \in A$ için $da = \sum_j (\partial a/\partial x_j)\,dx_j$ olsun.

::: theorem thm:lieh-hkr (Hochschild, Kostant ve Rosenberg) {lean="none: the statement uses Hochschild cohomology, which Mathlib does not have"}
Yukarıdaki gibi bir $A$ için
$$ a_0\,da_1 \wedge \dots \wedge da_q \mapsto \sum_{\pi} \operatorname{sgn}(\pi)\, a_0 \otimes a_{\pi(1)} \otimes \dots \otimes a_{\pi(q)} , $$ {#eq:lieh-hkr}
dönüşümü, toplam $1, \dots, q$'nun bütün $\pi$ permütasyonları üzerinden alınmak üzere, her $q \geq 0$ için bir $\Lambda^q_A(\Omega^1_A) \to HH_q(A)$ izomorfizması verir.
:::

Bu teoremi ispatlamıyoruz. İlk ispat [@hochschildkostantrosenberg1962] içindedir ve [@loday1998, Kısım 3.4] pürüzsüz cebirler için bir ispat verir.

## Katlılığı iki olan bir nokta

$A = k[x]/(x^2)$ cebiri türevler üzerindeki koşulu sağlamaz, çünkü $2x$, $A$'yı üretmez.

::: proposition prop:lieh-dual-numbers (Dual sayılar) {lean="none: the statement uses Hochschild cohomology, which Mathlib does not have"}
$A = k[x]/(x^2)$ olsun. $k$'de $2 \neq 0$ ise $HH^0(A), HH^1(A), HH^2(A), \dots$'nin boyutları $2, 1, 1, 1, \dots$'dir. $k$'de $2 = 0$ ise $2, 2, 2, 2, \dots$'dir. $HH_n(A)$ gruplarının boyutları da aynıdır.
:::

::: proof
Burada $A^e = k[x, y]/(x^2, y^2)$'dir ve boyutu $4$'tür. $(x - y)(x + y) = 0$'dır. $(x - y)$ ve $(x + y)$ ideallerinin her birinin boyutu $2$'dir; tabanları $x - y, xy$ ve $x + y, xy$'dir. Demek ki $x - y$'nin çekirdeğinin boyutu $4 - 2 = 2$'dir ve bu çekirdek $(x + y)$'yi içerir, dolayısıyla $(x + y)$'dir. Aynı biçimde $x + y$'nin çekirdeği $(x - y)$'dir. $A^e \to A$'nın çekirdeği $(x - y)$'dir. Demek ki
$$ \cdots \xrightarrow{x - y} A^e \xrightarrow{x + y} A^e \xrightarrow{x - y} A^e \to A \to 0 $$ {#eq:lieh-periodic}
bir serbest çözülümdür. $A$ üzerinde $x - y$ elemanı $0$ olarak, $x + y$ ise $2x$ olarak etki eder. Demek ki $\operatorname{Hom}_{A^e}(-, A)$, dönüşümleri $0, 2x, 0, 2x, \dots$ olan $A \to A \to A \to \cdots$ kompleksini verir ve $A$ ile tensör çarpımı aynı dönüşümleri öteki yönde verir. $2 \neq 0$ ise $2x$'in çekirdeği de görüntüsü de, boyutu $1$ olan $kx$'tir. $2 = 0$ ise bütün dönüşümler $0$'dır.
:::

::: algorithm alg:lieh-hochschild (Yapı sabitlerinden Hochschild kohomolojisi)
Girdi: $A$'nın bir $e_1, \dots, e_r$ tabanı için $e_ie_j = \sum_l c_{ij}^le_l$ olan $c_{ij}^l$ sayıları ve bir $N$ derecesi. Çıktı: $n \leq N$ için $\dim HH^n(A)$.

1. $n \leq N + 1$ için $(I, l)$ ikililerini numaralandırın; burada $I$, $1$'den $r$'ye kadar olan indislerin $n$ uzunluğunda bir listesidir. Bir $f$ kozinciri, $f(e_{i_1}, \dots, e_{i_n})$'deki $e_l$ katsayılarının listesidir. Bunlardan $r^{n+1}$ tane vardır.
2. $n \leq N$ için $b\colon C^n \to C^{n+1}$'in matrisini @eq:lieh-b ile yazın.
3. $r_n$ rankları ve $r_{-1} = 0$ ile, her $n$ için $r^{n+1} - r_n - r_{n-1}$'i döndürün.
:::

Matrisin $r^{n+2}$ satırı vardır, dolayısıyla bu, küçük durumlar içindir. `examples/A10/lieh` paketinin `Hochschild` fonksiyonu $\mathbb{Q}$ üzerinde şunları verir:

| Cebir | $HH^0$ | $HH^1$ | $HH^2$ | $HH^3$ |
| --- | --- | --- | --- | --- |
| $k \times k$ | 2 | 0 | 0 | 0 |
| $k[x]/(x^2)$ | 2 | 1 | 1 | 1 |
| $k[x]/(x^2 - 1)$ | 2 | 0 | 0 | 0 |
| $M_2(k)$ | 1 | 0 | 0 | 0 |

::: check chk:lieh-forms
1. Üst üçgen $2 \times 2$ matrisler için $HH_0(A)$'yı hesaplayın.
2. @eq:lieh-hkr, $S = k[x]$ ve $q = 1$ için ne verir?
3. Karakteristik $2$'de $k[x]/(x^2 - 1)$'in $\dim HH^n$'sini her $n$ için bulun.
:::
