---
title: "Değişmez çift doğrusal formlar"
source: content/A8-representations-of-finite-groups/10-frobenius-schur/02-fsi-forms.md
source_hash: "430c716a"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Grubun koruduğu formlar

Bir $V$ temsili üzerindeki bir $B$ çift doğrusal formu (A2, @def:form-bilinear), her $g \in G$ ve $u, v \in V$ için $B(gu, gv) = B(u, v)$ ise *değişmezdir*. Bir tabanda $B(u, v) = u^{\mathsf T} M v$ ise bu, her $g$ için $\rho(g)^{\mathsf T} M \rho(g) = M$ demektir.

İşte iki örnek; @fig:fsi-forms bunları çizer. $D_3$, $\mathbb{C}^2$ üzerinde şu tam sayı matrisleriyle etki etsin:
$$ \rho(r) = \begin{pmatrix} 0 & -1 \\ 1 & -1 \end{pmatrix}, \qquad \rho(s) = \begin{pmatrix} 0 & 1 \\ 1 & 0 \end{pmatrix}. $$
O zaman $q(x, y) = x^2 - xy + y^2$, $q(-y, x - y) = q(x, y) = q(y, x)$ eşitliklerini sağlar. Demek ki $B(u, u) = q(u)$ olan simetrik $B$ formu değişmezdir ve grup $q = 1$ elipsini korur. Matrisleri @sec:fsi-opening kısmındaki $\sigma$ matrisleri olan $Q_8$ için $\delta(u, v) = u_1 v_2 - u_2 v_1$ determinant formunu alın. $\delta(Au, Av) = \det(A)\,\delta(u, v)$ olduğundan ve her $\sigma(g)$'nin determinantı $1$ olduğundan $\delta$ değişmezdir; ayrıca alternedir.

::: figure fig:fsi-forms {fig=a8-fsi-forms width=0.95}
Sol: $D_3$'ün matrisleri $x^2 - xy + y^2 = 1$ elipsini korur ve $\pm(1, 0)$, $\pm(0, 1)$, $\pm(1, 1)$ altı noktasını permüte eder. Sağ: $\sigma(j)$, $u$ ve $v$'nin paralelkenarının $u_1 v_2 - u_2 v_1$ işaretli alanını korur.
:::

## Kendi dualine denk temsiller

Sıfırdan farklı bir değişmez form, $V$'yi $V^*$ dualine bağlar (@def:rgal-dual).

::: proposition prop:fsi-self-dual (Gerçek karakterler ve kendi dualine denklik) {lean="none: the proof needs the decomposition of a representation into irreducible ones and the fact that the character determines the representation, which is left to a later pass"}
$V$, $G$'nin $\mathbb{C}$ üzerinde, karakteri $\chi$ olan bir indirgenemez temsili olsun. Şunlar denktir:

1. $\chi$ gerçek değerlidir;
2. $V \cong V^*$'dır;
3. $V$'nin sıfırdan farklı bir değişmez çift doğrusal formu vardır.
:::

::: proof
@prop:chor-constructions gereğince $V^*$'ın karakteri $\overline{\chi}$'dir. $\chi$ gerçekse $V$ ile $V^*$'ın karakterleri aynıdır, dolayısıyla @cor:chor-determines gereğince $V \cong V^*$ olur. $V \cong V^*$ ise $\chi = \overline{\chi}$ olur. Demek ki 1 ve 2 denktir.

Bir $B$ formu, $\beta(v)(w) = B(v, w)$ olan bir $\beta : V \to V^*$ doğrusal dönüşümüyle aynı şeydir. @def:rgal-dual gereğince $(g\beta(v))(w) = B(v, g^{-1}w)$ olur. Demek ki her $g$ için $\beta(gv) = g\beta(v)$ olması ancak ve ancak $B(gv, w) = B(v, g^{-1}w)$ ise geçerlidir; bu da $w = gw'$ ile $B$'nin değişmezliğidir. O hâlde değişmez formlar, $V \to V^*$ örgüleyen dönüşümlerine karşılık gelir. $V^*$'ın $\overline{\chi}$ karakterinin normu $1$'dir, dolayısıyla $V^*$ indirgenemezdir (@thm:chor-irreducibility). Schur lemması (A6, @thm:ssm-schur) gereğince sıfırdan farklı bir $V \to V^*$ örgüleyen dönüşümü bir denkliktir. Demek ki 2 ve 3 denktir.
:::

