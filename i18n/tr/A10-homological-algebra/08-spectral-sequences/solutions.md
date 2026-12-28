---
title: "Çözümler"
source: content/A10-homological-algebra/08-spectral-sequences/solutions.md
source_hash: "a145f523"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:spsq-opening
1. 1\. tur $x_1$ ve $y_1$'i, 2\. tur $x_0'$ ve $y_1'$'nü kaldırır. Şimdi $d(x_0 - x_1) = 0$'dır, dolayısıyla 3\. tur hiçbir şey kaldırmaz. Sayılar $8 \to 6 \to 4 \to 4$'tür. $H^0$'ın tabanı $x_0 - x_1$, $x_2$'dir ve $H^1$'de $y_0$ ve $y_2$'nin sınıfları vardır.
2. İki. 1\. tur alt kompleksin ve bölüm kompleksinin kohomolojisini alır. 2\. tur, bölüm kompleksinin kohomolojisinden alt kompleksinkine giden bağlantı morfizmasıdır.
3. $x_0$ ve $x_0'$, $(0, 0)$'dadır; $y_0$, $(0, 1)$'de, $y_1'$, $(1, 0)$'da, $x_2$, $(2, -2)$'de ve $y_2$, $(2, -1)$'dedir.
:::

::: answer chk:spsq-pages
1. $(2, 1)$'den $d_2$, $(1, 2)$'den $d_3$ ve $(0, 3)$'ten $d_4$.
2. Yalnızca $d_2\colon E_2^{0,1} \to E_2^{2,0}$ sıfırdan farklı olabilir. $0$ ise $E_\infty = E_2$'dir. Aksi hâlde bir izomorfizmadır ve $E_\infty = 0$'dır.
3. $\dim E_{r+1}^{p,q} \leq \dim \ker d_r \leq \dim E_r^{p,q}$. Eşitlik $\ker d_r = E_r^{p,q}$ demektir.
:::

::: answer chk:spsq-couples
1. $E = 0$ ise $\ker i = \operatorname{im} k = 0$ ve $\operatorname{im} i = \ker j = D$'dir. Demek ki $i$ bir izomorfizmadır ve türetilmiş çift, çiftin kendisidir.
2. $\mathbb{Z}/8$'de $ke = 4 = i^2(1)$'dir. Demek ki $d_1 = d_2 = 0$ ve $d_3e = [j(1)] = f$'dir.
3. Bir sıra $x_2, y_2, x_1, y_1, y_1', x_0, x_0', y_0$'dır. Vektörler şunlardır: son terimi $y_1$ olan $dx_1 = y_1$, sonra son terimi aynı olan ve bir çıkarmadan sonra $y_2$ hâline gelen $dx_0 = y_2 + y_1$, ve $dx_0' = y_1'$. Çiftler $d_0$, $d_2$ ve $d_1$ için sırasıyla $(x_1, y_1)$, $(x_0, y_2)$ ve $(x_0', y_1')$'dür.
:::

::: answer chk:spsq-convergence
1. $\dim H^n$, $p + q = n$ olan $\dim E_\infty^{p,q}$'ların toplamıdır ve $E_\infty^{p,q}$, $E_2^{p,q}$'nun bir alt bölümüdür. Her $n$ için eşitlik $E_\infty = E_2$ demektir, dolayısıyla bütün $d_r$'ler $0$'dır.
2. $E_\infty^{1,0} = E_2^{1,0}$ ve $E_\infty^{0,1} = \ker(d_2\colon E_2^{0,1} \to E_2^{2,0})$'dır. Demek ki $E_2^{1,0}$, $E_2^{0,1}$, $E_2^{2,0}$ ve bu $d_2$ gerekir.
3. Her $(p, q) \neq (0, 0)$ için $E_\infty^{p,q} = 0$'dır.
:::

