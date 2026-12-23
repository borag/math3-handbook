---
title: "Çözümler"
source: content/N16-ergodic-theory/09-ornstein-theorem/solutions.md
source_hash: "5976b631"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:orn-opening
1. İkinci kaydırma. Onun sık görülen sembolünden oluşan $ooo$ kelimesinin olasılığı $\frac18$'dir. Birinci kaydırmada uzunluğu $3$ olan her kelimenin olasılığı $\frac1{64}$'tür.
2. $(\frac12, \frac14, \frac14)$ dağılımının entropisi $\frac12 \cdot 1 + \frac12 \cdot 2 = \frac32$ bittir.
3. Entropileri $\log 2$ ve $\log 4$'tür ve entropi bir değişmezdir (@prop:kse-invariant).
:::

::: answer chk:orn-isomorphism
1. Evet. $s(x, y) = (y, x)$ olsun. $e = \lfloor 2y \rfloor$ ile $B^{-1}(x, y) = (\frac{x + e}{2}, 2y - e) = sBs(x, y)$'dir. Demek ki $s$, $B$'den $B^{-1}$'e bir izomorfizmadır.
2. Her küme için, kümelerin bağıntısının bozulabileceği sıfır ölçülü bir küme vardır. Sayılabilir çoklukta sıfır ölçülü kümenin birleşimi sıfır ölçülü bir kümedir. $\mathcal{C}$'nin bütün kümeleri için birden alındığında birleşim uzayın tamamı olabilir.
3. Hayır. Bu $\varphi$ bir çarpan dönüşümüdür: $z_0$ verildiğinde, $-n \le i < n$ için $z_i + z_{i+1} \bmod 2$ değerleri ile $-n \le i \le n$ için $z_i$ değerleri birbirini belirler, dolayısıyla görüntünün bütün kelimelerinin olasılığı aynıdır. Ama $z$ ile bütün bitleri değiştirilmiş metnin görüntüsü aynıdır. Bütün bitlerin değiştirilmesi ölçüyü korur, dolayısıyla ölçüsü $1$ olan her küme böyle bir çift içerir. Demek ki $\varphi$, ölçüsü $1$ olan hiçbir küme üzerinde birebir değildir.
:::

