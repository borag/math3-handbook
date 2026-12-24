---
title: Özet
source: content/N2-multivariable-calculus/11-change-of-variables/summary.md
source_hash: "436dfb4f"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- $C^1$ sınıfından bir dönüşüm, kompakt bir kümedeki içeriği sıfır olan kümeleri içeriği sıfır olan kümelere götürür (@lem:cov-lipschitz-content-zero). Bir $A$ matrisi hacimleri $|\det A|$ ile çarpar ve $\int_{A(D)} f = |\det A| \int_D f \circ A$ olur (@thm:linear-change-volume). Bir kayma alanı korur, bir dönme de diskler üzerindeki integralleri korur.
- Difeomorfizma, açık kümeler arasında $C^1$ sınıfından, tersi de $C^1$ sınıfından olan birebir örten bir dönüşümdür (@def:diffeomorphism). Bir difeomorfizmanın $\det J_{\boldsymbol{\Phi}}$ Jacobi determinantı hiçbir noktada 0 değildir (@def:jacobian-determinant).
- Değişken değiştirme teoremi: bir difeomorfizma, kompakt ve Jordan ölçülebilir bir $D$ ve sürekli bir $f$ için $\int_{\boldsymbol{\Phi}(D)} f = \int_D (f \circ \boldsymbol{\Phi}) \, |\det J_{\boldsymbol{\Phi}}|$ olur (@thm:change-of-variables). İspat, küçük küplerin paralelkenara yakın kümelere gitmesine dayanır (@lem:cov-near-parallelogram). Dönüşüm $D$'nin sınırında birebir olmayabilir ya da determinantı 0 olabilir (@cor:cov-boundary), ama bunların hiçbiri $D$'nin içinde olamaz (@pit:cov-covering-twice).
- Kutupsal koordinatlarda $dA = r \, dr \, d\theta$ olur (@thm:polar-integral). $r$ çarpanını unutmayın (@pit:cov-forgot-r). $e^{-x^2 - y^2}$ fonksiyonunun düzlem üzerindeki integrali $\pi$'dir, dolayısıyla $\int e^{-x^2} \, dx = \sqrt\pi$ olur (@prop:gaussian-integral-polar).
- Silindirik koordinatlarda $dV = r \, dr \, d\theta \, dz$, küresel koordinatlarda $dV = \rho^2 \sin\varphi \, d\rho \, d\varphi \, d\theta$ olur (@thm:spherical-integral). $r^{-p}$ fonksiyonu düzlemin orijini yakınında ancak ve ancak $p < 2$ ise integrallenebilirdir; $\rho^{-p}$ fonksiyonu uzayın orijini yakınında ancak ve ancak $p < 3$ ise integrallenebilirdir.
- Birim yuvarın hacmi $\omega_n = \frac{2\pi}{n} \omega_{n-2}$ bağıntısını sağlar, dolayısıyla $\omega_n = \pi^{n/2} / \Gamma(\frac{n}{2} + 1)$ olur (@thm:volume-ball). En büyük değerini $n = 5$ için alır ve 0'a yakınsar. Yüksek boyutta bir küpün hacminin neredeyse tamamı köşelerinde, bir yuvarın hacminin neredeyse tamamı yüzeyinin yakınında bulunur.
- Simetrik pozitif tanımlı bir $A$ matrisi için $\int_{\mathbb{R}^n} e^{-\mathbf{x} \cdot A\mathbf{x}} \, d\mathbf{x} = \pi^{n/2} / \sqrt{\det A}$ olur (@prop:gaussian-integral-rn). Bu, $n$ boyutlu normal yoğunluğun sabitini verir. $A$ pozitif tanımlı değilse integral sonsuzdur (@pit:cov-gauss-positive).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\frac{\partial(x, y)}{\partial(u, v)}$ | $(u, v) \mapsto (x, y)$ dönüşümünün Jacobi determinantı, yani Jacobi matrisinin determinantı | @sec:cov-theorem |
| $\omega_n$ | $\mathbb{R}^n$ içindeki birim yuvarın hacmi | @sec:cov-ball |
