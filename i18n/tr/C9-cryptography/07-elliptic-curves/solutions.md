---
title: Çözümler
source: content/C9-cryptography/07-elliptic-curves/solutions.md
source_hash: "a5ee4d79"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:eccp-opening
1. $166^2 = 27\,556 = 27 \cdot 1019 + 43$ ve $2^3 - 3 \cdot 2 + 41 = 43$.
2. $Q = (0, 0)$ noktasının mertebesi 2'dir, bu yüzden çift bir $k$ için $kQ = O$ olur. O zaman alıcı $O$ cevabını verir ve saldırgan $k \equiv 0 \pmod 2$ olduğunu öğrenir.
3. @prop:eccp-invalid-curve önermesinin 4. maddesi, $E$'nin grubunun mertebesinin asal olduğunu kullanır. Eş çarpan 4 ile $E(\mathbb{F}_p)$ grubunun mertebesi $4n$'dir ve denklemi sağlayan bir noktanın mertebesi 2 ya da 4 olabilir. O zaman $kQ$ cevabı $k \bmod 2$ ya da $k \bmod 4$ değerini söyler. Alıcı, tam doğrulamanın yaptığı gibi, ayrıca $nQ = O$ olduğunu test etmeli ya da yalnızca 4'ün katı olan anahtarlar kullanmalıdır.
:::

::: answer chk:eccp-edwards
1. $1^2 + 0^2 = 1 = 1 + d \cdot 1 \cdot 0$. @eq:eccp-edwards-add gereğince $2(1, 0) = \bigl(0/1, (0 - 1)/1\bigr) = (0, -1)$ ve $4(1, 0) = (0, -1) + (0, -1) = \bigl(0/1, (1 - 0)/1\bigr) = (0, 1)$ olur. Demek ki $(1, 0)$'ın mertebesi 4'tür.
2. $y = 1$ için denklem $x^2 + 1 = 1 + 34x^2$ verir, bu yüzden $33x^2 = 0$ olur. $\mathbb{F}_{1019}$ içinde $33 \ne 0$ olduğundan $x = 0$'dır. Genel olarak aynı adım yalnızca $d \ne 1$ gerektirir.
3. Her basamak, değeri ne olursa olsun, @eq:eccp-xdbl ile bir ikiye katlamaya ve @eq:eccp-xadd-proj ile bir toplamaya mal olur. $R_0 = O$ ve $R_1 = P$'den başlayarak 255 bitlik bir skaler 255 ikiye katlamaya ve 255 toplamaya mal olur.
:::

::: answer chk:eccp-endomorphisms
1. @eq:eccp-wnaf kuralı, sağdan başlayarak $0, 0, 0, -3, 0, 0, 0, 0, 0, 0, 1$ basamaklarını verir. Demek ki $w = 3$ için olduğu gibi $1000 = 2^{10} - 3 \cdot 2^3$'tür. Tabloda $P, 3P, 5P, 7P$ bulunur. Döngü sıfırdan farklı iki basamakla karşılaşır: en üst basamak için $P$ ile başlar ve sonra $3P$'nin bir çıkarmasını yapar. $O$'dan başlayan bir döngü iki toplama sayar.
2. $\beta^3 = 1$ olan bir $\beta \ne 1$ elemanının $\mathbb{F}_p^\times$ içindeki mertebesi 3'tür, bu yüzden 3, $p - 1$'i böler. $p \equiv 2 \pmod 3$ için, $\gcd(3, p - 1) = 1$ olduğundan $x \mapsto x^3$ dönüşümü $\mathbb{F}_p$'nin birebir örten bir dönüşümüdür. O zaman 1'in tek küp kökü $\beta = 1$'dir ve dönüşüm özdeşliktir.
3. $c_1 = 37 \cdot 500/1039 \approx 17.8$ ve $c_2 = 15 \cdot 500/1039 \approx 7.2$, 18 ve 7'ye yuvarlanır. O zaman $(k_1, k_2) = (500, 0) - 18(22, -15) - 7(15, 37) = (-1, 11)$ olur. Gerçekten $-1 + 11 \cdot 140 = 1539 = 1039 + 500$'dür ve program $500G = -G + 11\,\phi(G) = (741, 317)$ bulur.
:::

::: answer chk:eccp-anomalous
1. $p + 1 - t = p$, ancak ve ancak $t = 1$ ise sağlanır. Demek ki koşul $t$'nin bir değerini belirler ve $t = 1$, $\lvert t \rvert \le 2\sqrt{p}$ Hasse aralığındadır.
2. Son adımdan önce algoritma, $1 \le j < p$ olan $j\tilde{P}$ noktalarını ikiye katlar ve $2 \le j \le p - 2$ olan $j\tilde{P}$'ye $\tilde{P}$'yi ekler. $\tilde{P}$'nin mertebesi $p$ olduğundan bu noktalar $O$ ya da $\pm\tilde{P}$ değildir ve $p$ mertebesi tek sayı olduğundan hiçbirinde $\tilde{y} = 0$ olmaz. Demek ki $x_2 - x_1$ ve $2y_1$ paydaları $p$ ile aralarında asaldır. $pP$'ye geçen adım, $\tilde{S} = -\tilde{P}$ olan $S$'ye $P$'yi ekler. Orada $x_S - x_1$, $p$ ile bölünür ve madde 3, bir bölme yerine $t(pP)$'yi ondan okur.
3. $pP \in E(p^2)$ ise $v_p(t(pP)) \ge 2$ olur, bu yüzden $p^2$, $x_S - x_1$'i böler ve $\psi_P = 0$ olur. Madde 1 gereğince $t(pQ) \equiv k\,t(pP) \equiv 0 \pmod{p^2}$ olur, bu yüzden $\psi_Q = 0$ da olur. $0/0$ bölümü hiçbir şey vermez ve adım 6 yeni bir yükseltme çeker.
:::

