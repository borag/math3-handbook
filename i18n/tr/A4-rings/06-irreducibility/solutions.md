---
title: Çözümler
source: content/A4-rings/06-irreducibility/solutions.md
source_hash: "a0481cef"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:irrt-small-degree
1. Adaylar $\pm 1$ ve $\pm 3$'tür ve $f(-1) = -1 - 2 + 3 = 0$ olur. Yani $x^3 + 2x + 3 = (x + 1)(x^2 - x + 3)$ ifadesi $\mathbb{Q}$ üzerinde indirgenebilirdir ve aynı çarpanlara ayırma $\mathbb{F}_5$ üzerinde de geçerlidir.
2. Monik bir ikinci dereceden polinom, kökü yoksa indirgenemezdir. $\mathbb{F}_3$ üzerinde bunlar $x^2 + 1$, $x^2 + x + 2$ ve $x^2 + 2x + 2$'dir.
3. Rasyonel bir kök, 2'yi bölen bir tam sayı olurdu ve $(\pm 1)^4 + 2$ ile $(\pm 2)^4 + 2$ sayıları 0 değildir. Kök testi 4. derece için hiçbir şey ispatlamaz, çünkü $x^4 + 2$ ikinci dereceden iki polinomun çarpımı olabilir. Öyle değildir, çünkü 2 asalında bir Eisenstein polinomudur (@sec:irrt-eisenstein).
4. $\mathbb{F}_2$ üzerinde: $x^3 + 1 = (x + 1)(x^2 + x + 1)$ ve ikinci dereceden polinomun kökü yoktur. $\mathbb{F}_3$ üzerinde: Frobenius dönüşümü gereğince $x^3 + 1 = (x + 1)^3$ olur.
:::

::: answer chk:irrt-mod-p
1. $2$ modülünde: $\overline{f} = x + 1$. $3$ modülünde: $\overline{f} = x^2$. $5$ modülünde: $\overline{f} = x^3 + 4x^2 + 2x + 4$. Derece yalnızca $5$ modülünde korunur, çünkü 2 ve 3, 6'yı böler.
2. $2$ modülünde polinom $x^3 + x^2 + 1$ olur ve 0'da ve 1'de 1 değerini alır. Yani kökü yoktur ve $\mathbb{F}_2$ üzerinde indirgenemezdir (@thm:irrt-degree-three). Asıl polinom monik olduğundan @thm:irrt-mod-p uygulanır.
3. Evet. Birinci asal yalnızca 3. dereceden bir çarpana izin verir, ikinci asal yalnızca 1 ve 5. derecelere izin verir. 1 ile 5 arasındaki hiçbir derece iki kümede birden yoktur.
4. 2 asalı baş katsayı 2'yi böler, bu yüzden $x + 1$ indirgemesinin derecesi daha küçüktür ve teorem uygulanmaz.
:::

::: answer chk:irrt-eisenstein
1. $x^4 - 6x + 3$ için 3 asalı. $x^4 + 4x^2 + 8$ için hiçbir asal: 4 ve 8'in ikisini de bölen yalnızca 2'dir ve $4 \mid 8$. $5x^3 + 7x + 14$ için 7 asalı. $x^3 + 9x + 18$ için hiçbir asal: 9 ve 18'i bölen yalnızca 3'tür ve $9 \mid 18$.
2. $f(x + a) = x^2 + (2a + 1)x + a^2 + a + 2$. $a = 3$ için bu $x^2 + 7x + 14$ olur ve 7 asalında bir Eisenstein polinomudur.
3. 2 asalında bir Eisenstein polinomudur, 3 asalında da öyledir.
4. $\Phi_3(x + 1) = (x + 1)^2 + (x + 1) + 1 = x^2 + 3x + 3$. 3 asalı 3'ü ve 3'ü böler, 1'i bölmez ve $9 \nmid 3$.
:::

