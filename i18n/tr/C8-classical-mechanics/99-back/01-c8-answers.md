---
title: "Testin cevapları"
source: content/C8-classical-mechanics/99-back/01-c8-answers.md
source_hash: "b1fa1c5d"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Hazır mısınız?

Bunlar, kitabın başındaki @sec:c8-are-you-ready kısmının cevaplarıdır. Her cevaptan sonra parantez içinde, o beceriyi öğreten N4, G4, N2, A1 ya da A2 kısmı ve ana sonucunun etiketi verilir. Bir soruyu yapamadıysanız o kısmı okuyun, sonra soruyu yeniden çözün.

1. Denge noktaları $(y, -\sin x)$'in sıfırlarıdır, yani $(0, 0)$ ve $(\pm\pi, 0)$'dır. Potansiyel $V(x) = -\cos x$'tir. $x = 0$'da bir minimumu vardır, dolayısıyla orijin bir merkezdir. $x = \pm\pi$'de doğrusallaştırmanın, satırları $(0, 1)$ ve $(1, 0)$ olan matrisinin özdeğerleri $\pm 1$'dir, dolayısıyla bu noktalar eyerdir. $E = y^2/2 - \cos x$ enerjisi eyerlerde $1$'dir, dolayısıyla onları birleştiren yörüngeler $E = 1$ düzeyindedir. $x = 0$'da hızları $|y| = 2$'dir. (N4, Kısım 11.1 ve 11.3, @cor:phpl-minimum.)
2. Karakteristik polinom $x^2 + 1$'dir ve kökleri $\pm i$'dir. Demek ki $x(t) = a\cos t + b\sin t$'dir ve başlangıç değerleri $x(t) = \cos t$ verir. Periyot $2\pi$'dir. Her $a\cos t + b\sin t$ çözümünün periyodu $2\pi$'dir, dolayısıyla periyot genliğe bağlı değildir. (N4, Kısım 2.6, @thm:lsys-order-n-basis.)
3. Matrisin satırları $(0, 1)$ ve $(-1, -1)$, izi $-1$ ve determinantı $1$'dir. Özdeğerleri $\lambda^2 + \lambda + 1$'in kökleridir, yani $(-1 \pm i\sqrt{3})/2$'dir. İkisinin de gerçek kısmı $-1/2 < 0$'dır, dolayısıyla orijin kararlı bir odaktır ve asimptotik kararlıdır. (N4, Kısım 2.4, @thm:lsys-classification ve Kısım 10.1, @def:lyap-asymptotic.)
4. Sistem, $V(x) = -x^2/2 + x^4/4$ ile $x'' = -V'(x)$'tir. Demek ki $H = y^2/2 - x^2/2 + x^4/4$ bir ilk integraldir. Kontrol: $\nabla H \cdot (y, x - x^3) = (x^3 - x) y + y (x - x^3) = 0$. (N4, Kısım 3.7, @def:exu-first-integral ve Kısım 11.3, @thm:phpl-energy.)
5. Sistem $x' = y$, $y' = -x$'tir. Başlangıç değerleri $(1, 0)$ ve $(0, 1)$ olan çözümler $(\cos t, -\sin t)$ ve $(\sin t, \cos t)$'dir. $t = 2\pi$'de ikisi de başlangıcına döner, dolayısıyla monodromi matrisi $I$ birim matrisidir ve izi $2$'dir. (N4, Kısım 5.6, @def:lvar-monodromy.)
6. $f(x) = x$ ve $h = 0.1$ ile dört eğim $s_1 = 1$, $s_2 = 1.05$, $s_3 = 1.0525$ ve $s_4 = 1.10525$'tir. Adım $x_1 = 1 + \frac{0.1}{6}(s_1 + 2s_2 + 2s_3 + s_4) = 1.105170833$ verir. Bu, $e^h$'nin derecesi 4 olan Taylor polinomu $1 + h + h^2/2 + h^3/6 + h^4/24$'tür. $e^{0.1} = 1.105170918$ olduğundan hata yaklaşık $8.5 \times 10^{-8}$'dir. (N4, Kısım 1.7, @alg:foe-rk4.)
7. $F = x^2 + y^2 - z^2$ olsun. $dF = 2(x, y, -z)$ diferansiyeli yalnızca orijinde sıfırdır ve orijin $F = 1$ üzerinde değildir. Demek ki 1 bir regüler değerdir ve $F = 1$, boyutu 2 olan gömülü bir altmanifolddur: tek kanatlı bir hiperboloit. $F = 0$ kümesi bir çift konidir. Orijin onun üzerinde bir kritik noktadır ve koni, tepe noktasının yakınında hiçbir boyutta gömülü bir altmanifold değildir. (G4, Kısım 3.5, @thm:sie-regular-level-set.)
8. $SO(3)$, $3 \times 3$ matrisler uzayının gömülü bir altmanifoldudur ve $T_I SO(3)$, çarpık simetrik matrislerin, yani $B^{\mathsf{T}} = -B$ olanların uzayıdır. Çarpık simetrik bir $3 \times 3$ matrisi köşegenin üstündeki üç elemanı belirler, dolayısıyla boyut $3$'tür. (G4, Kısım 3.5, @prop:sie-orthogonal-group.)
9. Alan, $A$'nın satırları $(1, 1)$ ve $(0, 1)$ olmak üzere $A\mathbf{x}$ doğrusal alanıdır. $N^2 = 0$ ile $A = I + N$ olduğundan $e^{tA} = e^t(I + tN)$ elde ederiz. Demek ki bütün $t$'ler için $\theta_t(x, y) = e^t (x + ty, \ y)$'dir ve alan tamdır. (G4, Kısım 5.3, @def:vff-flow ve N4, Kısım 2.2, @thm:lsys-exp-solution.)
10. Bir $f$ fonksiyonu için $X(Yf) = x \, \partial_y (y f_x) = x f_x + xy f_{xy}$ ve $Y(Xf) = y \, \partial_x (x f_y) = y f_y + xy f_{xy}$'dir. Fark $x f_x - y f_y$'dir. Demek ki $[X, Y] = x \, \partial/\partial x - y \, \partial/\partial y$'dir. (G4, Kısım 5.6, @def:vff-lie-bracket.)
11. $d(x \, dy) = dx \wedge dy$. (G4, Kısım 8.4, @def:dfm-exterior-derivative.)
12. Bir $w$ vektörü için $(i_X(dx \wedge dy))(w) = (dx \wedge dy)(\partial/\partial x, w) = dy(w)$'dir. Demek ki $i_X(dx \wedge dy) = dy$'dir. (G4, Kısım 8.1, @def:dfm-interior-product.)
13. Gradyan $(3x^2 - 3, 2y)$'dir, dolayısıyla kritik noktalar $(1, 0)$ ve $(-1, 0)$'dır. Hesse matrisi, elemanları $6x$ ve $2$ olan köşegen matristir. $(1, 0)$'da pozitif tanımlıdır, dolayısıyla $f$'nin orada, değeri $-2$ olan bir yerel minimumu vardır. $(-1, 0)$'da elemanları $-6$ ve $2$'dir, dolayısıyla bu nokta, değeri $2$ olan bir eyer noktasıdır. (N2, Kısım 7.3, @thm:second-derivative-test-rn.)
14. Karakteristik polinom $(2 - \lambda)^2 - 1$'dir ve kökleri $1$ ve $3$'tür. Özvektörler, $1$ için $(1, 1)$ ve $3$ için $(1, -1)$'dir. Spektral teoremin söylediği gibi ortogonaldirler. (A1, Kısım 12.2, @thm:spectral-real.)
15. Form $B(x, y) = x^{\mathsf{T}} M y$'dir; burada $M$'nin köşegenin üstündeki $(1, 2)$, $(2, 3)$ ve $(3, 4)$ yerlerindeki elemanları $1$, bunların köşegene göre simetriği olan yerlerdeki elemanları $-1$'dir. $M^{\mathsf{T}} = -M$ olduğundan $B(x, x) = 0$ elde ederiz, dolayısıyla $B$ alternedir. Determinantı $1$'dir, dolayısıyla rank $4$'tür ve $B$ dejenere değildir. Simplektik bir taban, $u_1, \dots, u_4$ standart tabanı cinsinden, $e_1 = u_1$, $f_1 = u_2$, $e_2 = u_3 + u_1$, $f_2 = u_4$'tür. (A2, Kısım 10.6, @thm:form-symplectic-basis.)
