---
title: "Çözümler"
source: content/A10-homological-algebra/10-grothendieck-spectral-sequence/solutions.md
source_hash: "e21461d3"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:grss-opening
1. Sonlu bir grubun pozitif derecelerde $\mathbb{Q}$'da değerli kohomolojisi yoktur. Demek ki, $\mathbb{Q}$ grubuyla, yalnızca $p = q = 0$ kalır. $n > 0$ için $H^n(G, \mathbb{Q}) = 0$ beklenir ve bu, aynı nedenle doğrudur.
2. Burada $Q = 1$'dir. Demek ki yalnızca $p = 0$ olan gruplar sıfırdan farklı olabilir ve bunlar $H^q(G, A)$'dır. $p + q = n$ için $H^n(G, A)$ elde ederiz.
3. Yan kümenin iki elemanı, $n \in N$ olmak üzere $g$ ve $gn$'dir ve $gna = ga$'dır.
:::

::: answer chk:grss-cartan-eilenberg
1. Her $C^p$'nin bir $I^{p,\bullet}$ injektif çözülümünü ve $d_I = 0$ alın. O zaman $R^nF(C) \cong \bigoplus_p R^{n-p}F(C^p)$'dir.
2. İkincisi, çünkü bütün $H^q(C)$'ler $0$'dır.
3. $R^0F(C^p) = F(C^p)$ ile yalnızca $q = 0$ satırı vardır. Demek ki $R^nF(C) \cong H^n(F(C))$'dir.
:::

::: answer chk:grss-theorem
1. Sayfanın $0$ ve $1$ satırları vardır. Demek ki @prop:spsq-two-rows, $\cdots \to (R^nG)(FA) \to R^n(GF)(A) \to (R^{n-1}G)(R^1F(A)) \to (R^{n+1}G)(FA) \to \cdots$ dizisini verir.
2. Yalnızca $q = 0$ satırı vardır.
3. Vektör uzaylarının her tam dizisi parçalanır, dolayısıyla $\mathcal{B}$ üzerindeki her toplamsal $G$ funktörü iki yandan tamdır. $p > 0$ olan bütün konumlar $0$'dır ve yalnızca $R^n(GF)(A) \cong G(R^nF(A))$ olduğunu öğreniriz.
:::

::: answer chk:grss-lhs
1. Yalnızca $q = 0$ satırı bulunduğundan $H^n(G, A) \cong H^n(Q, A^N)$'dir.
2. $0$ ve $1$ satırları (@thm:grco-free).
3. $\pi\colon G \to N$ izdüşüm olsun. $\pi^\ast\colon H^n(N, A) \to H^n(G, A)$ ile kısıtlamanın bileşkesi birim dönüşümdür. Demek ki kısıtlama örtendir. Bir kenar morfizmasıdır, dolayısıyla $E_2^{0,n}$'nin tamamı hayatta kalır ve sol kenardan çıkan bütün diferansiyeller $0$'dır. Özel olarak bütün transgresyonlar $0$'dır.
:::

::: answer chk:grss-tables
1. $\ell$ ve $2$ mertebeleri aralarında asaldır ve $n > 0$ için $H^n(C_2, \mathbb{F}_\ell) = 0$'dır. Demek ki $H^n(D_\ell, \mathbb{F}_\ell)$, $H^n(C_\ell, \mathbb{F}_\ell)$'nin değişmezlerinin grubudur. $n = 0, 1, 2, 3, 4$ için $\mathbb{F}_\ell, 0, 0, \mathbb{F}_\ell, \mathbb{F}_\ell$'dir.
2. Parçalanan bir genişlemenin $c$ sınıfı $0$'dır.
3. $n \geq 1$ için $H^{n+2}(C_m, \mathbb{Z})$ grubu $H^n(C_m, \mathbb{Z})$'ye izomorftur. Demek ki tek sayı olan $n$ için $0$'dır. Çift sayı olan $n \geq 2$ için $H^2(C_m, \mathbb{Z}) \cong \operatorname{Hom}(C_m, \mathbb{Q}/\mathbb{Z}) \cong \mathbb{Z}/m$'dir.
:::

