---
title: "Çözümler"
source: content/A7-commutative-algebra/11-regular-local-rings/solutions.md
source_hash: "35241c89"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:rlr-opening
1. İkisi de. $u = x - 4$ ve $v = y - 8$ ile $(8 + v)^2 = (4 + u)^3$ denklemi $v(16 + v) = u(48 + 12u + u^2)$ olur. $16$ ve $48$, $\mathbb{Q}$ içinde $0$ olmadığından iki parantez de noktada tersinirdir. Demek ki $u$, $v$'den her biri öbürünün bir katıdır.
2. İki. $xy = 0$ denkleminin doğrusal terimi yoktur, dolayısıyla $\mathfrak{m}^2$ modülünde $x$ ile $y$ arasında hiçbir bağıntı vermez.
3. $x - 1$ elemanı. Karakteristik $3$ iken denklem $v(2 + v) = u^3$'tür ve $2 + v$ tersinirdir. Demek ki $v = y - 1$, $u$'nun bir katıdır. Hatta $v \in \mathfrak{m}^2$'dir, dolayısıyla $v$, $\mathfrak{m}$'yi üretmez.
:::

::: answer chk:rlr-cotangent
1. $p$'nin sınıfı $\mathbb{F}_p$ üzerinde bir tabandır. $p(p + 1) = p + p^2$ olduğundan sınıfının koordinatı $1$'dir.
2. $1$'dir. Doğrusal kısımlar $x$ ve $0$'dır, dolayısıyla $r = 1$ ve $\operatorname{edim} = 2 - 1$ olur. Halka, $x = -y^2$ olmak üzere $k[y]/(y^3)$'tür.
3. Cisimler. $\mathfrak{m} = \mathfrak{m}^2$ ise, $\mathfrak{m}$ sonlu üreteçli olduğundan Nakayama lemması gereğince $\mathfrak{m} = 0$ olur.
:::

::: answer chk:rlr-regular
1. $\mathbb{Z}/p^2$ değildir: boyutu $0$'dır ve $(p)$ maksimal ideali $0$ değildir. $\mathbb{Z}/p$ bir cisimdir, dolayısıyla düzenlidir.
2. $x^2 - 2$ ve $y - x$ polinomları. Bunlara göre bölüm halkası $\mathbb{Q}[x]/(x^2 - 2) \cong \mathbb{Q}(\sqrt 2)$'dir.
3. Her $n \ge 1$ için. $k[x, y]/(y - x^n)$ halkası $k[x]$'tir ve $(x)$'teki yerelleştirmesi bir DVR'dir.
:::

::: answer chk:rlr-domain
1. $x \notin \mathfrak{m}^2$ koşulu $\operatorname{edim} B = d - 1$ verir. $x \notin \mathfrak{p}$ koşulu iki kez kullanılır. $\dim A/\mathfrak{p} = d$ olan $\mathfrak{p}$ asalları için $\dim B = d - 1$ verir. Sonda, $xb \in \mathfrak{p}$'den $b \in \mathfrak{p}$ verir.
2. Nilpotent olan $x$ elemanı her asalın içindedir. Demek ki boyut $k[y]_{(y)}$'ninkidir ve bu $1$'dir. Denklemlerin doğrusal kısmı yoktur, dolayısıyla $\operatorname{edim} A = 2$'dir. Doğrusal kısımlar gereğince $x$'in sınıfı $0$ değildir ve $x^2 = 0$'dır. Demek ki $A$ bir tamlık bölgesi değildir.
3. Hayır. $(xz, yz)$ ideali $(z) \cap (x, y)$'dir, dolayısıyla orijinden geçen iki minimal asal vardır. Halka bir tamlık bölgesi değildir.
:::

::: answer chk:rlr-graded
1. $\binom{2 + 2}{2} = 6$'dır; bu, üç değişkenli, derecesi $2$ olan tek terimlilerin sayısıdır.
2. $c \ne 0$ için. O zaman en düşük dereceli form $x$'in bir katıdır ve dereceli halka $k[x, y]/(x) \cong k[y]$'dir. $c = 0$ için en düşük dereceli form $y^2$'dir ve $k[x, y]/(y^2)$ bir tamlık bölgesi değildir.
3. Hayır. Boyutu $1$ olan düzenli bir yerel halka için bu sayılar $1$'dir.
:::

::: answer chk:rlr-parameters
1. İlk ikisi. $2 \ne 0$ olduğundan $x + y$ ve $x - y$ sınıfları bağımsızdır. $x + y^2$'nin sınıfı $x$'inkidir. $xy$'nin sınıfı $0$'dır, dolayısıyla üçüncü çift koşulu sağlamaz.
2. $p$ ve $x$ elemanları düzenli bir parametre sistemi oluşturur. $x^2 - p$'nin sınıfı $-\bar p \ne 0$'dır, dolayısıyla birinci halka her $p$ için düzenlidir. $x^2 - p^2$ elemanı sıfırdan farklıdır ve $\mathfrak{m}^2$ içindedir, dolayısıyla ikinci halka hiçbir $p$ için düzenli değildir.
3. $0 \subset (p) \subset (p, x)$; bölüm halkaları $\mathbb{Z}[x]_{(p, x)}$, $\mathbb{F}_p[x]_{(x)}$ ve $\mathbb{F}_p$'dir.
:::