::: answer chk:irrt-finite-fields
1. $N_3(2) = (9 - 3)/2 = 3$ ve $N_5(2) = (25 - 5)/2 = 10$. $\mathbb{F}_3$ üzerinde bu üçü $x^2 + 1$, $x^2 + x + 2$ ve $x^2 + 2x + 2$'dir.
2. $64 = N_2(1) + 2N_2(2) + 3N_2(3) + 6N_2(6) = 2 + 2 + 6 + 6N_2(6)$, yani $N_2(6) = 9$.
3. $x^4 - x = x(x^3 - 1) = x(x + 1)(x^2 + x + 1)$. Bunlar $\mathbb{F}_2$ üzerindeki 1. ve 2. dereceden monik indirgenemez polinomlardır, her biri bir kez.
4. $x^3 - x + 1$ üçüncü dereceden polinomu 0, 1 ve 2'de 1 değerini alır, bu yüzden 3. dereceden indirgenemez bir polinomdur. Derecesi 2'yi bölmez, bu yüzden $x^9 - x$'in çarpanı değildir (@prop:irrt-frobenius-product).
:::

::: answer chk:irrt-x4-plus-1
1. $11$ modülünde kareler $1, 3, 4, 5, 9$'dur. Yani $-1 \equiv 10$ ve $2$ kare değildir, $-2 \equiv 9 = 3^2$ ise karedir. $c = 3$ ile: $x^4 + 1 \equiv (x^2 + 3x - 1)(x^2 - 3x - 1)$.
2. Kökler $\mathbb{F}_{41}^\times$ içindeki mertebesi 8 olan elemanlardır: $3, 14, 27, 38$. Örneğin $3^4 = 81 \equiv -1$.
3. Yalnızca $2$ modülünde. Bölme $x^4 + 1 = (x^2 + 1)(x^2 - 1) + 2$ verir, yani $x^2 + 1$ polinomu $x^4 + 1$'i $p$ modülünde yalnızca $p \mid 2$ iken böler. $2$ modülünde ikisi de $x + 1$'in kuvvetleridir.
4. $x^4 + 64 = (x^2 + 8)^2 - 16x^2 = (x^2 + 4x + 8)(x^2 - 4x + 8)$. Aynı adım $x^4 + 1 = (x^2 + 1)^2 - 2x^2$ verir ve $2x^2$, $\mathbb{Q}$ üzerinde bir polinomun karesi değildir.
:::

::: answer chk:irrt-factoring
1. $f = (x + 1)^3$ ve $Df = 3x^2 + 2x + 1 = x^2 + 1 = (x + 1)^2$. Yani $\gcd(f, Df) = (x + 1)^2$ ve tekrarlanan çarpan $x + 1$'dir.
2. En büyük ortak bölen $x^4 + 1$'in kendisidir, çünkü $x^4 + 1$, $x^9 - x$'i böler ($(x^2 + x + 2)(x^2 + 2x + 2)$ olduğu için). Bu yüzden bütün çarpanlarının derecesi 1 ya da 2'dir. $3$ modülünde kökü yoktur, yani 2. dereceden iki çarpan vardır.
3. $B = 1 + 5/2 = 7/2$, yani $\lvert b_0 \rvert \leq 7/2$, yani $\lvert b_0 \rvert \leq 3$. Gerçekten de $x - 1$ bir çarpandır.
4. Bir çarpanın katsayıları $-\text{sınır}$ ile $\text{sınır}$ arasındadır. Bunlar $2 \cdot \text{sınır} + 1$ tam sayıdır ve bu sayıların $p^k$ modülünde kalanları yalnızca $p^k$ sınırın iki katından büyükse farklıdır.
:::

## Alıştırmalar

