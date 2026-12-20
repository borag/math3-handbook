---
title: Testin cevapları
source: content/G3-curves-and-surfaces/99-back/01-g3-answers.md
source_hash: "6e092a58"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Hazır mısınız?

Bunlar, kitabın başındaki @sec:g3-are-you-ready testinin cevaplarıdır. Her cevabın ardından parantez içinde, o beceriyi öğreten N2, A1 ya da A2 kısmı yazılıdır. Bir soruyu yanlış yaptıysanız o kısmı okuyun, sonra soruyu yeniden çözün.

1. Hız vektörü $\boldsymbol{\gamma}'(t) = (e^t(\cos t - \sin t), e^t(\sin t + \cos t), e^t)$ olur. İlk iki bileşenin kareleri toplamı $2e^{2t}$ eder, bu yüzden $\lVert \boldsymbol{\gamma}'(t) \rVert^2 = 3e^{2t}$ ve hız $\sqrt{3}\, e^t$ olur. Uzunluk $\int_0^1 \sqrt{3}\, e^t \, dt = \sqrt{3}(e - 1)$ bulunur. (N2, Kısım 3.2.)
2. Hız $\lVert (-\sin t, \cos t, 1) \rVert = \sqrt{2}$ olur, bu yüzden $s = \sqrt{2}\, t$ ve $\boldsymbol{\beta}(s) = (\cos(s/\sqrt{2}), \sin(s/\sqrt{2}), s/\sqrt{2})$ bulunur. Sonra $\boldsymbol{\beta}''(s) = -\tfrac{1}{2}(\cos(s/\sqrt{2}), \sin(s/\sqrt{2}), 0)$ olur, yani $\kappa = 1/2$ ve $\mathbf{N} = -(\cos(s/\sqrt{2}), \sin(s/\sqrt{2}), 0)$ bulunur. Binormal vektör $\mathbf{B} = \mathbf{T} \times \mathbf{N} = \tfrac{1}{\sqrt{2}}(\sin(s/\sqrt{2}), -\cos(s/\sqrt{2}), 1)$ olur ve $\mathbf{B}' = \tfrac{1}{2}(\cos(s/\sqrt{2}), \sin(s/\sqrt{2}), 0) = -\tfrac{1}{2}\mathbf{N}$ bulunur. N2'nin işaret kuralıyla $\mathbf{B}' = -\tau\mathbf{N}$ olduğundan $\tau = 1/2$ olur. (N2, Kısım 3.3 ile 3.5 arası.)
3. $\mathbf{T}' = \kappa\mathbf{N}$, $\mathbf{N}' = -\kappa\mathbf{T} + \tau\mathbf{B}$ ve $\mathbf{B}' = -\tau\mathbf{N}$ olur. Üçüncü denklem, $\mathbf{B}'$ vektörünün $\mathbf{N}$ vektörünün bir katı olduğunu söyler. Bunu çatıdan görmek için $\mathbf{B} \cdot \mathbf{B} = 1$ eşitliğinin türevini alın ve $\mathbf{B}' \cdot \mathbf{B} = 0$ bulun. Sonra $\mathbf{B} \cdot \mathbf{T} = 0$ eşitliğinin türevini alın ve $\mathbf{B}' \cdot \mathbf{T} = -\mathbf{B} \cdot \kappa\mathbf{N} = 0$ bulun. Böylece $\mathbf{B}'$ vektörünün $\mathbf{T}$ ya da $\mathbf{B}$ doğrultusunda bir bileşeni yoktur. (N2, Kısım 3.5.)
4. $(1, 1)$ noktasında $h_x = 2x = 2$ ve $h_y = -2y = -2$ olur, ayrıca $h(1, 1) = 0$ bulunur. Teğet düzlem $z = 2(x - 1) - 2(y - 1)$ ya da $2x - 2y - z = 0$ olur. (N2, Kısım 4.6.)
5. $\nabla f = (2x, 2y, -2z)$ yalnızca orijinde $\mathbf{0}$ olur ve $f(\mathbf{0}) = -1 \ne 0$ bulunur. Bu yüzden seviye kümesinin her noktası regüler bir noktadır ve 0 regüler bir değerdir. $(1, 0, 0)$ noktasındaki teğet uzay, $df$ dönüşümünün çekirdeğidir. Bu çekirdek, $\nabla f(1, 0, 0) = (2, 0, 0)$ vektörüne ortogonal vektörlerden oluşur, yani $\{(0, b, c)\}$ düzlemidir. (N2, Kısım 8.6.)
6. $\nabla f = (2x + 3y, 3x + 2y)$ yalnızca orijinde $\mathbf{0}$ olur. Hesse matrisi $\begin{bmatrix} 2 & 3 \\ 3 & 2 \end{bmatrix}$ ve determinantı $4 - 9 = -5 < 0$ olduğundan orijin bir eyer noktasıdır. (N2, Kısım 7.3 ve 7.4.)
7. $\mathbf{x}_u = (1, 0, v)$ ve $\mathbf{x}_v = (0, 1, u)$ olur, bu yüzden $\mathbf{x}_u \times \mathbf{x}_v = (-v, -u, 1)$ bulunur. $(u, v) = (1, 2)$ noktasında bu vektör $(-2, -1, 1)$ olur, uzunluğu $\sqrt{6}$'dır ve birim normal vektör $(-2, -1, 1)/\sqrt{6}$ olur. (N2, Kısım 14.2.)
8. $\lVert \mathbf{x}_\varphi \times \mathbf{x}_\theta \rVert = \sin\varphi$ olur. $z = \cos\varphi \ge 1/2$ koşulu $0 \le \varphi \le \pi/3$ demektir. Alan $\int_0^{2\pi} \int_0^{\pi/3} \sin\varphi \, d\varphi \, d\theta = 2\pi(1 - \cos(\pi/3)) = \pi$ bulunur. (N2, Kısım 14.3.)
9. Alan $\tfrac{1}{2}\oint (x \, dy - y \, dx) = \tfrac{1}{2}\int_0^{2\pi} (ab\cos^2 t + ab\sin^2 t) \, dt = \pi ab$ olur. (N2, Kısım 13.5.)
10. Dolanım sayısı $\frac{1}{2\pi}\oint \frac{x \, dy - y \, dx}{x^2 + y^2} = \frac{1}{2\pi}\int_0^{2\pi} 2 \, dt = 2$ olur: eğri orijinin etrafında iki kez döner. (N2, Kısım 12.6.)
11. $\mathbf{u} \times \mathbf{v} = (6, -3, 1)$ olur, bu yüzden sol taraf $36 + 9 + 1 = 46$ eder. Sağ taraf $5 \cdot 10 - 2^2 = 46$ eder. Sol taraf, $\mathbf{u}$ ve $\mathbf{v}$ vektörlerinin kurduğu paralelkenarın alanının karesidir. (A1, Kısım 1.6.)
12. $Q = \begin{bmatrix} \cos\theta & -\sin\theta & 0 \\ \sin\theta & \cos\theta & 0 \\ 0 & 0 & 1 \end{bmatrix}$ olur. Sütunları birim vektörlerdir ve birbirine ortogonaldir, bu yüzden $Q^{\mathsf{T}} Q = I$ olur ve $\det Q = \cos^2\theta + \sin^2\theta = 1$ bulunur. $z = 0$ düzlemine göre yansıma olan $\operatorname{diag}(1, 1, -1)$ matrisi ortogonaldir ve determinantı $-1$'dir. (A1, Kısım 10.6.)
13. Karakteristik polinom $(2 - \lambda)^2 - 1$ olur ve kökleri 3 ile 1'dir. Birim özvektörler, 3 için $(1, 1)/\sqrt{2}$ ve 1 için $(1, -1)/\sqrt{2}$ olur. Bunlar, spektral teoremin söylediği gibi birbirine ortogonaldir. (A1, Kısım 12.1 ve 12.2.)
14. $\lambda \langle \mathbf{v}, \mathbf{w} \rangle = \langle T\mathbf{v}, \mathbf{w} \rangle = \langle \mathbf{v}, T\mathbf{w} \rangle = \mu \langle \mathbf{v}, \mathbf{w} \rangle$ olur, bu yüzden $(\lambda - \mu)\langle \mathbf{v}, \mathbf{w} \rangle = 0$ bulunur ve $\lambda \ne \mu$ olduğundan $\langle \mathbf{v}, \mathbf{w} \rangle = 0$ olur. (A2, Kısım 8.6; A1, Kısım 12.1.)
15. $q$ formunun matrisi $\begin{bmatrix} 1 & 2 \\ 2 & 1 \end{bmatrix}$ olur ve özdeğerleri 3 ile $-1$'dir. Bu yüzden imzada bir pozitif ve bir negatif işaret vardır ve $q$ pozitif tanımlı değildir: $q(1, -1) = -2$. (A2, Kısım 10.4; A1, Kısım 12.4.)
