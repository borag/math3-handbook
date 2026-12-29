---
title: "Çözümler"
source: content/G14-cohomology-of-schemes/06-riemann-roch-curves/solutions.md
source_hash: "9be6d237"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:rrcv-opening

1. $1, x, x^2, y, x^3, xy, x^4$ fonksiyonlarının kutup mertebeleri $0, 2, 4, 5, 6, 7, 8$'dir. Demek ki bir tabandırlar ve $\dim L(8P) = 7$'dir.
2. Şimdi $x$'in $2$ mertebeli, $y$'nin $7$ mertebeli bir kutbu vardır. Ortaya çıkan mertebeler çift sayılar ve $7$'den başlayarak tek sayılardır. Boşluklar $1, 3, 5$'tir.
3. $U$ eğrisi pürüzsüz değildir. Karakteristik $5$ iken $x^5 + 1 = (x + 1)^5$'tir ve $(-1, 0)$ noktasında iki türev de $0$'dır. $P$'deki kutup mertebeleri öncekilerle aynıdır.
:::

::: answer chk:rrcv-degree

1. $X$, derecesi $2$ olan bir düzlem eğrisidir, dolayısıyla @eq:rrcv-plane-degree gereğince $\deg\mathcal{O}_X(1) = 2$'dir ve $\deg\mathcal{O}_L(1) = 1$'dir. $X$'in jenerik noktadaki yerel halkasının uzunluğu $2$'dir, dolayısıyla 2. madde $2 = 2 \cdot 1$ der.
2. @cor:rrcv-sections gereğince $h^0(\mathcal{L}) = 0$'dır. $\chi(\mathcal{L}) = \chi(\mathcal{O}_C) = 1 - p_a$ olduğundan $h^1(\mathcal{L}) = p_a - 1$ elde ederiz. (Demek ki $p_a \geq 1$'dir.)
3. Tam olarak çift dereceler. $\mathcal{O}(1)$'in derecesi $2$'dir. Derecesi tek sayı olan bir doğru demeti olsaydı derecesi $1$ olan bir tane de olurdu. Onun Euler karakteristiği $2$'dir, dolayısıyla sıfırdan farklı bir kesiti vardır. Kesitin sıfırları, derecesi $1$ olan bir bölen oluşturur; bu, bir gerçek noktadır.
:::

::: answer chk:rrcv-riemann-roch

1. $h^0(D) = h^0(K - D)$'dir. İki sayı da $0$ olabilir.
2. $p_a = 3$ ve $\deg\mathcal{O}_C(1) = 4 = 2 \cdot 3 - 2$'dir.
3. $0 = \chi(\mathcal{E}) = \deg\mathcal{E} + 2(1 - g)$'dir, dolayısıyla $\deg\mathcal{E} = 2(g - 1)$'dir.
:::

::: answer chk:rrcv-embedding

1. Derece $5 = 2g + 1$'dir ve o zaman $C \subset \mathbb{P}^3$'tür. Derece $4$ iken hiçbir doğru demeti çok bol değildir (@exr:rrcv-genus-two).
2. $x$ fonksiyonunun yalnızca bir kutbu vardır: $O$'daki çift katlı kutup. Demek ki $\infty$'un üstündeki biricik nokta $O$'dur, dallanma indeksi $2$'dir ve derece $2$'dir.
3. Evet, @prop:rrcv-genus-zero önermesinin 2. maddesi gereğince, çünkü $\mathcal{O}_C(P)$'nin derecesi $3$ tek sayısıdır.
:::

::: answer chk:rrcv-singular

1. Bir düzlem kuintiği için $p_a = 6$'dır. Beş noktanın her birinde $\delta = 1$'dir, dolayısıyla $6 = g - 1 + 1 + 5$ ve $g = 1$'dir.
2. $p_a = -2 + 1 + n = n - 1$'dir. Her bileşen üzerinde $\omega^\circ$'nin kesitleri, $n$ noktada basit kutupları olan formlardır. Demek ki derece $n - 2$'dir ve $2n - 4$ toplamı $2p_a - 2$'dir.
3. $\mathcal{O}_C \to \pi_\ast\mathcal{O}_{\widetilde{C}}$ dönüşümü yalnızca indirgenmiş $C$ için birebirdir. Çekirdeği, nilpotent fonksiyonların demetidir.
:::

::: answer chk:rrcv-hurwitz

1. Bütün $d_P$'ler $e_P - 1 \leq 1$'dir. Demek ki $2g - 2 = -4 + \#\{P : e_P = 2\}$'dir ve $2g + 2$ dal noktası vardır.
2. Bir tane: $\infty$ noktası. Orada $d_P = (2 - 1)(5 + 1) = 6$'dır ve $2 \cdot 2 - 2 = -4 + 6$'dır.
3. $2 = 2\deg f + \deg R$ ve $\deg R \geq 0$'dır. Demek ki $\deg f = 1$'dir.
:::

::: answer chk:rrcv-canonical

1. Clifford teoremi gereğince $h^0(D) - 1 \leq 2$'dir. Demek ki değerler $1$, $2$ ve $3$'tür. $h^0(D) = 3$ için eşitlik geçerlidir ve dereceler nedeniyle $D \neq 0$ ve $D \not\sim K$'dir. Demek ki eğri hipereliptiktir.
2. Yalnızca ikincisi. Düzlem kuintiği üzerinde $\Omega_C \cong \mathcal{O}_C(2)$'dir, $\mathcal{O}_C(1)$ değildir. Tipi $(3, 3)$ olan bir eğri, bir kuadriğin bir kübikle kesişimidir. Tipi $(2, 4)$ olan bir eğrinin $\mathbb{P}^1$'e derecesi $2$ olan bir izdüşümü vardır ve cinsi $3$'tür, dolayısıyla hipereliptiktir.
3. $dx/y$ ve $x\,dx/y$ formları $H^0(\Omega_C)$'nin bir tabanıdır. Oranları $x$'tir, dolayısıyla $\varphi_K$, derecesi $2$ olan $x : C \to \mathbb{P}^1$ morfizmasıdır.
:::

