---
title: Testin cevapları
source: content/P8-high-dimensional-probability/99-back/01-p8-answers.md
source_hash: "e0f8e651"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Hazır mısınız?

Bunlar, kitabın başındaki @sec:p8-are-you-ready kısmının cevaplarıdır. Her cevaptan sonra parantez içinde, o beceriyi öğreten daha önceki bir kitabın kısmı yazar. Bir soruyu yapamadıysanız o kısmı okuyun, sonra soruyu yeniden çözün.

1. $A^\top A$ matrisinin satırları $(25, 20)$ ve $(20, 25)$, özdeğerleri 45 ve 5'tir. Demek ki tekil değerler $\sqrt{45}$ ve $\sqrt{5}$, operatör normu ise $\sqrt{45} \approx 6.71$ olur. Frobenius normu $\sqrt{9 + 16 + 25} = \sqrt{50} \approx 7.07$ değeridir ve bu aynı zamanda $\sqrt{45 + 5}$ değerine eşittir. (A1, Kısım 13.2 ve 13.4.)
2. Simetrik bir matrisin en büyük özdeğeri, $\langle Ax, x\rangle$ ifadesinin $x$ birim vektörleri üzerindeki en büyük değeridir. Bu vektörlerin her biri için $\langle Bx, x\rangle - \langle Ax, x\rangle = \langle (B - A)x, x\rangle \ge 0$ olur. (A1, Kısım 12.4 ve 12.6.)
3. Küre $\mathbb{R}^n$ içinde kapalı ve sınırlıdır, bu yüzden kompakttır ve tümüyle sınırlıdır. $|f|$ fonksiyonunun $S$ üzerindeki en büyük değeri $a$ olsun ve bu değer $x$ noktasında alınsın. $|x - y| \le \frac{1}{2}$ olacak şekilde bir $y \in M$ seçin. O zaman $a = |f(x)| \le |f(y)| + |f(x - y)| \le 1 + \frac{a}{2}$, dolayısıyla $a \le 2$ olur. (N3, Kısım 4.3, 4.5 ve 7.5.)
4. $\mathbb{E}[Y^2] = \int_0^\infty 2t\,\mathbb{P}(Y > t)\,dt \le \int_0^\infty 4te^{-t^2}\,dt = 2$. (N6, Kısım 7.6 ve P1, Kısım 4.8.)
5. Yarıçapı $1 - 1/n$ olan yuvarın hacmi, birim yuvarın hacminin $(1 - 1/n)^n$ katıdır. Demek ki olasılık $1 - (1 - 1/n)^n$, limiti de $1 - 1/e \approx 0.632$ olur. (N6, Kısım 11.1 ve 11.4.)
6. Hölder eşitsizliği $\frac{3}{2}$ ve 3 üsleriyle $\mathbb{E}[X^2] \le \mathbb{E}[|X|]^{2/3}\,\mathbb{E}[X^4]^{1/3}$ verir. Her iki tarafın üçüncü kuvveti iddianın kendisidir. (N6, Kısım 8.2.)
7. $K$ boşsa koşul her $x$ için yanlıştır, bu yüzden $K$ kümesinin bir noktası vardır. $x$ noktası $K$ içinde olmasaydı, bir hiperdüzlem $x$ noktasını kapalı dışbükey $K$ kümesinden kesin olarak ayırırdı. O zaman $\langle x, y\rangle > \sup_{z \in K}\langle z, y\rangle$ olacak şekilde bir $y$ bulunurdu ve bu bir çelişkidir. (N7, Kısım 4.6.)
8. Cauchy-Schwarz eşitsizliği gereğince $\sum_i |x_i| = \sum_{x_i \ne 0} 1 \cdot |x_i| \le \sqrt{s}\,|x|$ olur. Toplam, $\langle x, y\rangle$ ifadesinin $\max_i |y_i| \le 1$ koşulunu sağlayan bütün $y$ vektörleri üzerindeki en büyük değeridir. Bu değer, $x_i$ sayılarının işaretlerinden oluşan vektörde alınır. (A1, Kısım 10.1 ve N7, Kısım 3.4 ve 4.3.)
9. Turaların sayısı $S$'nin ortalaması 50, varyansı 25'tir. Chebyshev eşitsizliği $\mathbb{P}(|S - 50| \ge 20) \le 25/400 = 0.0625$ verir. Hoeffding eşitsizliği $\mathbb{P}(S - 50 \ge 20) \le e^{-2 \cdot 20^2/100} = e^{-8} \approx 0.00034$ verir. (P1, Kısım 4.6 ve 10.3.)
10. $\mathbb{E}[e^{\lambda g}] = e^{\lambda^2/2}$. Markov eşitsizliği gereğince $\mathbb{P}(g \ge t) \le e^{-\lambda t + \lambda^2/2}$ eşitsizliği $\lambda \ge 0$ için geçerlidir ve $\lambda = t$ seçimi sınırı verir. Birleşim sınırı gereğince ikinci olasılık en çok $1000\,e^{-5.3^2/2} \approx 0.0008$ olur. Bağımsızlık gerekmez. (P1, Kısım 1.4, 9.4 ve 10.3.)
11. $Ug$, kovaryans matrisi $UU^\top = I$ olan bir Gauss vektörüdür, bu yüzden dağılımı $g$'nin dağılımıdır. Kovaryans $\langle u, v\rangle$ olur. İkili bir Gauss vektörüdür, bu yüzden iki değişken ancak ve ancak $u$ ve $v$ ortogonal ise bağımsızdır. (P3, Kısım 7.5.)
12. $B_t - B_s$ normal dağılımlıdır, ortalaması 0 ve varyansı $|t - s|$ olur, bu yüzden normu $\sqrt{|t - s|}$ değeridir. Bir Brown hareketinin ayrık aralıklar üzerindeki artışları bağımsızdır ve $B_{1/2} = B_{1/2} - B_0$ olur. Demek ki cevap evettir. (P3, Kısım 13.2.)
13. $Y$, $X$'ten bağımsız ve ortalaması 0 olduğu için $\mathbb{E}[X + Y \mid X] = X$ olur. Koşullu beklenen değerler için Jensen eşitsizliği $\varphi(X) \le \mathbb{E}[\varphi(X + Y) \mid X]$ verir. Her iki tarafın ortalamasını alın. (P3, Kısım 9.3.)
14. $Z$ en çok 1 değişir. $n = 10^4$ bağımsız değişkenin fonksiyonları için Azuma ve Hoeffding eşitsizliği en çok $2e^{-400^2/(2 \cdot 10^4)} = 2e^{-8} \approx 0.0007$ verir. (P3, Kısım 10.8.)
15. Merkezî limit teoremi gereğince limit, $g$ standart normal bir değişken olmak üzere $\mathbb{E}[f(g)]$ değeridir. $f(x) = x^2$ için değer her $n$ için $\mathbb{E}[S_n^2]/n = 1$ olur ve $\mathbb{E}[g^2] = 1$ eşitliği de geçerlidir. Dağılımda yakınsama yalnızca sınırlı sürekli fonksiyonlardan söz eder. Başka fonksiyonlar için düzgün integrallenebilirlik gerekir ve bu burada sağlanır, çünkü $\mathbb{E}[S_n^4]/n^2 \le 3$ olur. (P3, Kısım 2.4, 5.2 ve 6.7.)
