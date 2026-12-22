---
title: Çözümler
source: content/F5-computability/05-lambda-calculus/solutions.md
source_hash: "a73acb20"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:lcalc-terms
1. $(\lambda x.\, ((x y)\, (\lambda z.\, (z x))))$, yalnızca $y$ serbest değişkeniyle.
2. İlk ikisi: ikisi de de Bruijn biçiminde $\lambda\, \lambda\, 1\, 0$ olur. Üçüncüsü $\lambda\, \lambda\, 0\, 1$ olur.
3. Önce bağlı $x$ yeniden adlandırılmalıdır: $\lambda x'.\, x z x'$.
:::

::: answer chk:lcalc-beta
1. $(\lambda x y.\, y x) a (\lambda z.\, z) \to_\beta (\lambda y.\, y a)(\lambda z.\, z) \to_\beta (\lambda z.\, z) a \to_\beta a$, yani $3$ adım.
2. $\lambda x.\, x x$ ve $x (\lambda y.\, y)\, z$. Üçüncüsü $(\lambda y.\, y) x$ redeksini içerir.
:::

::: answer chk:lcalc-church-rosser
1. $M^* = (x x)[z/x] = z z$. $6$ terimin her biri, bütün redeksleri bir kerede indirgenince $z z$'ye ulaşır.
2. $a \to b$, $a \to c$ ve $c \to d$ alın, $b$ ve $d$ normal olsun: $a$'nın $b$ ve $d$ olmak üzere iki normal biçimi vardır.
:::

::: answer chk:lcalc-numerals
1. $\mathsf{succ}\, c_1 \to_\beta \lambda f x.\, f (c_1 f x) \to_\beta \lambda f x.\, f ((\lambda x'.\, f x') x) \to_\beta \lambda f x.\, f (f x) = c_2$.
2. $\mathsf{iszero}\, c_2 \twoheadrightarrow_\beta (\lambda z.\, \mathsf{false})((\lambda z.\, \mathsf{false})\, \mathsf{true}) \to_\beta \mathsf{false}$ ve $\mathsf{if}\, \mathsf{false}\, M N \twoheadrightarrow_\beta N$.
:::

::: answer chk:lcalc-fixed-points
1. $X = \Theta\, (\lambda x.\, x a)$, çünkü $\Theta F =_\beta F (\Theta F) =_\beta (\Theta F)\, a$.
2. Normal sıra $\mathsf{Y}\, \mathsf{I} \to_\beta W W \to_\beta \mathsf{I} (W W) \to_\beta W W$ verir, bu bir döngüdür. Dolayısıyla @thm:lcalc-standardization gereğince normal biçim yoktur.
:::

::: answer chk:lcalc-equivalence
1. $\lambda x.\, \Omega$: $(\lambda x.\, \Omega)\, c_n$ teriminin her indirgenmişi ya kendisidir ya da $\Omega$'dır ve ikisi de normal değildir.
2. $H$ formülünde $F = \lambda x.\, x$ ve $G = \lambda x y z.\, \mathsf{succ}\, z$ alınırsa formül toplamayı tanımlar.
:::

::: answer chk:lcalc-combinators
1. $[x]\, (y x) = \mathsf{S}\, (\mathsf{K} y)\, (\mathsf{S}\, \mathsf{K}\, \mathsf{K})$ ve $a$'ya uygulanınca $\mathsf{K} y a\, (\mathsf{S}\, \mathsf{K}\, \mathsf{K}\, a) \to y\, (\mathsf{S}\, \mathsf{K}\, \mathsf{K}\, a) \twoheadrightarrow y a$ verir. Aynı biçimde $[x]\, (x y) = \mathsf{S}\, (\mathsf{S}\, \mathsf{K}\, \mathsf{K})\, (\mathsf{K} y)$ ifadesi $a y$ verir.
2. $\mathsf{K} a c\, (\mathsf{K} b c) \to a\, (\mathsf{K} b c) \to a b$.
:::

## Alıştırmalar

::: solution exr:lcalc-free
$\{x, y, z\}$: sondaki $x$ ile gövdelerdeki $y$ ve $z$ serbesttir. Bir α-çeşitlemesi $(\lambda u.\, u y)(\lambda v.\, v z)\, x$ terimidir.
:::

::: solution exr:lcalc-first
$(\lambda x y.\, x) a b \to_\beta (\lambda y.\, a) b \to_\beta a$, $2$ adımda. Sonra $(\lambda y.\, \lambda z.\, z)\, a b \to_\beta (\lambda z.\, z) b \to_\beta b$, $3$ adımda: $\mathsf{K}\, \mathsf{I}$, iki argümandan ikincisini seçer.
:::

