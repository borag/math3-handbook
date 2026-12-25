---
title: Tensör-Hom eşleniklği
source: content/A6-modules/06-hom-adjunction/04-hadj-adjunction.md
source_hash: "ed99ae86"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Dönüşümlere giden dönüşümler olarak çift doğrusal dönüşümler

$\beta: V \times W \to U$ vektör uzaylarının bir çift doğrusal dönüşümü olsun. Her $w$ için $\beta(-, w): V \to U$ dönüşümü doğrusaldır ve $w \mapsto \beta(-, w)$, bir $W \to \operatorname{Hom}(V, U)$ doğrusal dönüşümüdür. Tersine, doğrusal bir $g: W \to \operatorname{Hom}(V, U)$ dönüşümü $(v, w) \mapsto g(w)(v)$ çift doğrusal dönüşümünü verir. @def:tp-tensor-product tanımındaki evrensel özellikle birlikte, $V \otimes W \to U$ doğrusal dönüşümleri ile $W \to \operatorname{Hom}(V, U)$ doğrusal dönüşümleri aynıdır. Boyutlar uyuşur: ikisi de $(\dim V \dim W) \dim U$ değerindedir.

Örneğin $k^m \times k^n$ üzerindeki $\beta(x, y) = x^{\mathsf T} B y$ çift doğrusal formu, $k^n$'den $(k^m)^*$'a giden $y \mapsto (x \mapsto x^{\mathsf T} B y)$ dönüşümünü verir. Dual tabanda bu dönüşümün matrisi $B$'dir.

$\mathbb{Z}$ üzerinde de aynı kural geçerlidir ve Bölüm 5'teki bütün burulma durumları buna dahildir. $M = \mathbb{Z}/4$, $N = \mathbb{Z}/6$ ve $P = \mathbb{Q}/\mathbb{Z}$ alın. @prop:tnsm-cyclic-groups ve @ex:hadj-cyclic gereğince
$$ \operatorname{Hom}(\mathbb{Z}/4 \otimes \mathbb{Z}/6, \mathbb{Q}/\mathbb{Z}) \cong \operatorname{Hom}(\mathbb{Z}/2, \mathbb{Q}/\mathbb{Z}) \cong \mathbb{Z}/2 , $$
ve @prop:hadj-cyclic-hom gereğince
$$ \operatorname{Hom}(\mathbb{Z}/6, \operatorname{Hom}(\mathbb{Z}/4, \mathbb{Q}/\mathbb{Z})) \cong \operatorname{Hom}(\mathbb{Z}/6, \mathbb{Z}/4) \cong \mathbb{Z}/2 . $$
@fig:hadj-currying içindeki resim, sıfırdan farklı elemanların nasıl eşleştiğini gösterir.

::: figure fig:hadj-currying {fig=a6-hadj-currying width=0.9}
Dönüşümlere giden bir dönüşüm olarak çift doğrusal dönüşüm. Tablo, satırlarda $a \in \mathbb{Z}/4$ ve sütunlarda $b \in \mathbb{Z}/6$ için $\mathbb{Q}/\mathbb{Z}$ içinde $\beta(a, b) = ab/2$ değerini verir. Her sütun bir $\mathbb{Z}/4 \to \mathbb{Q}/\mathbb{Z}$ homomorfizmasıdır. $b$'nin çift olduğu sütunlar sıfır dönüşümdür, $b$'nin tek sayı olduğu sütunlar ise $a \mapsto a/2$ dönüşümüdür. Böylece $b \mapsto \beta(-, b)$, sıfırdan farklı olan $\mathbb{Z}/6 \to \operatorname{Hom}(\mathbb{Z}/4, \mathbb{Q}/\mathbb{Z})$ homomorfizmasıdır.
:::

## Eşleniklik

Değişmeli olmayan bir halkada $\operatorname{Hom}$'un modül olması için bir çift modüle ihtiyaç vardır. $M$, bir $(S, R)$-çift modül olsun (@def:lmod-bimodule). O zaman her sol $R$-modül $N$ için $M \otimes_R N$ bir sol $S$-modüldür (@prop:tnsm-bimodule).

::: theorem thm:hadj-adjunction (Tensör-Hom eşlenikliği)
$R$ ve $S$ halka, $M$ bir $(S, R)$-çift modül, $N$ bir sol $R$-modül ve $P$ bir sol $S$-modül olsun.

1. $\operatorname{Hom}_S(M, P)$, $(rg)(m) = g(mr)$ ile bir sol $R$-modüldür.
2. Şu dönüşüm değişmeli grupların bir izomorfizmasıdır:
$$ \Phi: \operatorname{Hom}_S(M \otimes_R N, P) \to \operatorname{Hom}_R(N, \operatorname{Hom}_S(M, P)), \qquad \Phi(f)(n)(m) = f(m \otimes n) , $$
Tersi, $g$'yi $m \otimes n \mapsto g(n)(m)$ olan dönüşüme gönderir.
3. $u: N' \to N$ ve $v: P \to P'$ için $\Phi\bigl(v f (1 \otimes u)\bigr) = v_* \Phi(f) u$ olur.
:::

::: proof
1. $rg$ dönüşümü $S$-doğrusaldır, çünkü $g(smr) = sg(mr)$. Dönüşüm $r$'de ve $g$'de toplamsaldır ve $(r(r'g))(m) = (r'g)(mr) = g(mrr') = ((rr')g)(m)$ olur. Öteki modül kuralları da aynı biçimde sağlanır.

