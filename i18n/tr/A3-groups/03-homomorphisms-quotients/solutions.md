---
title: Çözümler
source: content/A3-groups/03-homomorphisms-quotients/solutions.md
source_hash: "b4806c19"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:hom-homomorphisms
1. Evet, çünkü $2(a + b) = 2a + 2b$. Çekirdek $\{0\}$, görüntü $2\mathbb{Z}$'dir.
2. Hayır. $(AB)^{\mathsf T} = B^{\mathsf T}A^{\mathsf T}$ ve bu genel olarak $A^{\mathsf T}B^{\mathsf T}$'den farklıdır. $A = \begin{pmatrix} 1 & 1 \\ 0 & 1 \end{pmatrix}$ ve $B = A^{\mathsf T}$ için $(AB)^{\mathsf T} = \begin{pmatrix} 2 & 1 \\ 1 & 1 \end{pmatrix}$ ama $A^{\mathsf T}B^{\mathsf T} = \begin{pmatrix} 1 & 1 \\ 1 & 2 \end{pmatrix}$.
3. Çekirdek $\{0, 6, 12\}$'dir ve görüntü $\mathbb{Z}/6$'nın tamamıdır. Gerçekten de $18 = 3 \cdot 6$.
4. @eq:hom-count gereğince görüntünün mertebesi 6'yı böler. Örten bir dönüşümün görüntüsünün mertebesi 4 olurdu ve 4, 6'yı bölmez.
:::

::: answer chk:hom-automorphisms
1. $U(6) = \{1, 5\}$, bu yüzden $\operatorname{Aut}(\mathbb{Z}/6) = \{\mu_1, \mu_5\}$: birim dönüşüm ve $a \mapsto -a$.
2. $(1\ 3)$ içindeki her $i$ yerine $\sigma = (1\ 2\ 3\ 4)$ için $\sigma(i)$ yazın: sonuç $(2\ 4)$ olur.
3. @prop:hom-basic önermesinin 3. maddesine göre $\varphi(g)$'nin mertebesi $g$'nin mertebesini böler. $\varphi^{-1}$'e uygulanınca $g$'nin mertebesi $\varphi(g)$'nin mertebesini böler.
4. Her $g$ ve $x$ için $gxg^{-1} = x$ olduğundan her $c_g$ birim dönüşümdür ve $\operatorname{Inn}(G) = \{\mathrm{id}\}$.
:::

::: answer chk:hom-normal
1. $\langle r^2 \rangle$ merkezdir, bu yüzden normaldir. $\langle s \rangle$ normal değildir: $rsr^{-1} = r^2 s$.
2. $Q_8$ içinde indeksi 2'dir, bu yüzden @prop:hom-index-two gereğince normaldir.
3. $gNg^{-1}$, $N$'nin $c_g$ otomorfizması altındaki görüntüsüdür, bu yüzden $|N|$ elemanlı bir alt gruptur. Bu alt grup $N$ olmak zorundadır.
:::

::: answer chk:hom-quotients
1. $N = \{0, 4, 8\}$ yazın. $N$, $1 + N$, $2 + N$ ve $3 + N$ yan kümeleri $\mathbb{Z}/4$ içindeki $0, 1, 2, 3$ gibi toplanır: örneğin $(3 + N) + (2 + N) = 5 + N = 1 + N$.
2. $k \cdot 0.75$ ilk kez $k = 4$ için tam sayı olur, bu yüzden mertebe 4'tür. İrrasyonel bir $x$ için $k \neq 0$ iken $kx$ asla tam sayı olmaz, bu yüzden $x + \mathbb{Z}$'nin mertebesi sonsuzdur.
3. $N = \{1, -1\}$ ile $(iN)(jN) = ijN = kN$ olur ve $i^2 = j^2 = k^2 = -1$ olduğundan her yan kümenin karesi $N$'dir. Yani $Q_8/N$ Klein dörtlü grubudur.
:::