::: solution exr:irrt-cubic
1. Rasyonel bir kök, 7'yi bölen bir tam sayıdır: $\pm 1$ ya da $\pm 7$. Değerler $f(1) = 6$, $f(-1) = 8$, $f(7) = 336$ ve $f(-7) = -322$'dir. Yani $f$'nin rasyonel kökü yoktur ve @thm:irrt-degree-three gereğince indirgenemezdir.
2. $5$ modülünde $f \equiv x^3 + 3x + 2$ ve $0, 1, 2, 3, 4$ için değerler $2, 1, 1, 3, 3$'tür. Kök yoktur, bu yüzden indirgeme indirgenemezdir ve @thm:irrt-mod-p uygulanır.
3. $2$ modülünde $f \equiv x^3 + 1$ polinomunun kökü 1'dir. $3$ modülünde $f \equiv x^3 + x + 1$ polinomunun kökü 1'dir. $p$ modülünde kökü olan bir üçüncü dereceden polinom $p$ modülünde indirgenebilirdir, bu yüzden teorem hiçbir şey vermez.
:::

::: solution exr:irrt-eisenstein-check
5 asalı $0, 0, 0, 15, 10$ alt katsayılarını böler, $3$'ü bölmez ve $25 \nmid 10$. 2 asalı için 15 katsayısı tek sayıdır; 3 asalı ise baş katsayıyı böler ama 10'u bölmez. İçerik $\gcd(3, 15, 10) = 1$'dir, yani polinom ilkeldir ve @thm:irrt-eisenstein gereğince $\mathbb{Z}[x]$ içinde indirgenemezdir.
:::

::: solution exr:irrt-f2-quartic
1. $f(0) = f(1) = 1$, yani kök yoktur. Tek indirgenemez ikinci dereceden polinom $q = x^2 + x + 1$'dir ve $x^4 + x + 1 = (x^2 + x)q + 1$ olur. Yani $q \nmid f$ ve $f$ indirgenemezdir.
2. $x^4 + x^2 + 1 = (x^2 + x + 1)^2$, çünkü Frobenius dönüşümü ile $x^2 + x + 1$'in karesi $x^4 + x^2 + 1$'dir.
3. $x^4 + x^3 + x + 1 = x^3(x + 1) + (x + 1) = (x + 1)(x^3 + 1) = (x + 1)^2 (x^2 + x + 1)$.
:::

::: solution exr:irrt-x4-plus-1-q
Rasyonel bir kök $\pm 1$ olurdu ve $(\pm 1)^4 + 1 = 2$. $\mathbb{Q}$ üzerinde ikinci dereceden iki polinoma ayrılış, @prop:pring-irreducible-over-fraction-field gereğince $\mathbb{Z}$ üzerinde bir çarpanlara ayırma verir ve işaret değiştirdikten sonra iki çarpanı da monik alabiliriz. $(x^2 + ax + b)(x^2 + cx + d)$ içinde katsayıları karşılaştırmak $a + c = 0$, $b + d + ac = 0$, $ad + bc = 0$ ve $bd = 1$ verir. Yani $c = -a$ ve $a(d - b) = 0$. $a = 0$ ise $b + d = 0$ ve $bd = 1$, yani $b^2 = -1$ olur, bu imkânsızdır. $a \neq 0$ ise $b = d = \pm 1$ ve $a^2 = b + d = \pm 2$ olur, bu da imkânsızdır.
:::

::: solution exr:irrt-artin-schreier-root
$c \in \mathbb{F}_p$ için $c^p = c$ (@cor:idom-fermat), yani $c^p - c - a = -a \neq 0$. $p = 2$ ve $a = 1$ için polinom $x^2 - x - 1 = x^2 + x + 1$'dir. $p = 3$ ve $a = 1$ için $x^3 - x - 1$'dir. İkisinin de derecesi en çok 3'tür ve kökü yoktur, bu yüzden @thm:irrt-degree-three gereğince indirgenemezdir.
:::

