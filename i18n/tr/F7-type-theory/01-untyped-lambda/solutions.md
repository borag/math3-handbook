---
title: Çözümler
source: content/F7-type-theory/01-untyped-lambda/solutions.md
source_hash: "393eaa3b"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:ulc-rules
1. Fonksiyon $\lambda x.\, 2x + 1$'dir. $4$'e uygulandığında $(\lambda x.\, 2x + 1)\, 4$ olur ve β adımı $2 \cdot 4 + 1$ verir. Aritmetik yapılınca bu $9$ eder.
2. $\lambda x.\, \lambda y.\, \lambda z.\, x + y z$.
3. Bir adım $\lambda y.\, 5 - y$ verir. Bu, argümanını $5$'ten çıkaran fonksiyondur.
:::

::: answer chk:ulc-terms
1. $(\lambda x.(\lambda y.((x y) x)))$. Ağacında iki $\lambda$ düğümü, iki uygulama düğümü ve üç yaprak vardır, bu yüzden boyutu $7$'dir.
2. $\{ y, z \}$. İlk $y$ serbesttir. $\lambda y.y z$ içindeki $y$ bağlıdır. $z$ serbesttir. $x$ bağlıdır.
3. Hayır: serbest değişkenler $\{ y \}$ ve $\{ x \}$'tir ve α-denk terimlerin serbest değişkenleri aynıdır (@prop:ulc-alpha). Evet: iki terimde de içteki $\lambda$ son değişkeni bağlar ve ikisi de $\lambda.\lambda.0$'a çevrilir.
:::

::: answer chk:ulc-substitution
1. 5\. madde uygulanır, çünkü $z$, $z w$ içinde serbesttir. $z', z'', \dots$ arasında $x$ olmayan ve $\{ x, z, w \}$ içinde bulunmayan ilk değişken $z'$'dür, bu yüzden sonuç $\lambda z'.z w z'$ olur.
2. $y(\lambda x.x)$. İlk $x$ serbesttir ve yerine koyma uygulanır. İkincisi bağlıdır ve 3. madde $\lambda x$ noktasında durur.
3. 3\. madde, çünkü $x \notin \operatorname{FV}(y)$. Sonuç $\lambda y.y$ olur.
:::

::: answer chk:ulc-de-bruijn
1. $\lambda.\lambda.0\,1$ ve $\lambda.\lambda.1\,(1\,0)$.
2. $\lambda x.\lambda y.y(x y)$.
3. $\lambda$'nın altında eşik $2$'dir, bu yüzden $0$ ve $1$ kalır, $2$ ise $4$ olur: sonuç $\lambda.0\,1\,4$ olur.
:::

::: answer chk:ulc-beta-eta
1. $(\lambda x.\lambda y.y x)\,a\,(\lambda z.z) \to_\beta (\lambda y.y a)(\lambda z.z) \to_\beta (\lambda z.z)a \to_\beta a$.
2. Evet: bu terim $M = \lambda y.y$ ve $x \notin \operatorname{FV}(M)$ olmak üzere $\lambda x.M x$ biçimindedir ve bu redeksin indirgenmiş hâli $\lambda y.y$'dir. İçindeki β adımı da aynı terimi verir. Hayır: $\lambda x.f x x$ için $M = f x$ gerekir ve $x$, $f x$ içinde serbesttir.
3. Zayıf normalleşendir, çünkü $K I \Omega \to_\beta (\lambda y.\lambda x.x)\,\Omega \to_\beta \lambda x.x$. Güçlü normalleşen değildir, çünkü $\Omega$'yı indirgemek yine $K I \Omega$'yı verir ve bu sonsuza kadar sürer.
:::

::: answer chk:ulc-confluence
1. Terimin iki redeksi vardır: kök ve $(\lambda z.z)w$. Paralel indirgenmiş terimleri terimin kendisi, $(\lambda x.y)w$ ve $y$'dir. İki redeksi birlikte indirgemek de $y$ verir, çünkü kök adımı argümanı siler. Tam açılım $y[x := w] = y$'dir.
2. Hayır. $\lambda x.f x$ teriminin $f$'ye giden tek bir η-adımı vardır. Bu adımı iki kez atın: $N_1 = N_2 = f$ olmak üzere $M \to_\eta N_1$ ve $M \to_\eta N_2$. $f$ teriminin adımı yoktur, bu yüzden $f \to_\eta P$ olan bir $P$ yoktur.
3. Bir terimin normal biçimi olmayabilir, $\Omega$ bunu gösterir. Önerme, normal biçim sayısının $0$ ya da $1$ olduğunu söyler.
:::