::: answer chk:hom-first-isomorphism
1. $z \mapsto \lvert z \rvert$ dönüşümü $\mathbb{C}^{\times}$'ten pozitif gerçek sayılara örten bir homomorfizmadır, çünkü $\lvert zw \rvert = \lvert z \rvert \lvert w \rvert$ ve $r > 0$ için $\lvert r \rvert = r$. Çekirdeği $\{z : \lvert z \rvert = 1\}$ çemberidir.
2. Hayır. Değişmeli bir grubun görüntüsü değişmelidir, çünkü $\varphi(a)\varphi(b) = \varphi(ab) = \varphi(ba) = \varphi(b)\varphi(a)$ ve $S_3$ değişmeli değildir.
3. Çekirdek $\{(a, -a)\} = \langle (1, -1) \rangle$'dir ve dönüşüm örtendir. Yani $(\mathbb{Z} \times \mathbb{Z})/\langle (1, -1) \rangle \cong \mathbb{Z}$.
:::

::: answer chk:hom-correspondence
1. $12$'yi bölen $d$ için $d\mathbb{Z}$ alt grupları: $\mathbb{Z}$, $2\mathbb{Z}$, $3\mathbb{Z}$, $4\mathbb{Z}$, $6\mathbb{Z}$ ve $12\mathbb{Z}$. Bunlar $\mathbb{Z}/12$'nin $\langle d \rangle$ alt gruplarıyla eşleşir.
2. $H + N = 6\mathbb{Z} + 4\mathbb{Z} = 2\mathbb{Z}$ ve $H \cap N = 12\mathbb{Z}$. Teorem $2\mathbb{Z}/4\mathbb{Z} \cong 6\mathbb{Z}/12\mathbb{Z}$ verir, yani mertebesi 2 olan iki grup.
3. $G/N$'nin mertebesi 5 asalıdır, bu yüzden tek alt grupları aşikâr alt grup ve kendisidir (@thm:cos-lagrange). Yani $N$'yi içeren iki alt grup vardır: $N$ ve $G$.
:::

::: answer chk:hom-abelianization
1. $[a, b] = aba^{-1}b^{-1} = aa^{-1}bb^{-1} = e$.
2. $(1\ 2\ 3)$, $[(1\ 2), (1\ 3)]$ komütatörüdür ve değişmeli bir gruba giden bir homomorfizma her komütatörü birim elemana gönderir.
3. $Q_8/Q_8'$, $\{N, iN, jN, kN\}$ Klein dörtlü grubudur. @prop:hom-abelianization önermesinin 3. maddesine göre $Q_8 \to \mathbb{Z}/2$ homomorfizmaları $V_4$'ten gidenlerle eşleşir. $V_4$'ten $\mathbb{Z}/2$'ye bir homomorfizma, $iN$ ve $jN$'nin görüntüleriyle belirlenir. Bunlar herhangi elemanlar olabilir, yani 4 homomorfizma vardır. Aşikâr olmayanların çekirdekleri $\langle i \rangle$, $\langle j \rangle$ ve $\langle k \rangle$'dır.
:::

::: answer chk:hom-linear
1. Çekirdek $x + y + z = 0$ düzlemidir ve yan kümeleri $x + y + z = c$ paralel düzlemleridir. Birinci izomorfizma teoremine göre $\mathbb{R}^3/\ker T \cong \mathbb{R}$ olur ve $x + y + z = c$ düzlemi $c$'ye gider.
2. $8/2 = 4$ eleman. $\mathbb{Z}/2$ üzerinde, boyutu 2 olan bir vektör uzayıdır.
:::

## Alıştırmalar

::: solution exr:hom-test-maps
1. Evet: $3(a + b) = 3a + 3b$.
2. Evet: $\lvert xy \rvert = \lvert x \rvert \lvert y \rvert$.
3. Hayır: $(1 + 1)^2 = 4$ ama $1^2 + 1^2 = 2$.
4. Hayır: $(AB)^{-1} = B^{-1}A^{-1}$ ve bu, $A$ ile $B$ değişmeli olmadığında $A^{-1}B^{-1}$'den farklıdır; örneğin @chk:hom-homomorphisms içindeki matrisler için.
5. Evet: 3, 6'yı böler, bu yüzden $a \bmod 3$ yalnızca $a \bmod 6$'ya bağlıdır ve indirgeme toplamlara uyar.
6. Hayır: $e$'yi $(1\ 2)$'ye gönderir ve bu @prop:hom-basic önermesine aykırıdır.
:::