::: answer chk:rlr-jacobian
1. Yalnızca orijin. Karakteristik $2$ iken satır $J = (y, x, 0)$'dır. $x = y = 0$ için sıfırdır ve o zaman $z = 0$ olur.
2. $J = (2x, 2y)$'dir. Karakteristik $2$ iken her yerde $0$'dır. Orada $x^2 + y^2 - 1 = (x + y + 1)^2$'dir, dolayısıyla bu polinom $I(X) = (x + y + 1)$'i üretmez. Teorem $I(X)$'in üreteçlerini ister.
3. $0$, $1$ ve $2$ rankları, çünkü rank en çok $n - d = 2$'dir. $3$ değeri olanaksızdır. $I(X) = (xz - y^2, x^3 - yz, z^2 - x^2y)$ olan $\{(t^3, t^4, t^5)\}$ eğrisi için rank orijinde $0$, öteki noktalarda $2$'dir.
:::

::: answer chk:rlr-regular-rings
1. $\mathbb{Z}/6 \cong \mathbb{F}_2 \times \mathbb{F}_3$ düzenlidir, çünkü yerelleştirmeleri $\mathbb{F}_2$ ve $\mathbb{F}_3$ cisimleridir. $\mathbb{Z}/4$, cisim olmayan, boyutu $0$ olan bir yerel halkadır. $(2)$'deki yerelleştirmesi kendisidir ve düzenli değildir.
2. İkinci durum. $\mathfrak{q}$'nun $\mathbb{F}_p[x]$ içindeki görüntüsü $(x^2 + 1) \ne 0$'dır. Yerelleştirme düzenlidir ve boyutu $2$'dir.
3. O zaman $B = A/(x)$ bölüm halkası bir DVR'dir, dolayısıyla $\mathfrak{p}$'nin $B$ içindeki görüntüsü esas idealdir.
:::

## Alıştırmalar

::: solution exr:rlr-cusp
Burada $A$, $k[x, y]/(y^2 - x^3)$'ün $(x, y)$'deki yerelleştirmesidir. $A$'nın $\mathfrak{m}^2 = (x^2, xy, y^2)$'ye göre bölüm halkası $k[x, y]/(x^2, xy, y^2, y^2 - x^3)$'tür. Son üreteç $(x^2, y^2)$ içindedir, dolayısıyla hiçbir şeyi değiştirmez. Bölüm halkasının tabanı $1, x, y$'dir. Maksimal ideali olan $\mathfrak{m}/\mathfrak{m}^2$'nin tabanı $x, y$'dir, dolayısıyla $\operatorname{edim} A = 2$ olur.

$y^2 - x^3$ polinomu indirgenemezdir: $y$'ye göre derecesi $2$ olan monik bir polinomdur ve $x^3$, $k(x)$ içinde bir kare değildir. Demek ki $A$ bir tamlık bölgesidir ve $0 \subset \mathfrak{m}$, uzunluğu $1$ olan bir zincirdir. Krull'un yükseklik teoremi gereğince $\mathfrak{m}$'nin $k[x, y]$ içindeki yüksekliği en çok $2$'dir. $A$ içinde uzunluğu $2$ olan bir zincir, $k[x, y]_{(x, y)}$ içinde, $0$'da başlayıp $(y^2 - x^3)$ ile süren, uzunluğu $3$ olan bir asallar zinciri verirdi. Demek ki $\dim A = 1$ olur.
:::

::: solution exr:rlr-dvr-examples
İki halka da yerel esas ideal bölgesidir ve cisim değildir. $\mathbb{Z}_{(p)}$'nin maksimal ideali $(p)$, $k[[x]]$'inki $(x)$'tir. Sıfırdan farklı idealler maksimal idealin kuvvetleridir, dolayısıyla asallar $0$ ve $\mathfrak{m}$'dir ve boyut $1$'dir. Maksimal idealin tek bir üreteci vardır ve kendisi $0$ değildir, dolayısıyla $\operatorname{edim} = 1$ de olur.

Düzenli bir parametre sistemi, $\mathfrak{m}$'yi üreten tek bir elemandır; örneğin $\mathbb{Z}_{(p)}$ içinde $p$ ve, $p + 1$ tersinir olmak üzere, $p(p + 1)$. $k[[x]]$ içinde $x$ ve $x + x^2 = x(1 + x)$'i alın.
:::

::: solution exr:rlr-cone-vertex
Orijinde $xz - y^2$'nin doğrusal kısmı $0$'dır. Demek ki @lem:rlr-linear gereğince $r = 0$ ve $\operatorname{edim} = 3$ olur. Boyut $2$'dir, çünkü $xz - y^2$, boyutu $3$ olan $k[x, y, z]_{(x, y, z)}$ tamlık bölgesinin sıfırdan farklı bir elemanıdır (@prop:hsam-hypersurface).

$(1, 1, 1)$'de $x = 1 + u$, $y = 1 + v$ ve $z = 1 + w$ koyun. O zaman şu elde edilir:
$$ xz - y^2 = u + w - 2v + uw - v^2 . $$
$u - 2v + w$ doğrusal kısmı hiçbir karakteristikte $0$ değildir. Demek ki $\operatorname{edim} = 3 - 1 = 2$ olur. Boyut yine $2$'dir ve halka düzenlidir.
:::

::: solution exr:rlr-table
$\mathbb{Z}/8$ için maksimal ideal $(2)$'dir ve biricik asal odur. Demek ki $\dim = 0$ olur. $(2)/(4)$ uzayının iki elemanı vardır ve $\operatorname{edim} = 1$'dir. Halka düzenli değildir.

$(0, 0)$'da eksenler için $\operatorname{edim} = 2$'dir, çünkü $xy$'nin doğrusal kısmı yoktur. Yerel halkanın asalları $(x)$, $(y)$ ve $(x, y)$'dir, dolayısıyla $\dim = 1$ olur. Düzenli değildir. $(1, 0)$'da $x$ elemanı tersinirdir, dolayısıyla $xy = 0$, $y = 0$ verir. Yerel halka $k[x]_{(x - 1)}$'dir; bu, $\dim = \operatorname{edim} = 1$ olan bir DVR'dir. Düzenlidir.