::: answer chk:orn-meshalkin
1. Yalnızca $y_7$. $4$ yerindeki bit, $7$ yerindeki eşe taşınır ve $y_7$, $01$'den $11$'e değişir.
2. Sonraki parantez bir kapama parantezi ise eş $i + 1$ yerindedir; bunun olasılığı $\frac12$'dir. Eş ancak ve ancak sonraki üç tip açma, kapama, kapama ise $i + 3$ yerindedir; bunun olasılığı $\frac18$'dir.
3. O zaman $y_j$ ve $y_{j'}$ sembolleri bir biti paylaşırdı. Bağımsız olmazlardı ve görüntünün dağılımı bir çarpım olmazdı.
:::

::: answer chk:orn-codes
1. Evet, penceresi $3$'tür ve $f(x_{-3}, \dots, x_3) = x_3$'tür. Tersi $x_i \mapsto x_{i-3}$'tür, onun penceresi de $3$'tür.
2. $\frac12(\frac14 + 0 + \frac14) = \frac14$'tür.
3. $\delta$ uzaklık olsun. @prop:orn-dbar-entropy gereğince $k = 2$ ile $\log 2 - 0 \le H(\delta, 1 - \delta)$'dır. Sağ taraf, $\delta \ne \frac12$ için $\log 2$'den küçüktür. Demek ki $\delta = \frac12$'dir.
:::

::: answer chk:orn-joinings
1. Bir tek elemanı vardır: $X \times Y$'nin biricik noktasındaki nokta kütlesi.
2. $\mu \times \mu$ çarpımı ve $k \ge 0$ için $T^k$'nin grafikleri üzerindeki $\lambda_{T^k}$ ölçüleri. Bunlar farklıdır: $k < l$ ile $\lambda_{T^k} = \lambda_{T^l}$ ise hemen her yerde $T^l = T^k$'dir, dolayısıyla, $T^k$, $\mu$'yü koruduğu için, hemen her yerde $T^{l-k} = \mathrm{id}$'dir. Atom olmadığından, ölçüsü kesin olarak $0$ ile $\frac{1}{l-k}$ arasında olan bir $E$ kümesi vardır. $0 \le j < l - k$ olmak üzere $T^{-j}E$'lerin birleşimi değişmezdir ve ölçüsü kesin olarak $0$ ile $1$ arasındadır, dolayısıyla $T$ ergodik değildir.
3. $(x_i, y_i)$ ikilileri bağımsızdır ve dağılımları $(0.45, 0.45, 0.05, 0.05)$'tir. Demek ki entropi $1 + H(0.9, 0.1) = 1.469$ bittir.
:::

::: answer chk:orn-sinai
1. $(0, 1)$'deki bütün $r$'ler için. $H(r, 1 - r)$ entropisi en çok $\log 2$'dir ve $x_0$'a göre bölüntünün entropisi $\log 2$'dir, dolayısıyla 1. madde uygulanır.
2. Sonlu alfabeler için sonlu sayıda $(x_{-n}, \dots, x_n, y_0)$ kelimesi vardır. Demek ki $\{ y_0 \ne f(x_{-n}, \dots, x_n) \}$ kümesi silindirlerin sonlu bir birleşimidir ve hem açık hem kapalıdır. 3. adımda $J$'nin kompaktlığı için de sonlu alfabeler gerekir.
3. Yalnızca bir sembollü kaydırma, çünkü bir çarpanın entropisi en çok $0$'dır.
:::

::: answer chk:orn-ornstein
1. Evet. @exr:orn-square gereğince $(\frac12, \frac12)$'nin kaydırmasının karesi, bit ikililerinin kaydırmasıdır. Bunun için Ornstein'ın bir teoremi gerekmez.
2. İki koordinatın yer değiştirmesi, kaydırmayla değişmeli olan bir homeomorfizmadır. $\mu$ ile $\nu$'nün bir birleştirmesini $\nu$ ile $\mu$'nün bir birleştirmesine, değişmez kümeleri değişmez kümelere çevirir.
3. Hayır. @chk:orn-isomorphism içindeki $z_i + z_{i+1} \bmod 2$ dönüşümü ikiye birdir ve iki yan da $(\frac12, \frac12)$'nin kaydırmasıdır. Çarpan bir Bernoulli kaydırması ise teorem, başka bir dönüşümün bir izomorfizma olduğunu söyler.
:::

::: answer chk:orn-k
1. Hayır. Karıştırıcı değildir (@thm:wmx-mixing-examples), dolayısıyla @thm:orn-k-mixing onu dışlar.
2. $t$'nin, uzunluğu $\frac12$ olan bir yayda bulunduğu $(z, t)$ ikililerinin kümesi. Bölüntüsü yalnızca dönmeyi görür ve dönmenin entropisi $0$'dır.
3. Üçüncüsü. Burada $T$ tersinir olduğundan her $n$ için $T^{-n}\mathcal{B} = \mathcal{B}$'dir ve kesişim $\mathcal{B}$'dir.
:::

::: answer chk:orn-computing
1. $y_j$ sembolü yalnızca $x_j$'ye ve $j$ yerinden önceki parantezlere bağlıdır. Geri dönüş yolunda bir açma parantezinin biti, daha sonra gelen eşindedir. Bu yüzden geri dönüş yolu sağdan sola okur.
2. $n = 1$ için bloklar tek tek sembollerdir. @prop:orn-dbar-iid ispatı gereğince en ucuz bağlaşımda $\mathbb{P}(x_0 \ne y_0) = d_{TV}$'dir.
3. O zaman bütün blokların dağılımları aynıdır, dolayısıyla süreçler aynıdır.
:::

## Çözümler

::: solution exr:orn-two-three
Entropi onları ayırır: $\log 2$ ve $\log 3$. Ergodiklik, karıştırma ve $U_T$ operatörünün üniter dönüşümler farkıyla sınıfı ayırmaz. @thm:kpm-lebesgue gereğince ikisinin de sayılabilir Lebesgue spektrumu vardır.
:::

::: solution exr:orn-six
Örneğin $(\frac12, \frac14, \frac1{16}, \frac1{16}, \frac1{16}, \frac1{16})$. Bit cinsinden entropi $\frac12 \cdot 1 + \frac14 \cdot 2 + 4 \cdot \frac1{16} \cdot 4 = 2$'dir.
:::

::: solution exr:orn-spectral
$\varphi : X' \to Y'$ bir izomorfizma ve $f \in L^2(\nu)$ için $Wf = f \circ \varphi$ olsun. $\varphi_*\mu = \nu$ olduğundan $W$ normları korur. Örtendir, çünkü $g \in L^2(\mu)$, $g \circ \varphi^{-1}$'in görüntüsüdür. Demek ki $W$ üniterdir. Son olarak $W U_S f = f \circ S \circ \varphi = f \circ \varphi \circ T = U_T W f$'dir.
:::

::: solution exr:orn-six-brackets
Çiftler $(2, 3)$, $(4, 5)$ ve $(1, 6)$'dır. Demek ki $y = o \; o \; 01 \; o \; 00 \; 11$'dir. Geri dönüş: $6$ yerindeki kapama parantezinin bitleri $11$'dir. Kendi biti ikincisidir, eşi olan $1$ ise birincisini alır. Aynı biçimde $01$, $2$ numaralı yere $0$ bitini, $3$ numaralı yere $1$ bitini verir; $00$ ise $4$ ve $5$ numaralı yerlere $0$ verir. Bu, $(1 \; (0 \; )1 \; (0 \; )0 \; )1$ metnidir.
:::

::: solution exr:orn-product
$p$, $A$ üzerinde, $q$ da $B$ üzerinde bir dağılım olsun. $A^{\mathbb{Z}} \times B^{\mathbb{Z}}$'den $(A \times B)^{\mathbb{Z}}$'ye $((x_i), (y_i)) \mapsto ((x_i, y_i))$ dönüşümü birebir örtendir. Bir yandaki her sembol öbür yandaki her metnin bir sembolünün fonksiyonu olduğundan, iki yönde de ölçülebilirdir. Kaydırmalarla değişmelidir. $i \in F$ yerlerinde $(a_i, b_i)$ ikilileri bulunan bir silindirin ölçüsü iki yanda da $\prod_{i \in F} p(a_i)q(b_i)$'dir. Demek ki ölçüler aynıdır. İki hilesiz para için dağılım $(\frac14, \frac14, \frac14, \frac14)$'tür.
:::

::: solution exr:orn-square
$q = p^n$, $A^n$ üzerindeki çarpım dağılımı olsun. $\varphi(x)_i = (x_{in}, x_{in+1}, \dots, x_{in+n-1})$ dönüşümü $A^{\mathbb{Z}}$'den $(A^n)^{\mathbb{Z}}$'ye birebir örtendir ve iki yönde de ölçülebilirdir. Farklı $i$'lerin blokları farklı yerler kullanır, dolayısıyla bağımsızdırlar ve her birinin dağılımı $q$'dur. $\varphi(\sigma^n x)_i = \varphi(x)_{i+1}$'dir. Demek ki $\varphi$, $p^n$'nin kaydırmasına bir izomorfizmadır. Entropisi $H(p^n) = nH(p)$'dir; bu, @prop:kse-rules önermesinin 1. maddesiyle uyuşur.
:::

::: solution exr:orn-triangle
$\lambda_1$, $\mu$ ve $\nu$'nün, $\lambda_2$ de $\nu$ ve $\rho$'nun en iyi bir birleştirmesi olsun. $K = A^{\mathbb{Z}}$ olsun. Metinleri gerçek sayılarla kodluyoruz. $A = \{0, \dots, k - 1\}$ ve $i_1, i_2, \dots$, $\mathbb{Z}$'deki bütün yerlerin bir listesi olsun. $\sum_{j \ge 1} x_{i_j}(k + 1)^{-j}$ sayısının $k + 1$ tabanındaki basamakları $x_{i_1}, x_{i_2}, \dots$'dir. $k$ basamağı hiç ortaya çıkmaz, dolayısıyla farklı metinler farklı sayılar verir. Dönüşüm süreklidir, dolayısıyla $K$'den $\mathbb{R}$ içindeki kompakt bir kümeye bir homeomorfizmadır. Demek ki @thm:cexp-regular-exists düzenli koşullu dağılımlar verir: $\lambda_1$ için $y$ verildiğinde $x$'in $\kappa_1(y, dx)$ dağılımı ve $\lambda_2$ için $y$ verildiğinde $z$'nin $\kappa_2(y, dz)$ dağılımı.

$\tau$, $K^3$ üzerinde şu eşitliği sağlayan olasılık olsun:
$$ \int f \, d\tau = \int_K \int_K \int_K f(x, y, z) \, \kappa_1(y, dx) \, \kappa_2(y, dz) \, \nu(dy) . $$
@thm:cexp-disintegration gereğince $\tau$ altında $(x, y)$ ikilisinin dağılımı $\lambda_1$, $(y, z)$'ninki $\lambda_2$'dir.

$S$, üç metnin hepsi üzerindeki kaydırma ve $\tau_n = \frac1n \sum_{k<n} S^k_*\tau$ olsun. $\lambda_1$ ve $\lambda_2$ değişmez olduğundan her $\tau_n$ altında $(x, y)$ ve $(y, z)$ ikililerinin dağılımları $\lambda_1$ ve $\lambda_2$'dir. Kompaktlık gereğince bir alt dizi bir $\bar\tau$ ölçüsüne zayıf yakınsar. İkililerin dağılımları onda da aynıdır. $\bar\tau$ değişmezdir, çünkü $\tau_n$ ve $S_*\tau_n$ her küme üzerinde en çok $\frac2n$ kadar farklıdır. Demek ki $\bar\tau$ altında $(x, z)$'nin dağılımı, $\bar d(\mu, \rho)$'nun tanımındaki ölçülerden biridir ve
$$ \bar d(\mu, \rho) \le \bar\tau \{ x_0 \ne z_0 \} \le \bar\tau \{ x_0 \ne y_0 \} + \bar\tau \{ y_0 \ne z_0 \} = \bar d(\mu, \nu) + \bar d(\nu, \rho) . $$
:::

::: solution exr:orn-inverse
Parçayı boş bir yığınla sağdan sola okuyun. Bir $(b, b')$ kapama parantezinde $)b'$ yazın ve $b$'yi yığına koyun. Bir $o$ sembolünde yığının en üstündeki $b$ bitini alın ve $(b$ yazın. Yığın boşsa biti bilinmeyen bir açma parantezi yazın.

Yığın, okunmuş ve henüz eşi olmayan kapama parantezlerinin ilk bitlerini, en soldaki en üstte olmak üzere, tutar. $i$ yerindeki açma parantezinin eşi, $i$'nin sağında, aradaki bir parantezin kullanmadığı ilk kapama parantezidir. Bu, yığının en üstündekidir. Demek ki kural doğrudur. Bilinmeyen bitler, eşi parçadan sonra gelen açma parantezlerinin bitleridir. Bütün kapama parantezlerinin bitleri bilinir. Paketin `Decode` fonksiyonu bunu yapar.
:::

::: solution exr:orn-graph
$B \in \mathcal{B}$ ve $C \in \mathcal{C}$ için $B \times C$ ile $(B \cap \varphi^{-1}C) \times Y$ kümeleri, hemen hemen kesin olarak $y = \varphi(x)$ olduğundan, $\lambda$ için sıfır ölçülü bir küme kadar farklıdır. Demek ki
$$ \lambda(B \times C) = \lambda((B \cap \varphi^{-1}C) \times Y) = \mu(B \cap \varphi^{-1}C) = \lambda_\varphi(B \times C) . $$
Dikdörtgenler, çarpım σ-cebirini üreten bir π-sistemi oluşturur, dolayısıyla @thm:salg-uniqueness gereğince $\lambda = \lambda_\varphi$'dir. $B = X$ ile $\nu(C) = \mu(\varphi^{-1}C)$ elde ederiz.

$\lambda$ değişmez olduğundan $(Tx, Sy)$ ikilisinin dağılımı da $\lambda$'dır. Demek ki hemen hemen kesin olarak $Sy = \varphi(Tx)$'tir. Yine hemen hemen kesin olarak $Sy = S\varphi(x)$'tir. Dolayısıyla $\mu$'ye göre hemen hemen her $x$ için $\varphi(Tx) = S\varphi(x)$'tir. @def:mps-factor tanımından sonraki metne göre, standart bir uzayda bu, bir çarpan dönüşümü için yeter.

Ayrıca $x = \psi(y)$ ise hemen hemen her $x$ için $\psi(\varphi(x)) = x$'tir. Demek ki $\varphi$, ölçüsü $1$ olan bir küme üzerinde birebirdir. @def:orn-isomorphism tanımından sonraki metne göre $\varphi$, ölçüsü $1$ olan bir küme üzerinde bir izomorfizmadır ve tersi hemen her yerde $\psi$'dir.
:::

::: solution exr:orn-one-sided
$P = p^{\mathbb{N}}$ ve $Q = q^{\mathbb{N}}$, tek yönlü metinler üzerindeki ölçüler olsun. $\varphi : X' \to Y'$'nün, tersi $\psi$ olan bir izomorfizma olduğunu varsayın. $N$, $X'$'nün tümleyeni olsun. Bir $x$ metninin, $a \in A$ olmak üzere, dört $ax$ ters görüntüsü vardır. $ax \in N$ olan $x$'lerin kümesinin ölçüsü $P(N \cap [a]) / p(a) = 0$'dır. Demek ki hemen hemen her $x$ için $x$ noktası ve dört ters görüntüsü $X'$'ndedir. Aynı biçimde, $Q$'ya göre hemen hemen her $y$ için $y$ noktası ve beş ters görüntüsü $Y'$'ndedir. $\varphi_*P = Q$ olduğundan, birincinin $x$ için, ikincinin $y = \varphi(x)$ için geçerli olduğu bir $x$ vardır.

$\sigma x' = x$ ise $\sigma\varphi(x') = \varphi(x) = y$'dir. Demek ki $\varphi$, $x$'in ters görüntülerini $y$'ninkilerin içine götürür. Aynı biçimde $\psi$, $y$'nin ters görüntülerini $x$'inkilerin içine götürür, çünkü $Y'$ üzerinde $\psi\sigma = \sigma\psi$'dir. Bu iki dönüşüm birbirinin tersidir. Demek ki dört elemanlı bir kümeden beş elemanlı bir kümeye birebir örten bir eşleme vardır; bu bir çelişkidir.
:::

::: solution exr:orn-algebra
*$\Phi$ örten ise.* $B_1, B_2, \dots$ kümeleri $\mathcal{B}$'yi üretsin ve $X$'in noktalarını ayırsın. Her $i$ için $\Phi[C_i] = [B_i]$ olan bir $C_i \in \mathcal{C}$ vardır, dolayısıyla $B_i \mathbin{\triangle} \varphi^{-1}C_i$ sıfır ölçülü bir $N_i$ kümesidir. $N = \bigcup_i N_i$ olsun. $x, x' \notin N$ ve $\varphi(x) = \varphi(x')$ olsun. O zaman ancak ve ancak $\varphi(x) \in C_i$ ise $x \in B_i$'dir ve aynısı $x'$ için de geçerlidir. Demek ki $x$ ve $x'$ aynı $B_i$ kümelerindedir ve $x = x'$'dür. Dolayısıyla $\varphi$, $N$'nin dışında birebirdir. @def:orn-isomorphism tanımından sonraki metne göre, üzerinde $\varphi$'nin bir izomorfizma olduğu, ölçüsü $1$ olan bir küme vardır.

