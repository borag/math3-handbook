---
title: Özyineleme teoremi
source: content/F5-computability/08-computably-enumerable/05-cenum-recursion.md
source_hash: "1c1c05a8"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir derleyici, bir en iyileyici ve bir programa sayaç ekleyen program, programlardan programlara giden tam hesaplanabilir $f$ dönüşümleridir. Her biri, bir programın hesapladığı fonksiyonu değiştirebilir. **Kleene özyineleme teoremi** (Kleene's recursion theorem), bunların her birinin en az bir programın fonksiyonunu değiştirmeden bıraktığını söyler [@kleene1938].

::: theorem thm:cenum-recursion (Kleene özyineleme teoremi)
Her tam hesaplanabilir $f \colon \mathbb{N} \to \mathbb{N}$ için $\varphi_{f(e)} = \varphi_e$ olacak şekilde bir $e$ vardır.
:::

::: lean thm:cenum-recursion
:::

Böyle bir $e$, $f$'nin bir *sabit noktasıdır*. Bu, sayıların değil fonksiyonların sabit noktasıdır: $f(e) = e + 1$ için sabit sayı yoktur, ama onun her $e$ sabit noktası için $P_e$ ile $P_{e + 1}$ aynı fonksiyonu hesaplar.

::: proof
$P_c$, $(x, y)$ girdisinde $P_x$ programını $x$ üzerinde çalıştıran ve bu program bir $z$ çıktısıyla durursa $P_z$ programını $y$ üzerinde çalıştıran iki girdili program olsun. $d(x) = s^1_1(c, x)$ olsun. Bu fonksiyon @thm:halt-smn gereğince tam ve hesaplanabilirdir. O zaman şu geçerlidir:
$$ \varphi_{d(x)} = \varphi_{\varphi_x(x)} \quad \text{şu koşulda: } \varphi_x(x) \downarrow . $$ {#eq:cenum-d}
$f \circ d$ bileşkesi tam ve hesaplanabilirdir. $v$ onun bir indisi olsun. O zaman $\varphi_v(v) = f(d(v))$ tanımlıdır ve @eq:cenum-d eşitliğinden $\varphi_{d(v)} = \varphi_{f(d(v))}$ elde edilir. Demek ki $e = d(v)$ bir sabit noktadır.
:::

@fig:cenum-recursion içinde üç program çizilmiştir. $P_{d(x)}$ programı $x$'i iki kez kullanır, bir kez kod olarak, bir kez veri olarak. Bu, Bölüm 5'teki $\mathsf{Y}$ kombinatörünün içindeki $x \, x$ terimine benzer (@thm:lcalc-fixed-point). $f$ fonksiyonu $F$'nin, $v$ ise $\lambda x.\, F (x x)$'in rolünü oynar. O zaman $e = d(v)$, $\mathsf{Y} F$'nin karşılığıdır.

::: figure fig:cenum-recursion {fig=f5-cenum-recursion width=1.0}
İspattaki üç program. $P_{d(x)}$ programı $y$ üzerinde önce $P_x$'i $x$ üzerinde, sonra onun çıktısı olan $P_z$ programını çalıştırır. $P_v$ programı $x$ girdisinde $f(d(x))$ çıktısını verir. $e = d(v)$ sabit noktası $y$ üzerinde $P_v$'yi $v$ üzerinde çalıştırır, bu $f(e)$ çıktısını verir, sonra $P_{f(e)}$ programını $y$ üzerinde çalıştırır.
:::

Sabit nokta tek değildir. Her $\operatorname{pad}^k(v)$ da $f \circ d$'nin bir indisidir (@prop:halt-padding), dolayısıyla her $d(\operatorname{pad}^k(v))$ bir sabit noktadır. $d$ fonksiyonu birebirdir (@exr:halt-smn-length) ve $v < \operatorname{pad}(v) < \cdots$ olduğundan $f$'nin sonsuz sayıda sabit noktası vardır.

İspat, $f$'nin bir indisinden bir sabit nokta hesaplayan bir algoritmadır.

::: algorithm alg:cenum-fixed-point (Bir dönüşümün sabit noktası)
1. girdi: tam hesaplanabilir bir $f$'nin $a$ indisi
2. $c$, $(x, y)$ girdisinde $P_x$'i $x$ üzerinde çalıştıran ve bir $z$ çıktısı gelirse $P_z$'yi $y$ üzerinde çalıştıran program olsun
3. $v$, $x \mapsto f(s^1_1(c, x))$ fonksiyonunun, @thm:halt-smn ile $a$'dan hesaplanan bir indisi olsun
4. $e = s^1_1(c, v)$ değerini döndürün
:::

Go dilindeki `FixedPoint` fonksiyonu, programların Go değerleri olduğu ve s-m-n teoreminin bir kapanış (closure) kurduğu bir modelde @alg:cenum-fixed-point algoritmasını uygular.

```go file=examples/F5/ce/fixed.go region=fixed
v := &Prog{Name: "v", Run: func(x Val, fuel *int) (Val, bool) {
    xp, isProg := x.(*Prog)
    if !isProg {
        return nil, false
    }
    return f(Diag(xp)), true
}}
return Diag(v)
```

Burada `Diag`, $d(x)$'i kurar. $f$, bir $p$ programını $0$'ı $1$'e ve $n > 0$ için $n$'yi $n \cdot p(n - 1)$'e götüren programa gönderen fonksiyon olsun. O zaman $e$ sabit noktası faktöriyeli hesaplar ve testler $e(5) = 120 = f(e)(5)$ eşitliğini kontrol eder. Modeldeki hiçbir program kendini adıyla çağırmaz, yine de özyineleme ortaya çıkar. $p$'yi $x \mapsto p(x) + 1$ programına gönderen $f$ için sabit nokta $\varphi_e = \varphi_e + 1$ koşulunu sağlamalıdır. Bu yüzden hiçbir yerde tanımlı değildir ve çalışması kendisine verilen bütün yakıtı harcar.

Teorem, Bölüm 7'nin duyurduğu gibi, Rice teoreminin ikinci bir ispatını verir.

::: proof (@thm:rice-rice teoreminin özyineleme teoremiyle ispatı)
$A$, $a \in A$ ve $b \notin A$ olan bir indis kümesi olsun ve $A$'nın karar verilebilir olduğunu varsayalım. $x \in A$ için $f(x) = b$ ve $x \notin A$ için $f(x) = a$ olsun. O zaman $f$ tam ve hesaplanabilirdir, dolayısıyla bir $e$ sabit noktası vardır. $e \in A$ ise $\varphi_b = \varphi_e$ olur ve $b \notin A$ çıkar. Bu, bir indis kümesi için imkânsızdır. $e \notin A$ ise $\varphi_a = \varphi_e$ olur ve $a \in A$ çıkar. Bu da yine imkânsızdır.
:::

Mathlib teoremi kendi kodları için `Nat.Partrec.Code.fixed_point` olarak ifade eder: her hesaplanabilir `f` için `(f c).eval = c.eval` olacak şekilde bir `c` kodu vardır.

Sabit nokta bir parametreye göre düzgün biçimde de seçilebilir.

::: proposition prop:cenum-parameters (Parametreli özyineleme teoremi)
Her tam hesaplanabilir $f \colon \mathbb{N}^2 \to \mathbb{N}$ için, tam hesaplanabilir öyle bir $n$ vardır ki her $y$ için $\varphi_{n(y)} = \varphi_{f(n(y), y)}$ olur.
:::

::: proof
$P_b$, $(y, x)$ girdisinde $f(d(x), y)$ çıktısını versin ve $v(y) = s^1_1(b, y)$ olsun. O zaman $v(y)$, $x \mapsto f(d(x), y)$ fonksiyonunun bir indisidir. $n(y) = d(v(y))$ olsun. @eq:cenum-d eşitliğinden $\varphi_{n(y)} = \varphi_{\varphi_{v(y)}(v(y))} = \varphi_{f(n(y), y)}$ bulunur.
:::

::: lean prop:cenum-parameters
:::

Kleene'nin makalesinde başka bir biçim daha vardır: her kısmi hesaplanabilir $\psi(z, x)$ için $\varphi_e(x) \simeq \psi(e, x)$ olacak şekilde bir $e$ vardır (@exr:cenum-kleene1938). Mathlib bunu `Nat.Partrec.Code.fixed_point₂` olarak içerir. Bu biçim, bir programın kendi indisine başvurmasını sağlar. Bir program tanımlamak için “$x$ girdisinde $e$ benim kendi numaram olsun, sonra ...” yazılabilir ve teorem $e$'yi sağlar.

::: check chk:cenum-recursion
1. Teoremi kullanmadan $f = \operatorname{pad}$ için bir sabit nokta bulun.
2. Her $x$ için $\varphi_{f(x)}$ sabit $x$ fonksiyonuysa, $f$'nin bir $e$ sabit noktası ne yapar?
3. Teorem neden $f(e) = e$ olacak şekilde bir $e$ vermez?
:::
