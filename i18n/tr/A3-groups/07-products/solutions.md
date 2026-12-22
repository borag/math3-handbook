---
title: Çözümler
source: content/A3-groups/07-products/solutions.md
source_hash: "67e7edee"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:sdp-external
1. $\mathbb{Z}/4$ içinde $2$ elemanının mertebesi 2'dir, $\mathbb{Z}/6$ içinde $3$ elemanının mertebesi 2'dir, bu yüzden $(2, 3)$ elemanının mertebesi $\operatorname{lcm}(2, 2) = 2$'dir. $((1\ 2\ 3), (1\ 2))$ ikilisinin mertebesi $\operatorname{lcm}(3, 2) = 6$'dır.
2. $\gcd(6, 35) = 1$, bu yüzden $\mathbb{Z}/6 \times \mathbb{Z}/35 \cong \mathbb{Z}/210$ devirlidir. $\gcd(6, 15) = 3$, bu yüzden $\mathbb{Z}/6 \times \mathbb{Z}/15$ grubunun her elemanının mertebesi $\operatorname{lcm}(6, 15) = 30 < 90$ sayısını böler ve grup devirli değildir.
3. $k \equiv 2 \pmod 3$ ve $k \equiv 3 \pmod 4$ olmalıdır. $3, 7, 11$ sayıları 4 modülünde $3$'e denktir ve bunlardan yalnızca $11$ sayısı 3 modülünde $2$'ye denktir. Demek ki $k = 11$.
:::

::: answer chk:sdp-internal
1. $\mathbb{Z}/12$ değişmeli olduğu için $\langle 4 \rangle = \{0, 4, 8\}$ ve $\langle 3 \rangle = \{0, 3, 6, 9\}$ normaldir. Yalnızca $0$ içinde kesişirler, bu yüzden toplamlarının $3 \cdot 4 = 12$ elemanı vardır ve toplam $\mathbb{Z}/12$ grubunun tamamıdır. Çarpım $\mathbb{Z}/3 \times \mathbb{Z}/4$ olur.
2. $\langle 3 \rangle = \{1, 3\}$ ve $\langle 5 \rangle = \{1, 5\}$ yalnızca $1$ içinde kesiştiği ve $3 \cdot 5 = 15 \equiv 7$ olduğu için $U(8) = \langle 3 \rangle \times \langle 5 \rangle$ olur. $\langle 3 \rangle$ ve $\langle 7 \rangle$ ikilisi de işe yarar.
3. @cor:act-order-p-squared gereğince mertebesi 4 olan bir grup değişmelidir ve mertebesi 2 olan bir grup devirlidir. Bu yüzden $H \times K$ değişmelidir, oysa $D_4$ değişmeli değildir, çünkü $s r s^{-1} = r^{-1} \neq r$.
:::

::: answer chk:sdp-semidirect
1. $(1, 1)(3, 1) = (1 + 2 \cdot 3, 2) = (0, 2)$ ve $(3, 1)(1, 1) = (3 + 2 \cdot 1, 2) = (5, 2)$. İki çarpım farklıdır, bu yüzden grup değişmeli değildir.
2. $y = 2x + 1$ eşitliğinden $x = 3(y - 1) = 3y + 2$ buluruz, çünkü 5 modülünde $3 \cdot 2 = 6 \equiv 1$. Demek ki ters dönüşüm $x \mapsto 3x + 2$'dir.
3. 9 modülünde $a^3 \equiv 1$ olmalıdır. $4^3 = 64 = 63 + 1$ ve $7^3 = 343 = 342 + 1$ olduğu ve öbür $2, 5, 8$ tersinir elemanlarının küpleri 9 modülünde $8, 8, 8$ olduğu için cevap $a \in \{1, 4, 7\}$'dir.
:::

::: answer chk:sdp-classify
1. 13 modülünde $3^3 = 27 \equiv 1$ ve $9^3 = 729 \equiv 1$, bu yüzden $a \in \{1, 3, 9\}$. $9 = 3^2$ olduğu için $3$ ve $9$ elemanları izomorf çarpımlar verir. $1$ elemanı $\mathbb{Z}/39$ devirli grubunu verir.
2. $15 = 3 \cdot 5$ için $3$ sayısı $5 - 1 = 4$ sayısını bölmez, bu yüzden tek bir grup vardır: $\mathbb{Z}/15$. $57 = 3 \cdot 19$ için $3$ sayısı $18$ sayısını böler, bu yüzden iki grup vardır.
3. $(1, 1)^2 = (1 + 7 \cdot 1, 0) = (0, 0)$. $(0, 1)^{-1} = (0, 1)$ olduğu için $(0, 1)(1, 0)(0, 1) = (7, 1)(0, 1) = (7, 0)$ buluruz. Demek ki $(0, 1)$ ile eşleme $(1, 0)$ elemanının tersini verir.
:::

