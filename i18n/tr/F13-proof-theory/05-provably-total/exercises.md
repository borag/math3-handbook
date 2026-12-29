---
title: Alıştırmalar
source: content/F13-proof-theory/05-provably-total/exercises.md
source_hash: "5ede8b1f"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:ptot-f-two-six {level=1}
$F_2(6)$'yı tanımdan, $F_1$'in yedi uygulamasından oluşan bir zincir olarak hesaplayın. Sonra $F_{\omega + 1}(0)$'ı ve $F_\omega(1)$'i hesaplayın.
:::

::: exercise exr:ptot-formulas {level=1}
Tanımdan $F_1(n) = 2n + 1$ olduğunu gösterin. Sonra tümevarımla bütün $k$ için $F_1^{(k)}(n) = 2^k (n + 1) - 1$ olduğunu gösterin ve $F_2(n) = 2^{n + 1}(n + 1) - 1$ sonucuna varın.
:::

::: exercise exr:ptot-hardy-small {level=1}
$H_{\omega \cdot 2}(3)$ yürüyüşünün limit adımlarını yazın ve bunların arasında ne olduğunu söyleyin. Hangi değer çıkar ve yürüyüşün kaç adımı vardır?
:::

::: exercise exr:ptot-self-power {level=1}
$s(0) = 1$ olmak üzere $s(n) = n^n$ olsun. $F_\alpha$'nın $s$'ye baskın olduğu en küçük $\alpha$ hangisidir? Hangi $n$'den başlayarak $F_\alpha(n) > s(n)$ olur? Hangi $n$ için $s(n) > F_2(n)$ olur?
:::

::: exercise exr:ptot-tower {level=2}
$t(0) = 1$ ve $t(n + 1) = 2^{t(n)}$ olsun.

1. Bir tanesi dışında bütün $n \ge 0$ için $F_3(n) > t(n)$ olduğunu gösterin ve bu istisnayı bulun. Öbürleri için daha güçlü olan $F_3(n) \ge t(n + 1)$ sınırını gösterin.
2. Bütün $n \ge 4$ için $t(n) > F_2(n)$ olduğunu gösterin.
:::

::: exercise exr:ptot-composition {level=2}

1. $f$ ve $g$, $\mathsf{PRA}$'yı içeren bir $T$ teorisinin ispatlanabilir biçimde tam fonksiyonları olsun. $x \mapsto f(g(x))$'in $T$ içinde ispatlanabilir biçimde tam olduğunu gösterin.
2. $f$, $\mathsf{PA}$ içinde ispatlanabilir biçimde tam olsun. $h(0) = 1$ ve $h(n + 1) = f(h(n))$ olan $h$ fonksiyonunun $\mathsf{PA}$ içinde ispatlanabilir biçimde tam olduğunu gösterin. Tümevarımı hangi formül için kullanırsınız?
:::

::: exercise exr:ptot-two-programs {level=2}
$q(x) = x^2$ fonksiyonu $\mathsf{PRA}$ içinde ispatlanabilir biçimde tamdır. @prop:ptot-other-program önermesinin programı onu hesaplar ve $\mathsf{PA}$ bu programa, $0 = 1$'in ispatları yüzünden güvenmez. $q$ için, $\mathsf{PA}$'nın tam olduğunu ispatlamadığı başka bir program bulun. Bu program hiçbir ispatı test etmemelidir.
:::

::: exercise exr:ptot-n-iterations {level=2}
Birçok kitap $n + 1$ kez değil, $n$ kez yineler. Şöyle tanımlayalım:
$$ G_0(n) = n + 1 , \qquad G_{k + 1}(n) = G_k^{(n)}(n) . $$

1. $G_1$ ve $G_2$ için formüller bulun ve $G_3(0)$, $G_3(1)$ ve $G_3(2)$'yi hesaplayın. $k \le 2$ ise hangi $k$ ve $n \le 2$ için $G_k(n)$ ve $F_k(n)$ farklıdır?
2. Bütün $k$ ve $n$ için $G_k(n + 1) = F_k(n) + 1$ olduğunu gösterin. Bundan $F_3(1)$'i hesaplayın.
3. $G$ fonksiyonlarını $\omega$'ya sürdürün. 2. maddedeki formülün $\omega$ için de doğru olması için $\omega$'nın hangi temel dizisine ihtiyacınız vardır?
:::

::: exercise exr:ptot-other-omega {level=2}
$h \colon \mathbb{N} \to \mathbb{N}$ kesin artan olsun. $\omega$'nın temel dizisi olarak $\omega[n] = h(n)$'yi alın ve $F^h(n) = F_{h(n)}(n)$, $\omega$ yerindeki yeni fonksiyon olsun.