Orijinde $k[x, y]/(x^2, xy)$ için doğrusal kısımlar $0$'dır ve $\operatorname{edim} = 2$'dir. $x$ elemanı nilpotenttir, dolayısıyla asallar $k[y]_{(y)}$'nin asallarıdır ve $\dim = 1$ olur. Düzenli değildir.
:::

::: solution exr:rlr-polynomial-local
1. $K_1 = \mathbb{Q}[x]/(x^2 - 2)$ cismi $\mathbb{Q}(\sqrt 2)$'dir, dolayısıyla $h_1 = x^2 - 2$ olur. $y^2 - 3$ polinomu $\mathbb{Q}(\sqrt 2)$ üzerinde indirgenemezdir: $a, b \in \mathbb{Q}$ olmak üzere $(a + b\sqrt 2)^2 = 3$ ise $ab = 0$ olur ve $a^2 = 3$ ya da $2b^2 = 3$'tür; bunlar $\mathbb{Q}$ içinde olanaksızdır. Demek ki $h_2 = y^2 - 3$ ve $K_2 = \mathbb{Q}(\sqrt 2, \sqrt 3)$ olur. $\sqrt 6 = \sqrt 2\sqrt 3$, $K_2$ içinde olduğundan $\mathfrak{n}$'nin $K_2[z]$ içindeki görüntüsü $(z - \sqrt 6)$'dır. Bu, $h_3 = z - xy$'ye kaldırılır ve $K_3 = K_2$ olur. Demek ki $\mathfrak{n} = (x^2 - 2, y^2 - 3, z - xy)$'dir.
2. $P_i$'nin $\mathfrak{n}_{i-1}P_i$'ye göre bölüm halkası $K_{i-1}[x_i]$'dir ve bunun $K_i$ üzerine dönüşümünün çekirdeği $\mathfrak{n}_i$'nin görüntüsüdür. Bu dönüşüm, polinomların, $x_i$'nin $\alpha_i$ sınıfındaki değerlendirmesidir. Çekirdeği $0$ değildir, çünkü $K_{i-1}[x_i]$'nin bir maksimal idealidir ve bu halka bir cisim değildir. Tanım gereğince monik üreteç, $\alpha_i$'nin $K_{i-1}$ üzerindeki minimal polinomudur.
3. Demek ki $K_i = K_{i-1}(\alpha_i)$'nin $K_{i-1}$ üzerindeki derecesi bu minimal polinomun derecesidir. $k = K_0 \subseteq K_1 \subseteq \dots \subseteq K_n = P/\mathfrak{n}$ kulesinde dereceler çarpılır. 1. maddede çarpım $2 \cdot 2 \cdot 1 = 4$'tür.
:::

::: solution exr:rlr-dimension-one
1. $a \ne 0$ olsun. @thm:acmp-krull-intersection gereğince $\bigcap_n (\pi^n) = 0$'dır. Demek ki $a \in (\pi^r)$ olan en büyük bir $r$ vardır. $a = u\pi^r$ yazın. $u \in \mathfrak{m}$ ise $a \in (\pi^{r+1})$ olur; bu yanlıştır. Demek ki $u$ tersinirdir.
2. 1\. madde gereğince sıfırdan farklı bir $I$ ideali, elemanlarında ortaya çıkan en küçük $r$ için $\pi^r$ ile üretilir. Demek ki idealler $0 \le r \le n$ için $(\pi^r)$'dir. Bunlar birbirinden farklıdır: $r < n$ olmak üzere $(\pi^r) = (\pi^{r+1})$ ise $\pi^r = c\pi^{r+1}$ ve $\pi^r(1 - c\pi) = 0$ olur. İkinci çarpan tersinirdir, dolayısıyla $\pi^r = 0$ olur; bu yanlıştır. Bir asal, nilpotent olan $\pi$ elemanını içerir, dolayısıyla $\mathfrak{m}$ biricik asaldır ve $\dim A = 0$ olur. $n + 1$ idealin zinciri inceltilemez, dolayısıyla $\ell(A) = n$ olur. $k[x]/(x^n)$ ve $\mathbb{Z}/p^n$ örneklerdir.
3. $A$, boyutu $1$ olan bir yerel Noether halkası olsun. Düzenli ise @thm:rlr-domain gereğince bir tamlık bölgesidir ve $\operatorname{edim} A = 1$ olduğundan $\mathfrak{m}$ esas idealdir. @thm:dede-dvr gereğince bir DVR'dir. @thm:rlr-domain teoreminin ispatı @prop:rlr-dimension-one önermesini kullanmaz, dolayısıyla argüman döngüsel değildir. Tersine, bir DVR'nin maksimal ideali esas idealdir, dolayısıyla $\operatorname{edim} A \le 1$ olur ve $A$ düzenlidir.
:::

