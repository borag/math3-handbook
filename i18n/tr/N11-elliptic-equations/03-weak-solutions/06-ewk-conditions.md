---
title: "Öteki sınır koşulları"
source: content/N11-elliptic-equations/03-weak-solutions/06-ewk-conditions.md
source_hash: "8cf11674"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Verilen sınır değerleri

$g \in H^1(U)$ olsun. $u - g \in H_0^1(U)$ ise $u \in H^1(U)$'nun sınır değerlerinin $g$'ninkiler olduğunu söyleriz. Bir Lipschitz bölgesi üzerinde bu, $Tu = Tg$ demektir (@thm:esb-trace-kernel).

::: proposition prop:ewk-dirichlet-data (Sınır değerleri verilen Dirichlet problemi)
$U$ sınırlı olsun ve $L$, $N = \{0\}$ ile @thm:ewk-fredholm teoremindeki gibi olsun. Her $\ell \in H^{-1}(U)$ ve $g \in H^1(U)$ için, zayıf anlamda $Lu = \ell$ ve $u - g \in H_0^1(U)$ olan yalnız bir $u \in H^1(U)$ vardır. $\lVert u \rVert_{H^1(U)} \le C \big( \lVert \ell \rVert_{H^{-1}(U)} + \lVert g \rVert_{H^1(U)} \big)$'dur; burada $C$ yalnızca $U$'ya ve $L$'ye bağlıdır.
:::

::: proof
$w = u - g$ fonksiyonu $H_0^1(U)$'da olmalı ve her $v \in H_0^1(U)$ için $a(w, v) = \ell(v) - a(g, v)$'yi sağlamalıdır. @eq:ewk-bounded gereğince sağ taraf $H^{-1}(U)$'dadır ve normu en çok $\lVert \ell \rVert_{H^{-1}(U)} + M \lVert g \rVert_{H^1(U)}$'dur. @thm:ewk-fredholm teoreminin 1. ve 4. iddialarını kullanın.
:::

Demek ki sınır değerleri, $H^1(U)$'daki bir fonksiyonun izi olmalıdır. Süreklilik yetmez: Hadamard'ın @prop:pne-hadamard içindeki fonksiyonu çember üzerinde süreklidir ve böyle bir iz değildir (@ex:esb-three-data).

## Neumann problemi

