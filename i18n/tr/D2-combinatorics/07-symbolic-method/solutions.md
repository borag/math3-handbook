---
title: Çözümler
source: content/D2-combinatorics/07-symbolic-method/solutions.md
source_hash: "f11ffcad"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:smb-classes
1. $n$ büyüklüğünde $2^n$ nesne vardır, bu yüzden $A(x) = \sum_n 2^n x^n = 1/(1 - 2x)$.
2. $\mathcal{A} \times \mathcal{A}$ sınıfının serisi $1/(1 - 2x)^2$'dir ve katsayısı $(n + 1) 2^n$'dir. Bu yüzden 5 büyüklüğünde $6 \cdot 32 = 192$ ikili vardır.
3. Hayır. Sonsuz sayıda kelimenin büyüklüğü 1'dir, bu yüzden 1 büyüklüğündeki nesnelerin kümesi sonlu değildir.
:::

::: answer chk:smb-sequence
1. @eq:smb-compositions gereğince seri $1/(1 - x - x^3)$'tür ve katsayıları $1, 1, 1, 2, 3, 4, 6$'dır, yani 6 tane vardır. Bunlar $3 + 3$, $3 + 1 + 1 + 1$'in 4 sıralaması ve $1 + 1 + 1 + 1 + 1 + 1$'dir.
2. $\binom{6}{2} = 15$.
3. Böyle bir kelime, $b$ ve $aa$ bloklarının bir dizisidir. Bu yüzden sınıf $\operatorname{SEQ}(\mathcal{Z} + \mathcal{Z}^2)$'dir ve serisi $1/(1 - x - x^2)$'dir.
:::

::: answer chk:smb-multiset
1. $\sigma(1), \dots, \sigma(5)$ değerleri $1, 3, 4, 7, 6$'dır. Bu yüzden $5 p(5) = 1 \cdot 5 + 3 \cdot 3 + 4 \cdot 2 + 7 \cdot 1 + 6 \cdot 1 = 35$ ve $p(5) = 7$ olur.
2. $\operatorname{MSET}(\mathcal{B})$ sınıfının serisi $1/(1 - x)^2$'dir, bu yüzden 3 büyüklüğünde 4 nesnesi vardır: $aaa$, $aab$, $abb$ ve $bbb$. $\operatorname{PSET}(\mathcal{B})$ sınıfının serisi $(1 + x)^2$'dir ve 3 büyüklüğünde hiç nesnesi yoktur.
3. $\frac14 (2^4 + 2^2 + 2 \cdot 2) = 6$: 0000, 0001, 0011, 0101, 0111 ve 1111.
:::

::: answer chk:smb-recursive
1. $M_5 = M_4 + \sum_{k=0}^{3} M_k M_{3-k} = 9 + (4 + 2 + 2 + 4) = 21$.
2. $\binom{4}{0} C_0 + \binom{4}{2} C_1 + \binom{4}{4} C_2 = 1 + 6 + 2 = 9$.
3. Dıştaki parantez yazılmadan: $abcd$; $(ab)cd$, $a(bc)d$ ve $ab(cd)$; $(abc)d$ ve $a(bcd)$; $((ab)c)d$, $(a(bc))d$, $a((bc)d)$, $a(b(cd))$ ve $(ab)(cd)$.
:::

::: answer chk:smb-parameters
1. Bir harf $u x$, $x$ ya da $x$ olabilir, bu yüzden seri $1/(1 - (2 + u) x)$'tir. O zaman $A_u(x, 1) = x/(1 - 3x)^2$'dir, katsayısı $n 3^{n-1}$'dir ve ortalama $n/3$'tür.
2. $N(5, k) = 1, 10, 20, 10, 1$ ve toplamları $42 = C_5$'tir.
3. $C(x, -1) = 1/(1 + x/(1 - x)) = 1 - x$ olur. Bunun $x^n$'nin katsayısı, $n$'nin çift sayıda parçalı bileşimlerinin sayısından tek sayıda parçalı bileşimlerinin sayısının çıkarılmasıyla bulunur ve $n \ge 2$ için 0'dır.
:::