::: solution exr:rlr-quotient
1. $x + yz$ ve $y$'nin sınıfları $\bar x$ ve $\bar y$'dir. Bunlar bağımsızdır, dolayısıyla birinci halka düzenlidir ve boyutu $1$'dir. $z - xy$'nin sınıfı $\bar z \ne 0$'dır, dolayısıyla ikincisi düzenlidir ve boyutu $2$'dir. Üçüncü halka, $z = 0$ düzlemindeki $xy = 0$ eksenlerinin yerel halkasıdır. Bir tamlık bölgesi değildir, dolayısıyla düzenli değildir. $x - y^2$'nin sınıfı da $x + y^2$'ninki de $\bar x$'tir. $2 \ne 0$ olduğundan ideal $(x, y^2)$'dir. Son halka düzenli olsaydı boyutu, @lem:rlr-cut gereğince $\operatorname{edim} = 3 - 1 = 2$ olurdu. Ama $y$ onun içinde nilpotenttir ve $0$ değildir, dolayısıyla halka bir tamlık bölgesi değildir ve düzenli değildir.
2. @prop:rlr-quotient önermesinin 1. maddesi gereğince $B/(x_1, \dots, x_i)$ halkası düzenlidir, dolayısıyla @thm:rlr-domain gereğince bir tamlık bölgesidir ve $\mathfrak{p}_i = (x_1, \dots, x_i)$ asaldır. Krull'un yükseklik teoremi (@thm:kpit-height) gereğince yüksekliği en çok $i$'dir. $\bar x_j$, kendisinden önceki sınıfların gerdiği uzayda olmadığından $\mathfrak{p}_0 \subset \dots \subset \mathfrak{p}_i$ asalları birbirinden farklıdır. Demek ki yükseklik en az $i$'dir.
3. $V = \mathfrak{m}/\mathfrak{m}^2$ olsun ve $W_I$ ile $W_J$, $I$ ile $J$'nin görüntüleri olsun. @lem:rlr-cut gereğince $a = d - \dim W_I$ ve $b = d - \dim W_J$'dir. $I + J = \mathfrak{m}$'den $W_I + W_J = V$ elde ederiz, dolayısıyla $\dim W_I + \dim W_J \ge d$ olur. O hâlde $a + b = 2d - \dim W_I - \dim W_J \le d$ olur.
:::

::: solution exr:rlr-node
Matris $J = (-2x - 3x^2, \; 2y)$ satırıdır.

*Karakteristik $2$.* Burada $-3 = 1$ olduğundan $J = (x^2, 0)$'dır. $x = 0$ için sıfırdır ve o zaman $f = 0$, $y = 0$ verir.

*Karakteristik $3$.* Burada $J = (-2x, 2y)$'dir ve yalnızca $x = y = 0$ için sıfırdır.

*Öteki karakteristikler.* $y = 0$ ve $x(2 + 3x) = 0$ gerekir, dolayısıyla $x = 0$ ya da $x = -2/3$'tür. $(-2/3, 0)$'da şu elde edilir:
$$ f = -x^2(1 + x) = -\frac{4}{9} \cdot \frac{1}{3} = -\frac{4}{27} \ne 0 . $$
Demek ki bu nokta eğri üzerinde değildir.

Her karakteristikte rank tam olarak orijinde $0$'dır. $x^2(1 + x)$, $k(x)$ içinde bir kare olmadığından $f$ polinomu indirgenemezdir. Demek ki orijin biricik tekil noktadır.

$(3, 6)$'da $36 = 9 + 27$ ve $J = (-33, 12)$'dir. Teğet doğrusu $-33(x - 3) + 12(y - 6) = 0$, yani $y - 6 = \frac{11}{4}(x - 3)$'tür.
:::

::: solution exr:rlr-twisted-cubic
1. $\theta : k[x, y, z] \to k[t]$, $x, y, z$'yi $t, t^2, t^3$'e göndersin. $(y - x^2, z - x^3)$ modülünde her polinom bir $g(x)$ polinomuna kongrüenttir ve $\theta(g(x)) = g(t)$ yalnızca $g = 0$ için $0$'dır. Demek ki çekirdek $(y - x^2, z - x^3)$'tür. Bir $f$ polinomu ancak ve ancak her $t \in k$ için $\theta(f)(t) = 0$ ise $X$ üzerinde sıfırdır. $k$ sonsuz olduğundan bu, $\theta(f) = 0$ demektir. Demek ki $I(X)$ çekirdektir. $\theta$ dönüşümü örtendir, dolayısıyla $k[X] \cong k[t]$ olur. $X$'in yerel halkaları $k[t]_{(t - c)}$ halkalarıdır; bunlar DVR'dir, dolayısıyla düzenlidir.
2. Matrisin ikinci satırı, $2(z - x^3)$ çarpı $z - x^3$'ün gradyanıdır ve bu, $X$ üzerinde $0$'dır. Birinci satır $(-2x, 1, 0)$'dır. Demek ki rank her noktada $1$'dir ve $n - d = 2$'den küçüktür. Çelişki yoktur, çünkü $z - x^3 \in I(X)$, $(y - x^2, (z - x^3)^2)$ idealinin içinde değildir. $y - x^2$ modülünde bu ideal, $k[x, z]$ içinde $((z - x^3)^2)$'dir ve $z - x^3$'ü içermez. Demek ki iki polinom $I(X)$'i üretmez.
:::

::: solution exr:rlr-sqrt3
$\alpha = 1 + \sqrt{-3}$ koyun.