::: answer chk:rrcv-bundles

1. $\mathcal{E}^\vee \otimes \mathcal{E}$'nin determinantı aşikârdır; ya da $\deg\mathcal{E}^\vee = -\deg\mathcal{E}$ ile @thm:rrcv-degree teoreminin 3. maddesini kullanın. Demek ki derece $0$ ve $\chi = r^2(1 - g)$'dir.
2. $H^1(\mathcal{O}_E(P)) = 0$ olduğundan, burgulanmış diziler $h^0(\mathcal{F}_2(P)) = 1 + 1 = 2$'yi ve $h^0(\mathcal{F}_2(-P)) = 0$'ı verir.
3. Burulmasızdan serbeste geçen adım. Bir düğümün maksimal ideali burulmasızdır ve iki üretece ihtiyacı vardır.
:::

## Alıştırmalar

::: solution exr:rrcv-degree-two

1. $P$'de $y^2 = -2$'dir, dolayısıyla $\kappa(P) = \mathbb{Q}(\sqrt{-2})$ ve $\deg P = 2$'dir. $3P - 2O$'nun derecesi $6 - 2 = 4$'tür.
2. Burada $g = 1$'dir. Demek ki $h^0(0) = 1$'dir ve @cor:rrcv-vanishing gereğince $n \geq 1$ için $h^0(nP) = 2n$'dir. $P$'nin ideali $(x, y^2 + 2)$'dir ve $y^2 + 2 = x^3$'tür. Demek ki $x$'in $P$'de basit bir sıfırı vardır. $O$'da çift katlı bir kutbu vardır ve başka sıfırı yoktur, dolayısıyla $\operatorname{div} x = P - 2O$'dur. Dolayısıyla $1, 1/x$, $L(P)$'nin bir tabanıdır.
3. $h^0(O) = 1$ ve $h^0(P) = 2$'dir. Bir fonksiyonun morfizmasının derecesi, kutuplarının böleninin derecesidir. $1/x$ için bu $\deg P = 2$'dir. Yalnızca, derecesi $1$ olan bir noktadaki basit bir kutup bir izomorfizma verir.
:::

::: solution exr:rrcv-forms

1. Derece $n(2g - 2)$'dir, dolayısıyla $\chi = n(2g - 2) + 1 - g = (2n - 1)(g - 1)$'dir.
2. $n < 0$ için derece negatiftir ve $h^0 = 0$'dır. $n = 0$ için $1$, $n = 1$ için $g$'dir. $n \geq 2$ için derece $2g - 2$'den büyüktür, dolayısıyla $h^0 = (2n - 1)(g - 1)$'dir.
3. Burada $g = 3$ ve $\Omega_C = \mathcal{O}_C(1)$'dir. Formül $6, 10, 14$'ü verir. Üç değişkenli, dereceleri $2, 3, 4$ olan $6$, $10$ ve $15$ tek terimli vardır. $4$. derecede bir form $C$ üzerinde sıfırdır: denklem.
:::

::: solution exr:rrcv-genus-one-gap

1. $h^0(0) = 1$'dir ve @cor:rrcv-vanishing gereğince $n \geq 1$ için $h^0(nP) = n$'dir. Demek ki $h^0(P) = h^0(0)$'dır ve $n = 2$'den başlayarak her adım $1$ ekler.
2. $h^0(P + Q) = 2$ ve $h^0(P) = h^0(Q) = 1$'dir. Demek ki $L(P + Q)$'da sabit olmayan bir fonksiyon ne $L(P)$'de ne $L(Q)$'dadır ve iki noktada da basit kutupları vardır. $f$ böyle bir fonksiyon ise $1, f$, $L(P + Q)$'nun bir tabanıdır.
:::

::: solution exr:rrcv-delta

1. $n = 2m$ olsun. O zaman $y^2 - x^{2m} = (y - x^m)(y + x^m)$'dir. Normalleştirme, koordinatı $x$ olan iki doğrudan oluşur ve $a, b \in k[x]$ ile $a + by$ fonksiyonu $(a + bx^m, a - bx^m)$ ikilisi olur. $2$ tersinir olduğundan bunlar, farkları $x^m$'ye bölünen bütün ikililerdir. Demek ki $\delta_Q = m$'dir.

   $n = 2m + 1$ olsun. Normalleştirme $x = t^2$, $y = t^{2m+1}$'dir. $k[x, y]$ halkasının tabanı, $t$'nin, üssü çift olan ya da en az $2m + 1$ olan kuvvetleridir. $1, 3, \dots, 2m - 1$ üsleri eksiktir, dolayısıyla $\delta_Q = m$'dir.

   Demek ki $\delta_Q$, $n = 2, \dots, 6$ için $1, 1, 2, 2, 3$'tür ve genel olarak $\lfloor n/2 \rfloor$'dir.
2. @prop:rrcv-singular-genus gereğince $3 = g + \lfloor n/2 \rfloor$'dir. Demek ki $g = 3 - \lfloor n/2 \rfloor$'dir. $g \geq 0$ olduğundan $n \leq 7$'dir.
:::

::: solution exr:rrcv-char-two