::: answer chk:smb-trees
1. $c_4 = 1 + 2 \cdot 1 + 4 \cdot 4 = 19$ ve $4 h_5 = c_1 h_4 + c_2 h_3 + c_3 h_2 + c_4 h_1 = 4 + 6 + 7 + 19 = 36$.
2. Ağaçlar şunlardır: yol, dört yapraklı yıldız ve 3 dereceli bir köşesi ile daha uzun bir dalı olan ağaç. O zaman $f_5 = 9 - \frac12 (4 + 2 + 2 + 4) = 3$.
3. Bir tane: kökün çocukları bir yaprak ve iki köşeli bir yoldur.
:::

## Alıştırmalar

::: solution exr:smb-words-compositions
1. Parçalar $\operatorname{SEQ}_{\ge 3}(\mathcal{Z})$ sınıfıdır ve serisi $x^3/(1 - x)$'tir. Bu yüzden seri $1/(1 - x^3/(1 - x)) = (1 - x)/(1 - x - x^3)$'tür. $n = 0, \dots, 10$ için sayılar $1, 0, 0, 1, 1, 1, 2, 3, 4, 6, 9$'dur.
2. $\binom{9}{3} = 84$.
3. Sınıf $\mathcal{E} + (\mathcal{Z} + \mathcal{Z}) \times \operatorname{SEQ}(\mathcal{Z} + \mathcal{Z} + \mathcal{Z})$'dir ve serisi $1 + 2x/(1 - 3x) = (1 - x)/(1 - 3x)$'tür. Bu yüzden $n \ge 1$ uzunluğunda $2 \cdot 3^{n-1}$ kelime vardır.
:::

::: solution exr:smb-motzkin-first
1. $HHH$, $HUD$, $UDH$ ve $UHD$.
2. $\binom{6}{0} C_0 + \binom{6}{2} C_1 + \binom{6}{4} C_2 + \binom{6}{6} C_3 = 1 + 15 + 30 + 5 = 51$.
3. 4 köşeli yol; kökün iki çocuğu olduğu ve bu çocuklardan solunun ya da sağının bir çocuğu olduğu ağaçlar; tek çocuğu olan ve bu çocuğunun iki çocuğu bulunan kök. Bunlar $4 = M_3$ ağaçtır.
:::

::: solution exr:smb-parts-one-two
1. Sınıf $\operatorname{SEQ}(\mathcal{Z} + u \mathcal{Z}^2)$'dir ve her 2 parçasında $u$ işareti vardır. Bu yüzden seri $1/(1 - x - u x^2)$'dir.
2. $k$ tane 2 parçası olan bir bileşimde $n - 2k$ tane 1 parçası vardır, yani toplam $n - k$ parça vardır. Bileşim, $k$ tane ikinin bunlar arasındaki yerlerinin seçimidir. $u = 1$ koyunca $\sum_k \binom{n-k}{k} = [x^n] \, 1/(1 - x - x^2) = F_{n+1}$ bulunur.
:::

::: solution exr:smb-odd-parts
1. $G = 1/(1 - x - x^2) = \sum_n F_{n+1} x^n$ olsun. $(1 - x^2) G$ içinde $x^n$'nin katsayısı $n \ge 2$ için $F_{n+1} - F_{n-1} = F_n$'dir ve $n = 1$ için $F_2 = F_1$'dir.
2. $5$, $3 + 1 + 1$, $1 + 3 + 1$, $1 + 1 + 3$ ve $1 + 1 + 1 + 1 + 1$, toplam beş tane.
3. İlk $2j + 1$ parçasını $j$ tane 2 parçasıyla, sonraki her $2j + 1$ parçasını bir 1 parçası ve ardından $j$ tane 2 parçasıyla değiştirin. Toplam 1 azalır. Tersini almak için, $n - 1$'in bileşimini her 1 parçasından önce kesin.
:::

