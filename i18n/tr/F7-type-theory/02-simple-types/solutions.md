---
title: Çözümler
source: content/F7-type-theory/02-simple-types/solutions.md
source_hash: "63175b3f"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:stlc-rules
1. $\Gamma = x : o, y : o \to o$ için,
$$ \dfrac{\dfrac{\dfrac{\dfrac{}{\Gamma \vdash y : o \to o}\ \mathrm{var} \quad \dfrac{}{\Gamma \vdash x : o}\ \mathrm{var}}{\Gamma \vdash y x : o}\ {\to}\mathrm{E}}{x : o \vdash \lambda y{:}o \to o.y x : (o \to o) \to o}\ {\to}\mathrm{I}}{\vdash \lambda x{:}o.\lambda y{:}o \to o.y x : o \to (o \to o) \to o}\ {\to}\mathrm{I} $$
2. Yalnızca ikincisi. Birincisinde ${\to}\mathrm{E}$ için $x : A \to o$ ve $x : A$ gerekir, bağlam ise $x$'e tek bir tip, yani $o \to o$ tipini verir. Bu yüzden $A \to o = o \to o$ olur, bu da $A = o$ verir. Ayrıca $A = o \to o$ olur ve ikisi birlikte $o = o \to o$ verir. İkincisinde $f : o \to o, x : o$ bağlamında $f x : o$ için var, var, ${\to}\mathrm{E}$ türetimi vardır, sonra ${\to}\mathrm{I}$ gelir. Üçüncüsünde içteki $\lambda x$, gövdedeki $x$'i bağlar. Farklı değişkenli bir bağlamın gerektirdiği $\lambda x{:}o.\lambda x'{:}o \to o.x'$ yeniden adlandırmasından sonra gövdenin tipi $o \to o$ olur. Bu yüzden terimin tipi $o \to (o \to o) \to o \to o$ olur, $o \to (o \to o) \to o$ olmaz.
3. $M = \lambda x{:}o \to o.x$.
:::

::: answer chk:stlc-properties
1. $\vdash \lambda x.\lambda y.x y(y x) : C$ olsun. @prop:stlc-generation önermesinin 3. maddesi iki kez kullanılınca $x : A, y : B \vdash x y(y x) : D$ elde edilir. 2. madde, $x y$ ve $y x$ için tipler verir. Sonra yine 2. madde ve 1. madde, $x y$ için $A = B \to E$, $y x$ için $B = A \to F$ verir ($E$ ve $F$ bazı tiplerdir). Böylece $A = (A \to F) \to E$ olur ve $A$, kendisinin bir parçası olurdu, tıpkı @prop:stlc-no-omega ispatındaki gibi. Böyle bir tip yoktur.
2. $(\lambda x.x)(\lambda y.y)$ terimi de $\alpha \to \alpha$ esas tipine sahiptir: argüman bir $A \to A$ tipi alır, fonksiyon da $(A \to A) \to A \to A$ tipini alır. İki terimin tipleri aynıdır, yani bütün $A \to A$ tipleridir. Bu yüzden bu adım kümeyi büyütmez.
3. $M = \lambda y.P$ durumunda. Burada $y \notin \operatorname{FV}(N)$ olması, @def:ulc-substitution gereğince yeniden adlandırma olmadan $M[x := N] = \lambda y.P[x := N]$ verir. $y \notin \operatorname{dom}(\Gamma)$ olması da $\Gamma, y : C$'yi bir bağlam yapar. Bu bağlamda $N$, @prop:stlc-weakening gereğince tipini korur.
:::

::: answer chk:stlc-inference
1. $x$ için $t_1$, $y$ için $t_2$, $y x$ için $t_3$ alınırsa $\tau = t_1 \to t_2 \to t_3$ ve $E = \{ t_2 = t_1 \to t_3 \}$ olur. 5. adım $t_2$ yerine $t_1 \to t_3$ koyar. Esas tip $t_1 \to (t_1 \to t_3) \to t_3$ olur, yeniden adlandırılınca $\alpha \to (\alpha \to \beta) \to \beta$.
2. Evet: $\alpha$ ve $\beta$ yerine $o$ koyun. Hayır: $\alpha \to \beta \to \alpha$, $\alpha \to (\beta \to \alpha)$ demektir. Bunu $(o \to o) \to (o \to o)$ ile eşleştirmek için $\alpha = o \to o$ ve $\alpha = o$ gerekir. Hayır: bir tipin örneğinde atomların bulunuş sayısı en az tipinki kadardır. $\alpha \to \alpha$'da iki tane var, ötekinde üç.
3. 5\. adım, bulunma kontrolünde. Denklemler $t_1 = t_2 \to t_3$, $t_2 = t_1 \to t_4$ ve $t_3 = t_4 \to t_5$'tir. Birincisi $t_1$ yerine $t_2 \to t_3$ koyar. İkincisi $t_2 = (t_2 \to t_3) \to t_4$ olur ve $t_2$ iki yanda da bulunur.
:::