1. $F^h$'nin kesin artan olduğunu gösterin.
2. $f \colon \mathbb{N} \to \mathbb{N}$ herhangi bir fonksiyon olsun. Bütün $n \ge 1$ için $F^h(n) > f(n)$ olan bir $h$ bulunduğunu gösterin. $n = 0$'da ne olur?
3. $f$ olarak $F_{\varepsilon_0}$ fonksiyonunu alın. Onun için hesaplanabilir bir $h$ olduğunu gösterin. Bu, “fonksiyon $F_\omega$ gibi büyür” türünden cümleler hakkında ne söyler?
:::

::: exercise exr:ptot-hardy-increasing {level=2}

1. @lem:ptot-hardy-monotone lemmasının 1. ve 2. maddelerinin ispatını limit olan bir $\alpha$ için ayrıntılı olarak yazın. Tümevarım hipotezini hangi kodlar için kullandığınızı söyleyin.
2. $H_5(n) \le H_\omega(n)$ olan bütün $n$'leri ve $H_5(n) < H_\omega(n)$ olan bütün $n$'leri bulun. Lemmanın 3. maddesiyle karşılaştırın.
:::

::: exercise exr:ptot-walk-omega-two {level=2}
$g(x) = x + 1$ olsun.

1. $\omega \cdot 2$'den başlayan, $g$ ve $n \ge 1$ için en uzun denetimli dizinin uzunluğunun $3n + 2$ olduğunu gösterin.
2. $n \ge 3$ ise $\omega \cdot 3$'ten başlayan en uzun dizinin uzunluğunun $7n - 6$ olduğunu gösterin.
3. $n = 5$ için $\omega^2$'den başlayan en uzun diziyi 2. maddenin yardımıyla bulun.
:::

::: exercise exr:ptot-slow-function {level=2}
$f(x)$, $F_{\varepsilon_0}(y) > x$ olan en küçük $y$ olsun.

1. $f(0)$ ve $f(1)$'i hesaplayın. Kaç $x$ için $f(x) = 1$'dir? $f$'nin sınırlı olmadığını gösterin.
2. $f$ için akla gelen ilk program, bir değer $x$'ten büyük olana kadar $F_{\varepsilon_0}(0), F_{\varepsilon_0}(1), \dots$ değerlerini birbiri ardına, sonuna kadar hesaplar. Bu değerin yerini yazdırır. $\mathsf{PA}$'nın bu programın tam olduğunu ispatlamadığını gösterin.
:::

::: exercise exr:ptot-controlled-code {level=2 compute=true}
$g(x) = x + 1$ ile en uzun denetimli dizinin uzunluğu için bir program yazın ya da `examples/F13/fastgrowing` içindeki `Longest` fonksiyonunu kullanın. Normu en çok 5 olan bütün kodlardan başlayan uzunlukları, $n = 0, 1, 2, 3$ için ve 5000 sınırıyla hesaplayın. Her $n$ için kaç farklı uzunluk buluyorsunuz? $n = 0$ için 2'den başlayarak bütün kodların uzunluğunun neden aynı olduğunu açıklayın.
:::

::: exercise exr:ptot-lean-values {level=2 lean=true}
Lean'de, $k$ doğal sayıları için $F_k$ fonksiyonlarını $n + 1$ yinelemeyle ve @exr:ptot-n-iterations alıştırmasının $G_k$ fonksiyonlarını tanımlayın. Lean'e $F_2(5) = 383$ ve $F_3(1) = 2047$'yi kontrol ettirin. Sonra $F_1(n) = 2n + 1$'i ve bütün $k$ ve $n$ için $G_k(n + 1) = F_k(n) + 1$'i ispatlayın.
:::

::: exercise exr:ptot-inverse {level=3}
$f$, @exr:ptot-slow-function alıştırmasının fonksiyonu olsun. $f$'nin ilkel özyinelemeli olduğunu gösteriyoruz.

1. Bir $c$ sayısını sabitleyin. Bir $a$ kodu için $v(a)$, $a$'daki her $\omega$'nın yerine $c$ yazınca elde ettiğimiz sayı olsun. $a \ne 0$ ve $m + 1 < c$ olmak üzere, $(a, m)$ @eq:ptot-hardy-step kuralının bir adımıyla $(a', m')$'ye gitsin. $v(a') < v(a)$ olduğunu gösterin.
2. “$F_{\varepsilon_0}(y) > x$” bağıntısının ilkel özyinelemeli olduğunu gösterin.
3. $f$'nin ilkel özyinelemeli olduğu sonucuna varın. $f$, $\mathsf{PA}$ içinde ispatlanabilir biçimde tam mıdır? @exr:ptot-slow-function ile karşılaştırın.
:::

::: exercise exr:ptot-each-value {level=3}
Sabit her $n$ için $\mathsf{PA}$, $F_{\varepsilon_0}(n)$'nin var olduğunu, yani, $n$ ve $e_n$ için sayı terimleriyle, $\exists i \; \operatorname{cd}(\hat{\omega}^{e_n}, n, i) = 0$ cümlesini ispatlar.

