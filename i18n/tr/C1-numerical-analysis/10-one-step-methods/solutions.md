---
title: Çözümler
source: content/C1-numerical-analysis/10-one-step-methods/solutions.md
source_hash: "c8e302cd"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:osm-ivp
1. $y_1 = u$, $y_2 = u'$, $y_3 = u''$ ile: $y_1' = y_2$, $y_2' = y_3$, $y_3' = -y_1 y_3$ ve $y(0) = (0, 0, 1)$.
2. $f(y) = (y_2, -\sin y_1)$ ve $\lvert \sin y_1 - \sin z_1 \rvert \le \lvert y_1 - z_1 \rvert$ olduğundan $\lvert f(y) - f(z) \rvert_\infty \le \lvert y - z \rvert_\infty$ ve $L = 1$.
3. @eq:osm-growth gereğince en çok $e^{10} \cdot 10^{-8} \approx 2.2 \cdot 10^{-4}$.
:::

::: answer chk:osm-one-step
1. $\Phi(t, y; h) = f(t + \frac{1}{2} h, y + \frac{1}{2} h f(t, y))$, $f$ sürekli olduğundan $h \to 0$ iken $f(t, y)$'ye yakınsar.
2. Hata yaklaşık $C h^{3}$ olduğundan 8'e bölünür ve yaklaşık $1.25 \cdot 10^{-5}$ olur.
3. $h \Lambda = 0.01$ ile @lem:osm-discrete-gronwall gereğince: $a_{100} \le 10^{-6} (e - 1)/0.01 \approx 1.7 \cdot 10^{-4}$.
:::

::: answer chk:osm-taylor
1. $f^{[1]} = f_t + f_y f = 1 - (t - y) = 1 + y - t$, dolayısıyla $y_{n + 1} = y_n + h (t_n - y_n) + \frac{1}{2} h^{2} (1 + y_n - t_n)$.
2. $f = y$ için her $f^{[k]}$ değeri $y$'ye eşittir, dolayısıyla $\Phi = (1 + \frac{1}{2} h + \dots + h^{p - 1}/p!) \, y$ olur ve $y_{n + 1} = y_n + h \Phi$ iddiayı verir.
3. $3 a_3 = 2 a_0 a_2 + a_1^{2} = 2 a_0^{4} + a_0^{4}$, dolayısıyla $a_3 = a_0^{4}$ ve $f^{[2]}/3! = 6 y^{4}/6 = y^{4}$.
:::

::: answer chk:osm-runge-kutta
1. $c = (0, \frac{1}{2})$, $a_{21} = \frac{1}{2}$, $b = (0, 1)$: $\sum b_i = 1$ ve $\sum b_i c_i = \frac{1}{2}$.
2. Hayır. Bu Euler yöntemidir, çünkü $k_2$ ağırlığı 0 alır ve $\sum b_i c_i = 0 \ne \frac{1}{2}$.
3. $\log_2 (4.1 \cdot 10^{-6} / 2.6 \cdot 10^{-7}) = \log_2 15.8 \approx 3.98$, yani mertebe 4.
:::

::: answer chk:osm-step-control
1. $p = 4$ ile @eq:osm-half-steps gereğince: yaklaşık $3 \cdot 10^{-8} / 15 = 2 \cdot 10^{-9}$.
2. $\mathrm{err} > 1$ olduğundan adım reddedilir. Sonra $0.9 \cdot 32^{-1/5} = 0.9 \cdot 0.5 = 0.45$ bulunur. Bu sayı $0.2$ ile $5$ arasındadır, dolayısıyla $h_{\mathrm{new}} = 0.45 h$.
3. Son aşama değeri yeni $y_{n + 1}$ olur, dolayısıyla $k_7$ bir sonraki adımın $k_1$ değeridir ve kabul edilen bir adım yalnızca 6 yeni değerlendirme gerektirir.
:::

