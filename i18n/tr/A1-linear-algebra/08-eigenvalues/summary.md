---
title: Özet
source: content/A1-linear-algebra/08-eigenvalues/summary.md
source_hash: "5555b7b0"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- Bir kare $A$ matrisinin özvektörü, $A\mathbf{v} = \lambda\mathbf{v}$ olan sıfırdan farklı bir $\mathbf{v}$ vektörüdür. $\lambda$ sayısı onun özdeğeridir. Bir özvektörün doğrusu üzerinde $A$, $\lambda$ ile çarpma gibi etki eder.
- $\lambda$ sayısı, ancak ve ancak $\lambda I - A$ tekil olduğunda, yani $p_A(\lambda) = \det(\lambda I - A) = 0$ olduğunda bir özdeğerdir. Karakteristik polinom $p_A$, $n$ dereceli ve baş katsayısı 1 olan bir polinomdur. Sonraki katsayısı $-\operatorname{tr} A$, sabit terimi $(-1)^n \det A$'dır.
- $2 \times 2$ bir matris için $p_A(\lambda) = \lambda^2 - (\operatorname{tr} A)\lambda + \det A$. Üçgen bir matrisin özdeğerleri köşegen elemanlarıdır.
- $E_\lambda = N(A - \lambda I)$ özuzayı bir alt uzaydır. Farklı özdeğerlere ait özvektörler doğrusal bağımsızdır ve farklı özuzayların tabanları birleşerek bağımsız bir liste oluşturur.
- Bir matris, ancak ve ancak özvektörlerden oluşan bir tabanı varsa köşegenleştirilebilirdir, $A = PDP^{-1}$. $P$'nin sütunları özvektörlerdir ve $D$'nin köşegeni bunların özdeğerlerini taşır. $n$ farklı özdeğeri olan bir matris köşegenleştirilebilirdir.
- $\dim E_\lambda$ geometrik katlılığı, $\lambda$'nın $p_A$'nın kökü olarak cebirsel katlılığından büyük olamaz. $p_A$ gerçek doğrusal çarpanlara ayrıldığında, $A$ ancak ve ancak her özdeğer için iki katlılık eşitse köşegenleştirilebilirdir.
- Benzer matrisler olan $A$ ve $P^{-1}AP$ aynı karakteristik polinoma sahiptir. Dolayısıyla özdeğerleri, izleri ve determinantları da aynıdır.
- $\mathbb{C}$ üzerinde her $n \times n$ matrisin katlılıklarıyla sayıldığında $n$ özdeğeri vardır. Bunların toplamı $\operatorname{tr} A$, çarpımı $\det A$'dır. Gerçek bir matrisin gerçek olmayan özdeğerleri eşlenik çiftler hâlinde gelir. Özdeğerleri $a \pm bi$ olan gerçek bir $2 \times 2$ matris, uygun bir tabanda dönme ve ölçekleme matrisidir.
- Köşegenleştirilebilir bir matrisin kuvvetleri $A^k = PD^kP^{-1}$ olur. Bu yüzden $\mathbf{u}_{k+1} = A\mathbf{u}_k$ denkleminin çözümü $\sum c_i\lambda_i^k\mathbf{v}_i$ olur. Bu, Fibonacci sayıları için Binet formülünü verir.
- Kuvvet yöntemi $A$ ile tekrar tekrar çarpar ve büyüklüğü en fazla olan özdeğeri bulur. Hata $|\lambda_2/\lambda_1|^k$ gibi küçülür. $\sigma$ kaydırmalı ters yineleme, $\sigma$'ya en yakın özdeğeri bulur.

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $p_A(\lambda)$ | karakteristik polinom $\det(\lambda I - A)$ | @sec:characteristic-polynomial |
| $\operatorname{tr} A$ | $A$'nın izi, köşegen elemanlarının toplamı | @sec:characteristic-polynomial |
| $E_\lambda$ | $\lambda$ özdeğeri için özuzay $N(A - \lambda I)$ | @sec:eigenspaces |
| $\operatorname{diag}(d_1, \dots, d_n)$ | köşegen elemanları $d_1, \dots, d_n$ olan köşegen matris | @sec:diagonalization |
| $R(\mathbf{x})$ | Rayleigh bölümü $\mathbf{x} \cdot A\mathbf{x} / \mathbf{x} \cdot \mathbf{x}$ | @sec:power-method |