1. $X$ üzerindeki düzenli fonksiyonların $k$ üzerindeki tabanı $x^i, x^iy$'dir. @eq:rrcv-as-orders gereğince $P$'deki kutup mertebeleri $2i$ ve $m + 2i$'dir ve bu sayıların hepsi farklıdır. Demek ki boşluklar $1, 3, \dots, m - 2$ tek sayılarıdır. Büyük $n$ için bu, $h^0(nP) = n + 1 - (m - 1)/2$'yi verir ve @cor:rrcv-vanishing gereğince bu sayı $n + 1 - g$'dir.
2. $x$ morfizması $X$ üzerinde étaledir, dolayısıyla $dx$'in orada sıfırı ve kutbu yoktur. Demek ki $\operatorname{div}(dx) = (2g - 2)P = (m - 3)P$'dir. $h\,dx$ formu ancak ve ancak $h$, $X$ üzerinde düzenli ve $P$'deki kutbunun mertebesi en çok $m - 3$ ise düzenlidir. Demek ki $0 \leq i \leq (m - 3)/2 = g - 1$ olan $x^i\,dx$'ler bir tabandır.
:::

::: solution exr:rrcv-genus-two

1. Formül $h^0(\mathcal{L}) = d - 1 + h^0(\Omega_C \otimes \mathcal{L}^\vee)$'dir.
   - $d < 0$ için $0$'dır; $d = 0$ için $\mathcal{L} \cong \mathcal{O}_C$ ise $1$, değilse $0$'dır.
   - $d = 1$ için, bir $P$ noktasıyla $\mathcal{L} \cong \mathcal{O}_C(P)$ ise $1$, değilse $0$'dır. $C \not\cong \mathbb{P}^1$ olduğundan $2$ değildir.
   - $d = 2$ için $\mathcal{L} \cong \Omega_C$ ise $2$, değilse $1$'dir.
   - $d \geq 3$ için $d - 1$'dir.
2. $d \leq 0$ için yalnızca $\mathcal{O}_C$. $d = 1$ için hiçbiri, $d = 2$ için yalnızca $\Omega_C$ (@thm:rrcv-canonical), çünkü derecesi pozitif olan bir demetin bir kesitinin bir sıfırı vardır. $d = 3$ için bütün $P$'lerde $h^0(\mathcal{L}(-P)) = 1$ gerekir (@lem:rrcv-test). Demek ki $\mathcal{L}$ ancak ve ancak bütün $P$'ler için $\mathcal{L} \not\cong \Omega_C(P)$ ise kesitleriyle üretilir. $d \geq 4$ için, @thm:rrcv-embedding gereğince, hepsi üretilir.
3. Tam olarak $d \geq 5$ olanlar. Bunlar için @thm:rrcv-embedding teoremini kullanın. $d \leq 3$ için $h^0(\mathcal{L}) \leq 2$'dir ve $\mathbb{P}^1$'e bir kapalı daldırma $g = 0$'ı verirdi. $d = 4$ olsun. $\mathcal{L} \otimes \Omega_C^\vee$ demetinin derecesi $2$'dir, dolayısıyla 1. madde gereğince sıfırdan farklı bir kesiti vardır ve bir $P, Q$ için $\mathcal{O}_C(P + Q)$'dur. O zaman $\mathcal{L}(-P - Q) \cong \Omega_C$ için $h^0 = 2$'dir ve bu, $h^0(\mathcal{L}) - 2 = 1$ değildir. @lem:rrcv-test gereğince $\mathcal{L}$ çok bol değildir.
:::

::: solution exr:rrcv-not-plane

1. Derecesi $d$ olan pürüzsüz bir düzlem eğrisinin cinsi $(d - 1)(d - 2)/2$'dir (@eq:sfin-plane-genus). Bu sayılar $d \leq 4$ için $0, 0, 1, 3$'tür ve artarlar. $2$ sayısı ortaya çıkmaz.
2. $C \subset \mathbb{P}^N$ bir tam kesişim olsun. $N = 1$ ise $C = \mathbb{P}^1$ ve $g = 0$'dır. $N \geq 2$ ise @eq:sdua-complete-intersection gereğince bir $m \in \mathbb{Z}$ için $\Omega_C \cong \mathcal{O}_C(m)$'dir. $\Omega_C$'nin derecesi $2 > 0$'dır, dolayısıyla $m \geq 1$'dir. O zaman $\Omega_C$ çok boldur. Bu, @exr:rrcv-genus-two alıştırmasının 3. maddesiyle çelişir.
:::

::: solution exr:rrcv-cusp

1. Burada $\mathcal{O}_{C, P} = k + t^2\widetilde{\mathcal{O}}_P$'dir. @eq:rrcv-rosenlicht gereğince bir $\omega$ formu ancak ve ancak $\operatorname{Res}(\omega) = 0$ ve bütün $b \in \widetilde{\mathcal{O}}_P$'ler için $\operatorname{Res}(bt^2\omega) = 0$ ise saptadır. İkinci koşul, kutbun mertebesinin en çok $2$ olduğunu söyler. Demek ki sap, $c \in k$ ve $b \in \widetilde{\mathcal{O}}_P$ ile $(c + t^2b)\,dt/t^2$ formlarından oluşur. Bu $\mathcal{O}_{C, P} \cdot dt/t^2$'dir.
2. $t$ ve $t^2$'nin sınıfları $\widetilde{\mathcal{O}}_P/\mathcal{O}_{C, P}$'nin bir tabanıdır, dolayısıyla $\delta_P = 2$'dir. Önceki gibi, $\omega^\circ_C$'nin sapı, kutbunun mertebesi en çok $3$ olan ve rezidüsü $0$ olan formlardan oluşur. Bu şudur:
$$ \omega^\circ_{C, P} = k\,\frac{dt}{t^3} + k\,\frac{dt}{t^2} + \widetilde{\mathcal{O}}_P\,dt . $$
   Maksimal ideal $t^3\widetilde{\mathcal{O}}_P$'dir ve $\omega^\circ_{C, P}$ ile çarpımı $\widetilde{\mathcal{O}}_P\,dt$'dir. Demek ki bölüm uzayının boyutu $2$'dir. @thm:jrad-nakayama gereğince iki üreteç gerekir ve $C$, $P$'de Gorenstein değildir.
:::

::: solution exr:rrcv-two-lines