::: answer chk:spsq-five-term
1. $E_2^{1,0} = 0$'dır ve $d_2\colon E_2^{0,1} \to E_2^{2,0}$ bir izomorfizmadır.
2. $0 \to E_2^{0,0} \to H^0 \to 0 \to E_2^{1,0} \to H^1 \to E_2^{0,1} \to E_2^{2,0} \to H^2 \to E_2^{1,1} \to \cdots$. $E_2^{1,0}$'dan $H^2$'ye kadar bu, beş terimli dizidir.
3. Sıfırdan farklı olabilen biricik diferansiyel $d_2\colon E_2^{0,2} \to E_2^{2,1}$'dir. $0$ ise $H^0, H^2, H^3$'ün boyutları $1, 2, 1$'dir. Rankı $1$ ise boyutlar $1, 1, 0$'dır. Öteki bütün $H^n$'ler $0$'dır.
:::

::: answer chk:spsq-extension
1. $F^1H^2$, $\mathbb{Z}/3$'ün $\mathbb{Z}$ ile bir genişlemesidir, dolayısıyla $\mathbb{Z}$ ya da $\mathbb{Z} \oplus \mathbb{Z}/3$'tür. Sıradaki adım $\mathbb{Z}$, $\mathbb{Z} \oplus \mathbb{Z}/2$, $\mathbb{Z} \oplus \mathbb{Z}/3$ ve $\mathbb{Z} \oplus \mathbb{Z}/6$ verir. Dördü de ortaya çıkar: $a \mid 6$ olan $\mathbb{Z} \oplus \mathbb{Z}/a$'yı ve $(6/a, 1)$'in ürettiği alt grubu alın. Bölüm grubunun mertebesi $6$'dır ve $(1, 0)$'ın sınıfı onu ürettiğinden devirlidir.
2. $(0, 2)$'deki $\mathbb{Z}$ katmanı bölüm grubudur ve projektiftir. Demek ki $H^2 \cong \mathbb{Z} \oplus \mathbb{Z}/2$'dir.
3. $d_r(x^2) = d_r(x)x - xd_r(x) = 0$.
:::

## Alıştırmalar

::: solution exr:spsq-target
1. $(2 + 3, 5 - 2) = (5, 3)$'te.
2. $d_4$, çünkü $p$, $4$ artar ve $q$, $3$ azalır.
3. $(5 - 3, 3 + 2) = (2, 5)$'te.
:::

::: solution exr:spsq-one-row
$r \geq 2$ için $d_r$ diferansiyeli satırı $1 - r \neq 0$ kadar değiştirir, dolayısıyla kaynağı ya da hedefi $0$'dır. Demek ki $E_\infty = E_2$'dir. $H^n$'nin köşegeninde sıfırdan farklı olabilen tek bir konum, $(n - b, b)$, vardır. İspatı her Abel kategorisinde geçerli olan @prop:spsq-no-extension önermesinin 1\. maddesi gereğince $H^n \cong E_2^{n-b,b}$'dir.
:::

::: solution exr:spsq-last-page
$d_r$, $(3, 0)$'a $(3 - r, r - 1)$'den varır ve $3 - r \geq 0$, $r \leq 3$ verir. Demek ki sonuncusu $(0, 2)$'den $d_3$'tür. $(3, 0)$'dan çıkan bütün diferansiyeller $0$ satırının altında biter. Demek ki $E_4^{3,0} = E_\infty^{3,0}$'dır.
:::

::: solution exr:spsq-checkerboard
Sıfırdan farklı konumlarda $p$ ve $q$ çift sayıdır, dolayısıyla $p + q$ çift sayıdır. Her $d_r$, $p + q$'yu $1$ artırır, dolayısıyla kaynağı ya da hedefi $0$'dır. Demek ki $E_\infty = E_2$'dir. $\dim H^n = \sum_{p+q=n} \dim E_2^{p,q}$'dur ve bu, tek sayı olan $n$ için $0$'dır.
:::