::: answer chk:sdp-extensions
1. $\mathbb{Z}/9$ içindeki mertebesi 3 olan tek alt grup $\langle 3 \rangle$'tür. Bir tümleyen, $\langle 3 \rangle$ ile yalnızca $0$ içinde kesişen mertebesi 3 olan bir alt grup olurdu ve böyle bir alt grup yoktur.
2. Evet. $V$, $S_4$ içinde normaldir ve $H \cong S_3$ grubunun mertebesi 6'dır. $V$ içindeki $e$ dışındaki her eleman 4'ü hareket ettirir, bu yüzden $V \cap H = \{e\}$ ve $|VH| = 4 \cdot 6 = 24$. Demek ki $H$ bir tümleyendir ve $S_4 \cong V \rtimes S_3$.
3. Hiçbiri. Her durumda $|N| = 4$ ve $[G : N] = 2$ sayılarının ortak çarpanı 2'dir.
:::

::: answer chk:sdp-wreath
1. $|S_3 \wr S_2| = 6^2 \cdot 2 = 72$ ve $|\mathbb{Z}/3 \wr S_8| = 3^8 \cdot 8! = 6561 \cdot 40320 = 264\,539\,520$.
2. Çeyrek dönüş $e_1 \mapsto e_2$ ve $e_2 \mapsto -e_1$ eşlemesini yapar, matrisi $\begin{pmatrix} 0 & -1 \\ 1 & 0 \end{pmatrix}$'dir. $y = x$ doğrusuna göre yansıma $e_1$ ile $e_2$ elemanlarının yerini değiştirir, matrisi $\begin{pmatrix} 0 & 1 \\ 1 & 0 \end{pmatrix}$'dir.
3. $\sigma = (1\ 2\ 3)$ için @eq:sdp-shuffle, $\varphi_\sigma(1, 1, 0) = (0, 1, 1)$ verir, çünkü $\sigma(i)$ yeri, $i$ yerindeki bileşeni alır. Böylece çarpım $\big((1, 0, 0) + (0, 1, 1), \ \sigma\big) = \big((1, 1, 1), (1\ 2\ 3)\big)$ olur.
:::

## Alıştırmalar

::: solution exr:sdp-orders
1. @prop:sdp-order-lcm gereğince $(1, 1)$ elemanının mertebesi $\operatorname{lcm}(4, 6) = 12$, $(2, 3)$ elemanının mertebesi $\operatorname{lcm}(2, 2) = 2$, $(3, 2)$ elemanının mertebesi $\operatorname{lcm}(4, 3) = 12$'dir. Her mertebe $\operatorname{lcm}(4, 6)$ sayısını böldüğü için en büyük mertebe $12$'dir.
2. Hayır: $\mathbb{Z}/2 \times \mathbb{Z}/4$ grubunun her elemanının mertebesi en çok 4'tür. Evet: $\gcd(4, 9) = 1$, bu yüzden @thm:sdp-crt gereğince $\mathbb{Z}/4 \times \mathbb{Z}/9 \cong \mathbb{Z}/36$.
3. $((1\ 2\ 3), 1)$ elemanının mertebesi $\operatorname{lcm}(3, 2) = 6$'dır.
:::

::: solution exr:sdp-recognise
1. Evet. $\langle 2 \rangle$ grubunun mertebesi 5, $\langle 5 \rangle$ grubunun mertebesi 2'dir, ikisi de normaldir, $0$ içinde kesişirler ve toplamlarının 10 elemanı vardır. Demek ki $\mathbb{Z}/10 \cong \mathbb{Z}/5 \times \mathbb{Z}/2$.
2. Hayır. $K = \{0, 4\} \subseteq H$, bu yüzden $H \cap K = K$ ve $H + K = H \neq G$.
3. Hayır. $H \cap K = \{e\}$ ve $HK = S_3$, ama $K$ normal değildir: $(1\ 3)(1\ 2)(1\ 3) = (2\ 3) \notin K$.
4. Evet. $V_4$ değişmelidir, bu yüzden iki alt grup da normaldir, yalnızca $e$ içinde kesişirler ve $HK$ kümesinin 4 elemanı vardır.
:::