1. @eq:rrcv-picard dizisini kullanın. Global tersinir elemanlar $C$ üzerinde $k^\times$, $\widetilde{C}$ üzerinde $(k^\times)^2$'dir. Her düğüm için birinci nokta birinci bileşenin üzerinde olsun. $\widetilde{C}$'nin tersinir elemanlarından $(k^\times)^n$'ye giden dönüşüm $(a, b) \mapsto (a/b, \dots, a/b)$'dir ve koçekirdeği $(k^\times)^{n-1}$'e izomorftur. $\operatorname{Pic}\widetilde{C} = \mathbb{Z}^2$ grubu serbesttir. Demek ki $\operatorname{Pic} C \cong (k^\times)^{n-1} \times \mathbb{Z}^2$'dir.
2. $s \neq 0$ bir kesit olsun. Her bileşen üzerinde $\mathcal{L}$ aşikârdır, dolayısıyla $s$ orada ya $0$'dır ya da sıfırı yoktur. Bileşenler kesişir, dolayısıyla $s$'nin $C$ üzerinde sıfırı yoktur. Demek ki $s$, $\mathcal{L}$'nin bir tabanıdır ve $\mathcal{L} \cong \mathcal{O}_C$'dir. $C$ indirgenmiş ve bağlantılı olduğundan $h^0(\mathcal{O}_C) = 1$'dir.
3. İki bileşen üzerinde, düğümler ikisinde de $0$ ve $\infty$'da olacak biçimde $t$ ve $u$ koordinatlarını seçin. $dt/t$ ve $-du/u$ formlarının rezidüleri $0$'da $1, -1$, $\infty$'da $-1, 1$'dir. Demek ki @prop:rrcv-nodal-dualizing gereğince $\omega^\circ_C$'nin bir global kesitini oluştururlar. Bu, iki düğümde bir tabandır. Formların sıfırı olmadığından öteki bütün noktalarda da bir tabandır. Demek ki $\omega^\circ_C \cong \mathcal{O}_C$'dir.
:::

::: solution exr:rrcv-frobenius

1. $\Omega_{K/k}$ uzayının boyutu $1$'dir (@prop:smo-fields). $dx \neq 0$ olan bir $x \in K$ seçin. O zaman $\Omega_{K/k(x)} = 0$'dır, dolayısıyla aynı önerme gereğince $K/k(x)$ sonlu ve ayrılabilirdir. $a \mapsto a^p$ dönüşümü bir $K \to K^p$ izomorfizmasıdır. $k$ mükemmel olduğundan $k(x)$'i $k(x^p)$'ye götürür. Demek ki $[K^p : k(x^p)] = [K : k(x)]$'tir. O zaman
$$ [K : K^p]\,[K^p : k(x^p)] = [K : k(x)]\,[k(x) : k(x^p)] = [K : k(x)] \cdot p $$
   eşitliği iddiayı verir.
2. $\mathcal{O}_D$'nin bir yerel kesiti, $a \in K$ ile $b = a^p$'dir. $\Omega_{K/k}$'de $db = pa^{p-1}da = 0$'dır. $\Omega_C$ demeti, $\Omega_{K/k}$ sabit demetinin bir alt demetidir. Demek ki $F^\ast\Omega_D \to \Omega_C$, $0$'dır ve @thm:smo-sequences gereğince $\Omega_{C/D} \cong \Omega_C$'dir.
3. $K \to K^p$ izomorfizması $k$'yi $k$'nin üzerine, $K$'nin $k$'yi içeren ayrık değerleme halkalarını da $K^p$'ninkilere gönderir. Demek ki $k$'nin bir otomorfizması üzerinde bir $D \to C$ şema izomorfizması verir. Dolayısıyla $h^1(\mathcal{O}_D) = h^1(\mathcal{O}_C)$'dir. Formül $\deg R = -(p - 1)(2g - 2)$ derdi. $g \geq 2$ için bu negatiftir ve bu olanaksızdır. $g = 1$ için sayılar $R = 0$'a, $g = 0$ için ise $2(p - 1)$ derecesine izin verir. Ama @eq:rrcv-hurwitz-sequence dizisi hiçbir cinste tam değildir.
:::

::: solution exr:rrcv-cone

@prop:rrcv-low-genus gereğince bir $G$ kübik yüzeyi için $C = Q \cap G$'dir.

1. $Q$'nun denkleminin $v$'de doğrusal terimi yoktur. Demek ki $v \in G$ ise $Q \cap G$'nin $v$'deki teğet uzayının boyutu en az $2$'dir. Ama $C$, boyutu $1$ olan pürüzsüz bir şemadır.
2. *Böyle bölenler doğruların üzerindedir.* $D$, derecesi $3$ ve $h^0(D) = 2$ olan bir efektif bölen olsun. @eq:rrcv-canonical-span gereğince $h^0(K - D) = 2$'dir, dolayısıyla $D$ bir $\ell$ doğrusunun üzerindedir. Kuadrik, $\ell$'nin uzunluğu $3$ olan bir alt şemasını içerir, dolayısıyla $\ell$'yi içerir. $v$'den izdüşüm $Q$'yu, hiçbir doğru içermeyen koniğe gönderir. Demek ki $\ell$, $v$'den geçer.

   *Böyle her doğru bir bölen verir.* $\ell \subset Q$, $v$'den geçen bir doğru olsun. Derecesi $6$ olan indirgenemez $C$ eğrisi $\ell$'yi içermez. Demek ki $C \cap \ell = G \cap \ell$, $C$ üzerinde derecesi $3$ olan bir $D$ bölenidir. İki bağımsız doğrusal form onun üzerinde sıfırdır, dolayısıyla $h^0(D) = h^0(K - D) \geq 2$'dir ve Clifford teoremi gereğince $h^0(D) = 2$'dir.

   *İki doğru.* $\ell \neq \ell'$, bölenleri $D$ ve $D'$ olan böyle iki doğru olsun. 1. madde gereğince bölenlerin ortak noktası yoktur. $\ell$ ve $\ell'$'den geçen düzlem $C$ üzerinde, ikisini de içeren, derecesi $6$ olan bir bölen keser. Demek ki $K \sim D + D'$'dür. Şimdi $D_1$ ve $D_2$ bu bölenlerin herhangi ikisi olsun ve üçüncü bir doğru üzerinde $D'$ seçin. O zaman $D_1 \sim K - D' \sim D_2$'dir. Demek ki hepsi denktir ve $K \sim 2D$'dir.
