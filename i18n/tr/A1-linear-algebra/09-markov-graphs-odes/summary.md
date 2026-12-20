---
title: Özet
source: content/A1-linear-algebra/09-markov-graphs-odes/summary.md
source_hash: "95d35226"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- Stokastik matrisin elemanları en az 0'dır ve sütunlarının toplamı 1'dir. Olasılık vektörlerini olasılık vektörlerine götürür ve $\mathbf{x}_{k+1} = P\mathbf{x}_k$ Markov zinciri, rastgele bir sürecin olasılıklarını adım adım izler.
- Her stokastik matrisin özdeğeri 1'dir ve her özdeğeri için $|\lambda| \le 1$ olur. Durağan durum, $P\mathbf{q} = \mathbf{q}$ koşulunu sağlayan bir olasılık vektörüdür.
- $P$'nin bir kuvvetinin elemanları pozitifse zincir düzenlidir. O zaman durağan durum tektir ve zincir her başlangıçtan ona yakınsar. Hata, $|\lambda_2|^k$ gibi küçülür.
- PageRank, bağlantıları $\alpha$ olasılığıyla izleyen ve aksi hâlde rastgele atlayan bir rastgele gezginin $G = \alpha M + \frac{1 - \alpha}{n}J$ matrisinin durağan durumudur. Öbür özdeğerlerinin büyüklüğü en çok $\alpha$'dır, bu yüzden kuvvet yöntemi her ağda $\alpha^k$ hızıyla yakınsar.
- Bir çizgenin $B$ geliş matrisi, ayrıtlar boyunca farkları alır. $L = D - A = B^{\mathsf T}B$ Laplace matrisi simetriktir ve pozitif yarı tanımlıdır. Formu, ayrıtlar üzerinde $\mathbf{x}^{\mathsf T}L\mathbf{x} = \sum (x_i - x_j)^2$ olur.
- $L$'nin sıfırlığı, çizgenin bağlantılı bileşen sayısıdır. İkinci en küçük özdeğer, bağlantılı bir çizgenin ne kadar sıkı bir bütün olduğunu ölçer ve özvektörünün işaretleri bir kesim önerir.
- $\mathbf{x}' = A\mathbf{x}$ sisteminin her özdeğer-özvektör çifti için $e^{\lambda t}\mathbf{v}$ çözümleri vardır. Köşegenleştirilebilir bir $A$ için her çözüm $\sum c_ie^{\lambda_it}\mathbf{v}_i$ biçimindedir ve özdeğerler faz portresini belirler: eyer, düğüm, spiral ya da merkez.
- Matris üsteli $e^{tA} = I + tA + t^2A^2/2! + \dots$ her matris için yakınsar ve $\mathbf{x}(t) = e^{tA}\mathbf{x}_0$, $\mathbf{x}(0) = \mathbf{x}_0$ koşulunu sağlayan tek çözümdür. $A = SDS^{-1}$ için $e^{tA} = Se^{tD}S^{-1}$ olur. Genel olarak $e^{A+B} \ne e^Ae^B$.
- $\mathbf{x}' = A\mathbf{x}$ sistemi, her özdeğerin gerçek kısmı negatifse kararlıdır. $\mathbf{u}_{k+1} = A\mathbf{u}_k$ yinelemesi ise her özdeğer için $|\lambda| < 1$ ise kararlıdır. Gerçek bir $2 \times 2$ sistem ancak ve ancak $\operatorname{tr} A < 0$ ve $\det A > 0$ ise kararlıdır.
- Euler yöntemi $e^{hA}$ yerine $I + hA$ kullanır. Yalnızca her $|1 + h\lambda_i| < 1$ olduğunda kararlıdır, bu yüzden katı bir sistem küçük bir adım ister.

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\mathbf{1}$ | bütün elemanları 1 olan vektör | @sec:markov-chains |
| $L$ | bir çizgenin Laplace matrisi | @sec:laplacian |
| $e^{tA}$ | bir kare matrisin üsteli, $I + A + A^2/2! + \dots$ serisinin toplamı | @sec:matrix-exponential |