::: solution exr:sdp-small-semidirect
1. $(1, 1)(2, 1) = (1 + 2 \cdot 2, 2) = (0, 2)$ ve $(2, 1)(1, 1) = (2 + 2 \cdot 1, 2) = (4, 2)$.
2. $(0, 1)^k = (0, k)$, bu yüzden $(0, 1)$ elemanının mertebesi 4'tür. $(1, 1)$ için: $(1, 1)^2 = (1 + 2, 2) = (3, 2)$, $(1, 1)^3 = (3 + 4, 3) = (2, 3)$ ve $(1, 1)^4 = (2 + 8, 0) = (0, 0)$. Demek ki $(1, 1)$ elemanının mertebesi 4'tür.
3. $(1, 1)^{-1} = (1, 1)^3 = (2, 3)$. Test olarak $(1, 1)(2, 3) = (1 + 2 \cdot 2, 0) = (0, 0)$.
:::

::: solution exr:sdp-split-or-not
1. Parçalanır, tümleyen $\langle 3 \rangle = \{0, 3\}$ alt grubudur.
2. Parçalanır, tümleyen $\langle (0, 1) \rangle$ alt grubudur.
3. Parçalanmaz. Bir tümleyenin mertebesi 4 olurdu. Mertebesi 4 olan devirli alt gruplar $(1, 0)$, $(3, 0)$, $(1, 1)$ ya da $(3, 1)$ ile üretilir ve bunların her birinin karesi $(2, 0)$ olur. Mertebesi 4 olan diğer tek alt grup $\{(0, 0), (2, 0), (0, 1), (2, 1)\}$ kümesidir. Hepsi $(2, 0)$ elemanını içerir.
4. Parçalanmaz. Mertebesi 4 olan tek alt grup $\langle 2 \rangle$'dir ve bu grup $4$ elemanını içerir.
:::

::: solution exr:sdp-units-16
1. $U(16) = \{1, 3, 5, 7, 9, 11, 13, 15\}$. 5'in kuvvetleri $5, 9, 13, 1$ olduğu için $\langle 5 \rangle$ grubunun mertebesi 4'tür ve $-1 = 15 \notin \langle 5 \rangle$. Grup değişmelidir, bu yüzden iki alt grup da normaldir, yalnızca $1$ içinde kesişirler ve çarpımlarının $2 \cdot 4 = 8$ elemanı vardır.
2. $U(4) = \{1, 3\}$ ve $U(5)$, 2 ile üretilen mertebesi 4 olan devirli bir grup olduğu için $U(20) \cong U(4) \times U(5) \cong \mathbb{Z}/2 \times \mathbb{Z}/4$.
3. Evet. $U(15) \cong U(3) \times U(5) \cong \mathbb{Z}/2 \times \mathbb{Z}/4 \cong U(16)$.
:::

::: solution exr:sdp-dihedral-product
1. $r^2$ elemanının mertebesi $m$'dir ve $H = \{r^{2i}, r^{2i} s : 0 \leq i < m\}$ kümesinin $2m$ elemanı vardır. $\langle r^2 \rangle$ alt grubunun $H$ içindeki indeksi 2'dir ve $s r^2 s^{-1} = r^{-2}$. Demek ki $H = \langle r^2 \rangle \rtimes \langle s \rangle$ ve $s$ tersini alarak etki eder; @prop:sdp-dihedral ve @thm:sdp-internal-semidirect gereğince $H \cong D_m$.
2. $H$ alt grubunun indeksi 2'dir, bu yüzden @prop:hom-index-two gereğince normaldir. $r^m$ elemanı $r$ ile değişmelidir ve $r^{2m} = e$ olduğu için $s r^m s^{-1} = r^{-m} = r^m$. Demek ki $K$ merkezîdir, dolayısıyla normaldir. $r^m = r^{2i}$ olsaydı $2m$ sayısı $m - 2i$ sayısını bölerdi ve bu sayı tek sayıdır. Demek ki $r^m \notin H$ ve $H \cap K = \{e\}$.
3. $|HK| = 2m \cdot 2 = |D_n|$, bu yüzden $D_n$, $H$ ile $K$ gruplarının iç direkt çarpımıdır ve @thm:sdp-internal-direct gereğince $D_n \cong D_m \times \mathbb{Z}/2$. $m$ çift olduğunda $r^m$, $r$ elemanının çift bir kuvvetidir, bu yüzden $K \subseteq H$.
:::