::: answer chk:ulc-strategies
1. Normal sırada $K I \Omega \to_\beta (\lambda y.\lambda x.x)\,\Omega \to_\beta \lambda x.x$. Uygulamalı sıra da ilk adımı atar, çünkü $K I$ en soldaki en içteki redekstir. Sonra $\Omega$'yı sonsuza kadar kendisine indirger.
2. $(\lambda z.z)w((\lambda y.y)((\lambda z.z)w))$, sonra $w((\lambda y.y)((\lambda z.z)w))$, sonra $w((\lambda z.z)w)$, sonra $w w$.
3. Evet: içinde bir redeks olsa da bu bir λ-soyutlamasıdır. Hayır: $(\lambda y.y)(\lambda x.x)$ başta bir redekstir, ne bir λ-soyutlamasıdır ne de terimlere uygulanmış bir değişkendir.
:::

## Alıştırmalar

::: solution exr:ulc-free-variables
1. $\lambda x.((x y)(\lambda y.(y x)))$. İki $x$ de $\lambda x$ ile bağlıdır. İlk $y$ serbesttir, ikincisi $\lambda y$ ile bağlıdır. $\operatorname{FV} = \{ y \}$ ve boyut $9$'dur.
2. $((\lambda x.(x x))(\lambda y.(y z)))\,x$. $\lambda x.x x$ içindeki iki $x$ bağlıdır, $y$ bağlıdır, $z$ ile son $x$ serbesttir. $\operatorname{FV} = \{ x, z \}$ ve boyut $11$'dir.
3. $(x(\lambda x.(\lambda y.(x z))))\,y$. İlk $x$ serbesttir, ikincisi $\lambda x$ ile bağlıdır. $\lambda y$ hiçbir bulunuşu bağlamaz, $z$ serbesttir ve son $y$ serbesttir, çünkü $\lambda y$'nin gövdesinde değildir. $\operatorname{FV} = \{ x, y, z \}$ ve boyut $9$'dur.
4. $\lambda x.(\lambda y.(y(\lambda z.(z x))))$. Her bulunuş bağlıdır, bu yüzden terim kapalıdır ve boyutu $8$'dir.

Yalnızca dördüncü terim kapalıdır.
:::

::: solution exr:ulc-reduce-k
$(\lambda x.\lambda y.x)a b \to_\beta (\lambda y.a)b \to_\beta a$ ve $(\lambda x.\lambda y.y)a b \to_\beta (\lambda y.y)b \to_\beta b$. Yani iki argümana uygulanan $K$ birinciyi verir. Normal sırada
$$ S K K a \to_\beta (\lambda y.\lambda z.K z(y z))K a \to_\beta (\lambda z.K z(K z))a \to_\beta K a(K a) \to_\beta (\lambda y.a)(K a) \to_\beta a, $$
$5$ adımda. $a$ herhangi bir değişken olduğundan $S K K$, birim $I$ gibi davranır ve gerçekten $S K K \twoheadrightarrow_\beta \lambda z.z$ olur (@sec:ulc-strategies içindeki tablonun 5. satırı).
:::

