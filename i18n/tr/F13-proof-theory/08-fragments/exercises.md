---
title: Alıştırmalar
source: content/F13-proof-theory/08-fragments/exercises.md
source_hash: "9716b91d"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:frag-six-classes {level=1}
$\theta$ ve $\eta$ sınırlı formüller olsun. Her formül için @sec:frag-principles kısmının kurallarının verdiği en küçük $\Sigma_s$ ve $\Pi_p$ sınıflarını bulun. Koleksiyona nerede ihtiyacınız vardır?

1. $\exists y \, ( y \cdot y = x )$
2. $\forall y \, \exists z \, ( y < z \wedge \theta )$
3. $\neg \forall y \, \exists z \, \theta$
4. $\exists y \, \theta \rightarrow \exists z \, \eta$
5. $\exists x < a \; \forall y \, \theta$
6. $\forall x < a \; \forall y \, \theta$
:::

::: exercise exr:frag-zero-plus {level=1}
$x + 0 = x$ ve $x + S(y) = S(x + y)$'den önce $0 + x = x$'i, sonra $S(y) + x = S(y + x)$'i türetin. Yalnızca eşitlikler için tümevarım kullanın ve tümevarım değişkenini söyleyin.
:::

::: exercise exr:frag-power-three {level=1}
“$y$, 3'ün $x$. kuvvetidir” için $\mathcal{L}_A$'nın bir $\Sigma_1$ formülünü yazın. $c = 484$ ve $d = 6$'nın $x = 2$ ve $y = 9$ için tanık olduğunu kontrol edin.
:::

::: exercise exr:frag-omega-three {level=1}
$F_{\omega \cdot 3}$'ün tam olduğunu ispatlayan ilk $\mathsf{I}\Sigma_n$ teorisi hangisidir? Aynı soruyu $F_7$, $F_{\omega^5 + 7}$ ve $F_{\omega^{\omega^\omega}}$ için cevaplayın.
:::

::: exercise exr:frag-least-pi {level=2}
$\theta(x, z)$ sınırlı ve $A(x)$, $\forall z \, \theta(x, z)$ olsun. $A(a)$'nın sağlandığını ve $A(x)$ olan bir en küçük $x$ bulunmadığını varsayalım. $\mathsf{I}\Sigma_1$'de, $\exists w \, \forall y < x \, \exists z \le w \, \neg \theta(y, z)$ formülü için bir tek tümevarımdan bir çelişki türetin. Koleksiyon kullanmayın.
:::

::: exercise exr:frag-two-bounds {level=2}
$\theta$ sınırlı olsun.

1. $\forall x \le a \, \exists u \le b \, \exists y \, \theta(x, u, y)$'nin $\mathsf{B}\Sigma_1$'de $\Sigma_1$ olduğunu gösterin. Formülü yazın.
2. $a = 3$, $b = 2$ ve $\theta$, $y + u = x \cdot x$ olsun. Her $x$ için bir $y$ tanığını sınırlayan en küçük $w$'yi bulun.
:::

::: exercise exr:frag-pigeonhole-map {level=2}
$\theta(x, y)$ bir $\Sigma_1$ formülü olsun. Her $x \le a$ için $\theta(x, y)$ olan tam olarak bir $y$ bulunduğunu ve bu $y$'nin $a$'dan küçük olduğunu varsayalım. $\mathsf{I}\Sigma_1$'de, iki farklı $x, x' \le a$ sayısının $y$'sinin aynı olduğunu gösterin. *İpucu.* Eşlemeyi @lem:frag-coding ile kodlayın. Sonra “hiçbir kod, $m$'ye kadar olan sayılardan $m$'nin altındaki sayılara birebir bir eşleme vermez” için $m$ üzerinde $\Pi_1$ tümevarımı kullanın.
:::

::: exercise exr:frag-power-total {level=2}
$P$, @eq:frag-power formülü olsun.