::: answer chk:osm-implicit
1. Kapalı Euler: $y_1 = 1 - 0.5 y_1$, dolayısıyla $y_1 = \frac{2}{3} = 0.667$. Yamuk: $y_1 = 1 - 0.25 (1 + y_1)$, dolayısıyla $y_1 = 0.75/1.25 = 0.6$. Çözümde $e^{-0.5} = 0.607$ olduğundan hatalar $0.060$ ve $0.0065$'tir.
2. $z \mapsto y_n - 1000 h z$ yinelemesi ancak ve ancak $1000 h < 1$ ise, yani $h < 10^{-3}$ ise yakınsar.
3. $G(z) = (I - hA) z - y_n$ afindir. Newton yöntemi $G$'yi doğrusallaştırmasıyla değiştirir, bu da burada $G$'nin kendisidir. Dolayısıyla $z^{(1)} = (I - hA)^{-1} y_n$ kesin çözümdür.
:::

::: answer chk:osm-long-time
1. $(1 + 10^{-4})^{1000} = e^{0.09995} \approx 1.105$, yani yaklaşık $\%10.5$ artış.
2. $R(z) = 1/(1 - z)$ ve $\lvert R(-ih) \rvert = 1/\sqrt{1 + h^{2}} < 1$, dolayısıyla enerji azalır.
3. $p_1 = -h$ ve $q_1 = 1 - h^{2}$, dolayısıyla $0 < h < 1$ için $p_1^{2} + q_1^{2} = 1 - h^{2} + h^{4} \ne 1$.
:::

## Alıştırmalar

::: solution exr:osm-by-hand
1. $y_1 = 1 + 0.5 (0 - 1) = 0.5$ ve $y_2 = 0.5 + 0.5 (0.5 - 0.5) = 0.5$. Çözümde $y(1) = 2/e = 0.7358$ olduğundan hata $0.236$'dır.
2. $k_1 = f(0, 1) = -1$, $k_2 = f(0.5, 0.5) = 0$, $k_3 = f(0.5, 1) = -0.5$ ve $k_4 = f(1, 0.5) = 0.5$. Dolayısıyla $y_1 = 1 + (-1 + 0 - 1 + 0.5)/6 = 0.75$ ve hata $0.0142$'dir. Bu hata, iki kat değerlendirme karşılığında Euler yönteminkinin yaklaşık on yedide biridir.
:::

::: solution exr:osm-heun-tableau
1. $c = (0, 1)$, $a_{21} = 1$, $b = (\frac{1}{2}, \frac{1}{2})$. Sonra $\sum b_i = 1$ ve $\sum b_i c_i = \frac{1}{2}$. $\sum b_i c_i^{2} = \frac{1}{3}$ koşulu sağlanmaz, çünkü toplam $\frac{1}{2}$'dir. Ayrıca $\sum b_i a_{ij} c_j = 0 \ne \frac{1}{6}$.
2. $k_2(y) = f(t + h, y + h f(t, y))$ olsun. O zaman $\lvert k_2(y) - k_2(z) \rvert \le L (\lvert y - z \rvert + h L \lvert y - z \rvert)$. Dolayısıyla $\lvert \Phi(y) - \Phi(z) \rvert \le \frac{1}{2} (L + L + h L^{2}) \lvert y - z \rvert = L (1 + \frac{1}{2} h L) \lvert y - z \rvert$.
:::

::: solution exr:osm-midpoint-lte
1. Bir adım $y_{n + 1} = (1 + h\lambda + \frac{1}{2} h^{2} \lambda^{2}) \, y_n$ verir, dolayısıyla $\tau_{n + 1} = (e^{h\lambda} - 1 - h\lambda - \frac{1}{2} h^{2} \lambda^{2}) \, y(t_n) = (\frac{1}{6} h^{3} \lambda^{3} + O(h^{4})) \, y(t_n)$.
2. Adım $h \cdot 3 (\frac{1}{2} h)^{2} = \frac{3}{4} h^{3}$ ekler, çözüm ise $h^{3}$ ekler. Dolayısıyla $\tau_{n + 1} = \frac{1}{4} h^{3}$.