::: answer chk:eccp-mov
1. $13 \equiv -1 \pmod 7$'dir, bu yüzden $13 \not\equiv 1$ ve $13^2 \equiv 1$ olur ve $k = 2$'dir. $7 \ne 13$ ve $7 \nmid 12$ olduğundan teorem uygulanır. Sonra $11 \equiv 1 \pmod 5$'tir, bu yüzden $k = 1$'dir. $5 \mid 10$ olduğundan teorem uygulanmaz. Madde 2 $E[5] \subseteq E(\mathbb{F}_{11})$ olduğunu ileri sürerdi, ama $E[5]$'in 25, $E(\mathbb{F}_{11})$'in 10 noktası vardır.
2. İki kez kullanılır. Madde 1'de, @prop:isog-roots-of-unity aracılığıyla $E[n] \subseteq E(\mathbb{F}_p)$'yi dışlar. Madde 2'de $s(p - 1) \equiv c \pmod n$'yi çözmemizi sağlar. Örnek olarak $\mathbb{F}_7$ üzerinde $y^2 = x^3 - x$'i ve $P = (0, 0)$ ile $n = 2$'yi alın. O zaman $E[2] = \{O, (0, 0), (1, 0), (-1, 0)\}$, $E(\mathbb{F}_7)$ içindedir, bu yüzden $E[2] \cap E(\mathbb{F}_7)$, $\langle P \rangle$ değildir.
3. $\zeta$ elemanı $\mu_{17}$ içindedir ve $1019 = 60 \cdot 17 - 1$'dir, bu yüzden $\zeta^{1019} = \zeta^{-1}$ olur. $z \mapsto z^{1019}$ dönüşümü $\mathbb{F}_{1019}$'u sabit bırakır ve $1019 \equiv 3 \pmod 4$ olduğundan $i$'yi $i^{1019} = -i$'ye gönderir. Demek ki $\zeta^{-1}$, $498 - 885i = 498 + 134i$ eşleniğidir. Gerçekten $498^2 + 885^2 \equiv 1 \pmod{1019}$ olur.
:::

::: answer chk:eccp-pairings
1. $Q = aP$ ve $R = bP$ yazın. Çift doğrusallık $\hat{e}(Q, R) = \hat{e}(P, P)^{ab} = \hat{e}(R, Q)$ verir.
2. $\langle P \rangle$ üzerinde her değer $e_n(aP, bP) = e_n(P, P)^{ab} = 1$'dir. Demek ki $e_n(X, Y) = e_n(P, Z)$ testi her üçlü için sağlanır ve cevabı hiçbir bilgi taşımaz.
3. Her tarafa, $e(aP, bP, cP, dP) = e(P, P, P, P)^{abcd}$ olan, dört noktalı bir $e$ dönüşümü gerekirdi; her taraf, diğerlerinin üç noktasındaki değerin kendi sırrına göre kuvvetini alırdı. Bir eşleşme yalnızca iki noktayı birleştirir. $\hat{e}(bP, cP)$ ve $dP$'den, bir tarafa yine $\hat{e}(P, P)^{bcd}$ gerekirdi ve eşleşme bunun için $\mathbb{G}_T \times \mathbb{G}$'den $\mathbb{G}_T$'ye bir dönüşüm vermez.
:::

::: answer chk:eccp-ibe
1. $d_{bob} = 50P$'dir ve $16 \equiv -1 \pmod{17}$ olmak üzere $50 = 2 \cdot 17 + 16$'dır, bu yüzden $d_{bob} = -P = (568, -136) = (568, 883)$ olur. Maske $V \oplus m$'dir ve ilk iki baytı $\texttt{5438} \oplus \texttt{6869} = \texttt{3c51}$'dir.
2. O adın anahtarı $s \cdot \beta(bP) = \beta(abP)$'dir. Onu vermek için $\mathcal{B}$'ye $abP$, yani $aP$ ve $bP$'nin hesaplamalı Diffie-Hellman değeri gerekirdi. $abP$ ile $\hat{e}(abP, cP) = \hat{e}(P, P)^{abc}$'yi hemen bulabilirdi ve $abP$'yi bilmez.
3. @eq:eccp-bls12 gereğince $p - \chi = (\chi - 1)^2(\chi^4 - \chi^2 + 1)/3 = \frac{(\chi - 1)^2}{3} \cdot r = hr$ olur. $\chi \equiv 1 \pmod 3$ olduğundan $h$ bir tam sayıdır.
:::

::: answer chk:eccp-isogenies
1. Burada $a = -1$, $b = 0$ ve $x_0 = 1$'dir, bu yüzden $v = 3 - 1 = 2$ olur. Görüntü $E' : y^2 = x^3 - 11x - 14$'tür. O zaman $4 \cdot (-11)^3 + 27 \cdot (-14)^2 = -5324 + 5292 = -32$ ve $j = 1728 \cdot (-5324)/(-32) = 287\,496 = 66^3$ olur. Bu, 1019 modülünde 138'dir, yani @ex:eccp-cgl içindeki $H(0)$ değeridir.
2. Bir eğrinin 2 mertebeli üç alt grubu vardır. Bunlardan biri son adımın dualinin çekirdeğidir ve ona giden bir adım geri adımdır. Demek ki iki seçenek kalır ve bir bit seçer. Geri adımın çekirdeğini $(r_0, 0)$ üretir; burada $r_0 = X(x_1)$, eski eğrinin sonraki $x_1$ kökünün görüntüsüdür.
3. Bir $[m_0]$ tam sayısının derecesi $m_0^2$'dir (@prop:isog-deg-n), yani bir karedir. Ama 7 tek sayı olduğundan $\deg \alpha = 2^{3 + 4} = 2^7$ bir kare değildir.
:::

## Alıştırmalar

::: solution exr:eccp-double
Önce $166^2 = 27\,556 = 27 \cdot 1019 + 43$ ve $2^3 - 3 \cdot 2 + 41 = 43$ olduğundan $G$ eğri üzerindedir. Teğetin eğimi $\lambda = (3 \cdot 2^2 - 3)/(2 \cdot 166) = 9/332$'dir. Öklid algoritması $1019 = 3 \cdot 332 + 23$, $332 = 14 \cdot 23 + 10$, $23 = 2 \cdot 10 + 3$ ve $10 = 3 \cdot 3 + 1$ verir. Geriye doğru yerine koyma şunu verir:
$$ 1 = 7 \cdot 10 - 3 \cdot 23 = 7 \cdot 332 - 101 \cdot 23 = 310 \cdot 332 - 101 \cdot 1019 , $$
bu yüzden $1/332 = 310$ ve $\lambda = 9 \cdot 310 = 2790 \equiv 752$ olur. O zaman $x_3 = 752^2 - 2 \cdot 2 = 565\,504 - 4$'tür. $565\,504 = 554 \cdot 1019 + 978$ olduğundan $x_3 = 974$'tür. Sonra $y_3 = 752(2 - 974) - 166$'dır. Burada $-972 \equiv 47$ ve $752 \cdot 47 = 35\,344 = 34 \cdot 1019 + 698$'dir, bu yüzden $y_3 = 698 - 166 = 532$ olur. Kontrol için $532^2 = 283\,024 \equiv 761$'dir. $974 \equiv -45$ ile sağ taraf $-91\,125 + 135 + 41 = -90\,949 \equiv 761$ olur, çünkü $90 \cdot 1019 = 91\,710$'dur.
:::