1. $\mathsf{I}\Sigma_1$'de $\forall x \, \exists y \, P(x, y)$'yi gösterin. Adımı kodlarla yazın: @lem:frag-coding hangi diziyi kodlar?
2. $T(0) = 1$ ve $T(S(x)) = 2^{T(x)}$ olsun. $T$, $\mathsf{I}\Sigma_1$'de ispatlanabilir biçimde tam mıdır? Tümevarım hangi formül içindir?
:::

::: exercise exr:frag-power-parity {level=2}
$E(x)$, @eq:frag-power içindeki $P$ ile, “$2^x$'in 3'e bölümünden kalan 1'dir” formülü olsun. $E$'nin $\mathsf{I}\Sigma_1$'de $\Delta_1$ olduğunu gösterin. Sonra $\mathsf{I}\Sigma_1$'de, ancak ve ancak $x$ çift sayıysa $E(x)$'in sağlandığını gösterin.
:::

::: exercise exr:frag-one-cut {level=2}
İki sekuent verilmiştir.
$$ \exists v \, ( v + v = x ), \; \exists u \, ( S(u + u) = x ) \qquad \text{ve} \qquad \forall v \, \neg ( v + v = x ), \; \exists w \, ( w + w = x \cdot S(x) ) $$
İkisi için de tanık fonksiyonları bulun. Sonra @eq:frag-witness-cut formülünün, kesmenin sonucu için verdiği $f_u$ ve $f_w$ fonksiyonlarını hesaplayın. $x = 6$ ve $x = 5$ için değerleri nedir ve bunlardan hangileri tanıktır?
:::

::: exercise exr:frag-own-consistency {level=2}
$\mathsf{I}\Sigma_1$'in $\mathrm{Con}_{\mathsf{I}\Sigma_1}$'i ispatlamadığını gösterin. $\mathsf{I}\Sigma_1$'in hangi özelliklerine ihtiyacınız vardır ve bunlar nerede ispatlanır? @thm:frag-consistency ispatı $\mathsf{I}\Sigma_1$'de denenirse hangi adım bozulur?
:::

::: exercise exr:frag-pa-no-fragment {level=2}
Her $n$ için $\mathsf{PA}$'nın, $\mathsf{I}\Sigma_n$'nin ispatlamadığı bir teoremi olduğunu gösterin. Bu teorem, $\theta$ sınırlı olmak üzere $\forall x \, \theta(x)$ biçiminde olabilir mi?
:::

::: exercise exr:frag-boolean-least {level=3}
$n \ge 1$ olsun ve $B(x)$, $A_1(x), \dots, A_k(x)$ $\Sigma_n$ formüllerinden $\neg$, $\wedge$ ve $\vee$ ile yapılsın. $\mathsf{I}\Sigma_n$'nin $B$ için en küçük sayı ilkesini ispatladığını gösterin. İki adımda ilerleyin.

1. $A$ $\Sigma_n$'de olsun. Her $a$ için şu özellikte bir $s$ sayısı bulunduğunu gösterin: bütün $x \le a$'lar için, ancak ve ancak $A(x)$ ise $s$'nin 2 tabanında $2^x$ basamağındaki rakamı 1'dir. *İpucu.* Bütün 1 rakamları $A(x)$ olan $x$ yerlerinde duran $s < 2^{a + 1}$ sayılarına bakın ve en büyüğünü alın.
2. $A_1, \dots, A_k$ yerine böyle sayılar koyun.
:::

::: exercise exr:frag-finite-extension {level=3}
$\sigma$, $\mathcal{L}_A$'nın doğru bir cümlesi olsun. $\mathsf{PA} + \sigma$'nın sonlu bir aksiyom listesi olmadığını gösterin. *İpucu.* $n$'yi $\sigma$ $\Sigma_n$'de olacak biçimde seçin ve $\mathsf{I}\Sigma_{n + 1} + \sigma$'nın $\mathsf{I}\Sigma_n + \sigma$'nın tutarlılığını ispatladığını gösterin.
:::

