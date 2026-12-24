---
title: Derece
source: content/G9-differential-topology/03-intersection-mod-2/03-mint-degree.md
source_hash: "cf54463d"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$Z$ bir tek noktaysa kesişim sayısı, G4'teki mod 2 derecedir. O zaman sınır teoremi, kompakt manifoldların büzülebilir olmadığını ve bir çarpımın küre olamayacağını gösterir.

## Derece bir özel durumdur

$X$ kompakt ve $N$ bağlantılı olsun, ikisi de sınırsız olsun ve $\dim X = \dim N$ olsun. Sürekli bir $f \colon X \to N$ dönüşümü ve bir $y \in N$ noktası için $\{y\}$ kümesi kapalı bir altmanifolddur ve pürüzsüz bir dönüşüm ona ancak ve ancak $y$ bir regüler değer ise transversaldir.

::: proposition prop:mint-degree (Derece ve kesişim sayısı) {lean="none: Mathlib has no degree of a smooth map"}
Bu varsayımlar altında $I_2(f, \{y\})$ bütün $y \in N$ için aynıdır. $f$ pürüzsüzse bu sayı, @def:pou-mod2-degree ile tanımlanan mod 2 derecedir. Bu yüzden sürekli bir $f$ için de $\deg_2 f = I_2(f, \{y\})$ yazarız. $N$ kompakt değilse $\deg_2 f = 0$ olur.
:::

::: proof
$y, z \in N$ için, $f$'ye homotop ve $\{y, z\}$ kümesine transversal olan pürüzsüz bir $g$ dönüşümü seçin. Her iki nokta da $g$'nin regüler değeridir. @thm:pou-mod2-degree gereğince $\# g^{-1}(y)$ ve $\# g^{-1}(z)$ sayılarının paritesi aynıdır ve bu parite $g$'nin derecesidir. Bu, ilk iddiayı verir. $f$ pürüzsüzse, @cor:trnv-smooth-homotopy gereğince $f$ ile $g$ pürüzsüz homotoptur ve aynı teorem gereğince dereceleri aynıdır. $N$ kompakt değilse, kompakt $f(X)$ kümesi $N$'nin tamamı değildir. $y \notin f(X)$ için $f$ dönüşümü $\{y\}$ kümesine transversaldir ve $y$'nin üzerinde hiçbir nokta yoktur.
:::

Örneğin $S^1$ üzerinde $z \mapsto z^n$ dönüşümünün, $n \neq 0$ ise $1$'in üzerinde $|n|$ noktası vardır ve hepsi regülerdir. Dolayısıyla $\deg_2 (z^n) \equiv n \pmod 2$. Bu, @lem:mint-constant gereğince $n = 0$ için de geçerlidir.

::: proposition prop:mint-contractible (Kompakt manifoldlar büzülebilir değildir) {lean="none: Mathlib has no degree of a smooth map"}
$M$ sınırsız, kompakt ve bağlantılı bir manifold olsun ve $\dim M \geq 1$ olsun. O zaman $M$ büzülebilir değildir. Kompakt bir $W$ manifoldu için $M = \partial W$ ise, hiçbir sürekli $W \to M$ dönüşümü $M$ üzerinde özdeşlik değildir.
:::

::: proof
$M$'nin özdeşlik dönüşümünün her noktanın üzerinde bir noktası vardır ve her nokta bir regüler değerdir. Dolayısıyla $\deg_2 \operatorname{id} = 1$. $M$ büzülebilir olsaydı, özdeşlik sabit bir dönüşüme homotop olurdu; sabit dönüşümün derecesi ise @lem:mint-constant gereğince $0$'dır. Özdeşlik $W$'ye genişleseydi, derecesi @thm:mint-boundary gereğince $0$ olurdu.
:::

$\dim M \geq 1$ koşulu gereklidir, çünkü bir nokta büzülebilirdir. $n \geq 2$ için ikinci iddia, $D^{n}$'den $S^{n-1}$ üzerine bir retraksiyon olmadığını söyler. $n = 1$ için bu, ara değer teoreminden çıkar. Brouwer'in sabit nokta teoremi [@brouwer1911] bunun bir sonucudur. G4 her ikisini de yine sayarak, pürüzsüz retraksiyonlarla ispatlar (@prop:pou-no-retraction, @thm:pou-brouwer); G5 ise onları homolojiyle ispatlar.

## Bir kürede kesişim sayıları

::: proposition prop:mint-sphere (Bir kürede kesişimler) {lean="none: Mathlib has no transversality of maps to a submanifold"}
$f \colon X \to S^n$ ve $Z \subset S^n$, @def:mint-intersection-number içindeki gibi olsun; $\dim X \geq 1$ ve $\dim Z \geq 1$ olsun. O zaman $I_2(f, Z) = 0$ olur.
:::

::: proof
$f$ pürüzsüz bir dönüşüme homotop olduğundan $f$'yi pürüzsüz alalım. O zaman $\dim X = n - \dim Z < n$ olur. Bu yüzden $f(X)$, @prop:pou-mini-sard gereğince sıfır ölçülüdür ve bir $p$ noktasını içermez. $S^n \setminus \{p\}$ uzayı $\mathbb{R}^n$'ye difeomorftur ve orada her dönüşüm sabit bir dönüşüme homotoptur. Dolayısıyla @lem:mint-constant gereğince $I_2(f, Z) = 0$ olur.
:::

Boyutlar üzerindeki her iki koşul da gereklidir. $\dim Z = 0$ için bu sayı $f$'nin derecesi olabilir ve özdeşliğin derecesi $1$'dir. $\dim X = 0$ için bir nokta ve $Z = S^n$ alın.

::: example ex:mint-product (Bir çarpım küre değildir)
$M$ ve $N$, boyutları $m \geq 1$ ve $n \geq 1$ olan, sınırsız, kompakt ve bağlantılı manifoldlar olsun. $M \times N$ içinde $M \times \{q\}$ ve $\{p\} \times N$ altmanifoldları yalnızca $(p, q)$ noktasında kesişir ve orada transversaldirler. Dolayısıyla şu elde edilir:
$$ (M \times \{q\}) \cdot (\{p\} \times N) = 1 . $$ {#eq:mint-product}
@prop:mint-sphere gereğince $M \times N$, $S^{m + n}$ küresine homeomorf değildir. Bir $h$ homeomorfizması pürüzsüz olmak zorunda değildir. Bu yüzden onu şöyle kullanırız. $M \times \{q\}$ altmanifoldunun içerme dönüşümü sabit bir dönüşüme homotop olurdu, çünkü $h$'den sonra bu böyledir ve $h^{-1}$ ile geri dönebiliriz. Ama o zaman sayı @lem:mint-constant gereğince $0$ olur.

$m = n = 1$ için bu, simidin küre olmadığını bir kez daha gösterir. Aynı yol $S^2 \times S^2$ ve $S^4$ için de işe yarar. Bunların her ikisi de basit bağlantılıdır, bu yüzden temel grup onları ayırt etmez.
:::

::: check chk:mint-degree
1. $f \colon S^2 \to S^2$, $\theta$ boylam olmak üzere, küreyi iki kat hızlı döndüren $(\theta, \varphi) \mapsto (2\theta, \varphi)$ dönüşümü olsun. $\deg_2 f$ değerini bulun.
2. $M$ kompakt ve sınırsız olsun, bağlantılı olmasın ve $\dim M \geq 1$ olsun. $M$ büzülebilir midir?
3. @ex:mint-product içinde $N$ bir nokta olsun. O zaman $M \times N$ bir küre olabilir. Hangi adım geçersiz olur?
:::