1. $A$'nın her elemanı $a, b \in \mathbb{Z}$ olmak üzere $a + b\alpha$'dır ve $\alpha^2 = -2 + 2\sqrt{-3} = 2\alpha - 4$'tür. Demek ki $A \cong \mathbb{Z}[X]/(X^2 - 2X + 4)$ ve $A/\mathfrak{p} \cong \mathbb{F}_2[X]/(X, X^2) = \mathbb{F}_2$ olur. Ayrıca $\alpha^2 = 2\alpha - 4$ olduğundan $\mathfrak{p}^2 = (4, 2\alpha, \alpha^2) = (4, 2\alpha)$'dır. Bu, $2(2, \alpha) = 2\mathfrak{p}$'dir.
2. Grup olarak $\mathfrak{p} = \mathbb{Z} \cdot 2 + \mathbb{Z}\alpha$'dır: $2\alpha$ ve $\alpha^2 = 2\alpha - 4$ içinde bulunduğundan bu grup $\alpha$ ile çarpma altında kapalıdır. Demek ki $\mathfrak{p} \cong \mathbb{Z}^2$'dir ve $\mathfrak{p}/2\mathfrak{p}$'nin $4$ elemanı vardır. Bu, $\mathbb{F}_2$ üzerinde boyutu $2$ olan bir vektör uzayıdır. $\mathfrak{p}$'nin dışındaki elemanlar onun üzerinde tersinir olarak etki eder, dolayısıyla yerelleştirme altında değişmez ve $\operatorname{edim} A_{\mathfrak{p}} = 2$ olur. $A$ halkası $\mathbb{Z}$ üzerinde tamdır, dolayısıyla boyutu $1$'dir (@cor:intx-dimension). $A$ bir tamlık bölgesi ve $\mathfrak{p} \ne 0$ olduğundan $\dim A_{\mathfrak{p}} = 1$ olur.
3. $\beta = 1 + \sqrt{-5}$ koyun. O zaman $\beta^2 = -4 + 2\sqrt{-5} = 2\beta - 6$ olur. $6 - 4 = 2$ olduğundan $\mathfrak{q}^2 = (4, 2\beta, 2\beta - 6) = (4, 6, 2\beta) = (2)$'dir. $\mathfrak{q}$'ya göre bölüm halkası, 1. maddedeki gibi, $\mathbb{F}_2$'dir. Grup olarak $\mathfrak{q} = \mathbb{Z} \cdot 2 + \mathbb{Z}\beta$'nın halka içindeki indeksi $2$, $(2)$'nin indeksi $4$'tür. Demek ki $\mathfrak{q}/\mathfrak{q}^2$'nin $2$ elemanı vardır ve gömme boyutu $1$'dir. Boyut da $1$'dir ve yerelleştirme düzenlidir.
:::

::: solution exr:rlr-domain
1. @thm:acmp-krull-intersection gereğince $\bigcap_r \mathfrak{m}^r = 0$'dır. Demek ki $a \ne 0$, $\mathfrak{m}^r$'lerin hepsinin içinde birden değildir ve $a \in \mathfrak{m}^r$ olan en büyük bir $r$ vardır. $a^*$ baş formu $0$ değildir.
2. $a, b \in A$ sıfırdan farklı olsun; baş formları, derecesi $r$ olan $a^*$ ve derecesi $s$ olan $b^*$ olsun. $G$ içindeki $a^*b^*$ çarpımı, $ab$'nin $\mathfrak{m}^{r+s}/\mathfrak{m}^{r+s+1}$ içindeki sınıfıdır. $G$ bir tamlık bölgesi ise bu sınıf $0$ değildir. Demek ki $ab \notin \mathfrak{m}^{r+s+1}$ ve $ab \ne 0$ olur. Düzenli bir yerel halka için @thm:rlr-graded gereğince $G \cong k[X_1, \dots, X_d]$'dir ve bu bir tamlık bölgesidir. @thm:rlr-graded teoreminin ispatı @thm:rlr-domain teoremini kullanmaz, dolayısıyla argüman döngüsel değildir.
3. $y^2 - x^3$ indirgenemez olduğundan sivri noktanın orijindeki yerel halkası bir tamlık bölgesidir. $y^2 - x^3$'ün en düşük dereceli formu $y^2$'dir. Demek ki @lem:hsam-lowest-form gereğince $G \cong k[x, y]/(y^2)$'dir ve burada $y \ne 0$ ve $y^2 = 0$'dır.
:::

::: solution exr:rlr-graded
1. $\varphi$'nin çekirdeği $gS$'yi içerir. $gS$'nin derecesi $i$ olan parçası, $g$ çarpı derecesi $i - s$ olan formlardır; boyutu $i \ge s$ için $\binom{i-s+d-1}{d-1}$'dir ve $i < s$ için parça $0$'dır. $\varphi$ dönüşümü örtendir, dolayısıyla $\mathfrak{m}^i/\mathfrak{m}^{i+1}$'in boyutu en çok $\binom{i+d-1}{d-1}$ eksi bu sayıdır. $\binom{i+d-1}{d-1}$'in $0 \le i < n$ üzerinden toplamı $\binom{n+d-1}{d}$, ikinci terimlerin $s \le i < n$ üzerinden toplamı $\binom{n-s+d-1}{d}$'dir. Bu, @eq:rlr-too-small eşitsizliğidir. $q(n) = \binom{n+d-1}{d}$ koyun; bu, baş terimi $n^d/d!$ olan bir polinomdur. $q(n) - q(n - s)$ içinde $n^d$ kuvvetleri birbirini götürür ve geriye kalanın baş terimi şudur:
$$ \frac{s\, n^{d-1}}{(d-1)!} . $$
2. $\bar F \in S$, katsayıları $\mathfrak{m}$ modülünde alınmış $F$ olsun; bu, derecesi $s$ olan bir form ya da $0$'dır. O zaman $\varphi(\bar F)$, $F(x_1, \dots, x_d) = 0$'ın $\mathfrak{m}^s/\mathfrak{m}^{s+1}$ içindeki sınıfıdır, dolayısıyla $0$'dır. $A$ halkası düzenlidir, çünkü boyutu $d$'dir ve $\mathfrak{m}$'nin $d$ üreteci vardır. Demek ki @thm:rlr-graded gereğince $\varphi$ birebirdir ve $\bar F = 0$ olur.
3. @prop:rlr-quotient gereğince $A/(x_1)$ düzenlidir ve boyutu $1$'dir, dolayısıyla @thm:rlr-domain gereğince bir tamlık bölgesidir ve $x_2$'nin onun içindeki sınıfı $0$ değildir. $bx_2 = ax_1$'den, $A/(x_1)$ içinde $bx_2 = 0$ elde ederiz, dolayısıyla bir $c \in A$ için $b = cx_1$ olur. O zaman $x_1(a - cx_2) = 0$ olur. $A$ bir tamlık bölgesi ve $x_1 \ne 0$ olduğundan $a = cx_2$'dir. Bu, yalnızca $a, b \in \mathfrak{m}$ olduğunu söyleyen 2. maddeyi keskinleştirir.
:::