*$\varphi$ bir izomorfizma ise.* $\varphi : X' \to Y'$'nün ölçülebilir bir tersi olsun ve $\Phi[C] = [\varphi^{-1}C]$ olsun. Bu dönüşüm işlemleri ve ölçüyü korur ve $\varphi^{-1}S^{-1}C$ ile $T^{-1}\varphi^{-1}C$, sıfır ölçülü bir küme farkıyla, aynıdır. $B \in \mathcal{B}$ için $C = \varphi(B \cap X')$ kümesi, ölçülebilir $\varphi^{-1} : Y' \to X'$ dönüşümü altında $B \cap X'$'nün ters görüntüsüdür. Demek ki $C \in \mathcal{C}$ ve $\varphi^{-1}C = B \cap X'$'dür. Dolayısıyla $\Phi[C] = [B]$'dir ve $\Phi$ örtendir.
:::

::: solution exr:orn-rotations
$\theta(t) = (2t, 3t)$, $\mathbb{T}$ çemberinden $\mathbb{T}^2$'ye bir dönüşüm ve $\lambda = \theta_*m$ olsun. $\theta(t + \gamma) = \theta(t) + (2\gamma, 3\gamma)$'dır. Demek ki $\theta$, $\gamma$ kadar dönmeden, $\lambda$ ölçüsü ve iki dönmenin çarpımıyla $\mathbb{T}^2$'ye bir çarpan dönüşümüdür. $t \mapsto 2t$ ve $t \mapsto 3t$ dönüşümleri $m$'yi korur, dolayısıyla $\lambda$ bir birleştirmedir. Ergodik bir sistemin bir çarpanı ergodiktir, dolayısıyla $\lambda$ ergodiktir.