::: answer chk:stlc-weak
1. $\delta(o \to o \to o) = 3$, $\delta((o \to o) \to o) = 3$ ve $\delta(N_{o \to o}) = 4$. Çünkü $N_{o \to o} = N \to N$ ve $\delta(N) = 3$.
2. Adım $(\lambda z{:}o.z)\,y$ verir. Bu, 3. duruma göre yeni bir redekstir: $x y$ gövdesinde $x\,y$ alt terimi vardır ve $Q = \lambda z{:}o.z$ bir soyutlamadır. Derecesi $\delta(o \to o) = 2$'dir ve indirgenen redeksin derecesi $\delta((o \to o) \to o) = 3$'ten küçüktür.
3. En büyük dereceli en soldaki redeksin argümanında aynı dereceden başka bir redeks olabilir. Adım, değişkenin her bulunuşu için bu redeksi bir kez kopyalar. O zaman $n$ sayısı artar ve çift azalmaz. @exr:stlc-creation bir örnek verir.
:::

::: answer chk:stlc-tait
1. $N \in \mathrm{Red}_o = \mathrm{SN}$ olsun. $(\lambda x.x) N$ terimindeki bir indirgeme $N$'nin içinde adımlar atar ve belki bir kez kökte adım atar. Bu adım $N$'nin bir indirgenmiş terimini verir. Ondan sonraki adımlar, $N$'nin bir indirgenmiş teriminin adımlarıdır. $N$ ve indirgenmiş terimleri SN'de olduğundan $(\lambda x.x) N$'nin her indirgemesi sonludur. Yani $(\lambda x.x) N \in \mathrm{Red}_o$ ve $\lambda x.x \in \mathrm{Red}_{o \to o}$.
2. Evet: $\lambda x.x x$ normaldir, bu yüzden $\mathrm{SN} = \mathrm{Red}_o$ içindedir. Hayır: $\lambda x.x x \in \mathrm{SN} = \mathrm{Red}_o$ olur ve $(\lambda x.x x)(\lambda x.x x) = \Omega$ SN'de değildir.
3. $A$ için CR1, $N \in \mathrm{SN}$ verir, bu yüzden $\nu(N)$ vardır. $A$ için CR2, $N' \in \mathrm{Red}_A$ verir.
:::

::: answer chk:stlc-expressive
1. Tipler çıkarılırsa $\mathit{zero}\,\overline{0} \to_\beta \lambda f.\lambda x.\overline{0}\,(\lambda y.x)\,(f x) \to_\beta \lambda f.\lambda x.(\lambda x'.x')(f x) \to_\beta \lambda f.\lambda x.f x = \overline{1}$, $3$ adımda. Ayrıca $\mathit{zero}\,\overline{2} \to_\beta \lambda f.\lambda x.\overline{2}\,(\lambda y.x)\,(f x)$ olur. Bu da $\lambda f.\lambda x.(\lambda y.x)((\lambda y.x)(f x))$'e, sonra $\lambda f.\lambda x.x = \overline{0}$'a indirgenir.
2. $\lambda y.f x$'i $x$'e $n$ kez uygular. $n = 0$ için sonuç $x$, $n \ge 1$ için $f x$'tir. Yani $0$'da $0$, başka yerde $1$ olan fonksiyondur, genişletilmiş polinom $\operatorname{ifzero}(n, 0, 1)$.
3. Bir sayının kökünde iki $\lambda$ vardır, $\lambda f{:}o \to o.f$'de ise bir tane. Bu terim, $\overline{1} = \lambda f{:}o \to o.\lambda x{:}o.f x$ ile η-eşittir, çünkü $\overline{1}$ ona η-indirgenir.
:::

## Alıştırmalar

::: solution exr:stlc-first-types
1. $\Gamma = x : o \to o, y : o$ için: var, $\Gamma \vdash x : o \to o$ ve $\Gamma \vdash y : o$ verir. ${\to}\mathrm{E}$, $\Gamma \vdash x y : o$ verir. ${\to}\mathrm{I}$ iki kez uygulanınca yargı elde edilir.
2. $\Gamma = x : o, f : o \to o \to o$ için: var, $\Gamma \vdash f : o \to o \to o$ ve $\Gamma \vdash x : o$ verir. ${\to}\mathrm{E}$, $\Gamma \vdash f x : o \to o$ verir. ${\to}\mathrm{E}$ yine $\Gamma \vdash x : o$ ile $\Gamma \vdash f x x : o$ verir. ${\to}\mathrm{I}$ iki kez uygulanınca yargı elde edilir.
3. $\Gamma = g : (o \to o) \to o$ için: var, $\Gamma, z : o \vdash z : o$ verir ve ${\to}\mathrm{I}$, $\Gamma \vdash \lambda z{:}o.z : o \to o$ verir. Var, $\Gamma \vdash g : (o \to o) \to o$ verir. ${\to}\mathrm{E}$, $\Gamma \vdash g(\lambda z{:}o.z) : o$ verir. ${\to}\mathrm{I}$ yargıyı verir.
4. Türetilemez. Son kural ${\to}\mathrm{I}$ olurdu ve $x : o \to o \vdash x x : o$'dan gelirdi. Bu da $x : A \to o$ ve $x : A$ ile ${\to}\mathrm{E}$'den gelirdi. @prop:stlc-generation önermesinin 1. maddesi iki tipi de $o \to o$ yapar. Bu yüzden $A = o$ ve sonra $A = o \to o$ olur, bu imkânsızdır. `stlc` komutu `(→E) x needs an argument of type o, but x has type o → o` yazdırır.
:::