::: solution exr:eccp-edwards-identity
@eq:eccp-edwards-add toplamını tanımlı olduğu yerde kullanıyoruz; kare olmayan bir $d$ için, @thm:eccp-edwards-complete gereğince, her zaman tanımlıdır. $(0, 1) + (x, y)$ için iki payda da $1 + 0 = 1$'dir ve toplam $(0 \cdot y + 1 \cdot x, 1 \cdot y - 0 \cdot x) = (x, y)$'dir. $(x, y) + (-x, y)$ için birinci koordinat $(xy - yx)/(1 - dx^2y^2) = 0$'dır. İkincisi $(y^2 + x^2)/(1 + dx^2y^2)$'dir ve @eq:eccp-edwards gereğince 1'dir. Demek ki toplam $(0, 1)$'dir.

$(x, y)$'nin iki katı $\bigl(2xy/(1 + dx^2y^2), (y^2 - x^2)/(1 - dx^2y^2)\bigr)$'dir. Bu, ancak $xy = 0$ ise $(0, 1)$ olabilir. $x = 0$ ise $y^2 = 1$ olur; $(0, 1)$ noktası etkisizdir ve $2(0, -1) = (0, 1/1) = (0, 1)$'dir. $y = 0$ ise $x = \pm 1$ ve $2(\pm 1, 0) = (0, -1) \ne (0, 1)$ olur. Demek ki mertebesi 2 olan tek nokta $(0, -1)$'dir.
:::

::: solution exr:eccp-degree-1021
Derece, $1019 \equiv -2$'nin $(\mathbb{Z}/1021)^\times$ içindeki $k$ mertebesidir ve $k$, $1020$'yi böler. Programın da yinelediği ardışık kare alma şunları verir:
$$ (-2)^{20} = 2^{20} = 1048576 \equiv 9 , \qquad (-2)^{68} \equiv 802 , \qquad (-2)^{170} \equiv 1020 \equiv -1 , $$
dolayısıyla $(-2)^{340} = \bigl((-2)^{170}\bigr)^2 \equiv 1$ olur. Demek ki $k$, $340 = 2^2 \cdot 5 \cdot 17$'yi böler. $k$, 340'ın bir öz böleni olsaydı $340/2 = 170$'i, $340/5 = 68$'i ya da $340/17 = 20$'yi bölerdi. Yukarıdaki üç değer 1 değildir, bu yüzden $k = 340$'tır. Üsleri 20, 68, 170 ve 340 olan kuvvetler gerekti.
:::

::: solution exr:eccp-invalid-count
(a) $\{3, 5, 7, 11\}$ kümesinin toplamı 26, çarpımı $1155 \ge 1021$'dir. Toplamı en çok 25 olan bir kümenin çarpımının 1021'den küçük olduğunu gösteriyoruz. $q$ onun en büyük asalı olsun, bu yüzden $q \le 23$'tür; kalanı da toplamı en çok $25 - q$ olan, daha küçük asalların bir kümesidir.

- $q = 23$: kalanın toplamı en çok 2'dir ve çarpım en çok $23 \cdot 2 = 46$'dır.
- $q = 19$: kalanın toplamı en çok 6'dır ve en iyisi, $114$ çarpımıyla $\{2, 3\}$'tür.
- $q = 17$: kalanın toplamı en çok 8'dir ve en iyisi, $255$ çarpımıyla $\{3, 5\}$'tir.
- $q = 13$: kalanın toplamı en çok 12'dir ve en iyisi, $546$ çarpımıyla $\{2, 3, 7\}$'dir.
- $q = 11$: kalanın toplamı en çok 14'tür ve en iyisi, $770$ çarpımıyla $\{2, 5, 7\}$'dir.
- $q \le 7$: çarpım en çok $2 \cdot 3 \cdot 5 \cdot 7 = 210$'dur.

Demek ki en küçük toplam 26'dır. Programın yaptığı bir arama, toplamı 26 ve çarpımı en az 1021 olan tek kümenin $\{3, 5, 7, 11\}$ olduğunu doğrular. @ex:eccp-invalid-curve içindeki eğrilerin bu dört mertebeden noktaları vardır.

(b) Nokta $r = k \bmod 1001$ değerini verir. $0 \le k < 1021$ olduğundan anahtar $r$ ya da $r + 1001$'dir ve ikinci durum yalnızca $r < 20$ için ortaya çıkar. Bir $rG$ çarpması, $K$ ile karşılaştırılarak, karar verdirir. 437 anahtarı için yalnızca bir aday vardır, çünkü $437 + 1001 > 1020$'dir.
:::

::: solution exr:eccp-montgomery-proof
$D = (u_1 - u_2)^2$, $s = u_1 + u_2$ ve $q = u_1u_2$ yazın. $P \ne \pm Q$ olduğundan noktaların $u$'ları farklıdır, bu yüzden $D \ne 0$ olur.

(a) Kirişin eğimi $\lambda = (v_2 - v_1)/(u_2 - u_1)$'dir ve $Bv_j^2 = f(u_j)$'dir. Demek ki $B\lambda^2 = \bigl(f(u_1) + f(u_2) - 2Bv_1v_2\bigr)/D$ olur ve @eq:eccp-montgomery-add $u(P + Q) = B\lambda^2 - A - s = (S - 2Bv_1v_2)/D$ verir. $P - Q = P + (-Q)$ için $v_2$ yerine $-v_2$ koyun.

(b) $u_1^3 + u_2^3 = s^3 - 3qs$ ve $u_1^2 + u_2^2 = s^2 - 2q$ olduğundan $f(u_1) + f(u_2) = s^3 - 3qs + As^2 - 2Aq + s$ olur. Ayrıca $(A + s)D = (A + s)(s^2 - 4q) = As^2 - 4Aq + s^3 - 4qs$'dir. Fark $S = qs + 2Aq + s = s(q + 1) + 2Aq$'dur. Sonra
$$ (u_1^2 + Au_1 + 1)(u_2^2 + Au_2 + 1) = q^2 + Aqs + s^2 - 2q + A^2q + As + 1 , $$
olur ve $f(u_1)f(u_2)$ bunun $q$ katıdır. $S^2 = s^2(q + 1)^2 + 4Aqs(q + 1) + 4A^2q^2$ açılımını yapın. $S^2 - 4f(u_1)f(u_2)$ içinde $A$'lı terimler birbirini götürür ve
$$ S^2 - 4f(u_1)f(u_2) = s^2\bigl((q + 1)^2 - 4q\bigr) - 4q(q^2 - 2q + 1) = (q - 1)^2(s^2 - 4q) = (u_1u_2 - 1)^2 D . $$
olur. (a) gereğince $u(P + Q)\,u(P - Q) = (S^2 - 4B^2v_1^2v_2^2)/D^2 = \bigl(S^2 - 4f(u_1)f(u_2)\bigr)/D^2 = (u_1u_2 - 1)^2/D$'dir; bu @eq:eccp-xadd eşitliğidir.