::: solution exr:sdp-compute
1. `TestTwelve` testi mertebesi 1 olan bir, mertebesi 2 olan bir, mertebesi 3 olan iki, mertebesi 4 olan altı ve mertebesi 6 olan iki eleman bulur. Merkez $\{(0, 0), (0, 2)\}$ kümesidir ve mertebesi 2'dir.
2. $\mathbb{Z}/12$ grubunun mertebesi 12 olan bir elemanı vardır. $\mathbb{Z}/6 \times \mathbb{Z}/2$ grubunun mertebesi 2 olan üç elemanı vardır. $D_6$ grubunun mertebesi 2 olan yedi elemanı vardır. $A_4$ grubunun mertebesi 2 olan üç, mertebesi 3 olan sekiz elemanı vardır. $G$ grubunun mertebesi 2 olan tek bir elemanı vardır, bu yüzden bunlardan hiçbiri değildir.
3. $(0, 1)^k = (0, k)$, bu yüzden $(0, 1)$ elemanının mertebesi 4'tür. Her $(n, h)$ için $(n, h)(0, 2) = (n, h + 2)$ ve $(0, 2)(n, h) = ((-1)^2 n, h + 2) = (n, h + 2)$.
:::

::: solution exr:sdp-aut-v4
1. Bir otomorfizma mertebeleri korur, bu yüzden mertebesi 2 olan üç elemanı kendi içlerine gönderir. Bu görüntülerle belirlenir, bu yüzden $\operatorname{Aut}(V_4)$, $S_3$ içine gömülür. Tersine, $\{a, b, c\}$ kümesinin farklı iki elemanının çarpımı üçüncüsüdür. $\pi(e) = e$ olan bir $\pi$ permütasyonu bu kuralı korur, bu yüzden bir homomorfizmadır. Dolayısıyla $\operatorname{Aut}(V_4) \cong S_3$.
2. @chk:sdp-extensions gereğince $S_4 \cong V \rtimes_\varphi H$ ve $H$, 4'ün sabitleyeni olup eşlemeyle etki eder. $h \in H$ elemanı $(1\ 2)(3\ 4)$ ile değişmeliyse $(h(1)\ h(2))(h(3)\ 4) = (1\ 2)(3\ 4)$ olur, bu yüzden $h(3) = 3$. Aynı biçimde $h$, 2 ve 1'i sabitler, yani $h = e$. Demek ki $H \to \operatorname{Aut}(V)$ birebirdir ve iki grubun da mertebesi 6 olduğu için örtendir.
:::