::: solution exr:rlr-completion
$\hat{\mathfrak{m}} = \mathfrak{m}\hat A$ koyun. $\hat A$ halkası $K$'nin görüntüsünü içerir ve $K \to \hat A/\hat{\mathfrak{m}} = k$ bir izomorfizmadır.

1. Bir $F$ serisini, $F_j$, $K$ üzerinde derecesi $j$ olan bir form olmak üzere $\sum_j F_j$ olarak yazın. O zaman $F_j(x) = F_j(x_1, \dots, x_d) \in \hat{\mathfrak{m}}^j$ olur. Demek ki kısmi toplamlar bir Cauchy dizisi oluşturur ve bu dizinin $\hat A$ tam halkası içinde bir $\psi(F)$ limiti vardır. Bir toplamın ve bir çarpımın derecesi $r$'den küçük olan terimleri yalnızca çarpanların derecesi $r$'den küçük olan terimlerine bağlıdır. Demek ki $\psi$ her $\hat{\mathfrak{m}}^r$ modülünde toplamlar ve çarpımlarla uyumludur ve bu kuvvetlerin kesişimi $0$'dır. Demek ki $\psi$ bir homomorfizmadır.
2. $b \in \hat A$ olsun. Her $r$ için $b - \sum_{j<r} F_j(x) \in \hat{\mathfrak{m}}^r$ olan $F_0, F_1, \dots$ formlarını buluruz. $r = 0$ için gösterilecek bir şey yoktur. $j < r$ için formlar verilmişken farka $c \in \hat{\mathfrak{m}}^r$ diyelim. $\hat{\mathfrak{m}}^r$ ideali, $x_i$'lerin derecesi $r$ olan tek terimlileriyle üretilir, dolayısıyla $c$ bunların, katsayıları $\hat A$ içinde olan bir bileşimidir. Her katsayı, $K$'nin bir elemanı artı $\hat{\mathfrak{m}}$'nin bir elemanıdır. $K$'nin elemanları $F_r$ formunu verir ve $c - F_r(x) \in \hat{\mathfrak{m}}^{r+1}$ olur. Şimdi $\psi(\sum_j F_j) = b$'dir.
3. $F \ne 0$'ın en düşük dereceli formu $F_s \ne 0$ olsun. O zaman $\psi(F)$, $\hat{\mathfrak{m}}^{s+1}$ modülünde $F_s(x)$'e kongrüenttir. @prop:rlr-completion gereğince $\hat A$ düzenlidir ve $x_1, \dots, x_d$ onun düzenli bir parametre sistemidir. @thm:rlr-graded gereğince $F_s(x)$'in $\hat{\mathfrak{m}}^s/\hat{\mathfrak{m}}^{s+1}$ içindeki sınıfı $0$ değildir. Demek ki $\psi(F) \ne 0$'dır. O hâlde $\hat A \cong K[[X_1, \dots, X_d]]$ olur. $A \to \hat A$'nın çekirdeği $\bigcap_r \mathfrak{m}^r = 0$'dır, dolayısıyla $A$ bu halkaya gömülür.
4. Denklem $x^2 + y^2 - 2y = 0$, yani $y = \frac12(x^2 + y^2)$'dir. Doğrusal kısmı $-2y$'dir, dolayısıyla $x$ düzenli bir parametre sistemidir ve $y$, $x$'in bir serisidir. $y \in (x^2)$ olduğundan $y^2 \in (x^4)$'tür. Demek ki mertebesi $4$ olan terimler farkıyla $y = \frac12 x^2$'dir ve mertebesi $3$ olan terim $0$'dır.
:::

