---
title: "Çözümler"
source: content/G7-algebraic-varieties/10-grassmannians/solutions.md
source_hash: "ed6e11e8"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:grsm-opening
1. Özvektörler, $2$ özdeğeri için $(1, 0)$ ve $3$ için $(0, 1)$'dir. Transversaller $T_{(1, 0)} = \{ [s : 0 : t : 0] \}$ ve $T_{(0, 1)} = \{ [0 : s : 0 : t] \}$'dir. $L_4$'ü, $s/t$'nin özdeğer olduğu yerde, $[2 : 0 : 1 : 0]$ ve $[0 : 3 : 0 : 1]$'de keserler.
2. $L_3$ ile $L_4$'ün bir ortak noktası, $v = Av$ ve $v \ne 0$ olan bir $[v : v]$ noktasıdır. Böyle bir nokta ancak ve ancak $1$, $A$'nın bir özdeğeri ise vardır. $L_1$ ile $L_4$'ün bir ortak noktası, $Av = 0$ ve $v \ne 0$ olan bir $[0 : v]$ noktasıdır. Böyle bir nokta ancak ve ancak $\det A = 0$ ise vardır.
3. $9 = -1$ ve $-6 = -1$ olduğundan, karakteristik $5$'te $x^2 - x - 1 = (x - 3)^2$ olur. Demek ki $3$ biricik özdeğerdir. $A$ matrisi bir skaler matris değildir, dolayısıyla yalnız bir özdoğrusu vardır ve dört doğrunun hepsini tam olarak bir doğru keser.
:::

::: answer chk:grsm-variety
1. $[e_i]$ ve $[e_j]$ koordinat noktalarından geçen doğrunun yalnızca $p_{ij}$ koordinatı $\ne 0$'dır. Böyle $6$ doğru vardır, çünkü Grassmann varyetesinin bir noktası doğruyu belirler.
2. $-1 + 1 = 0$ olduğundan bağıntı sağlanır. $a = 0$ ve $b = 2$ için @alg:grsm-plucker, $[0 : 0 : 1 : 1]$ ve $[-1 : -1 : 0 : 0]$ noktalarını verir. Demek ki bu, $[0 : 0 : 1 : 1]$ ve $[1 : 1 : 0 : 0]$'dan geçen doğrudur.
:::

::: answer chk:grsm-klein
1. İki vektörde de $Q$'daki her çarpımın $0$ olan bir çarpanı vardır, dolayısıyla $Q = 0$'dır ve iki doğru da vardır. $B$'deki bütün çarpımlar da $0$'dır, dolayısıyla doğrular kesişir. Birinci doğru $[0 : 1 : 0 : 0]$ ve $[-1 : 0 : 0 : 1]$'den, ikincisi $[0 : 0 : 0 : 1]$ ve $[1 : 1 : 0 : 0]$'dan geçer. Ortak nokta $[1 : 1 : 0 : -1]$'dir.
2. Doğrular farklı olsun. Bunların ikisi bir $a$ noktasında kesişir ve bir $h$ düzlemini gerer. Üçüncü doğru ikisini de keser. $a$'yı içermiyorsa onları $h$'nin iki farklı noktasında keser, dolayısıyla $h$ içinde bulunur. Doğruların ikisi eşitse iddia doğrudur, çünkü kesişen iki doğru bir düzlemde bulunur.
3. Sonsuz çoklukta. $L$ doğrusunu, her $a \in L$ noktası için $\Pi_a$ düzlemleri ve her $h \supset L$ düzlemi için $\Pi_h$ düzlemleri içerir. Demek ki kuadriğin $L$ noktası, biri $L$ üzerindeki noktalar, öteki $L$'den geçen düzlemler için olmak üzere iki düzlem ailesinin üzerindedir. Her aile bir $\mathbb{P}^1$ ile parametrelenir.
:::

::: answer chk:grsm-incidence
1. Boyut $5$'tir. Bir $x$ noktasının üzerinde $x$'ten geçen düzlemler, yani bir $\mathbb{P}^2$, bir düzlemin üzerinde de onun noktaları, yani yine bir $\mathbb{P}^2$ bulunur. İki yol da $3 + 2$ verir.
2. $r = 3$ ile @prop:grsm-incidence önermesinin 2. maddesi gereğince $\binom{d + 2}{2}$ koşul vardır. $x_0 = 0$ düzlemi üzerinde $0$ olan $d$ dereceli formlar, $x_0$ ile $d - 1$ dereceli bir formun çarpımlarıdır. Demek ki koşulların sayısı $\binom{d + 3}{3} - \binom{d + 2}{3}$'tür; bu da aynı sayıdır.
3. $4 - 2 = 2$ bekleriz. İki aykırı $L$ ve $L'$ doğrusu için, $([u], [v])$'yi $[u \wedge v]$'ye gönderen $L \times L' \to \mathrm{Gr}(2, 4)$ dönüşümü bir morfizmadır. Birebirdir, çünkü ikisini de kesen ve $L$'ye ya da $L'$'ye eşit olmayan bir doğru, bunların her birini tek bir noktada keser. Görüntüsü, ikisini de kesen doğruların kümesidir. Kapalıdır ve indirgenemezdir, boyutu $\dim(L \times L') = 2$'dir (@thm:vdim-fibres).
:::

::: answer chk:grsm-lines
1. $d = 4$ için $\dim J = N - 1$'dir. Demek ki $\pi(J)$ uzayın tamamı olamaz ve sonlu lif işe yaramaz.
2. Evet. $J$ projektif olduğundan $\pi$ izdüşümü kapalı kümeleri kapalı kümelere gönderir. Demek ki $\dim \pi^{-1}([F]) \ge 1$ olan $[F]$'lerin kümesi @cor:vdim-semicontinuous gereğince kapalıdır. $[xyz - w^3]$'ü içermez. Tümleyeni, bize gereken açık kümedir.
3. $n = 5$ ve $d = 3$ ile sayı $2 \cdot 3 - 4 = 2$'dir.
:::

::: answer chk:grsm-schubert
1. Satır indirgeme şu indirgenmiş basamak matrisini verir:
$$ \begin{pmatrix} 0 & 1 & 0 & 1 \\ 0 & 0 & 1 & -1 \end{pmatrix} . $$
Pivotlar $1$ ve $2$ sütunlarındadır, dolayısıyla doğru $C_{12}$ içindedir.
2. $01, 02, 03, 04, 12, 13, 14, 23, 24, 34$ için $d(I)$ sayıları $6, 5, 4, 3, 4, 3, 2, 2, 1, 0$'dır. $q = 2$ için toplam $64 + 32 + 16 + 8 + 16 + 8 + 4 + 4 + 2 + 1 = 155$'tir. Çarpım formülü de $(31 \cdot 30)/(3 \cdot 2) = 155$ verir.
3. Bunlar $C_{01}$'in dışındaki doğrulardır, dolayısıyla sayıları $q^3 + 2q^2 + q + 1$'dir.
:::

::: answer chk:grsm-four-lines
1. Kuadriğin $u = \lambda v$ doğruları, $v = 0$ ile birlikte, $L_1$'in ailesini oluşturur. Demek ki $L_4 \ne L_2$ için $A = \lambda$ matrisi bir skaler matristir. İlk üç doğrunun bütün transversalleri $L_4$'ü keser ve bunlardan sonsuz çoklukta vardır.
2. Bu durumda $b_{12} = b_{13} = 0$'dır, dolayısıyla $x = y = 0$ ve $\Delta = z^2 = (b_{14}b_{23})^2$ olur. $L_1$ ile $L_4$ aykırı ve $L_2$ ile $L_3$ aykırı ise dördünü de tam iki doğru keser. Öteki durumlarda $\Delta = 0$'dır ve teoremin 1. maddesi uygulanamaz.
3. $\sigma_1^3 = \sigma_1\sigma_2 + \sigma_1\sigma_{11} = 2\sigma_{21}$. Genel üç doğrunun transversalleri, Klein kuadriğinde iki doğru demeti gibi sayılan bir eğri oluşturur: onun iki doğrusu genel bir dördüncü doğruyu keser. @ex:grsm-four-equations gereğince bu eğri bir koniktir.
:::