::: solution exr:irrt-cubics-f3
$x^3 + ax^2 + bx + c$ üçüncü dereceden polinomunun $c \neq 0$ olması ve 1'de ya da 2'de kökü olmaması gerekir. Arama sekiz polinom verir:
$$ \begin{gathered} x^3 + 2x + 1, \; x^3 + 2x + 2, \; x^3 + x^2 + 2, \; x^3 + x^2 + x + 2, \\ x^3 + x^2 + 2x + 1, \; x^3 + 2x^2 + 1, \; x^3 + 2x^2 + x + 1, \; x^3 + 2x^2 + 2x + 2 . \end{gathered} $$
Formül $N_3(3) = (27 - 3)/3 = 8$ verir. @prop:irrt-frobenius-product gereğince $x^{27} - x$, çarpımı $x^3 - x$ olan üç doğrusal polinomun ve sekiz üçüncü dereceden polinomun çarpımıdır. Dereceler uyuşur: $3 + 8 \cdot 3 = 27$.
:::

::: solution exr:irrt-quintic
1. Rasyonel bir kök, 12'yi bölen bir tam sayıdır. $\pm 1, \pm 2, \pm 3, \pm 4, \pm 6, \pm 12$ noktalarındaki değerlerin hepsi sıfırdan farklıdır; örneğin $f(1) = 8$, $f(-1) = 16$, $f(2) = 34$ ve $f(-2) = -10$, ve $\lvert x \rvert \geq 3$ için $x^5$ terimi $\lvert 5x - 12 \rvert$'dan büyüktür.
2. Bir $p$ asalı 5'i ve 12'yi bölmek zorunda olurdu ve ikisini birden bölen asal yoktur.
3. $3$ modülünde $f \equiv x^5 + x = x(x^4 + 1) = x(x^2 + x + 2)(x^2 + 2x + 2)$. $1, 2, 2$ dereceleri 1'den 4'e kadar her dereceden bir çarpana izin verir.
4. `FactorDegrees(f, 7)` `[5]` döndürür, yani $\overline{f}$, $\mathbb{F}_7$ üzerinde indirgenemezdir ve $f$, @thm:irrt-mod-p gereğince $\mathbb{Q}$ üzerinde indirgenemezdir. Paketin testleri bunu, 50'nin altındaki diğer asallar için derecelerle birlikte kontrol eder.
:::

::: solution exr:irrt-phi9
1. $u = (x + 1)^3 = x^3 + 3x^2 + 3x + 1$ olsun. O zaman $\Phi_9(x + 1) = u^2 + u + 1 = x^6 + 6x^5 + 15x^4 + 21x^3 + 18x^2 + 9x + 3$. 3 asalı ilk katsayı dışındaki bütün katsayıları böler ve $9 \nmid 3$.
2. İlkel $p^k$. dereceden birim kökler, $x^{p^k} - 1$'in $x^{p^{k-1}} - 1$'in kökü olmayan kökleridir. Yani $\Phi_{p^k} = (x^{p^k} - 1)/(x^{p^{k-1}} - 1)$ ve $y = x^{p^{k-1}}$ ile bu $(y^p - 1)/(y - 1) = \Phi_p(y)$ olur. $p$ modülünde Frobenius dönüşümü $\Phi_p(x^{p^{k-1}}) \equiv \Phi_p(x)^{p^{k-1}} \equiv (x - 1)^{(p-1)p^{k-1}}$ verir, çünkü $\Phi_p(x) \equiv (x - 1)^{p - 1}$. Yani $\Phi_{p^k}(x + 1) \equiv x^{\varphi(p^k)}$.
3. $\Phi_{p^k}(1) = \Phi_p(1) = p$. Yani $\Phi_{p^k}(x + 1)$ moniktir, diğer katsayıları 2. madde gereğince $p$ ile bölünür ve sabit terimi $p$'dir. Bu polinom $p$ asalında bir Eisenstein polinomudur ve @prop:irrt-shift ispatı tamamlar.
:::

