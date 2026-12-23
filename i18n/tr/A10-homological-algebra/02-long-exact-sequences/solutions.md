---
title: "Çözümler"
source: content/A10-homological-algebra/02-long-exact-sequences/solutions.md
source_hash: "180e58f0"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:lexh-opening
1. $H_0(C) = \mathbb{Z}/3$ ve $H_1(C) = 0$'dır. $2$ modülünde $3$ dönüşümü bir izomorfizmadır, dolayısıyla $C/2C$'nin homolojisi $0$'dır. $3$ modülünde dönüşüm $0$'dır, dolayısıyla $C/3C$'nin homolojisi iki derecede de $\mathbb{Z}/3$'tür.
2. Ranklar $1 - 0 + 0 = 1$, boyutlar $1 - 1 + 1 = 1$ verir. @prop:chcx-euler gereğince ikisi de terimlerin ranklarının alterne toplamıdır: $C_i$'nin rankı, $C_i/2C_i$'nin boyutudur.
:::

::: answer chk:lexh-sequence
1. $0$'dır. $a = 0$ alın. Bu, $H^i(C)$'deki tamlığın bir parçasıdır.
2. Komşuları $0$ olduğundan $\delta\colon H^i(C) \to H^{i+1}(A)$ her $i$ için bir izomorfizmadır.
3. Üç kompleks de asikliktir, dolayısıyla $\delta$, $0 \to 0$ morfizmasıdır.
:::

::: answer chk:lexh-bockstein
1. @eq:lexh-bockstein gereğince $H^3(C/4C) \cong (\mathbb{Z}/6)/4(\mathbb{Z}/6)$ ve $H^2(C/4C) \cong {}_4(\mathbb{Z}/6) = \{0, 3\}$'tür. İkisinin de mertebesi $\gcd(4, 6) = 2$'dir. Öteki gruplar $0$'dır.
2. Aksi hâlde $n\colon C \to C$ mono değildir. $C = \mathbb{Z}/2$ ve $n = 2$ için $C/2C = C$'dir, dolayısıyla $H^{-1}(C/2C) = 0$'dır. Ama ${}_2H^0(C) = \mathbb{Z}/2$'dir.
3. $dc = 4 \cdot 1$'dir, dolayısıyla $\delta[c] = 1$'dir ve $\delta\colon \mathbb{Z}/4 \to \mathbb{Z}/4$ bir izomorfizmadır. $\mathbb{Z}/4 \to H^1(C/4C) = \mathbb{Z}/4$ indirgemesi de bir izomorfizmadır. Demek ki $\beta$ bir izomorfizmadır.
:::

::: answer chk:lexh-cone
1. Bunlar $A[1]$ ve $A$'dır.
2. $\operatorname{cone}(f)$, $-2, -1, 0$ derecelerinde $\mathbb{Z} \xrightarrow{-2} \mathbb{Z} \to \mathbb{Z}/2$'dir. Asikliktir. $f$ bir homotopi denkliği olmadığından büzülebilir değildir. Bunu doğrudan da görürüz: $\mathbb{Z}/2$ üzerine olan dönüşümün kesiti yoktur.
3. O zaman $d^2(a, b) = (0,\ fda + dfa) = (0,\ 2fda)$'dır ve bu genel olarak $0$ değildir.
:::