::: solution exr:spsq-edge
$(n, 0)$'dan çıkan bütün diferansiyeller negatif bir satırda biter. Demek ki $Z_\infty^{n,0} = E_2^{n,0}$ ve $E_\infty^{n,0} = E_2^{n,0}/B_\infty^{n,0}$'dır. $F^{n+1}H^n = 0$ olduğundan $E_\infty^{n,0} \cong F^nH^n \subseteq H^n$'dir. $E_2^{n,0} \to E_\infty^{n,0} \cong F^nH^n \to H^n$ bileşkesinin çekirdeği $B_\infty^{n,0}$ ve görüntüsü $F^nH^n$'dir.

$(0, n)$'ye varan bütün diferansiyeller negatif bir sütundan gelir. Demek ki $B_\infty^{0,n} = 0$ ve $E_\infty^{0,n} = Z_\infty^{0,n} \subseteq E_2^{0,n}$'dir. $F^0H^n = H^n$ olduğundan $H^n/F^1H^n \cong E_\infty^{0,n}$'dir. $H^n \to H^n/F^1H^n \cong Z_\infty^{0,n} \to E_2^{0,n}$ bileşkesinin çekirdeği $F^1H^n$ ve görüntüsü $Z_\infty^{0,n}$'dir.
:::

::: solution exr:spsq-two-columns
$r \geq 2$ için $d_r$ diferansiyeli sütunu $r$ kadar değiştirir, dolayısıyla kaynağı ya da hedefi $0$'dır. Demek ki $E_\infty = E_2$'dir. $H^n$'nin katmanları $p = 0$ ve $p = 1$ dışında $0$'dır. Demek ki $F^0H^n = H^n$ ve $F^2H^n = 0$'dır ve $0 \to F^1H^n \to H^n \to H^n/F^1H^n \to 0$, @eq:spsq-two-columns dizisidir.

$0$ ve $2$ sütunlarıyla $d_2\colon E_2^{0,q} \to E_2^{2,q-1}$ diferansiyeli sıfırdan farklı olabilir. O zaman $H^n$, $\ker(d_2\colon E_2^{0,n} \to E_2^{2,n-1})$'in $\operatorname{coker}(d_2\colon E_2^{0,n-1} \to E_2^{2,n-2})$ ile bir genişlemesidir.
:::

::: solution exr:spsq-euler
1. Sabit tutulan bir $r$ için $E_r^n = \bigoplus_{p+q=n} E_r^{p,q}$ koyun. Bu, diferansiyeli $d_r$ ve kohomolojisi $E_{r+1}^n$ olan sınırlı bir komplekstir. @prop:chcx-euler gereğince ikisinin Euler karakteristiği aynıdır. Yalnızca sonlu sayıda konum sıfırdan farklıdır, dolayısıyla büyük $r$ için $E_r = E_\infty$'dur. Son olarak, boyutlar bir filtrasyon boyunca toplandığından $\dim H^n = \sum_{p+q=n} \dim E_\infty^{p,q}$'dur.
2. $\sum_{p,q} (-1)^{p+q} \dim A^p \dim B^q = \left( \sum_p (-1)^p \dim A^p \right) \left( \sum_q (-1)^q \dim B^q \right)$.
:::

::: solution exr:spsq-homology-five
$d^r$ diferansiyeli $(p, q)$'dan $(p - r, q + r - 1)$'e gider. $(1, 0)$'a hiçbir şey varmaz ve oradan hiçbir şey çıkmaz, dolayısıyla $E^\infty_{1,0} = E^2_{1,0}$'dır. $(0, 1)$'e yalnızca $(2, 0)$'dan $d^2$ varabilir ve hiçbir şey çıkmaz. $(2, 0)$'dan yalnızca bu $d^2$ çıkar ve negatif satırlardan hiçbir şey varmaz. Demek ki $E^\infty_{0,1} = \operatorname{coker} d^2$ ve $E^\infty_{2,0} = \ker d^2$'dir.

$H_1$'in filtrasyonu $0 \to E^\infty_{0,1} \to H_1 \to E^\infty_{1,0} \to 0$ verir. $H_2$'nin en üst katmanı $H_2/F_1H_2 \cong E^\infty_{2,0} = \ker d^2$'dir. Demek ki $H_2 \to E^2_{2,0}$'ın görüntüsü $\ker d^2$'dir, $E^2_{0,1} \to H_1$'in çekirdeği $\operatorname{im} d^2$'dir ve gerisi kısa tam dizidir.
:::