3. $x_0 = x_2 = 0$ ise $x_1 = 0$ ve $x_3 = 0$'dır. Demek ki $x_0 = 1$ ve $x_2 = 1$ haritaları yeter ve bunlar aynı görünür. Birincisinde $x_2 = x_1^2$'dir ve eğri, $x_3^3 = 1 + x_1^6$ düzlem eğrisidir. $3x_3^2$ ve $6x_1^5$ türevlerinin ikisi de yalnızca $x_1 = x_3 = 0$ için $0$'dır ve bu, eğrinin bir noktası değildir. Demek ki şema, tipi $(2, 3)$ olan pürüzsüz bir tam kesişimdir. @prop:rrcv-low-genus gereğince cinsi $4$ olan bir kanonik eğridir. $x_0x_2 = x_1^2$ kuadriği, tepe noktası $(0 : 0 : 0 : 1)$ olan bir konidir.
:::

::: solution exr:rrcv-degree-five

1. @cor:rrcv-vanishing gereğince $h^0(\mathcal{O}_C(2)) = 10 - 1 = 9$'dur. İkinci dereceden $10$ tek terimli vardır, dolayısıyla ikinci dereceden bir $F \neq 0$ formu $C$ üzerinde sıfırdır. Daldırma, demetin bütün kesitlerine ait olduğundan sıfırdan farklı hiçbir doğrusal form $C$ üzerinde sıfır olmaz. Demek ki $F$ indirgenemezdir. $F'$, $F$'nin bir katı olmayan ikinci bir form ise $V_+(F, F')$, $C$'yi içeren, derecesi $4$ olan bir tam kesişimdir. @thm:rrcv-degree teoreminin 2. maddesi gereğince $5 \leq 4$'tür; bu yanlıştır.
2. $h^0(\mathcal{O}_C(3)) = 15 - 1 = 14$'tür ve $20$ kübik tek terimli vardır. Demek ki $C$ üzerinde sıfır olan kübik formların boyutu en az $6$'dır. $F$'nin katlarının boyutu $4$'tür.
3. $Y = \mathbb{P}^1 \times \mathbb{P}^1$ ve $X$ bu eğri olsun. $0 \to \mathcal{O}_Y(-2, -3) \to \mathcal{O}_Y \to \mathcal{O}_X \to 0$ dizisini ve @thm:cech-kunneth teoremini kullanın. $\mathcal{O}_Y(-2, -3)$ demetinin yalnızca $H^2$'si sıfırdan farklıdır ve boyutu $1 \cdot 2$'dir. Demek ki $h^0(\mathcal{O}_X) = 1$ ve $h^1(\mathcal{O}_X) = 2$'dir. Eğri bağlantılıdır ve cinsi $2$'dir. $\mathcal{O}_Y(-1, -2)$ demetinin bütün kohomolojisi sıfırdır, dolayısıyla $\chi(\mathcal{O}_X(1, 1)) = \chi(\mathcal{O}_Y(1, 1)) = 4$'tür. Derece $4 - \chi(\mathcal{O}_X) = 4 + 1 = 5$'tir.
:::

::: solution exr:rrcv-hermitian

1. $\mathbb{F}_3$ üzerinde $y \mapsto y^3 + y = 2y$ dönüşümü birebir örtendir. Demek ki her $x$ bir $y$ verir ve $N_1 = 3 + 1 = 4$'tür. Kısım 6.6'daki sayım gereğince $N_2 = 28$'dir. $y \mapsto y^3 + y$ dönüşümü toplamsaldır. $y \neq 0$ çekirdeğinde ise $y^2 = -1$'dir. Ama $4$ modülünde $27 \equiv 3$ olduğundan $-1$, $\mathbb{F}_{27}$'de bir kare değildir. Demek ki dönüşüm birebir örtendir ve $N_3 = 27 + 1 = 28$'dir.
2. `examples/G14/curves` içindeki program $\mathbb{F}_{3^n}$'yi, derecesi $n$ olan indirgenemez bir polinom modülünde polinomlarla gösterir. $4, 28, 28, 28$'i verir. Demek ki eğrinin $\mathbb{F}_{81}$ üzerinde, $\mathbb{F}_9$ üzerindekilerden başka noktası yoktur. Cismin elemanlarının sayısı dokuz kat olduğu hâlde durum böyledir.
:::

::: solution exr:rrcv-line-covers

1. $B = k[x, y]/(y^p - y - h)$ halkası $k[x]$ üzerinde rankı $p$ olan bir serbest modüldür ve denklemin $y$'ye göre türevi $-1$'dir. Demek ki $x$ sonlu ve étaledir, derecesi $p$'dir. $h = u^p - u$ ise $y^p - y - h = \prod_{i \in \mathbb{F}_p}(y - u - i)$'dir ve $X_h$, $p$ doğrunun ayrık birleşimidir.

   Tersine, $X_h$ bağlantılı olmasın. O zaman bir bileşeni $\mathbb{A}^1$ üzerinde sonlu ve étaledir ve $r$ derecesi $0 < r < p$'yi sağlar. Demek ki $T^p - T - h$ polinomunun $k(x)$ üzerinde derecesi $r$ olan monik bir çarpanı vardır. $y_0$, çarpanın daha büyük bir cisimdeki bir kökü ise bütün kökler $i \in \mathbb{F}_p$ ile $y_0 + i$ biçimindedir. Çarpanın $r$ kökünün toplamı $j \in \mathbb{F}_p$ ile $ry_0 + j$'dir ve $k(x)$'tedir. $k$'de $r \neq 0$ olduğundan $y_0 \in k(x)$ elde ederiz. Bu eleman $k[x]$ üzerinde tamdır, dolayısıyla $u = y_0$ bir polinomdur ve $h = u^p - u$'dur.
