---
title: "Çözümler"
source: content/A10-homological-algebra/09-double-filtered/solutions.md
source_hash: "90dc313b"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:dbcx-opening
1. $s$'de $d_{II}d_Is = d_{II}t = g$ ve $d_Id_{II}s = d_Ih = g$'dir. $y$'de $d_{II}d_Iy = d_{II}w = 0$ ve $d_Id_{II}y = d_Iu = 0$'dır.
2. Örneğin $x, u, y, w$ ve $a, v$. O zaman iki sırada da $e$ ve $b$ kalır.
3. Önce sütunlar, önceki gibi $e, x, a, w$ verir. Önce satırlar $e, y, w, b$ verir ve $d_{II}y = u$'nun artık sınıfı yoktur. Demek ki iki sayı da $4$'tür. Toplam kohomolojinin boyutları, $e$, $x + y$, $w$ ve $a + b$'nin sınıflarıyla, $1, 1, 2, 0, 0$'dır.
:::

::: answer chk:dbcx-filtered
1. $E_1$'den itibaren bütün sayfalar, çünkü $d$ her katmanda bir izomorfizmadır.
2. İlk sayfalarda. $r = 0$ için $dF^{p+1}C \subseteq F^{p+1}C$ verir, $r = 1$ için $F^{p+1}C \subseteq Z_1^p$ verir.
3. Katmanlar $0, 1, 2$'dir. Demek ki her katmanda $d_0$, $0$'dan $1$'e ve $1$'den $2$'ye $d_1$ ve $0$'dan $2$'ye $d_2$.
:::

::: answer chk:dbcx-double
1. Izgaranın $(1, 3)$ konumunda. $d_2$ diferansiyeli $(5, 0)$ konumuna gider ve bu, ızgaranın $(0, 5)$ konumudur.
2. $0$'dır, çünkü $d_{II} = 3$, $\mathbb{Q}$ üzerinde bir izomorfizmadır.
3. İki satırda da $d_1$ ve $1$ satırından $0$ satırına $d_2$. $d_r$ diferansiyeli $r - 1$ satır aşağı gider.
:::

::: answer chk:dbcx-uses
1. $a_3$ hâlâ epidir. $\operatorname{coker} a_3$'ün konumuna yalnızca $\ker a_5 = 0$'a giden $d_2$ değer. $a_3$'ün çekirdeğine ise artık $\operatorname{coker} a_1$'den varılabilir.
2. O kompleks bir $q \geq 0$ yarı düzlemindedir, ama $0$ sütununun sıfırdan farklı yalnızca bir terimi vardır, dolayısıyla sütun tam değildir. Satırlar tamdır, ama bir $p_0$ yoktur. Ayrıca $p + q = 0$ köşegeni sonsuzdur.
3. İkinci dizide ızgaranın yalnızca $p = 0$ olan konumları vardır. Demek ki $H^n(\operatorname{Tot}(C))$, terimleri $\ker(d_I\colon C^{0,q} \to C^{1,q})$ ve diferansiyeli $d_{II}$ olan kompleksin kohomolojisidir.
:::

::: answer chk:dbcx-change-rings
1. $S = R[t]$, $R$ üzerinde serbesttir, dolayısıyla yalnızca $0$ satırı kalır. Her $B$ $R[t]$-modülü için $\operatorname{Tor}_n^R(A, B) \cong \operatorname{Tor}_n^{R[t]}(A[t], B)$ olduğunu söyler.
2. $m$ ve $m + 1$ iç derecelerinde. Şimdi $\operatorname{Tor}_1^R(k, S)$, $m$ iç derecesinde $k$'dir ve $m$ kadar bir kaydırma farkıyla $\operatorname{Tor}_n^S \cong \operatorname{Tor}_{n-2}^S$'dir.
3. $0 \to \operatorname{Ext}_S^1(A, \operatorname{Hom}_R(S, B)) \to \operatorname{Ext}_R^1(A, B) \to \operatorname{Hom}_S(A, \operatorname{Ext}_R^1(S, B)) \to \operatorname{Ext}_S^2(A, \operatorname{Hom}_R(S, B)) \to \operatorname{Ext}_R^2(A, B)$'dir.
:::

::: answer chk:dbcx-kunneth
1. Sayfanın yalnızca $0$ satırı vardır ve teorem $H_n(C \otimes_R N) = \operatorname{Tor}_n^R(M, N)$ olduğunu söyler. Bu, tanımdır.
2. $\mathbb{Z}/4$ kendi üzerinde serbesttir. Demek ki sayfanın, $H_0(C)$ ve $H_1(C)$ gruplarıyla, yalnızca $(0, 0)$ ve $(0, 1)$ konumları vardır.
3. Bütün $E^2_{p,q}$'lar $0$'dır ve dizi yakınsar.
:::