(c) $2P \ne O$ olduğundan $v \ne 0$'dır. Teğetin eğimi $\lambda = f'(u)/(2Bv)$'dir, bu yüzden $B\lambda^2 = f'(u)^2/(4Bv^2) = f'(u)^2/(4f(u))$ olur. O zaman $u(2P) = B\lambda^2 - A - 2u = \bigl(f'(u)^2 - 4(A + 2u)f(u)\bigr)/(4f(u))$'dur. Şimdi $f'(u)^2 = 9u^4 + 12Au^3 + (4A^2 + 6)u^2 + 4Au + 1$ ve $4(A + 2u)f(u) = 8u^4 + 12Au^3 + (4A^2 + 8)u^2 + 4Au$'dur. Fark $u^4 - 2u^2 + 1 = (u^2 - 1)^2$ ve $4f(u) = 4u(u^2 + Au + 1)$'dir.

(d) @fig:eccp-ladder şeklinin eğrisinde $A = -33$ ve $u(P) = 72$'dir. Program $(72^2 - 1)^2/\bigl(4 \cdot 72(72^2 - 33 \cdot 72 + 1)\bigr) \equiv 503 = u(2P)$ bulur. $2P + P = 3P$ ve $2P - P = P$ için $u(3P)\,u(P) = 310 \cdot 72 \equiv 921$ ve $\bigl((503 \cdot 72 - 1)/(503 - 72)\bigr)^2 \equiv 921$ bulur. İki formül de $B$'yi içermez.
:::

::: solution exr:eccp-supersingular-proof
$a = p + 1 - \#E(\mathbb{F}_p)$ iz olsun. @def:ecff-supersingular gereğince $p \mid a$, @thm:ecff-hasse gereğince $\lvert a \rvert \le 2\sqrt{p}$ olur. $p \ge 5$ için, $p > 4$ olduğundan $2\sqrt{p} < p$'dir. Demek ki $\lvert a \rvert < p$, dolayısıyla $a = 0$ ve $\#E(\mathbb{F}_p) = p + 1$ olur.

$n > 2$, $n \mid p + 1$ olan bir asal olsun. O zaman $p \nmid p + 1$ olduğundan $n \ne p$'dir. $n \mid p - 1$ olsaydı $n$, $(p + 1) - (p - 1) = 2$'yi bölerdi; bu yanlıştır. Demek ki gömme derecesi 1 değildir. $n$, $(p - 1)(p + 1) = p^2 - 1$'i böldüğünden derece 2'dir.
:::

::: solution exr:eccp-ddh-pairing
$(P, X, Y, Z)$ girdisinde $\mathcal{D}$ ayırt edicisi $\hat{e}(X, Y)$ ve $\hat{e}(P, Z)$'yi hesaplar ve eşitlerse 1, değillerse 0 döndürür. $g = \hat{e}(P, P)$, mertebesi $n$ olan eleman olsun. $X = aP$, $Y = bP$ ve $Z = cP$ yazın. Çift doğrusallık gereğince iki değer $g^{ab}$ ve $g^c$'dir ve ancak ve ancak $c \equiv ab \pmod n$ ise eşittirler.

Gerçek dünyada $c = ab$'dir, bu yüzden $\mathcal{D}$ 1 olasılıkla 1 döndürür. Rastgele dünyada $c$, $\mathbb{Z}/n$ içinde düzgün dağılımlıdır ve $a$ ile $b$'den bağımsızdır. Sabit her $a, b$ için $c$'nin tam olarak bir değeri 1 verir, bu yüzden $\mathcal{D}$ $1/n$ olasılıkla 1 döndürür. @def:dlgc-ddh içindeki avantaj, $1 - 1/n$ farkıdır. Ayırt edici, her biri Miller algoritmasıyla $\mathbb{F}_{p^k}$ içinde $O(\log n)$ işlem olan iki eşleşme hesaplar.
:::

::: solution exr:eccp-joux-proof
Madde 1. Çift doğrusallık gereğince $\hat{e}(bP, cP)^a = (\hat{e}(P, P)^{bc})^a = \hat{e}(P, P)^{abc}$ olur. Aynı hesap $\hat{e}(aP, cP)^b$ ve $\hat{e}(aP, bP)^c$ için de bunu verir.

Madde 2. $\mathcal{B}$ algoritması $(q, \mathbb{G}, \mathbb{G}_T, P, \hat{e}, aP, bP, cP)$ alır, $\mathcal{E}$'yi tam olarak bu girdide çalıştırır ve $\mathcal{E}$'nin çıktısını döndürür. Değişimde grubu $\mathrm{Gen}$ yapar ve taraflar $a, b, c$'yi $\mathbb{Z}/q$ içinde bağımsız ve düzgün dağılımlı çeker. $\mathcal{E}$'nin görünümü, $aP, bP, cP$ ile birlikte $\mathrm{Gen}$'in çıktısıdır. Demek ki @def:eccp-bdh içinde $\mathcal{B}$'nin girdisinin dağılımı $\mathcal{E}$'nin görünümününkiyle aynıdır ve doğru cevaplar uyuşur: $K = \hat{e}(P, P)^{abc}$. Dolayısıyla $\mathrm{Adv}_{\mathrm{BDH}}(\mathcal{B}) = \varepsilon$ olur. $\mathcal{B}$'nin süresi, $\mathcal{E}$'nin süresi artı girdisinin kopyalanmasıdır.
:::

::: solution exr:eccp-bf-malleable
(a) Saldırgan herhangi bir $id^*$ ve farklı iki $m_0, m_1$ mesajı alır ve $c^* = (U, V)$ elde eder. $\Delta$, $n$ bitlik, sıfırdan farklı bir dizgi olsun. $id^*$ altında, $c^*$ olmayan $(U, V \oplus \Delta)$'nın şifresinin çözülmesini ister. Cevap $V \oplus \Delta \oplus H_2(\hat{e}(d_{id^*}, U)) = m_b \oplus \Delta$'dır. Saldırgan $\Delta$'yı ekler, $m_b$'yi elde eder ve $m_{b'} = m_b$ olan $b'$'yü döndürür. O zaman $\Pr[b' = b] = 1$ olur ve avantaj $\lvert 1 - \frac12 \rvert = \frac12$'dir.