## Alıştırmalar

::: solution exr:grsm-two-lines
Birinci doğru $[1 : 0 : 1 : 0]$ ve $[0 : 1 : 0 : -1]$'den geçer. Demek ki $p_{02} = p_{13} = 0$ ve
$$ p_{01} = 1 , \qquad p_{03} = 1 \cdot (-1) - 0 = -1 , \qquad p_{12} = 0 - 1 \cdot 1 = -1 , \qquad p_{23} = 1 \cdot (-1) - 0 = -1 . $$

İkinci doğru $[0 : 1 : -1 : 0]$ ve $[0 : 1 : 0 : -1]$'den geçer. Demek ki $p'_{01} = p'_{02} = p'_{03} = 0$ ve
$$ p'_{12} = 1 \cdot 0 - (-1) \cdot 1 = 1 , \qquad p'_{13} = 1 \cdot (-1) - 0 \cdot 1 = -1 , \qquad p'_{23} = (-1)(-1) - 0 = 1 . $$
$B(p, p')$'de yalnızca $p'_{12}$, $p'_{13}$ ve $p'_{23}$'lü terimler kalır, dolayısıyla $B(p, p') = p_{01}p'_{23} - p_{02}p'_{13} + p_{03}p'_{12} = 1 - 0 - 1 = 0$ olur ve doğrular kesişir. Ortak nokta $[0 : 1 : 0 : -1]$'dir.
:::

::: solution exr:grsm-dimension
Boyut $3 \cdot 4 = 12$'dir ve $\binom{7}{3} = 35$ koordinat vardır, dolayısıyla $\mathrm{Gr}(3, 7) \subset \mathbb{P}^{34}$'tür. $r(7 - r) = 12$ denkleminin çözümleri $r = 3$ ve $r = 4$'tür. Demek ki başka yalnızca $\mathrm{Gr}(4, 7)$ vardır. @exr:grsm-dual gereğince iki varyete izomorftur bile.
:::

::: solution exr:grsm-point-plane
$a$'dan geçen doğruların koordinatları, $w = (1, 0, 2, 0)$ ve $x \in k^4$ olmak üzere, $w \wedge x$'inkilerdir:
$$ p_{01} = x_1 , \quad p_{02} = x_2 - 2x_0 , \quad p_{03} = x_3 , \quad p_{12} = -2x_1 , \quad p_{13} = 0 , \quad p_{23} = 2x_3 . $$
Demek ki $\Pi_a$ düzlemi şöyle verilir:
$$ p_{12} = -2p_{01} , \qquad p_{13} = 0 , \qquad p_{23} = 2p_{03} , $$
ve $p_{01}, p_{02}, p_{03}$ onun üzerinde koordinatlardır. Bu üç denklem bağımsızdır, dolayısıyla bir düzlem betimlerler ve bu düzlem $\Pi_a$ düzlemini içerir. Onun üzerinde $Q = p_{01} \cdot 2p_{03} - p_{02} \cdot 0 + p_{03} \cdot (-2p_{01}) = 0$'dır.

$a$ ve $[x]$'ten geçen bir doğru ancak ve ancak $x_1 = 0$, yani $p_{01} = 0$ ise $x_1 = 0$ düzlemindedir. Demek ki bu doğrular $\Pi_a$ içindeki $p_{01} = 0$ doğrusunu, yani bir doğru demetini oluşturur.
:::

::: solution exr:grsm-f7
Hücrelerin $7^4, 7^3, 7^2, 7^2, 7, 1$ noktası vardır. Toplam $2401 + 343 + 49 + 49 + 7 + 1 = 2850$'dir.

İkinci sayım için: $\mathbb{P}^3$'ün $\mathbb{F}_7$ üzerinde $1 + 7 + 49 + 343 = 400$ noktası vardır. Bir noktadan geçen doğrular bir $\mathbb{P}^2$'nin noktalarına karşılık gelir, dolayısıyla bunlardan $57$ tane vardır. Her doğrunun $8$ noktası vardır. Demek ki doğruların sayısı $400 \cdot 57/8 = 50 \cdot 57 = 2850$'dir.
:::

::: solution exr:grsm-dual
$\sum_j x_jy_j$ formu dejenere değildir. Demek ki $\dim W^\perp = n - r$ ve $(W^\perp)^\perp = W$ olur. Bu nedenle dönüşüm birebir örtendir ve tersi, $\mathrm{Gr}(n - r, n)$'den giden aynı türden dönüşümdür. Böyle her dönüşümün bir morfizma olduğunu göstermek yeter ve bu, $G_I$ haritaları üzerinde yapılabilir.

$I$, $r$ sütun numarasından oluşan bir küme, $I^c$ de tümleyeni olsun. $W \in G_I$'nın matrisi, @prop:grsm-charts önermesindeki gibi, $I$ sütunlarında birim matris ve $i \in I$, $j \in I^c$ için $x_{ij}$ elemanları olan $X$ olsun. Burada satırları $I$'nın elemanlarıyla numaralıyoruz. $j \in I^c$ için $y_j$, $j$ sütunundaki elemanı $1$, her $i \in I$ için $i$ sütunundaki elemanı $-x_{ij}$ ve öteki sütunlardaki elemanları $0$ olan vektör olsun. $y_j$'nin $X$'in $i$ satırıyla çarpımı $-x_{ij} + x_{ij} = 0$'dır. Demek ki $n - r$ tane $y_j$ vektörü $W^\perp$ içindedir. Bağımsızdırlar, dolayısıyla bir tabandırlar. $W^\perp$'in $G_{I^c}$ haritasındaki matrisini oluştururlar. Haritaların koordinatlarında dönüşüm $x_{ij} \mapsto -x_{ij}$'dir; bu bir morfizmadır.

Şimdi $r = 2$ ve $n = 4$ olsun. $a = [w]$ ise $a$'dan geçen $\mathbb{P}(W)$ doğruları $w \in W$ olanlar, yani $W^\perp \subset w^\perp$ olanlardır. Demek ki $\Pi_a$, $h = \mathbb{P}(w^\perp)$ olmak üzere $\Pi_h$'ye gider. Aynı biçimde $\Pi_h$ de bir $\Pi_a$ düzlemine gider. Dönüşüm iki aileyi birbirine dönüştürür.
:::

::: solution exr:grsm-cone
Bir $g \in \mathrm{GL}_4(k)$ matrisi, $\mathbb{P}^5$ üzerinde $\mathrm{Gr}(2, 4)$'ü kendisine ve kesişen doğruları kesişen doğrulara gönderen bir projektif dönüşümle etki eder. Demek ki $L$'nin $x_0 = x_1 = 0$ doğrusu olduğunu varsayabiliriz. $0$ olmayan biricik koordinatı $p_{23}$'tür. @prop:grsm-klein önermesinin 2. maddesi gereğince, koordinatları $x_{ij}$ olan bir doğru ancak ve ancak $x_{01} = 0$ ise $Y$ içindedir. Demek ki $Y$, koordinatları $x_{02}, x_{03}, x_{12}, x_{13}, x_{23}$ olan $\mathbb{P}^4$'ün şöyle verilen alt kümesidir:
$$ g = x_{03}x_{12} - x_{02}x_{13} = 0 . $$
$x_{03}$'ün bir polinomu olarak $g$'nin derecesi $1$'dir ve $x_{12}$ ile $-x_{02}x_{13}$ katsayılarının ortak çarpanı yoktur. Demek ki $g$ indirgenemezdir. Bu nedenle $Y$ indirgenemezdir, boyutu $3$'tür ve $I(Y) = (g)$ olur (@thm:pvar-nullstellensatz).

$I(Y) = (g)$ olduğundan $Y$'nin bir noktası ancak ve ancak $g$'nin bütün kısmi türevleri orada $0$ ise tekildir (@def:tspc-projective: aksi hâlde projektif teğet uzayın boyutu $3$'tür). Türevler $x_{12}$, $x_{03}$, $-x_{13}$, $-x_{02}$ ve $x_{23}$ için $0$'dır. Bunların biricik ortak sıfırı $x_{02} = x_{03} = x_{12} = x_{13} = 0$ olan noktadır. Bu, $L$ noktasıdır.

Buradan $Y$'nin biçimi görülebilir. $x_{23}$ değişkeni $g$ içinde bulunmaz. Demek ki $Y$, $\mathbb{P}^3$ içindeki $x_{03}x_{12} = x_{02}x_{13}$ kuadriği üzerinde, tepe noktası $L$ olan bir konidir.
:::

::: solution exr:grsm-incidence
Kümeye $J$ diyelim. $W \in G_I$ ve $X$ onun haritadaki, satırları $X_1, \dots, X_r$ olan matrisi olsun.

*Kapalılık.* Ancak ve ancak $t_1, \dots, t_r$ değişkenli $F(t_1X_1 + \dots + t_rX_r)$ formu $0$ ise $W$ üzerinde $F = 0$'dır. Burada $k$'nin sonsuz olduğunu kullanıyoruz. Bu formun katsayıları, $X$'in $x_{lj}$ elemanlarında ve $F$'nin katsayılarında polinomlardır ve $F$'nin katsayılarına göre doğrusaldır. Demek ki @prop:mrat-product önermesinin 4. maddesi gereğince $J \cap (G_I \times \mathbb{P}(S_d))$, $G_I \times \mathbb{P}(S_d)$ içinde kapalıdır. $G_I \times \mathbb{P}(S_d)$ açık kümeleri çarpımı örter. Demek ki $J$ kapalıdır ve bir projektif varyetedir.

*Lifler.* $W$ verilsin ve $k^n$'nin, ilk $r$ vektörü $W$'nin bir tabanı olan bir tabanını seçin. Bu tabana ait $y_1, \dots, y_n$ koordinatlarında bir formun $W$'ye kısıtlaması, $y_{r + 1} = \dots = y_n = 0$ koymaktır. Bu, $S_d$'den $y_1, \dots, y_r$'deki $d$ dereceli formların uzayına örten bir doğrusal dönüşümdür ve bu uzayın boyutu $\binom{r - 1 + d}{d}$'dir. $r < n$ olduğundan çekirdek $y_n^d$'yi içerir, dolayısıyla $0$ değildir. Demek ki $J \to \mathrm{Gr}(r, n)$'nin $W$ üzerindeki lifi bir projektif uzaydır; $\mathbb{P}(S_d)$'nin, boyutu $\dim \mathbb{P}(S_d) - \binom{r - 1 + d}{d} \ge 0$ olan bir doğrusal alt uzayıdır. Bu sayı $W$'ye bağlı değildir.

*Sonuç.* İzdüşüm örtendir, $\mathrm{Gr}(r, n)$ indirgenemezdir ve boyutu $r(n - r)$'dir, lifler de indirgenemezdir ve boyutları aynıdır. Demek ki @thm:vdim-irreducible, $J$'nin indirgenemez olduğunu ve boyutunun @eq:grsm-incidence-dim ile verilen boyut olduğunu gösterir.
:::

::: solution exr:grsm-quadric-line
$k^4$ içinde, üzerinde $F$'nin $0$ olduğu, $2$ boyutlu bir alt uzay arıyoruz. $\beta$ fonksiyonu simetrik bir çift doğrusal formdur ve $\beta(x, x) = F(2x) - 2F(x) = 2F(x)$'tir. Ayrıca
$$ F(sx + ty) = s^2F(x) + st\,\beta(x, y) + t^2F(y) . $$
$V(F)$ kümesi boş değildir (@thm:vdim-hypersurface). $p \ne 0$ ve $F(p) = 0$ olsun ve $p^\perp$, $\beta(p, x) = 0$ olan bütün $x$'lerin uzayı olsun. Tek bir doğrusal denklemle verilir, dolayısıyla boyutu en az $3$'tür. $\beta(p, p) = 2F(p) = 0$ olduğundan $p$'yi içerir.

Demek ki $p$'yi içermeyen, $2$ boyutlu bir $E \subset p^\perp$ alt uzayı vardır. $F$'nin $E$'ye kısıtlaması iki değişkenli $2$ dereceli bir formdur ya da $0$'dır. İki durumda da $e \ne 0$ olan bir $e \in E$ sıfırı vardır (@prop:pvar-line-hypersurface). O zaman $p$ ve $e$ bağımsızdır ve $F(p) = \beta(p, e) = F(e) = 0$ olduğundan bütün $s, t$ için $F(sp + te) = 0$ olur. Demek ki $[p]$ ve $[e]$'den geçen doğru $V(F)$ içindedir. İspat her karakteristikte geçerlidir.
:::

::: solution exr:grsm-full-flags
1. $1 \le m \le n - 1$ için $Y_m = \mathrm{Fl}(1, \dots, m; n)$ olsun. O zaman $Y_1 = \mathbb{P}^{n - 1}$ ve $Y_{n - 1} = \mathrm{Fl}_n$ olur. $Y_{m + 1} \to Y_m$ izdüşümü $W_{m + 1}$'i unutur. Projektif varyetelerin bir morfizmasıdır ve örtendir. $(W_1, \dots, W_m)$ üzerindeki lif, $m + 1$ boyutlu bütün $W_{m + 1} \supset W_m$'lerin kümesidir. $\omega$, $W_m$'nin bir tabanının kama çarpımı ise bunlar $v \notin W_m$ olan $[\omega \wedge v]$ noktalarıdır. $v \mapsto \omega \wedge v$ doğrusal dönüşümünün görüntüsünün projektif uzayını oluştururlar. Bu dönüşümün çekirdeği $W_m$'dir (@cor:wedge-span), dolayısıyla görüntünün boyutu $n - m$'dir. Demek ki lif indirgenemezdir ve boyutu $n - m - 1$'dir.

   @thm:vdim-irreducible gereğince bütün $Y_m$'ler indirgenemezdir ve
$$ \dim \mathrm{Fl}_n = (n - 1) + (n - 2) + \dots + 1 = \frac{n(n - 1)}{2} . $$
2. Bir bayrak aynı adımlarla seçilir. $W_m$ verildiğinde, $\mathbb{F}_q^n$'nin onu içeren $W_{m + 1}$ alt uzayları, boyutu $n - m$ olan $\mathbb{F}_q^n/W_m$ uzayında $0$'dan geçen doğrulara karşılık gelir. Bunlardan $(q^{n - m} - 1)/(q - 1)$ tane vardır. $m = 0, 1, \dots, n - 2$ için $j = n, n - 1, \dots, 2$ olan çarpanları elde ederiz. $j = 1$ için çarpan $1$'dir.
:::

::: solution exr:grsm-ideal
1. $p_{01}$'in bir polinomu olarak $Q$'nun derecesi $1$, katsayıları $p_{23}$ ve $-p_{02}p_{13} + p_{03}p_{12}$'dir. $p_{23}$ değişkeni indirgenemezdir ve ikinci katsayıyı bölmez. Demek ki katsayıların ortak çarpanı yoktur ve $Q$ indirgenemezdir. $R$'de tek türlü çarpanlama olduğundan $(Q)$ bir asal idealdir ve radikaline eşittir. @prop:grsm-klein ve @thm:pvar-nullstellensatz gereğince $I(\mathrm{Gr}(2, 4)) = I(V(Q)) = (Q)$ olur.
2. Plücker bağıntısı $Q \in \ker \varphi$ olduğunu söyler. Şimdi $f \in \ker \varphi$ olsun. $\varphi$ homomorfizması $d$ dereceli formları $2d$ dereceli formlara gönderir. Demek ki $f$'nin her homojen parçası çekirdektedir ve $f$'nin bir form olduğunu varsayabiliriz. $k^4$ içindeki bağımsız vektörlerin her $(u, v)$ ikilisi için $f(p(u, v)) = 0$ olur. Demek ki $f$, $\mathrm{Gr}(2, 4)$'ün bütün noktalarında $0$'dır ve 1. madde $f \in (Q)$ verir. (Sıfırdan farklı sabit bir $f$ çekirdekte değildir.)
3. $(Q)$ idealindeki $d$ dereceli formlar, $g$'nin derecesi $d - 2$ olmak üzere $Qg$ çarpımlarıdır ve $g$, $Qg$ tarafından belirlenir. Demek ki boyut şudur:
$$ \binom{d + 5}{5} - \binom{d + 3}{5} , $$
   burada ikinci sayı $d < 2$ için $0$'dır. $d = 1$ için boyut $6$, $d = 2$ için $21 - 1 = 20$'dir.
:::

::: solution exr:grsm-quadric-conics
1. @exr:grsm-quadric-line gereğince $X$ içinde bir doğru vardır ve koordinatları, bu doğru $x_0 = x_1 = 0$ olacak biçimde seçeriz. O zaman $F$'nin her tek terimlisi $x_0$'ı ya da $x_1$'i içerir. Demek ki $A$ ve $B$ doğrusal formlar olmak üzere $F = x_0A + x_1B$ olur. $F$'nin birinci türevleri, $x_0, x_1, A, B$'nin $k$ içinde katsayılı doğrusal bileşimleridir ve $F$'nin her terimi bu dört formdan birini içerir. Bu dört doğrusal form bağımlı olsaydı $\mathbb{P}^3$ içinde bir ortak sıfırları olurdu. Orada $F$ ve bütün türevleri $0$ olurdu, ama $F$ pürüzsüz bir formdur. Demek ki dört form bağımsızdır ve yeni koordinatlar olarak $u_0 = x_0$, $v_1 = A$, $u_1 = x_1$, $v_0 = -B$ alabiliriz. O zaman $F = u_0v_1 - u_1v_0$ olur.
2. Bir $[u : v]$ noktası ancak ve ancak $u$ ile $v$ orantılı ise, yani $a \in k^2$, $a \ne 0$ ve $[s : t] \in \mathbb{P}^1$ olmak üzere $[u : v] = [sa : ta]$ ise $X$ üzerindedir. Demek ki $X$ şu doğruları içerir:
$$ T_a = \{ [sa : ta] : [s : t] \in \mathbb{P}^1 \} , \qquad L_{[s : t]} = \{ [sb : tb] : b \in k^2 , \ b \ne 0 \} . $$

   *Başka doğru yoktur.* $X$ içindeki bir doğru farklı $[sa : ta]$ ve $[s'b : t'b]$ noktalarından geçsin. $c \in k$ olan bütün $[sa + s'cb : ta + t'cb]$ noktaları $X$ üzerindedir. Demek ki $k^2$'nin $sa + s'cb$ ve $ta + t'cb$ vektörlerinin determinantı $0$'dır. Bu determinant $c(st' - s't)\det(a, b)$'ye eşittir. Demek ki $[s : t] = [s' : t']$'dir ya da $a$ ile $b$ orantılıdır. Birinci durumda doğru $L_{[s : t]}$, ikinci durumda $T_a$'dır.

   *Koordinatlar.* @ex:grsm-four-equations örneğindeki gibi $x_0 = u_0$, $x_1 = u_1$, $x_2 = v_0$, $x_3 = v_1$ olsun. $a = (a_0, a_1)$ için $T_a$ doğrusu $[a : 0]$ ve $[0 : a]$'dan geçer, dolayısıyla
$$ p_{01} = p_{23} = 0 , \quad p_{02} = a_0^2 , \quad p_{03} = p_{12} = a_0a_1 , \quad p_{13} = a_1^2 . $$
   Bunlar, $p_{01} = p_{23} = 0$, $p_{03} = p_{12}$ düzlemindeki $p_{02}p_{13} = p_{03}^2$ koniğinin noktalarıdır. $L_{[s : t]}$ doğrusu $[s : 0 : t : 0]$ ve $[0 : s : 0 : t]$'den geçer, dolayısıyla
$$ p_{02} = p_{13} = 0 , \quad p_{01} = s^2 , \quad p_{03} = st , \quad p_{12} = -st , \quad p_{23} = t^2 . $$
   Bunlar, $p_{02} = p_{13} = 0$, $p_{12} = -p_{03}$ düzlemindeki $p_{01}p_{23} = p_{03}^2$ koniğinin noktalarıdır. Birinci konik üzerinde $p_{02}$ ya da $p_{13}$, $0$'dan farklıdır; ikincisi üzerinde ise ikisi de $0$'dır. Demek ki konikler ayrıktır.
:::

::: solution exr:grsm-chow
$\bar R = R/(Q)$ yazın. @exr:grsm-ideal gereğince bu bir tamlık bölgesidir ve formları, $\mathrm{Gr}(2, 4)$ üzerinde fonksiyonlar olarak $R$ içindeki formlardır.

1. @prop:grsm-meeting gereğince $Z$ kapalıdır, indirgenemezdir ve boyutu $3$'tür. *Plan.* Bir harita üzerinde $Z$, $\mathbb{A}^4$ içinde bir hiperyüzeydir, dolayısıyla orada tek bir denklemi vardır. Onu homojen hâle getirir, sonra sonsuzda hiçbir şeyin kaybolmadığını gösteririz.

   Bir $p_{ij}$ koordinatı $Z$ üzerinde özdeş olarak $0$ değildir. $k^4$'ün koordinatlarını, bu $p_{01}$ olacak biçimde numaralayalım. $Z' = Z \cap G_{01}$ kümesi $Z$'nin boş olmayan açık bir alt kümesidir, dolayısıyla indirgenemezdir ve boyutu $3$'tür; ayrıca $G_{01} \cong \mathbb{A}^4$ içinde kapalıdır. $k[\mathbb{A}^4]$ içinde, $Z'$ üzerinde $0$ olan bir $f \ne 0$ polinomu alın. $Z'$ indirgenemez olduğundan $f$'nin indirgenemez çarpanlarından biri olan bir $g$, $Z'$ üzerinde $0$'dır. Demek ki $Z' \subseteq V(g)$ olur. İki küme de indirgenemezdir ve boyutları $3$'tür, dolayısıyla $Z' = V(g)$ ve $I(Z') = (g)$ olur (@prop:avar-hypersurface).

   $G_{01}$ üzerindeki koordinatlar, işaret farkıyla, $p_{02}/p_{01}$, $p_{03}/p_{01}$, $p_{12}/p_{01}$, $p_{13}/p_{01}$'dir ve $p_{23}/p_{01}$ bunların bir polinomudur. Demek ki $G \in \bar R$, $e$ dereceli bir form olmak üzere $g = G/p_{01}^e$ olur. $e \ge 0$ sayısını olabildiğince küçük alalım. O zaman $p_{01}$, $\bar R$ içinde $G$'yi bölmez ya da $e = 0$'dır. $g$ sabit olmadığından $e = 0$ durumu olanaksızdır.

   $p_{01}$ elemanı $\bar R$'nin bir asal elemanıdır. Gerçekten $\bar R/(p_{01}) = R/(p_{01}, p_{02}p_{13} - p_{03}p_{12})$'dir. Bu, beş değişkenli bir polinom halkasının indirgenemez bir polinom modülündeki halkasıdır, dolayısıyla bir tamlık bölgesidir.

   Şimdi $H \in \bar R$, $Z$ üzerinde $0$ olan $m$ dereceli bir form olsun. O zaman $H/p_{01}^m$, $Z'$ üzerinde $0$'dır, dolayısıyla $k[G_{01}]$ içinde $g$'nin bir katıdır. $p_{01}$'in kuvvetleriyle çarptıktan sonra $\bar R$ içinde, $A$ bir form ve $N \ge 0$ olmak üzere, $p_{01}^NH = GA$ elde ederiz. $p_{01}$ asal olduğundan ve $G$'yi bölmediğinden, $N \ge 1$ ise $A$'yı böler. $p_{01}$ çarpanlarını birer birer sadeleştirir ve $H = GA'$ elde ederiz. Demek ki $H$, $G$'nin bir katıdır. Tersine, $G$, $Z$ içinde yoğun olan $Z'$ üzerinde $0$'dır, dolayısıyla $Z$ üzerinde de $0$'dır.

   Demek ki $Z$'nin $\bar R$ içindeki idealini $G$ üretir. Kapalı $Z$ kümesi kendi idealinin sıfır kümesidir, dolayısıyla $\mathrm{Gr}(2, 4)$ üzerinde $G$'nin sıfır kümesidir.

2. *Plan.* Bir düzlemdeki bir noktadan oluşan $(a, h)$ bayrakları, boyutu $3 + 2 = 5$ olan indirgenemez bir $\mathcal{F} = \mathrm{Fl}(1, 3; 4)$ varyetesi oluşturur. Boyutu en çok $4$ olan kapalı bir kümenin dışında $G$ formunun $(a, h)$ doğru demeti üzerinde $e$ basit sıfırı olduğunu ve bu sıfırların $C \cap h$'nin noktalarına karşılık geldiğini göstereceğiz.

   *Sıfırlar $C \cap h$'nin noktalarıdır.* $a \notin C$ ise $(a, h)$ doğru demetinin $Z$ içindeki doğruları, $a$'yı $C \cap h$'nin noktalarına birleştiren doğrulardır. $C \not\subset h$ olduğunu, dolayısıyla $C \cap h$'nin sonlu olduğunu ve $a$'nın, $C \cap h$'nin iki noktasından geçen bir doğru üzerinde olmadığını varsayalım. O zaman $C \cap h$'nin farklı noktaları doğru demetinin farklı doğrularını verir. Demek ki doğru demetinin $Z$ içindeki doğrularının sayısı $\lvert C \cap h \rvert$'dir.

   Bu özellikleri taşımayan bayraklar, boyutu en çok $4$ olan bir küme oluşturur. $a \in C$ ise $1 + 2 = 3$ parametre vardır. Şimdi $a$, iki farklı $c, c' \in C \cap h$ noktasından geçen doğrunun üzerinde olsun. $(c, c')$ için $2$, ikisinden geçen $h$ düzlemi için $1$ ve doğru üzerindeki $a$ noktası için $1$, dolayısıyla toplam $4$ parametre vardır. $C \subset h$ ise ya $C$ bir doğrudur ve $h$ için $1$, $a$ için $2$ parametre vardır ya da böyle yalnız bir $h$ düzlemi vardır ve $a$ için $2$ parametre vardır. Her durumda küme, boyutu bu olan bir varyetenin bir görüntüsüdür.

   *Basit sıfırlar.* Bir doğru demeti $\mathbb{P}^5$ içinde bir doğrudur, dolayısıyla $G$'nin ona kısıtlaması iki değişkenli $e$ dereceli bir formdur. $\mathcal{W}$, $a \in L \subset h$ ve $L \in Z$ olan $(L, a, h)$ üçlülerinin kümesi olsun. $\mathcal{W} \to Z$'nin $L$ üzerindeki lifi, $L$ ile, $L$'den geçen düzlemlerin $\mathbb{P}^1$'inin çarpımıdır. Demek ki $\mathcal{W}$ indirgenemezdir ve boyutu $3 + 2 = 5$'tir (@thm:vdim-irreducible). $\mathcal{D} \subset \mathcal{W}$, $G$'nin $(a, h)$ doğru demeti üzerinde $L$'de en az çift katlı bir sıfırının olduğu ya da doğru demetinin tamamı üzerinde $0$ olduğu üçlülerin kümesi olsun. $a = [w]$, $L = [w \wedge x]$ ve $h = \mathbb{P}(\langle w, x, y \rangle)$ ile bu, $G(w \wedge (x + ty))$ içinde $t$'nin katsayısının $0$ olduğunu söyler. $\mathcal{W}$ üzerinde yerel olarak $w, x, y$'yi regüler fonksiyonlar olarak seçebiliriz, dolayısıyla $\mathcal{D}$ kapalıdır.

   $\mathcal{D} \ne \mathcal{W}$ olduğunu gösterelim. @thm:tspc-smooth-dense gereğince $Z' = V(g) \subset \mathbb{A}^4$ hiperyüzeyinin pürüzsüz bir $L$ noktası vardır. $I(Z') = (g)$ olduğundan orada $dg$ diferansiyeli $0$ değildir. $k^4$'ün koordinatlarını, $L$, $G_{01}$ haritasının orijini, yani $L = [e_0 \wedge e_1]$ olacak biçimde değiştirelim. $c, c' \in \langle e_2, e_3 \rangle$ olmak üzere $L$, $e_0 + c$ ve $e_1 + c'$'den geçiyorsa bunu, $e_0 \mapsto e_0 - c$ ve $e_1 \mapsto e_1 - c'$ olan ve $e_2$ ile $e_3$'ü sabit tutan dönüşüm yapar. Haritayı korur ve $\mathbb{A}^4$'ün bir ötelemesidir, dolayısıyla $L$'de $dg$ yine $0$ değildir. Haritanın noktaları $2 \times 2$ $N$ matrisleridir ve $N$, $e_0 + N_1$ ve $e_1 + N_2$'den geçen doğruya aittir. Burada $N_1$ ve $N_2$, $\langle e_2, e_3 \rangle$ içindeki vektörler olarak, $N$'nin satırlarıdır. $N$'nin rankı $1$, satırları $N_1 = \lambda_0 y$ ve $N_2 = \lambda_1 y$ olsun. $tN$ matrislerine ait doğrular $a = [\lambda_1e_0 - \lambda_0e_1]$ noktasını içerir ve $h = \mathbb{P}(\langle e_0, e_1, y \rangle)$ düzleminde bulunur. Demek ki bunlar, biri dışında, $(a, h)$ doğru demetinin doğrularıdır. $g(tN)$ içinde $t$'nin katsayısı $dg(N)$'dir. Rankı $1$ olan matrisler bütün $2 \times 2$ matrislerin uzayını gerer ve $dg \ne 0$'dır. Demek ki rankı $1$ olan bir $N$ için $dg(N) \ne 0$ olur. O zaman $G$'nin bu doğru demeti üzerinde $L$'de basit bir sıfırı vardır ve $(L, a, h) \notin \mathcal{D}$'dir.

   Demek ki $\dim \mathcal{D} \le 4$'tür ve $\mathcal{D}$'nin $\mathcal{F}$ içindeki görüntüsü, boyutu en çok $4$ olan kapalı bir kümedir. $(a, h)$ bu görüntüde değilse $G$, doğru demeti üzerinde özdeş olarak $0$ değildir: aksi hâlde doğru demetinin her $L$ doğrusu $Z$ içinde bulunurdu ve $(L, a, h) \in \mathcal{D}$ olurdu. Demek ki $G$'nin doğru demeti üzerinde yalnızca basit sıfırları vardır ve bunlardan tam $e$ tane vardır (@prop:pvar-line-hypersurface).

   *Sonuç.* $E \subset \mathcal{F}$, dışarıda bıraktığımız bütün bayrakların kümesinin kapanışı olsun. Boyutu en çok $4$'tür. Bütün $(a, h)$ bayrakları $E$ içinde olan $h$ düzlemlerinin kümesi @cor:vdim-semicontinuous gereğince kapalıdır, çünkü bunlar $E$ içindeki lifinin boyutu en az $2$ olan düzlemlerdir. Bu, bütün düzlemlerin kümesi değildir, çünkü öyle olsaydı $\dim E = 5$ olurdu. Başka her $h$ düzlemi için $(a, h) \notin E$ olan bir $a$ noktası vardır ve o zaman $\lvert C \cap h \rvert = e$ olur.
:::

::: solution exr:grsm-f2-cubic
Koordinatları $x, y, z, w$ ile gösterin. Şu form
$$ N = x^3 + y^3 + z^3 + x^2y + y^2z + xz^2 + xyz $$
$\mathbb{F}_2^3$'ün sıfırdan farklı yedi vektörünün her birinde $1$ değerini alır. Şunu alın:
$$ F = N + w(x^2 + y^2 + z^2 + xy + yz + zx) + w^3 . $$

*$\mathbb{F}_2$ üzerinde doğru yoktur.* $\mathbb{F}_2$ üzerindeki iki noktanın gerdiği bir doğru, $w = 0$ düzlemini $\mathbb{F}_2$ üzerinde bir noktada keser: bu, $\mathbb{F}_2$ üzerinde iki bilinmeyenli bir doğrusal denklemdir. Ama bu düzlem üzerinde $F = N$'dir ve $N$'nin $\mathbb{F}_2$ üzerinde sıfırı yoktur. Demek ki doğru $V(F)$ içinde bulunmaz.

*$N$ nereden gelir?* $\theta$, $x^3 + x^2 + 1$'in bir sıfırı olsun. Bu polinomun $\mathbb{F}_2$ içinde sıfırı yoktur, dolayısıyla indirgenemezdir ve $\theta \in \mathbb{F}_8$'dir. Sıfırları $\theta, \theta^2, \theta^4$'tür. Demek ki bunların toplamı $1$, ikişer ikişer çarpımlarının toplamı $0$ ve üçünün çarpımı $1$'dir. Şunları koyun:
$$ a = \theta x + \theta^2 y + \theta^4 z , \qquad b = \theta^2 x + \theta^4 y + \theta z , \qquad c = \theta^4 x + \theta y + \theta^2 z . $$
O zaman $a + b + c = x + y + z$ olur. $ab + bc + ca$ içinde $x^2$'nin katsayısı $0$'dır, $y^2$ ve $z^2$'ninkiler de öyledir. $xy$'nin katsayısı altı çarpımın toplamıdır:
$$ (\theta \cdot \theta^4 + \theta^2 \cdot \theta^2) + (\theta^2 \cdot \theta + \theta^4 \cdot \theta^4) + (\theta^4 \cdot \theta^2 + \theta \cdot \theta) = 0 + (\theta + \theta^2 + \theta^4)^2 = 1 , $$
$yz$ ve $zx$ için de aynı biçimdedir. Demek ki $ab + bc + ca = xy + yz + zx$ olur.

$abc$'yi aynı biçimde hesaplayalım. $x^3$'ün katsayısı $\theta^7 = 1$'dir. $x^2y$'nin katsayısı $\theta^4 + \theta^9 + \theta^8 = \theta^4 + \theta^2 + \theta = 1$, $xy^2$'ninki ise $\theta^6 + \theta^5 + \theta^{10} = \theta^6 + \theta^5 + \theta^3 = 0$'dır. $xyz$'nin katsayısının altı terimi $1, 1, 1, \theta^3, \theta^6, \theta^{12} = \theta^5$'tir ve toplamları $1$'dir. $x, y, z$'nin yerine $y, z, x$ koyarsak $a, b, c$ yalnızca yer değiştirir, dolayısıyla öteki katsayılar bundan çıkar. Demek ki $abc = N$ olur.

$x, y, z \in \mathbb{F}_2$ için $b = a^2$ ve $c = b^2 = a^4$ olur, çünkü karakteristik $2$'de kare alma toplamsaldır. Demek ki $N = a^7$'dir. $a \ne 0$ ise $N = 1$'dir, çünkü $\mathbb{F}_8 \setminus \{ 0 \}$'ın $7$ elemanı vardır. $a = 0$ ise yalnızca $x = y = z = 0$ için sağlanır, çünkü $\theta, \theta^2, \theta^4$, toplamları $1 \ne 0$ olan, sıfırdan farklı, birbirinden farklı üç elemandır. Bu, $N$'nin değerleri hakkındaki ifadeyi ispatlar; bunu yedi satırlık bir tabloda da kontrol edebilirsiniz.

*Pürüzsüzlük.* $(x, y, z)$'den $(a, b, c)$'ye geçiş tersinirdir. $D$ matrisi, satırları $(\theta, \theta^2, \theta^4)$, $(\theta^2, \theta^4, \theta)$, $(\theta^4, \theta, \theta^2)$ olan simetrik bir matristir ve yukarıdaki toplamlar gereğince $D^2$ birim matristir. $s = a + b + c$ ve $e_2 = ab + bc + ca$ ile
$$ F = abc + w(s^2 + e_2) + w^3 . $$
Karakteristik $2$'de $s^2$'nin türevi $0$'dır. Demek ki $a$, $b$, $c$ ve $w$ için kısmi türevler şunlardır:
$$ bc + w(b + c) , \qquad ca + w(c + a) , \qquad ab + w(a + b) , \qquad s^2 + e_2 + w^2 . $$
Koordinatları cebirsel kapanışta olan bir noktada dördünün de $0$ olduğunu varsayalım. İlk üçünün toplamı $e_2 + 2ws = e_2$'dir, dolayısıyla $e_2 = 0$ olur. Sonuncusu $w^2 = s^2$ verir, dolayısıyla $w = s$ olur. O zaman birincisi şudur:
$$ bc + (a + b + c)(b + c) = bc + ab + ac + b^2 + c^2 = e_2 + (b + c)^2 = (b + c)^2 . $$
Demek ki $b = c$'dir. Simetri gereğince $a = b = c$ olur. O zaman $0 = e_2 = 3a^2 = a^2$, dolayısıyla $a = b = c = 0$ ve $w = s = 0$ olur. Bu, $\mathbb{P}^3$'ün bir noktası değildir. Demek ki $F$ pürüzsüz bir formdur ve $V(F)$ pürüzsüz bir yüzeydir (@prop:tspc-smooth-form).
:::

::: solution exr:grsm-closure
$Z_I$, @prop:grsm-closure önermesindeki gibi, $J \ge I$ olan $C_J$ hücrelerinin birleşimi olsun. $J \ge I$ ve $J \ne I$ için $C_J$ üzerinde $p_I = 0$'dır, çünkü $I \ge J$ yanlıştır. Demek ki $C_I$, $Z_I$'nın $p_I \ne 0$ olan noktalarının kümesidir. $Z_I$ içinde açıktır ve boş değildir. $Z_I$ indirgenemez ise $C_I$, $Z_I$ içinde yoğundur (@prop:avar-dense) ve kapanışı $Z_I$'dır. Bu yüzden altı $Z_I$ kümesinin indirgenemez olduğunu gösterelim. $Z_I$ kümesi, $J \not\ge I$ olan bütün $J$'ler için $p_J = 0$ ile verilir.

- $Z_{01} = \mathrm{Gr}(2, 4)$, @prop:grsm-charts gereğince indirgenemezdir.
- $Z_{02}$, $p_{01} = 0$ ile verilir. Bunlar $M$'yi kesen doğrulardır. Küme @prop:grsm-meeting gereğince indirgenemezdir.
- $Z_{03}$, $p_{01} = p_{02} = p_{12} = 0$ ile verilir. @prop:grsm-closure gereğince $C_{03}$, $C_{13}$ ve $C_{23}$'ün birleşimidir. Bunlar, son sütunda bir pivotu olan, yani $e_3 \in W$ olan $W$'lerdir. Demek ki $Z_{03}$, $\Pi_P$ düzlemidir.
- $Z_{12}$, $p_{01} = p_{02} = p_{03} = 0$ ile verilir. Bunlar, $0$ sütununda pivotu olmayan, yani $W \subset E_1$ olan $W$'lerdir. Demek ki $Z_{12}$, $\Pi_H$ düzlemidir.
- $Z_{13}$, $C_{13}$ ile $C_{23}$'ün birleşimidir. Bunlar $e_3 \in W \subset E_1$ olan $W$'lerdir. Bu, $(P, H)$ doğru demetidir, yani $\mathbb{P}^5$ içinde bir doğrudur.
- $Z_{23}$ tek bir noktadır.
:::

::: solution exr:grsm-catalan
$V = k^{n + 1}$ olsun; böylece $\mathbb{P}^n$'nin doğruları, boyutu $2(n - 1)$ olan $\mathrm{Gr}(2, n + 1)$ varyetesinin noktalarıdır.

1. $I = \{ i_1 < i_2 \}$, $\{ 0, \dots, n \}$'nin bir alt kümesi olsun. $W \in C_I$'yı, $w_l \in E_{i_l}$ olmak üzere $\langle w_1, w_2 \rangle$ olarak yazın. Demek ki $W \subset E_{i_1}$'dir ve $W$, $E_{i_2}$ ile, boyutu en az $1$ olan bir uzayda kesişir. İki koşul da kapalıdır ve $X_I$ üzerinde sağlanır. Tersine, ikisini de sağlayan bir doğrunun sıçramaları $j_1 \ge i_1$ ve $j_2 \ge i_2$'dir. Bütün bu doğruların kümesi, $A = \mathbb{P}(E_{i_2})$ ve $B = \mathbb{P}(E_{i_1})$ için $x \in L \cap A$ ve $L \subset B$ olan $(x, L)$ ikililerinin kümesinin görüntüsüdür. İkililerin bu kümesi, lifleri $\mathbb{P}(E_{i_1}/x)$ olmak üzere $A$'nın üzerindedir. Demek ki indirgenemezdir, doğruların kümesi de indirgenemezdir. $C_I$'yı, $p_I \ne 0$ açık alt kümesi olarak içerir. Demek ki $X_I$'dır.

   $\dim A = n - i_2 = n - 1 - a$ ve $\dim B = n - i_1 = n - b$ ile $a = i_2 - 1$ ve $b = i_1$ elde ederiz. Demek ki $n - 1 \ge a \ge b \ge 0$'dır ve bütün bu ikililer ortaya çıkar. $d(I)$ sayısı $(n - i_1 - 1) + (n - i_2) = 2(n - 1) - a - b$'dir, dolayısıyla koboyut $a + b$'dir.

2. $N(\dots)$, @thm:grsm-schubert teoremindeki sayılar olsun. Bunlar genel herhangi bir bayrak listesiyle hesaplanabilir. Burada $\sigma_{n - 1, n - 1}$ bir noktanın sınıfıdır.

   *İki koşul.* $a + b + c + d = 2(n - 1)$ olsun. Genel bayraklar alın: $\sigma_{a, b}$ için $A \subset B$, $\sigma_{c, d}$ için $A' \subset B'$. İki koşulu da sağlayan bir $L$ doğrusu $A$'yı keser ve $B'$ içinde bulunur, dolayısıyla $A \cap B'$ ile kesişir. Aynı biçimde $A' \cap B$ ile de kesişir. Genel alt uzaylar için boyutlar şunlardır:
$$ \dim(A \cap B') = n - 1 - a - d , \qquad \dim(A' \cap B) = n - 1 - c - b , $$
   burada negatif bir sayı kesişimin boş olduğu anlamına gelir. İki sayının toplamı $0$'dır. İkisi birden $0$ değilse biri negatiftir ve $L$ doğrusu yoktur. İkisi de $0$ ise $d = n - 1 - a$ ve $c = n - 1 - b$ olur. Kesişimler iki nokta, $x$ ve $y$'dir. Burada $A \cap A' = \emptyset$'dir, çünkü boyutu $n - 2 - a - c = b - a - 1 < 0$ olurdu. Demek ki $x \ne y$'dir. $xy$ doğrusu $B \cap B'$ içindedir, $A$'yı ve $A'$'yü keser ve biricik çözümdür. Demek ki $(c, d) = (n - 1 - b, n - 1 - a)$ ise $N = 1$, değilse $N = 0$'dır.

   Buradan, koboyutu $e + f$ olan bir $\tau$ sınıfında $\sigma_{e, f}$'nin katsayısının, noktanın $\tau \cdot \sigma_{n - 1 - f, n - 1 - e}$ içindeki katsayısı olduğu çıkar. Bunu $\tau = \sigma_{1, 0}\sigma_{a, b}$'ye uygulayalım.

   *Üç koşul.* $a + b + c + d = 2(n - 1) - 1$ olsun ve $K$, koboyutu $2$ olan genel bir alt uzay olsun. $K$'yi kesen ve $(a, b)$ ile $(c, d)$ için koşulları sağlayan $L$ doğrularını sayalım. Bu kez $\dim(A \cap B')$ ve $\dim(A' \cap B)$ sayılarının toplamı $1$'dir. Biri negatif ise böyle bir doğru yoktur. Geriye iki durum kalır.

   *Durum 1:* $\dim(A \cap B') = 1$'dir ve $A' \cap B$ bir $y$ noktasıdır. O zaman $d = n - 2 - a$ ve $c = n - 1 - b$ olur. $A \cap A'$ kesişiminin boyutu $n - 2 - a - c = b - a - 1 < 0$ olurdu, dolayısıyla $y$, $A \cap B'$ doğrusu üzerinde değildir. İki koşulu sağlayan $L$ doğruları, $y$'den ve $A \cap B'$'nün bir noktasından geçen doğrulardır. Bunlar bir düzlemdeki bir doğru demetidir. Genel $K$ bu düzlemi $y$'den farklı tek bir noktada keser, dolayısıyla bu doğruların tam olarak biri $K$'yi keser. Demek ki $N = 1$'dir. $(c, d) = (n - 1 - f, n - 1 - e)$ olan $\sigma_{e, f}$ sınıfı $\sigma_{a + 1, b}$'dir ve $d \ge 0$, $a + 1 \le n - 1$ demektir.

   *Durum 2:* $A \cap B'$ bir $x$ noktasıdır ve $\dim(A' \cap B) = 1$'dir. O zaman $d = n - 1 - a$ ve $c = n - 2 - b$'dir ve sınıf $\sigma_{a, b + 1}$'dir. $a > b$ ise $\dim(A \cap A')$, $b - a < 0$ olurdu. Demek ki $x$, $A' \cap B$ doğrusu üzerinde değildir ve durum 1'deki gibi $N = 1$ elde ederiz. $a = b$ ise $c = n - 2 - a < d$'dir, dolayısıyla $(c, d)$ izin verilen bir ikili değildir ve $\sigma_{a, b + 1}$ tanım gereğince $0$'dır.

   Demek ki $\sigma_{1, 0}\sigma_{a, b}$'nin $\sigma_{a + 1, b}$'deki ve $\sigma_{a, b + 1}$'deki katsayısı, bunlar varsa, $1$, bütün öteki sınıflardaki katsayısı ise $0$'dır.

3. Koboyutu $2$ olan bir alt uzay $\sigma_{1, 0}$ koşulunu verir: burada $\dim A = n - 2$ ve $B = \mathbb{P}^n$'dir. Demek ki sayı, $\sigma_{n - 1, n - 1}$'in $\sigma_{1, 0}^{2(n - 1)}$ içindeki katsayısıdır. $m = n - 1$ koyun. 2. madde gereğince bu, $(0, 0)$'dan $(m, m)$'ye giden, adımları $(1, 0)$ ve $(0, 1)$ olan ve her $(a, b)$ noktasında $a \ge b$'nin sağlandığı yolların sayısıdır.

   Bu koşul olmadan $\binom{2m}{m}$ yol vardır. Kötü bir yolun $b = a + 1$ olan bir ilk noktası vardır. Yolun bu noktadan sonraki kısmında iki tür adımı birbiriyle değiş tokuş edin. Yeni yol $(m - 1, m + 1)$'de biter. Tersine, $(m - 1, m + 1)$'e giden her yolun $b = a + 1$ olan bir ilk noktası vardır ve aynı değiş tokuş $(m, m)$'ye giden kötü bir yol verir. Demek ki $\binom{2m}{m + 1}$ kötü yol vardır ve
$$ \binom{2m}{m} - \binom{2m}{m + 1} = \binom{2m}{m}\Big( 1 - \frac{m}{m + 1} \Big) = \frac{1}{m + 1}\binom{2m}{m} = \frac{1}{n}\binom{2n - 2}{n - 1} . $$
   $n = 3$ için bu $\frac{1}{3} \cdot 6 = 2$'dir; bu, @thm:grsm-four-lines teoremindeki sayıdır. $n = 4$ için $\frac{1}{4} \cdot 20 = 5$'tir: $\mathbb{P}^4$ içinde beş doğru, genel altı düzlemi keser.
:::

::: solution exr:grsm-quintic
1. Çarpımın $d + 1 = 2n - 2 = 2(n - 1)$ çarpanı vardır ve bu, $\mathrm{Gr}(2, n + 1)$'in boyutudur. @ex:grsm-expected örneğinde, $n$'nin yerine $n + 1$ ile, bu, doğrular ailesinin beklenen boyutunun $0$ olduğunu söyler.
2. $p = \sigma_{1, 1}$ sınıfı $\dim A = n - 2$ ve $\dim B = n - 1$'e aittir. $B$ hiperdüzlemindeki her doğru $A$'yı keser. Demek ki koşul “$L$, $B$ hiperdüzleminde bulunur” koşuludur. $f$'yi, toplam koboyutu $2(n - 2)$ olan, $n - 2$ ya da daha çok $s$ ve $p$ sınıfının bir çarpımı olarak ele almak yeter, çünkü $f(s, p)$ böyle çarpımların bir toplamıdır. Noktanın $p \cdot f(s, p)$ içindeki katsayısı, bir $H \cong \mathbb{P}^{n - 1}$ hiperdüzlemindeki, genel bayraklar için $f$'nin koşullarını sağlayan doğruların sayısıdır. $H$ içindeki bir doğru, $\mathbb{P}^n$ içinde koboyutu $2$ olan bir $K$ alt uzayını ancak ve ancak $K \cap H$'yi kesiyorsa keser. $K \cap H$ kümesi $H$ içinde koboyutu $2$ olan bir alt uzaydır. Doğru bir $H'$ hiperdüzleminde ancak ve ancak $H \cap H'$ içinde bulunuyorsa bulunur. Demek ki bunlar, $\mathbb{P}^n$'nin yerine $H$ ile, aynı koşullardır ve $H$ içindeki genel her seçim bu biçimde ortaya çıkar.
3. $n = 3$ ve $d = 3$ için çarpım şudur:
$$ 3\alpha(2\alpha + \beta)(\alpha + 2\beta)3\beta = 9\alpha\beta(2\alpha^2 + 5\alpha\beta + 2\beta^2) = 9p(2s^2 + p) . $$
   2\. madde gereğince, $\mathbb{P}^2$'nin doğruları için noktanın $2s^2 + p$ içindeki katsayısı gerekir. Orada $s$, “verilen bir noktayı içerir” anlamına gelir, çünkü koboyutu $2$ olan bir alt uzay bir noktadır. Verilen iki noktayı tam olarak bir doğru içerir, dolayısıyla $s^2$, $1$ verir. $p$ sınıfı “verilen bir doğrudur” anlamına gelir, dolayısıyla $1$ verir. Sayı $9(2 + 1) = 27$'dir.
4. $n = 4$ ve $d = 5$ için çarpım şudur:
$$ 5\alpha \cdot 5\beta \cdot (4\alpha + \beta)(\alpha + 4\beta) \cdot (3\alpha + 2\beta)(2\alpha + 3\beta) . $$
   Burada $(4\alpha + \beta)(\alpha + 4\beta) = 4\alpha^2 + 17\alpha\beta + 4\beta^2 = 4s^2 + 9p$ ve $(3\alpha + 2\beta)(2\alpha + 3\beta) = 6\alpha^2 + 13\alpha\beta + 6\beta^2 = 6s^2 + p$'dir. Demek ki çarpım şudur:
$$ 25p(4s^2 + 9p)(6s^2 + p) = 25p(24s^4 + 58s^2p + 9p^2) . $$
   $\mathbb{P}^3$'ün doğruları için noktanın katsayıları gerekir. @eq:grsm-sigma-four gereğince $s^4$, $2$ verir. 2. madde gereğince $s^2p$, $\mathbb{P}^2$'deki $s^2$ için katsayıyı, yani $1$'i, $p^2$ de $\mathbb{P}^2$'deki $p$ için katsayıyı, yani $1$'i verir. Demek ki doğruların sayısı şudur:
$$ 25(24 \cdot 2 + 58 + 9) = 25 \cdot 115 = 2875 . $$
:::

::: solution exr:grsm-random
1. `examples/G7/grassmannian` içindeki `Tally` tipinde sayaçlar vardır. Bu, dört doğrunun bir `ls` listesi için yapılan adımdır.

```go file=examples/G7/grassmannian/grassmannian.go region=tally
lines, infinite := Transversals(ls, p)
switch {
case infinite:
    t.Infinite++
case len(lines) == 0:
    t.None++
case len(lines) == 1:
    t.One++
default:
    t.Two++
}
```

   Her $p$ için $100\,000$ denemede paketin testi şu payları bulur.

   | $p$ | yok | bir | iki | sonsuz çoklukta |
   | --- | --- | --- | --- | --- |
   | $2$ | $\%0.5$ | $\%6.6$ | $\%36.2$ | $\%56.7$ |
   | $3$ | $\%3.2$ | $\%12.7$ | $\%55.7$ | $\%28.4$ |
   | $11$ | $\%27.5$ | $\%8.4$ | $\%63.0$ | $\%1.0$ |
   | $101$ | $\%47.1$ | $\%0.9$ | $\%52.0$ | $\%0.0$ |

   Küçük bir cisim üzerinde dört doğrunun ikisi sık sık kesişir ya da eşittir ve o zaman özel durumlar sıktır. $p = 101$ için iki doğrulu ve doğrusuz durumların payları hemen hemen aynıdır. Beklediğimiz de budur: $\Delta$ diskriminantı, değerlerinin yaklaşık yarısı için $\mathbb{F}_p$ içinde bir karedir.

2. $\mathbb{F}_p$ üzerindeki, $L_4$'ü kesen $T_a$ doğruları $A$'nın $\mathbb{F}_p^2$ içindeki özdoğrularına aittir.

   *İki doğru.* Bu durumda $A$'nın $\mathbb{F}_p$ içinde iki farklı özdeğeri vardır. Böyle bir matris, iki farklı özdeğerden oluşan bir küme ve iki farklı özdoğru ile verilir. $\binom{p}{2}$ küme ve $(p + 1)p$ sıralı özdoğru ikilisi vardır. Demek ki $\frac{1}{2}p(p - 1) \cdot p(p + 1) = \frac{1}{2}p^2(p^2 - 1)$ matris vardır.

   *Bir doğru.* Bu durumda $A$'nın $\mathbb{F}_p$ içinde yalnız bir $\lambda$ özdeğeri vardır ve bu, karakteristik polinomun çift katlı bir sıfırıdır, çünkü öteki sıfır da $\mathbb{F}_p$ içindedir. Demek ki $A - \lambda \ne 0$'ın karesi $0$'dır. Çekirdeği ile görüntüsü aynı doğrudur. $\lambda$'nın $p$ değeri, $p + 1$ doğru ve her doğru için $p - 1$ tane $A - \lambda$ matrisi vardır. Demek ki $p(p + 1)(p - 1) = p(p^2 - 1)$ matris vardır.

   *Sonsuz çoklukta.* Bunlar $p$ tane skaler matristir.

   *Doğru yok.* Bunlar öteki matrislerdir. Sayıları şudur:
$$ p^4 - \tfrac{1}{2}p^2(p^2 - 1) - p(p^2 - 1) - p = \tfrac{1}{2}p^2(p^2 - 2p + 1) = \tfrac{1}{2}p^2(p - 1)^2 . $$
   Paylar iki doğru için $\frac{p^2 - 1}{2p^2}$, hiç doğru olmaması için $\frac{(p - 1)^2}{2p^2}$, bir doğru için $\frac{p^2 - 1}{p^3}$ ve sonsuz çoklukta doğru için $\frac{1}{p^3}$'tür. Büyük $p$ için iki doğru ile hiç doğru olmaması hemen hemen eşit sıklıktadır, öteki durumlar ise seyrektir. Program bu sayıları $p = 2, 3, 5, 7, 11$ için bulur.
:::

::: solution exr:grsm-lean
`m` fonksiyonu açıldıktan sonra iddia, sekiz elemandaki polinomlar arasında bir özdeşliktir ve `ring` onu ispatlar.

```lean
import Mathlib.Tactic.Ring

example {K : Type*} [CommRing K] (u v : Fin 4 → K) :
    let m := fun i j => u i * v j - u j * v i
    m 0 1 * m 2 3 - m 0 2 * m 1 3 + m 0 3 * m 1 2 = 0 := by
  intro m
  simp only [m]
  ring
```
:::