::: answer chk:dbcx-fails
1. $n \geq 0$ için $\mathbb{Z}/2$, $n < 0$ için $0$. Birinci dizi, yalnızca $p \geq 0$ sütunlarıyla, önceki gibidir. Şimdi bütün köşegenler sonludur, dolayısıyla iki toplam kompleks uyuşur. Satırlar $p = 0$'da artık tam değildir.
2. $d(2^p) = 2^{p+2}$'dir. Demek ki, iki derecede de her $p \geq 0$ için $\mathbb{Z}/2$ ile, $E_1 = E_2$'dir. $d_2$ dönüşümü, $0$ derecesindeki $p$ katmanından $1$ derecesindeki $p + 2$ katmanına bir izomorfizmadır. $E_3 = E_\infty$'da $1$ derecesindeki $0$ ve $1$ katmanları kalır. Bu doğrudur: $H^0(C) = 0$ ve $H^1(C) = \mathbb{Z}/4$.
3. Teorem, $p < p_0$ için $C^{p,q} = 0$ olan bir $p_0$ ister ve böyle bir sayı yoktur.
:::

## Alıştırmalar

::: solution exr:dbcx-subcomplex
$E_1^{0,q} = H^q(C/B)$ ve $E_1^{1,q} = H^{q+1}(B)$'dir. @prop:dbcx-first-differential gereğince $d_1$, $\delta\colon H^q(C/B) \to H^{q+1}(B)$ bağlantı dönüşümüdür. $E_2 = E_\infty$ sayfasında $\ker \delta$ ve $\operatorname{coker} \delta$ vardır. Demek ki şu tam diziler vardır:
$$ 0 \to \operatorname{coker}\big(H^{n-1}(C/B) \to H^n(B)\big) \to H^n(C) \to \ker\big(H^n(C/B) \to H^{n+1}(B)\big) \to 0 . $$
Birleştirildiklerinde bunlar $0 \to B \to C \to C/B \to 0$'ın uzun tam dizisidir.
:::

::: solution exr:dbcx-square
Sütunların diferansiyeli $0$'dır, dolayısıyla ${}^{I}E_1 = C$'dir. O zaman ${}^{I}E_2$'de $(0, 1)$'de ve $(1, 1)$'de $k$ vardır. İkinci dizi için satırların kohomolojisi ızgaranın aynı konumlarında $k$'dir ve ${}^{II}E_1 = {}^{II}E_2$'nin kendi $(1, 0)$ ve $(1, 1)$ konumlarında $k$ vardır. İki durumda da $H^1$ ve $H^2$'nin boyutu $1$'dir.
:::

::: solution exr:dbcx-one-row
İkincisi $1$. sayfadan itibaren: ${}^{II}E_1^{0,n} = H_I^{n,0}(C)$, satırın kohomolojisidir ve başka konum yoktur. Birincisi $2$. sayfadan itibaren: $d_1 = d_I$ ile ${}^{I}E_1^{p,0} = C^{p,0}$'dır ve ${}^{I}E_2^{p,0}$ satırın kohomolojisidir.
:::

::: solution exr:dbcx-brutal
$p$ katmanı, $p$ derecesinde $C^p$'dir. Demek ki $E_1^{p,0} = C^p$ ve $q \neq 0$ için $E_1^{p,q} = 0$'dır. $x \in C^p$ için $d_1x = dx$'tir. Demek ki $E_2^{p,0} = H^p(C)$'dir ve bu, limittir.
:::

::: solution exr:dbcx-snake
$d_{II} = a, b, c$ ile $1, 2, 3$ sütunlarında, $A, B, C$'yi $0$ satırına ve $A', B', C'$'nü $1$ satırına koyun. Satırlar $A$ ve $C'$ dışında tamdır. Demek ki ikinci dizinin sıfırdan farklı konumları yalnızca $1$ ve $4$ toplam derecelerindedir ve $H^2 = H^3 = 0$'dır.