Çarpım değildir: $e^{2\pi i(3u - 2v)}$'nin integrali, $3 \cdot 2t = 2 \cdot 3t$ olduğundan, $\lambda$ için $1$, çarpım için $0$'dır. $u$ üzerinde bir grafiğin üstünde değildir. $t$ ve $t + \frac12$ noktaları aynı $u = 2t$'yi ve iki farklı değeri, $v = 3t$ ve $3t + \frac12$'yi verir. $v = \varphi(u)$ hemen hemen her $t$ için geçerli olsaydı, hemen hemen her $t$ için aynı anda hem $t$ hem $t + \frac12$ için geçerli olurdu; bu bir çelişkidir. $v$ üzerinde bir grafik için aynı biçimde $t$ ve $t + \frac13$'ü kullanın.
:::

::: solution exr:orn-positive
Önce, $T$ ergodiktir. $E$ değişmez ise $\xi = \{E, E^c\}$ için bütün $\xi_0^{n-1}$ ortak incelmeleri $\xi$'dir, dolayısıyla $h_\mu(T, \xi) = 0$'dır. Demek ki $H(\xi) = 0$'dır ve $\mu(E)$, $0$ ya da $1$'dir.

$T$'nin zayıf karıştırıcı olmadığını varsayın. @thm:wmx-eigenfunctions gereğince sabit olmayan, $f \circ T = cf$ olan bir $f$ özfonksiyonu vardır. $T$, $\mu$'yü koruduğundan $\lvert c \rvert = 1$'dir. $\lvert f \rvert$ fonksiyonu değişmezdir, dolayısıyla sabittir ve $\lvert f \rvert = 1$ alabiliriz. $\nu = f_*\mu$ olsun; bu, birim çember üzerinde $R(w) = cw$ altında değişmez olan bir ölçüdür. Demek ki $f$, $R$ ve $\nu$'nün sistemine bir çarpan dönüşümüdür.