1. Hesaplamanın tümünü yazan bir ispat verin. Yürüyüşün her adımı bir satır gerektiriyorsa ispatın $F_{\varepsilon_0}(n) - n$'den fazla satırı olduğunu gösterin.
2. Uzunluğu $n$'nin ilkel özyinelemeli bir fonksiyonu olan başka bir ispat verin.
3. $\mathsf{PA}$, her $n$ için böyle bir ispat olduğunu ispatlar. $\forall n \, \exists i \; \operatorname{cd}(\hat{\omega}^{e_n}, n, i) = 0$ cümlesine giden hangi adım $\mathsf{PA}$'da eksiktir?
:::

::: exercise exr:ptot-pi-one {level=3}
$C(z)$, $\mathsf{PRA}$'nın niceleyicisiz bir formülü olmak üzere $B = \forall z \, C(z)$ doğru bir cümle olsun. $T$, $\mathsf{PA}$ ile $B$ aksiyomundan oluşsun.

1. $T$ ve $\mathsf{PA}$'nın ispatlanabilir biçimde tam fonksiyonlarının aynı olduğunu gösterin. (İki şey arayan bir program düşünün.)
2. $\mathsf{PA}$, $\mathrm{Con}_{\mathsf{PA}}$ aksiyomuyla birlikte, en az bir program için, $F_{\varepsilon_0}$'ın tam olduğunu ispatlar mı?
3. $B = \mathrm{Con}_{\mathsf{PA}}$ için, tam olduğunu $T$'nin ispatladığı, $\mathsf{PA}$'nın ispatlamadığı bir program verin.
4. Argüman, $B$'nin doğru olduğunu nerede kullanır?
:::

::: exercise exr:ptot-one-program {level=3}
Bir $e$ programını ve bir $x$ girdisini sabitleyin. $A$, $\mathsf{PRA}$'nın $\exists s \, \mathrm{Run}(\bar{e}, \bar{x}, s)$ cümlesi olsun. “$e$, $x$'te durur” der. $\mathsf{PA}$'da çevirisinin yerine geçer. Bu iki sayı için yansıma ilkesi, $\mathsf{PRA}$ içinde denklik farkıyla, $\Box_{\mathsf{PA}} A \rightarrow A$ der. Löb teoremi (@thm:ginc-lob) şunu söyler: $\mathsf{PA} \vdash \Box_{\mathsf{PA}} A \rightarrow A$ ise $\mathsf{PA} \vdash A$ olur.

1. $\mathsf{PA}$'nın $\Box_{\mathsf{PA}} A \rightarrow A$'yı ancak ve ancak $e$, $x$'te duruyorsa ispatladığını gösterin.
2. 1\. maddeden @prop:ptot-beyond-consistency önermesinin 3. maddesini çıkarın.
:::

::: exercise exr:ptot-totality-consistency {level=4 source=freund2021}
$T$, $\mathsf{PA}$ ile $F_{\varepsilon_0}$'ın tam olduğunu söyleyen $\forall n \, \exists i \; \operatorname{cd}(\hat{\omega}^{e_n}, n, i) = 0$ aksiyomundan oluşsun. Amaç $T \vdash \mathrm{Rfn}_{\mathsf{PA}}$'yı, böylece $T \vdash \mathrm{Con}_{\mathsf{PA}}$'yı göstermektir. Bu alıştırmada her tümevarım $\mathsf{PA}$'nın bir tümevarımı olmalıdır. Ordinaller üzerinde tümevarım yoktur.

1. $\lambda$ limitleri ve bütün $p$ ve $k \le m$ sayıları için $\lambda[m] \to_p \lambda[k]$ olduğunu gösterin.
2. $k \le m$ ve $a \to_k b$ olsun ve $(a, m)$'den başlayan Hardy yürüyüşü en çok $i$ adımda $y$ değeriyle 0 koduna ulaşsın. $i$ üzerinde tümevarımla şunu gösterin: *$(b, k)$'den başlayan yürüyüş en çok $i$ adımda 0'a ulaşır ve değeri en çok $y$'dir.*
3. $T$'nin bütün $a$ kodları için $D(a)$'yı tek bir ispatla ispatladığı sonucuna varın. $D$ formülü @eq:ptot-ends eşitliğindekidir.
4. @thm:ptot-controlled teoreminin ispatını $T$ içinde, sabit bir $g$ ve bir $f$ fonksiyon sembolünün betimlediği bir kod dizisi için okuyun. Uzunluğun en çok $H_{\hat{\alpha}}(q(n))$ olduğunu hangi tümevarım gösterir? $\mathsf{PA}$'nın, sabit bir $g$ ve uygun bir $k$ için @eq:ptot-choice-of-k eşitsizliğini ispatladığını kullanabilirsiniz.
5. Bunu, @prop:ptot-reflection önermesinin 3. maddesindeki yanlışlar yoluna uygulayın.
:::