(b) @sec:eccp-ibe kısmının sınama sorusu gereğince maske $\texttt{3c51}$'dir. Demek ki Bob $\texttt{5439} \oplus \texttt{3c51} = \texttt{6868}$, yani `hh` okur. $V$'nin ters çevrilen bir biti, `i`'nin son bitini ters çevirir.

(c) Simetri ve çift doğrusallıkla $\hat{e}(U, Q_{id})^s = \hat{e}(rP, Q_{id})^s = \hat{e}(Q_{id}, sP)^r = g_{id}^r$ olur. Demek ki otorite maske elemanını $U$, $H_1(id)$ ve $s$'den elde eder ve $m = V \oplus H_2(g_{id}^r)$'yi okur.
:::

::: solution exr:eccp-square-d
(a) $c^2 = d$ olduğundan
$$ x_2^2 + y_2^2 = \frac{1}{dy_1^2} + \frac{1}{dx_1^2} = \frac{x_1^2 + y_1^2}{dx_1^2y_1^2} = \frac{1 + dx_1^2y_1^2}{dx_1^2y_1^2} , $$
olur; burada $(x_1, y_1)$ için @eq:eccp-edwards kullanılır. Ayrıca $1 + dx_2^2y_2^2 = 1 + d/(d^2x_1^2y_1^2) = (dx_1^2y_1^2 + 1)/(dx_1^2y_1^2)$'dir. İki taraf uyuşur, bu yüzden $(x_2, y_2) \in E_d$'dir. O zaman $dx_1x_2y_1y_2 = d x_1y_1 \cdot \bigl(-1/(c^2x_1y_1)\bigr) = -1$ ve $1 + dx_1x_2y_1y_2 = 0$ olur.

(b) $(1/(cy_1), 1/(cx_1))$ noktası aynı hesapla $E_d$ üzerindedir, çünkü koordinatların yalnızca kareleri geçer. Onun için $dx_1x_2y_1y_2 = +1$'dir, bu yüzden $1 - dx_1x_2y_1y_2 = 0$ olur.

(c) $c = 2$ alın. Program $(2, 605)$'in $E_4$ üzerinde olduğunu kontrol eder. Burada $2 \cdot 605 = 1210 \equiv 191$ ve $191 \cdot 1003 = 188 \cdot 1019 + 1$ olduğundan $1/191 = 1003$'tür. Ayrıca $4 \cdot 255 = 1020$ olduğundan $1/4 = 255$'tir. Demek ki iki nokta $(1003, 764)$ ve $(1003, 255)$'tir. Program birincisi için $dx_1x_2y_1y_2 = 1018 = -1$, ikincisi için $1$ bulur.

(d) İspat $d = \bigl((x_1 + \varepsilon y_1)/(x_1y_1(x_2 + y_2))\bigr)^2$'ye ya da eksi işaretlerle aynısına, yani bir kareye ulaşmıştı. Kare olmayan bir $d$ için bu bir çelişkidir. $d = c^2$ için hiçbir çelişki yoktur; (a) ve (b) de böyle ikililerin var olduğunu gösterir.
:::

::: solution exr:eccp-glv-proof
$\Lambda$ kafesi $(n, 0)$ ve $(0, n)$'yi içerir, bu yüzden rankı 2'dir ve bir yuvar, noktalarının yalnızca sonlu tanesini içerir. Demek ki $v_1$ ve $v_2$ vardır.

(a) $v_2 \pm v_1$ vektörleri $v_1$'in katı değildir, bu yüzden $\lvert v_2 \pm v_1 \rvert \ge \lvert v_2 \rvert$ olur. Kare almak iki işaret için de $\pm 2 v_1 \cdot v_2 + \lvert v_1 \rvert^2 \ge 0$ verir, bu yüzden $2\lvert v_1 \cdot v_2 \rvert \le \lvert v_1 \rvert^2$ olur. Bir $w \in \Lambda$'nın $v_1, v_2$'nin tam sayı katsayılı bir birleşimi olmadığını varsayalım. Gerçel $x, y$ ile $w = xv_1 + yv_2$ yazın. $v_1$ ve $v_2$'nin tam sayı katlarını çıkararak $\lvert x \rvert, \lvert y \rvert \le \frac12$ olan bir $w' \in \Lambda$ elde edin; $w' \ne 0$'dır. $y = 0$ ise $w' = xv_1$, $v_1$'den kısadır; bu yanlıştır. $y \ne 0$ ise $w'$, $v_1$'in bir katı değildir, bu yüzden $\lvert w' \rvert \ge \lvert v_2 \rvert$ olur. Ama
$$ \lvert w' \rvert \le \lvert x \rvert \lvert v_1 \rvert + \lvert y \rvert \lvert v_2 \rvert \le \tfrac12(\lvert v_1 \rvert + \lvert v_2 \rvert) \le \lvert v_2 \rvert , $$
olur; burada $v_1$ ve $v_2$ paralel olmadığından, $x \ne 0$ ise birinci eşitsizlik kesindir. $x = 0$ ise $\lvert w' \rvert \le \frac12 \lvert v_2 \rvert$ olur. İki durumda da $\lvert w' \rvert < \lvert v_2 \rvert$'dir. Bu bir çelişkidir, bu yüzden $v_1, v_2$ bir tabandır. $\mathbb{Z}^2$ içindeki bir kafesin indeksi, bir tabanının determinantının mutlak değeridir, bu yüzden $\theta$ aralarındaki açı olmak üzere $\lvert v_1 \rvert \lvert v_2 \rvert \sin\theta = n$ olur. $\lvert \cos\theta \rvert = \lvert v_1 \cdot v_2 \rvert/(\lvert v_1 \rvert \lvert v_2 \rvert) \le \lvert v_1 \rvert/(2\lvert v_2 \rvert) \le \frac12$ olduğundan $\sin\theta \ge \sqrt{3}/2$ ve $\lvert v_1 \rvert \lvert v_2 \rvert \le 2n/\sqrt{3}$ elde ederiz.

(b) $(a, b) \in \Lambda$ için $a \equiv -b\lambda \pmod n$'dir, bu yüzden $a^2 - ab + b^2 \equiv b^2(\lambda^2 + \lambda + 1) \equiv 0 \pmod n$ olur. $(a, b) \ne 0$ için $a^2 - ab + b^2 = (a - b/2)^2 + 3b^2/4 > 0$'dır, bu yüzden en az $n$'dir. Ayrıca $\lvert ab \rvert \le (a^2 + b^2)/2$'dir, bu yüzden $a^2 - ab + b^2 \le \frac32(a^2 + b^2)$ olur. Dolayısıyla sıfırdan farklı her $v \in \Lambda$ için, özellikle $v_1$ için, $\lvert v \rvert^2 \ge 2n/3$ olur.