::: answer chk:grss-hopf
1. @thm:grco-free teoremindeki gibi $H_2(G, \mathbb{Z}) = 0$.
2. Eşlenik alma orada birim dönüşüm olarak etki ettiğinden $R/[F, R]$ grubunu $r$'nin görüntüsü üretir. $r$'nin burulmasız $F/[F, F]$ grubundaki görüntüsü $0$ değildir, dolayısıyla $k \neq 0$ olan hiçbir $r^k$ kuvveti $[F, F]$'de değildir. Demek ki $(R \cap [F, F])/[F, R] = 0$'dır.
3. $H_2(C_4 \times C_6, \mathbb{Z}) \cong \mathbb{Z}/2$'dir. $\mathbb{Z}^2$ için $R = [F, F]$'dir. @ex:grss-hopf-product örneğindeki gibi $R/[F, R]$ grubunu $z$ üretir. $\mathbb{Z}$ üzerindeki $X$ ve $Y$ matrisleri $z$'nin mertebesinin sonsuz olduğunu gösterir. Demek ki $H_2(\mathbb{Z}^2, \mathbb{Z}) \cong \mathbb{Z}$'dir.
:::

::: answer chk:grss-leray
1. Yalnızca $p = 0$ sütunu vardır. $R^qf_\ast\mathcal{F}$ demeti $H^q(X, \mathcal{F})$ grubudur ve ifade $H^q(X, \mathcal{F}) \cong H^q(X, \mathcal{F})$'dir.
2. $x \in Z$ olsun. $x$'teki sap, $H^q(V \cap Z, \mathcal{F})$ gruplarının direkt limitidir ve her sınıf $x$'in daha küçük bir komşuluğunda $0$ olur (@prop:drvf-locally-zero). $x \notin Z$ için $V \cap Z = \emptyset$ olan bir $V$ vardır. Demek ki saplar $0$'dır. O zaman @eq:grss-leray, $H^n(X, i_\ast\mathcal{F}) \cong H^n(Z, \mathcal{F})$ verir ve bu, @prop:drvf-closed önermesidir.
3. Čech kompleksi $0$ derecesinde $\mathcal{F}(X)$'tir. Spektral dizinin, $E_2^{0,q} = H^q(X, \mathcal{F})$ ile, yalnızca $p = 0$ sütunu vardır. Yeni bir şey söylemez.
:::

::: answer chk:grss-fields
1. Bütün göreli Brauer grupları $0$'dır, dolayısıyla @eq:grss-brauer, $H^3(Q, L^\times) \to H^3(G, M^\times)$'in birebir olduğunu söyler. Burada $2$ periyodu ve Hilbert 90 teoremi gereğince iki grup da $0$'dır.
2. $N$ ve $Q$'nun mertebeleri aralarında asaldır, dolayısıyla $H^2(G, M^\times) \to H^2(N, M^\times)^Q$ kısıtlaması örtendir. Demek ki ondan sonraki dönüşüm olan $d_3$, $0$'dır.
:::

## Alıştırmalar

::: solution exr:grss-four
1. $q = 0, \dots, 4$ için $H^q(N, \mathbb{Z})$, $\mathbb{Z}, 0, \mathbb{F}_2, 0, \mathbb{F}_2$'dir ve $Q$ birim dönüşüm olarak etki eder. Demek ki $p = 0, \dots, 4$ için $E_2^{p,0} = \mathbb{Z}, 0, \mathbb{F}_2, 0, \mathbb{F}_2$'dir. $q = 1$ ve $q = 3$ satırları $0$'dır. $q = 2$ satırında $p = 0, 1, 2$ konumlarında $\mathbb{F}_2$ vardır ve $E_2^{0,4} = \mathbb{F}_2$'dir.
2. Mertebelerin çarpımları $n = 1, 2, 3, 4$ için $1, 4, 2, 8$'dir. Künneth teoremi gereğince $H^2(G, \mathbb{Z})$, $\mathbb{Z} \otimes \mathbb{F}_2$ ile $\mathbb{F}_2 \otimes \mathbb{Z}$'nin toplamıdır ve mertebesi $4$'tür. Tensör çarpımları $H^3$'e katkıda bulunmaz ve burulma çarpımı, $2 + 2 = 4 = 3 + 1$ derecelerinden gelen $\operatorname{Tor}_1(\mathbb{F}_2, \mathbb{F}_2) = \mathbb{F}_2$'dir. Demek ki mertebe $2$'dir.
:::

::: solution exr:grss-inflation
$f\colon Q \to A^N$, şişirilmişi bir $a \in A$ için $g \mapsto ga - a$ olan çaprazlanmış bir homomorfizma olsun. $g \in N$ için şişirilmişi $0$'dır, dolayısıyla $a \in A^N$'dir. Demek ki $f$ esastır ve şişirme birebirdir.