::: solution exr:hom-kernels-images
1. Ancak ve ancak $3 \mid x$ ise $4x \equiv 0 \pmod 6$ olur, bu yüzden çekirdek $3\mathbb{Z}$'dir. Görüntü $\{0, 2, 4\}$'tür.
2. Çekirdek $\lvert z \rvert = 1$ çemberidir ve görüntü pozitif gerçek sayılardır.
3. Dönüşüm, iki yan kümeye $1$ ve $-1$ adları verilmiş $D_4 \to D_4/\langle r \rangle$ bölüm dönüşümüdür, bu yüzden bir homomorfizmadır. Çekirdek $\langle r \rangle$, görüntü $\{1, -1\}$'dir.
4. Ancak ve ancak $4 \mid x$ ise $3x \equiv 0 \pmod{12}$ olur, bu yüzden çekirdek $\{0, 4, 8\}$'dir. Görüntü $\{0, 3, 6, 9\}$'dur ve $12 = 3 \cdot 4$.
:::

::: solution exr:hom-normal-d4
Normal olanlar: $\{e\}$ ve $D_4$; merkez $\{e, r^2\}$; ve indeksi 2 olan, mertebesi 4 olan üç alt grup $\langle r \rangle$, $\{e, r^2, s, r^2 s\}$ ve $\{e, r^2, rs, r^3 s\}$. Bu altı eder. Mertebesi 2 olan dört $\langle r^k s \rangle$ alt grubu normal değildir, çünkü $r(r^k s)r^{-1} = r^{k+2}s$ başka bir yansımadır.
:::

::: solution exr:hom-aut-z8
$U(8) = \{1, 3, 5, 7\}$, bu yüzden otomorfizmalar $\mu_1, \mu_3, \mu_5, \mu_7$'dir ve $\mu_a \mu_b = \mu_{ab}$. $3^2 = 9$, $5^2 = 25$ ve $7^2 = 49$ 8 modülünde hep $1$ olduğundan her $\mu_k$ kendi tersidir. $\{\mu_3, \mu_5, \mu_7\}$ içindeki iki farklı elemanın çarpımı üçüncüsüdür: $3 \cdot 5 = 15 \equiv 7$, $3 \cdot 7 = 21 \equiv 5$, $5 \cdot 7 = 35 \equiv 3$. Bu, $V_4$'ün tablosudur. $\mathbb{Z}/4$'ün mertebesi 4 olan bir elemanı vardır, bu grubun yoktur, bu yüzden izomorf değillerdir.
:::

::: solution exr:hom-center-dn
Bir eleman, ancak ve ancak $r$ ve $s$ üreteçleriyle değişmeliyse merkezdedir. $r^k$ dönmesi $r$ ile değişmelidir ve $sr^k = r^{-k}s$ olduğundan $r^k$, ancak ve ancak $r^{2k} = e$, yani $n \mid 2k$ ise $s$ ile değişmelidir. $n$ tek sayıysa bu $r^k = e$ demektir. $n$ çift sayıysa $k \equiv 0$ ya da $k \equiv n/2 \pmod n$ demektir. $r^k s$ yansıması $r$ ile değişmeli değildir, çünkü $n \geq 3$ için $r(r^k s)r^{-1} = r^{k+2}s \neq r^k s$.
:::

::: solution exr:hom-z2-mod-diagonal
$(a, b) \mapsto a - b$ dönüşümü $\mathbb{Z} \times \mathbb{Z}$'den $\mathbb{Z}$'ye örten bir homomorfizmadır ve çekirdeği $\{(a, a)\} = \langle (1, 1) \rangle$'dir. Birinci izomorfizma teoremi iddiayı verir. İkincisi için $(a, b) \mapsto (a \bmod 2, b)$, $\mathbb{Z}/2 \times \mathbb{Z}$ üzerine örten bir homomorfizmadır ve çekirdeği $\langle (2, 0) \rangle$'dır, bu yüzden bölüm $\mathbb{Z}/2 \times \mathbb{Z}$'dir.
:::

