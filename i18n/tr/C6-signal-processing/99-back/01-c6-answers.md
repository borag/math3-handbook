---
title: "Testin cevapları"
source: content/C6-signal-processing/99-back/01-c6-answers.md
source_hash: "abb26ddf"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Hazır mısınız?

Bunlar, kitabın başındaki @sec:c6-are-you-ready için cevaplardır. Her cevabın ardından, parantez içinde, o beceriyi öğreten kısım ve o kısmın ana sonucunun etiketi belirtilir. Bir soruyu kaçırdıysanız o kısmı okuyun, sonra soruyu yeniden çözün.

1. $\xi \ne 0$ için $\hat f(\xi) = \int_{-1/2}^{1/2} e^{-2\pi i x \xi}\, dx = \dfrac{e^{\pi i \xi} - e^{-\pi i \xi}}{2\pi i \xi} = \dfrac{\sin \pi\xi}{\pi\xi}$ elde ederiz ve $\hat f(0) = 1$'dir. Bu, $\operatorname{sinc}(\xi)$'dir. (N8, Kısım 5.1, @ex:ftr-four.)
2. Evet. $[-1, 1] = [-\frac W2, \frac W2]$ ve noktalar $n/W$ olduğundan, bunu $W = 2$ ile örnekleme teoremi söyler. Teorem ayrıca $f(x) = \sum_n f(\frac n2) \operatorname{sinc}(2x - n)$ verir. (N8, Kısım 7.6, @thm:psum-sampling.)
3. Yalnızca $n = 0$ terimi $0$'dan farklıdır ve bu terim her $k$ için $1$'dir. Demek ki $(A_0, A_1, A_2, A_3) = (1, 1, 1, 1)$'dir. Bir darbe bütün frekansları eşit ölçüde içerir. (N8, Kısım 9.6, @thm:fagr-fft.)
4. Dönüşüm $L^2(\mathbb{R})$'de iç çarpımları korur. Demek ki integral $\int \overline{f(x)}\, g(x)\, dx$, yani $[0, \frac12]$'nin uzunluğu olan $\frac12$'dir. (N8, Kısım 6.3, @thm:plch-plancherel.)
5. Tekil değerler $4$, $1$ ve $\frac12$'dir. Koşul sayısı, en büyüğün en küçüğe bölümü olan $4 / \frac12 = 8$'dir. (A1, Kısım 13.4, @def:condition-number, ve C3, Kısım 1.4, @thm:cond-perturbation.)
6. Normal denklemler $3a + 3b = 7$ ve $3a + 5b = 10$'dur. Demek ki $b = \frac32$ ve $a = \frac56$'dır ve doğru $y = \frac56 + \frac32 t$'dir. Artıklar $\frac16$, $-\frac13$ ve $\frac16$'dır ve toplamları $0$'dır. (A1, Kısım 11.2, @def:normal-equations, ve C3, Kısım 4.6, @alg:qrl-lsq.)
7. Her farklı özdeğer için bir tane olmak üzere, en çok $3$ adımdan sonra. Kayan noktada yöntem birkaç adım daha gerektirebilir. (C1, Kısım 8.6, @cor:itm-cg-distinct, ve C3, Kısım 12.3.)
8. Toplamın varyansı $100 \cdot 4 = 400$'dür. Ortalama, toplamın $100$'e bölümüdür, dolayısıyla varyansı $400/100^2 = 0.04$ ve standart sapması $0.2$'dir. (P1, Kısım 7.5, @thm:variance-of-sum.)
9. Standart sapma $3$'tür ve $(X - 10)/3$ standart normal dağılıma sahiptir. Demek ki $\mathbb{P}(X > 16) = 1 - \Phi(2) = 0.0228$'dir. (P1, Kısım 6.3, @thm:normal-affine.)
10. Birleşim sınırı gereğince olasılık en çok $20 \cdot 0.002 = 0.04$'tür. Olayların bağımsız olması gerekmez. (P1, Kısım 1.4, @thm:union-bound.)
11. $|x|$'in $0$'daki alt gradyanları $[-1, 1]$ içindeki sayılardır. $|x| + \frac x2$'nin $0$'daki alt gradyanları $[-\frac12, \frac32]$ içindeki sayılardır. Bu aralık $0$'ı içerir, dolayısıyla $x = 0$ bir minimum noktasıdır. (C4, Kısım 2.5, @def:cvxf-subgradient, @prop:cvxf-optimality-subgradient.)
12. Bir $s \ge 0$ artık değişkeniyle kısıt $x_1 + x_2 - s = 3$ olur. Demek ki dual şudur: $u \le 1$, $u \le 2$ ve $-u \le 0$ kısıtlarıyla $3u$'yu maksimize edin. En iyi değeri $u = 1$'de $3$'tür. Birinci problemin $(3, 0)$'daki değeri $3$'tür, dolayısıyla iki değer eşittir. (C4, Kısım 5.6, @def:lpsx-dual, @thm:lpsx-duality.)
13. Bu, $1$ eşiğiyle yumuşak eşiklemedir. Demek ki cevap $3 - 1 = 2$'dir ve $3$ yerine $0.5$ konursa, $0.5 \le 1$ olduğundan, $0$'dır. (C4, Kısım 10.2, @def:prox-soft-thresholding, @prop:prox-soft-thresholding.)
14. $\dfrac{1}{z^2 - 1} = \dfrac{1}{(z - 1)(z + 1)}$ olduğundan $1$'deki rezidü $\frac{1}{1 + 1} = \frac12$'dir. $-1$'deki kutup çemberin dışındadır. Demek ki integral $2\pi i \cdot \frac12 = \pi i$'dir. (N5, Kısım 6.1 ve 6.2, @prop:res-simple-pole, @thm:res-residue-theorem.)
15. İkinci satır $x_2 = -x_3$, birinci satır $x_1 = -2x_2 = 2x_3$ verir. Demek ki sıfır uzayı $(2, -1, 1)$'in gerdiği doğrudur. (A1, Kısım 4.5, @def:null-space.)