2. $u \in k[x]$ için $y \mapsto y - u$ dönüşümü $h_1 = h - u^p + u$ ile $X_h \cong X_{h_1}$'i verir. $h$'nin baş terimi $i \geq 1$ ile $ax^{pi}$ ise $u = a^{1/p}x^i$ alın. Bu, dereceyi küçültür. $h$ bir $c \neq 0$ sabiti ise $u^p - u = c$'nin bir $u \in k$ çözümünü alın ve $0$ elde edin. Sonlu sayıda adımdan sonra derece $p$ ile aralarında asaldır ya da polinom $0$'dır.
3. @ex:rrcv-artin-schreier örneğindeki hesap yalnızca polinomun derecesini kullanır. $\infty$'un üstünde, $\operatorname{ord}_P(x) = -p$ ve $\operatorname{ord}_P(y) = -m$ olan bir $P$ noktası vardır. Şimdi $-dy = h'(x)\,dx$'tir ve $k$'de $m \neq 0$ olduğundan $h'$'nün derecesi $m - 1$'dir. Demek ki yine $g = (p - 1)(m - 1)/2$'dir. Özel olarak $X_h$ bağlantılıdır.

   $k$ üzerinde bir $X_h \cong X_{h_1}$ izomorfizması pürüzsüz projektif eğrilere genişler, dolayısıyla cinsler aynıdır. Farklı $m$'ler için cinsler farklıdır ve sonsuz sayıda $m$, $p$ ile aralarında asaldır.
:::

::: solution exr:rrcv-wild-line

1. $f$'nin vahşi dallanması olmadığını varsayalım. O zaman bütün $P$'ler için $d_P = e_P - 1$'dir. $d_P > 0$ olan bütün $P$'ler bir noktanın üstündedir, dolayısıyla @eq:rrcv-fibre gereğince $\sum_P d_P \leq n - 1$'dir. Hurwitz formülü $-2 \leq -2n + n - 1$'i verir, dolayısıyla $n \leq 1$'dir. Bu yanlıştır. Vahşi dallanma yalnızca $p > 0$ için vardır.
2. $df = -dy$'dir, dolayısıyla $f$, $\mathbb{A}^1$ üzerinde étaledir ve $\infty$ biricik dal noktasıdır. Orada $e = p$'dir. $s = 1/y$ olsun. O zaman
$$ d(1/f) = -\frac{df}{f^2} = \frac{dy}{f^2} = -\frac{ds}{s^2f^2} , $$
   ve $s = 0$'daki mertebe $2p - 2$'dir. Demek ki $d_P = 2(p - 1)$ ve $-2 = -2p + 2(p - 1)$'dir.
3. Burada $f$, $y$'ye göre derecesi $n$ olan bir polinomdur. $\mathbb{A}^1$ üzerinde dallanması yoktur, dolayısıyla $f'$'nün sıfırı yoktur. Demek ki $f' = a$ bir sabittir ve $a \neq 0$'dır. $f - ay$'nin türevi $0$'dır, dolayısıyla bu polinom yalnızca $y^p$'nin kuvvetlerini içerir. $n \geq 2$ olduğundan $f$'nin derecesi $n = p\deg b$'dir. 2. maddedeki gibi $d(1/f) = a\,ds/(s^2f^2)$'nin mertebesi $2n - 2$'dir.
:::

::: solution exr:rrcv-pencil

1. @eq:rrcv-divisor-form gereğince $h^0((g + 1)P) \geq (g + 1) + 1 - g = 2$'dir. Demek ki sabit olmayan ve biricik kutbu $P$'de olan, mertebesi bir $m \leq g + 1$ olan bir $f$ fonksiyonu vardır. $\mathbb{P}^1$'e bir morfizma olarak $f^\ast(\infty) = mP$'yi sağlar. Demek ki derecesi $m$'dir.
2. $D$, $g - 2$ noktanın bir toplamı olsun. Her nokta $h^0$'ı en çok $1$ düşürür, dolayısıyla $h^0(K - D) \geq g - (g - 2) = 2$'dir. $K - D$'nin derecesi $2g - 2 - (g - 2) = g$'dir. $E \sim K - D$ efektif ve $f \in L(E)$ sabit olmayan bir fonksiyon olsun. $f$'nin kutuplarının böleni en çok $E$'dir, dolayısıyla $\deg f \leq g$'dir.
3. Cins $3$'tür, dolayısıyla derecesi en çok $3$ olan bir morfizma vardır. @prop:rrcv-low-genus gereğince $C$ bir kanonik eğridir, dolayısıyla hipereliptik değildir ve derece $2$ olanaksızdır. Derece $1$, $C \cong \mathbb{P}^1$'i verirdi. Demek ki en küçük derece $3$'tür. Bir örnek, $C$'nin bir noktasından izdüşümdür.
:::

::: solution exr:rrcv-weierstrass

1. @eq:rrcv-divisor-form gereğince
$$ h^0(nP) - h^0((n - 1)P) = 1 - \bigl(h^0(K - (n - 1)P) - h^0(K - nP)\bigr) . $$
   Demek ki $n$ ancak ve ancak $H^0(\Omega_C(-nP))$, $H^0(\Omega_C(-(n - 1)P))$'den küçük ise bir boşluktur. Bu, bir formun mertebesi tam olarak $n - 1$ olan bir sıfırı bulunduğunu söyler. $H^0(\Omega_C(-nP))$ uzayları $g$ boyutuyla başlar ve $0$ ile biter; her adım en çok $1$'dir. Demek ki $g$ tane boşluk vardır ve hepsi en çok $2g - 1$'dir.
