---
title: Çözümler
source: content/P5-information-theory/07-channel-capacity/solutions.md
source_hash: "10eee9e4"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:cpty-opening
1. Tuşların her dağılımı için $H(Y \mid X) = \log 3$ ve $H(Y) \le \log 26$'dır; eşitlik düzgün dağılım için geçerlidir. Demek ki en büyük değer $\log 26 - \log 3 = \log \frac{26}3 = 3.115$'tir.
2. İki güvenli tuş arasında çember üzerinde en az 3 uzaklık olmalıdır. Demek ki $k$ güvenli tuş için $3k \le 26$ gerekir ve her üçüncü tuş $k = 8$ verir. O zaman $\log 8 = 3$'tür ve bu 3.115'ten küçüktür.
:::

::: answer chk:cpty-channels
1. Z kanalından sonraki satırlar $(1, 0)$ ve $(\frac12, \frac12)$'dir. İkinci kanal bunları $(0.9, 0.1)$ ve $(0.5, 0.5)$ yapar.
2. 0, ? ve 1 çıktılarının olasılıkları $\frac{1 - \alpha}4$, $\alpha$ ve $\frac{3(1 - \alpha)}4$'tür.
3. Çıktı $(Z, Z)$'dir, bu yüzden $(0, 1)$'in olasılığı 0'dır. Gürültüsü $\frac12$ olan ikili simetrik kanal için $W^2((0, 1) \mid (0, 0)) = \frac14$'tür.
:::

::: answer chk:cpty-capacity
1. Hiçbir iki satır aynı sütunda birlikte pozitif değildir, bu yüzden @ex:cpty-noiseless gereğince $C = \log 3$'tür.
2. @thm:cpty-exists teoreminin 2. maddesi gereğince $C \le \log 2 = 1$'dir. $C = 1$ ise en iyi bir dağılım için $H(Y) = 1$ ve $H(Y \mid X) = 0$'dır. Demek ki kullanılan her harfin çıktısı kesindir ve iki çıktı da ortaya çıkar. Koşul, bir satırın $(1, 0)$ ve başka bir satırın $(0, 1)$ olmasıdır.
3. Her dağılım, bileşenleri rasyonel olan dağılımların bir limitidir. Bilgi süreklidir, bu yüzden rasyonel dağılımlar için $I(p, W)$ sayıları $C$'ye istediğimiz kadar yaklaşır. Böyle hiçbir sayı $C$'den büyük değildir, dolayısıyla supremumları $C$'dir.
:::

