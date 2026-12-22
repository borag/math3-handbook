---
title: Özet
source: content/G4-manifolds/05-vector-fields-flows/summary.md
source_hash: "3abc3abd"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- Bir $M$ manifoldu üzerinde vektör alanı, her noktaya bir $X_p \in T_pM$ teğet vektörü atar ve her haritadaki bileşenleri pürüzsüzse pürüzsüzdür (@def:vff-vector-field). Bir altmanifolda teğet olan bir $\mathbb{R}^N$ alanı, onun üzerinde pürüzsüz bir alana kısıtlanır (@prop:vff-restriction). $S^2$'nin dönme alanları, simitin sabit alanları ve boyutu tek sayı olan her $S^{2n - 1}$ küresi üzerindeki @eq:vff-odd-field alanı örnektir ve son ikisinin sıfırı yoktur (@prop:vff-odd-spheres).
- Pürüzsüz bir alan fonksiyonlara $(Xf)(p) = X_p f$ ile etki eder ve pürüzsüz alanlar $C^\infty(M)$'nin türetmeleriyle aynı şeydir (@prop:vff-derivation).
- İntegral eğrisi, $\gamma'(t) = X_{\gamma(t)}$ koşulunu sağlayan eğridir (@def:vff-integral-curve). Bir haritada bu, adi diferansiyel denklemlerden oluşan bir sistemdir ve her nokta tek bir maksimal integral eğrisi üzerindedir (@thm:vff-integral-curves). $S^2$'nin enlem çemberleri dönme alanının eğrileridir. Simitte $\partial/\partial u + \alpha \, \partial/\partial v$ alanının eğrileri rasyonel $\alpha$ için kapalı, irrasyonel $\alpha$ için yoğundur (@prop:vff-kronecker). $\mathbb{R}$ üzerinde $x^2 \, d/dx$ alanının eğrileri sonlu sürede kaçar.
- $\theta(t, p)$ akışı, $p$ noktasından geçen maksimal eğriyi $t$ süresince izler (@def:vff-flow). Tanım kümesi açıktır, $\theta$ pürüzsüzdür, $\theta_s \circ \theta_t = \theta_{s + t}$ olur ve her $\theta_t$, $X$'i kendisine taşıyan bir $M_t \to M_{-t}$ difeomorfizmasıdır (@thm:vff-fundamental-flows). $S^2$'nin dönme alanının akışı $R_t$ dönmesidir.
- Bir alanın bütün eğrileri $\mathbb{R}$ üzerinde tanımlıysa alan tamdır (@def:vff-complete). Desteği kompakt olan alanlar tamdır, dolayısıyla kompakt bir manifold üzerindeki her alan tamdır (@thm:vff-compact-complete). Sonlu bir anda duran bir eğri her kompakt kümeyi terk eder (@prop:vff-escape). Tam alanlar, difeomorfizmaların tek parametreli grupları ile aynı şeydir (@prop:vff-one-parameter).
- $M$ üzerindeki $X$ ve $N$ üzerindeki $Y$ alanları, $dF_p(X_p) = Y_{F(p)}$ ise $F$ ile ilişkilidir (@def:vff-related). Bir difeomorfizma her alanı ileri iter (@def:vff-pushforward) ve ilişkili alanların eğrileri ile akışları da ilişkilidir (@prop:vff-related-flows). Stereografik harita, $S^2$'nin $z$ ekseni çevresindeki dönme alanını düzlemin $(-u^2, u^1)$ dönme alanına taşır.
- $[X, Y]f = X(Yf) - Y(Xf)$ Lie parantezi yine bir vektör alanıdır (@def:vff-lie-bracket) ve koordinatlardaki formülü @eq:vff-bracket-coordinates ile verilir. Çift doğrusal ve çarpık simetriktir, Jacobi özdeşliğini sağlar ve ilişkili alanları korur (@thm:vff-bracket-jacobi). $S^2$'nin dönme alanlarının parantezleri $[L_x, L_y] = -L_z$ ve onun devirli biçimleridir (@prop:vff-rotation-brackets).
- $X$, $Y$, $-X$ ve $-Y$ alanlarını sırayla $t$ süresince izlemek başlangıç noktasını $t^2 [X, Y] + O(t^3)$ kadar ıskalar (@prop:vff-bracket-gap). Parantez, $Y$'nin $X$ akışı boyunca türevidir (@prop:vff-lie-derivative). İki tam alanın akışları, ancak ve ancak parantezleri $0$ ise değişmelidir (@thm:vff-commuting-flows).
- $X_p \ne 0$ olan bir noktanın yakınında $X = \partial/\partial x^1$ olacak şekilde bir harita vardır (@thm:vff-flow-box). Kutupsal koordinatlar dönme alanı için böyle bir haritadır. Bir sıfırın yakınında eğriler kaynak, çukur, eyer ya da merkez olabilir (@fig:vff-singular-points).
- G3'teki regüler bir yüzey üzerindeki teğet alanlar bu bölümün vektör alanlarıdır ve G3'teki Poincaré-Hopf teoremi onların sıfırlarını sayar (@sec:vff-link-g3).
- Bilgisayarla akış dördüncü mertebeden Runge-Kutta yöntemiyle hesaplanır (@alg:vff-flow), parantez ise merkezî farklarla ve dört akışın farkıyla hesaplanır (@alg:vff-bracket).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\mathfrak{X}(M)$ | bir $M$ manifoldu üzerindeki pürüzsüz vektör alanlarının vektör uzayı | @sec:vff-fields |
| $\theta_t$ | bir vektör alanının $t$ anındaki akışı, $M_t$'den $M_{-t}$'ye bir dönüşüm | @sec:vff-flows |
| $F_*X$ | bir $X$ vektör alanının bir $F$ difeomorfizması ile ileri itmesi | @sec:vff-related |
| $[X, Y]$ | $X$ ve $Y$ vektör alanlarının Lie parantezi | @sec:vff-bracket |