${}^{I}E_1$ sayfasında $0$ satırında çekirdekler, $1$ satırında koçekirdekler vardır. Olanaklı biricik $d_2$, $(1, 1)$'den $(3, 0)$'a gider. ${}^{I}E_2$'nin $(2, 0)$ ve $(2, 1)$ konumları $2$ ve $3$ toplam derecelerinde kalır. Demek ki bunlar $0$'dır ve çekirdeklerin ve koçekirdeklerin dizileri ortada tamdır. $(1, 1)$ ve $(3, 0)$ konumlarının toplam dereceleri $2$ ve $3$'tür ve bunların gitmesi gerekir. Demek ki
$$ d_2\colon \ker(\operatorname{coker} a \to \operatorname{coker} b) \to \operatorname{coker}(\ker b \to \ker c) $$
bir izomorfizmadır. $w \in A'$, $f'w = by$ olacak biçimde olsun. $p = 1$ ile @prop:dbcx-staircase gereğince $d_2[w] = -[gy]$'dir. Bağlantı morfizması $gy$'yi $[w]$'ya gönderir. Demek ki o, $-d_2^{-1}$'dir ve uzun dizi $\ker c$'de ve $\operatorname{coker} a$'da tamdır.
:::

::: solution exr:dbcx-truncation
$\tau^{\leq n}C$, $i < n$ için $C^i$, $i = n$ için koçevrimler ve $i > n$ için $0$'dır. Demek ki $\tau^{\leq -p-1}C \subseteq \tau^{\leq -p}C$'dir. İçerme, $i < -p$ için $H^i$ üzerinde bir izomorfizmadır ve yalnızca büyük olanın $-p$ derecesinde kohomolojisi vardır, o da $H^{-p}(C)$'dir. Demek ki $p$ katmanının yalnızca $-p$ derecesinde $H^{-p}(C)$ kohomolojisi vardır ve $E_1^{p,q}$, $q = -2p$ için $H^{-p}(C)$, aksi hâlde $0$'dır. Sıfırdan farklı konumların toplam derecesi $-p$'dir. $d_r$ diferansiyeli $p + r$ katmanına ve $-p + 1$ toplam derecesine gider. $-p + 1 \neq -p - r$ olduğundan oradaki konum $0$'dır.
:::

::: solution exr:dbcx-first-differential
$x \in F^pC^n$, $dx \in F^{p+1}C$ olacak biçimde olsun. $F^pC/F^{p+1}C$'deki sınıfı bir $\bar{x}$ koçevrimidir. @eq:dbcx-two-layers dizisinin bağlantı morfizması için $\bar{x}$'i $x$'in $F^pC/F^{p+2}C$'deki sınıfına kaldırın ve $d$'yi uygulayın. Sonuç, $dx$'in $F^{p+1}C/F^{p+2}C$'deki sınıfıdır. Tanım gereği $d_1[x] = [dx]$'tir.
:::

::: solution exr:dbcx-resolution-each
\(a) $C$'nin sütunlarının yalnızca $0$ satırında kohomolojisi vardır ve orada bu, $M^p$'dir. Demek ki $\eta$ ve $\varepsilon$, ${}^{I}E_1$ üzerinde izomorfizmadır. 1\. maddede iki çift kompleks de $q < 0$ için $0$'dır. Demek ki @thm:dbcx-double teoreminin ispatı gereğince ${}^{I}F$ alttan sınırlıdır. 2\. maddede $p > p_0$ için ${}^{I}F^p = 0$'dır. İki maddede de, direkt toplamlar aldığımızdan, filtrasyon tüketendir. Demek ki @prop:dbcx-comparison uygulanır.

\(b) Her sütunda $\cdots \to \mathbb{Z}/4 \xrightarrow{2} \mathbb{Z}/4 \to M^p \to 0$ kompleksi $M^p = \mathbb{Z}/2$ için tamdır. $d_I = 2$'nin indüklediği, $M$'nin diferansiyeli $0$'dır, dolayısıyla her $p$ için $H^p(M) = \mathbb{Z}/2$'dir. $C$'nin satırları tamdır ve $p > 0$ için ${}^{II}F^p = 0$'dır. Demek ki @thm:dbcx-bounded-below gereğince ikinci dizi $H(\operatorname{Tot}^{\oplus}(C))$'ye yakınsar ve bu $0$'dır. Demek ki $\varepsilon$ bir kuazi izomorfizma değildir.
:::

