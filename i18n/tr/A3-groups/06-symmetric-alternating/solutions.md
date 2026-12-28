---
title: Çözümler
source: content/A3-groups/06-symmetric-alternating/solutions.md
source_hash: "300aaa41"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:alt-cycles
1. $1 \mapsto 4 \mapsto 1$, $2 \mapsto 8 \mapsto 2$ ve $3 \mapsto 6 \mapsto 5 \mapsto 3$ olur, 7 ise sabittir. Yani permütasyon $(1\ 4)(2\ 8)(3\ 6\ 5)$'tir ve mertebesi $\operatorname{lcm}(2, 2, 3) = 6$'dır.
2. $(1\ 3\ 5\ 7)^2 = (1\ 5)(3\ 7)$ ve $(1\ 2\ 3\ 4\ 5\ 6\ 7\ 8)^6 = (1\ 7\ 5\ 3)(2\ 8\ 6\ 4)$'tür. Bu permütasyon her noktayı altı adım ileri, yani iki adım geri götürür.
3. Dört yörünge vardır: $\{1, 2\}$, $\{3, 4, 5\}$, $\{6\}$ ve $\{7\}$.
:::

::: answer chk:alt-conjugacy
1. Evet, ikisinin de devir tipi $3 + 2$'dir. $(3\ 4\ 5)(1\ 2)$'yi $(1\ 4\ 2)(3\ 5)$'nin üstüne yazmak $\sigma = (1\ 3)(2\ 5)$ verir.
2. $4 + 1 + 1$ tipi $720/(4 \cdot 2!) = 90$ tane 4-devir verir.
3. $(1\ 2)(3\ 4)$'ün sınıfında 3 eleman vardır, bu yüzden merkezleyen $24/3 = 8$ elemanlıdır: $e$, $(1\ 2)$, $(3\ 4)$, $(1\ 2)(3\ 4)$, $(1\ 3)(2\ 4)$, $(1\ 4)(2\ 3)$, $(1\ 3\ 2\ 4)$ ve $(1\ 4\ 2\ 3)$.
:::

::: answer chk:alt-sign
1. $(1\ 2\ 3\ 4)$'ün işareti $(-1)^3 = -1$'dir. $(1\ 2)(3\ 4\ 5)$'in işareti $(-1)(+1) = -1$'dir. $(1\ 2\ 3)(4\ 5\ 6\ 7\ 8)$'in işareti $(+1)(+1) = 1$'dir.
2. $(1\ 4) = (1\ 2)(2\ 3)(3\ 4)(2\ 3)(1\ 2)$ olur. Bunun için @prop:alt-transpositions-generate kuralını iki kez uygulayın.
3. Bu permütasyon $(1\ 2)(3\ 4)(5\ 6)(7\ 8)$'dir. Dört transpozisyonun çarpımı olduğu için çifttir.
:::

::: answer chk:alt-puzzles
1. Boşluk 3 satır ve 3 sütun hareket eder, bu yüzden $d = 6$'dır ve permütasyon çifttir.
2. Yarım dönüş $U^2$'dir ve bir kare her zaman çifttir, çünkü $\operatorname{sgn}(g^2) = (\operatorname{sgn} g)^2 = 1$. Gerçekten de her 4-devir karesi alınınca iki transpozisyon olur, bu yüzden $U^2$ on transpozisyonun çarpımıdır.
3. Köşe küplerinin 3-devrinde $\operatorname{sgn}_c = \operatorname{sgn}_e = 1$'dir ve bükülmelerin ve çevirmelerin toplamları 0'dır. Yani üç değişmez bu konuma izin verir ve @sec:alt-schreier-sims kısmındaki sayıma göre bu konuma ulaşılabilir.
:::