::: solution exr:smb-degree-023
1. Bir ağaç, alt ağacı olmayan, iki alt ağacı olan ya da üç alt ağacı olan bir köktür. Bu yüzden $\mathcal{T} = \mathcal{Z} \times (\mathcal{E} + \mathcal{T}^2 + \mathcal{T}^3)$ olur.
2. $t_1, \dots, t_9 = 1, 0, 1, 1, 2, 5, 8, 21, 42$.
3. İki ağacın kökünün iki çocuğu vardır: bir yaprak ile kökünün üç yaprağı olan ağaç, iki sırada. Üç ağacın kökünün üç çocuğu vardır: iki yaprak ile kökünün iki yaprağı olan ağaç, üç yerde.
:::

::: solution exr:smb-narayana-bgf
1. Bir düzlem ağacı ya tek bir köşedir, bu bir yapraktır ve $xu$ verir, ya da boş olmayan bir alt ağaç dizisi olan bir köktür ve $x P/(1 - P)$ verir. O zaman kök yaprak değildir ve yapraklar alt ağaçların yapraklarıdır.
2. Katsayılar $u + 3u^2 + u^3$ ve $u + 6u^2 + 6u^3 + u^4$'tür. Bunlar @eq:smb-narayana içindeki $N(3, k)$ ve $N(4, k)$ satırlarıdır.
:::

::: solution exr:smb-mean-leaves
1. $N(n, k) = N(n, n + 1 - k)$ olduğundan, $k$ yaprak sayısı ile $n + 1 - k$ aynı dağılıma sahiptir. Bu yüzden ortalamaları eşittir ve toplamları $n + 1$'dir.
2. Türev alınca $u = 1$ için $P_u = x + x P_u/(1 - P)^2$ bulunur. $1 - P = x/P$ ve $P^2 = P - x$ olduğundan bu, $P_u = x^2/(2x - P)$ olur. Şimdi $2x - P = \sqrt{1 - 4x} \, P$ olur, bu yüzden $P_u = x(1 - P)/\sqrt{1 - 4x} = x \bigl( 1/\sqrt{1 - 4x} + 1 \bigr)/2$. Bunun $x^{n+1}$'in katsayısı $\binom{2n}{n}/2$'dir ve $C_n$'ye bölünce $(n + 1)/2$ bulunur.
:::

::: solution exr:smb-distinct-pset
1. Bunlar tek sayılar sınıfının $\operatorname{PSET}$ yapısıdır ve serisi $\prod_{k \ge 0} (1 + x^{2k+1})$'dir.
2. $n = 0, \dots, 15$ için: $1, 1, 0, 1, 1, 1, 1, 1, 2, 2, 2, 2, 3, 3, 3, 4$.
3. Sayılar aynıdır. Kendine eşlenik bir bölüntünün köşegenden başlayan kancalarının uzunlukları birbirinden farklı tek sayılardır ve bu bir eşlemedir.
:::

::: solution exr:smb-necklace-prime
1. Sınıf $\operatorname{CYC}(q \mathcal{Z})$'dir. $p$'nin bölenleri 1 ve $p$'dir, $\varphi(1) = 1$ ve $\varphi(p) = p - 1$ olduğundan sayı $\frac{1}{p} \bigl( q^p + (p - 1) q \bigr)$'dir.
2. Sayı bir tam sayıdır, bu yüzden $p$, $q^p - q$'yu böler.
3. Kendi dönmelerinden birine eşit olan bir kelimenin periyodu $p$'yi böler, bu yüzden $q$ tane sabit kelimeden biridir. Diğer $q^p - q$ kelime, birbirinden farklı $p$ dönmeden oluşan sınıflara ayrılır.
:::

