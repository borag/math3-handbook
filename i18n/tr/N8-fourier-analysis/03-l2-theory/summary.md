---
title: "Özet"
source: content/N8-fourier-analysis/03-l2-theory/summary.md
source_hash: "1919a4de"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- $\lVert f \rVert_2^2 = \sum_n |\hat f(n)|^2$ Parseval özdeşliği $f$'nin enerjisini harmonikleri arasında böler (@eq:ltwo-parseval). Üçgen dalga ve eğimi $\zeta(2) = \frac{\pi^2}{6}$ (@eq:ltwo-slope), $\theta^2$ ise $\zeta(4) = \frac{\pi^4}{90}$ verir (@cor:ltwo-zeta-four).
- Bir $f \in L^2(\mathbb{T})$'nin Fejér ortalamaları $L^2$'de $f$'ye yakınsar, dolayısıyla trigonometrik sistem Stone-Weierstrass teoremi olmadan da tamdır ve $L^2$'de $S_N f \to f$ olur (@thm:ltwo-parseval-fejer, @prop:ltwo-polarized).
- Her karesi toplanabilir dizi, tek bir $f \in L^2(\mathbb{T})$'nin katsayı dizisidir ve $f \mapsto \hat f$, $\ell^2(\mathbb{Z})$ üzerine üniter bir dönüşümdür (@thm:ltwo-riesz-fischer).
- $H^s(\mathbb{T})$ Sobolev uzayı $(1 + n^2)^s$ ağırlıklarıyla tanımlanır (@def:ltwo-sobolev). $s$ tam sayı ise bu uzay, $L^2$ içinde $s$ tane türevi olan fonksiyonlardan oluşur (@prop:ltwo-sobolev-derivatives); $s > \frac12$ ise fonksiyonlarının serileri mutlak yakınsaktır (@thm:ltwo-sobolev-embedding). Kare dalga ancak ve ancak $s < \frac12$ ise, üçgen dalga ancak ve ancak $s < \frac32$ ise $H^s$ içindedir.
- $\alpha > \frac12$ mertebesinden Hölder sürekli bir fonksiyonun Fourier serisi mutlak yakınsaktır (@thm:ltwo-bernstein). Wiener lemması gereğince $\sum |\hat f(n)| < \infty$ ise ve $f$'nin sıfırı yoksa $1/f$ de aynı özelliği taşır.
- Çember üzerindeki bir karmaşık ölçünün, onu belirleyen (@prop:ltwo-measure-unique) sınırlı Fourier-Stieltjes katsayıları vardır (@def:ltwo-fourier-stieltjes). Bir dizi, ancak ve ancak sonlu bir pozitif ölçünün katsayı dizisi ise (@thm:ltwo-herglotz) pozitif tanımlıdır (@def:ltwo-positive-definite).
- Bernoulli polinomlarının Fourier serileri bütün $\zeta(2k)$ değerlerini Bernoulli sayıları yoluyla verir (@prop:ltwo-bernoulli): $\zeta(2) = 1.6449341$ ve $\zeta(4) = 1.0823232$ (@alg:ltwo-zeta).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\mathcal{T}_N$ | derecesi en çok $N$ olan trigonometrik polinomlar | @sec:ltwo-completeness |
| $\ell^p$ | $\lvert c_n \rvert^p$'lerin toplamı sonlu olan iki yönlü karmaşık diziler; burada $p = 2$ için $\ell^2(\mathbb{Z})$ olarak kullanılır | @sec:ltwo-riesz-fischer |
| $H^s(\mathbb{T})$ | çember üzerinde $s$ mertebesinden Sobolev uzayı | @sec:ltwo-sobolev |
| $\lVert f \rVert_{H^s}$ | $H^s$ normu, $(1 + n^2)^s \lvert \hat f(n) \rvert^2$ terimlerinin toplamının karekökü | @sec:ltwo-sobolev |
| $\hat\mu(n)$ | bir $\mu$ ölçüsünün $n$'inci Fourier-Stieltjes katsayısı | @sec:ltwo-measures |