::: answer chk:alt-alternating
1. $(1\ 2)(3\ 4) = (1\ 2\ 3)(2\ 3\ 4)$ ve $(1\ 5)(2\ 3) = (1\ 5\ 2)(5\ 2\ 3)$'tür. Yani çarpım $(1\ 2\ 3)(2\ 3\ 4)(1\ 5\ 2)(5\ 2\ 3)$'tür ve bu $(1\ 5\ 2\ 4\ 3)$'e eşittir.
2. Hayır. Uzunluğu aynı tek sayı, yani 3 olan iki devri vardır, bu yüzden $(1\ 4)(2\ 5)(3\ 6)$ çarpımı onunla değişmelidir ve bu çarpım tek permütasyondur.
3. Evet. Uzunluğu tek sayı olan tek bir devri vardır, bu yüzden merkezleyeni $\langle (1\ 2\ 3\ 4\ 5\ 6\ 7) \rangle \subseteq A_7$'dir. Sınıfın $7!/7 = 720$ elemanı vardır ve 360'ar elemanlı iki sınıfa ayrılır.
:::

::: answer chk:alt-simplicity
1. Bir normal alt grup sınıfların $e$'yi içeren bir birleşimidir, bu yüzden mertebesi @thm:alt-a5-simple içindeki $1, 13, 16, 21, \dots$ listesindedir ve 20 bu listede yoktur.
2. $\rho = (1\ 2\ 3)$ ile komütatör $(1\ 3)(2\ 4)$'tür. $\eta = (1\ 3\ 5)$ ile bir sonraki komütatör $(1\ 5\ 3)$'tür.
3. Hayır, çünkü sonuç $n \geq 5$ ister. $V = \{e, (1\ 2)(3\ 4), (1\ 3)(2\ 4), (1\ 4)(2\ 3)\}$ grubu $S_4$ içinde normaldir.
:::

::: answer chk:alt-schreier-sims
1. Mertebe $5 \cdot 4 \cdot 3 = 60$'tır. $S_5$'in 60 mertebeli bir alt grubunun indeksi 2'dir, bu yüzden normaldir ve @cor:alt-normal-sn ile bu grup $A_5$'tir.
2. 1\. köşeyi sabit bırakan bir dönme, 1. köşenin komşularını yine 1. köşenin komşularına götürür. Bu yüzden 2'nin yörüngesi $\{2, 4, 5\}$ içindedir.
3. Üçü de $e$'dir: $u_2^{-1} s\, u_1 = (1\ 3\ 2)(1\ 2\ 3) = e$, $u_3^{-1} s\, u_2 = (1\ 2\ 3)^3 = e$ ve $u_1^{-1} s\, u_3 = (1\ 2\ 3)(1\ 3\ 2) = e$. 1'in sabitleyeni aşikârdır.
:::

## Alıştırmalar

::: solution exr:alt-decompose
1. $1 \mapsto 3 \mapsto 1$, $2 \mapsto 5 \mapsto 2$ ve $4 \mapsto 6 \mapsto 4$ olur. Yani permütasyon $(1\ 3)(2\ 5)(4\ 6)$'dır, mertebesi 2 ve işareti $(-1)^3 = -1$'dir.
2. Her noktayı sağdan sola izlemek, 3 sabit kalmak üzere $(1\ 2)(4\ 5)$ verir. Mertebesi 2 ve işareti 1'dir; üç 3-devrin çarpımının işareti de böyle olmalıdır.
3. Geriye doğru okunan @eq:alt-cycle-transpositions ile permütasyon $(1\ 5\ 4\ 3\ 2)$'dir, mertebesi 5 ve işareti 1'dir.
:::

::: solution exr:alt-classes-s4
1. $1+1+1+1$, $2+1+1$, $2+2$, $3+1$ ve $4$ tipleri sırasıyla $1$, $24/(2 \cdot 2!) = 6$, $24/(2^2 \cdot 2!) = 3$, $24/3 = 8$ ve $24/4 = 6$ verir ve $1 + 6 + 3 + 8 + 6 = 24$ olur.
2. Merkezleyenin $24/6 = 4$ elemanı vardır. $(1\ 2\ 3\ 4)$'ün dört kuvveti onunla değişmelidir, bu yüzden merkezleyen $\{ e, (1\ 2\ 3\ 4), (1\ 3)(2\ 4), (1\ 4\ 3\ 2) \}$'dir.
:::