::: solution exr:stlc-typable
1. $\alpha \to (\alpha \to \beta) \to \beta$.
2. $((\alpha \to \alpha) \to \beta) \to \beta$.
3. $(\alpha \to \alpha \to \beta) \to \alpha \to \beta$: $x$'in iki argümanı da $y$'dir, bu yüzden tipleri aynıdır.
4. Tip yok: $z z$ alt teriminin tipi yoktur (@prop:stlc-no-omega). @alg:stlc-infer, bulunma kontrolünde, $z z$'in $t_3 = t_3 \to t_4$ denkleminde başarısız olur. İndirgenmiş terimi $\lambda y.y$'nin tipi $\alpha \to \alpha$'dır.
5. $\alpha \to \beta \to \beta$.

`stlc -infer` komutu bu tipleri ve başarısızlığı yazdırır.
:::

::: solution exr:stlc-twice
1. $\overline{0} : \alpha \to \beta \to \beta$, $\overline{1} : (\alpha \to \beta) \to \alpha \to \beta$ ve $\overline{2}$ ile $\overline{3}$'ün ikisi de $(\alpha \to \alpha) \to \alpha \to \alpha$ tipindedir. $\overline{1}$'de $f$ bir kez uygulanır, bu yüzden değerinin tipini argümanının tipine bağlayan bir şey yoktur. $\overline{2}$'de $f$'nin değeri yine $f$'nin argümanı olur ve $f(f x)$ denklemi iki tipi eşit yapar.
2. $\mathit{twice}\,\mathit{twice}$'ın esas tipi $(\alpha \to \alpha) \to \alpha \to \alpha$'dır. Türetiminde ikinci kopya $N_\alpha = (\alpha \to \alpha) \to \alpha \to \alpha$ tipini, birinci kopya $N_{\alpha \to \alpha} = ((\alpha \to \alpha) \to \alpha \to \alpha) \to (\alpha \to \alpha) \to \alpha \to \alpha$ tipini alır, tıpkı @sec:stlc-weak kısmındaki $2_{o \to o}\,2_o$ gibi. Curry biçiminde bir terim iki tipi de alabilir. Church biçiminde iki kopya farklı terimlerdir.
:::

