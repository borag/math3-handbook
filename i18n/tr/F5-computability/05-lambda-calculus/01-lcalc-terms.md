---
title: "Terimler"
source: content/F5-computability/05-lambda-calculus/01-lcalc-terms.md
source_hash: "4dc0d91b"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

λ-hesabı, $x \mapsto x^2 + 1$ kuralını $\lambda x.\, x^2 + 1$ diye yazar ve bu tür kuralları teorinin nesneleri yapar.

::: definition def:lcalc-term (λ-terimi)
Sonsuz bir değişken kümesi seçin: $x, y, z, x', \dots$. **λ-terimleri** (λ-term) üç kuralla verilir:

1. her $x$ değişkeni bir λ-terimidir;
2. $M$ ve $N$ birer λ-terimi ise $(M N)$ uygulaması bir λ-terimidir;
3. $x$ bir değişken ve $M$ bir λ-terimi ise $(\lambda x.\, M)$ soyutlaması bir λ-terimidir.

Başka λ-terimi yoktur. Bu bölümde “terim”, λ-terimi demektir.
:::

::: lean def:lcalc-term
:::

$M N$ uygulaması, $M$'nin $N$'ye uygulanmasıdır. $\lambda x.\, M$ ise $x$'i $M$'ye gönderen fonksiyondur. Uygulama soldan gruplanır, yani $M N P$ terimi $((M N) P)$ demektir. Bir $\lambda$'nın gövdesi olabildiğince sağa uzanır. $\lambda x y.\, M$ terimi $\lambda x.\, \lambda y.\, M$ demektir.

Bir terim, @fig:lcalc-tree içinde çizildiği gibi bir ağaçtır. Terimler üzerindeki fonksiyonları bu ağaç üzerinde özyinelemeyle tanımlarız.

## Serbest ve bağlı değişkenler