::: solution exr:ulc-indices
1. $\lambda.\lambda.1\,(\lambda.0\,1)$, sonra $\lambda.(\lambda.0\,1)\,(\lambda.1\,0)$ ve $Y$ terimi $\lambda.(\lambda.1\,(0\,0))\,(\lambda.1\,(0\,0))$'dir.
2. $\lambda x.\lambda y.y(\lambda z.x y z)$ ve $(\lambda x.x x)(\lambda x.\lambda y.x)$, yani $\omega K$. Başka adlar α-denk cevaplar verir. Paket ilk terim için $\lambda x.\lambda x'.x'(\lambda x''.x x' x'')$ yazdırır.
:::

::: solution exr:ulc-alpha
1. Evet. @def:ulc-alpha ile soldaki $x$ ve $y$'yi, sağdaki $y$ ve $x$'i yeni $u$ ve $v$ değişkenleriyle yeniden adlandırın. İki gövde de $u v(\lambda z.z)$ ve $u v(\lambda x.x)$ olur ve bunlar α-denktir. İki terim de $\lambda.\lambda.1\,0\,(\lambda.0)$'a çevrilir.
2. Hayır. Serbest değişkenler $\{ z \}$ ve $\{ x \}$'tir. Çeviriler $\lambda.\lambda.1\,0\,z$ ve $\lambda.\lambda.1\,0\,x$'tir.
3. Hayır. Dıştaki değişkenler $u$ olarak yeniden adlandırılınca gövdeler $u(\lambda x.x)$ ve $u(\lambda x.u)$ olur ve $\lambda x.x \neq_\alpha \lambda x.u$. Çeviriler $\lambda.0\,(\lambda.0)$ ve $\lambda.0\,(\lambda.1)$'dir.
4. Evet. İki terimde de içteki $\lambda x$, $x$'i bağlar ve dıştaki $\lambda$ hiçbir şeyi bağlamaz. İkisi de $\lambda.\lambda.0$'a çevrilir.
:::

::: solution exr:ulc-rename
1. $\lambda y$ noktasında: $y \neq x$, $x$, $x y$ içinde serbesttir ve $y$, $y z$ içinde serbesttir, bu yüzden 5. madde uygulanır. İlk aday $y'$, $x$ değildir ve $\{ x, y \} \cup \{ y, z \}$ içinde değildir. Sonuç $\lambda y'.(x y')[x := y z] = \lambda y'.y z y'$ olur.
2. $\lambda x$ noktasında: $x \neq z$, $z$ gövdede serbesttir ve $x$, $x y$ içinde serbesttir, bu yüzden 5. madde $x$'i $x'$ olarak yeniden adlandırır. $x'$, $\{ x, z \} \cup \{ x, y \}$ içinde olmayan ilk adaydır. $(\lambda y.x y z)[x := x']$ yeniden adlandırması $\lambda y$ noktasında 4. maddeyi kullanır, çünkü $y \neq x$, $x$, $x y z$ içinde serbesttir ve $y$, $x'$ içinde serbest değildir, böylece gövde $\lambda y.x' y z$ olur. Sonra $[z := x y]$ için $\lambda y$ noktasında 5. madde uygulanır, çünkü $y$, $x y$ içinde serbesttir ve $y$, $y'$ olarak yeniden adlandırılır. Sonuç $\lambda x'.\lambda y'.x' y'(x y)$ olur.
3. $x$, $y(\lambda x.x y)$ içinde serbest değildir, bu yüzden dıştaki $\lambda y$ noktasında 3. madde uygulanır ve terim değişmez: $\lambda y.y(\lambda x.x y)$.

`SubstNamed` fonksiyonu aynı üç sonucu verir. Yeniden adlandırmalar 1. maddede $\lambda y$'den $\lambda y'$'ye, 2. maddede $\lambda x$'ten $\lambda x'$'ye ve $\lambda y$'den $\lambda y'$'ye olur.
:::

::: solution exr:ulc-develop
1. $M$ üzerinde tümevarımla, @def:ulc-development tanımını izleyerek. Bir değişken, 1. kuralla $x \Rightarrow x$ verir. $M = \lambda x.P$ ise tümevarım hipotezi $P \Rightarrow P^*$ ve 2. kural $M \Rightarrow \lambda x.P^*$ verir. $M = (\lambda x.P) Q$ ise $P \Rightarrow P^*$ ve $Q \Rightarrow Q^*$ hipotezleri ile 4. kural $M \Rightarrow P^*[x := Q^*]$ verir. Aksi hâlde $M = P Q$ olur ve 3. kural $M \Rightarrow P^* Q^*$ verir.
2. $\Omega^* = (x x)[x := \omega] = \Omega$, çünkü $\omega$ normal biçimdedir. İkinci terim için $((\lambda y.y x)z)^* = z x$, yani $M^* = (z x)[x := w] = z w$. Üçüncü terim için $D = \lambda x.x x x$ olmak üzere $M^* = (x x x)[x := D] = D D D$ olur, bu da @prop:ulc-omega içindeki $T_1$ terimidir.
3. $(\lambda y.(\lambda z.z)y)^* = \lambda y.y$, bu yüzden $M^* = (x x)[x := \lambda y.y] = (\lambda y.y)(\lambda y.y)$ ve bu bir redekstir. Sonra $M^{**} = y[y := \lambda y.y] = \lambda y.y$ olur, bu da @sec:ulc-strategies içindeki tablonun 13. satırının normal biçimidir. $M^*$ içindeki redeks yerine koymayla oluştu, bu yüzden $M$'nin açılımı onu indirgeyemezdi.
:::

::: solution exr:ulc-weak-not-strong
1. $K I \Omega$, ki bu kapalıdır. İki adımda $\lambda x.x$'e ulaşır (tablonun 6. satırı) ve $\Omega$ içindeki adımla $K I \Omega \to_\beta K I \Omega$ olur.
2. $P$, $M$'nin bir alt terimi olsun ve $P = P_0 \to_\beta P_1 \to_\beta \cdots$ sonsuz olsun. @def:ulc-beta-eta içindeki üç kapanış kuralı bu adımların her birine $M$ içinde, $P$'nin yerinde izin verir, bu yüzden $M$'nin de sonsuz bir indirgemesi vardır. Karşıt tersle, $M$ güçlü normalleşen ise $P$ de öyledir.
3. $(\lambda x.y)\,\Omega$ zayıf normalleşendir ve alt terimi $\Omega$'nın normal biçimi yoktur.
4. $M = N = \omega = \lambda x.x x$. Normal biçimdedir, bu yüzden güçlü normalleşendir ve $\omega\,\omega = \Omega$'nın normal biçimi yoktur.
:::

::: solution exr:ulc-eta
Bir η-adımı serbest değişkenleri değiştirmez: $x \notin \operatorname{FV}(P)$ olduğundan $\operatorname{FV}(\lambda x.P x) = \operatorname{FV}(P)$ olur ve kapanış kuralları terimin geri kalanını korur. Şimdi $M$'nin boyutu üzerinde tümevarım yapın ve iki adımın yerlerine bakın.

İki adım da aynı yerdeyse $N_1 = N_2$ olur. $M = P Q$ ise ve adımlar farklı parçalardaysa, örneğin $P \to_\eta P'$ ve $Q \to_\eta Q'$, o zaman $P' Q$ ve $P Q'$ ikisi de $P' Q'$'ye adım atar. İki adım bir uygulamanın aynı parçasındaysa ya da ikisi de bir $\lambda$'nın gövdesindeyse, tümevarım hipotezi $N_1 = N_2$ ya da tek adımda ortak bir indirgenmiş terim verir. Kapanış kuralları bunu $M$'ye taşır.

Kalan tek durumda bir adım kökte, diğeri gövdededir: $x \notin \operatorname{FV}(P)$ olmak üzere $M = \lambda x.P x \to_\eta P = N_1$ ve diğer adım $P x$ gövdesindedir. Bir değişkenin adımı yoktur ve $P x$ bir λ-soyutlaması değildir, bu yüzden adım $P$'nin içindedir: $P \to_\eta P'$ ve $N_2 = \lambda x.P' x$. $\operatorname{FV}(P') = \operatorname{FV}(P)$ olduğundan $x$, $P'$ içinde serbest değildir, yani $N_2 \to_\eta P'$. Ve $N_1 = P \to_\eta P'$. Demek ki $P'$ ortak indirgenmiş terimdir.
:::