Bu çarpanın entropisi $0$'dır. $c$ bir birim kök değilse $R$ irrasyonel bir dönmedir. Onun yalnız bir değişmez olasılığı, düzgün ölçü, vardır, dolayısıyla @ex:kse-rotation gereğince entropi $0$'dır. $c^k = 1$ ise $f^k$ değişmezdir, dolayısıyla sabittir ve $f$'nin en çok $k$ değeri vardır. O zaman $R$ sonlu sayıda noktayı permüte eder ve @exr:kse-permutation gereğince entropi $0$'dır.

$f$ sabit olmadığından $0 < \nu(D) < 1$ olan bir $D$ yayı vardır. $f^{-1}D$ ve tümleyenine $\xi$ bölüntüsü için $H(\xi) > 0$'dır. Ama $h_\mu(T, \xi) = h_\nu(R, \{D, D^c\}) = 0$'dır. Bu, varsayımla çelişir.

Son iddia için $\varphi$, $(Y, \nu, S)$'ye bir çarpan dönüşümü, $\eta$ da $Y$'nin $H(\eta) > 0$ olan sonlu bir bölüntüsü olsun. $\varphi^{-1}\eta$ bölüntüsünün hücrelerinin ölçüleri aynıdır, ortak incelmelerinki de öyledir. Demek ki $h_\nu(S, \eta) = h_\mu(T, \varphi^{-1}\eta) > 0$'dır.
:::