Her iki hata da $O(h^{3})$'tür, tam olarak 2. mertebe için gerektiği gibi $O(h^{4})$ değildir.
:::

::: solution exr:osm-pendulum-system
$y_1 = u$ ve $y_2 = u'$ ile: $y_1' = y_2$, $y_2' = -\sin y_1$, $y(0) = (1, 0)$. Lipschitz sabiti, @sec:osm-ivp kısmının sonundaki soruların 2. sorusunda bulunan sabittir. Bir çözüm boyunca $E' = y_2 y_2' + \sin y_1 \, y_1' = -y_2 \sin y_1 + y_2 \sin y_1 = 0$.
:::

::: solution exr:osm-two-stage-order
$\sum b_i = 1$ ve $\sum b_i c_i = \frac{3}{4} \cdot \frac{2}{3} = \frac{1}{2}$, dolayısıyla mertebe en az 2'dir. 3. mertebe koşullarından $\sum b_i c_i^{2} = \frac{3}{4} \cdot \frac{4}{9} = \frac{1}{3}$ sağlanır, ama $\sum b_i a_{ij} c_j = b_2 a_{21} c_1 = 0$ sağlanmaz. Dolayısıyla mertebe 2'dir. $y' = y$ için $k_1 = y_n$, $k_2 = (1 + \frac{2}{3} h) y_n$ ve $y_{n + 1} = (1 + h + \frac{1}{2} h^{2}) y_n$ olur. Bu da $e^{h}$'nin $\frac{1}{6} h^{3}$ terimini içermez.
:::

::: solution exr:osm-two-stage-family
$c_2 = a_{21} = \alpha$ ile koşullar $b_1 + b_2 = 1$ ve $b_2 \alpha = \frac{1}{2}$'dir. Dolayısıyla $\alpha \ne 0$, $b_2 = 1/(2\alpha)$ ve $b_1 = 1 - 1/(2\alpha)$. $\alpha = 1$ için Heun yöntemini, $\alpha = \frac{1}{2}$ için orta nokta yöntemini elde ederiz. Hiçbir üye 3. mertebeye sahip değildir, çünkü $c_1 = 0$ olduğundan $\sum b_i a_{ij} c_j = b_2 a_{21} c_1 = 0$.
:::

::: solution exr:osm-taylor-two
1. $f^{[1]} = f_t + f_y f = 1 + 2 y (t + y^{2})$, dolayısıyla $y_{n + 1} = y_n + h (t_n + y_n^{2}) + \frac{1}{2} h^{2} \big( 1 + 2 y_n (t_n + y_n^{2}) \big)$.
2. $(0, 0)$ noktasından: $y_1 = 0 + 0 + 0.005 \cdot 1 = 0.005$.
3. $y(0.1) = 0.005 + 5 \cdot 10^{-7} + \dots$, dolayısıyla yerel hata yaklaşık $5 \cdot 10^{-7}$'dir ve $h^{3} = 10^{-3}$'ten çok daha küçüktür. Sınırda $y'''(\xi)/6$ çarpanı vardır ve burada $y''' = 2 y'^{2} + 2 y y''$ değeri $t = 0$'da $0$'dır ve $[0, 0.1]$ üzerinde küçüktür.
:::

::: solution exr:osm-implicit-newton
1. $z = 1 - 0.1 z^{2}$, dolayısıyla $0.1 z^{2} + z - 1 = 0$ ve $z = (\sqrt{1.4} - 1)/0.2 = 0.9160798$.
2. $G(z) = z - 1 + 0.1 z^{2}$ ve $G'(z) = 1 + 0.2 z$ ile: $z^{(1)} = 1 - 0.1/1.2 = 0.9166667$ ve $G(z^{(1)}) = 6.94 \cdot 10^{-4}$, dolayısıyla $z^{(2)} = 0.9166667 - 6.94 \cdot 10^{-4}/1.18333 = 0.9160798$. Hata $5.9 \cdot 10^{-4}$'ten $10^{-7}$'nin altına düşer, bu karesel bir hızdır. Çözümde $y(0.1) = 0.9090909$ olduğundan yöntemin yerel hatası $7.0 \cdot 10^{-3}$, Newton yinelemesinin hatasından çok daha büyüktür.
3. $\Phi(y) = f(t + h, y + h \Phi(y))$, dolayısıyla $\lvert \Phi(y) - \Phi(z) \rvert \le L \lvert y - z \rvert + h L \lvert \Phi(y) - \Phi(z) \rvert$ ve $\lvert \Phi(y) - \Phi(z) \rvert \le L \lvert y - z \rvert / (1 - hL)$.
:::