(c) (a) ve (b) gereğince $\lvert v_2 \rvert \le (2n/\sqrt{3})/\sqrt{2n/3} = 2n/\sqrt{2n} = \sqrt{2n}$ ve $\lvert v_1 \rvert \le \lvert v_2 \rvert$ olur. Yuvarlamadan $(k_1, k_2) = (c_1 - \lfloor c_1 \rceil)v_1 + (c_2 - \lfloor c_2 \rceil)v_2$ kalır; burada $\lfloor c \rceil$ en yakın tam sayıdır. Uzunluğu en çok $(\lvert v_1 \rvert + \lvert v_2 \rvert)/2 \le \sqrt{2n}$'dir ve $\lvert k_1 \rvert$ ile $\lvert k_2 \rvert$ en çok bu uzunluktadır. @ex:eccp-glv-toy içinde $v_1 \cdot v_2 = -225$ ve $2 \cdot 225 \le 709$'dur. Sınırlar $709 \ge 2 \cdot 1039/3 \approx 692.7$ ve $\sqrt{709 \cdot 1594} \approx 1063.1 \le 2 \cdot 1039/\sqrt{3} \approx 1199.7$ olur.
:::

::: solution exr:eccp-modified-pairing-proof
(a) $i \in \mathbb{F}_{p^2}$ olduğundan $\phi$, koordinatları $\mathbb{F}_{p^2}$ içinde olan noktaları yine böyle noktalara götürür ve @prop:eccp-modified-pairing önermesinden önceki hesap gereğince $\phi(x, y)$, $E$ üzerindedir. $(x, y) \mapsto (-x, iy)$ dönüşümü doğrusal ve tersinirdir, bu yüzden doğruları doğrulara götürür ve $\phi(O) = O$ ile, $O$'dan geçen düşey doğruları düşey doğrulara götürür. Bir doğru $E$'yi, katlılıkla sayılan üç noktada keser ve $\phi$ eğriyi kendisi üzerine götürdüğünden bu kesişimleri korur. Kiriş ve teğet kuralı gereğince, ancak ve ancak üç nokta bir doğru üzerindeyse $P_1 + P_2 + P_3 = O$ olur. Demek ki $\phi(P_1 + P_2) = \phi(P_1) + \phi(P_2)$ olur ve $\phi$'nin tersi $\phi^3$'tür. Son olarak $\phi(\phi(x, y)) = \phi(-x, iy) = (x, i^2y) = (x, -y) = -(x, y)$ olur.

(b) $P = (x, y)$ noktasının mertebesi tek sayı olan $n > 2$'dir, bu yüzden $y \ne 0$'dır, çünkü $y = 0$ olan noktaların mertebesi 2'dir. $iy$, $\mathbb{F}_p$ içinde olsaydı $i = iy/y$ de $\mathbb{F}_p$ içinde olurdu, ama $-1$, $p \equiv 3 \pmod 4$ modülünde bir kare değildir. Demek ki $\phi(P) \notin E(\mathbb{F}_p)$ ve özellikle $\phi(P) \notin \langle P \rangle$ olur. Ayrıca $n\phi(P) = \phi(nP) = O$'dur. $n \mid p + 1$ olduğundan $n \ne p$'dir. $\gcd(p - 1, p + 1) = 2$ ve $n$ tek sayı olduğundan $n \nmid p - 1$'dir. Ayrıca $3 + 1 = 4$'ün tek sayı olan bir asal çarpanı olmadığından $p > 3$'tür. Demek ki $\phi$ bir bozma dönüşümüdür ve @thm:eccp-mov $P$'ye uygulanır.

(c) $a, b \in \mathbb{Z}$ için, $e_n$'nin çift doğrusallığı gereğince ve $\phi$ bir homomorfizma olduğundan $\hat{e}(aP, bP) = e_n(aP, b\,\phi(P)) = e_n(P, \phi(P))^{ab}$ olur. Bu, iki argümanda çift doğrusal ve onlara göre simetriktir. (b) gereğince $T = \phi(P)$, $E[n] \setminus \langle P \rangle$ içindedir. Demek ki @thm:eccp-mov teoreminin 3. maddesi gereğince $R \mapsto e_n(R, T)$, $\langle P \rangle$ üzerinde birebirdir ve $\hat{e}(P, P) \ne 1$ olur. Mertebesi $n$ asalını böler, bu yüzden $n$'dir. $n \nmid p - 1$ ve $n \mid p^2 - 1$ olduğundan gömme derecesi 2'dir ve teoremin 3. maddesi $\mu_n \subseteq \mathbb{F}_{p^2}^\times$ verir.
:::

::: solution exr:eccp-degree-count
(a) $n_{\min} = p - 2\sqrt{p} + 1 = (\sqrt{p} - 1)^2$'dir. Demek ki $n_{\min}^{k + 1} > p^k$, $x = 1/\sqrt{p}$ ile $p(1 - x)^{2(k + 1)} > 1$ demektir. $0 < 1 - x < 1$ ve $2(k + 1) \le 14$ olduğundan Bernoulli eşitsizliği $(1 - x)^{2(k + 1)} \ge (1 - x)^{14} \ge 1 - 14x$ verir. Demek ki $\sqrt{p} \ge 15$ olduğundan sol taraf en az $p - 14\sqrt{p} = \sqrt{p}(\sqrt{p} - 14) \ge 15 > 1$'dir.

(b) Aralığın derecesi $k$ olan bir $n \ne p$ asalı $p^k - 1$'i böler. $p^k - 1$'in, katlılıkla sayılan, en az $n_{\min}$ büyüklüğünde $k + 1$ asal çarpanı olsaydı $p^k - 1 \ge n_{\min}^{k + 1} > p^k$ olurdu. Demek ki bunlardan en çok $k$ tane vardır. $k = 1$ için $n$ asalı, $n \ge n_{\min} > (p - 1)/2$ iken $p - 1$'i bölerdi. Son eşitsizlik $(\sqrt{p} - 1)(\sqrt{p} - 3) > 0$'dır. O zaman $n = p - 1$ olurdu; bu, çift ve 2'den büyüktür, dolayısıyla asal değildir. $k = 2, \dots, 6$ için en çok $2 + 3 + 4 + 5 + 6 = 20$ asal elde ederiz.

(c) $p = 1019$ için aralık $957 \le n \le 1083$'tür. Listedeki asal çarpanların hiçbiri onun içinde değildir: çarpanlar 509 ya da daha küçük veya 1301 ya da daha büyüktür. Demek ki aralığın hiçbir asalının derecesi en çok 6 değildir. Bu, en küçük derecenin $n = 1033$ için 12 olduğu @fig:eccp-degrees ile uyuşur. (b)'deki 20 sınırı burada keskin olmaktan uzaktır.
:::