::: solution exr:alt-sign-cycle-type
1. Devir sayısı $c$ olsun. $S_6$'nın tipleri ve işaretleri $(-1)^{6 - c}$ şöyledir: $1^6$ çift, $2+1^4$ tek, $2+2+1+1$ çift, $2+2+2$ tek, $3+1^3$ çift, $3+2+1$ tek, $3+3$ çift, $4+1+1$ tek, $4+2$ çift, $5+1$ çift, $6$ tek. Burada $1^k$, $k$ tane sabit noktayı gösterir.
2. $\sigma$'nın mertebesi tek sayı ise her devir uzunluğu mertebeyi böler, bu yüzden her devrin uzunluğu tek sayıdır ve her devir çift permütasyondur.
3. Hayır: $(1\ 2)(3\ 4)$ çifttir ve mertebesi 2'dir.
:::

::: solution exr:alt-fifteen-check
1. Hücrelerin permütasyonu $(1\ 15)(2\ 14)(3\ 13)(4\ 12)(5\ 11)(6\ 10)(7\ 9)$'dur ve 7 transpozisyonun çarpımıdır. Tek permütasyondur ve boşluk yerindedir, bu yüzden bu tahtaya ulaşılamaz.
2. 16 hücrenin permütasyonu $k \leq 15$ için $k$ hücresini $k + 1$ hücresine, boşluğu 16'dan 1'e gönderir. Bu bir 16-devirdir ve işareti $-1$'dir. Ama boşluk 3 satır ve 3 sütun hareket etti, bu yüzden $(-1)^d = 1$'dir. Bu tahtaya ulaşılamaz.
3. Permütasyon $(2\ 5)(3\ 9)(4\ 13)(7\ 10)(8\ 14)(12\ 15)$'tir, altı transpozisyonun çarpımıdır ve boşluğun yerini sabit bırakır. Çifttir, bu yüzden @prop:alt-fifteen-puzzle buna izin verir ve @sec:alt-schreier-sims ya da @exr:alt-fifteen-story ile ulaşılabilir.
:::

::: solution exr:alt-s6-counts
1. @eq:alt-class-size ile büyüklükler şöyledir: $1^6$: 1; $2+1^4$: 15; $2+2+1+1$: 45; $2+2+2$: 15; $3+1^3$: 40; $3+2+1$: 120; $3+3$: 40; $4+1+1$: 90; $4+2$: 90; $5+1$: 144; $6$: 120. Toplam 720'dir.
2. Çift tipler $1^6$, $2+2+1+1$, $3+1^3$, $3+3$, $4+2$ ve $5+1$'dir (@exr:alt-sign-cycle-type). @prop:alt-class-split ile yalnızca $5 + 1$ tipinin devir uzunlukları tek sayı ve birbirinden farklıdır, bu yüzden yalnızca onun sınıfı ayrılır. $A_6$'nın sınıflarının büyüklükleri $1, 45, 40, 40, 90, 72, 72$'dir ve toplam 360'tır.
:::

::: solution exr:alt-max-order-s10
1. Mertebe, 10'un bir bölüntüsünün parçalarının en küçük ortak katıdır. Bölüntüleri gözden geçirince en büyük ekok 30'dur ve $5 + 3 + 2$'den gelir, örneğin $(1\ 2\ 3\ 4\ 5)(6\ 7\ 8)(9\ 10)$.
2. $5 + 3 + 2$ tipi tek permütasyonların tipidir ve 10'un ekoku 30 olan başka bölüntüsü yoktur. Sonraki değer $7 + 3$'ten gelen 21'dir ve bu tip çifttir. Yani $A_{10}$ içindeki en büyük mertebe 21'dir, örneğin $(1\ 2\ 3\ 4\ 5\ 6\ 7)(8\ 9\ 10)$ için.
:::