::: solution exr:osm-discrete-gronwall
Tümevarımla. $n = 0$ için iddia $a_0 \le a_0$'dır. $n$ için doğruysa, $1 + h_n \Lambda \le e^{h_n \Lambda}$ ile
$$ a_{n + 1} \le e^{h_n \Lambda} e^{\Lambda (t_n - t_0)} \Big( a_0 + \sum_{j < n} \delta_j \Big) + \delta_n \le e^{\Lambda (t_{n + 1} - t_0)} \Big( a_0 + \sum_{j \le n} \delta_j \Big) , $$
çünkü $e^{\Lambda (t_{n + 1} - t_0)} \ge 1$. Sabit bir adım ve $\delta_j = C h^{p + 1}$ için toplam $n C h^{p + 1} = (t_n - t_0) C h^{p}$ olur, dolayısıyla $a_n \le e^{\Lambda (t_n - t_0)} (a_0 + (t_n - t_0) C h^{p})$. Bu aynı $h^{p}$ mertebesidir. $(e^{x} - 1)/x \le e^{x}$ olduğundan sabit, @eq:osm-gronwall eşitsizliğindekinden biraz daha kötüdür.
:::

::: solution exr:osm-half-steps
$C = C(t_n)$ yazalım. Bir adım $y(t_n + h) - y_h = C h^{p + 1} + O(h^{p + 2})$ verir. İki yarım adım, her biri $C (h/2)^{p + 1} + O(h^{p + 2})$ olan iki yerel hata oluşturur. Birincisi ikinci yarım adım boyunca taşınır, bu da onu $1 + O(h)$ çarpanıyla değiştirir ve $C(t_n + h/2) = C + O(h)$. Dolayısıyla $y(t_n + h) - w = 2 C (h/2)^{p + 1} + O(h^{p + 2})$. Çıkaralım: $w - y_h = C h^{p + 1} (1 - 2^{-p}) + O(h^{p + 2})$. Buradan $y(t_n + h) - w = 2^{-p} C h^{p + 1} + O(h^{p + 2}) = (w - y_h)/(2^{p} - 1) + O(h^{p + 2})$ bulunur. Bu, @eq:osm-half-steps eşitliğidir; ayrıca $w + (w - y_h)/(2^{p} - 1)$ ifadesinin yerel hatasının $O(h^{p + 2})$ olduğunu da gösterir.
:::

::: solution exr:osm-arenstorf-work
Paketin bir Linux sunucusunda çalıştırılması şu sayıları verdi.

1. $20\,000$ adımlı RK4 ($80\,000$ değerlendirme) yörüngeyi ancak $0.46$ hatayla kapatır, $40\,000$ adımlı RK4 ($160\,000$ değerlendirme) ise $0.023$ hatayla. $20$ oranı $2^{4} = 16$'ya yakındır. $10^{-6}$ için hatanın bir kez daha $23\,000 \approx 12.3^{4}$ sayısına bölünmesi gerekir, yani yaklaşık $490\,000$ adım ya da $2 \cdot 10^{6}$ değerlendirme gerekir.
2. $\mathrm{tol} = 10^{-8}$ ile `DoPri`, $1.5 \cdot 10^{-4}$ hata için $2113$ değerlendirme gerektirir; $10^{-10}$ ile $3.3 \cdot 10^{-6}$ hata için $4771$, $10^{-11}$ ile $3.6 \cdot 10^{-7}$ hata için $7561$ değerlendirme gerektirir.
3. Altı basamak için uyarlamalı çift yaklaşık $7600$, sabit adımlı RK4 ise yaklaşık $2 \cdot 10^{6}$ değerlendirme gerektirir; bu, ilkinin yaklaşık 260 katıdır. Sabit adım, Ay'ın yakınından geçişler için yeterince küçük olmalıdır ve bu küçüklük her yerde kullanılır. Ayrıca burada global hatanın toleransın yaklaşık 30 000 katı olduğuna dikkat edin; @pit:osm-tolerance de bu konuda uyarır: yörünge, Ay'a yakınken küçük değişimlere duyarlıdır.
:::

