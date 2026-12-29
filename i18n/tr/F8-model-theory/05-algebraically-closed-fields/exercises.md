---
title: "Alıştırmalar"
source: content/F8-model-theory/05-algebraically-closed-fields/exercises.md
source_hash: "e3fed545"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:acfm-resultant-values {level=1}
$K$, karakteristiği $\neq 2$ olan bir cisim ve $t \in K$ olsun. @prop:acfm-common-root önermesini kullanarak $x^2 - 1$ ile $x^2 + t x + 1$'in ancak ve ancak $t^2 = 4$ ise $K$ içinde ortak bir kökü olduğunu gösterin. $t = 2$ ve $t = -2$ için ortak kökü bulun.
:::

::: exercise exr:acfm-neither {level=1}
$S = \{(x, y) \in \mathbb{C}^2 : x = 0 \vee y \neq 0\}$ olsun. $S$'nin tanımlanabilir olduğunu, $S$'nin bir polinomlar kümesinin sıfır kümesi olmadığını ve tümleyeninin de böyle bir sıfır kümesi olmadığını gösterin.
:::

::: exercise exr:acfm-integers {level=1}
$\mathbb{Z}$'nin, parametrelerle bile, $\mathbb{C}$ cisminin tanımlanabilir bir alt kümesi olmadığını gösterin.
:::

::: exercise exr:acfm-all-but-two {level=1}
1. Her $p \neq 2$ asalı için $\operatorname{ACF}_p \models \sigma$ ve $\operatorname{ACF}_2 \models \neg \sigma$ olan bir $\sigma$ cümlesi bulun. $\sigma$, $\mathbb{C}$ içinde doğru mudur?
2. Her $\sigma$ cümlesi için, $\operatorname{ACF}_p \models \sigma$ olan $p$ asallarının kümesinin sonlu ya da sonlu tümleyenli olduğunu gösterin.
:::

::: exercise exr:acfm-two-curves {level=2}
$\mathbb{C}$ üzerinde $\exists y \, (x^2 + y^2 = 1 \wedge x y = 1)$ formülünden $y$'yi eleyin. Hangi $x$ gerçek sayıları formülü $\mathbb{R}$ içinde sağlar?
:::

::: exercise exr:acfm-real-squares {level=2}
$\mathbb{R}$ içindeki karelerin kümesinin tanımlanabilir ve sonsuz olduğunu, tümleyeninin de sonsuz olduğunu gösterin. $\mathbb{R}$ cisminin teorisinde niceleyici eleme olmadığı sonucunu çıkarın.
:::

::: exercise exr:acfm-one-variable {level=2}
$K$ cebirsel kapalı ve $f, g_1, \dots, g_m \in K[x]$ olsun. $f$'nin, $g_i$'lerin her ortak sıfırında $0$ olduğunu varsayın. Bir $e$ için $f^e \in (g_1, \dots, g_m)$ olduğunu @thm:acfm-nullstellensatz teoremini kullanmadan ispatlayın ve böyle bütün $f$'ler için işe yarayan en küçük $e$'yi, $g_i$'lerin bir en büyük ortak böleninin kökleri cinsinden bulun.
:::

::: exercise exr:acfm-prime-points {level=2}
$k$ bir cisim ve $P$, $k[x_1, \dots, x_n]$'nin bir asal ideali olsun. $P = \{f : f(a) = 0\}$ olacak biçimde cebirsel kapalı bir $L \supseteq k$ cismi ve bir $a \in L^n$ noktası olduğunu gösterin.
:::

::: exercise exr:acfm-no-root-function {level=2}
Bütün $x$'ler için $s(x)^2 = x$ olan hiçbir $s \colon \mathbb{C} \to \mathbb{C}$ fonksiyonunun, parametrelerle bile, tanımlanabilir olmadığını gösterin.
:::

::: exercise exr:acfm-automorphisms {level=2}
$\sigma$, $\mathbb{C}$ cisminin parametrelerle tanımlanabilir bir otomorfizması olsun. $\sigma$'nın birim dönüşüm olduğunu gösterin. İpucu: @thm:acfm-functions teoremini ve $\sigma(x + 1) = \sigma(x) + 1$ ile $\sigma(x^2) = \sigma(x)^2$ kurallarını kullanın.
:::

::: exercise exr:acfm-lines {level=2}
$K$ cebirsel kapalı olsun. Her $v \in K^2 \setminus \{0\}$, $0$'dan geçen $K v$ doğrusunu verir. $E$, $K^2$'nin noktalarından oluşan $(v_1, \dots, v_n)$ ve $(w_1, \dots, w_n)$ sıralı $n$-lilerini, ikisi de $n$ farklı doğru ve aynı doğru kümesini veriyorsa ya da ikisi de $n$ farklı doğru vermiyorsa ilişkilendirsin. $E$'nin her sınıfı için $K^{n + 1}$ içinde bir kod bulun ve bunun bir kod olduğunu ispatlayın.
:::