::: solution exr:alt-conjugators
1. @sec:alt-conjugacy kısmına göre uygun olan $\sigma_0 = (1\ 2\ 5\ 3\ 4)$ olsun. O zaman ancak ve ancak $\sigma_0^{-1}\sigma$ elemanı $\tau$ ile değişmeliyse, yani $\sigma \in \sigma_0 C_{S_5}(\tau)$ ise $\sigma\tau\sigma^{-1} = \sigma_0\tau\sigma_0^{-1}$ olur. $3 + 2$ tipinin sınıfında 20 eleman vardır, bu yüzden merkezleyenin $120/20 = 6$ elemanı vardır ve böyle 6 tane $\sigma$ bulunur.
2. Bunlar $(1\ 2\ 5\ 3\ 4)$, $(1\ 2\ 5)(3\ 4)$, $(1\ 4)(3\ 5)$, $(1\ 4\ 3\ 5)$, $(1\ 5\ 3\ 2\ 4)$ ve $(1\ 5)(2\ 4\ 3)$'tür. Üçü çifttir: iki 5-devir ve $(1\ 4)(3\ 5)$.
:::

::: solution exr:alt-two-generators
1. @eq:alt-relabel ile $c^k(1\ 2)c^{-k} = (c^k(1)\ \ c^k(2)) = (k{+}1\ \ k{+}2)$ olur. Yani $(1\ 2)$ ve $c$ ile üretilen grup bütün komşu transpozisyonları içerir ve @prop:alt-transpositions-generate ile $S_n$'dir.
2. Bir karenin köşelerini sırayla 1'den 4'e numaralayın. O zaman $(1\ 2\ 3\ 4)$ çeyrek dönüştür ve $(1\ 3)$, 2 ile 4'ten geçen köşegene göre yansımadır. İkisi de karenin simetrisidir, bu yüzden $D_4$'ün, mertebesi en çok 8 olan bir alt grubunu üretirler. $(1\ 2\ 3\ 4)$'ün mertebesi 4'tür ve $(1\ 3)$ onun kuvvetlerinden biri değildir, bu yüzden bu alt grup $D_4$'ün tamamıdır.
:::

::: solution exr:alt-cycle-powers
1. $c$'nin noktalarını $\mathbb{Z}/k$ ile etiketleyin, böylece $c$ 1 ekler. O zaman $c^m$, $m$ ekler. $\langle c^m \rangle$'nin yörüngeleri, $\mathbb{Z}/k$ içinde $m$ ile üretilen alt grubun yan kümeleridir. Bu alt grup $d$ ile üretilir ve $k/d$ elemanı vardır. Yani büyüklüğü $k/d$ olan $d$ yörünge vardır ve @thm:alt-cycle-decomposition ile $c^m$ her birinde bir devirdir.
2. Ancak ve ancak $\gcd(k, m) = 1$ ise.
3. $k$ tek sayı ise $c^{k+1} = c$ ve $k + 1$ çifttir, bu yüzden $c = (c^{(k+1)/2})^2$ olur. Bir transpozisyon bir kare değildir, çünkü kareler çifttir.
:::