::: solution exr:ulc-substitution-lemma-fails
$M = y$, $N = z$ ve $L = x$ alın, böylece $x \in \operatorname{FV}(L)$ olur. Sol taraf $y[x := z][y := x] = y[y := x] = x$'tir. Sağ taraf $y[y := x][x := z[y := x]] = x[x := z] = z$'dir. Bunlar farklıdır. İspat koşulu $M = y$ durumunda kullanır, orada $L[x := N[y := L]] = L$ gerekir.
:::

::: solution exr:ulc-twenty
$K$ için $\lambda x.\lambda y.x$ yazın. 5. satır, normal sıra:
$$ S K K \to_\beta (\lambda y.\lambda z.K z(y z))K \to_\beta \lambda z.K z(K z) \to_\beta \lambda z.(\lambda y.z)(K z) \to_\beta \lambda z.z. $$
Uygulamalı sıra aynı ilk adımı atar. Sonra en soldaki en içteki redeks kök değil, fonksiyonun içindeki $K z$'dir:
$$ (\lambda y.\lambda z.K z(y z))K \to_\beta (\lambda y.\lambda z.(\lambda y.z)(y z))K \to_\beta (\lambda y.\lambda z.z)K \to_\beta \lambda z.z. $$
İkisi de $4$ adım atar. 13. satır, normal sıra:
$$ (\lambda x.x x)(\lambda y.(\lambda z.z)y) \to_\beta (\lambda y.(\lambda z.z)y)(\lambda y.(\lambda z.z)y) \to_\beta (\lambda z.z)(\lambda y.(\lambda z.z)y) \to_\beta \lambda y.(\lambda z.z)y \to_\beta \lambda y.y, $$
$4$ adımda. Uygulamalı sıra önce argümanı indirger: $(\lambda x.x x)(\lambda y.y) \to_\beta (\lambda y.y)(\lambda y.y) \to_\beta \lambda y.y$, $3$ adımda. 19. satırda her adımda bir redeks vardır, bu yüzden iki strateji aynıdır:
$$ \begin{aligned} (\lambda n.\lambda f.\lambda x.f(n f x))(\lambda f.\lambda x.f x) &\to_\beta \lambda f.\lambda x.f((\lambda f.\lambda x.f x)f x) \\ &\to_\beta \lambda f.\lambda x.f((\lambda x.f x)x) \to_\beta \lambda f.\lambda x.f(f x), \end{aligned} $$
$3$ adımda. `examples` içinde çalıştırılan `go run ./F7/ulc/cmd/ulc 'S K K'` ve `go run ./F7/ulc/cmd/ulc -a 'S K K'` komutları bu izleri yazdırır, diğer iki satırın komutları da öyle.
:::

::: solution exr:ulc-lean-shift
Aşağıdaki dosya Lean 4 ile kontrol edildi. `Tm.size_shift` ispatı, @prop:ulc-shift ispatındaki gibi, tüm eşikler için aynı anda terim üzerinde tümevarımla yapılır. Bir indis için `if`'in iki kolu da boyutu $1$ olan bir terim verir.