::: solution exr:irrt-non-monic-mod-p
1. $2$ modülünde polinom $x^3 + x + 1$ olur, kökü yoktur ve 2, 5'i bölmez. İçerik 1'dir. Yani @thm:irrt-mod-p uygulanır.
2. $3x^2 + 7x + 2 = (3x + 1)(x + 2)$. $3$ modülünde bu $x + 2$ olur ve $x + 2$ indirgenemezdir. Ama 3 baş katsayıyı böler ve $3x + 1$ çarpanı 1 tersinir elemanına dönüşmüştür.
3. $f = gh$ olsun ve $\deg g, \deg h \geq 1$ olsun. O zaman $\overline{f} = \overline{g} \, \overline{h}$ ve dereceler toplamda 1 düşer. $\overline{f}$ indirgenemez olduğundan bir çarpan, örneğin $\overline{g}$, sıfırdan farklı bir sabittir. Yani $\deg g$ en çok 1 düşerek 0 olmuştur ve $\deg g = 1$.
:::

::: solution exr:irrt-degree-patterns
1. $2$ modülüne göre bir çarpanın derecesi 3 ya da 4, $3$ modülüne göre ise 1 ya da 6'dır. Hiçbir derece iki kümede birden yoktur.
2. $1, 2, 4$ parçalarının toplamları $1, 2, 3, 4, 5, 6$'dır, yani 5 asalı hiçbir şeyi dışlamaz. 2 asalıyla 3 ya da 4. dereceden bir çarpan mümkün kalır, yani üçüncü dereceden ve dördüncü dereceden bir polinoma çarpanlara ayırma.
3. Örneğin bir asal modülünde $1, 3$ dereceleri, başka bir asal modülünde $2, 2$ dereceleri. Birincisi 1 ve 3 derecelerine izin verir, ikincisi yalnızca 2'ye.
:::

::: solution exr:irrt-eisenstein-domain
1. $f$ ilkel olsun ve $i < n$ için $\pi \mid a_i$, $\pi \nmid a_n$ ve $\pi^2 \nmid a_0$ olsun. O zaman $f$, $R[x]$ içinde ve $K[x]$ içinde indirgenemezdir. @thm:irrt-eisenstein ispatı $D = R/(\pi)$ ile çalışır; $\pi$ asal olduğundan $D$ bir tamlık bölgesidir. $f = gh$ ve dereceler $m, k \geq 1$ ise $D[x]$ içinde $\overline{g} \, \overline{h} = \overline{a_n} x^n$ olur. $L$, $D$'nin kesirler cismi olsun. $L[x]$ içinde tek türlü çarpanlama $\overline{g} = u x^m$ ve $\overline{h} = v x^k$ verir. Yani $\pi$, $g(0)$ ve $h(0)$'ı böler ve $\pi^2 \mid a_0$ olur, bu bir çelişkidir. $K$ üzerinde @prop:pring-irreducible-over-fraction-field kullanın.
2. $(F[y])[x]$ içinde $x^n - y$ polinomu moniktir ve $F[y]$'nin $y$ asal elemanı $-y$ sabit terimini bir kez böler. Yani $y$ asal elemanında bir Eisenstein polinomudur.
3. $(\mathbb{Q}[y])[x]$ içinde $x^2 + y^2 - 1 = x^2 + (y - 1)(y + 1)$. $y - 1$ elemanı asaldır, $0$ ve $(y - 1)(y + 1)$ katsayılarını böler ve $(y - 1)^2$, $(y - 1)(y + 1)$'i bölmez, çünkü $y + 1$, $y - 1$ ile bölünmez.
:::

::: solution exr:irrt-count-formula
1. @thm:irrt-count gereğince $g(n) = \sum_{d \mid n} h(d)$ sağlayan $g(n) = p^n$ ve $h(d) = d N_p(d)$ için Möbius ters çevirme formülünü uygulayın.
2. $N_2(12) = (2^{12} - 2^6 - 2^4 + 2^2)/12 = (4096 - 64 - 16 + 4)/12 = 335$. $N_3(6) = (3^6 - 3^3 - 3^2 + 3)/6 = 696/6 = 116$.
3. Toplam $n N_p(n)$'dir. $n = \ell$ asal ise $p^\ell - p$ olur ve $\ell$ ile bölünebilme Fermat'nın küçük teoremidir.
:::