::: solution exr:orn-two-coins
İkinci kaydırmanın sembollerini $(a, b)$ bit ikilileri olarak yazın. İlk bitlere giden dönüşüm, $(\frac12, \frac12)$'nin kaydırmasına bir çarpan dönüşümüdür. Tersi yön olanaksızdır, çünkü $(\frac12, \frac12)$'nin kaydırmasının bir çarpanının entropisi en çok $\log 2 < \log 4$'tür (@prop:kse-invariant).

$k \in \mathbb{Z}$ için $\varphi_k(a, b)_i = a_i + b_{i+k} \bmod 2$ olsun. Kaydırmayla değişmelidir. $b$ metni verildiğinde görüntü, bazı bitleri belirli bir kurala göre değiştirilmiş $a$ metnidir, dolayısıyla bağımsız hilesiz bitlerin bir dizisidir. Demek ki $\varphi_k$, $(\frac12, \frac12)$'nin kaydırmasına bir çarpan dönüşümüdür. $k \ne l$ olsun. $\varphi_k(a, b)$ ile $\varphi_l(a, b)$'nin bağımsız olduğunu gösteriyoruz. $\lvert i \rvert \le n$ için $a_i + b_{i+k}$ ve $a_i + b_{i+l}$ bitleri, bağımsız hilesiz bitlerin toplamlarıdır. Bunların boş olmayan hiçbir kümesinin toplamı her durumda $0$ değildir. Gerçekten de $i$, ikisinden en az birinin kümede olduğu yerleri dolaşsın. Toplam hiçbir $a_i$ biti içermemelidir, dolayısıyla böyle her $i$ için ikisi de kümededir. O zaman toplam, $b_{i+k} + b_{i+l}$'lerin toplamıdır. Bu $i$'lerin en büyüğü için $b_{i + \max(k, l)}$ biti yalnızca bir kez ortaya çıkar, dolayısıyla toplam sabit değildir. Demek ki bu bitlerin boş olmayan her toplamı hilesizdir ve sonlu sayıdaki bit üzerindeki dağılımın, aşikâr olan dışında bütün karakterleri sıfır olur. Dolayısıyla dağılım düzgündür ve bitler bağımsızdır. $k$ ve $l$ için σ-cebirler, sıfır ölçülü kümeler farkıyla, aynı olsaydı, her birinin kümeleri kendinden bağımsız olur ve ölçüleri $0$ ya da $1$ olurdu. Bu, görüntünün $0$ yerindeki bitinin $0$ olduğu küme için yanlıştır.
:::