::: answer chk:lexh-ses-cone
1. $0$'dır. $B/f(A)$ bölüm kompleksi $\operatorname{cone}(f)$'ye kuazi izomorftur ve bu asikliktir.
2. $\theta = rds = rsd = 0$'dır, dolayısıyla Abel kategorisi durumunda $\delta = 0$'dır.
3. $A = 0$ için silindir $B$'dir. $B = 0$ için, terimlerin sırası ve bir işaret farkıyla, $\operatorname{cone}(1_A)$'dır: terimler $A^i \oplus A^{i+1}$ ve $d(a, a') = (da - a',\ -da')$'dür. $B = 0$'a homotopi denk olduğundan büzülebilirdir.
:::

::: answer chk:lexh-rotation
1. Burada $f\colon 0 \to B$, $\operatorname{cone}(f) = B$ ve $\iota = 1_B$'dir. Teorem, $\operatorname{cone}(1_B)$'nin $0$'a homotopi denk olduğunu söyler.
2. $[\mathbb{Z}, C[i]] = H^i(C)$'dir. Demek ki dizi $0 \to H^{-1}(\operatorname{cone}(f)) \to \mathbb{Z} \xrightarrow{n} \mathbb{Z} \to H^0(\operatorname{cone}(f)) \to 0$'dır.
3. $X = A$ ve $n = 0$ alın. $[A, A] \to [A, B] \to [A, \operatorname{cone}(f)]$ bileşkesi $0$'dır ve $1_A$'yı $\iota f$'ye gönderir. Homotopi $s(a) = (a, 0)$'dır: $ds(a) + sd(a) = (-da, fa) + (da, 0) = (0, fa)$.
:::

::: answer chk:lexh-mayer-vietoris
1. O zaman $P = \ker f$'dir ve $f$ epidir. $0 \to \ker f \to B \to D \to 0$'ın uzun tam dizisini elde ederiz.
2. Şimdi $b = -e_{02}$ ve $c = -(e_{01} + e_{12})$ ile $z = b - c$'dir. Demek ki $db = v_0 - v_2$ ve $\delta[z] = [v_0 - v_2]$ olur. Sınıfın işareti değişir.
3. Uzun tam diziler gereğince bütün $i$'ler için $H^i(A) \cong H^i(B)$ ve $H^i(C/A) \cong H^i(C/B)$'dir.
:::

## Alıştırmalar

::: solution exr:lexh-mod-three
$H^0(C)/3H^0(C)$ bölüm grubu $\mathbb{Z}/3 \oplus \mathbb{Z}/3$'tür ve ${}_3H^0(C) = \{0, 3, 6\} \cong \mathbb{Z}/3$'tür. @eq:lexh-bockstein gereğince, ${}_3H^1(C) = 0$ olduğundan $H^0(C/3C) \cong (\mathbb{Z}/3)^2$ ve $H^{-1}(C/3C) \cong \mathbb{Z}/3$ olur. Öteki gruplar $0$'dır.
:::

::: solution exr:lexh-zero-map
$f = 0$ için diferansiyel $d(a, b) = (-da, db)$'dir. Bu, $A[1] \oplus B$'nin diferansiyelidir. @eq:lexh-cone-long dizisinde $H(f)$ morfizmaları $0$'dır, dolayısıyla dizi, içerme ve izdüşümle, $0 \to H^i(B) \to H^i(A[1]) \oplus H^i(B) \to H^{i+1}(A) \to 0$ kısa tam dizilerine ayrılır.
:::

::: solution exr:lexh-cone-iso
$h(a, b) = (f^{-1}b, 0)$ olsun. O zaman $dh(a, b) = (-df^{-1}b,\ b)$ ve $hd(a, b) = (f^{-1}(fa + db),\ 0) = (a + df^{-1}b,\ 0)$'dır. Toplam $(a, b)$'dir.
:::

::: solution exr:lexh-acyclic-term
Bütün $H^i(A)$'lar $0$'dır. Demek ki $H^i(B) \to H^i(C)$ her $i$ için bir izomorfizmadır ve $B \to C$ bir kuazi izomorfizmadır. Yalnızca $H^0(A)$ sıfırdan farklı olabiliyorsa $i \neq -1, 0$ için $H^i(B) \cong H^i(C)$'dir ve bir $0 \to H^{-1}(B) \to H^{-1}(C) \to H^0(A) \to H^0(B) \to H^0(C) \to 0$ tam dizisi vardır.
:::

::: solution exr:lexh-natural
$c\colon X \to C^i$ bir koçevrim olsun ve $p$, $b$ ve $a$'yı @eq:lexh-chase içindeki gibi seçin. İkinci dizinin morfizmaları için $f'$ ve $g'$ yazın. O zaman $\gamma c$, $C'$'nün bir koçevrimidir, $g'\beta b = \gamma gb = \gamma cp$ ve $f'\alpha a = \beta fa = \beta db = d\beta b$'dir. İkinci dizi için @prop:lexh-delta-formula gereğince $\delta'[\gamma c]p = [\alpha a] = H(\alpha)[a] = H(\alpha)\delta[c]p$ olur. $p$ epi olduğundan $\delta' H(\gamma)[c] = H(\alpha)\delta[c]$'dir. $c$ olarak, sınıfı epi olan $Z^i(C)$ içermesi alınınca iddia çıkar. $H^i$ bir funktör olduğundan öteki kareler değişmelidir.
:::

::: solution exr:lexh-homotopic-cones
1. $du(a, b) = (-d\alpha a,\ f'\alpha a + d\beta b + dta)$ ve $ud(a, b) = (-\alpha da,\ \beta fa + \beta db - tda)$ hesaplarız. Birinci bileşenler aynıdır. İkinci bileşenlerin farkı $(\beta f - f'\alpha - dt - td)a = 0$'dır. Ayrıca $u(0, b) = (0, \beta b)$'dir ve $u(a, b)$'nin birinci bileşeni $\alpha a$'dır.
2. $f - f' = dt + td$ olsun. $\alpha = 1$ ve $\beta = 1$ alın. O zaman $u(a, b) = (a,\ b + ta)$ bir $\operatorname{cone}(f) \to \operatorname{cone}(f')$ morfizmasıdır ve her derecede tersi $(a, b) \mapsto (a,\ b - ta)$'dır.
:::

