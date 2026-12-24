---
title: Özet
source: content/N2-multivariable-calculus/06-higher-derivatives/summary.md
source_hash: "5907a158"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- $f$ fonksiyonunun $\mathbf{a}$ noktasındaki ikinci kısmi türevleri Hesse matrisi $H_f(\mathbf{a})$'yı oluşturur. Bu matris, gradyanın Jacobi matrisidir (@def:hessian).
- $f_{xy}$ ve $f_{yx}$ karışık kısmi türevleri bir noktanın yakınında varsa ve o noktada sürekliyse, orada eşittir (@thm:schwarz). İspat, $S(h, k)$ çift farkını iki biçimde yazar. Böylece $C^2$ sınıfından bir fonksiyonun Hesse matrisi simetriktir (@prop:hessian-symmetric). Süreklilik olmadan karışık kısmi türevler farklı olabilir (@ex:hder-peano-counterexample).
- Bir fonksiyonun $k$ mertebesine kadar bütün kısmi türevleri varsa ve sürekliyse, fonksiyon $C^k$ sınıfındandır (@def:class-ck-rn). Bu tür fonksiyonların toplamları, çarpımları, oranları ve bileşkeleri $C^k$ sınıfındandır ve bunlar için kısmi türevlerin sırası önemli değildir.
- Bir doğru parçası boyunca $\varphi(t) = f(\mathbf{a} + t\mathbf{h})$ için $\varphi'' = \mathbf{h}^{\mathsf T} H_f \mathbf{h}$ olur ve $\varphi$ için N1'deki Taylor formülü, $\mathbb{R}^n$ içinde ikinci mertebeden Taylor formülünü verir: $f(\mathbf{a} + \mathbf{h}) = f(\mathbf{a}) + \nabla f(\mathbf{a}) \cdot \mathbf{h} + \tfrac12 \mathbf{h}^{\mathsf T} H_f(\mathbf{a}) \mathbf{h} + o(\lVert \mathbf{h} \rVert^2)$ (@thm:taylor-second-order-rn).
- Çoklu indislerle $k$ mertebesinden Taylor formülü şöyle yazılır: $f(\mathbf{a} + \mathbf{h}) = \sum_{|\alpha| \le k} \partial^\alpha f(\mathbf{a}) \, \mathbf{h}^\alpha / \alpha! + o(\lVert \mathbf{h} \rVert^k)$. Bu, tek değişkenli formüldür; yalnızca $k$ yerine $\alpha$ gelir (@thm:taylor-higher-order-rn).
- $\Delta f$ Laplace operatörü, Hesse matrisinin izidir ve harmonik fonksiyon için $\Delta f = 0$ olur (@def:laplacian, @def:harmonic). Beş nokta formülü $\Delta u$ değerini $h^2$ mertebesinde bir hatayla yaklaşık olarak verir (@prop:hder-five-point). $\Delta u > 0$ olan bir fonksiyonun yerel maksimumu yoktur (@prop:hder-no-interior-max). Sınırlı bir küme üzerindeki harmonik fonksiyon maksimumunu sınırda alır.

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $H_f(\mathbf{a})$ | $f$ fonksiyonunun $\mathbf{a}$ noktasındaki Hesse matrisi | @sec:hder-hessian |
| $\partial^\alpha$ | $\alpha$ çoklu indisine karşılık gelen kısmi türev | @sec:hder-multi-index |
| $\Delta$ | bir fonksiyonun Laplace operatörü, Hesse matrisinin izi | @sec:hder-laplacian |