::: solution exr:smb-cyclic-compositions
1. Sınıf, $I(x) = x/(1 - x)$ olmak üzere $\operatorname{CYC}(\mathcal{I})$'dır. @eq:smb-cycle içinde $\log \frac{1}{1 - I(x^d)}$ ifadesinde $x^{dm}$'nin katsayısı $(2^{m} - 1)/m$'dir, çünkü $1/(1 - I(x)) = (1 - x)/(1 - 2x)$ ve $\log \frac{1 - x}{1 - 2x} = \sum_m (2^m - 1) x^m/m$. $d m = n$ olan terimleri toplayınca formül çıkar.
2. 4 için: $4$, $3 + 1$, $2 + 2$, $2 + 1 + 1$, $1 + 1 + 1 + 1$. 5 için: $5$, $4 + 1$, $3 + 2$, $3 + 1 + 1$, $2 + 2 + 1$, $2 + 1 + 1 + 1$, $1 + 1 + 1 + 1 + 1$. $n \le 10$ için sayılar $1, 2, 3, 5, 7, 13, 19, 35, 59, 107$'dir.
:::

::: hint exr:smb-powerset-proof
Sonlu bir $\prod_{n \le N} (1 + x^n)^{b_n}$ çarpımının logaritmasını alın ve $\log(1 + x^n)$'i açın. İki toplamın yerini değiştirince $\sum_k (-1)^{k-1} B_N(x^k)/k$ çıkar ve derecesi en çok $N$ olan terimler sonraki $b_n$ değerlerine bağlı değildir.
:::

::: hint exr:smb-parts-variance
$C_{uu}(x, 1) = 2x^2 (1 - x)/(1 - 2x)^3$, bu yüzden $\mathbb{E} \bigl( \chi (\chi - 1) \bigr) = (n - 1)(n + 2)/4$. Seri kullanmadan: $n - 1$ boşluğun her biri, birbirinden bağımsız olarak $1/2$ olasılıkla bir kesimdir ve parça sayısı kesim sayısından bir fazladır.
:::

::: hint exr:smb-schroeder-paths
Düzlemi $45°$ döndürün: $(1, 0)$, $(0, 1)$ ve $(1, 1)$ adımları $U$, $D$ ve $F$ olur. $k$ yukarı adımlı bir yolun $n - k$ düz adımı vardır ve toplam $n + k$ adımı vardır. Değerler $1, 2, 6, 22, 90, 394, 1806, 8558, 41\,586$'dır.
:::

::: hint exr:smb-otter-small
$f_6 = 20 - \frac12 (30 - 2) = 6$ ve $f_7 = 48 - \frac12 \cdot 74 = 11$. Bir alkanın 4'ten yüksek dereceli köşesi yoktur ve beş yapraklı yıldız, bunu sağlamayan ilk ağaçtır.
:::

::: hint exr:smb-motzkin-paper
1 noktası hiçbir kirişin üzerinde değildir ya da bir $k$ noktasına bağlıdır ve kiriş diğer noktaları içerideki $k - 2$ noktaya ve dışarıdaki $n - k$ noktaya ayırır. Bu, $M = 1 + xM + x^2 M^2$ verir. Yollar için noktaları sırayla okuyun: serbest bir nokta $H$, bir kirişin ilk ucu $U$ ve ikinci ucu $D$'dir.
:::

::: hint exr:smb-cayley-trees
$n$ köşeli bir ağacın $n - 1$ ayrıtı vardır, bu yüzden Cayley'nin $r$ dallı ağaçlar için sayısı $h_{r+1}$'dir. @eq:smb-rooted-trees denklemini $x$'e bölün.
:::

::: hint exr:smb-otter
Bir ağaç için köşe türleri eksi ayrıt türleri artı simetrik ayrıtların sayısı 1'dir ve bir ağacın en çok bir simetrik ayrıtı vardır. $n$ köşeli ağaçlar üzerinden toplayınca köşeler $h_n$'yi, ayrıtlar köklü ağaçların sırasız ikililerini, yani $\frac12 (H^2 + H(x^2))$'yi, simetrik ayrıtlar ise $H(x^2)$'yi verir.
:::

::: hint exr:smb-flajolet
İşaretleme $x \, \frac{d}{dx} A(x)$ verir ve yerine koyma $A(B(x))$ verir. İşaretli düzlem ağaçlarının serisi $x P'(x)$'tir, bu yüzden bunlardan $n C_{n-1}$ tane vardır; $n = 3$ için altı tane.
:::