2. $h_1, \dots, h_g$ fonksiyonları için, $t$'ye göre türevlerle, $W_t(h) = \det(h_i^{(j-1)})$ olsun. İki kurala ihtiyacımız vardır.
   - Bir $\varphi$ fonksiyonu için $W_t(\varphi h_1, \dots, \varphi h_g) = \varphi^gW_t(h)$'dir. Çünkü çarpım kuralı gereğince $(\varphi h_i)^{(j-1)}$ sütunu, $\varphi h_i^{(j-1)}$ artı kendisinden önceki sütunların bir birleşimidir. Bu birleşimin katsayıları $i$'ye bağlı değildir.
   - $u$, $du \neq 0$ olan başka bir fonksiyon ve $\rho = dt/du$ olsun. O zaman $dh/du = \rho\,dh/dt$'dir. Demek ki $u$'ya göre $j$. mertebeden türev, $\rho^jh^{(j)}$ artı $t$'ye göre daha düşük mertebeden türevlerin bir birleşimidir. Dolayısıyla $W_u(h) = \rho^{0 + 1 + \dots + (g-1)}W_t(h) = \rho^{g(g-1)/2}W_t(h)$'dir.

   $N = g(g + 1)/2$ olsun. $\omega_i = f_i\,dt = f_i\rho\,du$'dur. Demek ki $u$ için Wronskiyen
$$ W_u(\rho f_1, \dots, \rho f_g) = \rho^{g + g(g-1)/2}\,W_t(f) = \rho^NW_t(f) , $$
   eşitliğini sağlar ve $W_u(\rho f)(du)^N = W_t(f)(dt)^N$'dir. Şimdi $P$ bir nokta olsun ve $t$ olarak onun maksimal idealinin bir üretecini alın. O zaman $dt$, $\Omega_{C, P}$'nin bir tabanıdır. Demek ki $f_i$'ler $P$'de düzenlidir ve düzenli fonksiyonların $t$'ye göre türevleri düzenlidir. Demek ki $W$, $P$'de düzenlidir. Bu bütün $P$'ler için geçerlidir ve $W(dt)^N$, $\Omega_C^{\otimes N}$'nin bir kesitidir.
3. $t$, 2. maddenin sonundaki gibi olsun. $H^0(C, \Omega_C)$'nin başka bir tabanı $W$'yi sıfırdan farklı bir sabitle çarpar. 1. madde gereğince $f_i$'nin $P$'deki mertebesi $a_i = n_i - 1$ olacak biçimde bir taban vardır ve $f_i = t^{a_i} + \cdots$ olduğunu varsayabiliriz. $f_i^{(j-1)}$ türevi $a_i(a_i - 1)\cdots(a_i - j + 2)\,t^{a_i - j + 1}$ ile başlar. Demek ki $W$ şudur:
$$ \det\bigl(a_i(a_i - 1) \cdots (a_i - j + 2)\bigr) \cdot t^{\sum a_i - g(g-1)/2} + \text{şunun daha yüksek kuvvetleri: } t . $$
   Sütun işlemleri determinantı $a_1, \dots, a_g$'nin Vandermonde determinantına dönüştürür. Bu $\prod_{i < l}(a_l - a_i)$'dir. $a_i$'ler farklı olduğundan karakteristik $0$ iken bu $0$ değildir. Demek ki $W \neq 0$'dır ve $P$'deki mertebesi $\sum_i (n_i - 1) - \sum_i (i - 1) = w(P)$'dir. $\Omega_C^{\otimes N}$'nin derecesi $N(2g - 2) = g(g + 1)(g - 1) = g^3 - g$'dir ve bu $\sum_P w(P)$'dir. $n_i \geq i$'dir, dolayısıyla $w(P) \geq 0$'dır ve $w(P) = 0$ yalnızca $1, \dots, g$ boşlukları için geçerlidir.
4. $\psi : C \to \mathbb{P}^1$'in derecesi $2$ olsun. Hurwitz formülü gereğince $e_P = 2$ olan $2g + 2$ tane $P$ noktası vardır. Böyle bir nokta için $2P$ bir liftir, dolayısıyla $P$'de çift katlı bir kutbu olan ve başka kutbu olmayan bir fonksiyon vardır. Kuvvetleri, hiçbir çift sayının boşluk olmadığını gösterir. $g$ boşluğun hepsi en çok $2g - 1$'dir, dolayısıyla bunlar $1, 3, \dots, 2g - 1$'dir. Ağırlık $\sum_i (2i - 1 - i) = g(g - 1)/2$'dir. Bu ağırlıkların toplamı $(2g + 2)g(g - 1)/2 = g^3 - g$'dir. Demek ki başka Weierstrass noktası yoktur.
:::

::: solution exr:rrcv-atiyah

Sonuç, Atiyah'ın, $E$ üzerinde bütün ranklarda ve derecelerdeki vektör demetleri sınıflandırmasının bir parçasıdır. Biswas ve Schaffhauser onu $k = \mathbb{C}$ için hatırlatır [@biswasschaffhauser2016, Kısım 3.1]. Aşağıdaki adımlar bizimdir. $\Omega_E$'nin derecesi $0$ olduğundan ve sıfırdan farklı bir kesiti bulunduğundan $\Omega_E \cong \mathcal{O}_E$ olduğuna dikkat edin.

