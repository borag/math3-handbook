---
title: Spektral teorem
source: content/N12-spectral-theory/04-unbounded-spectral-theorem/03-spub-theorem.md
source_hash: "ec621020"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

İspat, izdüşüm değerli bir ölçüyü bir uzaydan ötekine taşır. $X$ ve $Y$, $\mathbb{R}$, $\mathbb{C}$ ya da $\mathbb{R}^n$ olsun, $E$, $X$ üzerinde izdüşüm değerli bir ölçü ve $\varphi \colon X \to Y$ bir Borel dönüşümü olsun. $E$'nin $\varphi$ altındaki görüntüsü, $\Omega \subseteq Y$ Borel kümeleri için $(\varphi_* E)(\Omega) = E(\varphi^{-1}(\Omega))$'dır.

::: lemma lem:spub-image (Değişken değişimi)
$\varphi_* E$, $Y$ üzerinde izdüşüm değerli bir ölçüdür, spektral ölçüleri $E$'ninkilerin $\varphi_* \mu_x$ görüntüleridir ve $Y$ üzerindeki her $f$ Borel fonksiyonu için, iki tarafta tanım kümesi aynı olmak üzere, $\int f \, d(\varphi_* E) = \int (f \circ \varphi) \, dE$ olur. $\psi \colon Y \to Z$ bir Borel dönüşümüyse $\psi_* (\varphi_* E) = (\psi \circ \varphi)_* E$'dir.
:::

::: proof
Ters görüntüler tümleyenleri ve ayrık birleşimleri korur, dolayısıyla $\varphi_* E$, @def:spbd-pvm tanımını sağlar ve $\langle x, E(\varphi^{-1}(\Omega)) x \rangle = \mu_x(\varphi^{-1}(\Omega))$ olur. $f = \chi_\Omega$ için formül tanımdır, basit $f$ için doğrusallıkla, sınırlı $f$ için düzgün limitlerle ve @eq:spbd-pvm-norm ile çıkar. Genel $f$ için $\int |f|^2 \, d(\varphi_* \mu_x) = \int |f \circ \varphi|^2 \, d\mu_x$'tir, dolayısıyla @prop:spub-integral önermesindeki tanım kümeleri aynıdır ve $f \chi_{\{ |f| \le n \}}$ kesmelerinin $\varphi$ ile bileşkeleri $f \circ \varphi$'nin kesmeleridir. Son ifade, $(\psi \circ \varphi)^{-1}(\Omega) = \varphi^{-1}(\psi^{-1}(\Omega))$ olduğundan geçerlidir.
:::