::: solution exr:stlc-church-s
$S_{A,B,C} = \lambda x{:}A \to B \to C.\lambda y{:}A \to B.\lambda z{:}A.x z(y z)$ terimi $(A \to B \to C) \to (A \to B) \to A \to C$ tipindedir. $K_{A,B} = \lambda x{:}A.\lambda y{:}B.x$ terimi de $A \to B \to A$ tipindedir. $S K K : A \to A$ için $C = A$ alın. Birinci $K$'nin tipi $A \to B \to A$, ikincinin tipi $A \to B$ olmalıdır. Bu yüzden $B$, ikinci $K$ için bir $B' \to A$ oku olmalıdır ve ikinci $K$, $K_{A,B'}$'dür. Böylece
$$ S_{A,\,B' \to A,\,A}\;K_{A,\,B' \to A}\;K_{A,\,B'} : A \to A $$
her $B'$ tipi için geçerlidir. $A = B' = o$ için `go run ./F7/stlc/cmd/stlc '(λx:o->(o->o)->o.λy:o->o->o.λz:o.xz(yz))(λx:o.λy:o->o.x)(λx:o.λy:o.x)'` komutu, ilk satırı (sonuç) `: o → o` ile biten bir türetim yazdırır.
:::

::: solution exr:stlc-expansion
1. $(\lambda x.\lambda y.y)(\lambda z.z z) \to_\beta \lambda y.y$, tipi $\alpha \to \alpha$. Terimin $z z$ alt terimi vardır, bu yüzden @prop:stlc-no-omega gereğince tipi yoktur.
2. İndirgenmiş $(\lambda x.x)(\lambda x.x)$ terimi $\alpha \to \alpha$ tipindedir. İki kopya $(\alpha \to \alpha) \to \alpha \to \alpha$ ve $\alpha \to \alpha$ tiplerindedir. Terimin $i\,i$ alt terimi vardır, bu yüzden tipi yoktur: adımdan önce iki kopya, tek tipli tek bir argümandır.
3. $P$ üzerinde tümevarımla, bütün $\Gamma$ ve $B$ için aynı anda. $P = x$ ise $\Gamma \vdash Q : B$ olur, bu yüzden @prop:stlc-unique-type gereğince $B = A$ ve var, $\Gamma, x : A \vdash x : A$ verir. $P = y \ne x$ ise zayıflatma $\Gamma, x : A \vdash y : B$ verir. $P = P_1 P_2$ ya da $P = \lambda y{:}C.P_1$ ise ($y$, $x$'ten ve $\operatorname{dom}(\Gamma)$ öğelerinden farklı olacak biçimde yeniden adlandırılmış), @prop:stlc-generation önermesinin 2. ve 3. maddeleri $P[x := Q]$'nun türetimini parçalar. Tümevarım hipotezi (ikinci durumda $Q$'nun $\Gamma, y : C$'ye zayıflatılmasıyla) $P$'nin parçaları için $x : A$'lı bağlamda aynı yargıları verir ve ${\to}\mathrm{E}$ ya da ${\to}\mathrm{I}$ bunları birleştirir. Sonra ${\to}\mathrm{I}$ ve ${\to}\mathrm{E}$, $\Gamma \vdash (\lambda x{:}A.P) Q : B$ verir. $P = x$ durumu, Curry biçiminde geçerli olmayan @prop:stlc-unique-type önermesini kullanır. 1. ve 2. maddeler buradan kaçar.
:::

::: solution exr:stlc-skk
$S$'deki $x$, $y$ ve $z$ değişkenlerinin tipleri $t_1$, $t_2$ ve $t_3$'tür. Üç uygulaması $t_4$, $t_5$ ve $t_6$ alır. Birinci $K$ için $t_7$ ve $t_8$, $S K$ uygulaması için $t_9$, ikinci $K$ için $t_{10}$ ve $t_{11}$, bütün terim için $t_{12}$ alınır. Denklemler şunlardır:
$$ \begin{gathered} t_1 = t_3 \to t_4, \quad t_2 = t_3 \to t_5, \quad t_4 = t_5 \to t_6, \\ t_1 \to t_2 \to t_3 \to t_6 = (t_7 \to t_8 \to t_7) \to t_9, \quad t_9 = (t_{10} \to t_{11} \to t_{10}) \to t_{12}. \end{gathered} $$
`go run ./F7/stlc/cmd/stlc -infer '(λx.λy.λz.xz(yz))(λx.λy.x)(λx.λy.x)'` komutu bunları ve $15$ birleştirme adımını yazdırır, `type α → α` ile biter. Yolda $t_9$ yerine $(t_7 \to t_8) \to t_7 \to t_7$ koyar, bu $S K$'nin tipidir. Sonra $t_7$ yerine $t_{10}$, $t_8$ yerine $t_{11} \to t_{10}$ ve $t_{12}$ yerine $t_{10} \to t_{10}$ koyar. Bütün terimin tipi $\tau(M) = t_{12}$'dir, yani $t_{10} \to t_{10}$ olur ve komut bunu `α → α` diye yazdırır. Böylece birinci $K$, $t_{10} \to (t_{11} \to t_{10}) \to t_{10}$ tipinde, ikinci $K$ ise $t_{10} \to t_{11} \to t_{10}$ tipinde kullanılır, tıpkı @exr:stlc-church-s alıştırmasındaki $A = t_{10}$ ve $B' = t_{11}$ gibi.
:::

::: solution exr:stlc-weak-trace
İki redeksin de fonksiyonları $(o \to o) \to o \to o$ tipindedir, bu yüzden ikisinin de derecesi $3$'tür: fonksiyonu $\lambda x{:}o \to o.\lambda y{:}o.x(x y)$ olan kök ve `a` yolundaki $(\lambda z{:}o \to o.z)(\lambda w{:}o.w)$ argümanı. `stlc -weak` komutu şunu yazdırır:

```text
0   (3,2)  contract degree 3 at "a"  (λx.λy.x(xy))((λz.z)(λw.w))
1   (3,1)  contract degree 3 at ""  (λx.λy.x(xy))(λw.w)
2   (2,2)  contract degree 2 at "ba"  λy.(λw.w)((λw.w)y)
3   (2,1)  contract degree 2 at "b"  λy.(λw.w)y
4   (0,0)  normal  λy.y
```

`a` yolundaki redeks kökün sağında başlar ve önce indirgenir. Kökteki adım, $x$ iki kez fonksiyon yerinde olduğu için, @lem:stlc-created lemmasının 3. durumuna göre $2$ dereceli iki redeks oluşturur. Normal biçim $4$ adımdan sonra $\lambda y{:}o.y$'dir. Önce kök indirgenirse sonuç $\lambda y{:}o.((\lambda z.z)(\lambda w.w))(((\lambda z.z)(\lambda w.w))\,y)$ olur. Burada $3$ dereceli redeksin iki kopyası vardır, bu yüzden çift $(3, 2)$ kalır ve azalmaz.
:::

::: solution exr:stlc-closed-normal
@lem:stlc-closed-normal ispatındaki gibi, normal bir terim ya bir soyutlamadır ya da $m \ge 0$ ve $y$ bağlamda olmak üzere $y\,Q_1 \cdots Q_m$ biçimindedir. Çünkü bir argümana uygulanmış soyutlama bir redekstir. Her maddede şimdiye kadar bağlanan değişkenlerin tipi $o$'dur. İstisna, 2. ve 3. maddelerdeki $f$'dir. O en son bağlanır, yani geriye kalan tip $o$'dur. Geriye kalan tip bir ok tipi iken $y\,Q_1 \cdots Q_m$ terimi $o$ tipinde olurdu, bu yüzden terim bir soyutlamadır. Bu yüzden her terim, tipinin başındaki her ok için bir λ ile başlar.

1. Terim, $x : o, y : o$ bağlamında $o$ tipinde normal bir $Q$ ile $\lambda x{:}o.\lambda y{:}o.Q$'dur. $Q$'nun başının tipi $o$'dur, yani $m = 0$ ve $Q$, $x$ ya da $y$'dir. Terimler $\lambda x{:}o.\lambda y{:}o.x$ ve $\lambda x{:}o.\lambda y{:}o.y$'dir.
2. Terim, $f : o \to o$ bağlamında $o$ tipinde bir $Q$ ile $\lambda f{:}o \to o.Q$'dur. O zaman $Q = f\,Q_1$ olur ve $Q_1$ aynı bağlamda yine $o$ tipindedir. Böyle en kısa bir $Q$ daha kısa birini verirdi. Yani yoktur. Bölüm 3 bunu, $(o \to o) \to o$'nun ispatının olmaması olarak okur.
3. Terim, $x : o, f : o \to o$ bağlamında $o$ tipinde bir $Q$ ile $\lambda x{:}o.\lambda f{:}o \to o.Q$'dur. Yani $Q = x$ ya da $Q = f\,Q_1$ ve $Q = f^n x$'tir. Terimler $n \ge 0$ için $\lambda x{:}o.\lambda f{:}o \to o.f^n x$'tir: argümanları ters sırada yazılmış sayılar.
:::

::: solution exr:stlc-infer-combinators
$C$ için, $x, y, z$ yerine $t_1, t_2, t_3$ ve $x z$ ile $x z y$ yerine $t_4, t_5$ alınırsa denklemler $t_1 = t_3 \to t_4$ ve $t_4 = t_2 \to t_5$ olur. Tip $(t_3 \to t_2 \to t_5) \to t_2 \to t_3 \to t_5$'tir. $B$ için, $y z$ yerine $t_4$ ve $x(y z)$ yerine $t_5$ alınırsa denklemler $t_2 = t_3 \to t_4$ ve $t_1 = t_4 \to t_5$ olur. Komut şunu yazdırır:

| Terim | Esas tip |
| --- | --- |
| $S K$ | $(\alpha \to \beta) \to \alpha \to \alpha$ |
| $K I$ | $\alpha \to \beta \to \beta$ |
| $C$ | $(\alpha \to \beta \to \gamma) \to \beta \to \alpha \to \gamma$ |
| $B$ | $(\alpha \to \beta) \to (\gamma \to \alpha) \to \gamma \to \beta$ |
| $\lambda x.\lambda y.x(\lambda z.y)$ | $((\alpha \to \beta) \to \gamma) \to \beta \to \gamma$ |

$S K$'nin tipi, $K I$'nin tipinin, $\alpha$ yerine $\alpha \to \beta$ ve $\beta$ yerine $\alpha$ konularak elde edilen bir örneğidir. İki terim de ikinci argümanını döndüren bir terime indirgenir, ama $S K$ birinci argümanını ikinciye uygular ve bu yüzden ondan daha fazlasını ister. Başka hiçbir tip bir başkasının örneği değildir. Bir örnekte atomların bulunuş sayısı en az o tipteki kadardır. Bu yüzden ancak daha az ya da eşit sayıda atomu olan bir tip daha genel olabilir. Son üçünden her birini $\alpha \to \beta \to \beta$ ya da $(\alpha \to \beta) \to \alpha \to \alpha$ ile eşleştirmek, bir değişkenin iki farklı tipe eşit olmasını ister. Son üçün arasında $C$ ve $B$'nin tiplerinde altışar atom bulunuşu vardır. Biri ötekinin örneği olsaydı, yerine koyma her değişkene bir atom koymak zorunda olurdu. Bu da biçimi korur, oysa biçimleri farklıdır. $\lambda x.\lambda y.x(\lambda z.y)$'nin tipinde beş tane vardır, bu yüzden öteki ikisinden birinden daha genel olabilecek tek aday odur. Onun birinci argüman tipi $(\alpha \to \beta) \to \gamma$'dır. $C$ ve $B$'nin birinci argüman tipleri ise bir değişkenle başlar: $\alpha \to \beta \to \gamma$ ve $\alpha \to \beta$. Bir yerine koyma, $\alpha \to \beta$ okunu o değişkene eşit yapmak zorunda kalırdı ve hiçbir yerine koyma bunu yapamaz.
:::

::: solution exr:stlc-tower-count
@sec:stlc-weak kısmındaki gibi $2_o$ ve $3_o$'nun $(o \to o) \to o \to o$ tipi için `N` kullanılırsa komutlar `stlc -weak '(λf:N.λx:o->o.f(fx))(λf:o->o.λx:o.f(f(fx)))'` ve benzerleridir. Şunları verirler:

| Terim | Adım | İlk çiftler | Normal biçim |
| --- | --- | --- | --- |
| $2_{o \to o}\,3_o$ | $6$ | $(4,1), (3,2), (3,1), (2,3)$ | $\overline{9}$ |
| $3_{o \to o}\,2_o$ | $10$ | $(4,1), (3,3), (3,2), (3,1)$ | $\overline{8}$ |
| $3_{o \to o}\,3_o$ | $16$ | $(4,1), (3,3), (3,2), (3,1)$ | $\overline{27}$ |

ve $3^2 = 9$, $2^3 = 8$, $3^3 = 27$. İlk adım, birinci sayıda $f$'nin bulunuş sayısı kadar $3$ dereceli redeks oluşturur. Sonra $2$ dereceli turlar $3$, $6$ ve $12$ adımdır. $3_{o \to o}\,2_o$ terimi $2_{o \to o}\,3_o$'dan daha küçük bir değere sahiptir, ama indirgemesi daha uzundur.
:::

::: solution exr:stlc-lean-numerals
Aşağıdaki dosya Lean 4 ile kontrol edildi.

```lean
def Num (α : Type) := (α → α) → α → α

def num {α : Type} : Nat → Num α
  | 0 => fun _ x => x
  | n + 1 => fun f x => f (num n f x)

def two {α : Type} : Num α := fun f x => f (f x)
def four {α : Type} : Num α := fun f x => f (f (f (f x)))

example : two (α := Nat → Nat) two = (four : Num Nat) := rfl
example : (two : Num Nat) = num 2 := rfl

def pow {α : Type} (m : Num (α → α)) (n : Num α) : Num α := m n

example : pow (num 3) (num 2) = (num 8 : Num Nat) := rfl
example : pow (num 2) (num 3) = (num 9 : Num Nat) := rfl

def toNat (n : Num Nat) : Nat := n Nat.succ 0

example : toNat (pow (num 3) (num 3)) = 27 := rfl

#reduce two (α := Nat → Nat) two
```

Son satır, $4$ sayısını, yani `fun x x_1 => x (x (x (x x_1)))` ifadesini yazdırır. `pow` fonksiyonu, @sec:stlc-weak kısmında $2_{o \to o}\,2_o$'nun yaptığı gibi, iki tipteki sayılardan $n^m$'yi hesaplar. @sec:stlc-expressive kısmı, bunu tek tipte yapan bir terim olmadığını gösterir. `two (α := Nat) two` terimi hata verir: `two` argümanı `Num ?m.1` tipindedir, ama birinci `two` `Nat → Nat` tipinde bir argüman bekler. Bu, $2_o\,2_o$'nun tipinin olmaması gerçeğidir: tek tipte bir sayı, bir sayıya uygulanamaz.
:::

::: solution exr:stlc-strengthening
$\Gamma \vdash M : A$ türetimi üzerinde tümevarımla, bütün $\Gamma$ ve $A$ için aynı anda. Var için $\Gamma'$, $x : A$'dır. $M = P Q$ olan ${\to}\mathrm{E}$ için, tümevarım hipotezi $P$ ve $Q$'yu, $\Gamma$'nın bu terimlerin serbest değişkenlerini taşıyan parçalarında tipler. $\operatorname{FV}(P Q) = \operatorname{FV}(P) \cup \operatorname{FV}(Q)$ olduğundan iki parça da $\Gamma'$ içinde bulunur. Bu yüzden @prop:stlc-weakening önermesinin 2. maddesi ve ${\to}\mathrm{E}$, $\Gamma' \vdash P Q : A$ verir. $M = \lambda x.P$, $A = B \to C$ ve $x \notin \operatorname{dom}(\Gamma)$ olan ${\to}\mathrm{I}$ için, tümevarım hipotezi $P$'yi $\Gamma, x : B$'nin bir parçasında tipler. Bu parça, $\operatorname{FV}(P) \subseteq \operatorname{FV}(\lambda x.P) \cup \{ x \}$ olduğundan $\Gamma', x : B$ içinde bulunur. 2. madde ve ${\to}\mathrm{I}$, $\Gamma' \vdash \lambda x.P : B \to C$ verir.
:::

::: solution exr:stlc-unify-size
1. $y, f$ yerine $t_1, t_2$ ve $f y$ ile $f y y$ yerine $t_3, t_4$ alınırsa denklemler $t_2 = t_1 \to t_3$ ve $t_3 = t_1 \to t_4$ olur. Tip $t_1 \to (t_1 \to t_1 \to t_4) \to t_4$'tür, yani $\alpha \to (\alpha \to \alpha \to \beta) \to \beta$. $D$ teriminde $2$ soyutlama, $2$ uygulama ve $3$ değişken vardır, boyutu $7$'dir. $M_k$ teriminde $\lambda x$, $D$'nin $k$ kopyası, $k$ uygulama ve $x$ değişkeni vardır. Boyutu $1 + 7k + k + 1 = 8k + 2$'dir.
2. $A_0 = \alpha$ ve $A_{j + 1} = (A_j \to A_j \to \gamma_{j + 1}) \to \gamma_{j + 1}$ olsun, $\gamma_j$ yeni değişkenlerdir. $D$'nin bir kopyası, kendi $t$ ve $t'$ değişkenleriyle $t \to (t \to t \to t') \to t'$ tipindedir. $A_j$ tipindeki bir terime uygulanınca $A_{j + 1}$ tipini alır. Bu yüzden $M_k$'nin esas tipi $\alpha \to A_k$'dır. $A_j$'deki atom sayısı $a_j$, $a_0 = 1$ ve $a_{j + 1} = 2 a_j + 2$ denklemlerini sağlar. Böylece $a_k = 3 \cdot 2^k - 2$ olur ve $M_k$'nin tipinde $3 \cdot 2^k - 1$ atom vardır. Terimin boyutu ise $8k + 2$'dir. Eşit parçaları paylaşan bir çizge olarak tipin boyutu $k$ ile doğrusaldır.
3. `stlc -infer` komutu, $M_1$ için $\alpha \to (\alpha \to \alpha \to \beta) \to \beta$, $M_2$ için $\alpha \to (((\alpha \to \alpha \to \beta) \to \beta) \to ((\alpha \to \alpha \to \beta) \to \beta) \to \gamma) \to \gamma$ verir. $M_3$ için $23$ atomlu bir tip verir. Formül de $k = 1, 2, 3$ için $5$, $11$ ve $23$ der.
:::

::: solution exr:stlc-creation
1. $M$'nin iki redeksi vardır ve ikisinin de fonksiyonu $N$ tipindedir, bu yüzden ikisi de $3$ derecelidir: `b` yolundaki $3_o(2_o\,x)$ ve `ba` yolundaki $2_o\,x$. Çift $(3, 2)$'dir.
2. En soldaki `b` yolundadır. Onu indirgemek $\lambda x{:}o \to o.\lambda y{:}o.(2_o\,x)((2_o\,x)((2_o\,x)\,y))$ verir. Bunda $3$ dereceli $2_o\,x$ redeksinin üç kopyası vardır. Çift $(3, 3)$ olur.
3. $R$, $d$ dereceli bir redeks olsun, $d$ en büyük derece olsun ve $R$'nin içinde $d$ dereceli redeks bulunmasın. $d$ dereceli öteki redeksler ya $R$'nin dışındadır ya da $R$'yi içerir. Her birinin $d$ dereceli bir artığı vardır. $R$'nin içindeki redekslerin artıklarının dereceleri $d$'nin altındadır. @lem:stlc-created lemması gereğince oluşturulan redekslerin dereceleri de öyledir. Böylece $n$ bir azalır ve @thm:stlc-weak-normalization ispatının geri kalanı değişmez. $R = (\lambda x.P) Q$'nun içindeki bir redeks, $R$'nin ilk sembolünün sağında başlar. Bu yüzden $R$, $d$ dereceli redekslerin en sağda başlayanıysa, içinde $d$ dereceli redeks bulunmaz.
:::

::: solution exr:stlc-products
1. Her yeni biçim bir kuralın sonucudur, bu yüzden üretim genişler: $\Gamma \vdash \operatorname{fst} \langle M, N \rangle : A$'dan $\Gamma \vdash \langle M, N \rangle : A \times B$ ve sonra $\Gamma \vdash M : A$ çıkar. Bu, özne indirgemesinin yeni durumudur. $\operatorname{snd}$ durumu aynıdır ve bir ikilinin ya da izdüşümün içindeki adım tümevarım hipotezini kullanır.
2. CR1: $M$'nin sonsuz bir indirgemesi, $\operatorname{fst} M$'nin de sonsuz bir indirgemesini verirdi, oysa $\operatorname{fst} M \in \mathrm{Red}_A \subseteq \mathrm{SN}$. CR2: $M \to M'$ ise $\operatorname{fst} M \to \operatorname{fst} M'$ olur ve $A$ için CR2 uygulanır. CR3: $M$ nötrse bir ikili değildir, bu yüzden $\operatorname{fst} M$'nin tek adımlık indirgenmiş terimleri $M \to M'$ olan $\operatorname{fst} M'$ terimleridir. Bunlar $\mathrm{Red}_A$ içindedir ve $A$ için CR3, $\operatorname{fst} M \in \mathrm{Red}_A$ verir. $\operatorname{snd}$ için de aynıdır. Eski ispatlar geçerli kalır, çünkü ne soyutlama ne de ikili olan bir terimin uygulaması kökte redeks değildir.
3. $\operatorname{fst} \langle M, N \rangle \in \mathrm{Red}_A$ olduğunu, CR3 ve $\nu(M) + \nu(N)$ üzerinde tümevarımla gösterin: tek adımlık indirgenmiş terimleri $M$ ile $\operatorname{fst} \langle M', N \rangle$ ve $\operatorname{fst} \langle M, N' \rangle$ terimleridir. Aynısı $\operatorname{snd}$ için de işler. Bu, @thm:stlc-tait teoreminin ${\times}\mathrm{I}$ durumunu verir. $\mathrm{Red}_{A \times B}$ tanımı ${\times}\mathrm{E}_1$ ve ${\times}\mathrm{E}_2$ durumlarını verir. @thm:stlc-strong-normalization teoremi daha önceki gibi çıkar.
:::

::: solution exr:stlc-extended
Tipler çıkarılırsa $\mathit{add}\,\overline{m}\,\overline{n} \twoheadrightarrow_\beta \lambda f.\lambda x.f^m(f^n x) = \overline{m + n}$ ve $\mathit{mul}\,\overline{m}\,\overline{n} \twoheadrightarrow_\beta \lambda f.\lambda x.(\lambda x.f^n x)^m x \twoheadrightarrow_\beta \overline{m n}$ olur. $\mathit{zero}\,\overline{n}$ terimi $n = 0$ için $\overline{1}$, başka durumda $\overline{0}$'dır. $\mathit{nz}\,\overline{n}$ ise tersidir (@chk:stlc-expressive).

$\lambda n_1{:}N \cdots \lambda n_k{:}N$ yerine $\lambda \vec{n}$ yazın. Kurallar üzerinde tümevarımla, her genişletilmiş $f$ polinomunu tanımlayan bir $F$ terimi vardır. Sabitler $\lambda \vec{n}.\overline{0}$ ve $\lambda \vec{n}.\overline{1}$, izdüşümler $\lambda \vec{n}.n_i$'dir. $F$ ve $G$, $f$ ve $g$'yi tanımlıyorsa, $=_\beta$ bir kongrüans bağıntısı olduğundan $\lambda \vec{n}.\mathit{add}\,(F \vec{n})\,(G \vec{n})$ terimi $f + g$'yi tanımlar. $\mathit{mul}$ da $f \cdot g$'yi aynı biçimde verir. 3. kural için $\operatorname{ifzero}(f, g, h) = \mathit{zero}(f) \cdot g + \mathit{nz}(f) \cdot h$'dır ve $\lambda \vec{n}.\mathit{add}\,(\mathit{mul}\,(\mathit{zero}\,(F \vec{n}))\,(G \vec{n}))\,(\mathit{mul}\,(\mathit{nz}\,(F \vec{n}))\,(H \vec{n}))$ terimi onu tanımlar. Bu terimlerin her biri $N \to \cdots \to N \to N$ tipindedir.
:::

::: solution exr:stlc-tait1967
CR1'den CR3'e kadar olan özellikler $\mathbb{N}$ için bir atom gibi, oklar için de daha önceki gibi geçerlidir. Çünkü yeni nötr terimler soyutlama değildir: nötr bir $M$'nin $N$'ye uygulaması kökte redeks yapmaz. $0$ ve $n \in \mathrm{SN}$ için $S\,n$ terimleri $\mathrm{SN} = \mathrm{Red}_{\mathbb{N}}$ içindedir.

$n \in \mathrm{SN}$ olan bir terimin sonlu sayıda indirgenmiş terimi vardır. Çünkü her terimin sonlu sayıda tek adımlık indirgenmiş terimi vardır ve $n$'den başlayan indirgeme ağacında sonsuz yol yoktur, bu yüzden König lemması gereğince ağaç sonludur. $\mathbb{N}$ tipinde böyle bir $n$ için $\ell(n)$, $n$'nin bir indirgenmiş teriminin başındaki $S$ sayısının en büyük değeri olsun. $n \to n'$ ise $\ell(n') \le \ell(n)$ olur, çünkü $n'$ teriminin indirgenmiş terimleri $n$'nin de indirgenmiş terimleridir. $n = S\,m$ ise $\ell(m) < \ell(n)$ olur, çünkü $m \to^* m'$ iken $S\,m \to^* S\,m'$ olur. Bunun için konfluentlik gerekmez. $R_A\,a\,g\,n \in \mathrm{Red}_A$ olduğunu, $(\ell(n), \nu(a) + \nu(g) + \nu(n))$ çifti üzerinde sözlük sırasıyla tümevarımla gösterin. Terim nötrdür, bu yüzden CR3 gereğince tek adımlık indirgenmiş terimlerinin $\mathrm{Red}_A$ içinde olduğunu göstermek yeter. $a$, $g$ ya da $n$ içindeki bir adım, CR2 gereğince üç terimi indirgenebilir tutar, $\ell(n)$'yi artırmaz ve toplamı azaltır, bu yüzden tümevarım hipotezi uygulanır. $n = 0$ ise kökteki adım $a \in \mathrm{Red}_A$ verir. $n = S\,m$ ise kökteki adım $g\,m\,(R_A\,a\,g\,m)$ verir. Burada $m \in \mathrm{SN}$ ve $\ell(m) < \ell(n)$ olduğundan tümevarım hipotezi $R_A\,a\,g\,m \in \mathrm{Red}_A$ verir. Sonra $g\,m \in \mathrm{Red}_{A \to A}$ ve $g\,m\,(R_A\,a\,g\,m) \in \mathrm{Red}_A$ olur. Birinci bileşen burada gereklidir: $\nu(m) = \nu(S\,m)$ olduğundan toplam, $R_A\,a\,g\,(S\,m)$'den $R_A\,a\,g\,m$'ye geçerken azalmaz.

@thm:stlc-tait ispatına üç durum daha eklenir: $0$, $S\,n$ ve $R_A\,a\,g\,n$. Her biri tümevarım hipotezinden ve yukarıdaki gerçeklerden çıkar. @thm:stlc-strong-normalization teoremi daha önceki gibi çıkar. Girard'ın anlatımı T sisteminin güçlü normalleşmesini bu biçimde ispatlar [@girard1989, Bölüm 7].
:::

::: solution exr:stlc-milner
1. $\Gamma = i : \forall \alpha.\alpha \to \alpha$ için var, $i$'ye $(\alpha \to \alpha) \to \alpha \to \alpha$ ve $\alpha \to \alpha$ örneklerini verir ve ${\to}\mathrm{E}$, $\Gamma \vdash i\,i : \alpha \to \alpha$ verir. $\vdash \lambda x.x : \alpha \to \alpha$ olduğundan ve $\alpha$ boş bağlamda serbest olmadığından let kuralı $\vdash \operatorname{let} i = \lambda x.x \operatorname{in} i\,i : \alpha \to \alpha$ verir.
2. $A$, $N$'nin esas tipi ve $\sigma = \forall \vec{\alpha}.A$ olsun. let terimi $B$ tipindeyse, $x$ için var'ın her kullanımı $N$'nin bir tipinin örneğini, yani $N$'nin bir tipini verir. Her yere $N$'nin bir türetimi konulursa $\vdash M[x := N] : B$ elde edilir. Tersine, $\vdash N : A'$ ve $\vdash M[x := N] : B$ ise $N$'nin her kopyasının tipi $A$'nın bir örneğidir. Kopyaları $x$ ile değiştirmek, @exr:stlc-expansion alıştırmasının 3. maddesindeki gibi, $x : \sigma \vdash M : B$ verir. Sonra let kuralı yargıyı verir. $x$, $M$'de bulunmadığında $\vdash N : A'$ varsayımı gereklidir.
3. Bir değişken için W, şemasının yeni bir örneğini alır. $\lambda x$ ve uygulama için @alg:stlc-infer gibi çalışır, ama hemen birleştirir. $\operatorname{let} x = N \operatorname{in} M$ için bir $s_1$ yerine koyması ve $N$ için bir $A$ tipi bulur. $A$'nın $s_1(\Gamma)$'da serbest olmayan değişkenlerini genelleştirir ve $M$ ile $s_1(\Gamma), x : \forall \vec{\alpha}.A$ bağlamında devam eder.
:::
