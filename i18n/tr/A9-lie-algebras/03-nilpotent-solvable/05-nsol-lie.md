---
title: "Lie teoremi"
source: content/A9-lie-algebras/03-nilpotent-solvable/05-nsol-lie.md
source_hash: "aee1a823"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Her $x \in \mathfrak{b}_n$ için $x e_1 = x_{11} e_1$'dir, dolayısıyla $e_1$ bir ortak özvektördür. Lie teoremi, $\mathbb{C}$ üzerinde, matrislerden oluşan her çözülebilir Lie cebirinin bir ortak özvektörü olduğunu söyler. Bir $L \subseteq \mathfrak{gl}(V)$ Lie cebirinin ortak özvektörü, her $x \in L$ için $xv \in kv$ olan bir $v \ne 0$ vektörüdür. O zaman bir $\lambda \colon L \to k$ fonksiyonu için $xv = \lambda(x) v$ olur ve $(sx + ty)v = (s\lambda(x) + t\lambda(y))v$ olduğundan $\lambda$ doğrusaldır.

İspatın ana adımı sıradaki lemmadır ve karakteristiğin $0$ olması, lemmanın ispatının son satırında işe karışır.

::: lemma lem:nsol-invariance (Değişmezlik lemması) {lean="none: Mathlib uses the invariance lemma only inside its proof of Lie's theorem, in a private form"}
$k$ karakteristiği $0$ olan bir cisim olsun; $L$, $\mathfrak{gl}(V)$'nin bir alt cebiri; $I$, $L$'nin bir ideali; $\lambda \colon I \to k$ da doğrusal olsun. O zaman

$$
W = \{w \in V : aw = \lambda(a) w \text{ şu elemanların her biri için: } a \in I\}
$$

uzayı her $x \in L$ altında değişmezdir.
:::

::: proof
$x \in L$ ve $w \in W$ olsun ve $a \in I$ olsun. $[a, x] \in I$ olduğundan

$$
a(xw) = x(aw) + [a, x]w = \lambda(a)\, xw + \lambda([a, x])\, w.
$$

Demek ki bütün $a \in I$ için $\lambda([a, x]) = 0$ olur olmaz $xw \in W$ olur. $W = 0$ ise ispatlanacak bir şey yoktur; bu yüzden $W$'de bir $w \ne 0$ vektörünü sabit tutun. $U_j$, $w, xw, \dots, x^{j-1}w$'nin gerdiği uzay olsun, $U_0 = 0$ olsun. $m$, $x^j w \in U_j$ olan en küçük $j$ olsun. O zaman $U = U_m$'nin tabanı $w, xw, \dots, x^{m-1}w$'dir ve $xU \subseteq U$ olur.

Her $a \in I$ ve $1 \le j \le m$ için şunu gösterelim:

$$
a x^{j-1} w \in \lambda(a) x^{j-1} w + U_{j-1}.
$$

$j = 1$ için bu, $aw = \lambda(a) w$ der. $j$ için ve bütün $a \in I$ için geçerli olsun. O zaman $a x^j w = x(a x^{j-1}w) + [a, x] x^{j-1} w$ olur. Birinci terim $x(\lambda(a) x^{j-1}w + U_{j-1}) \subseteq \lambda(a) x^j w + U_j$ içindedir. İkinci terim, $I$'nın $[a, x]$ elemanı için iddia gereğince, $U_j$'nin içindedir. Bu, iddiayı $j + 1$ için ispatlar.

Demek ki her $a \in I$, $U$'yu $U$'nun içine götürür ve $w, \dots, x^{m-1}w$ tabanındaki matrisi, köşegeninin her elemanı $\lambda(a)$ olan bir üst üçgen matristir. Demek ki $\operatorname{tr}(a|_U) = m\lambda(a)$ olur. Şimdi bunu $[a, x] \in I$'ya uygulayın. $a$ da $x$ de $U$'yu $U$'nun içine götürür, dolayısıyla $[a, x]|_U = a|_U x|_U - x|_U a|_U$'nun izi $0$'dır. Demek ki $m\lambda([a, x]) = 0$ olur. $k$'nin karakteristiği $0$ ve $m \ge 1$ olduğundan $k$'de $m \ne 0$ ve $\lambda([a, x]) = 0$ olur.
:::