::: solution exr:sdp-wreath-action
1. $(e, e)$ birimi her noktayı sabitler. İki eleman için,
$$ (g, \sigma) \cdot \big((g', \tau) \cdot (i, x)\big) = (g, \sigma) \cdot (\tau(i), g'_{\tau(i)} x) = (\sigma\tau(i), \ g_{\sigma\tau(i)} \, g'_{\tau(i)} x) . $$
$(g \, \varphi_\sigma(g'), \sigma\tau)$ çarpımının $\sigma\tau(i)$ yerindeki bileşeni $g_{\sigma\tau(i)} \, g'_{\sigma^{-1}\sigma\tau(i)} = g_{\sigma\tau(i)} \, g'_{\tau(i)}$'dir, bu yüzden aynı noktayı verir.
2. $(g, \sigma)$ her noktayı sabitliyorsa her $i$ için $\sigma(i) = i$ olur, yani $\sigma = e$ ve her $x$ için $g_i x = x$ olur; $G$ sadık etki ediyorsa $g_i = e$ bulunur.
3. $\mathbb{Z}/2 = S_2$ iki nokta üzerinde sadık etki eder, bu yüzden $\mathbb{Z}/2 \wr S_n$, $2n$ nokta üzerinde sadık etki eder. `TestHyperoctahedral` testinde $i$. kopya $\{e_i, -e_i\}$ ikilisidir.
:::

::: solution exr:sdp-normal-sylow
$Q$, mertebesi $q^b$ olan bir Sylow $q$-alt grubu olsun. Lagrange teoremi uyarınca $|P \cap Q|$ hem $|P|$ hem $q^b$ sayısını böler, bu yüzden $P \cap Q = \{e\}$. $P$ normal olduğu için $PQ$ bir alt gruptur ve @prop:cos-product-formula gereğince mertebesi $|P||Q| = |G|$'dir. Demek ki $Q$ bir tümleyendir. $|G| = p^a q$ için $G \cong P \rtimes \mathbb{Z}/q$.
:::

::: solution exr:sdp-cube-rotations
1. $-I$ her matrisle değişmelidir ve $\det(-I) = (-1)^3 = -1$.
2. $R$, $\det \colon B_3 \to \{\pm 1\}$ dönüşümünün çekirdeğidir, bu yüzden indeksi 2 olan normal bir alt gruptur. $\{I, -I\}$ alt grubu merkezîdir, bu yüzden normaldir. $\det(-I) = -1$ olduğu için $R$ ile yalnızca $I$ içinde kesişir. Demek ki $|R \{\pm I\}| = 24 \cdot 2 = 48 = |B_3|$ ve @def:sdp-internal-direct sağlanır.
3. @thm:sdp-internal-direct gereğince $B_3 \cong R \times \mathbb{Z}/2 \cong S_4 \times \mathbb{Z}/2$.
:::

::: solution exr:sdp-rubik-positions
1. Evet: bükülmelerin toplamı $3 \equiv 0$ olur ve başka hiçbir şey değişmez.
2. Evet: çevirmelerin toplamı 2 modülünde $12 \equiv 0$ olur. Bu konum süper çevirme olarak bilinir.
3. Hayır: köşe permütasyonu tek permütasyondur ve kenar permütasyonu çift permütasyondur.
4. Evet: iki permütasyon da tek permütasyondur, bükülmeler ve çevirmeler 0'dır.
:::

::: solution exr:sdp-coprime-split
1. $G$ değişmelidir, bu yüzden $(gh)^m = g^m h^m$ olur ve $H$ çarpımlar ve terslerle kapalıdır; $K$ da öyledir. $g \in H \cap K$ ise $g$ elemanının mertebesi $\gcd(m, n) = 1$ sayısını böler, bu yüzden $g = e$.
2. $g = g^{um + vn} = g^{um} g^{vn}$. $(g^{um})^n = (g^{mn})^u = e$ ve @prop:grp-order-divides gereğince $(g^{vn})^m = e$ olduğu için $g^{um} \in K$ ve $g^{vn} \in H$.
3. Bir $p$ asalı $|H|$ sayısını bölüyorsa Cauchy teoremi mertebesi $p$ olan bir $h \in H$ verir. O zaman $p$ sayısı $m$ sayısını böler. Demek ki $|H|$ sayısının asal çarpanları yalnızca $m$'nin asal çarpanlarıdır ve $|K|$ sayısının asal çarpanları yalnızca $n$'nin asal çarpanlarıdır. $H \cap K = \{e\}$ ve $HK = G$ olduğu için $|H||K| = mn$ ve dolayısıyla $|H| = m$ ve $|K| = n$.
:::

::: solution exr:sdp-projection
$n \in N$ ve $h \in H$ için,
$$ (n, e)(e, h)(n, e)^{-1} = (n, h)(n^{-1}, e) = (n \, \varphi_h(n)^{-1}, h) . $$
Bu eleman, ancak ve ancak $\varphi_h(n) = n$ ise $\{(e, h)\}$ kümesinde yer alır. Demek ki 2, 1'i gerektirir. $\varphi$ aşikâr ise çarpım bileşen bileşen alınır ve $(n, k)(e, h)(n, k)^{-1} = (e, khk^{-1})$ olur, bu yüzden 1, 2'yi gerektirir. İzdüşüm için $(n_1, h_1)(n_2, h_2) = (n_1 \varphi_{h_1}(n_2), h_1 h_2)$ ve görüntüsü $n_1 \varphi_{h_1}(n_2)$, ancak ve ancak $\varphi$ aşikâr ise bütün seçimler için $n_1 n_2$'ye eşittir. Demek ki 1 ve 3 denktir. $N$'nin kopyası her zaman normaldir, iki kopya $(e, e)$ içinde kesişir ve çarpımları $G$'dir. @def:sdp-internal-direct gereğince $G$, ancak ve ancak $H$'nin kopyası normal ise, yani $\varphi$ aşikâr ise onların iç direkt çarpımıdır.
:::

::: solution exr:sdp-eight-by-two
1. $(n, 1)(n, 1) = (n + a n, 1 + 1) = ((1 + a)n, 0)$.
2. $N$ içinde mertebesi 2 olan tek eleman $(4, 0)$'dır. Bir $(n, 1)$ elemanının mertebesi, 8 modülünde $(1 + a)n \equiv 0$ ise 2'dir. $a = 1$ ve $a = 5$ için bu, $2n \equiv 0$ ya da $6n \equiv 0$ anlamına gelir, yani $n \in \{0, 4\}$. $a = 3$ için $4n \equiv 0$ anlamına gelir, yani $n$ çifttir. $a = 7$ için $n$ sayısının 8 değerinin hepsinde sağlanır. Sayılar $3, 5, 3, 9$'dur.
3. $a = 1$ için grup değişmelidir ve merkezin 16 elemanı vardır. $a \neq 1$ olsun. O zaman $(m, 1)(1, 0) = (m + a, 1)$ ve $(1, 0)(m, 1) = (1 + m, 1)$ farklıdır, bu yüzden hiçbir $(m, 1)$ merkezî değildir. $(m, 0)$ elemanı $N$ ile değişmelidir ve $(0, 1)(m, 0) = (am, 1)$, oysa $(m, 0)(0, 1) = (m, 1)$. Demek ki $(m, 0)$, 8 modülünde $(a - 1)m \equiv 0$ ise merkezîdir. Bu, $a = 3$ için 2, $a = 5$ için 4 ve $a = 7$ için 2 eleman verir.
4. (merkez, mertebesi 2 olan eleman sayısı) ikilileri $(16, 3)$, $(2, 5)$, $(4, 3)$ ve $(2, 9)$'dur ve hepsi farklıdır.
:::

::: solution exr:sdp-many-factors
$i \neq j$ için $H_i \cap H_j$, $H_i \cap \prod_{l \neq i} H_l = \{e\}$ içinde yer alır, bu yüzden @lem:sdp-commute gereğince $H_i$ ve $H_j$ elemanları birbiriyle değişmelidir. Dolayısıyla dönüşüm bir homomorfizmadır ve $G = H_1 \cdots H_k$ olduğu için örtendir. $h_1 \cdots h_k = e$ ise $h_i$ öne alındıktan sonra $h_i^{-1} = \prod_{l \neq i} h_l$ olur. Demek ki $h_i \in H_i \cap \prod_{l \neq i} H_l$ ve $h_i = e$. Çekirdek aşikârdır. $V_4 = \{e, a, b, c\}$ içinde $\langle a \rangle$, $\langle b \rangle$ ve $\langle c \rangle$ alt grupları ikişer ikişer $e$ içinde kesişir, ama $\langle a \rangle \times \langle b \rangle \times \langle c \rangle$ grubunun 8 elemanı vardır ve $V_4$ grubunun 4 elemanı vardır.
:::

::: solution exr:sdp-sylow-symmetric
1. Eşleme noktaları yeniden adlandırır: $d a d^{-1} = (d(1)\ d(2)\ d(3)) = (4\ 5\ 6) = b$ ve aynı biçimde $d b d^{-1} = c$ ve $d c d^{-1} = a$. $a$, $b$, $c$ 3-devirleri ayrıktır, bu yüzden $N = \langle a, b, c \rangle \cong (\mathbb{Z}/3)^3$ ve $d$, $N$'yi normaller. $N$'nin elemanları her bloğu korur, oysa $d$ ve $d^2$ blokları hareket ettirir, bu yüzden $N \cap \langle d \rangle = \{e\}$. $d$ ile eşleme, @eq:sdp-shuffle içindeki gibi koordinatları blokların 3-devri boyunca kaydırır. @thm:sdp-internal-semidirect gereğince $P \cong \mathbb{Z}/3 \wr \mathbb{Z}/3$.
2. $|P| = 3^3 \cdot 3 = 81$. $9!$ içinde $3$ ve $6$ çarpanları birer 3, $9$ çarpanı iki 3 verir, bu yüzden $3^4$, $9!$ sayısını bölen en büyük 3 kuvvetidir.
3. Önce $d$, sonra $a$ uygulayın: $1 \mapsto 4 \mapsto 7 \mapsto 2 \mapsto 5 \mapsto 8 \mapsto 3 \mapsto 6 \mapsto 9 \mapsto 1$. Demek ki $ad = (1\ 4\ 7\ 2\ 5\ 8\ 3\ 6\ 9)$.
4. $N$'nin bir $(t, e)$ elemanı, ancak ve ancak karıştırma $t$ elemanını sabitliyorsa, yani $t = (i, i, i)$ ise $d$ ile değişmelidir; bunlar $abc$ elemanının kuvvetleridir. $\sigma \neq e$ olan bir $(t, \sigma)$ elemanı merkezî değildir: $(t, \sigma)(s, e) = (t + \varphi_\sigma(s), \sigma)$ ve $(s, e)(t, \sigma) = (s + t, \sigma)$, $\varphi_\sigma(s) \neq s$ olduğunda farklıdır; örneğin $s = (1, 0, 0)$ için.
:::

::: solution exr:sdp-order-eight
1. Her $x$ için $x^2 = e$ ise $xy = (xy)^{-1} = y^{-1} x^{-1} = yx$ olur, bu yüzden $G$ değişmelidir. O zaman $G$, $\mathbb{Z}/2$ üzerinde boyutu 3 olan bir vektör uzayıdır, bu yüzden $G \cong (\mathbb{Z}/2)^3$.
2. $N = \langle a \rangle$ alt grubunun indeksi 2'dir, bu yüzden normaldir ve $G = N \cup bN$. $b$ ile eşleme, $a$ elemanını $N$ içindeki mertebesi 4 olan bir elemana, yani $a$ ya da $a^{-1}$ elemanına götürür. $G/N$ grubunun mertebesi 2 olduğu için $b^2 \in N$. $b^2 = a^{\pm 1}$ ise $b$ elemanının mertebesi 8 olur ve bu durum daha önce ele alındı. Demek ki $b^2 \in \{e, a^2\}$.
3. $bab^{-1} = a$ ve $b^2 = e$ ise $G = \langle a \rangle \times \langle b \rangle \cong \mathbb{Z}/4 \times \mathbb{Z}/2$. $bab^{-1} = a$ ve $b^2 = a^2$ ise $G$ değişmelidir ve $(ab)^2 = a^2 b^2 = a^4 = e$, bu yüzden $ab$, ilk durumdaki $b$ için yeni bir seçimdir. $bab^{-1} = a^{-1}$ ve $b^2 = e$ ise @prop:sdp-dihedral gereğince $G \cong \mathbb{Z}/4 \rtimes \mathbb{Z}/2 \cong D_4$. $bab^{-1} = a^{-1}$ ve $b^2 = a^2$ ise $a \mapsto i$, $b \mapsto j$ eşlemesi $Q_8$ grubuna bir izomorfizma verir, çünkü $j i j^{-1} = -i$ ve $j^2 = -1 = i^2$.
:::

::: solution exr:sdp-schur-zassenhaus-abelian
1. $s_Q$ ve $t_Q$ aynı yan kümede yer aldığı için $s_Q t_Q^{-1}$, $N$ içindedir. $N$ değişmeli olduğundan $\prod_Q s_Q t_Q^{-1} \cdot \prod_Q t_Q u_Q^{-1} = \prod_Q s_Q u_Q^{-1}$. $N$ normal olduğu için $nS$ kümesinin $n s_Q$ elemanı $n s_Q N = Q$ yan kümesindedir, bu yüzden $d(nS, S) = \prod_Q n = n^k$.
2. $gQ$ yan kümesi $g s_Q$ elemanını içerir, bu yüzden $gS$ bir transversaldir. O zaman $d(gS, gT) = \prod_Q g s_Q t_Q^{-1} g^{-1} = g \, d(S, T) \, g^{-1}$, çünkü $g$ ile eşleme $N$ grubunun bir otomorfizmasıdır. 1. madde uyarınca bağıntı bir denklik bağıntısıdır ve $g$, denk transversalleri denk transversallere götürür.
3. $n \mapsto n^k$ dönüşümü, değişmeli $N$ grubunun bir homomorfizmasıdır. $n^k = e$ ise $n$ elemanının mertebesi $\gcd(k, m) = 1$ sayısını böler. Demek ki $N$ üzerinde birebir örtendir. $S$ ve $T$ transversalleri için $d(nS, T) = n^k d(S, T)$ ve bu, tek bir $n$ için $e$ olur. Demek ki tek bir $n$, $S$ sınıfını $T$ sınıfına götürür.
4. 3\. madde uyarınca $|N| = m$ sınıf vardır ve $G$ bunlar üzerinde geçişli etki eder. Bir sınıfın sabitleyeni $H$'nin mertebesi, yörünge-sabitleyen teoremi uyarınca $|G|/m = k$'dır ve $N$ serbest etki ettiği için $H \cap N = \{e\}$. Demek ki $|HN| = km = |G|$ ve $H$, $N$'nin bir tümleyenidir.
:::

::: solution exr:sdp-order-twelve
1. @ex:sdp-order-12 içindeki dört grup birbirinden farklıdır. $\mathbb{Z}/12$ devirlidir, $\mathbb{Z}/6 \times \mathbb{Z}/2$ ise değişmelidir ama devirli değildir. $D_6$ değişmeli değildir ve mertebesi 4 olan elemanı yoktur, oysa $\mathbb{Z}/3 \rtimes \mathbb{Z}/4$ grubunun mertebesi 4 olan altı elemanı vardır.
2. @thm:syl-third gereğince Sylow 3-alt gruplarının sayısı 1 ya da 4'tür. 4 ise ikişer ikişer $e$ içinde kesişirler ve mertebesi 3 olan 8 eleman verirler. Bir Sylow 2-alt grubunun 4 elemanı vardır ve hiçbirinin mertebesi 3 değildir, bu yüzden kalan 4 elemandan oluşur. Demek ki tektir ve normaldir; ona $V$ diyelim. Bir Sylow 3-alt grubu bir tümleyendir, bu yüzden $G \cong V \rtimes \mathbb{Z}/3$. Etki aşikâr olsaydı $G$ bir direkt çarpım olurdu ve Sylow 3-alt grubu normal olurdu, bu da varsayıma aykırıdır. $\operatorname{Aut}(\mathbb{Z}/4) \cong U(4)$ grubunun mertebesi 2'dir, bu yüzden mertebesi 3 olan elemanı yoktur. Dolayısıyla $V \cong V_4$.
3. @exr:sdp-aut-v4 gereğince $\operatorname{Aut}(V_4) \cong S_3$ ve bu grubun mertebesi 3 olan ve birbirinin tersi olan iki elemanı vardır. Demek ki aşikâr olmayan bir etki üreteci iki 3-devirden birine gönderir ve $\mathbb{Z}/3$ grubunun $\alpha(h) = -h$ tersi alma dönüşümü iki seçimi birbiriyle değiştirir. @prop:sdp-isomorphic-twists gereğince bunlar izomorf gruplar verir. $A_4$ içinde $V$ normaldir ve tümleyeni $\langle (1\ 2\ 3) \rangle$'tür; $A_4$ değişmeli değildir, bu yüzden $A_4$ bu gruptur.
:::

::: solution exr:sdp-sylow-iterated
1. $|P_k| = |P_{k-1}|^p \cdot p$. $|P_{k-1}| = p^{e}$ ve $e = 1 + \dots + p^{k-2}$ ise $|P_k| = p^{pe + 1}$ ve $pe + 1 = 1 + p + \dots + p^{k-1}$.
2. $1, \dots, p^k$ arasında $p^i$ sayısının $p^{k-i}$ tane katı vardır. $p$'nin onu bölen en büyük kuvveti $p^j$ olan bir sayı $i = 1, \dots, j$ için sayılır. Demek ki $(p^k)!$ içindeki $p$'nin üssü $p^{k-1} + \dots + p + 1$'dir. @exr:sdp-wreath-action gereğince $P_k$, $p^k$ nokta üzerinde sadık etki eder, bu yüzden $S_{p^k}$ içinde bu mertebede bir alt gruptur.
3. Aynı biçimde $n!$ içindeki $p$'nin üssü $\sum_{i \geq 1} \lfloor n / p^i \rfloor$ ve $\lfloor n / p^i \rfloor = \sum_{j \geq i} a_j p^{j - i}$. $i$ üzerinden toplamak $\sum_j a_j (1 + p + \dots + p^{j-1})$ verir. $P_j$ gruplarının çarpımı $\sum_j a_j p^j = n$ nokta kullanır ve mertebesi de budur.
:::