İspat daha fazlasını verir. $V$ üzerindeki değişmez formlar, $\operatorname{Hom}_G(V, V^*)$'a izomorf bir uzay oluşturur.

::: proposition prop:fsi-form-type (Değişmez form simetrik ya da alternedir) {lean="none: the proof needs the invariant bilinear forms on an irreducible representation and Schur's lemma for them, which is long and left to a later pass"}
$V$, $G$'nin $\mathbb{C}$ üzerinde bir indirgenemez temsili olsun. $V$ üzerindeki değişmez çift doğrusal formlar, boyutu $0$ ya da $1$ olan bir uzay oluşturur. Sıfırdan farklı bir değişmez form dejenere değildir ve ya simetriktir ya da alternedir.
:::

::: proof
Bu uzay $\operatorname{Hom}_G(V, V^*)$'a izomorftur. @prop:chor-hom-dim gereğince boyutu $\langle \chi, \overline{\chi} \rangle$'dir. $\overline{\chi}$ karakterinin normu $1$'dir, dolayısıyla indirgenemezdir (@thm:chor-irreducibility) ve @thm:chor-orthogonality gereğince boyut, $\overline{\chi} = \chi$ ise $1$, değilse $0$'dır. Değişmez bir $B \ne 0$ için $B(v, \cdot) = 0$ olan $v$'ler, $V$'den farklı bir alt temsil oluşturur, dolayısıyla $B$ dejenere değildir.

$B^{\mathsf t}(u, v) = B(v, u)$ alın. O zaman $B^{\mathsf t}$ de değişmezdir, dolayısıyla bir $c$ skaleri için $B^{\mathsf t} = cB$ olur. Bunu iki kez uygulamak $B = c^2 B$ verir, dolayısıyla $c = \pm 1$'dir. $c = 1$ ise $B$ simetriktir. $c = -1$ ise $B(v, v) = -B(v, v)$, dolayısıyla $B(v, v) = 0$ olur ve $B$ alternedir (A2, @def:form-alternating).
:::

Sıradaki teorem, tipi formun işaretinin belirlediğini gösterir.

## Simetrik formlar gerçek matrisler verir

@thm:msk-invariant-inner-product gereğince $V$'nin, ikinci değişkene göre doğrusal, değişmez bir $\langle \cdot , \cdot \rangle$ Hermitsel iç çarpımı vardır. $J(u + v) = Ju + Jv$ ve $J(cv) = \overline{c}\,Jv$ olan bir $J : V \to V$ dönüşümüne *eşlenik doğrusal* denir.

::: theorem thm:fsi-real-realizable (Gerçek formlar ve kuaterniyonik yapılar) {lean="none: the proof needs the invariant bilinear forms on an irreducible representation and Schur's lemma for them, which is long and left to a later pass"}
$V$, $G$'nin $\mathbb{C}$ üzerinde, karakteri gerçek değerli olan bir indirgenemez temsili ve $B$, $V$ üzerinde sıfırdan farklı bir değişmez çift doğrusal form olsun.

1. $V$ ancak ve ancak $B$ simetrikse gerçek tiplidir.
2. $B$ alterne ise, bütün $\rho(g)$'lerle değişmeli olan ve $J^2 = -1$ eşitliğini sağlayan eşlenik doğrusal bir $J : V \to V$ dönüşümü vardır. $i$, $j$ ve $k$'nin etkileri sırasıyla $i$, $J$ ve $iJ$ olmak üzere $V$, $\mathbb{H}$ üzerinde bir sol modüldür ve her $\rho(g)$ $\mathbb{H}$-doğrusaldır.
:::

