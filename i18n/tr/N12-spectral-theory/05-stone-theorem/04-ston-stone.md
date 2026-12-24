---
title: "Stone teoremi"
source: content/N12-spectral-theory/05-stone-theorem/04-ston-stone.md
source_hash: "e9ecf488"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

@prop:ston-exp, her öz-eşlenik operatörden güçlü sürekli bir üniter grup kurar. Karşıtı, Bölüm 4'ün spektral teoreminden sonra, bu cildin dönüm noktasının ikinci yarısıdır: böyle her grup öz-eşlenik bir operatörden gelir; ötelemelerin momentumdan, zaman evriminin de enerjiden gelmesi gibi.

İspat, üretecin rezolventini bir Laplace dönüşümü olarak bulur. Gerçek $\lambda$ için şu geçerlidir:
$$ \int_0^\infty e^{-t} e^{it\lambda} \, dt = \frac{1}{1 - i\lambda} , $$ {#eq:ston-laplace}
ve $1/(1 - i\lambda) = i/(\lambda + i)$'dir. Demek ki $U(t) = e^{itA}$ ise $\int_0^\infty e^{-t} U(t) \, dt$ operatörü $i (A + i)^{-1}$ olmalıdır. @fig:ston-laplace içindeki resim, ağırlığı ve kısmi integrallerin sarmalını gösteriyor.

::: figure fig:ston-laplace {fig=n12-ston-laplace width=0.95}
(a) $e^{-t}$ ağırlığı ve $e^{-t} \cos 3t$. (b) $\lambda = 3$, $0 \le T \le 8$ için @eq:ston-laplace integralinin kısmi integralleri; bunlar sarmal çizerek $1/(1 - 3i)$'ye yakınsar.
:::

::: theorem thm:ston-stone (Stone teoremi)
$U$, $\mathcal{H}$ üzerinde üreteci $A$ olan güçlü sürekli bir üniter grup olsun. O zaman $A$ yoğun tanımlı ve öz-eşleniktir ve her gerçek $t$ için $U(t) = e^{itA}$'dır. Bu özelliği taşıyan biricik öz-eşlenik operatör $A$'dır.
:::

Buna **Stone teoremi** (Stone's theorem) denir [@stone1932b].

::: proof
Limitler doğrusal olduğundan üreteç doğrusaldır. *Adım 1: değişmezlik.* $x \in D(A)$ ve gerçek $s$ için $(U(t) U(s) x - U(s) x)/t = U(s) (U(t) x - x)/t \to i U(s) A x$'tir, dolayısıyla $U(s) x \in D(A)$ ve $A U(s) x = U(s) A x$ olur; @prop:ston-exp önermesinin 3. maddesindeki gibi, $s \mapsto U(s) x$'in türevi $i A U(s) x$'tir.

*Adım 2: tanım kümesi yoğundur.* $\varphi \in C_c^\infty(\mathbb{R})$ ve $x \in \mathcal{H}$ için $x_\varphi = \int \varphi(t) U(t) x \, dt$ olsun. $t \mapsto t - s$ değişken değiştirmesi $(U(s) x_\varphi - x_\varphi)/s = \int (\varphi(t - s) - \varphi(t)) s^{-1} U(t) x \, dt$ verir; $s \to 0$ iken buradaki oran, destekleri $s$'ye bağlı olmayan kompakt bir kümede kalarak, $-\varphi'(t)$'ye düzgün yakınsar. Demek ki $x_\varphi \in D(A)$ ve $i A x_\varphi = -x_{\varphi'}$'dür. Şimdi $\varphi_n \ge 0$'ın integrali $1$ olsun ve desteği $[-\frac1n, \frac1n]$'de olsun. O zaman $\lVert x_{\varphi_n} - x \rVert = \lVert \int \varphi_n(t) (U(t) x - x) \, dt \rVert \le \sup_{|t| \le 1/n} \lVert U(t) x - x \rVert \to 0$'dır, dolayısıyla $D(A)$ yoğundur.

*Adım 3: $A$ simetriktir.* @prop:ston-exp önermesinin 2. maddesinin ispatındaki ikinci paragraf yalnızca $U(t)^* = U(-t)$'yi kullandı, dolayısıyla burada da geçerlidir: $x, z \in D(A)$ için $\langle A x, z \rangle = \langle x, A z \rangle$'dir.

*Adım 4: $\operatorname{ran}(A \pm i) = \mathcal{H}$.* $y \in \mathcal{H}$ için $R_+ y = \int_0^\infty e^{-t} U(t) y \, dt$ olsun; $\lVert e^{-t} U(t) y \rVert = e^{-t} \lVert y \rVert$ olduğundan bu yakınsar. Gerçek $s \ne 0$ için $t \mapsto t - s$ değişken değiştirmesi, $s < 0$ için $\int_0^s = -\int_s^0$ olmak üzere, şunu verir:
$$ \frac{U(s) R_+ y - R_+ y}{s} = \frac{e^s - 1}{s} R_+ y - \frac{e^s}{s} \int_0^s e^{-t} U(t) y \, dt \to R_+ y - y . $$
Demek ki $R_+ y \in D(A)$ ve $i A R_+ y = R_+ y - y$, yani $(I - iA) R_+ y = y$'dir. $I - iA = -i(A + i)$ olduğundan her $y$, $\operatorname{ran}(A + i)$'dedir. $V(t) = U(-t)$ grubunun üreteci, doğrudan @def:ston-generator gereğince, $-A$'dır; dolayısıyla aynı argüman $R_- y = \int_0^\infty e^{-t} U(-t) y \, dt$ için $(I + iA) R_- = I$ verir ve $I + iA = i(A - i)$'dir. Demek ki $\operatorname{ran}(A - i) = \mathcal{H}$'dir. @thm:sadj-basic-criterion gereğince $A$ öz-eşleniktir.

*Adım 5: $U(t) = e^{itA}$.* $V(t) = e^{itA}$ ve $x \in D(A)$ olsun. 1. adım ve @prop:ston-exp önermesinin 3. maddesi gereğince $w(t) = U(t) x - V(t) x$, $D(A)$'dadır ve $w'(t) = i A w(t)$ ile türevlenebilirdir. O zaman $\langle w, A w \rangle$ gerçek olduğundan $\frac{d}{dt} \lVert w \rVert^2 = 2 \operatorname{Re} \langle w, i A w \rangle = 0$'dır. $w(0) = 0$ olduğundan $w = 0$'dır. Demek ki $U(t)$ ve $V(t)$ sınırlı operatörleri yoğun $D(A)$ kümesi üzerinde, dolayısıyla her yerde çakışır.

*Adım 6: teklik.* $B$ öz-eşlenik olmak üzere $U(t) = e^{itB}$ ise @prop:ston-exp önermesinin 2. maddesi gereğince $B$, $U$'nun üretecidir, dolayısıyla $B = A$'dır.
:::

4\. adım rezolventi buldu: $(A + i)^{-1} = -i R_+$'dır, dolayısıyla $R(z) = (z - A)^{-1}$ ile şu geçerlidir:
$$ R(-i) = i \int_0^\infty e^{-t} U(t) \, dt , $$ {#eq:ston-resolvent-laplace}
bu, @eq:ston-laplace eşitliğinin operatör biçimidir.

Demek ki $A \mapsto e^{itA}$, $\mathcal{H}$ üzerindeki öz-eşlenik operatörler ile güçlü sürekli üniter gruplar arasında birebir eşlemedir. Zayıf süreklilik yeter (@exr:ston-weak-continuity); ayrılabilir bir uzayda, von Neumann'ın ispatlamadığımız bir teoremi gereğince [@vonneumann1932c], $t \mapsto \langle y, U(t) x \rangle$'in ölçülebilirliği de yeter.

::: check chk:ston-stone
1. $U$, üreteci $A$ olan güçlü sürekli bir üniter grup ve gerçek bir $c \ne 0$ için $V(t) = U(ct)$ olsun. @def:ston-generator tanımından, $V$'nin üretecinin $cA$ olduğunu gösterin.
2. $\lambda \in \mathbb{R}$ olsun. $\int_0^T e^{-t} e^{it\lambda} \, dt$'yi hesaplayın ve $1/(1 - i\lambda)$'ya uzaklığının $e^{-T} / \sqrt{1 + \lambda^2}$ olduğunu gösterin.
:::