::: solution exr:eccp-cgl-mirror
Programın sırası, başlangıçta $r_1 = 1$ ve $r_2 = -1$ verir. Demek ki 0 ile başlayan bir dizginin ilk adımının çekirdeği $\{O, (1, 0)\}$, 1 ile başlayanınki $\{O, (-1, 0)\}$'dır.

(a) @prop:eccp-cgl önermesinin 1. maddesi gereğince bir $\phi = \phi_s \cdots \phi_1$ yürüyüşünün $K$ çekirdeği $2^s$ mertebeli devirli bir gruptur. $\phi_1$'in 2 mertebeli çekirdeğini içerir; bu yüzden bu çekirdek, $K$'nin 2 mertebeli tek alt grubudur. Bu çekirdek, $x_0 = \pm 1$ olmak üzere $\{O, (x_0, 0)\}$'dır.

(b) @prop:isog-deg-n gereğince $E_0[2^s] \cong (\mathbb{Z}/2^s)^2$ olur. Mertebesi 2 olan bir $e$ noktasını sabit tutalım. $R \mapsto 2^{s - 1}R$ dönüşümü $E_0[2^s]$'yi $E_0[2]$ üzerine götürür, bu yüzden mertebesi $2^s$ olan bir $h$ için $e = 2^{s - 1}h$ olur. Koordinatlarla $h = (a, b)$'dir ve $a$ ya da $b$, diyelim ki $a$, tek sayıdır. O zaman $h$ ve $h' = (0, 1)$ bir taban oluşturur, çünkü $a$ determinantı $2^s$ modülünde tersinirdir. Bir $g = xh + yh'$ noktasında, ancak ve ancak $x$ tek sayı ve $y$ çift sayı ise $2^{s - 1}g = e$ olur. Bunlar, hepsinin mertebesi $2^s$ olan $2^{s - 1} \cdot 2^{s - 1} = 4^{s - 1}$ noktadır. $e$ noktasını içeren $2^s$ mertebeli devirli bir alt grubun, hepsi bu kümede olan $2^{s - 1}$ üreteci vardır ve böyle iki alt grubun ortak üreteci yoktur. Demek ki bunlardan $4^{s - 1}/2^{s - 1} = 2^{s - 1}$ tane vardır.

(c) (a) ve (b) gereğince çekirdekler, $2 \cdot 2^{s - 1} = 2^s$ alt grupluk bir kümededir. @prop:eccp-cgl önermesinin 1. maddesi gereğince $s$ uzunluğundaki $2^s$ dizgi, farklı $2^s$ çekirdek verir. Demek ki kümenin her alt grubu, tam olarak bir yürüyüşün çekirdeğidir.