::: solution exr:lexh-composite
$1_B \circ (fe) = f \circ e$ olduğundan $\alpha = e$ ve $\beta = 1_B$ ile kare değişmelidir. Demek ki $t = 0$ ile @exr:lexh-homotopic-cones gereğince $u(a', b) = (ea', b)$ bir $\operatorname{cone}(fe) \to \operatorname{cone}(f)$ morfizmasıdır. Her $X$ için, $fe$'nin ve $f$'nin @eq:lexh-hom-out uzun tam dizileri arasında bir morfizma verir. Bu morfizma, $A'$ ve $A$'lı terimlerde $[X, e[n]]$, $B$'li terimlerde birim dönüşümdür ve bunlar birebir ve örtendir. Beş lemması gereğince $[X, \operatorname{cone}(fe)] \to [X, \operatorname{cone}(f)]$ her $X$ için birebir ve örtendir. Yoneda lemması gereğince $u$, $\mathsf{K}(\mathcal{A})$'da bir izomorfizmadır. $gf$ için aynı biçimde $\alpha = 1_A$ ve $\beta = g$, dolayısıyla $u(a, b) = (a, gb)$ kullanın.
:::

::: solution exr:lexh-euler
1. Uzun tam dizide her grup öteki iki kompleksin iki grubunun arasında durur. Demek ki $\dim H^i(B) \leq \dim H^i(A) + \dim H^i(C)$'dir ve öteki ikisi için benzer sınırlar geçerlidir. Bu, sonluluğu verir. O zaman uzun tam dizi, sonlu boyutlu uzayların sınırlı bir tam kompleksidir. $H^i(A)$, $H^i(B)$ ve $H^i(C)$'yi $3i$, $3i + 1$ ve $3i + 2$ derecelerine koyun. @prop:chcx-euler gereğince boyutların alterne toplamı $0$'dır. $(-1)^{3i} = (-1)^i$ olduğundan bu, $\chi(A) - \chi(B) + \chi(C) = 0$ olduğunu söyler.
2. Madde 1'i @eq:lexh-cone-ses dizisine uygulayın. $\chi(A[1]) = \sum_i (-1)^i \dim H^{i+1}(A) = -\chi(A)$'dır.
:::

::: solution exr:lexh-filtered
1. $u_j\colon A_j \to B_j$ ve $v_j\colon B_j \to C_j$, kolimitler için $u$, $v$ yazın. Modüllerin kolimitinin altındaki küme, kümelerin kolimitidir, dolayısıyla @prop:lim-filtered-set uygulanır. $\operatorname{colim} A_j$'nin her elemanı bir $A_j$'den geldiğinden $vu = 0$'dır. $y \in \operatorname{colim} B_j$, $v(y) = 0$ eşitliğini sağlasın. Bir $y_j \in B_j$'den gelir ve $v_j(y_j)$, bir $j \to k$ morfizması altında bir $C_k$'de $0$ olur. $y_k$, $y_j$'nin $B_k$'deki görüntüsü olsun. O zaman $v_k(y_k) = 0$'dır, dolayısıyla $y_k = u_k(x_k)$ ve $x_k$'nin $x$ sınıfı için $y = u(x)$ olur.
2. $J \to \mathsf{Mod}_R$ funktörleri, tamlığın her $j$'de test edildiği bir Abel kategorisi oluşturur (@prop:abc-functor-category). Madde 1 gereğince ondan $\mathsf{Mod}_R$'ye giden $\operatorname{colim}$ funktörü iki yandan tamdır. Komplekslere giden bir $j \mapsto C_j$ funktörü, funktör kategorisinde, kohomolojisi $j \mapsto H^i(C_j)$ olan bir komplekstir. Demek ki @prop:chcx-exact-functors izomorfizmayı verir.
3. Madde 1 gereğince kısa tam dizilerin kolimiti bir kısa tam dizidir ve madde 2 grupları özdeşleştirir. $\delta$ için, $j$ indisli diziden kolimite giden morfizma için @prop:lexh-natural önermesini kullanın. Demek ki kolimitin $\delta$'sı, bir $H^i(C_j)$'den gelen her sınıf üzerinde $\delta_j$'lerin kolimitiyle aynıdır ve bunlar bütün sınıflardır.
:::