1. $\mathcal{L}$, @prop:rrcv-filtration önermesindeki gibi, alt demetin doygunlaştırması olsun. Alt demet $\mathcal{L}$'ye çekirdeksiz gider, dolayısıyla $a = \deg\mathcal{L}$ pozitiftir (@cor:rrcv-sections). $\mathcal{M} = \mathcal{E}/\mathcal{L}$ bölüm demeti, derecesi $-a$ olan bir tersinir demettir. Genişlemenin sınıfı $H^1(E, \mathcal{L} \otimes \mathcal{M}^\vee)$'dedir. Derece $2a > 0$ olduğundan bu grup $0$'dır. Demek ki dizi parçalanır.
2. $\mathcal{E}(P)$'nin derecesi $2$'dir, dolayısıyla $h^0(\mathcal{E}(P)) \geq \chi(\mathcal{E}(P)) = 2$'dir. $s_1, s_2$ bağımsız kesitler olsun. Değerlerinin her $Q$ noktasındaki lifte bağımsız olduğunu varsayalım. O zaman @thm:jrad-nakayama gereğince $\mathcal{O}_E^2 \to \mathcal{E}(P)$ bir izomorfizmadır. Dereceler $0$ ve $2$ olduğundan bu yanlıştır. Demek ki bir $Q$'da, iki kesitin bir $s \neq 0$ birleşiminin değeri $0$'dır. Bu, $\mathcal{E}(P - Q)$'nun sıfırdan farklı bir kesitidir. Bu da birebir bir $\mathcal{O}_E(Q - P) \to \mathcal{E}$ dönüşümüdür ve $\deg(Q - P) = 0$'dır.
3. $\mathcal{L}$, 2. maddedeki alt demetin doygunlaştırması olsun. Derecesi en az $0$'dır ve 1. madde gereğince pozitif değildir. Demek ki $\mathcal{L}$ ve $\mathcal{M} = \mathcal{E}/\mathcal{L}$'nin derecesi $0$'dır. Dizi parçalanmaz, dolayısıyla $H^1(E, \mathcal{L} \otimes \mathcal{M}^\vee) \neq 0$'dır. Riemann-Roch teoremi gereğince $\mathcal{L}^\vee \otimes \mathcal{M}$'nin sıfırdan farklı bir kesiti vardır ve @cor:rrcv-sections gereğince bu demet aşikârdır. Demek ki $\mathcal{M} \cong \mathcal{L}$'dir ve $\mathcal{E} \otimes \mathcal{L}^\vee$, $\mathcal{O}_E$'nin $\mathcal{O}_E$ ile parçalanmayan bir genişlemesidir. @prop:rrcv-elliptic-extension gereğince $\mathcal{F}_2$'dir.

   Aynı önerme gereğince $\mathcal{F}_2 \otimes \mathcal{L}$'de derecesi $0$ olan biricik tersinir alt demet $\mathcal{L}$'ye izomorftur. Demek ki $\mathcal{E}$, $\mathcal{L}$'yi belirler.
4. $\deg\mathcal{L} = a \geq 0$ ve $\deg\mathcal{M} = -a$ ile $\mathcal{E} \cong \mathcal{L} \oplus \mathcal{M}$ olsun. Bir $\mathcal{N}$ tersinir demetinden $\mathcal{L}$'ye sıfırdan farklı bir dönüşüm yalnızca $\deg\mathcal{N} \leq a$ için, $\deg\mathcal{N} = a$ iken de yalnızca $\mathcal{N} \cong \mathcal{L}$ ise vardır. Aynısı $\mathcal{M}$ ve $-a$ için de geçerlidir. Demek ki $a$, bir tersinir alt demetin en büyük derecesidir. $a > 0$ için, derecesi $a$ olan alt demetler $\mathcal{L}$'ye izomorftur ve $\mathcal{M} \cong \det\mathcal{E} \otimes \mathcal{L}^\vee$'dir. $a = 0$ için, derecesi $0$ olan alt demetler $\mathcal{L}$'ye ya da $\mathcal{M}$'ye izomorftur ve ikisi de ortaya çıkar. Yalnızca bir sınıf ortaya çıkıyorsa $\mathcal{L} \cong \mathcal{M}$'dir.

   Tam liste şudur:

   - $\deg\mathcal{L} = a > 0$ ve $\deg\mathcal{M} = -a$ olan $\mathcal{L} \oplus \mathcal{M}$;
   - $\operatorname{Pic}^0(E)$'deki iki sınıfın her sırasız ikilisi için $\mathcal{L} \oplus \mathcal{M}$;
   - $\operatorname{Pic}^0(E)$'deki her sınıf için $\mathcal{F}_2 \otimes \mathcal{L}$.

   Son satırdaki hiçbir demet iki tersinir demetin bir toplamı değildir. @prop:rrcv-genus-one gereğince $\operatorname{Pic}^0(E)$'deki sınıflar $E$'nin noktalarıdır.
:::

::: solution exr:rrcv-lean

Kâğıt üzerinde: cebirsel kapalı bir cisim üzerinde $f$, bir sabit çarpı $\deg f$ tane $x - a$ çarpanının çarpımıdır. Demek ki köklerin katlılıklarının toplamı $\deg f$'dir ve sonsuzdaki mertebe onu götürür. $f = 0$ için Lean, kök bulunmadığı ve derecenin $0$ olduğu anlaşmalarını kullanır ve ifade yine doğrudur. İspatta $a$'nın katlılığı, $a$'nın, köklerin çoklu kümesinde kaç kez geçtiğidir.

```lean
import Mathlib.FieldTheory.IsAlgClosed.Basic

open Polynomial

theorem degree_principal_divisor {k : Type*} [Field k] [IsAlgClosed k] [DecidableEq k]
    (f : k[X]) :
    ∑ a ∈ f.roots.toFinset, (f.rootMultiplicity a : ℤ) - f.natDegree = 0 := by
  have h : ∑ a ∈ f.roots.toFinset, f.rootMultiplicity a = f.natDegree := by
    simp_rw [← count_roots]
    rw [Multiset.toFinset_sum_count_eq, IsAlgClosed.card_roots_eq_natDegree]
  rw [← h, Nat.cast_sum, sub_self]
```
:::
