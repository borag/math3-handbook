---
title: Özet
source: content/G4-manifolds/08-forms-on-manifolds/summary.md
source_hash: "621489d7"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- Bir vektör uzayı üzerindeki alterne $k$-tensör, iki argümanı yer değiştirdiğinde işaret değiştirir (@def:dfm-alternating-tensor). Kovektörlerin kama çarpımı, @eq:dfm-wedge-det eşitliğindeki gibi değerlerinin determinantıdır. $i_1 < \dots < i_k$ olmak üzere $dx^{i_1} \wedge \dots \wedge dx^{i_k}$ kama çarpımları, boyutu $\binom{n}{k}$ olan $\Lambda^k(V^*)$ uzayının bir tabanını oluşturur (@prop:dfm-wedge-basis). $i_v$ içsel çarpımı $v$'yi ilk yuvaya koyar (@def:dfm-interior-product) ve bir antitüretmedir (@eq:dfm-interior-antiderivation).
- Bir $M$ manifoldu üzerindeki $k$-form, $\Lambda^kT^*M$ demetinin pürüzsüz bir kesitidir (@def:dfm-k-form). Bir haritada $\sum_I \omega_I \, dx^I$ biçimindedir ve bileşenleri @eq:dfm-basis-change ile değişir. $S^2$'nin alan formu $\omega_p(v, w) = \det(p, v, w)$ ile verilir ve küresel koordinatlarda $\sin\varphi \, d\varphi \wedge d\theta$ olur. Formlar $T^2$, $\mathbb{R}P^2$ ve $SO(3)$ üzerinde de vardır.
- Pürüzsüz bir $F$ dönüşümü formları geri çeker (@def:dfm-pullback). Geri çekme doğrusaldır ve kama çarpımıyla yer değiştirir. $n$-manifoldlar arasındaki bir dönüşüm için üst formu Jacobi determinantıyla çarpar (@prop:dfm-top-pullback). Hopf dönüşümü, $S^2$'nin alan formunu $S^3$ üzerinde $-4(dx_1 \wedge dy_1 + dx_2 \wedge dy_2)$ formuna geri çeker (@ex:dfm-hopf-pullback).
- $f \mapsto df$ dönüşümünü genişleten, çarpım kuralına $(-1)^k$ işaretiyle uyan ve $d(df) = 0$ sağlayan tek bir $d \colon \Omega^k(M) \to \Omega^{k+1}(M)$ dış türevi vardır (@thm:dfm-exterior-derivative). $d \circ d = 0$ olur (@thm:dfm-dd-zero) ve geri çekmelerle yer değiştirir (@thm:dfm-pullback-d). $\mathbb{R}^3$ üzerinde gradyan, rotasyonel ve diverjans olur (@prop:dfm-grad-curl-div); $1$-formlar üzerinde ise @eq:dfm-invariant-formula değişmez formülüne sahiptir.
- Formların Lie türevi $\mathcal{L}_X = d \, i_X + i_X \, d$ Cartan formülüne uyar (@thm:dfm-cartan) ve $d$ ile yer değiştirir. $S^2$'nin dönmeleri alan formunu korur; yüksekliğin gradyan akışı ise $\mathcal{L}_Y \omega = -2z \, \omega$ sağlar. $\mathbb{R}^n$ üzerinde $\mathcal{L}_X \mathrm{vol} = (\operatorname{div} X) \, \mathrm{vol}$ olur (@prop:dfm-divergence-free).
- Bir form, $d\omega = 0$ ise kapalı, $\omega = d\eta$ ise tamdır (@def:dfm-closed, @def:dfm-exact). Tam formlar kapalıdır. $S^1$ üzerindeki her $1$-form $c \, d\theta + df$ biçimindedir ve $d\theta$ tam değildir (@prop:dfm-angle-form). $S^2$'nin alan formu kapalıdır ve Hopf dönüşümü onu $S^3$ üzerinde tam yapar (@prop:dfm-area-form-closed). $\mathbb{R}^n$'nin yıldız biçimli bir açık kümesi üzerinde her kapalı form tamdır.
- Elektrik ve manyetik alanlar $\mathbb{R}^4$ üzerinde tek bir $2$-form $F$ oluşturur. Maxwell denklemleri $dF = 0$ (@prop:dfm-maxwell) ve $d{\star}F = j$ ile verilir; $dj = 0$ yükün korunumudur. $\mathbb{R}^4$ üzerinde bir $A$ potansiyeli için $F = dA$ olur ve $A$, $A \mapsto A + df$ dönüşümü farkıyla tektir.
- $T^*M$ üzerindeki $\lambda = \sum_i p_i \, dq^i$ totolojik 1-formu hiçbir seçim gerektirmez (@def:dfm-tautological-form). $-d\lambda = \sum_i dq^i \wedge dp_i$ formu simplektiktir, kapalıdır ve dejenere değildir (@def:dfm-symplectic-form, @thm:dfm-symplectic-canonical).
- $X_H$ Hamilton vektör alanı $i_{X_H} \omega = dH$ sağlar (@def:dfm-hamiltonian-field). Akışı $H$'yi, $\omega$'yı ve $\omega^n$ hacmini korur (@thm:dfm-hamiltonian-flow). $T^*S^1$ üzerindeki sarkaç ve $S^2$'nin dönmeleri örneklerdir.
- Bilgisayarda, polinom katsayılı formlar indis kümelerinden polinomlara giden dönüşümlerdir; kama çarpımı ve geri çekme (@alg:dfm-exterior-algebra) ile $d$, $i_X$ ve $\mathcal{L}_X$ (@alg:dfm-d) bu gösterim üzerinde tanımlanır.

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\Lambda^k(V^*)$ | bir $V$ vektör uzayı üzerindeki alterne $k$-tensörlerin vektör uzayı | @sec:dfm-alternating |
| $\alpha \wedge \beta$ | iki alterne tensörün ya da iki formun kama çarpımı | @sec:dfm-alternating |
| $i_v$ | bir $v$ teğet vektörüyle ya da bir vektör alanıyla içsel çarpım | @sec:dfm-alternating |
| $\Lambda^kT^*M$ | $M$'nin teğet uzayları üzerindeki alterne $k$-tensörlerin demeti | @sec:dfm-forms |
| $\Omega^k(M)$ | bir $M$ manifoldu üzerindeki pürüzsüz $k$-formların vektör uzayı | @sec:dfm-forms |
| $F^*\omega$ | bir $\omega$ formunun pürüzsüz bir $F$ dönüşümüyle geri çekmesi | @sec:dfm-pullback |
| $d\omega$ | bir $\omega$ formunun dış türevi | @sec:dfm-exterior-derivative |
| $\mathcal{L}_X$ | bir $X$ vektör alanı boyunca Lie türevi | @sec:dfm-cartan |
| $\star F$ | Minkowski metriğinin Hodge yıldızının $\mathbb{R}^4$ üzerindeki bir $2$-form $F$'ye uygulanması | @sec:dfm-maxwell |
| $\lambda$ | bir kotanjant demet üzerindeki totolojik 1-form | @sec:dfm-symplectic |
| $X_H$ | bir $H$ fonksiyonunun Hamilton vektör alanı | @sec:dfm-symplectic |
