---
title: "Temsiller modüllerdir"
source: content/A8-representations-of-finite-groups/01-representations-modules/04-rgal-modules.md
source_hash: "78a7323d"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

A6, $k[G]$ grup cebiri üzerinde bir modülün, $G$'nin doğrusal bir etkisiyle birlikte bir vektör uzayı olduğunu gösterdi (A6, @prop:lmod-group-action). Demek ki son kısımdaki her kavramın modüller dilinde bir adı vardır ve A6'nın teoremleri temsillere uygulanır.

::: theorem thm:rgal-modules (Temsiller ve modüller)
$G$ sonlu bir grup, $k$ bir cisim olsun.

1. $G$'nin $k$ üzerinde bir $(V, \rho)$ temsili, $\bigl(\sum_g a_g g\bigr)v = \sum_g a_g \rho(g)v$ ile verilen bir sol $k[G]$-modülü $V$ ile aynı şeydir.
2. $V \to W$ örgüleyen dönüşümleri, $k[G]$-modüllerinin homomorfizmalarıdır ve denk temsiller, izomorf modüllerdir.
3. $V$'nin alt temsilleri alt modülleridir ve indirgenemez temsiller basit modüllerdir.
4. Düzenli temsil, $k[G]$ modülünün kendisidir.
:::

::: proof
Madde 1, A6, @prop:lmod-group-action önermesidir. Madde 2 için: bir $f$ modül homomorfizması, $a \in k$ için $f(av) = af(v)$ eşitliğini sağlar, dolayısıyla doğrusaldır; $f(gv) = gf(v)$ eşitliğini de sağlar, dolayısıyla bir örgüleyen dönüşümdür. Tersine, $f\rho(g) = \sigma(g)f$ olan doğrusal bir $f$, $f\bigl(\sum a_g \rho(g)v\bigr) = \sum a_g \sigma(g)f(v)$ eşitliğini sağlar. Modüllerin izomorfizması birebir örten bir homomorfizmadır, bu da bir denkliktir. Madde 3 için: bir alt uzay ancak ve ancak her $\rho(g)$ altında kapalı ise bütün $k[G]$ altında kapalıdır, çünkü $k[G]$'nin bir elemanı $g$'lerin bir doğrusal bileşimidir. Basit modül, $0$ ve kendisinden başka alt modülü olmayan, sıfırdan farklı bir modüldür; indirgenemez temsilin tanımı da budur. Madde 4 doğrudur, çünkü $\rho_{\mathrm{reg}}(g)$, $k[G]$'de $g$ ile soldan çarpmadır.
:::

::: lean thm:rgal-modules
:::

@fig:rgal-dictionary iki dili yan yana koyar. Direkt toplamlar da birbirine karşılık gelir: $\rho \oplus \sigma$, $V \oplus W$ üzerinde blok köşegen matrislerle etki eder; bu, modüllerin direkt toplamıdır.

::: figure fig:rgal-dictionary {fig=a8-rgal-dictionary width=0.95}
@thm:rgal-modules teoreminin sözlüğü. Sol sütun temsiller için kullanılan sözcükleri listeler: temsil, örgüleyen dönüşüm, denklik, alt temsil, indirgenemez temsil, direkt toplam, düzenli temsil. Sağ sütun $k[G]$-modülleri için kullanılan sözcükleri listeler: modül, homomorfizma, izomorfizma, alt modül, basit modül, direkt toplam, $k[G]$ modülü.
:::

## Schur lemması

A6, modüller için Schur lemmasını ispatladı (A6, @thm:ssm-schur). Sözlüğe göre lemma, iki indirgenemez temsil arasındaki bir örgüleyen dönüşümün ya $0$ ya da bir denklik olduğunu söyler. $\mathbb{C}$ üzerinde daha fazlasını söyler (A6, @prop:ssm-schur-closed): $V$ indirgenemez ise her $f: V \to V$ örgüleyen dönüşümü bir $\lambda I$ skaleridir. Kısa ispatı şöyledir. $\mathbb{C}$ cebirsel kapalı olduğundan $f$ dönüşümünün bir $\lambda$ özdeğeri vardır. O zaman $f - \lambda I$, çekirdeği sıfırdan farklı olan bir örgüleyen dönüşümdür. Çekirdek bir alt temsil olduğundan $V$'dir ve $f = \lambda I$ olur.

::: theorem thm:rgal-abelian-degree-one (Değişmeli gruplar)
$G$ sonlu bir değişmeli grup olsun. $G$'nin $\mathbb{C}$ üzerindeki her indirgenemez temsilinin derecesi $1$'dir.
:::

::: proof
$V$ indirgenemez ve $h \in G$ olsun. Bütün $g$ için $hg = gh$ olduğundan $\rho(h)$ dönüşümü $\rho(h)\rho(g) = \rho(g)\rho(h)$ eşitliğini sağlar, dolayısıyla bir $V \to V$ örgüleyen dönüşümüdür. Schur lemması gereğince $\rho(h)$ bir skalerdir. Demek ki $V$'nin her alt uzayı bir alt temsildir ve $V$ indirgenemez olduğundan $\dim V = 1$ olur.
:::

::: lean thm:rgal-abelian-degree-one
:::

Aynı argüman $Z(G)$ merkezine uygulanınca her grup için geçerli bir olgu verir.

::: corollary cor:rgal-center-scalar (Merkez skalerlerle etki eder)
$V$, $G$'nin $\mathbb{C}$ üzerinde bir indirgenemez temsili olsun. $Z(G)$ merkezinin her $z$ elemanı $V$ üzerinde bir skaler olarak etki eder.
:::

::: proof
$z$ her $g$ ile değişmeli olduğundan $\rho(z)$ dönüşümü bir $V \to V$ örgüleyen dönüşümüdür ve Schur lemması onun bir skaler olduğunu verir.
:::

::: lean cor:rgal-center-scalar
:::

$Q_8$'de $-1$ elemanı merkezdedir ve derecesi $2$ olan temsilde $-I$ olarak etki eder. $D_4$'te $r^2$ elemanı merkezdedir ve kare üzerinde $-I$ olarak etki eder. İki temsil de $\mathbb{C}$ üzerinde indirgenemezdir (@exr:rgal-q8-check ve @sec:rgal-small).

Cisim önemlidir. $120^\circ$'lik dönme, $C_3$'ün $\mathbb{R}^2$ üzerinde bir temsilini verir. Bu temsil $\mathbb{R}$ üzerinde indirgenemezdir, çünkü dönmenin gerçek özvektörü yoktur; derecesi ise $2$'dir. Dönme bütün grupla değişmelidir, ama bir skaler değildir. $\mathbb{R}$ üzerinde Schur lemmasının ispatını başlatacak bir özdeğer yoktur. $\mathbb{C}$ üzerinde düzlem, üretecin $\omega$ ve $\omega^2$ ile etki ettiği iki doğruya ayrılır.

::: check chk:rgal-modules
1. $V$ bir $k[G]$-modülü olsun. $v \mapsto (\sum_g g)v$'nin bir $V \to V$ örgüleyen dönüşümü olduğunu gösterin.
2. $Z(S_3)$, üçgenin düzlemi üzerinde skalerlerle etki eder mi? $Z(S_3)$ nedir?
3. $\mathbb{C}^2$'nin, $90^\circ$'lik dönmenin köşegen olduğu bir tabanını bulun.
:::