::: solution exr:dbcx-tor-z4
$R = \mathbb{Z}$, $x = 4$ ve $S = \mathbb{Z}/4$ olsun. $\operatorname{Tor}_0^{\mathbb{Z}} = \operatorname{Tor}_1^{\mathbb{Z}} = \mathbb{Z}/2$'dir ve ötekiler $0$'dır. Dizinin sonu şudur:
$$ 0 \to \operatorname{Tor}_2^S \to \operatorname{Tor}_0^S \to \operatorname{Tor}_1^{\mathbb{Z}} \to \operatorname{Tor}_1^S \to 0 . $$
Burada $\operatorname{Tor}_1^{\mathbb{Z}}$ ve $\operatorname{Tor}_1^S$'nin mertebesi $2$'dir, dolayısıyla aralarındaki dönüşüm bir izomorfizmadır ve ondan önceki dönüşüm $0$'dır. Demek ki $\operatorname{Tor}_2^S \cong \operatorname{Tor}_0^S = \mathbb{Z}/2$'dir. $n \geq 3$ için iki yandaki $\mathbb{Z}$ üzerindeki gruplar $0$'dır, dolayısıyla $\operatorname{Tor}_n^S \cong \operatorname{Tor}_{n-2}^S$'dir. Bütün gruplar $\mathbb{Z}/2$'dir.
:::

::: solution exr:dbcx-page-one
$F^pC$'yi $i \geq p$ olan $F^iC$'lerle filtreleyin. Katmanları $i \geq p$ için $F^iC/F^{i+1}C$ ve $i < p$ için $0$'dır. Demek ki $f$, $F^pC$ ve $F^pC'$'nün birinci sayfası üzerinde bir izomorfizmadır. Filtrasyonlar sınırlıdır ve @prop:dbcx-comparison uygulanır.

$C$, $F^1C$, $1$ dereceli terim olmak üzere $0$ ve $1$ derecelerinde $k \xrightarrow{1} k$ olsun ve $C' = 0$ olsun. O zaman $d_1$ bir izomorfizmadır ve ikisi için de $E_2 = 0$'dır. Ama $F^1C$'nin $1$ derecesinde $k$ kohomolojisi vardır.
:::

::: solution exr:dbcx-couple-agrees
Burada $D$, $H(F^pC)$'lerden, $E$ ise $H(F^pC/F^{p+1}C)$'lerden oluşur. $k$ dönüşümü, $dc \in F^{p+1}C$ olan bir $c \in F^pC$'nin sınıfını $[dc] \in H(F^{p+1}C)$'ye gönderir. @eq:spsq-explicit formülünün iki parçasını $E_1^p = Z_1^p/(F^{p+1}C + dF^pC)$'de hesaplarız.

*Pay.* $k[c]$ ancak ve ancak $y \in F^{p+r}C$ ve $b \in F^{p+1}C$ olmak üzere $dc = y + db$ ise $H(F^{p+r}C)$'den gelir. O zaman $c - b \in Z_r^p$'nin sınıfı $c$'ninkiyle aynıdır. Demek ki pay, $Z_r^p$'nin görüntüsüdür.

*Payda.* $z \in F^pC$ olan bir $[z]$ sınıfı ancak ve ancak $b \in F^{p-r+1}C$ olmak üzere $z = db$ ise $H(F^{p-r+1}C)$'de $0$'a gider. Bunlar $b \in Z_{r-1}^{p-r+1}$'lerdir. Demek ki payda, $dZ_{r-1}^{p-r+1}$'in görüntüsüdür.

*Bölüm modülü.* Bu, $Z_r^p$'nin $\big(Z_r^p \cap (F^{p+1}C + dF^pC)\big) + dZ_{r-1}^{p-r+1}$'e göre bölüm modülüdür. $dF^pC \subseteq Z_r^p$ olduğundan kesişim $Z_{r-1}^{p+1} + dF^pC$'dir. Ayrıca $F^pC \subseteq Z_{r-1}^{p-r+1}$'dir. Demek ki bölüm modülü @eq:dbcx-page ifadesidir.

*Diferansiyel.* $c \in Z_r^p$ için $k[c] = [dc]$ sınıfı, $[dc] \in H(F^{p+r}C)$'nin $i^{r-1}$ altındaki görüntüsüdür. $j$ dönüşümü bu sonuncuyu $dc$'nin sınıfına götürür. Demek ki iki betimlemede de $d_r[c] = [dc]$'dir.
:::