::: solution exr:lcalc-add
Terimler şunlardır: $(\lambda n f x.\, c_2 f (n f x))\, c_3$, sonra $\lambda f x.\, c_2 f (c_3 f x)$, $\lambda f x.\, (\lambda y.\, f (f y)) (c_3 f x)$, $\lambda f x.\, f (f (c_3 f x))$, $\lambda f x.\, f (f ((\lambda y.\, f^3 y) x))$ ve $c_5$.
:::

::: solution exr:lcalc-and
$\mathsf{and} = \lambda p q.\, p q p$, $\mathsf{or} = \lambda p q.\, p p q$ ve $\mathsf{not} = \lambda p.\, p\, \mathsf{false}\, \mathsf{true}$. Örneğin $\mathsf{and}\, \mathsf{true}\, q \twoheadrightarrow_\beta \mathsf{true}\, q\, \mathsf{true} \twoheadrightarrow_\beta q$ ve $\mathsf{and}\, \mathsf{false}\, q \twoheadrightarrow_\beta \mathsf{false}$. Öbür satırlar da buna benzer.
:::

::: solution exr:lcalc-strategies
Normal sıra $z$'yi tek adımda verir. Uygulamalı sıra $D D \to_\beta D D D \to_\beta D D D D$ biçiminde indirger, her adımda bir $D$ daha ekler ve hiç durmaz.
:::

::: solution exr:lcalc-exp-zero
1. $\mathsf{exp}\, c_m c_0 \twoheadrightarrow_\beta c_0 c_m \twoheadrightarrow_\beta \lambda x.\, x$, bu $c_1$'den farklı bir normal biçimdir, dolayısıyla ona β-eşit değildir.
2. $c_n\, (\mathsf{mult}\, c_m)\, c_1 =_\beta (\mathsf{mult}\, c_m)^n c_1 =_\beta c_{m^n}$, @prop:lcalc-arithmetic gereğince, $n = 0$ için de.
:::

::: solution exr:lcalc-ackermann
1. $\mathsf{ack}\, c_0 =_\beta \mathsf{succ}$ ve $\mathsf{ack}\, c_{m + 1} =_\beta T\, (\mathsf{ack}\, c_m)$. $g = \mathsf{ack}\, c_m$ ile $T g c_n =_\beta g^{n + 1} c_1$. Böylece $\mathsf{ack}\, c_{m + 1} c_0 =_\beta g c_1$ ve $\mathsf{ack}\, c_{m + 1} c_{n + 1} =_\beta g\, (\mathsf{ack}\, c_{m + 1} c_n)$, yani @def:prec-ackermann tanımındaki denklemler elde edilir. $m$ üzerinde ve içeride $n$ üzerinde tümevarım iddiayı verir.
2. İlkel özyineleme, sayılar üzerindeki fonksiyonları yineler. Burada ise $c_m$, fonksiyonlar üzerinde bir dönüşüm olan $T$'yi yineler. Bu daha güçlü bir özyinelemedir.
:::

::: solution exr:lcalc-weak-cr
1. $M \Rightarrow N_1$ ve $M \Rightarrow N_2$, dolayısıyla ikisi de @thm:lcalc-church-rosser ispatının 3. adımı gereğince $M^*$'a ulaşır ve $\Rightarrow$ bağıntısı $\twoheadrightarrow_\beta$ içinde yer alır.
2. $b \to a$, $b \to c$, $c \to b$ ve $c \to d$ olsun. Tek adımlık indirgenmişlerin her ikilisi buluşur, ama $b$'nin $a$ ve $d$ olmak üzere iki normal biçimi vardır. Yani tek adımların buluşması konfluentlik vermez ve @thm:lcalc-church-rosser ispatı paralel indirgemeye ihtiyaç duyar.
:::

::: solution exr:lcalc-eater
$M = \Theta\, \mathsf{K}$ olsun. O zaman $M =_\beta \mathsf{K} M$, dolayısıyla $M N =_\beta \mathsf{K} M N =_\beta M$. Ayrıca $M =_\beta \lambda y.\, M$. $M$'nin normal biçimi $P$ olsaydı, $\lambda y.\, P$ de $M$'nin bir normal biçimi olurdu ve @thm:lcalc-unique-normal-form gereğince $P = \lambda y.\, P$ çıkardı. Bu, boyutlar yüzünden imkânsızdır.
:::