::: proof
$v \in V$ için $w \mapsto B(v, w)$ dönüşümü doğrusaldır. Demek ki öyle tek bir $Jv$ vektörü vardır ki her $w$ için $\langle Jv, w \rangle = B(v, w)$ olur. İç çarpım birinci değişkene göre eşlenik doğrusal olduğundan $J$ eşlenik doğrusaldır. İki form da değişmez olduğundan
$$ \langle J(gv), w \rangle = B(v, g^{-1}w) = \langle Jv, g^{-1}w \rangle = \langle gJv, w \rangle , $$
yani $J$, $G$ ile değişmelidir. $B$ dejenere olmadığından $J$ birebirdir. $J^2$ dönüşümü doğrusaldır ve $G$ ile değişmelidir, dolayısıyla A6, @prop:ssm-schur-closed gereğince $J^2 = \lambda$ bir skalerdir.

$B$ simetrik olsun. O zaman $\langle Jv, Jv \rangle = B(v, Jv) = B(Jv, v) = \langle J^2 v, v \rangle = \overline{\lambda}\langle v, v \rangle$, dolayısıyla $\lambda > 0$ olur. $B$'nin yerine $\lambda^{-1/2}B$ koymak $J^2 = 1$ verir. $W = \{v : Jv = v\}$ gerçek alt uzayı $G$ tarafından korunur. Her $v$, $u = \frac{1}{2}(v + Jv)$ ve $u' = \frac{1}{2i}(v - Jv)$ olmak üzere $u + iu'$'dür ve ikisi de $W$'dedir. $v \in W \cap iW$ ise $Jv = v$ ve $Jv = -v$, dolayısıyla $v = 0$ olur. Demek ki $W$'nin gerçek bir tabanı $V$'nin karmaşık bir tabanıdır ve bu tabanda her $\rho(g)$ gerçek bir matristir. O hâlde $V$ gerçek tiplidir.

Tersine, $V$ gerçek tipli, $\rho(g)$ matrisleri de gerçek olsun. O zaman $M = \frac{1}{|G|}\sum_g \rho(g)^{\mathsf T}\rho(g)$ gerçek, simetrik ve pozitif tanımlıdır; $u^{\mathsf T} M v$ de sıfırdan farklı bir değişmez simetrik formdur. @prop:fsi-form-type gereğince bu, $B$'nin bir katıdır, dolayısıyla $B$ simetriktir. Bu, 1. maddeyi ispatlar.

$B$ alterne olsun. Bu kez $\langle Jv, Jv \rangle = B(v, Jv) = -B(Jv, v) = -\overline{\lambda}\langle v, v \rangle$, dolayısıyla $\lambda < 0$ olur. Bir ölçek değişikliğinden sonra $J^2 = -1$ olur. Eşlenik doğrusallık $Ji = -iJ$ verir, dolayısıyla $(iJ)^2 = i(Ji)J = -i^2 J^2 = -1$'dir. Bunlar, $\mathbb{H}$'nin $i^2 = j^2 = k^2 = ijk = -1$ bağıntılarıdır. Her $\rho(g)$ hem $i$ hem $J$ ile değişmelidir, dolayısıyla $\mathbb{H}$-doğrusaldır.
:::

Demek ki $Q_8$'in kuaterniyonik tipli $\psi$'sinin alterne bir değişmez formu vardır. Bu, yukarıdaki $\delta$ formudur. $\sigma$ matrisleri için $J(z_1, z_2) = (-\overline{z_2}, \overline{z_1})$ dönüşümü $J^2 = -1$ eşitliğini sağlar ve $\sigma(i)$, $\sigma(j)$ ve $\sigma(k)$ ile değişmelidir.

::: check chk:fsi-forms
1. Birim matrisin, $D_4$'ün @sec:fsi-opening kısmındaki $\rho$ temsili için bir değişmez formun matrisi olduğunu gösterin.
2. Derecesi $1$ ve karakteri gerçek olan bir temsilin $B(u, v) = uv$ değişmez formunun olduğunu gösterin.
3. Karmaşık tipli bir indirgenemez temsilin neden sıfırdan farklı bir değişmez çift doğrusal formu yoktur?
:::
