---
title: Testin cevapları
source: content/N4-ordinary-differential-equations/99-back/01-n4-answers.md
source_hash: "ca8b1948"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Hazır mısınız?

Bunlar, kitabın başındaki @sec:n4-are-you-ready kısmının cevaplarıdır. Her cevaptan sonra parantez içinde, o beceriyi öğreten N1, N2, N3, A1 ya da A2 kısmının adı yazılıdır. Bir soruyu yapamadıysanız o kısmı okuyun, sonra soruyu yeniden çözün.

1. Değişkenleri ayırın: $y^{-2} \, dy = t \, dt$, buradan $-1/y = t^2/2 + C$ olur. $t = 0$ noktasında bu, $C = -1$ verir ve sonra $y = \frac{2}{2 - t^2}$ bulunur. Çözüm $(-\sqrt{2}, \sqrt{2})$ aralığında vardır ve iki uçta da $y \to \infty$ olur. (N1, Kısım 17.3.)
2. $e^{2t}$ ile çarpın: $(e^{2t} y)' = e^{3t}$. 0'dan $t$'ye integralini alınca $e^{2t} y = \frac{1}{3}(e^{3t} - 1)$ elde edilir, dolayısıyla $y = \frac{1}{3}(e^{t} - e^{-2t})$ olur. (N1, Kısım 17.4.)
3. Ortalama değer teoremine göre, $y$ ile $z$ arasındaki bir $c$ için $\sin y - \sin z = \cos c \, (y - z)$ olur ve $|\cos c| \le 1$'dir. $g(y) = y^2$ fonksiyonu $\mathbb{R}$ üzerinde Lipschitz değildir, çünkü $\frac{g(y) - g(z)}{y - z} = y + z$ sınırlı değildir. $[-R, R]$ üzerinde $|y + z| \le 2R$ olur, dolayısıyla $g$, $2R$ sabitiyle Lipschitz'tir. (N1, Kısım 17.6 ve N3, Kısım 5.5.)
4. Burada $A^2 = -I$ olduğundan $e^{tA}$ serisi çift ve tek kuvvetlere ayrılır: $e^{tA} = \cos t \, I + \sin t \, A = \begin{pmatrix} \cos t & \sin t \\ -\sin t & \cos t \end{pmatrix}$. (A1, Kısım 9.5.)
5. Karakteristik polinom $(\lambda - 1)^2 - 4$ olduğundan özdeğerler $3$ ve $-1$'dir; özvektörler ise $(1, 1)$ ve $(1, -1)$'dir. $(1, 0) = \frac{1}{2}(1, 1) + \frac{1}{2}(1, -1)$ yazın. O zaman $x(t) = \frac{1}{2} e^{3t} (1, 1) + \frac{1}{2} e^{-t} (1, -1)$ olur. (A1, Kısım 8.4 ve 9.4.)
6. $J = 2I + N$ yazın; burada $N = \begin{pmatrix} 0 & 1 \\ 0 & 0 \end{pmatrix}$'dir. $2I$ ve $N$ matrisleri değişmelidir ve $N^2 = 0$ olduğundan $e^{tJ} = e^{2t}(I + tN) = e^{2t} \begin{pmatrix} 1 & t \\ 0 & 1 \end{pmatrix}$ olur. (A2, Kısım 6.7.)
7. Evet. Matris simetriktir ve özdeğerleri $3$ ve $1$'dir; ikisi de pozitiftir. Ayrıca $(x, y) \ne (0, 0)$ için $2x^2 + 2xy + 2y^2 = x^2 + y^2 + (x + y)^2 > 0$ olur. (A1, Kısım 12.4.)
8. Jacobi matrisi $Df(x, y) = \begin{pmatrix} 1 - y & -x \\ y & -1 + x \end{pmatrix}$ olur. $(0, 0)$ noktasında $\begin{pmatrix} 1 & 0 \\ 0 & -1 \end{pmatrix}$, $(1, 1)$ noktasında $\begin{pmatrix} 0 & -1 \\ 1 & 0 \end{pmatrix}$ olur. (N2, Kısım 4.4.)
9. Gradyan $(3x^2 - 3, \, 2y)$'dir ve $(1, 0)$ ile $(-1, 0)$ noktalarında sıfırdır. Hesse matrisi $\begin{pmatrix} 6x & 0 \\ 0 & 2 \end{pmatrix}$ olur. $(1, 0)$ noktasında pozitif tanımlıdır, bu yüzden $(1, 0)$ bir yerel minimumdur. $(-1, 0)$ noktasında özdeğerleri $-6$ ve $2$'dir, bu yüzden $(-1, 0)$ bir eyer noktasıdır. (N2, Kısım 7.3 ve 7.4.)
10. Evet. $\phi(x, y) = x^2 y + y^3$ fonksiyonu için $\nabla \phi = (2xy, \, x^2 + 3y^2) = F$ olur. (N2, Kısım 12.5.)
11. Eğri birim çemberin etrafını pozitif yönde iki kez dolanır, bu yüzden orijin etrafındaki dolanım sayısı 2'dir. (N2, Kısım 12.6.)
12. Ortalama değer teoremine göre $|g(x) - g(y)| \le \frac{1}{2} |x - y|$ olur, çünkü $|g'(x)| = \frac{1}{2} |\sin x| \le \frac{1}{2}$'dir. Yani $g$, $\frac{1}{2}$ sabitiyle bir büzülme dönüşümüdür ve $\mathbb{R}$ tamdır. $2x = \cos x$ denklemi $x = g(x)$ demektir, dolayısıyla tek bir gerçek çözümü vardır ve $x_{n+1} = g(x_n)$ yinelemesi her başlangıçtan bu çözüme yakınsar. (N3, Kısım 8.1.)
13. $|x| \le R$ için terimler $\left|\frac{x^n}{n!}\right| \le \frac{R^n}{n!}$ eşitsizliğini sağlar. $\sum \frac{R^n}{n!}$ serisi oran testiyle yakınsar, dolayısıyla Weierstrass M-testi $[-R, R]$ üzerinde düzgün yakınsaklık verir. (N1, Kısım 14.5.)
14. İndisi $n + 1$ olan terimin indisi $n$ olan terime oranının mutlak değeri $\frac{x^2}{4(n + 1)^2}$'dir ve bu, her $x$ için 0'a yakınsar. Yani yakınsaklık yarıçapı sonsuzdur. $\Gamma(s + 1) = s \, \Gamma(s)$ eşitliğinden $\Gamma(5/2) = \frac{3}{2} \cdot \frac{1}{2} \cdot \Gamma(1/2) = \frac{3\sqrt{\pi}}{4}$ bulunur. (N1, Kısım 15.1 ve 12.7.)
15. $\sin(mt) \sin(nt) = \frac{1}{2}\bigl(\cos((m - n)t) - \cos((m + n)t)\bigr)$ eşitliğini kullanın. $m \ne n$ için iki kosinüsün integrali de $0$ ve $\pi$ noktalarında sıfır olan sinüslerdir, bu yüzden integral $0$ olur. $m = n$ için ilk terim $\frac{1}{2}$'dir ve integral $\frac{\pi}{2}$ olur. (N1, Kısım 12.3.)