::: answer chk:cpty-kkt
1. Çıktı dağılımı $q = (\frac12, \frac12)$'dir. Iraksamalar 1, 1 ve 0'dır. İlk ikisi eşittir ve üçüncüsü daha büyük değildir, bu yüzden dağılım en iyisidir ve $C = 1$'dir.
2. $D(W_0 \,\Vert\, r) = \log \frac43 = 0.415$ ve $D(W_1 \,\Vert\, r) = \frac12 \log \frac23 + \frac12 \log 2 = 0.208$'dir. Demek ki $C \le 0.415$'tir. Düzgün dağılımın çıktı dağılımı $r$'dir ve $I(p, W)$, 0.311 olan ortalamadır. Uzaklık 0.104'tür.
3. Her zaman değil. İkinci bir en iyi dağılımın da çıktı dağılımı $q^*$ olmalıdır. $(a, b, c)$ ve $(b, a, c)$ satırlarını ve son elemanı $c' \ne c$ olan üçüncü bir satırı alın. O zaman $q^*$'ın son elemanı $c$'dir. $pW$'nin son elemanı $c + p(3) (c' - c)$'dir, dolayısıyla üçüncü satırın $q^*$'dan ıraksaması $C$ olsa bile her en iyi dağılım için $p(3) = 0$'dır.
:::

::: answer chk:cpty-examples
1. Evet, sınıfları $\{1, 3\}$ ve $\{2\}$'dir. Düzgün dağılım $q = (\frac38, \frac14, \frac38)$ verir ve $C = \frac12 \log \frac43 + \frac14 \log \frac23 = 0.0613$'tür.
2. Her zaman değil. $(0.5, 0.3, 0.2)$, $(0.5, 0.2, 0.3)$ ve $(0.3, 0.5, 0.2)$ satırlarını alın. Hiçbir iki sütun birbirinin permütasyonu değildir, bu yüzden her sınıfın bir sütunu vardır. Ama o zaman her sütunun elemanlarının eşit olması gerekirdi.
3. $x = 0$ için çıktı 0'dır, $x = 1$ için hilesiz bir bittir. Bu, hatası $\frac12$ olan Z kanalıdır, dolayısıyla $C = \log \frac54$'tür.
:::

::: answer chk:cpty-blahut
1. Çıktı dağılımı $(\frac34, \frac14)$'tür ve iki ıraksama $\log \frac43$ ve $\frac12 \log \frac43$'tür. Demek ki $\frac12$ ağırlıkları $\frac43 = 1.3333$ ve $\sqrt{4/3} = 1.1547$ ile çarpılır. 1'in yeni olasılığı, tablodaki gibi, $\frac{1.1547}{1.3333 + 1.1547} = 0.4641$'dir.
2. Hiçbir şey. Düzgün dağılımın ıraksamaları eşittir, bu yüzden bütün ağırlıklar aynı çarpanı alır. İlk adımda iki sınır da $C$'ye eşittir.
3. Kural her ağırlığı çarpar. 0 olan bir ağırlık, harf gerekli olsa da 0 kalır.
:::

::: answer chk:cpty-composition
1. Her kanalın kapasitesi $\frac12$'dir. Birlikte kullanılınca kapasiteleri 1'dir. Bir seçim olarak kapasiteleri $\log(2 \cdot 2^{1/2}) = 1.5$'tir.
2. 0'dır. Her kelime, yalnızca ? işaretlerinden oluşan kelime olarak ulaşabilir; dolayısıyla bütün kelimeler karıştırılabilir ve $\alpha_n = 1$'dir.
3. Hayır. Daha küçüktür, çünkü $Y_1$ ve $Y_2$ birbirine bağlıdır ve bu yüzden $H(Y^2) < H(Y_1) + H(Y_2)$'dir. İki çıktı $0.9^2 + 0.1^2 = 0.82$ olasılıkla aynıdır. Demek ki $H(Y^2) = 1 + h(0.82)$ ve $I(X^2; Y^2) = 1 + h(0.82) - 2h(0.1) = 0.742$'dir.
:::

::: answer chk:cpty-redundancy
1. Satırların ortak bir sütunu yoktur, bu yüzden eşit ağırlıklarla $R(\Theta) = \log 3$ ve $q = (\frac13, \frac13, \frac13)$'tür.
2. Hiçbir şey. Aynı $q$ için yeni kaynağın fazlalığı 0'dır, bu yüzden test onun için 0 ağırlığıyla hâlâ sağlanır.
3. $q$ karışımı için, her $\theta$ ve $x$'te $q(x) \ge \frac1k p_\theta(x)$'tir. Demek ki $p_\theta(x) > 0$ olduğunda $\log \frac{p_\theta(x)}{q(x)} \le \log k$'dir ve ortalama en çok $\log k$'dir.
:::

## Alıştırmalar

::: solution exr:cpty-random-bit
1. Satırlar $(\frac12, \frac12, 0, 0)$, $(0, \frac12, \frac12, 0)$ ve $(0, 0, \frac12, \frac12)$'dir.
2. $p = (\frac12, 0, \frac12)$ alın. Çıktı dağılımı dört çıktı üzerinde düzgündür. Her satırın ondan ıraksaması $2 \cdot \frac12 \log 2 = 1$'dir. @thm:cpty-kkt gereğince dağılım en iyisidir ve $C = 1$'dir. @cor:cpty-minimax gereğince her en iyi dağılımın çıktı dağılımı düzgündür. İlk çıktının olasılığı $\frac12 p(0) = \frac14$, sonuncununki $\frac12 p(2) = \frac14$'tür. Demek ki $p(0) = p(2) = \frac12$'dir ve başka en iyi dağılım yoktur.
:::

::: solution exr:cpty-row-distance
@eq:cpty-upper gereğince her $r$ dağılımı için $C \le \max_x D(W_x \,\Vert\, r)$'dir. Herhangi bir $x'$ için $r = W_{x'}$ alın. Bu, iddiayı, hatta $x'$ üzerinden en küçük değerle verir. Bütün satırlar eşitse sağ taraf 0'dır ve $C = 0$'dır. Hatası $\frac12$ olan Z kanalı için $D(W_1 \,\Vert\, W_0) = \infty$'dur, ama $C = 0.3219$'dur.
:::

::: solution exr:cpty-erasure
Düzgün dağılım, bir $y$ harfi için $q(y) = \frac{1 - \alpha}m$ ve $q(?) = \alpha$ verir. Demek ki her $x$ için
$$ D(W_x \,\Vert\, q) = (1 - \alpha) \log \frac{1 - \alpha}{(1 - \alpha)/m} + 0 = (1 - \alpha) \log m $$
Yani koşul sağlanır ve $C = (1 - \alpha) \log m$'dir. En iyi bir $p$ dağılımının çıktı dağılımı $q$'dur (@cor:cpty-minimax). Demek ki $(1 - \alpha) p(x) = \frac{1 - \alpha}m$'dir ve $\alpha < 1$ olduğundan yalnızca düzgün dağılım en iyidir.
:::

::: solution exr:cpty-27-keys
1. @eq:cpty-typewriter içindeki gibi $I(X; Y) = H(Y) - 1$'dir ve düzgün dağılım çıktıyı düzgün yapar. Demek ki $C = \log 27 - 1 = \log 13.5 = 3.755$'tir.
2. Güvenli tuşların harf ikililerinin ortak harfi yoktur. Demek ki $k$ güvenli tuş için $2k \le 27$, yani $k \le 13$ gerekir. $0, 2, \ldots, 24$ tuşları 13 güvenli tuştur.
3. Hayır. Bir dağılım ancak ve ancak çıktı düzgünse, yani her $y$ için $\frac12 (p(y) + p(y - 1)) = \frac1{27}$ ise en iyidir. Demek ki $p(y + 1) = p(y - 1)$'dir. 27 tek sayı olduğundan 2'lik adımlar çemberin 27 tuşunun hepsine ulaşır. Demek ki düzgün dağılım tek en iyi dağılımdır.
:::

::: solution exr:cpty-z-channel
1. @thm:cpty-exists teoreminin 3. maddesi gereğince $C > 0$'dır, bu yüzden en iyi bir dağılım iki harfi de kullanır. $v = s(1 - \alpha)$, 1 çıktısının olasılığı olsun. O zaman
$$ D(W_0 \,\Vert\, q) = \log \frac1{1 - v} , \qquad D(W_1 \,\Vert\, q) = -h(\alpha) + \alpha \log \frac1{1 - v} + (1 - \alpha) \log \frac1v . $$
Bunlar ancak ve ancak $(1 - \alpha) \log \frac{1 - v}v = h(\alpha)$ ise eşittir. $g = \frac{h(\alpha)}{1 - \alpha}$ yazın. O zaman $v = \frac1{1 + 2^g}$ ve
$$ C = \log \frac1{1 - v} = \log \frac{1 + 2^g}{2^g} = \log(1 + 2^{-g}) . $$
$-g = \frac{\alpha}{1 - \alpha} \log \alpha + \log(1 - \alpha)$ eşitliğinden $2^{-g} = (1 - \alpha) \alpha^{\alpha/(1 - \alpha)}$ elde ederiz. Gürültülü harfin olasılığı şudur:
$$ s = \frac{v}{1 - \alpha} = \frac1{1 - \alpha + \alpha^{-\alpha/(1 - \alpha)}} . $$
Burada $\alpha^{-\alpha/(1 - \alpha)} > 1$'dir, bu yüzden $0 < s < 1$ olur ve @thm:cpty-kkt teoremindeki test sağlanır. $\alpha = \frac12$ için yine $2^{-g} = \frac14$ ve $s = \frac1{1/2 + 2} = \frac25$ elde ederiz.
2. $\alpha \to 1$ için $\frac{\ln \alpha}{1 - \alpha}$ oranı $-1$'e yakınsar. Demek ki $\alpha^{-\alpha/(1 - \alpha)} = \exp\big( {-\alpha} \, \frac{\ln \alpha}{1 - \alpha} \big) \to e$ ve $s \to \frac1{e} = 0.368$'dir. Neredeyse hiç ulaşmayan bir harf yine de zamanın üçte birinden fazlasında kullanılır.
:::

::: solution exr:cpty-in-a-row
$\varepsilon_k$, bitin $k$ kanaldan sonra yanlış olma olasılığı olsun. Bit $k + 1$ kanaldan sonra, iki şeyden tam olarak biri olursa yanlıştır: daha önce yanlıştı ya da son kanal onu ters çevirir. Demek ki $\varepsilon_{k+1} = \varepsilon_k (1 - \varepsilon) + (1 - \varepsilon_k) \varepsilon$ ve
$$ 1 - 2 \varepsilon_{k+1} = (1 - 2 \varepsilon_k)(1 - 2 \varepsilon) . $$
Buradan $1 - 2 \varepsilon_k = (1 - 2 \varepsilon)^k$ çıkar. Hat, gürültüsü $\varepsilon_k = \frac12 (1 - (1 - 2 \varepsilon)^k)$ olan bir ikili simetrik kanaldır ve kapasitesi $1 - h(\varepsilon_k)$'dir.

Sınır için $X$ hilesiz bir bit ve $Y_0 = X$ olmak üzere $Y_k$, $k$ kanaldan sonraki bit olsun. Kapasite $I(X; Y_k)$'dir. @thm:mutu-contraction gereğince $I(X; Y_{k+1}) \le (1 - 2 \varepsilon)^2 I(X; Y_k)$'dir. $k$ adımdan sonra $I(X; Y_k) \le (1 - 2 \varepsilon)^{2k} I(X; X)$ elde ederiz ve $I(X; X) = H(X) = 1$'dir.
:::

::: solution exr:cpty-processing
1. $X$'in dağılımı $WV$ için en iyi olsun; $Y$, $W$'nin çıktısı ve $Z$, $Y$ girdisi için $V$'nin çıktısı olsun. O zaman $X \to Y \to Z$ bir Markov üçlüsüdür. @thm:mutu-data-processing gereğince $I(X; Z) \le I(X; Y) \le C(W)$'dir. Bir Markov üçlüsünün sırası tersine çevrilebildiği için aynı teorem $I(X; Z) \le I(Y; Z)$ verir. Ayrıca $I(Y; Z) \le C(V)$'dir.
2. $W$, 0'ı eşit olasılıkla 0 ya da 1'e, 1'i eşit olasılıkla 2 ya da 3'e dönüştürsün. Satırlarının ortak bir sütunu yoktur, bu yüzden $C(W) = 1$'dir. $V$, 0 ve 2'yi 0'a, 1 ve 3'ü 1'e dönüştürsün. İki çıktıya da gürültüsüz ulaşır, bu yüzden $C(V) = 1$'dir. Ama $WV$'nin iki satırı da $(\frac12, \frac12)$'dir ve $C(WV) = 0$'dır.
:::

::: solution exr:cpty-mean-row
1. İki dağılımın çıktı dağılımı aynıdır, çünkü $p'W - pW = p(z) \big( \sum_x a(x) W_x - W_z \big) = 0$'dır. Ona $q$ deyin. @eq:cpty-mean gereğince
$$ I(p', W) - I(p, W) = p(z) \Big( \sum_x a(x) D(W_x \,\Vert\, q) - D(W_z \,\Vert\, q) \Big) . $$
$p(z) > 0$ olduğundan $D(W_z \,\Vert\, q)$ sayısı sonludur. $a$ dağılımının çıktı dağılımı $aW = W_z$'dir. Demek ki $a$ ve $r = q$ için @lem:cpty-compensation, parantezin $I(a, W)$ olduğunu söyler. Bu en az 0'dır. Demek ki $z$'yi kullanan her dağılım için, $z$'yi kullanmayan ve en az onun kadar iyi olan bir dağılım vardır ve kapasite değişmez.
2. @eq:cpty-mean gereğince $I(a, W) = \sum_x a(x) D(W_x \,\Vert\, W_z)$'dir. @thm:mutu-nonnegative gereğince bu, yalnızca $a(x) > 0$ olan her $x$ için $W_x = W_z$ ise 0'dır. Bu satırlardan ikisi farklıdır, dolayısıyla $I(a, W) > 0$'dır. $p(z) > 0$ ise $p'$, $p$'den daha iyidir ve $p$ en iyi değildir.
3. İlk iki satırın her ortalamasının son elemanı 0.1'dir, yeni satırınki ise 0.11'dir. Örnekteki dağılım üçüncü harfe 0 ağırlığını verir, dolayısıyla $q$ çıktı dağılımı ve ilk iki ıraksama oldukları gibi kalır. Üçüncü ıraksama şimdi 0.0015'tir ve bu, $C = 0.32198$'den küçüktür. Demek ki @thm:cpty-kkt gereğince dağılım hâlâ en iyidir ve $q^* = q$'dur. @cor:cpty-minimax gereğince her en iyi dağılımın çıktı dağılımı budur. Demek ki @thm:cpty-kkt gereğince en iyi bir dağılım yalnızca $q^*$'dan ıraksaması $C$ olan harfleri kullanır ve üçüncü harf bunlardan biri değildir. Yani kullanılmayan bir harfin satırının, başka satırların bir ortalaması olması gerekmez.
:::

::: solution exr:cpty-modulo
1. $x$ ve $y$ için eleman, fark $m$ modülünde alınarak, $\mathbb{P}(Z = y - x)$'tir. Her satır ve her sütun aynı $m$ sayıyı bir sırayla içerir. Demek ki kanal tek sınıflı bir simetrik kanaldır ve @eq:cpty-one-class bize $C = \log m - H(Z)$ verir.
2. Burada $I(p, W) = H(Y) - 1$'dir, bu yüzden bir dağılım ancak ve ancak çıktı düzgünse en iyidir: her $y$ için $p(y) + p(y - 1) = \frac2m$. Demek ki her $y$ için $p(y + 2) = p(y)$'dir. $m$ tek sayıysa 2'lik adımlar her harfe ulaşır ve yalnızca düzgün dağılım en iyidir. $m$ çift sayıysa en iyi dağılımlar, $[0, \frac2m]$ içinde herhangi bir $a$ ile, çift sayı olan $y$'ler için $p(y) = a$ ve tek sayı olan $y$'ler için $p(y) = \frac2m - a$ olanlardır.
:::

::: solution exr:cpty-errors-erasures
0, ?, 1 çıktılarıyla satırlar $(1 - \alpha - \varepsilon, \alpha, \varepsilon)$ ve $(\varepsilon, \alpha, 1 - \alpha - \varepsilon)$'dur. Kanal, $\{0, 1\}$ ve $\{?\}$ sınıflarıyla simetriktir. Demek ki $q = (\frac{1 - \alpha}2, \alpha, \frac{1 - \alpha}2)$ ile düzgün dağılım en iyidir. $r = \frac{\varepsilon}{1 - \alpha}$ yazın. Bu, bit kaybolmamışsa hata olasılığıdır. 0'ın satırı $((1 - \alpha)(1 - r), \alpha, (1 - \alpha) r)$'dir, bu yüzden @thm:cpty-symmetric gereğince
$$ C = D(W_0 \,\Vert\, q) = (1 - \alpha) \big( (1 - r) \log 2(1 - r) + r \log 2r \big) = (1 - \alpha)(1 - h(r)) . $$
:::

::: solution exr:cpty-all-best
1. @cor:cpty-minimax gereğince her $x$ için $D(W_x \,\Vert\, q^*) \le C$'dir. $p$ en iyi olsun. O zaman aynı sonuç gereğince $pW = q^*$'dır ve @thm:cpty-kkt gereğince $p(x) > 0$ olan her harfin ıraksaması $C$'dir. Demek ki ıraksama daha küçükse $p(x) = 0$'dır. Tersine, bu iki özelliği olan bir dağılım @eq:cpty-kkt koşulunu $K = C$ ile sağlar, dolayısıyla en iyidir.
2. İlk iki harf aynı şeyi yapar. $(\frac14, \frac14, \frac12)$ dağılımının çıktı dağılımı $(\frac12, \frac12)$'dir ve bütün satırların ondan ıraksaması aynı $1 - h(0.1)$'dir. Demek ki $q^* = (\frac12, \frac12)$ ve $C = 1 - h(0.1)$'dir. Hiçbir harfin ıraksaması daha küçük değildir. $pW = q^*$ koşulu $0.9(p(1) + p(2)) + 0.1 p(3) = \frac12$ der, dolayısıyla $p(1) + p(2) = p(3) = \frac12$'dir. En iyi dağılımlar, $0 \le t \le \frac12$ olmak üzere, $(t, \frac12 - t, \frac12)$'dir.
:::

::: solution exr:cpty-cost
1. $p'$, ortalama maliyeti en çok $p$'nin ortalama maliyeti kadar olan bir dağılım olsun. Önce @lem:cpty-compensation, sonra koşul, sonra da $s \ge 0$ gereğince
$$ \begin{aligned} I(p', W) &\le \sum_x p'(x) D(W_x \,\Vert\, q) \le K + s \sum_x p'(x) b(x) \le K + s \sum_x p(x) b(x) \\ &= \sum_x p(x) D(W_x \,\Vert\, q) = I(p, W) . \end{aligned} $$
Son toplama geçilen adımda koşul, $p(x) > 0$ olan her harf için eşitlikle geçerlidir.
2. Gürültü olmayınca $D(W_x \,\Vert\, q) = \log \frac1{q(x)}$'tir. $s$, $2^{-s} + 2^{-2s} = 1$ denklemini çözsün. $u = 2^{-s}$ ile bu $u + u^2 = 1$'dir, dolayısıyla $u = \frac{\sqrt5 - 1}2$ ve $2^s = \frac1u = \frac{1 + \sqrt5}2$'dir. Nokta ve çizgi üzerinde $q = (u, u^2)$ dağılımını alın. O zaman iki işaret için de $\log \frac1{q(x)} = s \, b(x)$'tir. Her $p'$ dağılımı için bu $I(p', W) \le s \sum_x p'(x) b(x)$ verir, bu yüzden oran en çok $s$'dir. $p' = q$ dağılımı buna ulaşır. En büyük değer, saniye başına $s = \log \frac{1 + \sqrt5}2 = 0.694$ bittir.
:::

::: solution exr:cpty-two-typewriters
1. İki daktilonun kapasiteleri $\log 13$ ve $\log 5$'tir. @prop:cpty-sum gereğince $2^C = 13 + 5 = 18$ ve $C = \log 18 = 4.170$'tir. Büyük daktilonun olasılığı $\frac{13}{18} = 0.722$'dir.
2. Sessizlik, kapasitesi 0 olan üçüncü bir kanaldır. Önerme, masa ile sessizliğin toplamı için $2^C = 18 + 1$ verir, dolayısıyla $C = \log 19 = 4.248$'dir.
:::

::: solution exr:cpty-fixed-factor
*Tek bir en iyi dağılım.* Her en iyi $p$ dağılımı $pW = q^*$ sağlar. Satırlar doğrusal bağımsızdır, bu yüzden bu denklemin en çok bir çözümü vardır. Buradan $p^*$ tek en iyi dağılımdır ve @thm:cpty-blahut-arimoto gereğince $p_t \to p^*$ olur.

*Kazanç için bir alt sınır.* Bir $v$ vektörü için $|v|$ onun Öklid uzunluğu olsun. $v \mapsto |vW|$ fonksiyonu, $vW$ $v$'ye göre doğrusal olduğundan süreklidir ve satırlar doğrusal bağımsız olduğundan $|v| = 1$ küresi üzerinde pozitiftir. Küre kapalı ve sınırlıdır, bu yüzden fonksiyonun orada bir en küçük $a > 0$ değeri vardır (@thm:cpt-heine-borel, @thm:mcont-extreme-value). Demek ki her $v$ için $|vW| \ge a |v|$'dir. $d_{TV}(q^*, q_t)$ sayısı, $|q^*(y) - q_t(y)|$ sayılarının toplamının yarısıdır, dolayısıyla en az $\frac12 |q^* - q_t|$'dir. @thm:mutu-pinsker gereğince
$$ D(q^* \,\Vert\, q_t) \ge \frac2{\ln 2} \cdot \frac14 |q^* - q_t|^2 \ge \kappa |p^* - p_t|^2 , \qquad \kappa = \frac{a^2}{2 \ln 2} . $$

*Uzaklık için bir üst sınır.* $D_t = D(p^* \,\Vert\, p_t)$ olsun. $\ln s \le s - 1$ gereğince
$$ D_t \le \frac1{\ln 2} \sum_x p^*(x) \Big( \frac{p^*(x)}{p_t(x)} - 1 \Big) = \frac1{\ln 2} \sum_x \frac{(p^*(x) - p_t(x))^2}{p_t(x)} . $$
$m > 0$, $p^*$'ın en küçük ağırlığı olsun. $p_t \to p^*$ olduğundan öyle bir $t_0$ vardır ki $t \ge t_0$ için $p_t$'nin bütün ağırlıkları en az $\frac m2$'dir. O zaman $K = \frac2{m \ln 2}$ ile $D_t \le K |p^* - p_t|^2$ olur.

*Çarpan.* @eq:cpty-gain ve teoremin 1. maddesi gereğince $D_t - D_{t+1} \ge D(q^* \,\Vert\, q_t)$'dir. $t \ge t_0$ için bu en az $\kappa |p^* - p_t|^2 \ge \frac\kappa K D_t$'dir. Demek ki $\varrho = \max(\frac12, 1 - \frac\kappa K) < 1$ ile $D_{t+1} \le \varrho D_t$'dir. Uzaklık hiçbir zaman artmaz ve $D_0 \le \log |\mathcal{X}|$'tir. Demek ki $t \ge t_0$ için $D_t \le \varrho^{t - t_0} \log |\mathcal{X}|$ olur.

Kazanç ayrıca $C - \log Z_t \le D_t$ verir. $I(p_{t+1}, W) \ge \log Z_t$ ile $C - I(p_{t+1}, W) \le D_t$ elde ederiz. $c = \varrho^{-t_0 - 1} \log |\mathcal{X}|$ yazın. $t \ge t_0 + 1$ için $C - I(p_t, W) \le D_{t-1} \le c \, \varrho^t$'dir. $t \le t_0 + 1$ için hata en çok $C \le \log |\mathcal{X}| \le c \, \varrho^t$'dir.
:::

::: solution exr:cpty-convex
1. $X$'in dağılımı $p$ olsun ve $S$, doğanın $X$'ten bağımsız seçimi olsun. $(Y, S)$'yi gören okuyucunun kanalında $x$'in satırı, $\lambda W(y \mid x)$ ve $(1 - \lambda) V(y \mid x)$ sayılarından oluşur. Çıktı dağılımı $\lambda \, pW(y)$ ve $(1 - \lambda) \, pV(y)$ sayılarından oluşur. Her oranda $\lambda$ ve $1 - \lambda$ çarpanları sadeleşir. Demek ki $x$ harfi için ıraksama $\lambda D(W_x \,\Vert\, pW) + (1 - \lambda) D(V_x \,\Vert\, pV)$'dir ve @eq:cpty-mean gereğince
$$ I(X; Y, S) = \lambda I(p, W) + (1 - \lambda) I(p, V) \le \lambda C(W) + (1 - \lambda) C(V) . $$
$p$ üzerinden en büyük değer $C_2$'dir, bu yüzden ikinci eşitsizlik geçerlidir. Yalnızca $Y$'yi gören okuyucu $S$'yi unutur, bu yüzden @thm:mutu-data-processing gereğince $I(X; Y) \le I(X; Y, S) \le C_2$'dir. Sol tarafın en büyük değeri $C_1$'dir. Bu, $\lambda W + (1 - \lambda) V$ kanalının kapasitesidir, dolayısıyla $C(\lambda W + (1 - \lambda) V) \le \lambda C(W) + (1 - \lambda) C(V)$'dir.
2. $W$'nin satırları $(1, 0)$ ve $(\frac12, \frac12)$, $V$'ninkiler $(\frac12, \frac12)$ ve $(0, 1)$'dir. Ortalamanın satırları $(\frac34, \frac14)$ ve $(\frac14, \frac34)$'tür, bu yüzden $C_1 = 1 - h(\frac14) = 0.189$'dur. $C_2$ için $\frac12 (I(p, W) + I(p, V))$'nin en büyük değerine ihtiyacımız var. Bu, $p$'ye göre içbükeydir ve iki harf yer değiştirirse değişmez. Demek ki düzgün dağılım en iyidir. Simetri gereğince iki terimin de değeri 0.3113'tür ve $C_2 = 0.311$'dir. Sağ taraf $C(W) = C(V) = 0.322$'dir.
:::

::: solution exr:cpty-few-letters
Bütün en iyi dağılımlar arasında $p$, ağırlığı pozitif olan harflerinin sayısı en küçük olanlardan biri olsun. $S$ bu harflerin kümesi olsun ve $|S| > |\mathcal{Y}|$ olduğunu varsayalım. $x \in S$ olan $W_x$ satırları, boyutu $|\mathcal{Y}|$ olan bir uzayda $|\mathcal{Y}|$'den çok vektördür. Demek ki $\sum_{x \in S} c(x) W_x = 0$ olan ve hepsi birden 0 olmayan $c(x)$ sayıları vardır. $S$'nin dışında $c(x) = 0$ alın. Bu vektörün bileşenlerini toplayın: her satırın toplamı 1'dir, bu yüzden $\sum_x c(x) = 0$'dır. Demek ki bir $c(x)$ negatiftir.

$t \ge 0$ için $p(x) + t \, c(x)$ sayılarının toplamı 1'dir. $t$, bunlardan ilki 0 olana kadar 0'dan büyüsün. O zaman $p + tc$, pozitif ağırlıkları $p$'ninkinden az olan bir dağılımdır ve bu ağırlıkların hepsi $S$'nin harflerine aittir. Çıktı dağılımı $pW + t \cdot 0 = q^*$'dır. $S$'nin bütün harflerinin $q^*$'dan ıraksaması $C$'dir. @thm:cpty-kkt gereğince $p + tc$ dağılımı en iyidir. Bu, $p$'nin seçimiyle çelişir.
:::

::: solution exr:cpty-most-sources
$W$, @thm:cpty-redundancy içindeki gibi, satırları $W_\theta = p_\theta$ olan kanal olsun. Fikir, $r$'yi, $B$'nin dışındaki kaynaklar için iyi olan bir dağılımla karıştırmaktır. $\beta = w(B)$ olsun. $\beta = 0$ için ispatlanacak bir şey yoktur. Önce $0 < \beta < 1$ olsun. $w'$, $w$'nin $B$ dışındaki kaynaklara kısıtlanıp $1 - \beta$'ya bölünmüş hâli, $r'$ de onun çıktı dağılımı olsun. $m = \beta r + (1 - \beta) r'$ yazın. En iyi $w$ dağılımı için @lem:cpty-compensation gereğince
$$ R = I(w, W) \le \sum_\theta w(\theta) \, D(p_\theta \,\Vert\, m) . $$

$\theta \in B$ için $m(x) \ge \beta r(x)$ eşitsizliğini kullanırız. Demek ki $D(p_\theta \,\Vert\, m) \le D(p_\theta \,\Vert\, r) + \log \frac1\beta \le (1 - \varepsilon) R + \log \frac1\beta$'dır. $\theta \notin B$ için $m(x) \ge (1 - \beta) r'(x)$ eşitsizliğini kullanırız. Demek ki $D(p_\theta \,\Vert\, m) \le D(p_\theta \,\Vert\, r') + \log \frac1{1 - \beta}$'dır. $D(p_\theta \,\Vert\, r')$'nün $w'$ altındaki ortalaması, $w'$ girdi dağılımı için bilgidir ve bu en çok $R$'dir. Birlikte
$$ R \le \beta \Big( (1 - \varepsilon) R + \log \frac1\beta \Big) + (1 - \beta) \Big( R + \log \frac1{1 - \beta} \Big) , $$
yani $\varepsilon \beta R \le \beta \log \frac1\beta + (1 - \beta) \log \frac1{1 - \beta}$ elde ederiz. $s = \frac1{1 - \beta}$ ile $\ln s \le s - 1$ gereğince son terim en çok $\frac\beta{\ln 2} = \beta \log e$'dir. $\beta$'ya bölün. Bu, $\varepsilon R \le \log \frac{e}\beta$ verir ve iddia budur.

$\beta = 1$ için $w(\theta) > 0$ olan bütün kaynaklar $B$'dedir. O zaman $R \le \sum_\theta w(\theta) D(p_\theta \,\Vert\, r) \le (1 - \varepsilon) R$'dir, bu yüzden $R = 0$'dır ve iddia $1 \le e$ der.

$R$ büyükse sınır çok küçüktür. O zaman her $r$ dağılımı için, $w$ ile ölçüldüğünde, neredeyse bütün kaynakların maliyeti $(1 - \varepsilon) R$'den büyüktür. Demek ki bedelin nedeni birkaç kötü kaynak değildir ve hiçbir kod ailenin büyük bir kısmı için ondan kaçınamaz.
:::

::: solution exr:cpty-random-channels
Go'nun `math/rand/v2` paketindeki PCG üretecini $(7, 100)$ tohumuyla kullanıyoruz. Sayılar `examples/P5/capacity/` içinde kontrol edilir.

1. En küçük adım sayısı 39, ortadaki 191, en büyüğü 7253'tür.
2. 100 kanaldan yalnızca 8'inin, dört harfin hepsini kullanan en iyi bir dağılımı vardır. Onlar için adım sayıları 132 ile 1370 arasındadır. En yavaş 5 kanal en az 1529 adım gerektirir. Bunların her birinin, ıraksaması kapasiteden yalnızca biraz, 0.005'ten daha az, küçük olan kullanılmayan bir $x$ harfi vardır. Her adımda böyle bir harfin ağırlığı $2^{D(W_x \Vert q_t)}/Z_t$ ile çarpılır ve bu çarpan $2^{D(W_x \Vert q^*) - C}$'ye yakınsar. Üs 0'a yakınsa ağırlık yavaş azalır. Öteki 95 kanalın, bu kadar yakın olan kullanılmayan bir harfi yoktur.
:::

::: solution exr:cpty-lean-half
Mathlib, ikili entropinin $\ln 2$ değerini yalnızca $\frac12$'de aldığını ve $[0, \frac12]$ üzerinde kesin artan olduğunu bilir.

```lean
import Mathlib.Analysis.SpecialFunctions.BinaryEntropy
import Mathlib.Tactic

theorem bsc_capacity_eq_zero (p : ℝ) :
    1 - Real.binEntropy p / Real.log 2 = 0 ↔ p = 1 / 2 := by
  have h2 : Real.log 2 ≠ 0 := (Real.log_pos one_lt_two).ne'
  rw [sub_eq_zero, eq_comm, div_eq_one_iff_eq h2,
    Real.binEntropy_eq_log_two, one_div]

theorem bsc_capacity_lt {p q : ℝ} (hp : 0 ≤ p) (hpq : p < q)
    (hq : q ≤ 1 / 2) :
    1 - Real.binEntropy q / Real.log 2 <
      1 - Real.binEntropy p / Real.log 2 := by
  have hq' : q ≤ 2⁻¹ := by rwa [one_div] at hq
  have h : Real.binEntropy p < Real.binEntropy q :=
    Real.binEntropy_strictMonoOn ⟨hp, hpq.le.trans hq'⟩
      ⟨hp.trans hpq.le, hq'⟩ hpq
  have h2 : 0 < Real.log 2 := Real.log_pos one_lt_two
  exact sub_lt_sub_left (div_lt_div_of_pos_right h h2) 1
```
:::
