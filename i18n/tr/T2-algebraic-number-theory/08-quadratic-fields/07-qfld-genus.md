---
title: "Cins teorisi"
source: content/T2-algebraic-number-theory/08-quadratic-fields/07-qfld-genus.md
source_hash: "2339ca26"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir form sınıfı birçok değer alır ve bir denklik bunların hepsini göremez. Bu kısım, sınıfın bir denkliğin görebildiği parçasını bulur. İlk araç konikler üzerine bir teoremdir. T1'de ifade edilmiş, orada yalnızca tek bir yönü ispatlanmıştı.

## Legendre teoremi

::: theorem thm:qfld-legendre (Legendre koşulları yeterlidir) {lean="none: the theorem of Legendre on ternary quadratic equations needs a lattice argument of Minkowski with many congruences, which Mathlib does not have"}
$a$, $b$, $c$ sıfırdan farklı, karesiz, ikişer ikişer aralarında asal ve hepsinin işareti aynı olmayan tam sayılar olsun. $-bc$'nin $\lvert a \rvert$ modülünde, $-ca$'nın $\lvert b \rvert$ modülünde ve $-ab$'nin $\lvert c \rvert$ modülünde bir kare olduğunu varsayın. O zaman $ax^2 + by^2 + cz^2 = 0$'ın tam sayılarda, hepsi birden sıfır olmayan bir çözümü vardır.
:::

Koşulların gerekliliği @thm:dio-legendre teoreminin bir parçasıdır.

::: proof
Katsayıları permüte edersek ya da bütün işaretleri değiştirirsek koşullar değişmez. Bu yüzden $a > 0$ ve $b, c < 0$ olsun. $f = ax^2 + by^2 + cz^2$ olsun.

*Özel bir durum.* $b = c = -1$ ise $-1$, $a$ modülünde bir karedir. Demek ki hiçbir $q \equiv 3 \pmod 4$ asalı $a$'yı bölmez ve @thm:sqs-two-squares gereğince $a = y^2 + z^2$'dir. Çözüm $(1, y, z)$'dir. Bundan sonra $bc \neq 1$'dir.

*Doğrusal formlar.* $p$, $a$'yı bölen bir asal ve $k^2 \equiv -bc \pmod p$ olsun. O zaman şu geçerlidir:
$$ bf \equiv (by)^2 + bcz^2 \equiv (by - kz)(by + kz) \pmod p , $$
ve $b$, $p$ modülünde tersinirdir. Demek ki tam sayı katsayılı öyle bir $L_p(x, y, z)$ doğrusal formu vardır ki $p \mid L_p(x, y, z)$ olduğunda $p \mid f(x, y, z)$ olur. Aynı biçimde $b$'yi ya da $c$'yi bölen asallar için $L_p$ buluruz. $abc$ sayısı karesizdir. Demek ki bütün $p \mid abc$ için $p \mid L_p(x, y, z)$ ise $abc \mid f(x, y, z)$ olur.

*Kutu.* Şu koşulları sağlayan tam sayı noktalarını ele alın:
$$ 0 \leq x \leq \sqrt{bc}, \qquad 0 \leq y \leq \sqrt{\lvert ca \rvert}, \qquad 0 \leq z \leq \sqrt{\lvert ab \rvert} . $$
Bunların sayısı $\sqrt{bc}\sqrt{\lvert ca \rvert}\sqrt{\lvert ab \rvert} = abc$'den büyüktür. $L_p$ değerlerinin, bütün $p \mid abc$ için $p$ modülündeki kalanlarının yalnızca $\prod p = abc$ olanağı vardır. Demek ki iki farklı noktanın kalanları aynıdır. Bunların $(x, y, z) \neq 0$ farkı $abc \mid f(x, y, z)$'yi ve şunları sağlar:
$$ x^2 \leq bc, \qquad y^2 \leq \lvert ca \rvert, \qquad z^2 \leq \lvert ab \rvert . $$