::: solution exr:dbcx-ext-second
$P \to A$, $R$ üzerinde bir projektif çözülüm ve $B \to J$, $S$ üzerinde bir injektif çözülüm olsun. Şunu koyun:
$$ C^{p,q} = \operatorname{Hom}_R(P_q, J^p) = \operatorname{Hom}_S(S \otimes_R P_q, J^p) . $$
$\operatorname{Hom}_S(-, J^p)$ funktörü iki yandan tamdır. Demek ki $p$ sütununun kohomolojisi $\operatorname{Hom}_S(\operatorname{Tor}_q^R(S, A), J^p)$'dir ve birinci dizinin sayfası alıştırmadaki $E_2$'dir. $\operatorname{Hom}_R(P_q, -)$ funktörü iki yandan tamdır. Demek ki $q$ satırının yalnızca $p = 0$'da $\operatorname{Hom}_R(P_q, B)$ kohomolojisi vardır ve limit $\operatorname{Ext}_R^n(A, B)$'dir.

$S$, bir sağ $R$-modülü olarak düzse $\operatorname{Ext}_R^n(A, B) \cong \operatorname{Ext}_S^n(S \otimes_R A, B)$'dir. @thm:dbcx-change-rings içinde birinci modül bir $S$-modülüdür, ikincisi yalnızca bir $R$-modülüdür. Burada tersidir.
:::

::: solution exr:dbcx-power-series
$x^pk[x]/x^{p+1}k[x]$ katmanında $1 - x$ elemanı $1$ olarak etki eder. Demek ki $E_1 = 0$'dır. Ama $H^1(C) = k[x]/(1 - x) \cong k$'dir. Filtrasyon $\bigcap_p F^pC = 0$ ile tüketendir ve alttan sınırlı değildir. $k[[x]]$'te $1 - x$ elemanının tersi $1 + x + x^2 + \cdots$'dir. Demek ki kompleks asikliktir ve sayfa ile limit uyuşur.
:::