::: exercise exr:acfm-rational-cube {level=2}
$x \mapsto x^3$'ün $\mathbb{Q}$'nun birebir olan ama örten olmayan bir dönüşümü olduğunu gösterin. @thm:acfm-ax-grothendieck ispatının hangi adımı cebirsel kapalı bir cisim gerektirir?
:::

::: exercise exr:acfm-real-line {level=2}
$f \in \mathbb{R}[x]$, $x \mapsto f(x)$ dönüşümü $\mathbb{R}$ üzerinde birebir olan bir polinom olsun. $f$'nin örten olduğunu gösterin. Aynı şey $\mathbb{Q}$ için geçerli midir?
:::

::: exercise exr:acfm-five {level=2 compute=true}
`acf` paketini kullanın. Hangi $p < 50$ asalları için $x \mapsto x^5 + x$, $\mathbb{F}_p$'den kendisine birebir ve örtendir? Sonra bu dönüşümün hiçbir $p$ için $\overline{\mathbb{F}_p}$ üzerinde birebir olmadığını elle gösterin.
:::

::: exercise exr:acfm-onto-only {level=3}
$x \mapsto x^2$'nin $\mathbb{C}$ üzerine örten olduğunu ve birebir olmadığını gösterin. $p$ tek sayı iken $\overline{\mathbb{F}_p}$ üzerine örtendir ve birebir değildir. @thm:acfm-ax-grothendieck ispatının “örten ise birebirdir” ifadesi için bozulduğu adımı bulun.
:::

::: exercise exr:acfm-degree-one {level=3}
$f_1, \dots, f_r \in K[x]$'in dereceleri en çok $d \geq 1$ olsun ve $\overline{K}$ içinde ortak sıfırları olmasın.

1. $\sum_i g_i f_i = 1$ olan ve derecesi en çok $d - 1$ olan $g_i \in K[x]$ bulunduğunu gösterin. İpucu: derecesi en büyük olan bir $f_i$'ye bölün.
2. $x^d$ ve $x - 1$ için $d - 1$'in gerekli olduğunu gösterin.
:::

::: exercise exr:acfm-fixed-point {level=3}
$G$, $p$ asal olmak üzere mertebesi $p^m$ olan sonlu bir grup, $K$ da karakteristiği $\neq p$ olan cebirsel kapalı bir cisim olsun. $G$, $K^n$ üzerinde, her $u \mapsto g u$ bir polinom dönüşümü olacak biçimde etki etsin. $K^n$'nin en az bir noktasının $G$'nin tamamı tarafından sabit bırakıldığını gösterin. İpucu: bir $q \equiv 1 \pmod p$ için $\mathbb{F}_q^n$ içindeki sabit noktaları sayın.
:::

::: exercise exr:acfm-inverse-p {level=4}
$K$, karakteristiği $p > 0$ olan cebirsel kapalı bir cisim ve $f \colon K^n \to K^n$, tersi $g$ olan birebir bir polinom dönüşümü olsun.

1. Her $y \mapsto g_j(y)^{p^e}$ dönüşümünün bir polinom dönüşümü olduğu bir $e \geq 0$ bulunduğunu gösterin.
2. $f(x, y) = (x, y^p + x)$ için $e$'yi ve $g$'yi bulun.
:::

::: exercise exr:acfm-lean {level=2 lean=true}
@thm:acfm-ax-grothendieck teoreminin $n = 1$ durumunu Lean'de ispatlayın. Şu ifadeden başlayın.

```lean
theorem surjective_of_injective_eval {K : Type*} [Field K] [IsAlgClosed K]
    (f : Polynomial K) (hf : Function.Injective fun x => f.eval x) :
    Function.Surjective fun x => f.eval x
```

*İpucu.* $c \in K$ için $f - c$'nin derecesinin $\neq 0$ olduğunu gösterin, çünkü aksi hâlde $f(0) = f(1)$ olurdu. Sonra `IsAlgClosed.exists_root` ve `Polynomial.eq_C_of_degree_eq_zero` kullanın.
:::

## Konuşalım

- Arkadaşınız şöyle diyor: “$\mathbb{C}$ içinde doğru olan bir cümle, karakteristiği büyük olan bütün cisimlerde doğrudur.” Arkadaşınız ne eklemelidir? @thm:acfm-lefschetz teoremine bakın.
- “Birebir” özelliği $\overline{\mathbb{F}_p}$'den içindeki sonlu $F$ cisimlerine neden geçer de “örten” özelliği geçmez?
- *Öğretin.* @fig:acfm-cubes içindeki küp tablolarını çizin ve sonlu cisimlerin $\mathbb{C}$ hakkındaki bir teoremi nasıl ispatladığını bir arkadaşınıza açıklayın.
- Proje: `acf` paketini, bir $\exists x_1 \cdots \exists x_m$ niceleyici bloğunu eleyecek biçimde genişletin ve rastgele sistemler üzerinde süresini ölçün.
