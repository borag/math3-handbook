---
title: Özet
source: content/N2-multivariable-calculus/01-rn/summary.md
source_hash: "d8cfe0ef"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- $\mathbb{R}^n$ uzayının bir noktası, gerçek sayılardan oluşan $(x_1, \dots, x_n)$ listesidir. Noktaları toplar ve sayılarla çarparız. Bunu koordinat koordinat, vektörler gibi yaparız ve her nokta $x_1 \mathbf{e}_1 + \dots + x_n \mathbf{e}_n$ biçimindedir.
- Öklid normu $\lVert \mathbf{x} \rVert = \sqrt{x_1^2 + \dots + x_n^2}$, bir vektörün uzunluğudur. Cauchy-Schwarz eşitsizliği $|\mathbf{x} \cdot \mathbf{y}| \le \lVert \mathbf{x} \rVert \lVert \mathbf{y} \rVert$ üçgen eşitsizliğini verir (@prop:rn-cauchy-schwarz-sums).
- $d(\mathbf{x}, \mathbf{y}) = \lVert \mathbf{x} - \mathbf{y} \rVert$ uzaklığı iki farklı nokta için pozitiftir, simetriktir ve üçgen eşitsizliğine uyar (@prop:rn-distance-rules). Her koordinat farkı en çok uzaklık kadardır.
- Norm, uzunluğun üç kuralına uyan bir fonksiyondur. Maksimum normu $\lVert \mathbf{x} \rVert_\infty$ ve 1-normu $\lVert \mathbf{x} \rVert_1$ birer normdur ve $\lVert \mathbf{x} \rVert_\infty \le \lVert \mathbf{x} \rVert \le \lVert \mathbf{x} \rVert_1 \le n \lVert \mathbf{x} \rVert_\infty$ olur (@prop:rn-norm-inequalities).
- $\mathbb{R}^n$ üzerindeki herhangi iki norm denktir (@thm:norms-equivalent). Bu yüzden sonraki bölümdeki limitler, açık kümeler ve süreklilik normdan bağımsızdır. Fonksiyon uzaylarında bu yanlıştır.
- Operatör normu $\lVert T \rVert$, bir doğrusal dönüşümün en büyük uzatma oranı olan $\lVert T\mathbf{x} \rVert / \lVert \mathbf{x} \rVert$ değeridir. En çok Frobenius normu kadardır ve en büyük tekil değere eşittir. $\lVert ST \rVert \le \lVert S \rVert \lVert T \rVert$ eşitsizliğine uyar (@prop:rn-operator-norm-rules).
- $\mathbb{R}^n$ üzerindeki her $T$ doğrusal dönüşümü $\lVert T\mathbf{x} - T\mathbf{y} \rVert \le \lVert T \rVert \lVert \mathbf{x} - \mathbf{y} \rVert$ eşitsizliğini sağlar, dolayısıyla süreklidir (@prop:linear-maps-continuous).
- $\mathbf{a} \ne \mathbf{0}$ olmak üzere bir $\mathbf{a} \cdot \mathbf{x} = b$ hiperdüzleminin boyutu $n - 1$, normal vektörü $\mathbf{a}$'dır. Bir $\mathbf{q}$ noktasının ona uzaklığı $|\mathbf{a} \cdot \mathbf{q} - b| / \lVert \mathbf{a} \rVert$ değeridir (@prop:rn-distance-hyperplane).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\mathbb{R}^n$ | $n$ gerçek sayıdan oluşan listelerin uzayı | @sec:rn-points |
| $\mathbf{e}_i$ | $\mathbb{R}^n$ uzayının $i$. standart taban vektörü | @sec:rn-points |
| $\lVert \mathbf{x} \rVert$ | bir vektörün Öklid normu, yani uzunluğu | @sec:rn-norm |
| $d(\mathbf{x}, \mathbf{y})$ | $\mathbb{R}^n$ uzayının iki noktası arasındaki Öklid uzaklığı, yani farklarının normu | @sec:rn-norm |
| $\lVert \mathbf{x} \rVert_\infty$ | bir vektörün maksimum normu, yani koordinatların mutlak değerlerinin en büyüğü | @sec:rn-other-norms |
| $\lVert \mathbf{x} \rVert_1$ | bir vektörün 1-normu, yani koordinatların mutlak değerlerinin toplamı | @sec:rn-other-norms |
| $\lVert T \rVert$ | bir doğrusal dönüşümün operatör normu, yani en büyük uzatma oranı | @sec:rn-linear-maps |
