---
title: Özet
source: content/A1-linear-algebra/10-orthogonality/summary.md
source_hash: "9139f6e9"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- İç çarpım simetriktir, her bileşeninde doğrusaldır ve pozitiftir. İç çarpım olarak standart iç çarpım, ağırlıklı çarpımlar ve $\int f g$ integrali verilebilir. Her iç çarpım uzunluklar, uzaklıklar ve açılar verir ve onun için Cauchy-Schwarz eşitsizliği ile üçgen eşitsizliği geçerlidir.
- Ortogonallik iç çarpıma bağlıdır. Sıfırdan farklı vektörlerden oluşan bir ortogonal küme doğrusal bağımsızdır (@thm:orthogonal-independent).
- Bir ortonormal tabanda $\mathbf{v}$ vektörünün koordinatları $\langle \mathbf{v}, \mathbf{q}_i \rangle$ iç çarpımlarıdır ve uzunluklar ile iç çarpımlar koordinatlardan standart iç çarpımla hesaplanır. Bir $Q$ matrisinin sütunları ancak ve ancak $Q^{\mathsf T}Q = I$ ise ortonormaldir.
- Ortogonal tümleyen $W^{\perp}$ bir alt uzaydır. Bir matris için $N(A) = C(A^{\mathsf T})^{\perp}$ ve $N(A^{\mathsf T}) = C(A)^{\perp}$ olur. Sonlu boyutlu bir uzayda $V = W \oplus W^{\perp}$, $\dim W + \dim W^{\perp} = \dim V$ ve $(W^{\perp})^{\perp} = W$ olur.
- $\mathbf{b}$ vektörünün $W$ üzerindeki ortogonal izdüşümü $\mathbf{p}$, $W$ içinde yer alır ve $\mathbf{b} - \mathbf{p}$ vektörü $W^{\perp}$ içinde yer alır. $W$ için bir ortonormal taban alınırsa $\mathbf{p} = \sum \langle \mathbf{b}, \mathbf{q}_i \rangle \mathbf{q}_i$ olur. $W = C(A)$ ise $\mathbf{p} = A\hat{\mathbf{x}}$ olur ve $A^{\mathsf T}A\hat{\mathbf{x}} = A^{\mathsf T}\mathbf{b}$ sağlanır.
- İzdüşüm, $W$ içinde $\mathbf{b}$'ye en yakın noktadır (@thm:best-approximation). İzdüşüm matrisi $P = A(A^{\mathsf T}A)^{-1}A^{\mathsf T}$ için $P^2 = P = P^{\mathsf T}$ olur.
- Gram-Schmidt yöntemi, doğrusal bağımsız vektörleri, aynı alt uzayları geren ortonormal vektörlere birer birer dönüştürür. Böylece sonlu boyutlu her iç çarpım uzayının bir ortonormal tabanı vardır.
- Sütunları doğrusal bağımsız olan bir matris, $Q$'nun sütunları ortonormal ve $R$ köşegeni pozitif bir üst üçgen matris olacak biçimde tek bir yolla $A = QR$ olarak yazılır.
- Bir ortogonal matris uzunlukları, iç çarpımları ve açıları korur, $Q^{-1} = Q^{\mathsf T}$ ve $\det Q = \pm 1$ sağlar. Düzlemde bir dönmedir ya da bir yansımadır.
- Bir Householder yansıması $I - 2\mathbf{v}\mathbf{v}^{\mathsf T}/\mathbf{v}^{\mathsf T}\mathbf{v}$, $\mathbf{x}$ vektörünü $\mp\lVert \mathbf{x} \rVert\mathbf{e}_1$ vektörüne gönderir. Bunlardan oluşan bir dizi, son basamaklara kadar ortogonal olan bir $Q$ ile $A = QR$ verir. $A$'nın sütunları doğrusal bağımlıya yakın olduğunda ise Gram-Schmidt ortogonallik kaybeder.

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\langle \mathbf{u}, \mathbf{v} \rangle$ | $\mathbf{u}$ ile $\mathbf{v}$ vektörlerinin iç çarpımı | @sec:inner-products |
| $W^{\perp}$ | $W$ alt uzayının ortogonal tümleyeni | @sec:complements |
| $P$ | bir alt uzay üzerindeki izdüşüm matrisi | @sec:projections |
| $Q$ | sütunları ortonormal olan bir matris | @sec:gram-schmidt |
| $R$ | $A = QR$ ayrışımındaki üst üçgen çarpan | @sec:gram-schmidt |
| $H$ | bir Householder yansıması | @sec:householder |