::: solution exr:dbcx-tensor
Filtrelenmiş tensör çarpımı için $\otimes$ yazın. $x \in Z_r^i(C)$ ve $y \in Z_r^j(C')$ için $d(x \otimes y) = dx \otimes y \pm x \otimes dy \in F^{i+j+r}$'dir. Demek ki $x \otimes y \in Z_r^{i+j}$'dir. $[x] \otimes [y] \mapsto [x \otimes y]$'nin $E_r$ üzerinde iyi tanımlı olduğunu gösteriyoruz. $x \in Z_{r-1}^{i+1}$ ise $x \otimes y \in Z_{r-1}^{i+j+1}$'dir. $z \in Z_{r-1}^{i-r+1}$ olmak üzere $x = dz$ ise
$$ dz \otimes y = d(z \otimes y) \mp z \otimes dy . $$
Burada $z \otimes dy \in F^{i+j+1}$'dir ve onun diferansiyeli olan $dz \otimes dy$ (işaret farkıyla) $F^{i+j+r}$'dedir. Demek ki $z \otimes dy \in Z_{r-1}^{i+j+1}$'dir. $z \otimes y \in F^{i+j-r+1}$'in diferansiyeli de $F^{i+j}$'dedir, dolayısıyla $z \otimes y$, $Z_{r-1}^{i+j-r+1}$'dedir. $y$'nin durumu aynıdır.

$d(x \otimes y)$ formülü gereğince bu dönüşümler $d_r$ ile değişmelidir. $r = 0$ için dönüşüm bir izomorfizmadır: her derecede vektör uzaylarının filtrasyonlarının bir parçalanmasını seçin. $r$ için bir izomorfizma ise bir cisim üzerinde Künneth teoremi (@thm:exto-kunneth) gereğince $r + 1$ için de öyledir.
:::

::: solution exr:dbcx-triple
*Bir başlangıç.* $C^{i,j,l}$ üzerinde diferansiyeller $d_1, d_2, d_3$ olsun. O zaman $D = d_1 + (-1)^id_2 + (-1)^{i+j}d_3$ için $DD = 0$'dır. $i$'ye göre filtreleyin. $i$ katmanı, işaretler farkıyla, $C^{i,\bullet,\bullet}$ çift kompleksinin toplam kompleksidir. Demek ki $E_1$, üzerinde $d_1$ ile, bu toplam komplekslerin kohomolojisidir ve onların her birinin kendi iki dizisi vardır. $i + j$'ye göre filtrasyonun birinci sayfası $d_3$'ün kohomolojisi olan $H_3(C)$'dir ve ikinci sayfası, $H_3(C)$ üzerinde $d_1$ ve $d_2$'nin toplam kompleksinin kohomolojisidir. Demek ki altı sıranın her biri limitin ilk yaklaşımı olan gruplar verir. Örnek olarak küplerin, yüzlerin, kenarların ve daha uzun merdivenlerin toplamlarını alın.
:::

::: solution exr:dbcx-formal
*İyi tanımlı.* $d(xc - (-1)^{|a|}ay) = abc - abc = 0$'dır. $x$'in ya da $y$'nin başka bir seçimi $H(A)[c]$'nin ya da $[a]H(A)$'nın bir elemanını ekler. $a$'nın yerine $a + ds$ koyun. O zaman $x$'in yerini $x + sb$ alır ve koçevrim $sbc - (-1)^{|a|}ds\,y = -(-1)^{|a|}d(sy)$ kadar değişir. $c$'nin durumu aynıdır. $b + ds$ için $x + (-1)^{|a|}as$ ve $y + sc$ alın. O zaman koçevrim değişmez.

*Formel cebirler.* dg cebirlerinin bir kuazi izomorfizması Massey çarpımlarını Massey çarpımlarına götürür ve $H$ üzerinde birebir örtendir, dolayısıyla yan kümeler üzerinde de birebir örtendir. $H(A)$'da $d = 0$'dır. $ab = bc = 0$ ise $x = y = 0$ alabiliriz ve çarpım $0$'ı içerir.

*Heisenberg cebiri.* Kompleks, $1$ dereceli $\xi, \eta, \zeta$ üzerinde, $d\xi = d\eta = 0$ ve $d\zeta = -\xi\eta$ olan dış cebirdir. $a = b = \xi$ ve $c = \eta$ alın. O zaman $ab = 0$ ve $bc = \xi\eta = d(-\zeta)$'dır. $x = 0$ ve $y = -\zeta$ ile çarpım $-\xi\zeta$'nın sınıfıdır. $H^1$ uzayını $\xi$ ve $\eta$ gerer. Demek ki $[a]H^1 + H^1[c]$'yi, $0$ olan $\xi\eta$'nın sınıfı gerer. $2$ derecesindeki kosınırlar $\xi\eta$'nın katlarıdır, dolayısıyla $[\xi\zeta] \neq 0$'dır. Massey çarpımı $0$'ı içermez.
:::

::: solution exr:dbcx-random
Rastgele bir çift kompleks, her konumda rastgele bir tabanla, karelerin, merdivenlerin ve tekil konumların bir toplamıdır. `examples/A10/dbcx/dbcx_test.go` içindeki test, $16$ konumlu bir ızgarada bunlardan $100$ tane yapar. Bütün durumlarda iki limitin de boyutları $H^n(\operatorname{Tot}(C))$'ninkilerdir. Komplekslerin $58$'inde iki diziden birinin $0$ olmayan bir $d_2$'si, bunların $16$'sında da bir $d_3$'ü vardır.
:::

::: solution exr:dbcx-lean
$D(a, b) = 0$ olsun. O zaman bir $u$ için $a = du$'dur ve $d(b + fu) = db + fa = 0$'dır. Demek ki $b + fu = dv$ ve $D(-u, v) = (a, b)$'dir. Öteki içerme $DD = 0$'dır.

```lean
import Mathlib

variable {A B : Type*} [AddCommGroup A] [AddCommGroup B]

def totalD (d : A →+ A) (e : B →+ B) (f : A →+ B) (x : A × B) : A × B :=
  (-d x.1, f x.1 + e x.2)

theorem total_exact {d : A →+ A} {e : B →+ B} {f : A →+ B}
    (hd : Function.Exact d d) (he : Function.Exact e e)
    (hf : ∀ a, f (d a) = e (f a)) :
    Function.Exact (totalD d e f) (totalD d e f) := by
  rintro ⟨a, b⟩
  constructor
  · intro h
    have h1 : d a = 0 := by simpa [totalD] using congrArg Prod.fst h
    have h2 : f a + e b = 0 := congrArg Prod.snd h
    obtain ⟨u, rfl⟩ := (hd a).1 h1
    obtain ⟨v, hv⟩ := (he (b + f u)).1 (by
      rw [map_add, ← hf, add_comm]; exact h2)
    exact ⟨(-u, v), by simp [totalD, hv]⟩
  · rintro ⟨⟨u, v⟩, h⟩
    have ha : a = -d u := (congrArg Prod.fst h).symm
    have hb : b = f u + e v := (congrArg Prod.snd h).symm
    have h1 : d (d u) = 0 := (hd _).2 ⟨u, rfl⟩
    have h2 : e (e v) = 0 := (he _).2 ⟨v, rfl⟩
    simp [totalD, ha, hb, h1, h2, hf]
```
:::