Teorem, özdeğerlerin var olmasını gerektirir, bu yüzden $\mathbb{C}$ üzerinde çalışırız. Sıradaki sonuç **Lie teoremi**dir (Lie's theorem).

::: theorem thm:nsol-lie (Lie teoremi)
$V \ne 0$, $\mathbb{C}$ üzerinde sonlu boyutlu bir vektör uzayı, $L$ de $\mathfrak{gl}(V)$'nin çözülebilir bir alt cebiri olsun. O zaman $L$'nin bir ortak özvektörü vardır: $V$'de öyle bir $v \ne 0$ ve öyle bir $\lambda \colon L \to \mathbb{C}$ doğrusal dönüşümü vardır ki her $x \in L$ için $xv = \lambda(x) v$ olur.
:::

::: proof
$\dim L$ üzerinden tümevarım yaparız. $L = 0$ ise her $v \ne 0$, $\lambda = 0$ ile işe yarar. $\dim L \ge 1$ olsun ve teorem daha küçük boyutlar için geçerli olsun. $L$ çözülebilir olduğundan $[L, L] \ne L$'dir; yoksa her $i$ için $L^{(i)} = L \ne 0$ olurdu. $L$'de, koboyutu $1$ olan ve $[L, L]$'yi içeren bir $K$ alt uzayı seçin. O zaman $K$ bir idealdir, çünkü $[L, K] \subseteq [L, L] \subseteq K$'dir. @prop:nsol-solvable-closed gereğince çözülebilirdir. Tümevarımla $K$'nin, $a \in K$ için $aw = \lambda(a) w$ olan bir $w$ ortak özvektörü vardır. @lem:nsol-invariance gereğince, her $a \in K$'nin üzerinde $\lambda(a)$ olarak etki ettiği vektörlerin $W$ uzayı $L$ altında değişmezdir ve $w \in W$'dir. $K$'nin dışında bir $z \in L$ seçin; böylece $L = K + \mathbb{C}z$ olur. $W \ne 0$ ve $\mathbb{C}$ cebirsel kapalı olduğundan $z|_W$'nin bir $v \in W$ özvektörü vardır ve $zv = cv$'dir. O zaman $a \in K$ ve $s \in \mathbb{C}$ için $(a + sz)v = (\lambda(a) + sc)v$ olur.
:::

::: lean thm:nsol-lie
:::

İspat, $\mathbb{C}$ hakkında iki olgu kullandı: lemmada karakteristiğinin $0$ olmasını ve $z$'nin özvektörü için cebirsel kapalı olmasını. Demek ki ispat, karakteristiği $0$ olan her cebirsel kapalı cisim üzerinde işler. @fig:nsol-lie-eigenvector içindeki resim son adımı gösterir.

::: figure fig:nsol-lie-eigenvector {fig=a9-nsol-lie-eigenvector width=0.85}
@thm:nsol-lie teoreminin ispatının son adımı. $V$'nin içinde, $K$ idealindeki her $a$'nın üzerinde $\lambda(a)$ sayısı olarak etki ettiği $W$ uzayı. Değişmezlik lemması, $z$'nin $W$'yi kendi içine götürdüğünü söyler. O zaman $z$'nin $W$ içindeki bir $v$ özvektörü, $L = K + \mathbb{C}z$'nin bir ortak özvektörüdür.
:::

::: example ex:nsol-lie-r2 (İspatın $[x, y] = y$ olan cebir üzerinde çalıştırılması)
$L$'nin tabanı $x, y$ olsun, $[x, y] = y$ olsun ve $L$, kendi üzerinde $\operatorname{ad}$ ile etki etsin. $x, y$ tabanında

$$
\operatorname{ad} x = \begin{pmatrix} 0 & 0 \\ 0 & 1 \end{pmatrix}, \qquad \operatorname{ad} y = \begin{pmatrix} 0 & 0 \\ -1 & 0 \end{pmatrix}.
$$

Burada $[L, L] = \mathbb{C} y$'nin koboyutu $1$'dir, dolayısıyla $K = \mathbb{C} y$'dir. $K$'nin $w = y$ ortak özvektörü için $\lambda(y) = 0$'dır. $W$ uzayı $\operatorname{ad} y$'nin çekirdeği, yani $\mathbb{C} y$ doğrusudur. Lemmanın söylediği gibi $\operatorname{ad} x$ altında değişmezdir, çünkü $[x, y] = y$'dir. Demek ki $z = x$'in $W$'de, özdeğeri $1$ olan $v = y$ özvektörü vardır. Ortak özvektör $y$'dir ve $\lambda(x) = 1$, $\lambda(y) = 0$'dır.
:::

Özdeğerler rasyonel olduğunda ispat bir algoritmadır.

::: algorithm alg:nsol-common-eigenvector (Lie'nin ispatının adımlarıyla bir ortak özvektör)
Girdi: çözülebilir bir $L \subseteq \mathfrak{gl}_n(\mathbb{Q})$ Lie cebirinin bir tabanı ve $\mathbb{Q}^n$'nin, $L$'nin kendi içine götürdüğü bir $W$ alt uzayının bir tabanı; başlangıçta $W = \mathbb{Q}^n$'dir. Çıktı: $L$'nin $W$'deki bir ortak özvektörü ya da $[L, L] = L$ olduğunu veya bir özdeğerin rasyonel olmadığını söyleyen bir bildirim.

1. $L = 0$ ise $W$'nin birinci taban vektörünü döndürün.
2. $[L, L]$'nin bir tabanını hesaplayın. Tabanın $\dim L$ elemanı varsa $L$'nin çözülebilir olmadığını bildirin.
3. Onu $L$'nin bir tabanına genişletin. $K$, sonuncu $z$ dışındaki bütün taban vektörlerinin gerdiği uzay olsun; $K$, $[L, L]$'yi içerir.
4. Algoritmayı $K$ ve $W$ üzerinde çağırın ve $a \in K$ için $aw = \lambda(a)w$ olan $w$'yi alın.
5. $K$'nin tabanındaki $a$'lar ve $W$'deki $w'$ için $aw' = \lambda(a)w'$ doğrusal sistemini çözün. Bu, $W'$ ağırlık uzayının bir tabanını verir. $z$'nin $W'$'yü $W'$'nün içine götürdüğünü kontrol edin.
6. $W'$'de $u \ne 0$ alın. $u, zu, z^2u, \dots$ arasındaki ilk $m(z)u = 0$ bağıntısını bulun. Rasyonel kök testiyle $m$'nin rasyonel bir $c$ kökünü bulun. $q = m/(t - c)$ olmak üzere $q(z)u$'yu döndürün.
:::

Adım 6'da $q(z)u \ne 0$'dır, çünkü $q$'nun derecesi $m$'ninkinden küçüktür, ve $(z - c)q(z)u = m(z)u = 0$'dır. Adım 5'teki kontrol, @lem:nsol-invariance gereğince, $\mathbb{Q}$ üzerinde hiçbir zaman başarısız olmaz.

```go file=examples/A9/series/series.go region=common-eigenvector
if len(l) == 0 {
    return w[0], nil // L = 0
}
d := BracketSpace(l, l)
if len(d) == len(l) {
    return nil, ErrNotSolvable
}
all := Basis(append(append([]Mat{}, d...), l...))
// K is an ideal of codimension 1.
k, z := all[:len(all)-1], all[len(all)-1]
u, err := lieStep(k, w) // a common eigenvector of K
if err != nil {
    return nil, err
}
ws := weightSpace(k, u, w)
for _, x := range ws { // the invariance lemma
    if !inSpan(ws, z.Apply(x)) {
        return nil, ErrNotInvariant
    }
}
return eigenvectorIn(z, ws)
```

::: corollary cor:nsol-triangular (Çözülebilir cebirler üçgendir) {lean="none: the flag form of Lie's theorem; Mathlib gives a common eigenvector, not a full flag"}
$V$'nin $\mathbb{C}$ üzerindeki boyutu $n \ge 1$ olsun.

1. $L \subseteq \mathfrak{gl}(V)$ çözülebilirse, öyle bir $0 = V_0 \subset V_1 \subset \dots \subset V_n = V$ bayrağı vardır ki her $x \in L$ ve her $i$ için $x V_i \subseteq V_i$ olur. Bayrağa uyarlanmış bir tabanda $L$'nin her elemanı üst üçgendir.
2. $L$, $\mathbb{C}$ üzerinde $n$ boyutlu çözülebilir bir Lie cebiri ise $\dim L_i = i$ olan $0 = L_0 \subset L_1 \subset \dots \subset L_n = L$ idealleri vardır.
:::

::: proof
1. $n$ üzerinden tümevarım yaparız. Lie teoremi bir $v_1$ ortak özvektörü verir ve $V_1 = \mathbb{C}v_1$, $L$ altında değişmezdir. $V/V_1$ üzerindeki indüklenmiş dönüşümler, @prop:nsol-solvable-closed gereğince, $\mathfrak{gl}(V/V_1)$'in çözülebilir bir alt cebirini, yani $L$'nin görüntüsünü oluşturur. Tümevarımla bu alt cebirin değişmez bir bayrağı vardır ve $V$'deki ters görüntüler $V$'nin bayrağını verir.
2. $\operatorname{ad} L \subseteq \mathfrak{gl}(L)$ görüntüsü çözülebilirdir. $V = L$ ile 1. madde, her $x \in L$ için $[x, L_i] \subseteq L_i$ olan $L_i$ alt uzaylarından oluşan bir bayrak verir. Bunlar ideallerdir.
:::

Birbiriyle değişmeli iki $S$ ve $T$ operatörü değişmeli, dolayısıyla çözülebilir bir Lie cebiri gerer. Onun için @thm:nsol-lie ve @cor:nsol-triangular, $\mathbb{C}$ üzerinde A2, @prop:inv-common-eigenvector ve @prop:inv-simultaneous-triangular önermelerini verir. Burada lemma, $T$'nin $S$'nin her özuzayını kendi içine götürmesi olgusudur.

::: corollary cor:nsol-derived-nilpotent (Türetilmiş cebir nilpotenttir) {lean="none: needs the flag form of Lie's theorem, which Mathlib does not state"}
$L$, $\mathbb{C}$ üzerinde sonlu boyutlu çözülebilir bir Lie cebiri olsun. O zaman $[L, L]$ nilpotenttir.
:::

::: proof
Çözülebilir $\operatorname{ad} L \subseteq \mathfrak{gl}(L)$ cebirine uygulanan @cor:nsol-triangular sonucunun 1. maddesi gereğince, $L$'nin, her $\operatorname{ad} x$'in üst üçgen olduğu bir tabanı vardır. @sec:nsol-opening kısmındaki gibi, iki üst üçgen matrisin parantezi kesin üst üçgendir ve $\operatorname{ad}[x, y] = [\operatorname{ad} x, \operatorname{ad} y]$'dir. Demek ki her $u \in [L, L]$ için $\operatorname{ad}_L u$ kesin üst üçgendir, dolayısıyla nilpotenttir. O zaman $\operatorname{ad}_L u$'nun $[L, L]$'ye kısıtlaması da nilpotenttir. @thm:nsol-engel gereğince $[L, L]$ nilpotenttir.
:::

Örneğin $[\mathfrak{b}_n, \mathfrak{b}_n] = \mathfrak{n}_n$ nilpotenttir. Karşıtı her cisim üzerinde geçerlidir. $[L, L]$ nilpotent ise @prop:nsol-nilpotent-solvable gereğince çözülebilirdir. Ayrıca $L/[L, L]$ değişmelidir, dolayısıyla @prop:nsol-solvable-closed gereğince $L$ çözülebilirdir.

::: corollary cor:nsol-irreducible-one (Çözülebilir cebirlerin indirgenemez modülleri) {lean="none: needs Lie's theorem over an algebraically closed field in the form of irreducible modules; Mathlib does not state it"}
$L$, $\mathbb{C}$ üzerinde çözülebilir bir Lie cebiri, $V$ de sonlu boyutlu indirgenemez bir $L$-modülü olsun. O zaman $\dim V = 1$'dir.
:::

::: proof
$L$'nin $\mathfrak{gl}(V)$'deki görüntüsü @prop:nsol-solvable-closed gereğince çözülebilirdir. @thm:nsol-lie gereğince bir $v$ ortak özvektörü vardır. $\mathbb{C}v$ doğrusu sıfırdan farklı bir alt modüldür, dolayısıyla $V$'dir.
:::

::: check chk:nsol-lie
1. $\mathbb{C}^2$ üzerinde etki eden $\mathfrak{b}_2$'nin bütün ortak özvektörlerini bulun.
2. @lem:nsol-invariance lemmasının ispatında $[a, x]|_U$'nun izi neden $0$'a eşittir?
3. $L = \mathfrak{gl}_2(\mathbb{C})$ için $[L, L]$ nilpotent midir? @cor:nsol-derived-nilpotent neden uygulanmaz?
:::