(d) $\phi : E_0 \to E$, $0w$'nin $s$ uzunluğundaki yürüyüşü, $K$ de çekirdeği olsun. $[i](x, y) = (-x, iy)$ otomorfizması $(1, 0)$'ı $(-1, 0)$'a götürür, bu yüzden $[i]K$, mertebesi 2 olan noktası $(-1, 0)$ olan $2^s$ mertebeli devirli bir gruptur. (c) gereğince bu, bir $m'$ dizgisinin $\psi : E_0 \to E'$ yürüyüşünün çekirdeğidir ve $m'$, 1 ile başlar. $\phi[i]^{-1}$ izojenisinin çekirdeği $[i]K = \ker \psi$'dir. Bütün adımlar ayrılabilirdir, çünkü her çekirdeğin derece kadar noktası vardır. @lem:isog-factor gereğince bir $\lambda : E' \to E$ izojenisi için $\phi[i]^{-1} = \lambda\psi$ olur. Dereceler $\deg \lambda = 1$ verir, bu yüzden $\hat{\lambda}\lambda = [1]$'dir ve $\lambda$ bir izomorfizmadır. Dolayısıyla $j(E) = j(E')$, yani $m' = 1w'$ ile $H(0w) = H(1w')$ olur.
:::

::: solution exr:eccp-sidh-torsion
(a) $\alpha$ ayrılabilir olduğundan $\ker \alpha$'nın $D$ noktası vardır (@thm:isog-kernel-degree). $E[N] \cap \ker \alpha$'nın bir noktasının mertebesi $N$'yi ve $D$'yi böler, bu yüzden nokta $O$'dur. Ayrıca $R \in E[N]$ için $N\alpha(R) = \alpha(NR) = O$'dur. Demek ki $\alpha$, $E[N]$'yi $E_A[N]$ içine birebir götürür. @prop:isog-deg-n gereğince iki grubun da $N^2$ noktası vardır, bu yüzden dönüşüm birebir örtendir ve bir tabanın görüntüleri bir tabandır. $R = xP_B + yQ_B$ için $\alpha(R) = x\,\alpha(P_B) + y\,\alpha(Q_B)$ olur.

(b) @thm:isog-weil-properties teoreminin 5. maddesi ve @thm:isog-dual teoreminin 1. maddesi gereğince şu geçerlidir:
$$ e_N(\alpha P_B, \alpha Q_B) = e_N(P_B, \hat{\alpha}\alpha Q_B) = e_N(P_B, DQ_B) = e_N(P_B, Q_B)^D . $$

(c) $\beta = \alpha - \alpha'$, $\operatorname{Hom}(E, E_A)$'nın bir elemanı olsun ve $\beta \ne 0$ olduğunu varsayalım. $\beta$, ayrılabilir $[N]$ dönüşümünün çekirdeği olan $E[N]$'yi yok eder. @lem:isog-factor gereğince $\lambda \ne 0$ ile $\beta = \lambda[N]$ olur, bu yüzden $\deg \beta = N^2 \deg \lambda \ge N^2$'dir. @prop:isog-deg-quadratic gereğince $\deg \beta = \deg \alpha + \deg \alpha' + B(\alpha, -\alpha')$ ve $B(\alpha, -\alpha')^2 \le 4D^2$ olur. Demek ki $\deg \beta \le 4D$'dir; bu, $N^2 > 4D$ ile çelişir. Dolayısıyla $\beta = 0$'dır.

(d) SIDH'de $D = \ell_A^{e_A}$ ve $N = \ell_B^{e_B}$ aralarında asaldır ve yaklaşık aynı büyüklüktedir. Demek ki $N^2 > 4D$ sağlanır ve yayımlanan noktalar, $E$'den $E_A$'ya $D$ dereceli bütün izojeniler arasında gizli $\alpha$ izojenisini belirler. O zaman onun $\langle R_A \rangle$ çekirdeğini de belirlerler. (c) şıkkı $\alpha$'yı bulmak için verimli bir yöntem vermez. Onu bulmanın verimli olduğu, 2022'nin sonucudur [@nistir8545, Kısım 3.4].
:::

::: solution exr:eccp-fermat-quotient
(a) Fermat teoremi gereğince $a^{p - 1} \equiv 1 \pmod p$ olur, bu yüzden $q(a)$ tanımlıdır. $a \equiv a' \pmod{p^2}$ ise $a^{p - 1} \equiv a'^{p - 1} \pmod{p^2}$ ve $q(a) = q(a')$ olur. $a^{p - 1} \equiv 1 + p\,q(a)$ ve $b^{p - 1} \equiv 1 + p\,q(b) \pmod{p^2}$ yazın. Çarpım $1 + p(q(a) + q(b)) \pmod{p^2}$'dir, bu yüzden $q(ab) \equiv q(a) + q(b) \pmod p$ olur.

(b) Binom teoremi gereğince $(a + pc)^{p - 1} \equiv a^{p - 1} + (p - 1)a^{p - 2}pc \equiv a^{p - 1} - pca^{p - 2} \pmod{p^2}$ olur. $a^{p - 2} \equiv 1/a \pmod p$ olduğundan $q(a + pc) \equiv q(a) - c/a$ elde ederiz. $c$, $0, \dots, p - 1$ üzerinde dolaşırken bu, $p$ modülünde her değeri alır. $p = 5$ için $q(2) = 3$ ve $q(7) = 0$'dır. $p = 1019$ için program $q(2) = 724$ ve $q(1021) = 214 = 724 - 1/2$ bulur.

(c) Yükseltilmiş $E$ eğrisini sabit tutalım ve $P$ ile $P'$, $\tilde{P}$'nin onun üzerindeki iki yükseltmesi olsun. O zaman $R = P' - P$, $E(p)$ içindedir ve $t(pR) \equiv p\,t(R) \pmod{p^5}$'in değerlemesi en az 2'dir. @thm:tors-filtration gereğince $t(pP') \equiv t(pP) + t(pR) \equiv t(pP) \pmod{p^2}$ olur, bu yüzden $\psi_P$ yalnızca $\tilde{P}$'ye bağlıdır. Grubun $p$ mertebesi iki kez kullanılır. Birincisi, $p$ ile çarpma her yükseltmeyi $E(p)$ içine taşır. İkincisi, aynı çarpma $p$ mertebeli $E(p)/E(p^2)$ grubunu yok eder, bu yüzden yükseltmenin seçimi ortadan kalkar. $\mathbb{F}_p^\times$ için indirgemenin çekirdeği, $p^2$ modülünde $1 + p\mathbb{Z}$'dir ve $1 + pc \mapsto c$ onu $\mathbb{F}_p$'nin toplamsal grubuyla özdeşleştirir. $a$'yı bu çekirdeğe taşımak için $p - 1$ mertebesine göre kuvvetini alırız. Bu, çekirdek üzerinde $(1 + pc)^{p - 1} \equiv 1 - pc$ olarak etki eder; $p - 1$, $p$ ile aralarında asal olduğundan bu birebir örtendir. Demek ki, (b) şıkkının gösterdiği gibi, yükseltmenin belirsizliği kalır.

(d) $h$ böyle bir homomorfizma olsun. Her $a$ için $\mathbb{F}_p$ içinde $(p - 1)h(a) = h(a^{p - 1}) = h(1) = 0$ olur. $p - 1 \equiv -1$, $\mathbb{F}_p$ içinde tersinir olduğundan $h(a) = 0$'dır. Demek ki $\mathbb{F}_p^\times$ için bu toplamsal türden bir aktarım yoktur. Bir eğri üzerinde bu, $p$ mertebeli bir grup gerektirir; bu da anormal durumdur.
:::

::: solution exr:eccp-anomalous-compute
Paketin `TestSmartExercise` testi bu sayıları yineler. $1019^2$ modülünde @eq:eccp-lift, 5 ve 33'e indirgenen $A \equiv 156\,931$ ve $B \equiv 767\,340$ değerlerini verir. Program $S \equiv (358\,690, 85\,389)$ ve $T \equiv (606\,834, 730\,108)$ bulur. O zaman $x_S - x_1 = 358\,688 = 352 \cdot 1019$ ve $y_1 - y_S \equiv 414$ olur, bu yüzden $\psi_P = 352/414 = 55$'tir. Ayrıca $x_T - x_2 = 606\,305 = 595 \cdot 1019$ ve $y_2 - y_T \equiv 11$ olur, bu yüzden $\psi_Q = 595/11 = 332$'dir. Demek ki $\mathbb{F}_{1019}$ içinde $k = 332/55 = 321$'dir ve `Mul`, $321\tilde{P} = (529, 515)$ olduğunu doğrular.

Yükseltilmiş eğri, @ex:eccp-anomalous içindeki eğri değildir, çünkü $A$, $63\,183$ değil $156\,931$'dir. Yükseltilmiş her eğride $\psi$, @exr:eccp-fermat-quotient alıştırmasının (c) şıkkı gereğince, $\tilde{E}(\mathbb{F}_{1019}) \cong \mathbb{Z}/1019$'dan $\mathbb{F}_{1019}$'a bir homomorfizmadır. 0 olmayan böyle iki homomorfizma, $\mathbb{F}_{1019}^\times$ içindeki bir çarpan kadar farklıdır; bu çarpan burada $364/55 = 266$'dır. Çarpan $\psi_Q/\psi_P$ bölümünde sadeleşir. İki durumda da $\tilde{S} = -\tilde{P}$ olduğundan $y_1 - y_S \equiv 414 = 2 \cdot 207$'dir.
:::

::: solution exr:eccp-lean
```lean
example {F : Type*} [Field F] [DecidableEq F] (W : WeierstrassCurve.Affine F)
    (h : Nat.card W.Point = 1021) : IsAddCyclic W.Point := by
  have : Fact (Nat.Prime 1021) := ⟨by norm_num⟩
  exact isAddCyclic_of_prime_card h
```
İlk satır, 1021'in asal olduğunu `norm_num` ile ispatlar ve bu olguyu bir örnek (instance) yapar. `isAddCyclic_of_prime_card` lemması, eleman sayısı asal olan toplamsal bir grubun devirli olduğunu söyler. `W.Point`'in grup yapısını Mathlib'den bulur ve `h` varsayımı eleman sayısını verir. İspat Lean ve Mathlib ile kontrol edildi. İkinci bir ispat, `h ▸ dvd_rfl` ile `isAddCyclic_of_card_dvd_prime` kullanır.
:::