*Büyüklük.* $bc > 1$ sayısı karesizdir, dolayısıyla $x^2 < bc$ ve $f \leq ax^2 < abc$ olur. Öbür yandan $f \geq by^2 + cz^2 \geq -2abc$'dir. Eşitlik için $y^2 = \lvert ca \rvert$ ve $z^2 = \lvert ab \rvert$ gerekirdi. Bu sayılar karesizdir, dolayısıyla $a = 1$ ve $b = c = -1$ olurdu, bunu ise dışarıda bıraktık. Demek ki $f = 0$ ya da $f = -abc$'dir. Birinci durumda işimiz bitmiştir. İkinci durumda şu özdeşliği kullanırız:
$$ a(xz + by)^2 + b(yz - ax)^2 + c(z^2 + ab)^2 = (z^2 + ab)(f + abc) . $$ {#eq:qfld-legendre-identity}
Sağ taraf $0$'dır. $z^2 + ab \neq 0$ ise bu bir çözümdür. $z^2 = -ab$ ise karesiz $-ab$ sayısı $1$'dir, dolayısıyla $a = 1$ ve $b = -1$'dir ve $(1, 1, 0)$ bir çözümdür.
:::

## Bir sınıfın karakterleri

$d = d_1 \cdots d_t$, asal diskriminantlarıyla birlikte bir temel diskriminant olsun. Bir sonraki lemma denkliklerin nedenidir.

::: lemma lem:qfld-norm-character (Elemanların normları) {lean="none: the lemma is stated through prime discriminants, which Mathlib does not have"}
$\gamma \in \mathcal{O}_K$'nin normu, $d$ ile aralarında asal olan bir $n > 0$ sayısı olsun. O zaman bütün $i$'ler için $\chi_{d_i}(n) = 1$'dir.
:::

::: proof
$4n = x^2 - dy^2$'dir. Tek sayı olan bir $q$ asalı için $d_i = q^*$ ise $4n \equiv x^2 \pmod q$'dur, dolayısıyla $\left(\frac nq\right) = 1$ olur. $d = 4m$ olsun. O zaman $n = x^2 - my^2$ tek sayıdır. $m \equiv 3 \pmod 4$ ise $d_i = -4$'tür ve $x$, $y$'den biri çift sayıdır, dolayısıyla $n \equiv 1 \pmod 4$ olur. $m$ çift sayıysa $x$ tek sayıdır. $y$ çift sayıysa $n \equiv 1 \pmod 8$ elde ederiz. $y$ tek sayıysa $n \equiv 1 - m \pmod 8$ elde ederiz. $d_i = 8$ ise $m/2 \equiv 1 \pmod 4$ ve $1 - m \equiv -1$'dir ve $\chi_8(-1 + 8k) = 1$'dir. $d_i = -8$ ise $m/2 \equiv -1 \pmod 4$ ve $1 - m \equiv 3$'tür ve $\chi_{-8}(3) = 1$'dir.
:::

Diskriminantı $d$ olan her $f$ formunun, $d$ ile aralarında asal olan pozitif bir değeri vardır. Gerçekten, her $p \mid d$ asalı için $f(1, 0) = a$, $f(0, 1) = c$ ve $f(1, 1) = a + b + c$'den biri $p$ ile aralarında asaldır, çünkü $f$ ilkeldir. Çin kalan teoremi gereğince $f(x, y)$'nin $d$ ile aralarında asal olduğu bir $(x, y)$ vardır. $x$ ve $y$'ye $d$'nin katlarını ekleyebilir ve böylece $f(x, y) > 0$ yapabiliriz, çünkü $f > 0$ olan vektörler her büyüklükten disk içerir.

$C$ bir dar sınıf olsun ve $n$, $C$'nin formunun böyle bir değeri olsun. Şunu tanımlarız:
$$ \psi_i(C) = \chi_{d_i}(n), \qquad i = 1, \dots, t . $$ {#eq:qfld-genus-characters}
@lem:qfld-values gereğince $n$ değerleri, $\mathcal{O}_K$'nin $C$'deki ideallerinin normlarıdır. $\mathfrak{a}$ ve $\mathfrak{b}$ böyle iki idealse $\operatorname{N}(\gamma) = \operatorname{N}\mathfrak{a}\operatorname{N}\mathfrak{b} > 0$ ile $\mathfrak{a}\mathfrak{b}' = (\gamma)$ olur. Demek ki lemma gereğince $\chi_{d_i}(\operatorname{N}\mathfrak{a}) = \chi_{d_i}(\operatorname{N}\mathfrak{b})$'dir ve $\psi_i$ iyi tanımlıdır. $\operatorname{Cl}^+(K)$'den $\{1, -1\}$'e giden bir homomorfizmadır. Bütün $\psi_i(C)$'lerin çarpımı $\chi_d(\operatorname{N}\mathfrak{a})$'dır. Bu $1$'dir, çünkü $\operatorname{N}\mathfrak{a}$, parçalanan $p$ asallarının ve atıl olan asalların karelerinin bir çarpımıdır.

::: definition def:qfld-genus (Cins) {lean="none: the genus characters act on the classes of binary quadratic forms, which Mathlib does not have"}
Diskriminantı $d$ olan iki form sınıfı, bütün $\psi_i$'lerin bunlar üzerindeki değerleri aynıysa aynı cinstedir. Bir **formun cinsi** (genus of a form), sınıfıyla aynı cinste olan sınıfların kümesidir. Esas formun cinsine, yani bütün $i$'ler için $\psi_i(C) = 1$ olan sınıfların grubuna **esas cins** (principal genus) denir. $C^2 = 1$ olan bir $C$ dar sınıfına **belirsiz sınıf** (ambiguous class) denir.
:::

::: theorem thm:qfld-genus (Cinsler üzerine Gauss teoremi) {lean="none: the proof uses the genus characters of forms and the theorem of Legendre, and Mathlib has neither"}
$d$ bir temel diskriminant olsun ve $t$, $d$'yi bölen asalların sayısı olsun.

1. Esas cins, $\operatorname{Cl}^+(K)$'deki $C^2$ karelerinin grubudur.
2. Tam olarak $2^{t-1}$ belirsiz sınıf vardır.
3. Tam olarak $2^{t-1}$ cins vardır ve bunların her birinin $h^+(d)/2^{t-1}$ sınıfı vardır. Çarpımı $1$ olan bütün $(\psi_1, \dots, \psi_t)$ işaret vektörleri ortaya çıkar.
:::

::: proof
*1. madde.* Bir kare her $\psi_i$'nin çekirdeğindedir. Tersine, bütün $i$'ler için $\psi_i(C) = 1$ olsun. $\mathcal{O}_K$'nin $C$'de olan ve $n = \operatorname{N}\mathfrak{a}$ normu $d$ ile aralarında asal olan bir $\mathfrak{a}$ idealini alın ve $n_0$ karesiz olmak üzere $n = n_0s^2$ yazın. $m$ karesiz olmak üzere $K = \mathbb{Q}(\sqrt m)$ olsun. @thm:qfld-legendre teoremini şu denkleme uygularız:
$$ X^2 - mY^2 - n_0Z^2 = 0 . $$
Katsayılar karesizdir, ikişer ikişer aralarında asaldır ve hepsinin işareti aynı değildir. $n_0$'ın $\lvert m \rvert$ modülünde bir kare olması gerekir. Tek sayı olan bir $q \mid m$ asalı için bu, $\chi_{q^*}(n) = 1$'dir, $2$ modülünde her şey bir karedir ve Çin kalan teoremi asalları birleştirir. Ayrıca $m$'nin $n_0$ modülünde bir kare olması gerekir. Bir $p \mid n_0$ asalı $\operatorname{N}\mathfrak{a}$'yı üssü tek sayı olan bir kuvvetle böler, dolayısıyla atıl değildir. $d$'yi bölmez, dolayısıyla parçalanır ve $m$, $p$ modülünde bir karedir.

Demek ki bir çözüm vardır. Onda $Z \neq 0$'dır, çünkü $m$ bir kare değildir. O zaman $\gamma = s(X + Y\sqrt m)/Z$'nin normu $n$'dir ve $\mathfrak{b} = \gamma^{-1}\mathfrak{a}$, $C$'de normu $1$ olan bir idealdir. Çarpanlara ayrılışında atıl ve dallanan asalların üssü $0$'dır ve parçalanan her asal için $\mathfrak{p}$ ve $\mathfrak{p}'$'nün üslerinin toplamı $0$'dır. Demek ki bir $\mathfrak{c}$ ideali için $\mathfrak{b} = \mathfrak{c}/\mathfrak{c}'$ olur. $\mathfrak{c}'$'nün sınıfı $\mathfrak{c}$'nin sınıfının tersidir. Buradan $C = ([\mathfrak{c}]^+)^2$ çıkar.

*2. madde.* $d = -3$ ve $d = -4$ için $t = 1$ ve $h(d) = 1$'dir, bu yüzden $d \neq -3, -4$ olsun. $\mathfrak{r}_1, \dots, \mathfrak{r}_t$, $\mathfrak{r}_i^2 = (p_i)$ olmak üzere dallanan asallar olsun. Bunların sınıfları belirsizdir. Demek ki şu homomorfizma vardır:
$$ (\mathbb{Z}/2)^t \to \{\text{belirsiz sınıflar}\}, \qquad (e_1, \dots, e_t) \mapsto [\mathfrak{r}_1^{e_1} \cdots \mathfrak{r}_t^{e_t}]^+ . $$ {#eq:qfld-ambiguous}
Bunun örten olduğunu ve çekirdeğinin mertebesinin $2$ olduğunu gösteririz.

$C = [\mathfrak{a}]^+$ belirsiz olsun. $\mathfrak{a}'$, $C^{-1} = C$'de olduğundan $\operatorname{N}(\lambda) > 0$ ile $\mathfrak{a}' = \lambda\mathfrak{a}$'dır ve normlar $\operatorname{N}(\lambda) = 1$ verir. $\lambda \neq -1$ ise $\mu = 1 + \lambda$, $\lambda = -1$ ise $\mu = \sqrt d$ koyun. $\lambda\lambda' = 1$'den $\mu = \lambda\mu'$ elde ederiz. Demek ki $(\mu\mathfrak{a})' = \mu'\lambda\mathfrak{a} = \mu\mathfrak{a}$ olur. $\operatorname{N}(\mu) < 0$ ise $\mu$'nün yerine $\sqrt d\,\mu$'yü koyarız. Bu, normun işaretini değiştirir ve ideal yine kendisinin eşleniğidir. Demek ki $C$, bir $\mathfrak{b} = \mathfrak{b}'$ ideali içerir. Çarpanlara ayrılışında $\mathfrak{p}$ ve $\mathfrak{p}'$'nün üsleri eşittir. Buradan bir $r > 0$ rasyonel sayısı ve $e_i \in \{0, 1\}$ ile $\mathfrak{b} = r\,\mathfrak{r}_1^{e_1} \cdots \mathfrak{r}_t^{e_t}$ olur ve $C$ görüntüdedir.

Çekirdek için, $\operatorname{N}(\beta) > 0$ ile $\mathfrak{r}_1^{e_1} \cdots \mathfrak{r}_t^{e_t} = (\beta)$ olsun. O zaman $(\beta') = (\beta)$'dır, dolayısıyla normu $1$ olan bir $u$ birimi ile $\beta' = u\beta$ olur. $\beta$'yı normu $1$ olan bir $v$ birimiyle çarpabiliriz ve o zaman $u$, $v'/v = v^{-2}$ ile çarpılır. $d < 0$ için $u = \pm 1$'dir. $d > 0$ için $u\beta^2 = \operatorname{N}(\beta) > 0$'dır, dolayısıyla $u$, $\eta$'nın bir kuvvetidir ve $u = 1$'e ya da $u = \eta$'ya ulaşabiliriz. Demek ki $u$ için iki durum vardır. $\beta$ ve $\beta_1$ aynı $u$'ya aitse $\beta/\beta_1$ kendisinin eşleniğidir, dolayısıyla rasyoneldir. Farklı dallanan asalların iki çarpımı birbirinden rasyonel bir çarpanla ayrılamaz, dolayısıyla $\beta$ ve $\beta_1$ aynı $(e_i)$ vektörünü verir. Buradan çekirdeğin en çok iki elemanı vardır.

$0$'dan başka ikinci bir elemanı vardır. $d < 0$ için $\beta = \sqrt d$, $d > 0$ için ise $\beta = 1 + \eta'$ olsun; bunun için $\beta' = \eta\beta$ ve $\operatorname{N}(\beta) = 2 + \eta + \eta' > 0$'dır. Her iki durumda da $(\beta) = (\beta')$'dür, dolayısıyla yukarıdaki gibi $(\beta) = r\,\mathfrak{r}_1^{e_1} \cdots \mathfrak{r}_t^{e_t}$ olur ve $(e_i)$ çekirdektedir. Bütün $e_i$'ler $0$ olsaydı, bir $v$ birimi ile $\beta = rv$ olurdu; $\operatorname{N}(\beta) > 0$ olduğundan bu birimin normu $1$'dir ve $\beta'/\beta = v^{-2}$ olurdu. Ama $\beta'/\beta$, $-1$ ya da $\eta$'dır ve hiçbiri $K$'de normu $1$ olan bir birimin karesi değildir.

*3. madde.* Sonlu bir değişmeli grupta $C^2 = 1$ olan elemanların sayısı kareler grubunun indeksidir, çünkü ikisi de $C \mapsto C^2$ dönüşümüne aittir. Demek ki 1. ve 2. maddeler gereğince esas cinsin indeksi $2^{t-1}$'dir. Cinsler onun yan sınıflarıdır. Bunların, çarpımı $1$ olan farklı işaret vektörleri vardır ve böyle $2^{t-1}$ vektör vardır.
:::

## Bir cinsteki asallar

::: corollary cor:qfld-genus-primes (Bir denkliğin belirlediği şey) {lean="none: the proof uses the theorem of Gauss on genera, which Mathlib does not have"}
$p$, $d$'yi bölmeyen bir asal olsun. $\chi_d(p) = -1$ ise diskriminantı $d$ olan hiçbir form $p$ değerini almaz. $\chi_d(p) = 1$ ise $p$, tam olarak bir cinsin bir formunun değeridir. Bu, bütün $i$'ler için $\psi_i = \chi_{d_i}(p)$ olan cinstir.
:::

::: proof
$p$ atıl ise normu $p$ olan ideal yoktur. $p$ parçalanıyorsa $p = \operatorname{N}\mathfrak{p}$'dir ve @lem:qfld-values, $p$ değerini alan bir form verir. Böyle her form için tanım gereğince $\psi_i(C) = \chi_{d_i}(p)$'dir.
:::

::: corollary cor:qfld-five ($x^2 + 5y^2$ biçimindeki asallar) {lean="none: the proof uses the theorem of Gauss on genera, which Mathlib does not have"}
$p$, $20$'yi bölmeyen bir asal olsun. O zaman $p = x^2 + 5y^2$'nin ancak ve ancak $p \equiv 1$ ya da $9 \pmod{20}$ ise bir çözümü vardır ve $p = 2x^2 + 2xy + 3y^2$'nin ancak ve ancak $p \equiv 3$ ya da $7 \pmod{20}$ ise bir çözümü vardır.
:::

::: proof
Burada $-20 = 5 \cdot (-4)$'tür, dolayısıyla $t = 2$'dir ve iki cins vardır. $h(-20) = 2$ olduğundan her cinsin tek bir sınıfı vardır. Esas cins, $\chi_5(p) = \chi_{-4}(p) = 1$ olan, yani $p \equiv \pm 1 \pmod 5$ ve $p \equiv 1 \pmod 4$ olan asalları alır. Öteki cins, $\chi_5(p) = \chi_{-4}(p) = -1$ olan, yani $p \equiv \pm 2 \pmod 5$ ve $p \equiv 3 \pmod 4$ olan asalları alır.
:::

Aynısı, her cinsin tek bir sınıfı olduğu her durumda işler. $d = -84$ için $t = 3$'tür, dolayısıyla dört cins vardır ve $h(-84) = 4$'tür. Demek ki @ex:qfld-group-84 örneğinin dört formunun her birinin $84$ modülünde kendi kalanları vardır. $d = 12$ için iki cins, $x^2 - 3y^2$ ve $3y^2 - x^2$'nin sınıflarıdır. Birinci form $p \equiv 1 \pmod{12}$ asallarını, ikinci form $p \equiv 11 \pmod{12}$ asallarını alır.

::: example ex:qfld-genus-56 (İkişer sınıflı iki cins)
$d = -56 = (-7) \cdot 8$ olsun. Grup, $[3, 2, 5]$'in $C$ sınıfının ürettiği, mertebesi $4$ olan bir devirli gruptur. Kareler $1$ ve $C^2$'dir. Demek ki esas cins $[1, 0, 14]$ ve $[2, 0, 7]$'den, öteki cins ise $[3, 2, 5]$ ve $[3, -2, 5]$'ten oluşur. $3$ değeri, olması gerektiği gibi, $\psi_1(C) = \left(\frac 37\right) = -1$ ve $\psi_2(C) = \chi_8(3) = -1$ verir. @fig:qfld-genus grubu gösterir.
:::

::: figure fig:qfld-genus {fig=t2-qfld-genus width=0.9}
$d = -56$ için sınıf grubu, iki cinsinde. Her cinsin altında, formlarının aldığı asalların $56$ modülündeki kalanları vardır. Bir ok, $[3, 2, 5]$'in sınıfıyla çarpmadır.
:::

::: check chk:qfld-genus
1. $d = -104$ için ve $d = -420$ için kaç cins vardır? $d = -104$ için her cinsin kaç sınıfı vardır?
2. $84$'ü bölmeyen $p = x^2 + 21y^2$ asallarının $84$ modülündeki kalanları hangileridir?
3. $3x^2 + 5y^2 = 7z^2$ ve $5x^2 + 7y^2 = 3z^2$'nin sıfırdan farklı çözümleri olup olmadığına @thm:qfld-legendre ile karar verin.
:::