::: solution exr:irrt-biquadratic
1. Rasyonel bir kök $\pm 1$ olurdu ve $f(\pm 1) = -8$. $\mathbb{Z}$ üzerinde $f = (x^2 + ax + b)(x^2 + cx + d)$ olsun. O zaman $c = -a$, $a(d - b) = 0$, $bd = 1$ ve $b + d - a^2 = -10$. $a = 0$ ise $bd = 1$ ile $b + d = -10$ olur, imkânsızdır. $a \neq 0$ ise $b = d = \pm 1$ ve $a^2 = 10 \pm 2$, yani 8 ya da 12 olur, kare değildir.
2. Açın: her ifade $x^4 - 10x^2 + 1$'e eşittir.
3. $2$ modülünde $f \equiv (x + 1)^4$, $3$ modülünde $f \equiv (x^2 + 1)^2$ olur. $p \geq 5$ için @lem:irrt-squares gereğince $2$, $3$ ve $6$'dan biri karedir. $2 = b^2$ ise $8 = (2b)^2$ ve $f = (x^2 - 2bx - 1)(x^2 + 2bx - 1)$. $3 = c^2$ ise $12 = (2c)^2$ ve $f = (x^2 - 2cx + 1)(x^2 + 2cx + 1)$. $6 = d^2$ ise $24 = (2d)^2$ ve $f = (x^2 - 5 - 2d)(x^2 - 5 + 2d)$. Paketin testleri, 100'ün altındaki asallar modülünde $f$'nin hiçbir indirgemesinin indirgenemez olmadığını doğrular.
:::

::: solution exr:irrt-artin-schreier
1. Frobenius dönüşümü ve $c^p = c$ gereğince $(\alpha + c)^p - (\alpha + c) - a = \alpha^p + c - \alpha - c - a = 0$. $p$ tane $\alpha + c$ kökü farklıdır, bu yüzden $f$, $x - \alpha - c$ çarpanlarının çarpımıdır (@thm:pring-roots).
2. $K[x]$ içinde tek türlü çarpanlama ile $g$, bu çarpanlardan $k$ tanesinin çarpımıdır: $g = \prod_{c \in S} (x - \alpha - c)$ ve $\lvert S \rvert = k$. $x^{k-1}$ katsayısı $-(k\alpha + \sum_{c \in S} c)$'dir ve $\mathbb{F}_p$ içindedir. $1 \leq k < p$ olduğundan $k$ elemanı $\mathbb{F}_p$ içinde tersinirdir, yani $\alpha \in \mathbb{F}_p$.
3. O zaman $\alpha$, $f$'nin $\mathbb{F}_p$ içindeki bir köküdür ve @exr:irrt-artin-schreier-root bunu dışlar. Yani $f$ indirgenemezdir. $p = 5$ ve $a = 1$ için bu, $5$ modülünde $x^5 - x - 1$ polinomudur.
:::