::: solution exr:orn-k-order
$k$ üzerinden tümevarım kullanın. $k = 1$ için ispatlanacak bir şey yoktur ve “$1$. mertebeden karıştırma” sözünü doğru bir ifade olarak okuruz. İddia $k - 1$ için doğru olsun ve $A_1, \dots, A_k \in \mathcal{B}$ ve $\varepsilon > 0$ olsun. @lem:indep-approximation gereğince $\mu(A_i \mathbin{\triangle} A'_i) < \varepsilon$ olan bir $m$ ve $A'_2, \dots, A'_k \in T^m\mathcal{K}$ kümeleri vardır. Her $A_i$'nin yerine $A'_i$ koyarsak iddianın iki tarafı da en çok $k\varepsilon$ değişir. Öyleyse $i \ge 2$ için $A_i \in T^m\mathcal{K}$ olsun.

$n_2 \ge m$ ile $n_2 < n_3 < \dots < n_k$ ve $C = T^{-n_2}A_2 \cap \dots \cap T^{-n_k}A_k$ olsun. $T^{-1}\mathcal{K} \subseteq \mathcal{K}$ olduğundan bu kümelerin her biri $T^{m - n_2}\mathcal{K} = \mathcal{G}_{n_2 - m}$'dedir, dolayısıyla $C$ de oradadır. @eq:orn-k-bound içindeki gibi
$$ \lvert \mu(A_1 \cap C) - \mu(A_1)\mu(C) \rvert \le \lVert \mathbb{E}[1_{A_1} \mid \mathcal{G}_{n_2 - m}] - \mu(A_1) \rVert_1 , $$
ve bu, $n_2 \to \infty$ iken $0$'a yakınsar. $T$, $\mu$'yü koruduğu için $\mu(C) = \mu(A_2 \cap T^{-(n_3 - n_2)}A_3 \cap \dots \cap T^{-(n_k - n_2)}A_k)$'dir. Bu zamanların boşlukları ilk zamanların boşluklarıdır, dolayısıyla tümevarımla $\mu(C) \to \mu(A_2) \cdots \mu(A_k)$ olur. Bu, iddiayı verir.
:::

::: solution exr:orn-roots
$H(p) = 0$ ise uzayın bir tek noktası vardır ve $R = \sigma$'dır. $H(p) > 0$ olsun ve $A$'nın $k$ sembolü olsun. $k$ sembol üzerindeki $(1 - s)\delta + s \cdot \text{düzgün}$ dağılımlarının entropileri $0$'dan $\log k \ge H(p)$'ye sürekli olarak gider. Demek ki olasılıkları pozitif olan ve $H(r) = \frac1n H(p)$ olan bir $r$ dağılımı vardır.

$X$, $r$'nin metinlerinin uzayı olsun. @exr:orn-square gereğince $(X, r^{\mathbb{Z}}, \sigma^n)$ sistemi, entropisi $H(p)$ olan $r^n$'nin kaydırmasına izomorftur. @thm:orn-ornstein gereğince $(X, r^{\mathbb{Z}}, \sigma^n)$'den $p$'nin kaydırmasına bir $\varphi : X' \to Y'$ izomorfizması vardır. $X'' = \bigcap_{j \in \mathbb{Z}} \sigma^{-j}X'$ olsun. Bu kümenin ölçüsü $1$'dir ve $\sigma X'' = X''$'dir. Ölçüsü yine $1$ olan $Y'' = \varphi(X'')$ üzerinde $R = \varphi \circ \sigma \circ \varphi^{-1}$ olsun. Bu, $Y''$'nin kendisine birebir örten, iki yönde de ölçülebilir bir dönüşümüdür ve $p^{\mathbb{Z}}$'yi korur. $Y''$ üzerinde $R^n = \varphi \circ \sigma^n \circ \varphi^{-1} = \sigma$'dır.
:::

::: solution exr:orn-finitary
*1. madde.* $0$ yerindeki parantez bir açma parantezi ise $y_0 = o$, $x_0$'dan bilinir. Demek ki $W = 0$'dır. Eşi $i < 0$ olan bir kapama parantezi ise $i, \dots, 0$ yerlerindeki tipler eşi gösterir, $i$ ve $0$ yerlerindeki bitler de $y_0$'ı verir. Daha küçük bir pencereyle $y_0$'ın ilk biti belirlenmez, çünkü pencere verildiğinde hilesizdir. Demek ki $W = \lvert i \rvert$'dir. @lem:orn-open gereğince $n \ge 1$ için $\mathbb{P}(W > n) = \frac12 u_n$'dir. Ters için, bir kapama parantezinde $x_0$, $y_0$'dan bilinir; bir açma parantezinde ise $j > 0$ yerindeki eşe ihtiyacımız vardır. Demek ki aynı dağılımla $W = j$'dir. Ortalama $\sum_{n \ge 0} \mathbb{P}(W > n)$'dir. $u_n$ yaklaşık $\sqrt{2/(\pi n)}$ olduğundan toplam sonsuzdur.

*2. madde.* $\lvert i \rvert \le n$ yerlerindeki bir $w$ kelimesi için, $w$'yi gösteren hemen hemen her $x'$ için $\varphi(x')_0 = b$ ise, bu kelime $\varphi$ için $b$ değerini *belirler* diyelim. Demek ki $\varphi$, ancak ve ancak hemen hemen her $x$ belirleyen bir kelime gösteriyorsa finiterdir. $\varphi$, $A^{\mathbb{Z}}$'den $B^{\mathbb{Z}}$'ye, $\psi$ de $B^{\mathbb{Z}}$'den $C^{\mathbb{Z}}$'ye gitsin ve ikisi de finiter olsun. Hemen hemen her $x$ için $y = \varphi(x)$ metni, $\lvert i \rvert \le n$ yerlerinde, $\psi$ için bir $c$ değerini belirleyen bir $w$ kelimesi gösterir. Bu $i$'lerin her biri için $\sigma^i x$ metni, $y_i$'yi belirleyen bir kelime gösterir. Bütün bu kelimeler $x$'in sonlu bir $\lvert i \rvert \le N$ penceresindedir. $x'$, bu pencerede $x$ ile aynı olsun. Böyle hemen hemen her $x'$ için $\varphi(x')$ metni $w$'yi gösterir. $w$'yi gösteren ve $\psi$'nin $0$ yerinde $c$ vermediği metinlerin kümesi, $\varphi_*\mu$ için sıfır ölçülü bir kümedir. Demek ki böyle hemen hemen her $x'$ için $\psi(\varphi(x'))_0 = c$'dir. Dolayısıyla $\psi \circ \varphi$ finiterdir. Bir $\varphi_1 \times \varphi_2$ çarpımı için iki pencereden büyük olanı alın.

*3. madde.* Meshalkin'in kodunun kendisiyle çarpımını alın. @exr:orn-product gereğince bu çarpım, $4 \cdot 4 = 16$ sembol üzerindeki düzgün dağılımın kaydırmasından, $q = (\frac12, \frac18, \frac18, \frac18, \frac18)$ ile $q \times q$'nun kaydırmasına gider. Bu dağılımın $25$ sembolü vardır: olasılığı $\frac14$ olan bir, $\frac1{16}$ olan sekiz ve $\frac1{64}$ olan on altı sembol. 2. madde gereğince dönüşüm ve tersi finiterdir.
:::

::: solution exr:orn-million
Paketin `TestFrequencies` testi bunu $1$ sabit tohumuyla yapar. Uzunluğu $3$ olan $999998$ kelimenin $998526$'sında bütün bitler bilinir. Bir sıklık ile olasılığı arasındaki en büyük fark $0.00036$'dır. $ooo$ kelimesinin sıklığı $0.12479$, olasılığı $0.125$'tir.

Bu olağan bir büyüklük müdür? İki $ooo$ kelimesi, $1$ uzaklığında $\frac1{16}$ olasılıkla, $2$ uzaklığında $\frac1{32}$ olasılıkla örtüşür. Demek ki sayılarının varyansı her yer için yaklaşık $\frac18 \cdot \frac78 + 2(\frac1{16} - \frac1{64}) + 2(\frac1{32} - \frac1{64}) = \frac{15}{64}$'tür. $10^6$ yer için sıklığın standart sapması $\sqrt{15/64} \cdot 10^{-3}$, yani yaklaşık $0.00048$'dir. $0.00021$ farkı bunun yarısından azdır.
:::

::: solution exr:orn-trans
```lean
import Mathlib.Dynamics.Ergodic.MeasurePreserving

open MeasureTheory

/-- Two maps that preserve the measures, are inverse to each other almost
everywhere and commute with the systems `T` and `S` almost everywhere. -/
def IsoSystems {X Y : Type*} [MeasurableSpace X] [MeasurableSpace Y]
    (μ : Measure X) (T : X → X) (ν : Measure Y) (S : Y → Y) : Prop :=
  ∃ (f : X → Y) (g : Y → X), MeasurePreserving f μ ν ∧ MeasurePreserving g ν μ ∧
    (∀ᵐ x ∂μ, g (f x) = x) ∧ (∀ᵐ y ∂ν, f (g y) = y) ∧ ∀ᵐ x ∂μ, f (T x) = S (f x)

theorem IsoSystems.trans {X Y Z : Type*} [MeasurableSpace X]
    [MeasurableSpace Y] [MeasurableSpace Z] {μ : Measure X} {ν : Measure Y}
    {ρ : Measure Z} {T : X → X} {S : Y → Y} {R : Z → Z}
    (h₁ : IsoSystems μ T ν S) (h₂ : IsoSystems ν S ρ R) : IsoSystems μ T ρ R := by
  obtain ⟨f, g, hf, hg, hgf, hfg, hT⟩ := h₁
  obtain ⟨f', g', hf', hg', hgf', hfg', hS⟩ := h₂
  refine ⟨f' ∘ f, g ∘ g', hf'.comp hf, hg.comp hg', ?_, ?_, ?_⟩
  · filter_upwards [hgf, hf.quasiMeasurePreserving.ae hgf'] with x h h'
    simp [h', h]
  · filter_upwards [hfg', hg'.quasiMeasurePreserving.ae hfg] with z h h'
    simp [h', h]
  · filter_upwards [hT, hf.quasiMeasurePreserving.ae hS] with x h h'
    simp [h, h']
```

Kod, Lean 4.36.0 ve Mathlib ile kontrol edildi. $f, g$ birinci izomorfizmaya, $f', g'$ ikinciye aitse yeni dönüşümler $f' \circ f$ ve $g \circ g'$'dür. $f$ ölçüleri koruduğundan, hemen hemen her $y$ için geçerli olan bir bağıntı, hemen hemen her $x$ için $y = f(x)$'te geçerlidir.
:::