Şimdi $A$ öz-eşlenik olsun. @prop:sadj-cayley gereğince $V = (A - i)(A + i)^{-1}$ Cayley dönüşümü üniterdir, $1 - V$ birebirdir, görüntüsü $D(A)$'dır ve şu geçerlidir:
$$ A (1 - V) y = i (1 + V) y \qquad \text{şu vektörlerin her biri için: } y \in \mathcal{H} . $$ {#eq:spub-cayley-inverse}
$\varphi(t) = (t - i)/(t + i)$ dönüşümü $\mathbb{R}$'yi, $\mathbb{T}$ birim çemberinin $1$ çıkarılmış hâli üzerine birebir götürür; tersi $\psi(w) = i (1 + w)/(1 - w)$'dir. Teorem ispatlandıktan sonra @prop:spub-spectrum-support, $\varphi$'nin $\sigma(A)$'yı $\sigma(V) \setminus \{ 1 \}$ üzerine götürdüğünü gösterir (@fig:spub-cayley). $\tilde \psi \colon \mathbb{C} \to \mathbb{R}$, $\mathbb{T} \setminus \{ 1 \}$ üzerinde $\psi$, başka yerlerde $0$ olsun. Bu bir Borel dönüşümüdür ve $\tilde \psi \circ \varphi$, $\mathbb{R}$'nin birim dönüşümüdür.

::: figure fig:spub-cayley {fig=n12-spub-cayley width=0.95}
$\varphi(t) = (t - i)/(t + i)$ Cayley dönüşümü. (a) Gerçek sayı doğrusu; $-\frac{d^2}{dx^2}$'nin $[0, \infty)$ spektrumu kalın çizilmiştir, $-1$, $0$, $1$, $3$ noktaları işaretlidir. (b) Birim çember. $\varphi$, $[0, \infty)$'u $-1$'den $1$'e giden alt yarım çember üzerine, $-1$, $0$, $1$'i de $i$, $-1$, $-i$'ye götürür. $\pm \infty$'un görüntüsü olan $1$ noktası içi boş bir nokta olarak çizilmiştir: Cayley dönüşümünün hiçbir zaman özdeğeri değildir.
:::

::: theorem thm:spub-spectral (Öz-eşlenik operatörler için spektral teorem)
$A$, $\mathcal{H}$ içinde öz-eşlenik bir operatör olsun. $\mathbb{R}$ üzerinde öyle tek bir $E$ izdüşüm değerli ölçüsü vardır ki
$$ A = \int \lambda \, dE(\lambda) , $$ {#eq:spub-spectral}
eşitliği, @prop:spub-integral önermesindeki anlamda geçerlidir. Özel olarak $D(A) = \{ x : \int \lambda^2 \, d\mu_x(\lambda) < \infty \}$ ve $x \in D(A)$ için $\lVert A x \rVert^2 = \int \lambda^2 \, d\mu_x$'tir.
:::

::: proof
*Çember.* $V$ üniter olduğundan @thm:spbd-normal gereğince, $\mathbb{C}$ üzerinde, desteği $\sigma(V) \subseteq \mathbb{T}$ olan izdüşüm değerli bir $F$ ölçüsü için $V = \int w \, dF(w)$'dir. $y = F(\{1\}) x$ olsun. O zaman $V y = \int w \chi_{\{1\}}(w) \, dF(w) \, x = F(\{1\}) x = y$'dir, dolayısıyla $(1 - V) y = 0$ ve $y = 0$ olur. Buradan $F(\{1\}) = 0$ çıkar ve $F$, $\mathbb{T} \setminus \{ 1 \}$ üzerinde taşınır.

*Doğru.* $E = \tilde \psi_* F$ olsun; bu, @lem:spub-image gereğince $\mathbb{R}$ üzerinde izdüşüm değerli bir ölçüdür. $T = \int \lambda \, dE(\lambda) = \int \tilde \psi \, dF$ olsun. $\tilde \psi$ gerçek olduğundan @prop:spub-integral gereğince $T$ öz-eşleniktir. $A \subset T$ olduğunu gösterelim. $x \in D(A)$ olsun, yani bir $y$ için $x = (1 - V) y = \int (1 - w) \, dF(w) \, y$ olsun. $w \in \mathbb{T} \setminus \{1\}$ için $\tilde \psi(w) (1 - w) = i (1 + w)$'dir. Demek ki, sınırlı $1 - w$ fonksiyonuyla @prop:spub-integral önermesinin 3. maddesi gereğince ve $F(\{1\}) = 0$ ile @eq:spub-cayley-inverse kullanılarak $T x = \int \tilde \psi(w) (1 - w) \, dF(w) \, y = \int i (1 + w) \, dF(w) \, y = i (1 + V) y = A x$ olur. Buradan $A \subset T$ çıkar. Eşlenikler alınırsa $T = T^* \subset A^* = A$ olur, dolayısıyla $A = T$'dir.

*Teklik.* $E'$, $\mathbb{R}$ üzerinde $A = \int \lambda \, dE'$ olan izdüşüm değerli bir ölçü olsun. @prop:spub-integral önermesinin 3. maddesi gereğince $(A + i) \int (\lambda + i)^{-1} \, dE' = \int 1 \, dE' = I$'dır. $A + i$ birebir olduğundan $(A + i)^{-1} = \int (\lambda + i)^{-1} \, dE'$ ve yine 3. madde gereğince $V = (A - i)(A + i)^{-1} = \int \varphi \, dE' = \int w \, d(\varphi_* E')(w)$ olur. Demek ki $\varphi_* E'$, $\mathbb{C}$ üzerinde desteği $\mathbb{T}$ içinde ve integrali $V$ olan izdüşüm değerli bir ölçüdür ve @thm:spbd-normal teoremindeki teklik gereğince $\varphi_* E' = F$'dir. @lem:spub-image gereğince $E' = (\tilde \psi \circ \varphi)_* E' = \tilde \psi_* F = E$ olur.
:::

@thm:spub-spectral, **sınırsız öz-eşlenik operatörler için spektral teorem**dir (spectral theorem for unbounded self-adjoint operators). $E = E_A$'ya $A$'nın izdüşüm değerli ölçüsü ya da birim operatörün ona ait ayrışımı, $\mu_x$'lere de $A$'nın spektral ölçüleri deriz. $A$ sınırlı olduğunda teklik, $E$'nin @thm:spbd-spectral teoremindeki ölçü olduğunu gösterir.

İspat iki olgu daha verir. Birincisi, $1$ hiçbir zaman $V$'nin özdeğeri değildir, ama ancak ve ancak $A$ sınırsızsa $\sigma(V) = \operatorname{supp} F$ içindedir (@exr:spub-bounded-support). İkincisi, $B$, $(A + i)^{-1}$ ve $(A - i)^{-1}$ ile değişmeli olan sınırlı bir operatör olsun. O zaman $B$, $V$ ve $V^* = V^{-1}$ ile değişmelidir; dolayısıyla $B$, @thm:spbd-borel-calculus teoreminin 4. maddesindeki akıl yürütmeyle, $g$ sınırlı bir Borel fonksiyonu olmak üzere her $\int g \, dF$ ile ve buradan her $E(\Omega)$ ile değişmelidir.

::: example ex:spub-diagonal (Köşegen operatörler)
$(\lambda_n)$ gerçek olsun ve $A$, $D(A) = \{ x : \sum \lambda_n^2 |x_n|^2 < \infty \}$ ile, $\ell^2$ üzerinde $\lambda_n$ ile çarpma olsun. O zaman $E(\Omega) x = \sum_{\lambda_n \in \Omega} x_n \delta_n$'dir, çünkü bu, $\lambda$'ya göre integralinin tanım kümesi ve değerleri $A$'nınkiler olan izdüşüm değerli bir ölçüdür. $x$'in spektral ölçüsü $\sum_n |x_n|^2 \delta_{\lambda_n}$'dir ve $x \in D(A)$, bunun ikinci momentinin sonlu olması demektir.
:::

::: pitfall
@thm:spub-spectral yalnızca simetriyi değil, öz-eşlenikliği gerektirir. @ex:sadj-momentum-theta örneğindeki $A_c$'nin kapanışı gibi, öz-eşlenik olmayan kapalı simetrik bir operatörün Cayley dönüşümü bir izometridir ama üniter değildir. Böyle bir operatör hiçbir izdüşüm değerli ölçü için $\int \lambda \, dE$ değildir, çünkü böyle integraller öz-eşleniktir (@prop:spub-integral).
:::

::: check chk:spub-theorem
1. $\varphi(\sqrt 3)$'ü ve $0 < \theta < 2\pi$ için $\psi(e^{i\theta})$'yı hesaplayın ve $\psi$'nin $\mathbb{T} \setminus \{ 1 \}$ üzerinde gerçek olduğunu kontrol edin.
2. $A$ öz-eşlenik ve $D(A) = \mathcal{H}$ üzerinde $A^2 = I$ olsun. $\ker(A - 1)$ ve $\ker(A + 1)$'in ikisi de sıfırdan farklı olduğunda $F$ ve $E$'yi bulun.
:::