::: exercise exr:frag-pi-one-gap {level=3}
$\mathsf{I}\Sigma_2$'nin ispatladığı, $\mathsf{I}\Sigma_1$'in ispatlamadığı bir $\Pi_1$ cümlesi bulun. $\mathsf{B}\Sigma_2$ onu ispatlar mı? Tam olması $\mathsf{I}\Sigma_1$ ile $\mathsf{I}\Sigma_2$ arasındaki aynı farkı gösterebilecek bir fonksiyon var mıdır?
:::

::: exercise exr:frag-pra-no-induction {level=4}
Tam birinci mertebeden mantıklı $\mathsf{PRA}$'nın, en az bir $\Sigma_1$ formülü için tümevarımı ispatlamadığını gösteriyoruz. $N$, $\mathsf{PRA}$'nın dilinin $\mathbb{N}$'de doğru olan bütün cümlelerinin sağlandığı ve bütün sayı terimlerinden büyük bir $a$ elemanı olan bir yapı olsun. Kompaktlık gereğince böyle bir $N$ vardır. $M$, $f$ bir argümanlı bir fonksiyon sembolü olmak üzere bütün $f(a)$'ların kümesi olsun.

1. $M$'nin $N$'nin bütün fonksiyonları altında kapalı olduğunu ve $\mathsf{PRA}$'nın $M$'de sağlandığını gösterin.
2. $f_0, f_1, \dots$, bir argümanlı bütün ilkel özyinelemeli fonksiyonların hesaplanabilir bir listesi olsun. $T(e, x, w)$, “$f_e(x)$'in, değeriyle birlikte, kodu en çok $w$ olan tam bir hesaplaması vardır” ilkel özyinelemeli bağıntısı olsun. $T(e, x, w)$ sağlanıyorsa $f_e(x) \le w$ olduğunu ve her sabit $e$ sayısı için, bütün $x$'ler için $T(e, x, t_e(x))$ olan ilkel özyinelemeli bir $t_e$ bulunduğunu gösterin.
3. $C(k)$, $\exists w \, \forall e \le k \; T(e, a, w)$ olsun. $k$ bir sayı terimiyse $C(k)$'nin $M$'de sağlandığını, $C(a)$'nın ise $M$'de sağlanmadığını gösterin.
4. $\Sigma_1$ tümevarımının bir örneğinin $M$'de sağlanmadığını gösterin. Bu neden @thm:frag-parsons ile çelişmez?
:::

::: exercise exr:frag-third-program {level=2 compute=true}
$D(x, w)$, $w$'nin $x$'in 3'e bölümünün bölümü olduğunu, yani $3 w \le x < 3 w + 3$ olduğunu söylesin. $\forall x \, \exists w \, D(x, w)$'yi tümevarımla ispatlayın. Adımın iki durumu vardır, dolayısıyla türetiminizde niceleyicisiz bir formül üzerinde bir kesme vardır. Adımın $g(y, v)$ fonksiyonunu elle bulun. Sonra türetimi `fragments` paketiyle yazın ve $x = 0, \dots, 7$ ve $x = 100$ için tanıkları hesaplayın.
:::

::: exercise exr:frag-lean-least {level=2 lean=true}
`Γ`, `ℕ` üzerindeki yüklemlerin bir kümesi olsun. `Γ`'nın değilleme altında kapalı olduğunu, `P` ile birlikte `fun x => ∀ y < x, P y` yüklemini içerdiğini ve `Γ`'daki her yüklem için tümevarımın geçerli olduğunu varsayın. Lean'de bu üç hipotezden, `Γ`'da olan ve bir sayı için sağlanan her `A`'nın bir en küçük sayı için sağlandığını ispatlayın. $\Sigma_1$ sınıfı için hangi hipotez geçerli değildir ve @thm:frag-induction-least buna karşı ne yapar?
:::