$Q$'nun, $G$ üzerinde görülen çaprazlanmış bir homomorfizması $N$ üzerinde $0$'dır. Demek ki kısıtlama ile bileşke $0$'dır. Tersine $f\colon G \to A$, $N$ üzerinde $f(n) = na - a$ olan çaprazlanmış bir homomorfizma olsun. $g \mapsto ga - a$'yı çıkarın. $N$ üzerinde $f = 0$ olduğunu varsayabiliriz. O zaman $f(gn) = f(g) + gf(n) = f(g)$'dir, dolayısıyla $f$, $Q$ üzerinde bir fonksiyondur. Ayrıca $g'$ ile aynı yan kümedeki $g = ng'$ için $f(g) = f(ng') = nf(g')$'dür, dolayısıyla $nf(g') = f(g')$'dür ve değerler $A^N$'dedir. Demek ki $f$ şişirilmiştir.
:::

::: solution exr:grss-hopf-cyclic
$F = \mathbb{Z}$ ve $R = n\mathbb{Z}$ olsun. O zaman $[F, F] = 0$'dır, dolayısıyla $H_2(C_n, \mathbb{Z}) = 0$'dır.

İkinci durumda $F/[F, F] = \mathbb{Z}^2$'dir ve $R/[F, R]$'yi $y$'nin görüntüsü üretir. Bu görüntünün $\mathbb{Z}^2$'deki mertebesi sonsuzdur, dolayısıyla $R \cap [F, F] = [F, R]$ ve $H_2(\mathbb{Z}, \mathbb{Z}) = 0$'dır.
:::

::: solution exr:grss-two-sets
Kompleks, $(s, t) \mapsto t|_{U \cap V} - s|_{U \cap V}$ ile $\mathcal{F}(U) \oplus \mathcal{F}(V) \to \mathcal{F}(U \cap V)$'dir. Sayfanın iki sütunu vardır. Burada $E_2^{0,q}$ ve $E_2^{1,q}$, $H^q(U, \mathcal{F}) \oplus H^q(V, \mathcal{F}) \to H^q(U \cap V, \mathcal{F})$'nin çekirdeği ve koçekirdeğidir. @prop:spsq-two-columns gereğince $0 \to E_2^{1,n-1} \to H^n(X, \mathcal{F}) \to E_2^{0,n} \to 0$ tam dizileri vardır. Bunları birleştirirsek Mayer ve Vietoris'in dizisini elde ederiz. Oradaki ikinci dönüşümün işareti zıttır, bu ise çekirdekleri ve görüntüleri değiştirmez.
:::

::: solution exr:grss-twenty
$N \cong C_5$ ötelemelerin grubu ve $Q = \mathbb{F}_5^\times \cong C_4$ olsun. Mertebeler aralarında asaldır. $x \mapsto ax$ dönüşümü, eşlenik alarak $b$ kadar ötelemeyi $ab$ kadar ötelemeye götürür. Demek ki $H^2(N, \mathbb{Z}) \cong \operatorname{Hom}(N, \mathbb{Q}/\mathbb{Z})$ üzerinde $a^{-1}$ olarak, $H^{2k}(N, \mathbb{Z}) = \mathbb{Z}/5$ üzerinde $a^{-k}$ olarak etki eder. Sıfırdan farklı değişmezler ancak ve ancak $4$, $k$'yi bölüyorsa vardır. Ayrıca $H^n(C_4, \mathbb{Z})$, çift sayı olan $n \geq 2$ için $\mathbb{Z}/4$, tek sayı olan $n$ için $0$'dır. @prop:grss-coprime gereğince $H^n(G, \mathbb{Z})$, tek sayı olan $n$ için $0$, $n = 2, 4, 6$ için $\mathbb{Z}/4$ ve $n = 8$ için $\mathbb{Z}/4 \oplus \mathbb{Z}/5 \cong \mathbb{Z}/20$'dir. Periyot $8$'dir.
:::

::: solution exr:grss-coprime
$p, q \geq 1$ olsun. $\lvert N \rvert$, $H^q(N, A)$ grubunu (@cor:grco-annihilate), dolayısıyla $E_2^{p,q}$'yu da sıfırlar. Onu $\lvert Q \rvert$ de sıfırlar. İki sayı aralarında asaldır, dolayısıyla $E_2^{p,q} = 0$'dır. Yalnızca iki kenar kalır. Aralarındaki bir diferansiyel $d_{q+1}\colon E_{q+1}^{0,q} \to E_{q+1}^{q+1,0}$'dır. Kaynağını $\lvert N \rvert$, hedefini $\lvert Q \rvert$ sıfırlar, dolayısıyla $0$'dır. Demek ki $E_\infty = E_2$'dir ve $n \geq 1$ köşegeninin iki konumu, $(n, 0)$ ve $(0, n)$, vardır. Bu, tam dizidir.

$a$ ve $b$ tam sayılarıyla $a\lvert N \rvert + b\lvert Q \rvert = 1$ olsun. $H^n(G, A)$ üzerinde $a\lvert N \rvert$ ile çarpma, $\lvert N \rvert$'nin sıfırladığı sınıflar üzerinde $0$, $\lvert Q \rvert$'nun sıfırladığı sınıflar üzerinde birim dönüşümdür. $H^n(G, A)$ grubunu $\lvert N \rvert\lvert Q \rvert$ sıfırlar. Demek ki o, $\lvert Q \rvert$'nun sıfırladığı ve şişirmenin görüntüsü olan parça ile, $\lvert N \rvert$'nin sıfırladığı ve $H^n(N, A)^Q$'nun üzerine giden parçanın direkt toplamıdır.
:::

::: solution exr:grss-free-factor
1. $N = \mathbb{Z}$ ve $Q = H$ olsun. $q \geq 2$ satırları $0$'dır. $N$ merkezî olduğundan ve $A$ üzerinde birim dönüşüm olarak etki ettiğinden $0$ ve $1$ satırları $H^p(H, A)$'dır. $s = 1$ ile @eq:spsq-two-rows içinde $H^n(H, A) \to H^n(G, A)$ dönüşümü şişirmedir. $H \subseteq G$'ye kısıtlama ile bileşke birim dönüşümdür. Demek ki şişirme birebirdir ve bir sol tersi vardır; bütün $d_2$'ler $0$'dır.
2. $r$ üzerinden tümevarımla grup serbest Abel grubudur ve $b(r, n)$ rankı, $b(0, 0) = 1$ ile, $b(r, n) = b(r - 1, n) + b(r - 1, n - 1)$ eşitliğini sağlar. Demek ki $H^n(\mathbb{Z}^r, \mathbb{Z}) \cong \mathbb{Z}^{\binom{r}{n}}$'dir.
:::

::: solution exr:grss-leray-cover
1. $q > 0$ için $\check{C}^p(\mathcal{U}, \mathcal{H}^q(\mathcal{F}))$ grupları $0$'dır. Demek ki @eq:grss-cech-spectral dizisinin yalnızca $q = 0$ satırı vardır. $\mathcal{H}^0(\mathcal{F}) = \mathcal{F}$ olduğundan bu, $\check{H}^p(\mathcal{U}, \mathcal{F})$'dir.
2. $0 < q < m$ satırları $0$'dır. $n < m$ için $p + q = n$ köşegeninin yalnızca $(n, 0)$ konumu vardır. $(n, 0)$'a varan bir $d_r$ diferansiyeli $r - 1$ satırından ve $n - r$ sütunundan gelir. $0$ değilse $r - 1 \geq m$ ve $n \geq r \geq m + 1$'dir. Demek ki $\check{H}^n(\mathcal{U}, \mathcal{F}) \to H^n(X, \mathcal{F})$, $n < m$ için bir izomorfizmadır ve $n = m$ için birebirdir.
:::

::: solution exr:grss-rank-three
$F$, $x_1, x_2, x_3$ üzerinde serbest ve $R = [F, F]$ olsun, dolayısıyla $H_2(\mathbb{Z}^3, \mathbb{Z}) \cong R/[F, R]$'dir. Bir normal alt grup olarak $R$'yi, $i < j$ için $z_{ij} = [x_i, x_j]$'ler üretir, çünkü bu elemanlara göre bölüm grubu değişmelidir. $F/[F, R]$'de $R$'nin görüntüsü merkezîdir. Demek ki $R/[F, R]$, $z_{12}$, $z_{13}$, $z_{23}$ üç üreteci olan değişmeli bir gruptur.

Şimdi $U$, $\mathbb{Z}$ üzerinde, köşegeninde $1$ olan üst üçgen $3 \times 3$ matrislerin grubu olsun. $i < j$'yi sabitleyin. $x_i$'yi $1 + e_{12}$'ye, $x_j$'yi $1 + e_{23}$'e ve üçüncü üreteci $1$'e gönderin. $U$'nun komütatörleri merkezîdir, dolayısıyla $[F, R]$, $1$'e gider. $z_{ij}$ elemanı, mertebesi sonsuz olan $1 + e_{13}$'e, öteki ikisi $1$'e gider. Demek ki $R/[F, R]$'deki bir $\prod z_{ij}^{m_{ij}} = 1$ bağıntısında bütün çiftler için $m_{ij} = 0$'dır. Grup, tabanı $z_{ij}$'ler olan bir serbest Abel grubudur. $r$ üreteç için aynı ispat $r(r-1)/2$ çiftle işler.
:::

::: solution exr:grss-finite-fibers
$q > 0$, $y \in Y$ olsun ve $y \in V$ olan bir $V$ açık kümesi için $\alpha \in H^q(f^{-1}(V), \mathcal{F})$ olsun. $x_1, \dots, x_m$, $y$'nin üzerindeki lifin noktaları olsun. Bunların ayrık $W_i \subseteq f^{-1}(V)$ açık komşulukları vardır ve @prop:drvf-locally-zero gereğince bunları $\alpha|_{W_i} = 0$ olacak biçimde alabiliriz. $W = W_1 \cup \dots \cup W_m$ koyun. Kümeler ayrıktır, dolayısıyla $H^q(W, \mathcal{F})$, $H^q(W_i, \mathcal{F})$'lerin çarpımıdır ve $\alpha|_W = 0$'dır. $f(X \setminus W)$ kümesi kapalıdır ve $y$'yi içermez. $V' = V \setminus f(X \setminus W)$ koyun. O zaman $y \in V'$ ve $f^{-1}(V') \subseteq W$'dur. Demek ki $\alpha$, $H^q(f^{-1}(V'), \mathcal{F})$'de $0$'dır. Demek ki $R^qf_\ast\mathcal{F}$'nin $y$'deki sapı $0$'dır. Boş bir lif, $m = 0$ durumudur. Şimdi @eq:grss-leray dizisinin yalnızca $q = 0$ satırı vardır.
:::

::: solution exr:grss-transgression
1. $I$ modülü bir $N$-modülü olarak injektiftir, dolayısıyla $H^1(N, I) = 0$'dır. $N$ grubu $A$ üzerinde birim dönüşüm olarak etki eder, dolayısıyla $\varphi$, çaprazlanmış bir $N \to A \subseteq I$ homomorfizmasıdır. Demek ki $I$'da esastır: $\varphi(n) = ni - i$. $\varphi$, $Q$-doğrusal olduğundan $n \in N$ ve $g \in G$ için
$$ n(gi) = g(g^{-1}ng)i = g(i + \varphi(g^{-1}ng)) = gi + \varphi(n) . $$
Demek ki $n(gi - i) = gi - i$'dir. Bu, özel olarak $g = u(x)$ için geçerlidir.
2. $I$'yı $A$'nın bir injektif çözülümünün ilk nesnesi olarak alın. $N$-değişmezlerinin kompleksinin $Z^1$ koçevrimleri $(I/A)^N$'dir ve $B^1 = I^N/A$'dır. $0 \to A \to I \to I/A \to 0$'ın $(I/A)^N \to H^1(N, A)$ bağlantı morfizması $i$'nin $\bar i$ sınıfını, $\varphi$ olan $n \mapsto ni - i$'nin sınıfına gönderir. Çözülüm cinsinden bu, $Z^1 \to Z^1/B^1$ izdüşümünün eksi işaretlisidir. Demek ki $-\bar i$, $\varphi$'nin $Z^1$'deki bir ters görüntüsüdür. Birinci bağlantı morfizması $\varphi$'yi, değeri $A$'ya göre $u(x)i - i$ olan $x \mapsto x\bar i - \bar i$'nin sınıfının eksi işaretlisine gönderir.
3. $b(x) = u(x)i - i \in I^N$ elemanları $I^N$'deki ters görüntülerdir. Demek ki ikinci bağlantı morfizması, değerleri $A$'ya göre alınan $x \mapsto u(x)i - i$'nin sınıfını şunun sınıfına gönderir:
$$ (db)(x, y) = x\,b(y) - b(xy) + b(x) = u(x)u(y)i - u(xy)i = f(x, y)\,u(xy)i - u(xy)i = \varphi(f(x, y)) . $$
Son adım, $g = u(xy)$ için 1\. maddenin formülüdür. $f$ fonksiyonu, $u$ kesiti için genişlemenin çarpan kümesidir, dolayısıyla sınıfı $c$'dir. 2\. maddenin işaretiyle $-\varphi(f(x, y))$ elde ederiz. @prop:grss-edges gereğince $d_2\varphi = -\varphi_\ast c$'dir.
:::

::: solution exr:grss-dihedral-eight
1. $rs = sr^{-1}$ ve $r^{-2} = r^2$ olduğundan $rsr^{-1} = sr^2$'dir. Demek ki $r$ ile eşlenik alma $s$ ile $sr^2$'nin ve $a$ ile $b$'nin yerini değiştirir. $q$ satırında, $i \neq q - i$ olan $a^ib^{q-i}$ tek terimlileri çiftler hâlinde, rankı $1$ olan serbest $\mathbb{F}_2[Q]$-modülleri oluşturur. $q$ çift sayı ise $(ab)^{q/2}$, aşikâr etkili bir toplam terimi daha verir. Demek ki $p > 0$ için $E_2^{p,q}$'nun boyutu, çift sayı olan $q$ için $1$, tek sayı olan $q$ için $0$'dır. $p = 0$ için boyut, tek sayı olan $q$ için $(q + 1)/2$, çift sayı olan $q$ için $q/2 + 1$'dir. $p + q = n$ üzerinden toplam, $\lfloor n/2 \rfloor + 1$ artı $0 \leq q < n$ olan çift sayı $q$'ların sayısıdır, bu sayı da $\lceil n/2 \rceil$'dir. Toplam $n + 1$'dir.
2. $D_8$'i, $r$ ve $s$'nin üzerinde, mertebesi $8$ olan $\rho$ ile bir $\sigma$ yansıması üretsin. $\operatorname{res}(e) = \alpha a^2 + \beta b^2 + \gamma ab$ yazın. $a = 1$ ve $b = 0$ olan $\langle s \rangle$ alt grubuna kısıtlayın. $\sigma$ elemanının mertebesi $2$'dir, dolayısıyla genişleme orada parçalanır ve $\alpha = 0$'dır. $sr^2$'nin $\sigma\rho^2$ kaldırması da bir yansımadır, dolayısıyla $\beta = 0$'dır. $\langle r^2 \rangle$ üzerinde $a$ da $b$ de sıfırdan farklıdır. $r^2$'nin kaldırmaları, mertebesi $4$ olan $\rho^2$ ve $\rho^6$'dır. Demek ki genişleme orada parçalanmaz ve $\alpha + \beta + \gamma = 1$'dir. Demek ki $\gamma = 1$'dir.
3. İndeksi $2$ olan $N$ normal alt grubu için @eq:grco-transfer, $\operatorname{cor}(y)$'nin $N$'ye kısıtlamasının $y + ry$ olduğunu gösterir. $y = a^ib^j$ için bu, $a^ib^j + a^jb^i$'dir. $e^k$'nin kısıtlaması $(ab)^k$'dir. Bu elemanlar $E_2^{0,q}$ değişmezlerini gerer, dolayısıyla kenar morfizması örtendir ve her diferansiyel sol kenarda $0$'dır. $q = 0$ satırında da $0$'dır. $p > 0$ ve $q = 2k$ için $E_2^{p,q}$ konumunu, $E_2^{p,0} = H^p(C_2, \mathbb{F}_2)$'nin üreteci ile $(ab)^k \in E_2^{0,q}$'nun çarpımı gerer. @eq:spsq-leibniz işaret kuralı ve $r$ üzerinden tümevarım gereğince bütün $d_r$'ler $0$'dır. Demek ki $\dim H^n(D_4, \mathbb{F}_2)$, 1\. maddedeki toplamdır.
:::

::: solution exr:grss-brauer-maps
1. $z = \sum y_\sigma u_\sigma$ olsun. $x \in L$ için $zx = \sum y_\sigma\sigma(x)u_\sigma$ ve $xz = \sum xy_\sigma u_\sigma$'dır. Demek ki $z$, $L$ ile ancak ve ancak her $x \in L$ ve $y_\sigma \neq 0$ olan her $\sigma$ için $\sigma(x) = x$ ise değişmelidir. Bu, $\sigma \in N$ demektir. $\sigma \in N$ olan $u_\sigma$ elemanlarının çarpımları yalnızca $f$'nin $N$ üzerindeki değerlerini kullanır.
2. O ispatta $B = L$ ve $E = \operatorname{End}_k(L) \cong M_m(k)$ koyun. Bir birimsel elemanla eşlenik alma bir $C \otimes_k E \cong A_f \otimes_k L$ izomorfizmasıdır. $x \in L$ için $x \otimes 1$'i $1 \otimes x$'e gönderir, dolayısıyla $L$-cebirlerinin bir izomorfizmasıdır. Demek ki $M_m(C) \cong A_f \otimes_k L$ ve $\operatorname{Br}(L)$'de $[C] = [A_f \otimes_k L]$'dir. Demek ki kısıtlama $[B] \mapsto [B \otimes_k L]$'ye karşılık gelir.
3. @eq:grss-brauer gereğince bu, $\operatorname{Br}(M/L)^Q$'nun, $[B] \in \operatorname{Br}(M/k)$ olan $B \otimes_k L$ cebirlerinin sınıflarına göre bölüm grubudur.
:::

::: solution exr:grss-cech-h1
*İnceltme.* $\mathcal{V} = (V_j)$ olsun ve $V_j \subseteq U_{\tau(j)}$ olan $\tau$'yu seçin. Kozincirleri alterne fonksiyonlar olarak bütün indis dizilerine genişletiriz. $c \mapsto (c_{\tau(j)\tau(k)}|_{V_j \cap V_k})$ dönüşümü koçevrimleri koçevrimlere, kosınırları kosınırlara gönderir. $\tau'$ ikinci bir seçimse koçevrim koşulu, $V_j$ üzerinde $b_j = c_{\tau(j)\tau'(j)}$ ile $c_{\tau'(j)\tau'(k)} - c_{\tau(j)\tau(k)} = b_k - b_j$ verir. Demek ki $\check{H}^1$ üzerindeki dönüşüm $\tau$'ya bağlı değildir.

*Birebirlik.* $b_j \in \mathcal{F}(V_j)$ ile $c_{\tau(j)\tau(k)} = b_k - b_j$ olsun. $U_i \cap V_j$ üzerinde $e_i = b_j + c_{\tau(j)i}$ koyun. $U_i \cap V_j \cap V_k$ üzerinde $c_{\tau(j)i} - c_{\tau(k)i} = c_{\tau(j)\tau(k)} = b_k - b_j$'dir, dolayısıyla iki tanım uyuşur ve yapıştırmayla $e_i \in \mathcal{F}(U_i)$'dir. O zaman her $j$ için $V_j$ üzerinde $e_{i'} - e_i = c_{\tau(j)i'} - c_{\tau(j)i} = c_{ii'}$'dür. Demek ki $c$ bir kosınırdır.

*Birleşim.* $\tau$ dönüşümü, $\mathcal{I}(X)$ üzerinde birim dönüşüm olan bir $\check{C}(\mathcal{U}, \mathcal{I}^\bullet) \to \check{C}(\mathcal{V}, \mathcal{I}^\bullet)$ çift kompleks morfizması da verir. Demek ki @eq:grss-cech-h1 içindeki birebir $\check{H}^1(\mathcal{U}, \mathcal{F}) \to H^1(X, \mathcal{F})$ dönüşümleri inceltmeyle uyumludur. İki örtünün ortak bir inceltmesi vardır, dolayısıyla bu alt gruplar yönlü bir sistem oluşturur. $\alpha \in H^1(X, \mathcal{F})$ olsun. @prop:drvf-locally-zero gereğince her $i$ için $\alpha|_{U_i} = 0$ olan bir $\mathcal{U}$ açık örtüsü vardır. @eq:grss-cech-h1 gereğince $\alpha$, $\check{H}^1(\mathcal{U}, \mathcal{F})$'nin görüntüsündedir.
:::

::: solution exr:grss-evens
1. $\ell$, $[G : P]$ indeksini bölmez. Demek ki $\operatorname{cor} \circ \operatorname{res}$ bir izomorfizmadır ve kısıtlama $H^\ast(G, \mathbb{F}_\ell)$'yi $H^\ast(P, \mathbb{F}_\ell)$'nin içine gömer. $R$ üzerinde doğrusaldır. $R$ halkası değişmeli ve sonlu üretilmiştir, dolayısıyla Noether halkasıdır ve sonlu üretilmiş modüllerin alt modülleri sonlu üretilmiştir. Demek ki $H^\ast(G, \mathbb{F}_\ell)$, $R$ üzerinde sonlu üretilmiş bir modül ve sonlu üretilmiş bir halkadır.
2. $S = H^\ast(P/N, \mathbb{F}_\ell)[\zeta]$ koyun. $N$ grubu merkezîdir, dolayısıyla $E_2 = H^\ast(P/N, \mathbb{F}_\ell) \otimes H^\ast(N, \mathbb{F}_\ell)$'dir. $H^\ast(N, \mathbb{F}_\ell)$ halkası $\mathbb{F}_\ell[t^m]$ üzerinde sonlu üretilmiş bir modüldür. Demek ki $E_2$, $\zeta$'nın $t^m \in E_2^{0,2m}$ olarak etki ettiği $S$ üzerinde sonlu üretilmiş bir modüldür. $q = 0$ satırı ve $t^m$, üzerlerinde bütün diferansiyellerin $0$ olduğu sınıflardan oluşur. Demek ki bütün $d_r$'ler işaret farkıyla $S$-doğrusaldır ve bütün sayfalar $E_2$'nin alt modüllerinin bölüm modülleridir. $S$ halkası dereceli değişmeli, sonlu üretilmiş bir halkadır, dolayısıyla Noether halkasıdır. Demek ki $B_r \subseteq E_2$ kosınırlarının zinciri sabit olur ve o zaman bir $r$'den itibaren $d_r = 0$'dır. $E_\infty = E_r$ sayfası $S$ üzerinde sonlu üretilmiştir. Her derecede $H^\ast(P, \mathbb{F}_\ell)$'nin filtrasyonu sonludur, dolayısıyla $E_\infty$'un üreteçlerinin ters görüntüleri $H^\ast(P, \mathbb{F}_\ell)$'yi, şişirilmiş sınıfların ve $\zeta$'nın ürettiği halka üzerinde üretir.
3. Bu madde bir projedir. Bir yol, çarpımlar için bir transferdir: indeksi sonlu olan bir alt grup üzerindeki bir sınıftan bütün grup üzerinde, kısıtlaması eşleniklerin bir çarpımı olan bir sınıf elde edilir. $N$ üzerinde sıfırdan farklı olan $2$ dereceli bir sınıfa uygulandığında $\zeta$'yı verir.
:::

::: solution exr:grss-totaro
1. $Q \subseteq G$ içermesi $G \to Q$'nun bir kesitidir. $A^N = A$ olduğundan şişirme ile kısıtlamanın $H^n(Q, A) \to H^n(G, A) \to H^n(Q, A)$ bileşkesi birim dönüşümdür. Demek ki şişirme birebirdir. O, $q = 0$ satırının kenar morfizmasıdır ve çekirdeği oraya varan diferansiyellerin görüntülerinden oluşur.
2. $0$, $1$ ve $2$ satırları arasında üç tür diferansiyel vardır. $d_2$, $1$ satırından $0$ satırına ve $2$ satırından $1$ satırına, $d_3$ ise $2$ satırından $0$ satırına gider. 1\. madde gereğince yalnızca ikincisi, $d_2\colon E_2^{p,2} \to E_2^{p+2,1}$, sıfırdan farklı olabilir.
3. Bu madde bir projedir. Bir çelenk çarpım için $Q$, $N = H^m$'nin çarpanlarını permüte eder. @exr:grss-dihedral-eight alıştırmasının yöntemi düşünceyi gösterir: değişmez sınıflar, transferlerin ve eşleniklerin çarpımlarının kısıtlamalarıdır.
:::

::: solution exr:grss-compute-six
Kompleksin $n$ derecesinde $6^n$ fonksiyonu vardır. $4$ derecesinden $5$ derecesine giden diferansiyelin $7776$ satırlı ve $1296$ sütunlu bir matrisi vardır. Sonuçlar $n \leq 3$ için $H^n(S_3, \mathbb{Z}) = \mathbb{Z}, 0, \mathbb{Z}/2, 0$'dır. Boyutlar $\mathbb{F}_2$ üzerinde $1, 1, 1, 1, 1$ ve $\mathbb{F}_3$ üzerinde $1, 0, 0, 1, 1$'dir. $0 \to \mathbb{Z} \xrightarrow{\ell} \mathbb{Z} \to \mathbb{F}_\ell \to 0$'ın dizisi ve $H^3(S_3, \mathbb{Z}) = 0$, $H^3(S_3, \mathbb{F}_\ell)$'nin, $H^4(S_3, \mathbb{Z})$'nin $\ell$'nin sıfırladığı alt grubu olduğunu gösterir. Bunun mertebesi $\ell = 2$ ve $\ell = 3$ için $\ell$'dir. $6$ sayısı $H^4(S_3, \mathbb{Z})$'yi sıfırlar, dolayısıyla bu grup, @ex:grss-opening örneğindeki gibi, $\mathbb{Z}/6$'dır.
:::

::: solution exr:grss-lean-restriction
`H1InfRes_exact` lemması kısa kompleksin tam olduğunu söyler. Bir sıfır nesnesinden çıkan bir morfizma $0$'dır ve birinci dönüşümü $0$ olan tam bir kısa kompleksin ikinci dönüşümü monodur.

```lean
import Mathlib

open CategoryTheory Limits groupCohomology

universe u

example {k G : Type u} [CommRing k] [Group G] (A : Rep k G)
    (S : Subgroup G) [S.Normal]
    (h : IsZero (H1InfRes A S).X₁) : Mono (H1InfRes A S).g :=
  (H1InfRes_exact A S).mono_g (h.eq_of_src _ _)
```
:::