2. $f \in \operatorname{Hom}_S(M \otimes_R N, P)$ olsun. $\Phi(f)(n)$ dönüşümü $S$-doğrusaldır, çünkü $f$ $S$-doğrusaldır ve $s(m \otimes n) = sm \otimes n$. $\Phi(f)$ dönüşümü $R$-doğrusaldır, çünkü
$$ \Phi(f)(rn)(m) = f(m \otimes rn) = f(mr \otimes n) = \Phi(f)(n)(mr) = \bigl(r\, \Phi(f)(n)\bigr)(m) . $$
Tersine, $g \in \operatorname{Hom}_R(N, \operatorname{Hom}_S(M, P))$ ve $\beta(m, n) = g(n)(m)$ olsun. O zaman $\beta$ her değişkende toplamsaldır ve
$$ \beta(mr, n) = g(n)(mr) = (rg(n))(m) = g(rn)(m) = \beta(m, rn) . $$
Böylece $\beta$ dengelidir (@def:tnsm-balanced-map) ve @thm:tnsm-universal, $\Psi(g)(m \otimes n) = g(n)(m)$ olan toplamsal bir $\Psi(g)$ dönüşümü verir. Bu dönüşüm $S$-doğrusaldır, çünkü $\Psi(g)(sm \otimes n) = g(n)(sm) = s\, g(n)(m)$ ve saf tensörler $M \otimes_R N$'yi üretir. Şimdi tanımlar gereğince $\Phi(\Psi(g)) = g$ olur ve $\Psi(\Phi(f))$, saf tensörler üzerinde $f$ ile aynı değerleri alır, yani $f$'ye eşittir. Son olarak $\Phi$ toplamsaldır.

3. İki taraf da $n' \in N'$ elemanını $m \mapsto v\bigl(f(m \otimes u(n'))\bigr)$ dönüşümüne gönderir.
:::

::: lean thm:hadj-adjunction
:::

$\Phi$ izomorfizmasına **tensör-Hom eşlenikliği** (tensor-Hom adjunction) denir. 3. madde, $\Phi$'nin $N$ ve $P$ değişkenlerindeki dönüşümlerle uyumlu olduğunu söyler. @sec:hadj-functors bunu tam dizileri karşılaştırmak için kullanır. $R$ değişmeli ve $S = R$ olduğunda, her $R$-modül $M$, $mr = rm$ ile bir $(R, R)$-çift modüldür. O zaman teorem şöyle olur:
$$ \operatorname{Hom}_R(M \otimes_R N, P) \cong \operatorname{Hom}_R(N, \operatorname{Hom}_R(M, P)) , $$
ve iki taraf da $R$-çift doğrusal $M \times N \to P$ dönüşümleridir. Burada $\Phi$ bir $R$-modül izomorfizmasıdır.

::: example ex:hadj-cyclic-adjunction (Devirli gruplar)
$m, n, k \geq 1$ için teorem, @prop:tnsm-cyclic-groups ve @prop:hadj-cyclic-hom şunu verir:
$$ \operatorname{Hom}(\mathbb{Z}/m \otimes \mathbb{Z}/n, \mathbb{Z}/k) \cong \operatorname{Hom}(\mathbb{Z}/\gcd(m, n), \mathbb{Z}/k) \cong \mathbb{Z}/\gcd(m, n, k) , $$
$$ \operatorname{Hom}(\mathbb{Z}/n, \operatorname{Hom}(\mathbb{Z}/m, \mathbb{Z}/k)) \cong \operatorname{Hom}(\mathbb{Z}/n, \mathbb{Z}/\gcd(m, k)) \cong \mathbb{Z}/\gcd(m, n, k) . $$
İki hesap, teoremin söylediği gibi uyuşur. `examples/A6/hom` içindeki `TestAdjunction` testi, $m, n, k \leq 12$ olan bütün durumlar için mertebeleri kontrol eder.
:::

Eşleniklik, tensör çarpımına başvurmadan tensör çarpımından çıkan dönüşümlerin gruplarını bulmayı da sağlar. Her değişmeli grup $N$ için $\operatorname{Hom}(\mathbb{Q} \otimes N, \mathbb{Z}) \cong \operatorname{Hom}(N, \operatorname{Hom}(\mathbb{Q}, \mathbb{Z})) = 0$ olur, çünkü $\operatorname{Hom}(\mathbb{Q}, \mathbb{Z}) = 0$ (@ex:hadj-cyclic).

::: check chk:hadj-adjunction
1. $\operatorname{Hom}_{\mathbb{Z}}(\mathbb{Z}/6 \otimes \mathbb{Z}/10, \mathbb{Z}/4)$ grubunu bulmak için @ex:hadj-cyclic-adjunction örneğini kullanın.
2. $\mathbb{Z}^2 \times \mathbb{Z}^2$ üzerinde $\beta(x, y) = x_1 y_2 - x_2 y_1$ olsun. $\Phi(\beta): \mathbb{Z}^2 \to (\mathbb{Z}^2)^*$ dönüşümünün $e_1^*, e_2^*$ tabanındaki matrisini bulun.
3. $N$ ve $P$ değişmeli grupları ve $n \geq 1$ için $\operatorname{Hom}(\mathbb{Z}/n \otimes N, P) \cong \operatorname{Hom}(N, P[n])$ olduğunu gösterin. Burada $P[n] = \{y \in P : ny = 0\}$.
:::