::: hint exr:osm-order-three
$c = (0, \frac{1}{2}, 1)$ ile 3. mertebenin dört koşulundan, $\sum b_i c_i^{k}$ üzerindeki üç koşul $b = (\frac{1}{6}, \frac{2}{3}, \frac{1}{6})$ verir. Sonra $b_3 a_{32} c_2 = \frac{1}{6}$ koşulu $a_{32} = 2$ verir ve $c_3 = a_{31} + a_{32}$ koşulu $a_{31} = -1$ verir. Yöntem tektir. $y$'ye bağlı olmayan $f$ için, $0, \frac{1}{2}, 1$ noktalarındaki $\frac{1}{6}, \frac{2}{3}, \frac{1}{6}$ ağırlıkları Simpson kuralıdır.
:::

::: hint exr:osm-stage-barrier
$y' = y$ üzerinde, $i$ üzerinden tümevarımla $k_i = P_i(h) y_n$ olduğunu gösterin; burada $P_i$ derecesi en çok $i - 1$ olan bir polinomdur. Sonra $y_{n + 1} = P(h) y_n$ ve $\deg P \le s$ olur, ayrıca $e^{h} - P(h)$ ifadesinde $P$'nin yok edemeyeceği bir $h^{s + 1}/(s + 1)!$ terimi vardır. $s$ mertebesi için polinom $h^{s}$'ye kadar $e^{h}$ ile uyuşmalıdır.
:::

::: hint exr:osm-trapezoid-energy
Adımı $y_{n + 1} - y_n = \frac{1}{2} h A (y_n + y_{n + 1})$ biçiminde yazın ve soldan $(y_n + y_{n + 1})^{\mathsf T}$ ile çarpın (2. maddede $(y_n + y_{n + 1})^{\mathsf T} S$ ile). 3. madde için @sec:osm-long-time kısmındaki $\lvert R(-ih) \rvert$ ifadesini kullanın.
:::

::: hint exr:osm-step-formula
$C = \mathrm{err}/h^{q + 1}$ ile $C h_{\mathrm{new}}^{q + 1} = 1$ denklemini çözün. Model tam olarak geçerliyse bir sonraki $\mathrm{err}$ değeri $0.9^{q + 1}$ olur, bu $q = 4$ için $0.59$'dur. $\mathrm{err}/h \approx C h^{q}$ ile üs $1/q$ olur.
:::

::: hint exr:osm-rooted-trees
Bir ağacın ağırlığı, köşelerinin bütün etiketleri üzerinden alınan bir toplamdır. Kök $b_i$'yi taşır ve $j$ köşesinden $k$ köşesine çıkan her ayrıt $a_{jk}$'yı taşır. Bir yaprağın etiketi üzerinden toplamak $c_j$ çarpanını verir. Bkz. [@butcher1963] ve [@hairer1993, Kısım II.2]. 5 köşeli 9 ağaç vardır.
:::

::: hint exr:osm-dormand-prince
Bir bilgisayar cebir sisteminde ya da Python'da kesirleri kullanın. Makale [@dormand1980], $b$'nin sağladığı ek 5. mertebe koşullarını listeler ve katsayıların 5. mertebe yönteminin hatasını neden en aza indirdiğini açıklar.
:::