Yalnızca sınır üzerinde sıfır olan $v$'lerle değil de bütün $v \in H^1(U)$ ile test edersek ne olur? $U$ bir Lipschitz bölgesi, $A$ ve $u$ da $\bar U$ üzerinde pürüzsüz olsun. @cor:esb-green gereğince
$$ \int_U A \nabla u \cdot \nabla v \, dx = -\int_U \operatorname{div}(A \nabla u) \, v \, dx + \int_{\partial U} (A \nabla u \cdot \nu) \, v \, dS . $$ {#eq:ewk-green}
Sol tarafın her $v \in H^1(U)$ için $\int_U fv \, dx + \int_{\partial U} hv \, dS$ olduğunu varsayalım. Önce $v \in C_c^\infty(U)$ alın. $U$'da $-\operatorname{div}(A \nabla u) = f$ elde ederiz. Şimdi $U$ üzerindeki integraller birbirini götürür ve $\partial U$ üzerindeki integraller her $v$ için eşittir. Demek ki $\partial U$ üzerinde $A \nabla u \cdot \nu = h$'dir. Bu sınır koşulu hiçbir yerde yazılı değildir. Test fonksiyonlarının seçiminden çıkar ve ona **doğal sınır koşulu** (natural boundary condition) denir. $u = 0$ koşulu farklıdır: uzayın içine konması gerekir.

::: definition def:ewk-neumann (Zayıf Neumann problemi)
$U$ bir Lipschitz bölgesi, $f \in L^2(U)$ ve $h \in L^2(\partial U)$ olsun. Bir $u \in H^1(U)$ fonksiyonu, her $v \in H^1(U)$ için $\int_U A \nabla u \cdot \nabla v \, dx = \int_U f v \, dx + \int_{\partial U} h v \, dS$ ise şu problemin bir zayıf çözümüdür:
$$ -\operatorname{div}(A \nabla u) = f \text{ şurada: } U , \qquad A \nabla u \cdot \nu = h \text{ şurada: } \partial U $$ {#eq:ewk-neumann}
:::

Denklemin, verilerin hepsi için bir çözümü olması olanaksızdır. Isı alışverişi olmayan ve içeriden ısıtılan bir cisim hiçbir zaman dengeye gelmez.

::: theorem thm:ewk-neumann (Neumann problemi)
$U$ bağlantılı bir Lipschitz bölgesi olsun ve $A$, @eq:ewk-elliptic koşulunu sağlasın. @eq:ewk-neumann probleminin, ancak ve ancak şu sağlanıyorsa bir zayıf çözümü vardır:
$$ \int_U f \, dx + \int_{\partial U} h \, dS = 0 . $$ {#eq:ewk-compatibility}
Bu durumda çözüm bir sabit farkıyla biriciktir. $\int_U u \, dx = 0$ olan çözüm $\lVert u \rVert_{H^1(U)} \le C \big( \lVert f \rVert + \lVert h \rVert_{L^2(\partial U)} \big)$ eşitsizliğini sağlar; burada $C$ yalnızca $U$'ya ve $a_0$'a bağlıdır.
:::

::: proof
*Koşul gereklidir*: $v = 1$ alın.

*Ortalaması $0$ olan fonksiyonlar.* $H = \{ v \in H^1(U) : \int_U v \, dx = 0 \}$ olsun. Bu, $H^1(U)$'nun kapalı bir alt uzayıdır. Poincaré-Wirtinger eşitsizliği (@thm:esm-poincare-wirtinger) gereğince öyle bir $C_1$ sabiti vardır ki $v \in H$ için $\lVert v \rVert \le C_1 \lVert \nabla v \rVert$ olur. Demek ki
$$ \int_U A \nabla v \cdot \nabla v \, dx \ge a_0 \lVert \nabla v \rVert^2 \ge \frac{a_0}{1 + C_1^2} \lVert v \rVert_{H^1(U)}^2 , \qquad v \in H . $$
$\ell(v) = \int_U f v \, dx + \int_{\partial U} h v \, dS$ fonksiyoneli, @thm:esb-trace gereğince $H^1(U)$ üzerinde sınırlıdır ve normu en çok $C_2 (\lVert f \rVert + \lVert h \rVert_{L^2(\partial U)})$'dur. @thm:hilb-lax-milgram gereğince öyle yalnız bir $u \in H$ vardır ki her $v \in H$ için $\int_U A \nabla u \cdot \nabla v \, dx = \ell(v)$ olur ve $u$ kestirimi sağlar.

*Bütün test fonksiyonları.* Her $v \in H^1(U)$, $v_0 \in H$ ve bir $t$ sabiti ile $v_0 + t$'dir. Sabit için sol taraf $0$'dır ve @eq:ewk-compatibility gereğince $\ell(t) = 0$'dır. Demek ki $u$ bir zayıf çözümdür.

*Teklik.* $w$, iki çözümün farkı olsun. $v = w$ test fonksiyonu $a_0 \lVert \nabla w \rVert^2 \le 0$ verir. $U$ bağlantılı olduğundan $w$ sabittir (@prop:esb-constant).
:::

Bu yine Fredholm alternatifidir. $N$ ve $N^*$ sabitlerdir ve @eq:ewk-compatibility, verilerin $N^*$ üzerinde sıfır olduğunu söyler. @fig:ewk-neumann bir örnek gösteriyor.

::: figure fig:ewk-neumann {fig=n11-ewk-neumann width=0.9}
$f = x - \frac12$ ile, $(0, 1)$ üzerinde $-u'' = f$, $u'(0) = u'(1) = 0$ Neumann problemi. (a) $f$ kaynağı. İki alan eşittir, dolayısıyla @eq:ewk-compatibility sağlanır. (b) $u = \frac{x^2}{4} - \frac{x^3}{6} + t$ çözümleri arasındaki farklar sabittir. Ortalaması $0$ olan çözümde $t = -\frac{1}{24}$'tür.
:::

## Robin problemi

Bir duvar havaya, sıcaklıkların farkıyla orantılı olarak ısı yitirir. Havanın sıcaklığı $0$ ise koşul, bir $\kappa \ge 0$ katsayısı ve $h = 0$ ile, $\partial U$ üzerinde $A \nabla u \cdot \nu + \kappa u = h$'dir.

::: proposition prop:ewk-robin (Robin problemi)
$U$ bir Lipschitz bölgesi olsun, $A$, @eq:ewk-elliptic koşulunu sağlasın ve $\kappa \ge \kappa_0 > 0$ olmak üzere $\kappa \in L^\infty(\partial U)$ olsun. $f \in L^2(U)$ ve $h \in L^2(\partial U)$ için şunu sağlayan yalnız bir $u \in H^1(U)$ vardır:
$$ \int_U A \nabla u \cdot \nabla v \, dx + \int_{\partial U} \kappa u v \, dS = \int_U f v \, dx + \int_{\partial U} h v \, dS \qquad \text{şu fonksiyonların her biri için: } v \in H^1(U) . $$ {#eq:ewk-robin}
:::

::: proof
Sol taraf, @thm:esb-trace gereğince $H^1(U)$ üzerinde sınırlı bir formdur. Koersif olduğunu gösteriyoruz. $U \subset B_R$ ve $u \in H^1(U)$ olsun. Pürüzsüz $u$ için, $u^2 x$ alanına uygulanan diverjans teoremi şunu verir:
$$ n \lVert u \rVert^2 + 2 \int_U u \, x \cdot \nabla u \, dx = \int_{\partial U} u^2 \, x \cdot \nu \, dS \le R \int_{\partial U} u^2 \, dS , $$
ve yoğunluk gereğince bu, her $u \in H^1(U)$ için geçerlidir (@thm:esb-density-boundary). @eq:ewk-young gereğince ikinci terim en az $-\frac n2 \lVert u \rVert^2 - \frac{2R^2}{n} \lVert \nabla u \rVert^2$'dir. Demek ki
$$ \lVert u \rVert^2 \le \frac{2R}{n} \int_{\partial U} u^2 \, dS + \frac{4R^2}{n^2} \lVert \nabla u \rVert^2 . $$ {#eq:ewk-boundary-poincare}
Buradan, $\lVert u \rVert_{H^1(U)}^2$ en çok bir sabit çarpı $a_0 \lVert \nabla u \rVert^2 + \kappa_0 \int_{\partial U} u^2 \, dS$'dir. Şimdi @thm:hilb-lax-milgram teoremini kullanın.
:::

Hangi koşulu elde edeceğimizi uzay ve form belirler.

| Koşul | $u$ ve $v$'nin uzayı | Formdaki ek terim | Veriler |
| --- | --- | --- | --- |
| Dirichlet, $u = 0$ | $H_0^1(U)$ | yok | $\ell \in H^{-1}(U)$ |
| Neumann, $A \nabla u \cdot \nu = h$ | $H^1(U)$, ortalama $0$ | yok | @eq:ewk-compatibility koşulunu sağlayan $f$ ve $h$ |
| Robin, $A \nabla u \cdot \nu + \kappa u = h$ | $H^1(U)$ | $\int_{\partial U} \kappa u v \, dS$ | $f$ ve $h$ |
| karma: $\Gamma_0$ üzerinde $u = 0$, geri kalanda Neumann | $\Gamma_0$ üzerinde $Tv = 0$ olan $v \in H^1(U)$ | yok | $f$ ve $h$ (@exr:ewk-mixed) |

::: pitfall pit:ewk-normal-derivative (Bir zayıf çözümün normal türevi)
$u \in H^1(U)$ için gradyan yalnızca $L^2(U)$'dadır ve bir izi yoktur. Demek ki $A \nabla u \cdot \nu = h$, $\partial U$'nun noktalarında kontrol edilemez. Zayıf çözümler için “$u$, Neumann koşulunu sağlar” cümlesinin yalnızca @def:ewk-neumann içindeki anlamı vardır.
:::

::: check chk:ewk-conditions
1. $B_R \subset \mathbb{R}^n$ yuvarının sınırı üzerinde $h = 1$ olsun ve $f$ sabit olsun. Hangi $f$ için $-\Delta$'nın Neumann probleminin bir çözümü vardır? Onu bulun.
2. $(0, 1)$'de sabit $f = 1$ kaynağı olan bir oda, iki uçta da $\kappa$ ile ısı yitirir. $-u'' = 1$'i $-u'(0) + \kappa u(0) = 0$ ve $u'(1) + \kappa u(1) = 0$ ile çözün. $\kappa \to 0$ için ve $\kappa \to \infty$ için ne olur?
3. $U$, aralarında pozitif uzaklık olan iki ayrık yuvarın birleşimi olsun. $h = 0$ ile Neumann problemi için $f$ üzerindeki koşul nedir?
:::