::: solution exr:hom-center-cyclic-quotient
$Z = Z(G)$ olsun ve $gZ$, $G/Z$'yi üretsin. $G$'nin her elemanı bir $g^k Z$ yan kümesindedir, yani $z$, $Z$ içinde olmak üzere $g^k z$ biçimindedir. Böyle iki eleman birbiriyle değişmelidir: $g^k z \, g^l w = g^{k+l} zw = g^l w \, g^k z$, çünkü $z$ ve $w$ her elemanla değişmelidir. $|G| = 8$ ve $|Z| = 4$ ise $G/Z$'nin mertebesi 2'dir ve devirlidir, bu yüzden $G$ değişmelidir ve $Z = G$'nin mertebesi 8 olur. Bu bir çelişkidir.
:::

::: solution exr:hom-commutator-dn
@ex:hom-commutators örneğine göre $D_n'$, $r^2$'yi içerir, dolayısıyla $\langle r^2 \rangle$'yi içerir. Tersine, $\langle r^2 \rangle$ normaldir: devirli $\langle r \rangle$ grubunun bir alt grubudur ve $s r^{2} s^{-1} = r^{-2}$. Bölümde $r$ ve $s$'nin yan kümeleri birbiriyle değişmelidir, çünkü $rs = sr^{-1} = sr \cdot r^{-2}$. Bölümü üretirler, bu yüzden bölüm değişmelidir ve @prop:hom-abelianization gereğince $D_n' \subseteq \langle r^2 \rangle$. $n$ tek sayıysa $r^2$, $\langle r \rangle$'yi üretir, bu yüzden $D_n/D_n'$'nin mertebesi 2'dir. $n$ çift sayıysa $\langle r^2 \rangle$'nin mertebesi $n/2$'dir ve $D_n/D_n'$'nin mertebesi 4'tür.
:::

::: solution exr:hom-homs-z6-z4
1. Bir $\varphi$ homomorfizması $x = \varphi(1)$ ile belirlenir ve $\mathbb{Z}/4$ içinde $6x = \varphi(6 \cdot 1) = 0$. Yani $x$, $0$ ya da $2$'dir. 2. maddeye göre ikisi de olur.
2. Bir homomorfizma $x = \varphi(1)$ ile belirlenir ve $x$, $mx \equiv 0 \pmod n$ koşulunu sağlamalıdır. Tersine, böyle bir $x$ iyi tanımlı $a \mapsto ax$ dönüşümünü verir, çünkü $a \equiv a' \pmod m$ ise $ax \equiv a'x \pmod n$. $d = \gcd(m, n)$ olsun. $m/d$ ve $n/d$ aralarında asal olduğundan, ancak ve ancak $n/d$, $(m/d)x$'i, yani $x$'i bölüyorsa $n \mid mx$ olur. $\mathbb{Z}/n$ içinde $n/d$'nin $d$ tane katı vardır.
:::

::: solution exr:hom-quotient-table
1. Tabloyu `cayley.Closure` ile, alt grubu `subgroups.Generated` ile kurun ve `quotient.Table` çağırın. 4'er elemanlı 6 yan küme döndürür. Tablo simetrik değildir, bu yüzden $S_4/V$ değişmeli değildir; paketin testleri bunu kontrol eder.
2. @ex:hom-s4-mod-v örneğine göre her yan küme 4'ü sabitleyen tek bir permütasyon içerir ve $\sigma$'nın yan kümesinin mertebesi $\sigma$'nın $S_3$ içindeki mertebesidir. Yani mertebeler $1, 2, 2, 2, 3, 3$'tür. Bu mertebelere sahip, mertebesi 6 olan değişmeli olmayan grup $S_3$'tür ve @ex:hom-s4-mod-v bunu ispatlar.
3. $\langle r \rangle$'nin indeksi 2'dir, bu yüzden bölümün iki yan kümesi vardır: dönmeler ve yansımalar. Tablosu $\mathbb{Z}/2$'ninkidir.
:::