::: solution exr:lcalc-bracket-beta
Önce $c$ üzerinde tümevarımla $[x]\, c =_\beta \lambda x.\, c$ olduğunu gösterin. $\mathsf{S}\, \mathsf{K}\, \mathsf{K} \twoheadrightarrow_\beta \lambda z.\, \mathsf{K} z (\mathsf{K} z) \twoheadrightarrow_\beta \lambda z.\, z$. $\mathsf{K} c \to_\beta \lambda y.\, c$, bu da $x$, $c$ içinde yoksa $\lambda x.\, c$'dir. Ayrıca $\mathsf{S}\, (\lambda x.\, c)(\lambda x.\, d) \twoheadrightarrow_\beta \lambda z.\, c[z/x]\, d[z/x] = \lambda x.\, c d$. Sonra $M$ üzerinde tümevarım uygulayın, çünkü $=_\beta$ uygulama ve $\lambda$ altında korunur.
:::

::: solution exr:lcalc-undecidable
@prop:lcalc-recursive-definable ve @thm:murec-normal-form ispatları programdan bağımsız, yani düzgündür. Bu yüzden bir program, her $e$ yazmaç programını $e$'nin fonksiyonunu λ-tanımlayan kapalı bir $F_e$ terimine dönüştürür. O zaman $F_e c_x$ teriminin ancak ve ancak $e$ programı $x$ üzerinde durursa normal biçimi vardır. Normal biçimlere karar veren bir program durma problemine de karar verirdi.
:::

::: solution exr:lcalc-church1941
1. Bir adım $(\lambda x.\, P) Q$ terimini $P[Q/x]$ ile değiştirir. $x$, $P$ içinde serbest olduğundan $\operatorname{FV}(P[Q/x]) = (\operatorname{FV}(P) \setminus \{x\}) \cup \operatorname{FV}(Q)$ olur, bu da redeksin serbest değişkenleridir. Her $\lambda$ değişkenini korur, dolayısıyla $N$ bir λI-terimidir.
2. $c_1$, $\mathsf{succ}$, $\mathsf{add}$ ve $\mathsf{mult}$ λI-terimleridir. $c_0 = \lambda f x.\, x$ ve $\mathsf{K}$ ise bir argümanı attıkları için λI-terimi değildir. Bu yüzden Church'ün pozitif tam sayıları $1$'den başlar.
:::

::: solution exr:lcalc-schonfinkel1924
$\mathsf{B} = \mathsf{S}\, (\mathsf{K}\, \mathsf{S})\, \mathsf{K}$: $\mathsf{B} f g x \to \mathsf{K}\, \mathsf{S} f (\mathsf{K} f)\, g x \to \mathsf{S}\, (\mathsf{K} f)\, g x \twoheadrightarrow f (g x)$. Ve $\mathsf{C} = \mathsf{S}\, (\mathsf{B}\, \mathsf{B}\, \mathsf{S})\, (\mathsf{K}\, \mathsf{K})$: $\mathsf{C} f x \twoheadrightarrow \mathsf{S} f (\mathsf{K} x)$ ve $\mathsf{S} f (\mathsf{K} x)\, y \to f y (\mathsf{K} x y) \to f y x$.
:::

::: solution exr:lcalc-compute
1. Adımlar $12$, $45$, $248$, $1\,525$, $10\,384$ ve $78\,831$'dir.
2. $m = 0, 1, 2, 3$ ve $n = 0, \dots, 3$ için adımlar $6, 6, 6, 6$; $10, 13, 16, 19$; $17, 33, 55, 83$; ve $37, 191, 881, 3\,795$'tir. Burada $\mathsf{ack}\, c_3 c_3$ teriminin sonucu $c_{61}$'dir.
3. $21$ zayıf adım, buna karşılık $c_2 f x$ için $2$ β-adımı.
:::

::: solution exr:lcalc-lean
```lean
def Church.mul (m n : Church α) : Church α := fun f => m (n f)

example : Church.mul (two : Church α) three = fun f x => f (f (f (f (f (f x))))) := rfl

def Church.ofNat : ℕ → Church α
  | 0 => fun _ x => x
  | n + 1 => fun f x => f (Church.ofNat n f x)

theorem Church.ofNat_apply (n : ℕ) (f : α → α) (x : α) :
    Church.ofNat n f x = f^[n] x := by
  induction n with
  | zero => rfl
  | succ n ih =>
    show f (Church.ofNat n f x) = f^[n + 1] x
    rw [ih, Function.iterate_succ_apply']

theorem Church.ofNat_add (m n : ℕ) :
    Church.add (Church.ofNat m) (Church.ofNat n) = (Church.ofNat (m + n) : Church α) := by
  funext f x
  show Church.ofNat m f (Church.ofNat n f x) = Church.ofNat (m + n) f x
  simp only [Church.ofNat_apply, Function.iterate_add_apply]
```
:::