```lean
inductive Tm where
  | var : Nat → Tm
  | lam : Tm → Tm
  | app : Tm → Tm → Tm
  deriving Repr, DecidableEq

def Tm.shift (c : Nat) : Tm → Tm
  | .var i => if i < c then .var i else .var (i + 1)
  | .lam m => .lam (m.shift (c + 1))
  | .app m n => .app (m.shift c) (n.shift c)

def Tm.size : Tm → Nat
  | .var _ => 1
  | .lam m => m.size + 1
  | .app m n => m.size + n.size + 1

example : Tm.shift 0 (.var 3) = .var 4 := rfl
example : Tm.shift 1 (.var 0) = .var 0 := rfl
example : Tm.shift 0 (.app (.var 0) (.lam (.app (.var 0) (.var 1)))) =
    .app (.var 1) (.lam (.app (.var 0) (.var 2))) := rfl

theorem Tm.size_shift (m : Tm) (c : Nat) : (m.shift c).size = m.size := by
  induction m generalizing c with
  | var i =>
    simp only [Tm.shift]
    split <;> rfl
  | lam m ih => simp [Tm.shift, Tm.size, ih]
  | app m n ihm ihn => simp [Tm.shift, Tm.size, ihm, ihn]
```
:::

::: solution exr:ulc-substitution-alpha
1. $M$'nin boyutu üzerinde tümevarımla. $M$ bir değişkense $x$ değildir ve 1. madde $M$'yi verir. $M = P Q$ ise $x$ iki parçanın hiçbirinde serbest değildir ve tümevarım hipotezi ile 2. madde $P Q$ verir. $M = \lambda y.P$ ise $y = x$ ya da $x \notin \operatorname{FV}(P)$ olur ve 3. madde $\lambda y.P$ verir.

Serbest değişkenler için $M$'nin boyutu üzerinde, $x \in \operatorname{FV}(M)$ ile tümevarım yapın. $M = x$ ise iki taraf da $\operatorname{FV}(N)$'dir. $M = P Q$ ise $x$'in serbest olduğu parçalar tümevarım hipotezinden gelir, $x$'in serbest olmadığı bir parça ise 1. maddeyle değişmez. $M = \lambda y.P$ ve $y \neq x$, $x \in \operatorname{FV}(P)$ ise 4. madde $\operatorname{FV}(P[x := N]) \setminus \{ y \} = ((\operatorname{FV}(P) \setminus \{ x \}) \cup \operatorname{FV}(N)) \setminus \{ y \}$ verir. $y \notin \operatorname{FV}(N)$ olduğundan bu, $(\operatorname{FV}(M) \setminus \{ x \}) \cup \operatorname{FV}(N)$'dir. 5. madde aynı hesaptır, yalnızca $P$ yerine $P[y := z]$, $y$ yerine $z$ gelir. Tümevarım hipotezi, boyutu $P$'nin boyutu olan $P[y := z]$ için geçerlidir ve $z$ ne $P$ içinde ne de $N$ içinde serbesttir.

2. Önce yeniden adlandırma üzerine bir lemma: $w$, $P$, $N$, $P[x := N]$ ve $x$'in hiçbirinde bulunmuyorsa ve $y \neq x$, $y \notin \operatorname{FV}(N)$ ise $(P[x := N])\{w/y\} =_\alpha P\{w/y\}[x := N]$. Bu, $P$'nin boyutu üzerinde tümevarımla geçerlidir. Burada $N$ serbest $y$ ve $w$ içermez ve soldaki $y$'nin $w$ ile yerine konması yakalanamaz, çünkü $w$, $P[x := N]$ içinde hiçbir yerde yoktur. İki taraf, 5. maddenin seçtiği adlarda farklılaşabilir, bu yüzden yalnızca α-denklik farkıyla aynıdırlar. $P[x := N]$ ile ilgili koşul gereklidir: $P = \lambda u.x y$, $N = u$ ve $w = u'$ için 5. madde $\lambda u$'yu $\lambda u'$ olarak yeniden adlandırır, sol taraf $\lambda u'.u u'$ olur ve sağ taraf $\lambda u''.u u'$ olur. Lemmadan, $y \neq x$ ve $x \in \operatorname{FV}(P)$ ise bu koşulları sağlayan her $w$ için
$$ (\lambda y.P)[x := N] =_\alpha \lambda w.(P\{w/y\}[x := N]), $$
çünkü 4. maddede sağ taraf $\lambda y.P[x := N]$ içinde $y$'yi $w$ olarak yeniden adlandırır, 5. maddede ise $z$'yi $w$ olarak yeniden adlandırır.

Şimdi $M =_\alpha M'$ ile $M$'nin boyutu üzerinde tümevarım yapın. Değişkenler ve uygulamalar, @def:ulc-alpha maddelerinden ve tümevarım hipotezinden gelir. $M = \lambda y.P$ ve $M' = \lambda y'.P'$ olsun. $x$, $M$ içinde serbest değilse $M'$ içinde de serbest değildir (@prop:ulc-alpha) ve 1. madde $M[x := N] = M =_\alpha M' = M'[x := N]$ verir. Aksi hâlde $M$, $M'$, $N$, $M[x := N]$, $M'[x := N]$ ve $x$'in hiçbirinde bulunmayan bir $w$ seçin. O zaman $P\{w/y\} =_\alpha P'\{w/y'\}$ olur, çünkü 3. maddedeki yeni değişken seçimi önemli değildir. Bu terimler $M$'den küçüktür, bu yüzden tümevarım hipotezi $P\{w/y\}[x := N] =_\alpha P'\{w/y'\}[x := N]$ verir ve yukarıdaki eşitlik $M[x := N] =_\alpha M'[x := N]$ verir.
:::