::: solution exr:hom-correspondence-proof
$H \supseteq N$ bir alt grup olsun. O zaman $\pi(H)$ bir alt gruptur, çünkü bir homomorfizmanın $H$'ye kısıtlanmışının görüntüsüdür (@prop:hom-kernel-image). $\bar H \le G/N$ olsun. $\pi(a)$ ve $\pi(b)$, $\bar H$ içindeyse $\pi(ab^{-1}) = \pi(a)\pi(b)^{-1}$ de içindedir. Yani $\pi^{-1}(\bar H)$ bir alt gruptur ve $N = \pi^{-1}(\{N\})$'yi içerir.

Dönüşümler birbirinin tersidir. $\pi$ örten olduğundan $\pi(\pi^{-1}(\bar H)) = \bar H$. Ters sırada, $\pi^{-1}(\pi(H))$, $H$ içindeki bir $h$ için $aN = hN$ olan $a$ elemanlarının kümesidir; bu $HN = H$'dir, çünkü $N \subseteq H$. İki dönüşüm de tanımları gereğince kapsamayı korur.

İndeks için $aH$ yan kümesini, $G/N$ içindeki $H/N$'nin $\pi(a)\pi(H)$ yan kümesine gönderin. Ancak ve ancak $a^{-1}b \in H$ ise $aH = bH$ olur ve $H = \pi^{-1}(\pi(H))$ olduğundan, ancak ve ancak $\pi(a^{-1}b) \in \pi(H)$ ise $a^{-1}b \in H$ olur. Yani dönüşüm iyi tanımlı ve birebirdir; $\pi$ örten olduğundan dönüşüm de örtendir.

Normallik için: $H$ normalse $\pi(g)\pi(h)\pi(g)^{-1} = \pi(ghg^{-1}) \in \pi(H)$. Tersine, $\pi(H)$ normalse $\pi(ghg^{-1}) \in \pi(H)$, yani $ghg^{-1} \in \pi^{-1}(\pi(H)) = H$.
:::

::: solution exr:hom-second-proof
$HN$ bir alt gruptur: $e$'yi içerir; bir çarpım $hn \cdot h'n' = hh' \cdot (h'^{-1}nh')n'$ biçimindedir ve $N$ normal olduğundan $HN$ içindedir; bir ters $(hn)^{-1} = h^{-1} \cdot (hn^{-1}h^{-1})$ biçimindedir ve $HN$ içindedir. $N$, $G$ içinde normal olduğundan $HN$ içinde de normaldir. $\psi : H \to HN/N$, $\psi(h) = hN$ olsun. Bu bir homomorfizmadır, yani bölüm dönüşümünün $H$'ye kısıtlamasıdır. Örtendir, çünkü $hnN = hN$. Çekirdeği $\{h \in H : h \in N\} = H \cap N$'dir ve bu yüzden $H$ içinde normaldir. Birinci izomorfizma teoremi $H/(H \cap N) \cong HN/N$ verir.
:::

::: solution exr:hom-inner-center
$g \mapsto c_g$ dönüşümü $G$'den $\operatorname{Inn}(G)$ üzerine bir homomorfizmadır ve çekirdeği, @sec:hom-automorphisms kısmında gördüğümüz gibi $Z(G)$'dir. Birinci izomorfizma teoremi $G/Z(G) \cong \operatorname{Inn}(G)$ verir. Yani $\operatorname{Inn}(D_4) \cong D_4/\{e, r^2\}$, @ex:hom-quotients örneğine göre Klein dörtlü grubudur ve $\operatorname{Inn}(S_3) \cong S_3/\{e\} \cong S_3$.
:::