::: solution exr:lexh-two-of-three
@prop:lexh-natural gereğince morfizma, iki uzun tam dizinin değişmeli bir diyagramını verir. $\alpha$ ve $\gamma$ kuazi izomorfizmalar olsun. $H^{i-1}(C)$, $H^i(A)$, $H^i(B)$, $H^i(C)$, $H^{i+1}(A)$ beş teriminde, ortadaki dışında bütün yerlerde izomorfizmalar vardır, dolayısıyla @thm:chcx-five ortadakini verir. Öteki iki durum, $H^i(C)$'nin ve $H^i(A)$'nın çevresindeki beş komşuyu kullanır.

Örnek için $0$ derecesinde $0 \to \mathbb{Z}/2 \to \mathbb{Z}/4 \to \mathbb{Z}/2 \to 0$'ı ve üç grup üzerinde $2$ ile çarpmayı alın. Bu, $\mathbb{Z}/2$ üzerinde $0$'dır ve $\mathbb{Z}/4$'te $1$'i $2$'ye gönderir.
:::

::: solution exr:lexh-not-split
1. $s'$ ve $r'$ başka bir seçim olsun. O zaman $g(s' - s) = 0$'dır, dolayısıyla $u = rs'$ ile $s' - s = fr(s' - s) = fu$ olur. $fr' = 1 - s'g = fr - fug$'den $r' = r - ug$ elde ederiz. Tersine, bu formüller @eq:lexh-split eşitliklerini sağlar: örneğin $r's' = rs + rfu - ugs - ugfu = u - u = 0$'dır. @eq:lexh-ds gereğince $f\theta' = ds' - s'd = f\theta + f(du - ud)$'dir, dolayısıyla $\theta' = \theta + du - ud$ olur.
2. @eq:lexh-ds gereğince $s'$, ancak ve ancak $\theta' = 0$ ise, yani $\theta = -(du - ud) = d_{A[1]}u + ud$ ise $d$ ile değişmelidir. Bu, bir $C^i \to A[1]^{i-1}$ ailesi olarak okunan $u$'nun, $0$'dan $\theta$'ya bir homotopi olduğunu söyler.
3. Dizi, $f = 1_{\mathbb{Z}}$ için @eq:lexh-cone-ses dizisidir, dolayısıyla her derecede parçalanır. Komplekslerin bir dizisi olarak parçalansaydı $\operatorname{cone}(1_{\mathbb{Z}}) \cong \mathbb{Z} \oplus \mathbb{Z}[1]$'in kohomolojisi sıfırdan farklı olurdu. Ama bu büzülebilirdir.
:::

::: solution exr:lexh-hexagon
1. @thm:lexh-long-exact teoreminin ispatı $2$ modülündeki $i$ ile de geçerlidir: @eq:chcx-four-term ve yılan lemması yalnızca komşu derecelerdeki $d^2 = 0$'ı kullanır. $H^0(A) \to H^0(B) \to H^0(C) \to H^1(A) \to H^1(B) \to H^1(C) \to H^0(A)$ tam altıgenini elde ederiz.
2. Sonlu $G_1, \dots, G_6$ gruplarının bir tam altıgeninde $k_j$, $G_{j-1} \to G_j$'nin görüntüsünün mertebesi olsun. O zaman $k_7 = k_1$ ile $|G_j| = k_j k_{j+1}$'dir. Demek ki $|G_1||G_3||G_5| = k_1 \cdots k_6 = |G_2||G_4||G_6|$ olur. Yani $|H^0(A)|\,|H^0(C)|\,|H^1(B)| = |H^0(B)|\,|H^1(A)|\,|H^1(C)|$'dir ve bu, iddiadır.
3. $z_i$ ve $b_i$, $C^i$'deki çekirdeğin ve görüntünün mertebeleri olsun. O zaman $|C^0| = z_0 b_1$ ve $|C^1| = z_1 b_0$'dır. Demek ki $h(C) = (z_0/b_0)/(z_1/b_1) = z_0 b_1/(z_1 b_0) = |C^0|/|C^1|$ olur.
:::

::: solution exr:lexh-triple
Madde 1. Tamlık, $0 \to A \to A \to 0 \to 0$, $0 \to B \to C \to C/B \to 0$ ve $0 \to B/A \to C/A \to C/B \to 0$ sütunları için @lem:chcx-three-by-three lemmasının 1. maddesidir.

Madde 2. Değişmeli parçalar her $i$ için şunlardır. Her biri, ayraç içindeki, kısa tam dizilerin morfizmasından gelir; bu morfizma apaçık morfizmalardan oluşur.

1. $H^i(A) \to H^i(B) \to H^i(C)$, $H^i(A) \to H^i(C)$'dir ve $H^i(B) \to H^i(B/A) \to H^i(C/A)$, $H^i(B) \to H^i(C) \to H^i(C/A)$'dır ($A, B, B/A$'dan $A, C, C/A$'ya).
2. $H^i(B/A) \to H^i(C/A) \xrightarrow{\delta} H^{i+1}(A)$, $\delta\colon H^i(B/A) \to H^{i+1}(A)$'dır (aynı morfizma).
3. $H^i(C) \to H^i(C/A) \to H^i(C/B)$, $H^i(C) \to H^i(C/B)$'dir ve $H^i(C/A) \to H^i(C/B) \xrightarrow{\delta} H^{i+1}(B)$, $H^i(C/A) \xrightarrow{\delta} H^{i+1}(A) \to H^{i+1}(B)$'dir ($A, C, C/A$'dan $B, C, C/B$'ye).
4. $H^i(C/B) \xrightarrow{\delta} H^{i+1}(B) \to H^{i+1}(B/A)$, $\delta\colon H^i(C/B) \to H^{i+1}(B/A)$'dır ($B, C, C/B$'den $B/A, C/A, C/B$'ye). Bu, madde 1'deki $\delta$ hakkındaki iddiadır.

$\delta$'lı ifadeler, üç morfizmadan birinin birim morfizma olduğu @prop:lexh-natural önermesidir. Ötekiler, $H^i$ bir funktör olduğu için geçerlidir.
:::

::: solution exr:lexh-negative
1. $(u, v, w)$, $(f, \iota, -\pi)$'ye izomorf olsun. O zaman $(v, w, -u[1])$, aynı üç izomorfizmayla $(\iota, -\pi, -f[1])$'e izomorftur. $\iota$'nın negatif dizisi, @thm:lexh-rotation teoremindeki $\rho$ ile $(\iota, \pi, f[1])$'e izomorftur. Üçüncü nesne olan $A[1]$ üzerinde $-1$ izomorfizması, öteki ikisi üzerinde birim morfizmayla, $(\iota, \pi, f[1])$'den $(\iota, -\pi, -f[1])$'e götürür. Demek ki son dizi negatiftir.
2. Üçüncü morfizma $-H(\pi)H(\varphi)^{-1}$ olur ve @eq:lexh-sign gereğince bu $\delta$'dır.
3. $\operatorname{cone}(f)$ kompleksi, $-1$ ve $0$ derecelerinde $\mathbb{Z} \xrightarrow{3} \mathbb{Z}$'dir. Bir endomorfizma, $3x = 3y$ olan bir $(x, y)$ tam sayı ikilisidir, dolayısıyla $x = y$'dir. Bir homotopi bir $s$ tam sayısıdır ve $(3s, 3s)$ verir. Demek ki grup, $1$ tarafından üretilen $\mathbb{Z}/3$'tür. Aynı biçimde $[\mathbb{Z}, \operatorname{cone}(f)] = \mathbb{Z}/3$, $\iota$ tarafından ve $[\operatorname{cone}(f), \mathbb{Z}[1]] = \mathbb{Z}/3$, $\pi$ tarafından üretilir.

    $(\alpha, \beta, \gamma)$'nın $(f, \iota, \pi)$'den bir $(g, \iota', -\pi')$ dizisine bir izomorfizma olduğunu varsayın. @exr:lexh-homotopic-cones gereğince $u\iota = \iota'\beta$ ve $\pi'u = \alpha[1]\pi$ olan bir $u\colon \operatorname{cone}(f) \to \operatorname{cone}(g)$ vardır ve @exr:lexh-composite alıştırmasındaki gibi $u$, $\mathsf{K}(\mathsf{Ab})$'de bir izomorfizmadır. $\gamma' = u^{-1}\gamma$ alın. O zaman $\gamma'\iota = u^{-1}\iota'\beta = \iota$ ve $-\pi\gamma' = -\alpha[1]^{-1}\pi'\gamma = \pi$'dir. $k \in \mathbb{Z}/3$ ile $\gamma' = k \cdot 1$ yazın. Birinci eşitlik $k = 1$, ikincisi $k = -1$ verir. Bu bir çelişkidir.
:::

::: solution exr:lexh-couple
1. $D'$ üzerinde $p$'yi, $\rho'(px) = [\rho(x)]$'i ve $\delta'[e] = \delta(e)$'yi alın. $px = 0$ ise $x = \delta(e)$ ve $\rho(x) = \beta(e)$'dir, dolayısıyla $\rho'$ iyi tanımlıdır. $\beta(e) = 0$ ise $\delta(e) \in \ker \rho = pD$'dir ve $\delta$, $\operatorname{im} \beta$ üzerinde $0$'dır. Tamlık için: $\rho'(px) = 0$, $\rho(x) = \rho\delta(e)$, yani $x \in \delta(e) + pD$, yani $px \in p^2D$ demektir. Sonra, $\delta'[e] = 0$, $e = \rho(x)$ demektir. Son olarak $py = 0$ olan bir $y \in pD$, $\rho\delta(e) = 0$ olan $\delta(e)$'dir.
2. Smith normal biçimi gereğince $C$, $\mathbb{Z}$ ve $\mathbb{Z} \xrightarrow{m} \mathbb{Z}$ komplekslerinin bir toplamıdır, dolayısıyla $C$, $\mathbb{Z} \xrightarrow{p^k} \mathbb{Z}$ olsun. $e$ ve $x$ üreteçler olsun. $r$ adımının bileşkesi $e$'yi, $\delta(e) = p^{r-1}y$ olmak üzere, $\rho(y)$'nin sınıfına gönderir. Burada $\delta(e) = p^{k-1}x$'tir. $r < k$ için $y = p^{k-r}x$ alırız ve $\rho(y) = 0$'dır. Demek ki iki sınıf da kalır. $r = k$ için $y = x$ alırız ve $\rho(x) \neq 0$'dır.
3. $k$ adımının bileşkesinin rankı $\mathbb{Z}/p^k$ toplam terimlerinin sayısıdır ve bütün adımlarda kalan sınıflar $\mathbb{Z}$ toplam terimlerinden gelir. Demek ki adımlar $H(C)$'yi, mertebesi $p$ ile aralarında asal olan burulma farkıyla belirler.
:::

::: solution exr:lexh-realize
1. $A$ ve $C$, verilen uzayların $d = 0$ olan kompleksleri ve $\delta\colon C \to A[1]$ verilen morfizma olsun. $d(a, c) = (\delta c, 0)$ ile $B^i = A^i \oplus C^i$ alın. $0 \to A \to B \to C \to 0$ dizisi için $\theta = \delta$'dır, dolayısıyla bağlantı morfizması $\delta$'dır. Burada $H^i(B)$, $\operatorname{coker} \delta \oplus \ker \delta$'dır. Bu yerdeki verilen uzayın, bölüm uzayı $\ker \delta$ olan $\operatorname{coker} \delta$ alt uzayı vardır ve bir tümleyen, iki morfizmayla uyumlu bir izomorfizma verir.
2. $0 \to A \xrightarrow{f} B \to C \to 0$'dan geldiğini varsayın. $a \in A^1$ ve $y \in B^1$, sınıfları $H^1(A)$'yı ve $H^1(B)$'yi üreten koçevrimler olsun. O zaman $fa = 2y + db_0$'dır. $\mathbb{Z}/4$ üzerinde $4y = 0$'dır, dolayısıyla $2fa = 2db_0$ olur. Demek ki $z = (2a, -2b_0)$, $\operatorname{cone}(f)$'nin bir koçevrimidir ve $2z = 0$'dır. $H^1(A) = \mathbb{Z}/4$'teki $[2a]$ görüntüsü $0$ değildir. Ama $H^0(\operatorname{cone}(f)) \cong H^0(C) = \mathbb{Z}/4$, $H^1(A)$'ya $2$ ile gider, dolayısıyla mertebesi en çok $2$ olan her eleman $0$'a gider. Bu bir çelişkidir.
3. $A$, $0$ ve $1$ derecelerinde $\mathbb{Z} \xrightarrow{4} \mathbb{Z}$ olsun ve $B$, $0$ derecesindeki $\mathbb{Z}/2$ ile $A$'nın bir kopyasının toplamı olsun. $0$ derecesinde $f(a) = (a \bmod 2,\ 2a)$, $1$ derecesinde $f(a) = 2a$ olsun. $\operatorname{cone}(f)$'nin $0$ derecesindeki koçevrimleri, $b \in \mathbb{Z}$ ve $e \in \mathbb{Z}/2$ olan $(-2b, e, b)$'ler, kosınırları $(-4, 1, 2)$'nin katlarıdır. Demek ki $H^0$, $(-2, 0, 1)$ tarafından üretilen $\mathbb{Z}/4$'tür ve bu üretecin iki katı $H^0(B)$'nin görüntüsüdür. Üreteç $H^1(A)$'da $-2 = 2$'ye gider. $1$ derecesinde $\mathbb{Z}/(2, 4) = \mathbb{Z}/2$ buluruz. $0 \to A \to \operatorname{cyl}(f) \to \operatorname{cone}(f) \to 0$ dizisi iddiayı verir.

    Dizi, $\operatorname{Ext}^3(\mathbb{Z}/2, \mathbb{Z}/2)$'nin bir elemanını verir ve engel bu elemandır. $\mathbb{Z}$ üzerinde bütün $\operatorname{Ext}^3$'ler $0$'dır. $\mathbb{Z}/4$ üzerinde bu grubun mertebesi $2$'dir ve verilen dizi onun üretecidir.
:::

::: solution exr:lexh-compute-bockstein
$D_i$, $d\colon C^i \to C^{i+1}$'in tam sayı matrisi olsun. $p$ modülünde satır indirgemesiyle $H^i(C/pC)$'nin bir tabanını bulun ve her taban koçevrimini bir $c$ tam sayı vektörüne kaldırın. $D_i c$'nin bütün elemanları $p$ ile bölünür. $a = D_i c / p$'yi $p$ modülünde indirgeyin ve onu, $D_i$'nin sütunları modülünde, $H^{i+1}(C/pC)$'nin tabanında yazın. Bu, $\beta$'nın sütunudur. `examples/A10/lexh` içindeki `Bockstein` fonksiyonu bunu yapar ve testi rankı Smith normal biçimiyle karşılaştırır.
:::

::: solution exr:lexh-lean-cone
Homotopi kategorisinde kuazi izomorfizmalar, konisi asiklik olan morfizmalardır ve Mathlib bunu seçkin üçgenler için ifade eder.

```lean
import Mathlib

open CategoryTheory

example {V : Type*} [Category V] [Abelian V] {A B : CochainComplex V ℤ}
    (f : A ⟶ B) (h : (CochainComplex.mappingCone f).Acyclic) : QuasiIso f := by
  rw [← HomologicalComplex.mem_quasiIso_iff,
    ← HomotopyCategory.quotient_map_mem_quasiIso_iff,
    HomotopyCategory.quasiIso_eq_trW_subcategoryAcyclic]
  exact ObjectProperty.trW.mk _
    (HomotopyCategory.mappingCone_triangleh_distinguished f)
    ((HomotopyCategory.quotient_obj_mem_subcategoryAcyclic_iff_acyclic _).2 h)
```
:::