::: solution exr:rlr-hypersurface
1. Nullstellensatz gereğince $I(X)$, $(f)$'nin radikalidir ve $P$ bir tek türlü çarpanlama bölgesi olduğundan $(f)$ bir asal idealdir. Demek ki $I(X) = (f)$ olur. $a \in X$ olsun. $P_{\mathfrak{m}_a}$ halkası @prop:rlr-polynomial-local gereğince düzenlidir ve boyutu $n$'dir, dolayısıyla bir tamlık bölgesidir. @prop:hsam-hypersurface gereğince $\dim (P/(f))_{\mathfrak{m}_a} = n - 1$ ve bütün noktalarda aynı önerme gereğince $\dim k[X] = n - 1$ olur. @cor:rlr-hypersurface gereğince $X$'in $a$'daki yerel halkası ancak ve ancak $f \notin \mathfrak{m}_a^2P_{\mathfrak{m}_a}$ ise düzenlidir. $\mathfrak{m}_a^2$ ideali, $y_j = x_j - a_j$'lere göre derecesi $0$ ve $1$ olan terimi bulunmayan polinomların kümesidir. $P$'nin $\mathfrak{m}_a^2P_{\mathfrak{m}_a}$ içindeki bir elemanı $\mathfrak{m}_a^2$ içindedir, çünkü $P/\mathfrak{m}_a^2$ bir yerel halkadır ve orada $\mathfrak{m}_a$'nın dışındaki elemanlar zaten tersinirdir. @eq:rlr-taylor gereğince $f \notin \mathfrak{m}_a^2$ olması, bir $(\partial f/\partial x_j)(a)$'nın $0$ olmadığını, dolayısıyla $\operatorname{rank} J(a) = 1 = n - d$ olduğunu söyler. Şimdi $f_1, \dots, f_m$, $(f)$'nin herhangi üreteçleri olsun. $f_i = g_if$ ve $f = \sum_i h_if_i$ yazın. O zaman $\sum_i h_ig_i = 1$'dir, dolayısıyla bir $g_i(a) \ne 0$'dır. $f(a) = 0$ olduğundan, matrislerinin $i$ satırı, çarpım kuralı gereğince $g_i(a)$ çarpı $f$'nin satırıdır. Demek ki iki matrisin $a$'daki rankı aynıdır.
2. O zaman $\partial f/\partial x_j \in I(X) = (f)$'dir. $0$ değilse $x_j$'ye göre derecesi $f$'ninkinden küçüktür, ama $f$'nin sıfırdan farklı bir katının $x_j$'ye göre derecesi en az $f$'ninki kadardır. Demek ki $\partial f/\partial x_j = 0$ olur.
3. $\operatorname{char} k = 0$ olsun. Bütün türevler $0$ ise $f$'de hiçbir değişken bulunmaz, dolayısıyla $f$ sabittir; bu yanlıştır. Demek ki $\operatorname{char} k = p > 0$'dır ve $f$'deki her değişkenin her üssü $p$'nin bir katıdır. Demek ki $e$ üs vektörleri olmak üzere $f = \sum_e c_e x^{pe}$ olur. $k$ cebirsel kapalı olduğundan $c_e = b_e^p$ ve $f = (\sum_e b_e x^e)^p$ olur. Bu, indirgenemez değildir. Demek ki $X$'in bir noktasında bir türev $0$ değildir ve $X$ orada düzenlidir.
:::

::: solution exr:rlr-zariski
1. $x^p - t$ polinomu $k$ üzerinde indirgenemezdir. $\tau$, bir cebirsel kapanışta bir kök olsun; böylece $x^p - t = (x - \tau)^p$ olur. $0 < j < p$ olmak üzere derecesi $j$ olan monik bir çarpan $(x - \tau)^j$'dir ve $x^{j-1}$'in katsayısı $-j\tau$'dur. $k$ içinde $j \ne 0$ olduğundan bu, $\tau \in k$ verirdi; bu yanlıştır. Demek ki $P/\mathfrak{n} \cong k[x]/(x^p - t)$ bir cisimdir. $f = y^2 - (x^p - t) \in \mathfrak{n}$'dir. $P/(f)$ içinde $x^p - t = y^2$ bağıntısı geçerlidir. Demek ki $A = (P/(f))_{\mathfrak{n}}$'nin maksimal ideali $(y, x^p - t) = (y)$'dir. $P_{\mathfrak{n}}$ halkası @prop:rlr-polynomial-local gereğince düzenlidir ve boyutu $2$'dir. Bir tamlık bölgesi ve $f \ne 0$ olduğundan $\dim A = 1$ olur. Demek ki $A$ düzenlidir ve boyutu $1$'dir; @prop:rlr-dimension-one gereğince yerel üreteci $y$ olan bir DVR'dir. Argüman her $p$ için, $p = 2$ için de geçerlidir.
2. $\partial f/\partial x = -px^{p-1} = 0$ ve $\partial f/\partial y = 2y \in \mathfrak{n}$'dir. Demek ki $P/\mathfrak{n}$ içinde iki eleman da $0$'dır.
3. $K$ üzerinde $f = y^2 - (x - \tau)^p$'dir. $u = x - \tau$ ile bu $y^2 - u^p$ olur ve $p \ge 2$'dir. Demek ki $f$, $(u, y)$ maksimal idealinin karesinin sıfırdan farklı bir elemanıdır. @cor:rlr-hypersurface gereğince yerel halka düzenli değildir.
4. $P_{\mathfrak{n}}$ halkası düzenlidir ve boyutu $n$'dir, dolayısıyla $\dim_\kappa \mathfrak{n}/\mathfrak{n}^2 = n$ olur. (Yerelleştirme $\mathfrak{n}/\mathfrak{n}^2$'yi değiştirmez, çünkü $\mathfrak{n}$'nin dışındaki elemanlar onun üzerinde tersinir olarak etki eder.) $W$, $I$'nın $\mathfrak{n}/\mathfrak{n}^2$ içindeki görüntüsü olsun. @lem:rlr-cut gereğince $\operatorname{edim} A = n - \dim_\kappa W$'dir. $D : \mathfrak{n} \to \kappa^n$'yi, $f$'yi kısmi türevlerinin sınıflarına göndererek tanımlayın. $f$'li terimler $\kappa$ içinde sıfır olduğundan, çarpım kuralı gereğince $f \in \mathfrak{n}$ için $D(gf) = \bar gD(f)$ olur. Aynı biçimde $D$, $\mathfrak{n}^2$ üzerinde $0$'dır. Demek ki $D$, $\kappa$-doğrusal bir $\mathfrak{n}/\mathfrak{n}^2 \to \kappa^n$ dönüşümü verir. $f_i$'lerin sınıfları $W$'yi gerdiğinden bu dönüşüm $W$'yi, matrisin satırlarının gerdiği uzayın üzerine gönderir. Demek ki $\dim_\kappa W \ge r$ ve $\operatorname{edim} A \le n - r$ olur. $r = n - \dim A$ ise $\operatorname{edim} A \le \dim A$ olur ve $A$ düzenlidir. 2. maddede $D$ dönüşümü birebir değildir ve karşıtı geçersizdir.
:::