::: solution exr:spsq-injective-couple
1. $\operatorname{im} k = \ker i = 0$'dır, dolayısıyla $k = 0$ ve $d = 0$'dır. O zaman $E' = E$'dir. $i'$ dönüşümü $i$'nin kısıtlamasıdır, dolayısıyla o da birebirdir ve bunu tekrarlayabiliriz. Son olarak $\operatorname{im} j = \ker k = E$ ve $\ker j = iD$'dir, dolayısıyla $E \cong D/iD$'dir.
2. Her $r$ için, $d_r = 0$ ile, $E_r = K[t]/(t^2)$'dir.
3. O zaman $\ker j = D$'dir, dolayısıyla $j = 0$ ve $d = 0$'dır. $k$'nin çekirdeği $\operatorname{im} j = 0$'dır, dolayısıyla $E \cong \ker i$'dir. Türetilmiş çift, $j'(ix) = [jx] = 0$ ile, $(D, E, i, j', k)$'dir, dolayısıyla çiftin kendisidir. Bütün sayfalar $\ker i$'dir.
:::

::: solution exr:spsq-order
1. Bir alt bölümün mertebesi grubun mertebesini böler. Demek ki $\lvert E_\infty^{p,q} \rvert$, $\lvert E_2^{p,q} \rvert$'yu böler ve @prop:spsq-no-extension gereğince $\lvert H^n \rvert$, $p + q = n$ olan $\lvert E_\infty^{p,q} \rvert$'ların çarpımıdır.
2. $d_2 = 0$ ise $H^2 = \mathbb{Z}/2$'dir ve $H^1$'in katmanları $\mathbb{Z}/4$ ve $\mathbb{Z}/3$'tür. Mertebeleri aralarında asaldır, dolayısıyla $H^1 \cong \mathbb{Z}/12$'dir. $d_2 \neq 0$ ise $d_2$ örtendir ve çekirdeğinin mertebesi $2$'dir. O zaman $H^2 = 0$ ve $H^1 \cong \mathbb{Z}/6$'dır.
:::

::: solution exr:spsq-one-step
$r = 1$ için iddia $E_1 = k^{-1}(D)/j(0) = E$'dir. $D_r = i^{r-1}D$, $i_r$, $i$'nin kısıtlaması, $j_r(i^{r-1}x) = [jx]$ ve $k_r[e] = ke$ ile, iddianın $r$ için geçerli olduğunu varsayın. O zaman $D_{r+1} = i(i^{r-1}D) = i^rD$'dir.

$e \in k^{-1}(i^{r-1}D)$ ve $ke = i^{r-1}x$ olsun. O zaman $d_r[e] = j_rk_r[e] = [jx]$'tir. Bu, $d_r$ için verilen kuraldır.

*Çekirdek.* $[jx] = 0$, $jx \in j(\ker i^{r-1})$ demektir. Bu, $x \in \ker i^{r-1} + \ker j = \ker i^{r-1} + iD$'dir, o da $i^{r-1}x \in i^rD$'dir. Demek ki $\ker d_r$, $k^{-1}(i^rD)$'nin sınıflarından oluşur.

*Görüntü.* Ortaya çıkan $x$ elemanları $i^{r-1}x \in \operatorname{im} k = \ker i$ olanlardır, dolayısıyla $x \in \ker i^r$'dir. $d_r$'nin görüntüsü $j(\ker i^r)$'nin sınıflarından oluşur.

Demek ki $E_{r+1} = k^{-1}(i^rD)/j(\ker i^r)$'dir. @eq:spsq-derived gereğince $j_{r+1}(i^rx) = [j_r(i^{r-1}x)] = [jx]$ ve $k_{r+1}[e] = ke$'dir.
:::

::: solution exr:spsq-limit-iso
1. $E = 0$ ve $H = 0$ olsun. Her $r \geq 2$ için $E'$'nün $(0, 2r)$ ve $(r, r + 1)$'de $d_r$'nin birleştirdiği bir sınıf çifti olsun. Bu, @prop:spsq-adapted önermesinin ispatındaki gibi spektral dizilerin bir direkt toplamıdır. O zaman her $r$ için $E_r' \neq 0$, ama $E_\infty' = 0$ ve $H' = 0$'dır. Demek ki $h = 0$ bir izomorfizmadır ve hiçbir $f_r$ izomorfizma değildir.
2. $H^1 = H'^1 = K$ ve $h = 1$ olsun. $F^1H^1 = 0$, ama $F^1H'^1 = H'^1$ ve $F^2H'^1 = 0$ olsun. Öteki bütün gruplar ve bütün diferansiyeller $0$'dır. O zaman $h$ filtrasyonları korur. $E$ sayfasında $(0, 1)$'de $K$, $E'$'nde ise $(1, 0)$'da $K$ vardır. Demek ki $f_\infty = 0$'dır.
3. @thm:spsq-mapping teoreminin ispatı, her $p$ için $F^pH^n \to F^pH'^n$'nin epi olduğunu gösterir. $h^n$ mono olduğundan bu da monodur. Demek ki $h^n$, bütün $F^pH^n$'lerin $F^pH'^n$'lerle, dolayısıyla bütün katmanların da izomorfizmalarını verir.
:::

::: solution exr:spsq-seven-term
$E_2^{2,0}$'a kadar bu, @thm:spsq-five-term teoremidir. @prop:spsq-edge gereğince $N = F^1H^2$'dir ve $E_2^{2,0} \to H^2$'nin görüntüsü $F^2H^2 \subseteq N$'dir. Demek ki dizi $E_2^{2,0}$'da tamdır.

Kaynaklar negatif sütunlarda olduğundan $(1, 1)$'e hiçbir şey varmaz. $d_3$, $-1$ satırında biteceğinden yalnızca $(3, 0)$'a giden $d_2$ çıkar. Demek ki $N/F^2H^2 \cong E_\infty^{1,1} = \ker(d_2\colon E_2^{1,1} \to E_2^{3,0})$'dır. $N \to E_\infty^{1,1} \subseteq E_2^{1,1}$ morfizmasının çekirdeği, $E_2^{2,0}$'ın görüntüsü olan $F^2H^2$'dir ve görüntüsü $\ker d_2$'dir. Bu, $N$'de ve $E_2^{1,1}$'de tamlıktır.
:::

::: solution exr:spsq-bockstein-torsion
1. $D^n = H^n(C)$ yazın. $i$ ve $j$ dönüşümleri dereceyi korur, $k$ ise $1$ artırır. @eq:spsq-explicit içinde payda $\operatorname{im} j = \ker k$'dedir. Demek ki $n$ derecesinde $E_r$'nin
$$ jD^n/j(\ker i^{r-1}) \cong D^n/(\ell D^n + \ker \ell^{r-1}) $$
alt uzayı ve $\operatorname{im} k \cap \ell^{r-1}D^{n+1} = {}_\ell D^{n+1} \cap \ell^{r-1}D^{n+1}$ bölüm uzayı vardır. İkisi de direkt toplamları korur, dolayısıyla tek bir devirli toplam terimine bakın.

Bir $\mathbb{Z}$ toplam terimi birinci grupta $\mathbb{Z}/\ell$, ikincide $0$ verir. Mertebesi $\ell$ ile aralarında asal olan sonlu bir toplam terimi ikisinde de $0$ verir. Toplam terimi $\mathbb{Z}/\ell^s$ olsun. $r > s$ ise $\ell^{r-1}$ onu sıfırlar ve iki grup da $0$'dır. $r \leq s$ ise $\ker \ell^{r-1}$'i, $\ell$'nin bir katı olan $\ell^{s-r+1}$ üretir. Demek ki birinci grup $\mathbb{Z}/\ell$'dir. Mertebesi $\ell$ olan elemanlar $\ell^{s-1}$'in katlarıdır ve bu, $\ell^{r-1}$'in bir katıdır. Demek ki ikinci grup $\mathbb{Z}/\ell$'dir. Bütün toplam terimleri üzerinden toplam, formüldür.

2. $\rho_r^n$ bu rank olsun. O zaman $\dim E_r^n - \dim E_{r+1}^n = c_r^n + c_r^{n+1} = \rho_r^{n-1} + \rho_r^n$'dir. $D^{n+1}$'in bir $\mathbb{Z}/\ell^r$ toplam terimi, $x$ onu üretmek üzere $ke = \ell^{r-1}x$ olan bir $e$ verir ve $d_r[e] = [jx] \neq 0$'dır. Farklı toplam terimleri için bu değerler doğrusal bağımsızdır. Demek ki her $n$ için $\rho_r^n \geq c_r^{n+1}$'dir ve toplamlar için verilen denklem eşitliği verir.
3. Bütün $H^n(C)$'lerin ranklarını ve $s \geq 1$ olan bütün $c_s^n$ sayılarını. Demek ki $H^n(C)$'yi, mertebesi $\ell$ ile aralarında asal olan sonlu toplam terimleri farkıyla belirler.
:::

::: solution exr:spsq-realize
1. Spektral dizi verilmiş olsun. Her konumda $\dim E_r - \dim E_{r+1}$, çıkan $d_r$'nin rankı artı varan $d_r$'nin rankıdır. Rankı $m$ olan bir $d_r$, $m$ çifttir. Birinci bölgede her konumda yalnızca sonlu sayıda $r \geq 2$ sayılır, dolayısıyla toplam iyi tanımlıdır. Tersine $e_2 = e_\infty + \text{çiftler}$ olsun. Her çift için, katmanları $p$ ve $p + r$ olan bir $x \mapsto y$ kompleksi, $e_\infty$'un her birimi için de diferansiyeli $0$ olan bir eleman alın. @prop:spsq-adapted önermesinin ispatı gereğince direkt toplamın iki sayfası bunlardır. Her toplam derecede sonludur, dolayısıyla yakınsar.
2. $e_2(0, 0) = e_2(1, 0) = 1$ ve başka yerlerde $0$. İki konumun dereceleri $0$ ve $1$'dir, ama onları yalnızca $d_1$ birleştirebilirdi.
3. Bir başlangıç: bir $d_2\colon E_2^{0,1} \to E_2^{2,0}$ homomorfizması için $H^1 = \ker d_2$ ve $H^2 = \operatorname{coker} d_2$'dir ve her homomorfizma ortaya çıkar. (Bu iki grubu olan ve katmanları $0$ ve $2$ olan bir kompleks alın.) Demek ki iki grup arasındaki homomorfizmaların bütün çekirdekleri ve koçekirdekleri sorulmaktadır. $E_2^{1,0}$ ile, $H^1$ grubu $\ker d_2$'nin $E_2^{1,0}$ ile bir genişlemesidir ve Bölüm 5 bu genişlemeleri $\operatorname{Ext}^1$ ile betimler.
:::

::: solution exr:spsq-conditional
1. $p \geq 0$ için $E_1^{p,-p} = \ell^p\mathbb{Z}/\ell^{p+1}\mathbb{Z} \cong \mathbb{Z}/\ell$'dir. Bütün sınıfların toplam derecesi $0$'dır, dolayısıyla bütün diferansiyeller $0$'dır ve bütün sayfalar eşittir. $\ell^p\mathbb{Z}$ gruplarının içermelerle limiti kesişimleridir, yani $0$'dır. Türetilmiş limit için kulelerin $0 \to \ell^p\mathbb{Z} \to \mathbb{Z} \to \mathbb{Z}/\ell^p \to 0$ tam dizisini kullanın. @eq:drvf-lim-sequence gereğince
$$ 0 \to \mathbb{Z} \to \mathbb{Z}_\ell \to R^1\lim_p \ell^p\mathbb{Z} \to 0 , $$
çünkü sabit kulenin $R^1\lim$'i $0$'dır. Demek ki $R^1\lim_p \ell^p\mathbb{Z} \cong \mathbb{Z}_\ell/\mathbb{Z} \neq 0$'dır.
2. $\ell^p\mathbb{Z}_\ell$'lerin kesişimi $0$'dır. $\mathbb{Z}_\ell$ için aynı tam dizide $\mathbb{Z}_\ell \to \lim \mathbb{Z}_\ell/\ell^p\mathbb{Z}_\ell$ dönüşümü bir izomorfizmadır, dolayısıyla $R^1\lim = 0$'dır. $1$. sayfada dönüşüm $\ell^p\mathbb{Z}/\ell^{p+1}\mathbb{Z} \to \ell^p\mathbb{Z}_\ell/\ell^{p+1}\mathbb{Z}_\ell$ izomorfizmasıdır. Kohomoloji üzerinde, örten olmayan $\mathbb{Z} \to \mathbb{Z}_\ell$'dir. Filtrasyonlar sonlu değildir, dolayısıyla dizilerin hiçbiri @def:spsq-convergence anlamında yakınsamaz.
3. Bir kılavuz. Boardman sayfalara, her konumdaki $Z_r$ gruplarının türetilmiş limitini bağlar ve buna $RE_\infty$ der. Onun Teorem 7.1'i, koşullu yakınsama ile $RE_\infty = 0$'ın birlikte güçlü yakınsama verdiğini söyler. Bu, katmanların $E_\infty$ olduğu ve filtrasyonun kesişiminin $0$, türetilmiş limitinin $0$ olduğu anlamına gelir. Bütün $E_1^{p,q}$'lar sonlu ise her konumdaki $Z_r$'ler büyük $r$ için sabit olur, dolayısıyla @prop:drvf-mittag-leffler gereğince türetilmiş limit $0$'dır. 1\. maddede de $RE_\infty = 0$'dır, ama yakınsama koşullu değildir.
:::

::: solution exr:spsq-compute-random
Katmanları azalmayan ve dereceleri arasındaki fark $1$ olan çiftlerle rastgele bir eşleme yapın. Sonra tabanı, $v_h$ aynı derecede ve aynı ya da sonraki bir katmanda olmak üzere $v_i \mapsto v_i + v_h$ adımlarıyla değiştirin. `examples/A10/spsq` testlerindeki `random` fonksiyonu bunu yapar. Elemeden sonra her $r$ için, farkı $r$'den küçük olan hiçbir çiftte bulunmayan taban elemanlarını sayın. Hiçbir fark $5$'ten büyük olmadığından $6$. sayfa limittir. Boyutu $60 - 2\operatorname{rank} d$'dir ve bu, kohomolojinin boyutlarının toplamıdır.
:::

::: solution exr:spsq-lean-row
Kaynak ya da hedef $0$ satırında değilse bir sıfır nesnesidir. İkisi de $0$ satırındaysa $(p', q') = (p, q) + (2, -1)$ yanlıştır ve kompleksin biçiminde orada ok olmadığından diferansiyel $0$'dır.

```lean
import Mathlib

open CategoryTheory Limits

example {C : Type*} [Category C] [Abelian C]
    (E : E₂CohomologicalSpectralSequence C)
    (h : ∀ pq : ℤ × ℤ, pq.2 ≠ 0 → IsZero ((E.page 2).X pq))
    (pq pq' : ℤ × ℤ) : (E.page 2).d pq pq' = 0 := by
  by_cases h1 : pq.2 = 0
  · by_cases h2 : pq'.2 = 0
    · refine (E.page 2).shape _ _ fun hr => ?_
      have h3 := congrArg Prod.snd (show pq + (2, 1 - 2) = pq' from hr)
      simp [h1, h2] at h3
    · exact (h _ h2).eq_of_tgt _ _
  · exact (h _ h1).eq_of_src _ _
```
:::