::: solution exr:ulc-de-bruijn-proof
Önce iki olgu gelir. $\Gamma$'nın hiçbir adı $N$ içinde serbest değilse $\ulcorner N \urcorner_\Gamma = \ulcorner N \urcorner$ olur, $N$ üzerinde tümevarımla. Ve $\ulcorner N \urcorner$ kendi dışına işaret eden bir indis içermez, bu yüzden her kaydırma onu sabit bırakır. Gerçekten de köküne göre $e$ derinliğinde bir indis $e$'den küçüktür ve kaydırma yalnızca en az $c + e$ olan indisleri değiştirir.

Şimdi $M$'nin bağlı değişkenleri $x$'ten ve $N$'nin serbest değişkenlerinden farklı olsun. $M$'nin bağlı değişkenlerinin adlarından oluşan, uzunluğu $k$ olan her $\Gamma$ listesi için $M$ üzerinde tümevarımla $\ulcorner M[x := N] \urcorner_\Gamma = \ulcorner M \urcorner_{x, \Gamma}[k := \ulcorner N \urcorner]$ olduğunu ispatlayalım. $x, \Gamma$ listesinde $x$ adının indisi $k$'dir ve $x$, $\Gamma$ içinde değildir.

$M = x$ ise sol taraf $\ulcorner N \urcorner_\Gamma = \ulcorner N \urcorner$ ve sağ taraf $k[k := \ulcorner N \urcorner] = \ulcorner N \urcorner$'dir. $M$, $\Gamma$ içinde bulunan $y \neq x$ değişkeniyse iki taraf da aynı $i < k$ indisidir. $y$, $\Gamma$ içinde değilse iki taraf da $y$'dir. Uygulamalar tümevarım hipotezinden gelir. $M = \lambda y.P$ ise $y \neq x$ ve $y \notin \operatorname{FV}(N)$ olur, bu yüzden 4. maddeyle ya da 3. madde ile @exr:ulc-substitution-alpha alıştırmasının 1. maddesiyle $M[x := N] = \lambda y.P[x := N]$ olur. Sol taraf $\lambda.\ulcorner P[x := N] \urcorner_{\Gamma, y}$'dir ve uzunluğu $k + 1$ olan $\Gamma, y$ listesi için tümevarım hipotezine göre bu $\lambda.(\ulcorner P \urcorner_{x, \Gamma, y}[k + 1 := \ulcorner N \urcorner])$ olur. Sağ taraf $(\lambda.\ulcorner P \urcorner_{x, \Gamma, y})[k := \ulcorner N \urcorner] = \lambda.(\ulcorner P \urcorner_{x, \Gamma, y}[k + 1 := \mathrm{shift}^1_0(\ulcorner N \urcorner)])$'dir ve kaydırma $\ulcorner N \urcorner$'yi sabit bırakır.

$k = 0$ ile bu $\ulcorner M[x := N] \urcorner = \ulcorner M \urcorner_x[0 := \ulcorner N \urcorner]$ verir. Teoremde $\mathrm{shift}^1_0(\ulcorner N \urcorner) = \ulcorner N \urcorner$ olur ve $\ulcorner M \urcorner_x$ içinde kendi dışına işaret eden tek indisler $x$'inkilerdir, bunları yerine koyma değiştirir, bu yüzden $\mathrm{shift}^{-1}_0$ sonucu sabit bırakır. Teoremin 1. maddesine göre bağlı adların seçimi iki tarafı da değiştirmez.
:::