::: solution exr:rlr-ufd
1. $d \ge 2$ olduğundan $\mathfrak{m}$'nin yüksekliği $d \ne 1$'dir, dolayısıyla $\mathfrak{p} \ne \mathfrak{m}$ olur. Ayrıca $\operatorname{edim} A = d \ne 0$'dır, dolayısıyla $\mathfrak{m} \ne \mathfrak{m}^2$ olur. @lem:rlr-avoid gereğince $\mathfrak{m}^2$'nin ve $\mathfrak{p}$'nin dışında bir $x \in \mathfrak{m}$ vardır. @prop:rlr-quotient gereğince $B = A/(x)$ düzenlidir ve boyutu $d - 1$'dir.
2. $\mathfrak{p}$'nin $B$ içindeki görüntüsü bir $f \in \mathfrak{p}$'nin sınıfıyla üretilsin. $a \in \mathfrak{p}$ olsun. O zaman $b, c \in A$ olmak üzere $a = cf + xb$ olur. Demek ki $xb \in \mathfrak{p}$'dir ve $x \notin \mathfrak{p}$ olduğundan $b \in \mathfrak{p}$'dir. O hâlde $\mathfrak{p} = (f) + x\mathfrak{p}$ olur. $M = \mathfrak{p}/(f)$ modülü sonlu üreteçlidir ve $M = xM$'dir. Demek ki Nakayama lemması gereğince $M = 0$ ve $\mathfrak{p} = (f)$ olur.
3. $d = 2$ için $B$ halkası düzenlidir ve boyutu $1$'dir. @prop:rlr-dimension-one gereğince bir DVR'dir ve bütün idealleri esas idealdir. Demek ki 2. madde yüksekliği $1$ olan her $\mathfrak{p}$ asalına uygulanır ve bunların her biri esas idealdir. $A$ halkası @thm:rlr-domain gereğince bir Noether bölgesidir. @prop:kpit-ufd gereğince bir tek türlü çarpanlama bölgesidir.
4. O zaman $B$ halkası düzenlidir ve boyutu $2$'dir; ideallerinin hepsi esas ideal olmayabilir: maksimal ideali iki üretece ihtiyaç duyar. 3. madde gereğince $B$ bir tek türlü çarpanlama bölgesidir, dolayısıyla $B$ içinde yüksekliği $1$ olan her asal esas idealdir. Ama $\mathfrak{p}$'nin $B$ içindeki görüntüsünün bir asal ideal olması gerekmez ve 3. madde başka idealler hakkında bir şey söylemez. Auslander ve Buchsbaum teoremi görüntünün esas ideal olmasını gerektirir, ama ispatı başka bir yol izler.
:::

::: solution exr:rlr-compute
1. `examples/A7/regular` içindeki, `go test -v` ile çalıştırılan `TestSingular` testi $y^2 = x^3 + x^2$ üzerinde $6$, $y^2 = x^3$ üzerinde $7$ nokta bulur. Bu eğrilerin her birinde rank yalnızca $(0, 0)$'da $0$, öteki noktalarda $1$'dir. $y^2 = x^3 - x$ üzerinde $3$ nokta bulur ve rank bunların hepsinde $1$'dir. Bu noktalar $(0, 0)$, $(1, 0)$ ve $(-1, 0)$'dır.
2. $\mathbb{Q}$'nun bir $K$ cebirsel kapanışı üzerinde çalışın. Sağ taraflar $K(x)$ içinde kare olmadığından üç denklem de indirgenemezdir. Demek ki her $f$ kendi eğrisinin idealini üretir ve @thm:rlr-jacobian, $n - d = 1$ ile uygulanır. Tekil bir noktada $\partial f/\partial y = 2y = 0$'dır, dolayısıyla $y = 0$ olur. O zaman $f = 0$, $x$'in $g(x)$ sağ tarafının bir kökü olduğunu, $\partial f/\partial x = 0$ ise $g'(x) = 0$ olduğunu söyler. Demek ki $x$, $g$'nin bir katlı köküdür. $x^3 + x^2$'nin katlı kökü $0$'dır, $x^3$'ünki de öyledir. $x^3 - x = x(x - 1)(x + 1)$ polinomunun katlı kökü yoktur. Demek ki arama hiçbir tekil noktayı kaçırmamıştır.
3. Karakteristik $2$ değilse 2. maddenin argümanı geçerlidir ve $0, 1, -1$ birbirinden farklıdır. Demek ki, karakteristik $3$ iken de, tekil nokta yoktur. Karakteristik $2$ iken satır $(-3x^2 + 1, 2y) = (x^2 + 1, 0)$'dır ve $x = 1$ için sıfırdır. Denklem $y^2 = 0$ verir. Demek ki $(1, 0)$ biricik tekil noktadır. Orada $x^3 - x = x(x + 1)^2$'dir.
:::

::: solution exr:rlr-lean
Mathlib'de bu önerme her yerel Noether halkası için vardır.

```lean
import Mathlib

open IsLocalRing

example (R : Type*) [CommRing R] [IsLocalRing R] [IsNoetherianRing R] :
    Module.finrank (ResidueField R) (CotangentSpace R) = 0 ↔ IsField R := by
  exact finrank_cotangentSpace_eq_zero_iff
```

Kâğıt üzerindeki ispat @prop:rlr-dim-edim önermesinin 1. maddesidir. $\mathfrak{m}$'nin üreteçlerinin sayısı ancak ve ancak $\mathfrak{m} = 0$ ise $0$'dır ve bu, $R$'nin bir cisim olduğunu söyler.
:::
