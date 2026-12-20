---
title: Özet
source: content/A1-linear-algebra/01-vectors/summary.md
source_hash: "577b231a"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- $\mathbb{R}^n$ içindeki bir vektör, $n$ gerçek sayıdan oluşan bir listedir. $\mathbb{R}^2$ ve $\mathbb{R}^3$ içinde aynı zamanda bir oktur ve iki bakış da aynı toplamları ve katları verir.
- Vektörler eleman eleman toplanır ve sayılarla çarpılır. İki okun toplamı, onların paralelkenarının köşegenidir ve @prop:vector-arithmetic içindeki sekiz kural, sayıların kurallarından çıkar.
- Doğrusal bileşim, vektörlerin katlarının toplamıdır. Bir vektörün germesi bir doğrudur, iki vektörün germesi bir düzlem ya da bir doğrudur ve $\mathbb{R}^3$ içindeki üç vektör bütün uzayı ya da daha azını gerer.
- Açılıştaki robot, 3 kez $\mathbf{u}$ ve 2 kez $\mathbf{v}$ hareketiyle $(8, 9)$ noktasına ulaşır, hareketlerin parçalarıyla da düzlemin her noktasına ulaşır.
- İç çarpım $\mathbf{u} \cdot \mathbf{v} = u_1 v_1 + \dots + u_n v_n$, $\lVert \mathbf{v} \rVert = \sqrt{\mathbf{v} \cdot \mathbf{v}}$ uzunluğunu, $\mathbf{u} \cdot \mathbf{v} = \lVert \mathbf{u} \rVert \, \lVert \mathbf{v} \rVert \cos\theta$ yoluyla açıyı ve dik açılar için $\mathbf{u} \cdot \mathbf{v} = 0$ testini verir.
- Cauchy-Schwarz eşitsizliği $|\mathbf{u} \cdot \mathbf{v}| \leq \lVert \mathbf{u} \rVert \, \lVert \mathbf{v} \rVert$ her $\mathbb{R}^n$ içinde geçerlidir ve eşitlik ancak ve ancak bir vektör ötekinin katı olduğunda sağlanır. Üçgen eşitsizliğini verir ve açı formülünü $\mathbb{R}^n$ içinde bir tanım hâline getirir.
- Bir doğru $\mathbf{p} + t\mathbf{d}$ biçimindedir. $\mathbb{R}^3$ içindeki bir düzlem $\mathbf{n} \cdot \mathbf{x} = \mathbf{n} \cdot \mathbf{p}$ biçimindedir, bir nokta ve bir normal vektör ile belirlenir ve bir noktanın düzleme uzaklığı, normal üzerindeki bir gölgedir.
- $\mathbb{R}^3$ içindeki vektörel çarpım $\mathbf{u} \times \mathbf{v}$, $\mathbf{u}$ ve $\mathbf{v}$ vektörlerine ortogonaldir ve uzunluğu onların paralelkenarının alanıdır. Karma çarpım $\mathbf{u} \cdot (\mathbf{v} \times \mathbf{w})$ işaretli bir hacimdir.
- Vektörel çarpım dışındaki her şey her $n$ için $\mathbb{R}^n$ içinde işler ve orada ispatlar resimlerin yerini alır.

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\mathbf{v}$ | kalın harfle yazılan bir vektör | @sec:arrows-and-lists |
| $\mathbb{R}^n$ | $n$ gerçek elemanlı vektörler | @sec:arrows-and-lists |
| $\mathbf{0}$ | sıfır vektörü | @sec:sums-and-multiples |
| $\operatorname{span}(\mathbf{v}_1, \dots, \mathbf{v}_k)$ | bir vektör listesinin germesi | @sec:linear-combinations |
| $\mathbf{e}_i$ | $i$. elemanı 1 olan standart birim vektör | @sec:linear-combinations |
| $\mathbf{u} \cdot \mathbf{v}$ | iç çarpım | @sec:dot-length-angle |
| $\lVert \mathbf{v} \rVert$ | bir vektörün uzunluğu | @sec:dot-length-angle |
| $\mathbf{u} \times \mathbf{v}$ | $\mathbb{R}^3$ içindeki vektörel çarpım | @sec:cross-product |