::: solution exr:ulc-triangle-proof
Önce, kurallar üzerinde tümevarımla, $M \Rightarrow M'$ ise $\operatorname{FV}(M') \subseteq \operatorname{FV}(M)$ olur. 1'den 3'e kadar olan kurallar doğrudandır. 4. kuralda, @exr:ulc-substitution-alpha alıştırması ve oradaki 1. maddeyle $\operatorname{FV}(M'[x := N']) \subseteq (\operatorname{FV}(M') \setminus \{ x \}) \cup \operatorname{FV}(N')$ olur ve tümevarım hipotezleriyle bu, $\operatorname{FV}((\lambda x.M) N)$ içinde yer alır.

Şimdi $N \Rightarrow N'$ sabit olsun ve $M \Rightarrow M'$ kuralları üzerinde tümevarım yapın. @sec:ulc-terms kısmındaki anlaşmaya göre $M$'nin bağlı değişkenleri $x$ değildir ve $N$ içinde serbest değildir, dolayısıyla $N'$ içinde de serbest değildir.

1. $M = M'$ bir değişkendir. $x$ ise $M[x := N] = N \Rightarrow N' = M'[x := N']$. Değilse iki taraf da aynı değişkendir ve 1. kural uygulanır.
2. $M = \lambda y.P \Rightarrow \lambda y.P'$. O zaman $M[x := N] = \lambda y.P[x := N]$ olur ve tümevarım hipotezi ile 2. kural $\lambda y.P[x := N] \Rightarrow \lambda y.P'[x := N'] = M'[x := N']$ verir.
3. $M = P Q \Rightarrow P' Q'$. İki parça için tümevarım hipotezi ve 3. kural.
4. $M = (\lambda y.P) Q \Rightarrow P'[y := Q']$, $P \Rightarrow P'$ ve $Q \Rightarrow Q'$ ile. O zaman $M[x := N] = (\lambda y.P[x := N])\, Q[x := N]$ olur ve 4. kural ile tümevarım hipotezleri $M[x := N] \Rightarrow P'[x := N'][y := Q'[x := N']]$ verir. Yerine koyma lemması (@thm:ulc-substitution-lemma), $y \neq x$ değişkenleri ve $y \notin \operatorname{FV}(N')$ koşuluyla, bu terimin $P'[y := Q'][x := N'] = M'[x := N']$ olduğunu söyler.
:::

::: solution exr:ulc-church-rosser-proof
$\downarrow$ bağıntısı yansıyandır ($P = M$ alın) ve simetriktir. Geçişkenlik için $M \twoheadrightarrow_\beta P_1$, $N \twoheadrightarrow_\beta P_1$, $N \twoheadrightarrow_\beta P_2$ ve $L \twoheadrightarrow_\beta P_2$ olsun. @thm:ulc-church-rosser $N$'ye uygulandığında, $P_1 \twoheadrightarrow_\beta Q$ ve $P_2 \twoheadrightarrow_\beta Q$ olan bir $Q$ vardır ve o zaman $M \twoheadrightarrow_\beta Q$ ve $L \twoheadrightarrow_\beta Q$ olur. $M \to_\beta N$ ise $N$ ortak bir indirgenmiş terimdir, bu yüzden $\downarrow$ bağıntısı $\to_\beta$'yı içerir. $=_\beta$, $\to_\beta$'yı içeren en küçük denklik bağıntısı olduğundan $\downarrow$ içinde yer alır. Tersine, $M \twoheadrightarrow_\beta P$ ve $N \twoheadrightarrow_\beta P$ ise $M =_\beta P =_\beta N$ olur. Bu, @prop:ulc-unique-normal-form önermesinin 1. maddesidir.

$N$ normal biçimdeyken $M =_\beta N$ ise 1. madde, $M \twoheadrightarrow_\beta P$ ve $N \twoheadrightarrow_\beta P$ olan bir $P$ verir. Normal biçimdeki bir terimin adımı yoktur, bu yüzden $P = N$ olur ve $M \twoheadrightarrow_\beta N$ elde edilir.
:::

::: solution exr:ulc-nu
1. Ağaç sonsuz olsun. Kökün sonlu sayıda çocuğu vardır ve kök dışındaki her düğüm bunlardan birinin altındadır, bu yüzden bir çocuğun alt ağacı sonsuzdur. Böyle bir çocuk seçin ve orada aynısını yineleyin. Bu, kökten başlayan sonsuz bir yol verir, oysa ağacın böyle bir yolu yoktur.
2. Ağacın düğümleri $M = M_0 \to_\beta \cdots \to_\beta M_n$ biçimindeki sonlu indirgemeler olsun ve böyle bir indirgemenin çocukları onun bir adımla genişletilmiş hâlleri olsun. Bir terimin sonlu sayıda redeksi vardır, bu yüzden her düğümün sonlu sayıda çocuğu vardır ve sonsuz bir yol, $M$'nin sonsuz bir indirgemesi olurdu. 1. maddeye göre ağaç sonludur, bu yüzden indirgemelerinin en büyük bir uzunluğu vardır: $\nu(M)$. $M \to_\beta N$ ise $N \in \mathrm{SN}$ olur ve $N$'nin en uzun indirgemesinin önüne $M \to_\beta N$ adımını koymak $\nu(M) \ge \nu(N) + 1$ olduğunu gösterir.
3. @fig:ulc-opening içinde en üstteki terimden $z z$'ye giden her yol $2$ ya da $3$ adım sürer ve $z z$'nin adımı yoktur, bu yüzden en uzun indirgeme $3$ adımdır.
:::