::: solution exr:irrt-schonemann
1. $f(x + a) = x^n + pF(x + a)$. $F(x + a)$ polinomunun derecesi $n$'den küçüktür, bu yüzden baş katsayı 1'dir, diğer her katsayı $p$ ile bölünür ve sabit terim $pF(a)$'dır ve $p^2$ onu bölmez. Tersine, monik bir Eisenstein polinomu $F = (f - x^n)/p$ olmak üzere $x^n + pF$'tir ve $p \nmid F(0) = a_0/p$.
2. $g$ ve $h$ monik ve dereceleri pozitif olmak üzere $f = gh$ olsun. $p$ modülünde $\overline{g} \, \overline{h} = \overline{\varphi}^n$, yani tek türlü çarpanlama gereğince $s + t = n$ ve $s, t \geq 1$ olmak üzere $\overline{g} = \overline{\varphi}^s$ ve $\overline{h} = \overline{\varphi}^t$ olur. Yani bazı $G, H \in \mathbb{Z}[x]$ için $g = \varphi^s + pG$ ve $h = \varphi^t + pH$. O zaman
$$ f = \varphi^n + p(G\varphi^t + H\varphi^s) + p^2 GH , $$
yani $F = G\varphi^t + H\varphi^s + pGH$. $p$ modülünde $\overline{F} = \overline{G} \, \overline{\varphi}^t + \overline{H} \, \overline{\varphi}^s$ polinomu $\overline{\varphi}$ ile bölünür. Bu bir çelişkidir.
3. $x^2 + 1$ polinomunun $3$ modülünde kökü yoktur, bu yüzden orada indirgenemezdir ve $3$ modülünde $F = x$, $x^2 + 1$ ile bölünmez. Yani $(x^2 + 1)^2 + 3x = x^4 + 2x^2 + 3x + 1$ polinomu $\mathbb{Q}$ üzerinde indirgenemezdir. Hiçbir kaydırma onu 3 asalında bir Eisenstein polinomu yapmaz, çünkü $3$ modülünde doğrusal bir polinomun kuvveti değildir.
:::

::: solution exr:irrt-lemniscate
1. $2 + i$'nin normu 5 asalıdır, yani $2 + i$ bir Gauss asalıdır. $x^n - (2 + i)$ polinomu moniktir, $2 + i$ bütün alt katsayıları böler ve $(2 + i)^2$, $2 + i$'yi bölmez. @exr:irrt-eisenstein-domain gereğince kesirler cismi $\mathbb{Q}(i)$ üzerinde indirgenemezdir.
2. $x^4 + 1 = (x^2 - i)(x^2 + i)$. $\mathbb{Z}[i]$ üzerinde $2 = -i(1 + i)^2$, yani $(1 + i)^2$ sabit terim 2'yi böler ve üçüncü koşul $1 + i$'de sağlanmaz. Bu, çarpanlara ayırmayla tutarlıdır.
3. $3 \equiv 3 \pmod 4$ olduğundan 3 tam sayısı bir Gauss asalıdır. $-3$ sabit terimini bir kez böler ve $\mathbb{Z}[i]$ içinde $9 \nmid 3$, çünkü $3/9$ bir Gauss tam sayısı değildir. Yani $x^2 - 3$ polinomu $\mathbb{Q}(i)$ üzerinde indirgenemezdir.
:::

::: solution exr:irrt-count-compute
1. İki fonksiyon her durumda uyuşur. $p = 2$ için değerler $N_2(13) = 630$, $N_2(14) = 1161$, $N_2(15) = 2182$ ve $N_2(16) = 4080$ olarak sürer. $p = 3$ için değerler $3, 3, 8, 18, 48, 116, 312, 810, 2184$'tür.
2. $n N_p(n)/p^n$ oranı 1'e yaklaşır ve $p = 2$, $n = 16$ için $4080 \cdot 16/65536 \approx 0.996$'dır. @cor:irrt-exists sonucunda söylendiği gibi $1 - p^{\lfloor n/2 \rfloor + 1 - n}$ ile $1$ arasındadır.
3. Fonksiyon, $n$. dereceden bütün $p^n$ monik polinomu dener. İndirgenebilir bir polinomun genellikle küçük bir çarpanı vardır ve erken durur. Yaklaşık $p^n/n$ tane indirgenemez polinomun her biri, derecesi en çok $n/2$ olan bütün monik polinomlara bölünür; bunlar $p = 2$ için yaklaşık $2p^{n/2}$ tanedir. Yani süre kabaca $p^{3n/2}/n$ gibi artar. $p = 2$ için $n = 16$'dan $n = 24$'e süre birkaç bin katına çıkar ve $2^{24}$ polinomluk liste çok bellek de ister.
:::