::: solution exr:hom-aut-cyclic-proof
Her $\mu_k$ bir homomorfizmadır, çünkü $k(a + b) = ka + kb$. $k$, tersi $l$ olan tersinir bir elemansa $\mu_l$, $\mu_k$'nin tersidir, bu yüzden $\mu_k$ bir otomorfizmadır. Ayrıca $\mu_k \mu_l = \mu_{kl}$, bu yüzden $k \mapsto \mu_k$, $U(n)$'den $\operatorname{Aut}(\mathbb{Z}/n)$'ye bir homomorfizmadır. Birebirdir, çünkü $\mu_k(1) = k$. Örtendir: $\varphi$ bir otomorfizma ve $k = \varphi(1)$ olsun. O zaman @prop:hom-basic gereğince $\varphi(a) = \varphi(a \cdot 1) = ak$, yani $\varphi = \mu_k$. $\varphi$ örten olduğundan $k$, $\mathbb{Z}/n$'yi üretir, bu yüzden @cor:cos-generators gereğince $\gcd(k, n) = 1$ ve $k$ tersinir bir elemandır.
:::

::: solution exr:hom-no-onto-q8-z4
$\varphi : Q_8 \to \mathbb{Z}/4$ örten olsun. @eq:hom-count gereğince çekirdeğin mertebesi 2'dir. $Q_8$ içinde mertebesi 2 olan tek eleman $-1$'dir, bu yüzden çekirdek $\{1, -1\}$'dir. O zaman birinci izomorfizma teoremine göre $\mathbb{Z}/4 \cong Q_8/\{1, -1\}$. Ama $Q_8/\{1, -1\}$'in her elemanının karesi birim elemandır (@chk:hom-quotients), $\mathbb{Z}/4$ içindeki $1$'in karesi değildir. Bu bir çelişkidir.
:::

::: solution exr:hom-squares
Bir karenin eşleniği bir karedir: $gx^2g^{-1} = (gxg^{-1})^2$. Yani $g$ ile eşleme $G^2$'nin üreteçlerini $G^2$ içine gönderir ve $G^2$, @prop:hom-abelianization ispatındaki gibi normaldir. $G/G^2$ içinde $(aG^2)^2 = a^2G^2 = G^2$, bu yüzden her eleman kendi tersidir. Her elemanı kendi tersi olan bir grup değişmelidir: $ab = (ab)^{-1} = b^{-1}a^{-1} = ba$. Yani $G/G^2$ değişmelidir ve @prop:hom-abelianization gereğince $G' \subseteq G^2$.
:::

::: solution exr:hom-noether-operators
1. $x + N = x' + N$ ise $x - x' \in N$, bu yüzden $\omega x - \omega x' = \omega(x - x') \in \omega N \subseteq N$.
2. $\varphi(x) = 0$ ise $\varphi(\omega x) = \omega\varphi(x) = \omega 0 = 0$. $y = \varphi(x)$ ise $\omega y = \varphi(\omega x)$ görüntüdedir. $K = \ker \varphi$ olmak üzere $\bar\varphi$ izomorfizması $\bar\varphi(\omega(x + K)) = \bar\varphi(\omega x + K) = \varphi(\omega x) = \omega\varphi(x)$ eşitliğini sağlar.
3. $H$ ve $N$ $\Omega$-alt grupları için $H + N$ toplamı ve $H \cap N$ kesişimi birer $\Omega$-alt grubudur ve @exr:hom-second-proof alıştırmasındaki $H \to (H + N)/N$ dönüşümü bir $\Omega$-dönüşümüdür. $K \subseteq N$ için @thm:hom-third-isomorphism teoremindeki $M/K \to M/N$ dönüşümü bir $\Omega$-dönüşümüdür. Her durumda 2. madde izomorfizmayı bir $\Omega$-dönüşümü yapar.
4. Boş $\Omega$ için tüm alt gruplar. $V$ üzerinde etki eden bir $F$ cismi için alt uzaylar ve teoremler A2, Bölüm 2'dekiler olur. $\Omega = \{T\}$ için $T(W) \subseteq W$ olan $W$ alt uzayları, yani A2, Bölüm 4'teki değişmez alt uzaylar.
:::