::: solution exr:alt-compute
1. `TestRubik` $43\,252\,003\,274\,489\,856\,000$ ve `TestRubikTwoFaces` $73\,483\,200$ verir.
2. `TestEight` testi boşluğu 15. hücreden (0'dan sayarak) sağ alttaki 3'e 3'lük köşenin dört bloğu çevresinde dolaştırır ve $20\,160 = 8!/2$ mertebesini bulur.
3. Her durumda, $S_7$'nin o duruma giren her devir tipi için `perm.MustParse` ile o tipte bir $\sigma$ kurun ve `perm.Mul(perm.Mul(rho, sigma), perm.Mul(rho.Inv(), sigma.Inv()))` sonucunu ispattaki 3-devir ya da 5-devir ile karşılaştırın. Dört durumun hepsi belirtilen sonuçları verir.
:::

::: solution exr:alt-inverse-conjugate
1. $\sigma^{-1}$'in devirleri, $\sigma$'nın ters yönde işleyen devirleridir, bu yüzden devir tipi aynıdır ve @thm:alt-conjugacy uygulanır.
2. $(1\ 2\ 3\ 4\ 5)$'i $(5\ 4\ 3\ 2\ 1)$'in üstüne yazmak $\sigma = (1\ 5)(2\ 4)$ verir ve bu çifttir.
3. Karesi $(1\ 3\ 5\ 2\ 4)$'tür. $(1\ 2\ 3\ 4\ 5)$'i onun üstüne yazmak $\sigma_0 = (2\ 3\ 5\ 4)$'ü verir ve bu tek permütasyondur. @exr:alt-conjugators alıştırmasındaki gibi, 5-devir $x$'i $x^2$'ye eşleyen her $\sigma$, $\sigma_0 C_{S_5}(x)$ içindedir. Merkezleyenin $120/24 = 5$ elemanı vardır, bu yüzden $\langle x \rangle \subseteq A_5$'tir ve bütün bu $\sigma$ elemanları tek permütasyondur. Yani @prop:alt-class-split önermesinin öngördüğü gibi $x$ ile $x^2$, $A_5$ içinde eşlenik değildir.
:::

::: solution exr:alt-three-cycles-proof
$K$, $(1\ 2\ k)$ devirleriyle üretilen alt grup olsun. Üç formül için noktaları sağdan sola izleyin; üçüncüsü için @eq:alt-relabel kuralını $(1\ 2\ a)^{-1} = (1\ a\ 2)$ ile kullanın, bu devir 1'i $a$'ya gönderir ve $b$ ile $c$'yi sabit bırakır. Şimdi herhangi bir 3-devir alın. Desteği 1 ve 2'yi içeriyorsa $(1\ 2\ a)$ ya da $(1\ a\ 2) = (1\ 2\ a)^{-1}$'dir. 1 ve 2'den yalnızca birini içeriyorsa $(1\ a\ b)$ ya da $(2\ a\ b)$'dir ve ilk iki formülle verilir. İkisini de içermiyorsa üçüncü formül uygulanır. Böylece $K$ her 3-devri içerir ve @prop:alt-three-cycles-generate ile $K = A_n$'dir.
:::

::: solution exr:alt-commutator-sn
1. $[(a\ b), (a\ c)] = \bigl((a\ b)(a\ c)\bigr)^2 = (a\ c\ b)^2 = (a\ b\ c)$ olur. Yani $n \geq 3$ için $S_n'$ her 3-devri içerir ve dolayısıyla $A_n$'yi içerir. Her komütatör çifttir, bu yüzden $S_n' \subseteq A_n$'dir. $n = 2$ için ikisi de $\{e\}$'dir.
2. $A_n'$, $A_n$ içinde normaldir ve $\{e\}$ değildir, çünkü $n \geq 4$ için $A_n$ değişmeli değildir: $(1\ 2\ 3)$ ve $(1\ 2\ 4)$ birbiriyle değişmeli değildir. $A_n$ basit olduğundan $A_n' = A_n$'dir.
3. $A_4 / V$ grubunun mertebesi 3'tür, bu yüzden değişmelidir ve $A_4' \subseteq V$'dir. $A_4'$, $A_4$ içinde normaldir ve $\{e\}$ değildir, bu yüzden $V$ içinde bir elemandan fazlası olan, $A_4$'ün sınıflarının bir birleşimidir. @ex:alt-classes-a4 ile bu $V$'dir.
:::

::: solution exr:alt-normal-s4
Bir normal alt grup, sınıfların $e$'yi içeren bir birleşimidir, bu yüzden mertebesi 1 artı $3, 8, 6, 6$ sayılarından bazılarının toplamıdır. Bu toplamlar $1, 4, 7, 9, 10, 12, 13, 15, 16, 18, 21, 24$'tür ve bunların arasında 24'ü bölenler $1, 4, 12, 24$'tür. 4 mertebesi yalnızca $1 + 3$ olarak çıkar ve bu bir alt grup olan $V$'yi verir. 12 mertebesi yalnızca $1 + 3 + 8$ olarak çıkar ve bu $A_4$'ü verir. Yani normal alt gruplar $\{e\}$, $V$, $A_4$ ve $S_4$'tür.
:::

::: solution exr:alt-a4-no-six
1. 6 mertebeli bir alt grubun indeksi 2'dir, bu yüzden normaldir ve $e$'yi içeren, $A_4$'ün sınıflarının bir birleşimidir. $1 + 3 = 4$, $1 + 4 = 5$, $1 + 3 + 4 = 8$, $1 + 4 + 4 = 9$ ve $1 + 3 + 4 + 4 = 12$ toplamları, hiçbir birleşimin 6 elemanlı olmadığını gösterir.
2. İki 3-devir, mertebesi 3 olan iki farklı alt grup üretir. Bu yüzden ürettikleri grubun mertebesi 3'e bölünür, 3'ten büyüktür ve 12'yi böler. Yani 6 ya da 12'dir ve 1. maddeyle 12'dir.
:::

::: solution exr:alt-icosahedron-a5
1. Bir dönme ayrıtları ayrıtlara götürür, bu yüzden ayrıt eksenlerini ayrıt eksenlerine götürür ve dik açıları korur. Yani karşılıklı dik üç ayrıt ekseninden oluşan bir üçlüyü, böyle başka bir üçlüye götürür. $\rho$, bir köşe ekseni etrafında $2\pi/5$ dönme olsun. Yarım dönüş olmayan bir dönme, ekseni dışında hiçbir doğruyu kendine götürmez, bu yüzden $\rho$ her ayrıt eksenini oynatır ve 15 ayrıt ekseni üzerindeki yörüngeleri 5 büyüklüğündedir. $\rho$ bir üçlüyü sabit bıraksaydı, üç eksenini 5 büyüklüğünde yörüngelerle permüte ederdi ve bu imkânsızdır. Yani $\rho$ hiçbir üçlüyü sabit bırakmaz. $\rho^5 = e$ olduğundan 5 üçlüyü bir 5-devir olarak permüte eder.
2. Bu etki bir $\varphi : I \to S_5$ homomorfizmasıdır. Çekirdeği $I$ içinde normaldir ve 1. maddeyle $I$ değildir. $I$ basit olduğundan çekirdek $\{e\}$'dir. $\operatorname{sgn} \circ \varphi$ homomorfizmasının çekirdeği indeksi en çok 2 olan normal bir alt gruptur ve $I$'nın indeksi 2 olan normal alt grubu yoktur, bu yüzden çekirdek $I$'dır. Yani görüntü $A_5$ içindedir.
3. $\varphi$ birebirdir ve görüntüsü 60 elemanlıdır, bu yüzden görüntü $A_5$'in tamamıdır.
:::

::: solution exr:alt-fifteen-story
1. Bir yürüyüşü başka bir yürüyüşün ardından izlemek, başlangıç yerinden başlangıç yerine bir yürüyüş verir; bir yürüyüşü geriye doğru yapmak ters permütasyonu verir ve boş yürüyüş $e$'yi verir. Yani $H$ bir gruptur. @prop:alt-fifteen-puzzle ile elemanları çifttir.
2. $T = B \setminus \{f\}$ olsun ve $w$, başlangıç yerinden $f$'ye giden yürüyüş olsun. Boşluk $T$'nin hiçbir hücresine girmez, bu yüzden oradaki taşlar yerinden oynamaz ve $w$, hücrelerin permütasyonu olarak $T$'nin her hücresini sabit bırakır. Boşluğu $f$'den başlayarak $B$ çevresinde, iki yönden biriyle dolaştırmak, @fig:alt-fifteen-parity içindeki gibi $T$'deki üç taşı döndürür. $w$'nin tersi boyunca geri yürümek $w^{-1}$'i verir. Sonuç olan $w^{-1} c\, w$, $w$, $c$'nin desteğini sabit bıraktığı için @eq:alt-relabel ile $c$'ye eşittir. İki yön, $T$'nin iki 3-devrini verir.
3. $a \neq b$, $Y$ içinde iki nokta olsun. $Y$'nin $y_1$'i $a$'ya ve $y_2$'yi $b$'ye gönderen bir permütasyonu vardır. Bu tek permütasyonsa, ardından $Y$'nin diğer iki noktasının bir transpozisyonunu uygulayın; $|Y| \geq 4$ olduğu için bu noktalar vardır. Sonuç olan $g$ çifttir, bu yüzden $Y$'nin 3-devirlerinin bir çarpımıdır (@prop:alt-three-cycles-generate) ve $K$ içindedir. $g$, $z$'yi sabit bırakır, bu yüzden $g(y_1\ y_2\ z)g^{-1} = (a\ b\ z)$, $K$ içindedir. Bunlar, $Y$'nin 3-devirleriyle birlikte $Y \cup \{z\}$'nin bütün 3-devirleridir.
4. $f = 16$ olan $\{11, 12, 15, 16\}$ bloğu, $\{11, 12, 15\}$'in 3-devirlerini verir. $f = 10$ olan $\{10, 11, 14, 15\}$ bloğu, $16, 12, 8, 7, 6, 10$ yoluyla ulaşılarak $\{11, 14, 15\}$'in 3-devirlerini verir. @exr:alt-a4-no-six ile bunlar $Y = \{11, 12, 14, 15\}$'in bütün çift permütasyonlarını üretir. Şimdi hücreleri $10, 13, 9, 8, 7, 6, 5, 4, 3, 2, 1$ sırasıyla şu üçlülerle ekleyin:
$$ \begin{aligned} &\{10, 14, 15\},\ \{10, 13, 14\},\ \{9, 13, 14\},\ \{8, 11, 12\},\ \{7, 10, 11\},\ \{6, 9, 10\}, \\ &\{5, 6, 10\},\ \{4, 7, 8\},\ \{3, 6, 7\},\ \{2, 6, 7\},\ \{1, 5, 6\} . \end{aligned} $$
Her üçlü, dördüncü hücresi $f$ tahtanın bir köşesi olmayan bir $B$ bloğu için $B \setminus \{f\}$'dir ve boşluk üçlünün çevresinden $f$'ye ulaşabilir. Her üçlü yeni hücreyi ve $Y$ içinde zaten bulunan iki hücreyi içerir, bu yüzden her adımda 3. madde uygulanır. Sonunda $H$, 15 hücrenin her 3-devrini içerir ve $H = A_{15}$'tir.
:::

::: solution exr:alt-gods-number
1. İlk hamlenin 18 seçeneği vardır. Sonraki her hamle, diğer 5 yüzden birini 3 yoldan biriyle çevirir, bu yüzden 15 seçeneği vardır.
2. 16 hamle içindeki konumların sayısı en çok şu kadardır:
$$ 1 + \sum_{j=1}^{16} 18 \cdot 15^{j-1} = 1 + \frac{18\,(15^{16} - 1)}{14} \approx 8.4 \cdot 10^{18} , $$
Bu sayı $|G| \approx 4.3 \cdot 10^{19}$'dan azdır. Yani bazı konumlar 16 hamle içinde değildir.
3. Yüzleri sıralayın ve bir yüzün çevrilmesinden sonra karşı yüzün çevrilmesine yalnızca sırada daha sonra geliyorsa izin verin. Son yüze göre sayan bir program, uzunluğu en çok 17 olan $19\,973\,266\,111\,335\,481\,264 \approx 2.0 \cdot 10^{19}$ dizi bulur ve bu hâlâ $|G|$'den azdır. 17 hamle içindeki her konumun bu biçimde en kısa bir dizisi vardır, bu yüzden bazı konumlar en az 18 hamle ister. Gerçek değer olan 20'yi bulmak, Rokicki ve ortak yazarlarının hesabını gerektirdi.
:::
