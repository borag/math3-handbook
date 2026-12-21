---
title: Özet
source: content/G4-manifolds/12-lie-groups/summary.md
source_hash: "4a139644"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- Lie grubu, çarpımı ve tersi pürüzsüz olan bir grup yapısına sahip pürüzsüz bir manifolddur (@def:lgp-lie-group). Örnekler $\mathbb{R}^n$, $S^1$, $T^n$, $\mathrm{GL}_n(\mathbb{R})$, doğrunun afin grubu ve birim kuaterniyonlar $S^3$'tür. Sol ötelemeler global bir çatı verir, bu yüzden her Lie grubu yönlendirilebilirdir (@prop:lgp-orientable).
- $\mathrm{GL}_n(\mathbb{R})$'nin denklemlerle belirlenen kapalı alt grupları matris Lie gruplarıdır (@def:lgp-matrix-lie-group) ve boyutları @prop:lgp-dimensions ile verilir. @eq:lgp-quaternion-matrix gereğince $SU(2)$, $S^3$'tür ve $O(3)$'ün iki bileşeni vardır. $\exp$'in görüntüsü bağlantılı bir grubu üretir (@lem:lgp-generated).
- Sol değişmez alanlar $e$'deki değerleriyle belirlenir ve parantezleri sol değişmezdir (@def:lgp-left-invariant, @thm:lgp-lie-algebra). Dolayısıyla $\mathfrak{g} = T_eG$ bir Lie cebiridir (@def:lgp-lie-algebra). Bir matris grubu için parantez $AB - BA$'dır (@prop:lgp-commutator) ve $\mathfrak{so}(3)$, vektörel çarpımla birlikte $\mathbb{R}^3$'tür (@prop:lgp-so3-cross).
- Sol değişmez alanların $e$'den geçen integral eğrileri tek parametreli alt gruplardır ve bu alanlar tamdır (@thm:lgp-exponential). Üstel dönüşüm $\exp(v) = \gamma_v(1)$ pürüzsüzdür ve $0$'da yerel bir difeomorfizmadır. Matris grupları için $e^A$'dır (@def:lgp-exponential, @prop:lgp-exp-local).
- $SO(3)$'te $\exp(\theta\hat{\mathbf{n}})$, Rodrigues formülüdür (@eq:lgp-rodrigues) ve $\exp$ örtendir (@prop:lgp-rodrigues). $SL(2, \mathbb{R})$'de her üstelin izi en az $-2$'dir, bu yüzden $\operatorname{diag}(-2, -\frac{1}{2})$ bir üstel değildir (@prop:lgp-sl2-not-onto).
- Bir Lie grubu homomorfizması $F \circ \exp = \exp \circ dF_e$ eşitliğini sağlar, türevi parantezleri korur ve bağlantılı bir grupta türeviyle belirlenir (@thm:lgp-homomorphism). Böylece $\det e^A = e^{\operatorname{tr} A}$ olur (@prop:lgp-det-exp).
- $\mathrm{GL}_n(\mathbb{R})$'nin kapalı bir alt grubu gömülü bir altmanifolddur ve Lie cebiri @eq:lgp-closed-algebra ile verilir (@thm:lgp-closed-subgroup). İspatta Lie çarpım formülü kullanılır (@eq:lgp-lie-product). $T^2$ içindeki yoğun doğru, kapalı olmayan bir alt gruptur ve Frobenius teoremi gereğince her alt cebir daldırılmış bir alt grup verir (@prop:lgp-subalgebra).
- Geçişli bir pürüzsüz etki $M$'yi $G/G_x$ ile özdeşleştirir ve yörünge dönüşümü bir batırmadır (@def:lgp-smooth-action, @thm:lgp-homogeneous). Örnekler: $S^2 = SO(3)/SO(2)$ (@prop:lgp-sphere-quotient), $S^n$, $\mathbb{R}P^n$, Grassmann manifoldları ve $\mathbf{H}^2 = O^+(2, 1)/O(2)$. Bir sol etkinin üreteçleri parantezi tersine çevirir.
- $q \mapsto (v \mapsto q v \bar{q})$, $S^3$'ü $SO(3)$ üzerine götüren, çekirdeği $\{\pm 1\}$ olan bir homomorfizmadır ve $q = \cos\frac{\theta}{2} + \sin\frac{\theta}{2}\mathbf{n}$ için $R(\mathbf{n}, \theta)$ elde edilir (@thm:lgp-su2-so3). Yükseltme ile (@lem:lgp-lifting), $2\pi$ kadar dönmelerin oluşturduğu döngü bir noktaya büzülmez, iki katı ise büzülür (@prop:lgp-loop).
- $\mathfrak{so}(3)$ ile $\mathfrak{so}(2, 1) \cong \mathfrak{sl}(2, \mathbb{R})$, bir parantezin işaretiyle ayrılır (@eq:lgp-so21-brackets). Bu, $S^2$ ve $\mathbf{H}^2$'nin eğriliğinin işaretidir.
- Bilgisayarda $e^A$, ölçekleme ve kare alma ile bulunur (@alg:lgp-exp). Bir kuaterniyonun dönmesi ise her sütun için iki Hamilton çarpımıyla bulunur (@alg:lgp-su2-so3).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $L_g$ | $h \mapsto gh$ sol ötelemesi | @sec:lgp-lie-groups |
| $\mathbb{H}$ | $i^2 = j^2 = k^2 = ijk = -1$ olan kuaterniyonlar | @sec:lgp-lie-groups |
| $U(n)$ | üniter grup | @sec:lgp-matrix-groups |
| $SU(n)$ | özel üniter grup | @sec:lgp-matrix-groups |
| $v^L$ | $e$'de $v$ değerini alan sol değişmez alan | @sec:lgp-lie-algebra |
| $\mathfrak{g}$ | $G$'nin Lie cebiri | @sec:lgp-lie-algebra |
| $\mathfrak{so}(n)$, $\mathfrak{su}(n)$, $\mathfrak{sl}(n, \mathbb{R})$ | $SO(n)$, $SU(n)$, $SL(n, \mathbb{R})$ gruplarının Lie cebirleri | @sec:lgp-lie-algebra |
| $\exp X$ | $\mathfrak{g} \to G$ üstel dönüşümünün $X$'teki değeri | @sec:lgp-exponential |
| $\operatorname{Ad}(g)$ | $g$ ile eşlemenin $e$'deki türevi | @sec:lgp-closed-subgroups |
| $G_x$ | bir etki altında $x$'in sabitleyeni | @sec:lgp-actions |
| $V_v$ | bir etki için $v$'nin infinitezimal üreteci | @sec:lgp-actions |
| $\rho(q)$ | bir birim kuaterniyonun $v \mapsto q v \bar{q}$ dönmesi | @sec:lgp-su2-so3 |