Bir $x$ bulunuşu, ağaçta üstündeki en yakın $\lambda x$ tarafından bağlanır. Böyle bir $\lambda x$ yoksa bulunuş serbesttir. Bu, F1'deki [[bound-variable|bağlı değişken]] kavramıdır. Burada bağlayıcı $\forall$ yerine $\lambda$'dır. $x$ değişkeninin $M$ içinde serbest bir bulunuşu varsa $x$'e $M$ **λ-teriminin serbest değişkeni** (free variable of a λ-term) denir. Bu değişkenlerin $\operatorname{FV}(M)$ kümesi şunu sağlar:
$$ \operatorname{FV}(x) = \{ x \}, \qquad \operatorname{FV}(M N) = \operatorname{FV}(M) \cup \operatorname{FV}(N), \qquad \operatorname{FV}(\lambda x.\, M) = \operatorname{FV}(M) \setminus \{ x \}. $$ {#eq:lcalc-fv}
Serbest değişkeni olmayan terim kapalıdır. $x (\lambda x.\, x y)$ teriminde ilk $x$ serbest, ikinci $x$ bağlıdır.

Yalnızca bağlı değişkenlerinin adları farklı olan iki terime **α-denklik** (α-equivalence) bakımından eşit denir ve $M =_\alpha N$ yazılır. Kesin olarak, $=_\alpha$ şu özelliklere sahip en küçük denklik bağıntısıdır: $\lambda x.\, M =_\alpha \lambda y.\, M[y/x]$ bağıntısını içerir ($y$, $M$ içinde bulunmaz) ve terim kurma kurallarıyla korunur. Bundan sonra α-denk terimleri eşit sayarız.

::: figure fig:lcalc-tree {fig=f5-lcalc-tree width=1.0}
Solda $c_2 = \lambda f x.\, f (f x)$ teriminin, sağda $(\lambda x.\, x x)(\lambda y.\, y)$ teriminin ağacı. $@$ düğümü bir uygulamadır: fonksiyon solda, argüman sağdadır. Kesikli bir yay her bağlı bulunuşu kendi $\lambda$'sına bağlar. Bir yaprağın altındaki sayı, o yaprağın de Bruijn indisidir.
:::

@fig:lcalc-tree içindeki sayılar adları tamamen ortadan kaldırır. Her bağlı bulunuşu, bağlayıcısına çıkarken geçilen $\lambda$ düğümlerinin sayısıyla, yani *de Bruijn indisiyle* değiştirin. O zaman $\lambda x y.\, x$ ve $\lambda y z.\, y$ terimlerinin ikisi de $\lambda\, \lambda\, 1$ olur. İki terim ancak ve ancak indis ağaçları aynı ise α-denktir.

::: algorithm alg:lcalc-parse (Bir terimi okuyun)
Girdi: `\x y. x (y z)` gibi bir dizgi (`\` işareti $\lambda$ yerine kullanılır) ve adlandırılmış terimlerin bir tablosu. Çıktı: terimin ağacı; bağlı değişkenler için de Bruijn indisleri kullanılır.

1. bir terimi, soldan uygulanan atomların listesi olarak okuyun. Bir atom bir ad, parantezli bir terim ya da `\x1 ... xk.` ve ardından çevreleyen parantezin sonuna kadar uzanan bir terimdir
2. geçerli konumun çevresinde bağlı olan adların listesini tutun, en içtekinden başlayarak
3. bir adı bu listedeki konumuyla değiştirin; yoksa tablodaki terimle, o da yoksa serbest bir değişkenle değiştirin
:::

`Parse` bu adımları izler, `String` ise bir ağacı adlarla geri yazdırır.

## Yerine koyma

$\lambda x.\, M$ terimini $N$'ye uygulamak, $M$ içinde $x$ yerine $N$ konmuş terimi verir. Bu, F2'deki [[term-substitution|yerine koyma]] işlemidir (@def:fol-term-substitution) ve aynı tehlikeyi taşır. Sabit fonksiyon $\lambda y.\, x$ içinde $x$ yerine $y$ koyun: saf cevap olan $\lambda y.\, y$ birim fonksiyonudur. Serbest $y$ yakalanmıştır. Bu, F2'deki @fig:fol-capture içinde de görülür. Çare, önce bağlı değişkeni yeniden adlandırmaktır.

$M$ içindeki $x$'in serbest bulunuşları yerine $N$ konmasıyla elde edilen $M[N/x]$ yerine koyması, $M$ üzerinde özyinelemeyle tanımlanır:
$$ x[N/x] = N, \quad y[N/x] = y, \quad (P Q)[N/x] = P[N/x]\, Q[N/x], \quad (\lambda y.\, P)[N/x] = \lambda y.\, P[N/x], $$ {#eq:lcalc-subst}
burada $y \ne x$ olur. Son durumda $y$, yeniden adlandırarak $\operatorname{FV}(N) \cup \{ x \}$ dışından seçilir. Böylece $(\lambda y.\, x)[y/x] = \lambda y'.\, y$ olur. de Bruijn indisleriyle yeniden adlandırmaya gerek kalmaz.

::: proposition prop:lcalc-substitution (Yerine koyma lemması) {lean="none: the proof is long and is left to a later pass"}
$x \ne y$ ve $x \notin \operatorname{FV}(P)$ olsun. O zaman
$$ M[N/x][P/y] = M[P/y]\, [\, N[P/y]/x \,]. $$
:::

::: proof
$M$ üzerinde tümevarımla. $M = x$ ise iki taraf da $N[P/y]$ olur. $M = y$ ise $x \notin \operatorname{FV}(P)$ olduğundan iki taraf da $P$ olur. Diğer değişkenler değişmez. Uygulamalar tümevarım hipotezinden çıkar. $M = \lambda z.\, Q$ durumu da, $z$ önce $x$, $y$, $N$ ve $P$'den uzak olacak şekilde yeniden adlandırıldıktan sonra aynı biçimde çıkar.
:::

::: check chk:lcalc-terms
1. $\lambda x.\, x y \lambda z.\, z x$ teriminde bütün parantezleri koyun ve serbest değişkenlerini yazın.
2. $\lambda x y.\, x y$, $\lambda y x.\, y x$ ve $\lambda x y.\, y x$ terimlerinden hangileri α-denktir?
3. $(\lambda x.\, y x)[x z/y]$ ifadesini hesaplayın.
:::