::: solution exr:ulc-church1941
1. $K = \lambda x.\lambda y.x$ içinde $y$ değişkeni $x$ gövdesinde serbest değildir. $I = \lambda x.x$ ve $\omega = \lambda x.x x$ içinde değişken gövdede serbesttir ve $\Omega$, λI-terimlerinin bir uygulamasıdır. $\lambda x.y$ içinde $x$, $y$ içinde serbest değildir.
2. Adım üzerinde tümevarımla. $x \in \operatorname{FV}(M)$ olmak üzere kökteki bir $(\lambda x.M) N \to_\beta M[x := N]$ adımı için @exr:ulc-substitution-alpha alıştırması $\operatorname{FV}(M[x := N]) = (\operatorname{FV}(M) \setminus \{ x \}) \cup \operatorname{FV}(N) = \operatorname{FV}((\lambda x.M) N)$ verir. $M[x := N]$ içindeki her $\lambda z.P$, $M$ ya da $N$ içindekilerden birinden ya da 5. maddedeki bir yeniden adlandırmadan gelir ve aynı formülle gövdesi $z$ serbest değişkenini korur. $\lambda z.P$ içindeki bir adım $P$'nin serbest değişkenlerini korur, yani $z$ gövdede serbest kalır.
3. $x \in \operatorname{FV}(M)$ olduğundan @def:ulc-substitution 1. maddesi $M[x := N]$ içine $N$'nin bir kopyasını koyar. 5. maddedeki yeniden adlandırmalar yalnızca $M$'nin bağlı değişkenlerini değiştirir ve $N$'nin hiçbir serbest değişkeni yakalanmaz. $N$'nin sonsuz bir indirgemesi, kapanış kurallarıyla bu kopyanın içinde yürür.
4. $(\lambda x.y)\,\Omega$ içinde kökteki adım, sonsuz indirgemesi olan $\Omega$'yı siler. Bunun için $x$'in gövdede serbest olmadığı bir $\lambda x$ gerekir. $K I \Omega$ içinde ikinci adım $(\lambda y.I)\,\Omega \to_\beta I$, $\Omega$'yı siler ve $\lambda y$, $K$'dan gelir. 3. maddeye göre bir λI-teriminin hiçbir adımı böyle bir alt terimi silmez. Church ve Rosser daha fazlasını ispatladı: λI-hesabında normal biçimi olan bir terim güçlü normalleşendir [@churchrosser1936]. Barendregt bunu λI için korunum teoremi olarak verir [@barendregt1984, Kısım 11.3].
:::

::: solution exr:ulc-takahashi
Paralel indirgeme $\Rightarrow$ şu dört kuralı sağlayan en küçük bağıntıdır. Birincisi, her değişken için ve $\mathsf{K}$ ile $\mathsf{S}$ için $a \Rightarrow a$. İkincisi, $P \Rightarrow P'$ ve $Q \Rightarrow Q'$ ise $P Q \Rightarrow P' Q'$. Üçüncüsü, $P \Rightarrow P'$ ise her $Q$ için $\mathsf{K} P Q \Rightarrow P'$. Dördüncüsü, $P \Rightarrow P'$, $Q \Rightarrow Q'$ ve $R \Rightarrow R'$ ise $\mathsf{S} P Q R \Rightarrow P' R'(Q' R')$. @lem:ulc-parallel içindeki gibi, her terim için $P \Rightarrow P$ olur, bir adım bir paralel adımdır ve bir paralel adım bir adımlar dizisidir. Tam açılım şöyledir: her atom için $a^* = a$, $(\mathsf{K} P Q)^* = P^*$, $(\mathsf{S} P Q R)^* = P^* R^*(Q^* R^*)$ ve diğer her uygulama için $(P Q)^* = P^* Q^*$.

Üçgen özelliği: $M \Rightarrow N$ ise $N \Rightarrow M^*$. $M$'nin boyutu üzerinde tümevarımla. Bir atom için $N = M = M^*$. $M = \mathsf{K} P Q$ ise iki durum vardır. Ya $P \Rightarrow P'$ olmak üzere $N = P'$ olur ve tümevarım hipotezi $P' \Rightarrow P^* = M^*$ verir. Ya da son kural uygulama kuralıdır. O zaman $\mathsf{K} P$ bir adım biçiminde olmadığından $N = \mathsf{K} P' Q'$ olur ve $P' \Rightarrow P^*$ ile $\mathsf{K}$ kuralı $N \Rightarrow P^*$ verir. $M = \mathsf{S} P Q R$ ise ya $N = P' R'(Q' R')$ olur ve uygulama kuralını üç kez tümevarım hipotezleriyle kullanmak $N \Rightarrow P^* R^*(Q^* R^*)$ verir. Ya da $N = \mathsf{S} P' Q' R'$ olur ve $\mathsf{S}$ kuralı aynısını verir. Diğer her $M = P Q$ uygulaması için yalnızca uygulama kuralı geçerlidir, bu yüzden $N = P' Q'$ olur ve $N \Rightarrow P^* Q^* = M^*$ elde edilir. λ-hesabının aksine yerine koyma lemmasına gerek yoktur, çünkü adımlar yalnızca alt terimleri taşır.

Yani $\Rightarrow$ elmas özelliğini taşır ve @lem:ulc-tiling, ardından gelen açıklamayla birlikte adımların konfluent olduğunu gösterir.
:::
