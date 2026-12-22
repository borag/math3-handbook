---
title: "Özet"
source: content/G5-algebraic-topology/08-cellular-homology/summary.md
source_hash: "215e81c3"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- Yirmiyüzlü $S^2$ için $62$ simpleks gerektirir, bir CW yapısı ise iki hücre gerektirir. Hücresel homolojinin her hücre için bir üreteci vardır. Projektif düzlem ve simit için $2$-hücrenin sınırı, yapıştırma ilmeğinin her ayrıtın üzerinden kaç kez geçtiğini sayar (@sec:cell-examples).
- Bir $f \colon S^n \to S^n$ dönüşümünün derecesi, $f_*$'ın $H_n(S^n)$'yi çarptığı tam sayıdır. Çarpımsaldır ve bir homotopi değişmezidir, süspansiyon altında değişmez ve bir yansımanın derecesi $-1$'dir (@def:cell-degree, @thm:cell-degree-properties).
- $S^n$'nin antipodal dönüşümünün derecesi $(-1)^{n+1}$'dir ve sabit noktasız bir dönüşüm ona homotoptur. Demek ki $S^n$'nin sıfırı olmayan bir teğet vektör alanı ancak ve ancak $n$ tek sayı ise vardır. Derece, sonlu bir ters görüntünün noktalarındaki yerel derecelerin toplamıdır (@prop:cell-antipodal, @prop:cell-hairy-ball, @def:cell-local-degree, @lem:cell-local-sum).
- $(X^k, X^{k-1})$ çiftinin yalnızca $k$ derecesinde homolojisi vardır ve bu, $k$-hücreler üzerinde serbesttir. Bu çiftlerin bağlantı dönüşümleri hücresel zincir kompleksini oluşturur ve onun homolojisi $X$'in tekil homolojisidir (@lem:cell-skeleta, @def:cell-cellular-complex, @thm:cell-cellular-singular).
- $e_\beta$ hücresinin $d_k(e_\alpha)$'daki katsayısı, $e_\alpha$'nın yapıştırma dönüşümünün ardından $X^{k-1} / (X^{k-1} \setminus e_\beta)$ küresi üzerine çökertmenin derecesidir (@thm:cell-boundary-formula).
- $\mathbb{R}P^n$'nin hücresel sınırı sırayla $0$ ve $\pm 2$'dir, dolayısıyla $H_k(\mathbb{R}P^n)$, $k < n$ olan $k$ tek sayıları için $\mathbb{Z}/2$'dir. $\mathbb{C}P^n$'nin bütün sınırları $0$'dır. Kapalı bir yüzeyin homolojisi, kelimesinin bükülmüş harflerinden elde edilir (@prop:cell-rpn, @prop:cell-cpn, @alg:cell-projective, @prop:cell-surfaces).
- Sonlu bir CW kompleksinin Euler karakteristiği, hücre sayılarının alterne toplamıdır. Betti sayılarının alterne toplamına eşittir, dolayısıyla hücrelere bağlı değildir ve Euler'in $V - E + F = 2$ formülünü verir (@def:cell-euler, @thm:cell-euler-invariance, @alg:cell-euler, @cor:cell-euler-polyhedra).
- Sonlu bir CW kompleksinin $k$ yapraklı bir örtüsü Euler karakteristiğini $k$ ile çarpar. Bu, yüzeyler arasındaki örtüleri kısıtlar ve bir serbest grubun sonlu indeksli alt gruplarının rankını verir (@prop:cell-covering-euler).
- CW kompleksleri arasındaki her dönüşüm, her iskeleti aynı boyutlu iskeletin içine gönderen hücresel bir dönüşüme homotoptur. Demek ki $k < n$ olan her $S^k \to S^n$ dönüşümü sabit bir dönüşüme homotoptur (@def:cell-cellular-map, @thm:cell-approximation, @cor:cell-spheres-homotopy).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\deg(f)$ | küreler ya da kapalı yönlendirilmiş yüzeyler arasındaki bir $f$ dönüşümünün derecesi, yani $f_*[X] = \deg(f) [Y]$ olan tam sayı | @sec:cell-degree |
| $\deg f \vert_x$ | bir $f$ dönüşümünün, bir noktanın ters görüntüsünün yalıtılmış bir $x$ noktasındaki yerel derecesi | @sec:cell-degree |
| $C^{\mathrm{CW}}_n(X)$ | bir $X$ CW kompleksinin hücresel $n$-zincirlerinin grubu, $H_n(X^n, X^{n-1})$ | @sec:cell-cellular |
| $H^{\mathrm{CW}}_n(X)$ | bir $X$ CW kompleksinin $n$-inci hücresel homolojisi | @sec:cell-cellular |
| $\chi(X)$ | sonlu bir CW kompleksinin Euler karakteristiği, hücre sayılarının alterne toplamı | @sec:cell-euler |
