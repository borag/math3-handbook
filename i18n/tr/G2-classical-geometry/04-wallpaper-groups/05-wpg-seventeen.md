---
title: On yedi duvar kâğıdı grubu
source: content/G2-classical-geometry/04-wallpaper-groups/05-wpg-seventeen.md
source_hash: "52724707"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

pm ve pg gruplarının nokta grubu aynı $D_1$'dir ve kafesleri de aynı dikdörtgen kafestir, ama pm'nin aynaları vardır, pg'nin yoktur. Demek ki nokta grubu ve kafes, grubu belirlemez. Bu kısımda her duvar kâğıdı grubunu nokta grubundan, kafesinden ve bir veriden daha bulacağız: elemanların öteleme kısımlarından. $x \mapsto Ax + \mathbf{b}$ izometrisini $(A, \mathbf{b})$ ile, $(A, 0)$ izometrisini $A$ ile yazarız. O zaman $(A, \mathbf{b})(A', \mathbf{b}') = (AA', A\mathbf{b}' + \mathbf{b})$ olur.

Grupları koordinat değişimi farkıyla sayarız. $G$ ve $G'$ iki duvar kâğıdı grubu olsun. $M$ tersinir bir matris olmak üzere $G' = \varphi G \varphi^{-1}$ eşitliğini sağlayan bir $\varphi(x) = Mx + \mathbf{c}$ afin birebir örten dönüşümü varsa bu gruplara [afin denk]{.idx} denir. Benzerlik dönüşümü böyle bir dönüşümdür ve bir desenin yalnızca konumunu, boyutunu ve açısını değiştirir.

Önce bir yansımanın koruduğu kafeslere ihtiyacımız var.

::: lemma lem:wpg-reflection-lattice (Aynası olan kafesler) {lean="none: the proof is long and is left to a later pass"}
$S$, $S\Lambda = \Lambda$ olan bir yansıma matrisi olsun. $\Lambda_+$, $\Lambda$'nın $S\mathbf{w} = \mathbf{w}$ olan vektörlerinin kümesi, $\Lambda_-$ ise $S\mathbf{w} = -\mathbf{w}$ olanların kümesi olsun. O zaman $\mathbf{a}, \mathbf{e} \ne 0$ vektörleri için $\Lambda_+ = \mathbb{Z}\mathbf{a}$ ve $\Lambda_- = \mathbb{Z}\mathbf{e}$ olur ve ya $\Lambda = \mathbb{Z}\mathbf{a} + \mathbb{Z}\mathbf{e}$ ya da $\Lambda = \mathbb{Z}\mathbf{a} + \mathbb{Z}\mathbf{e} + \mathbb{Z}\frac{\mathbf{a} + \mathbf{e}}{2}$ olur.
:::

::: proof
$\mathbf{w}$, $\Lambda$ içinde olsun. $\mathbf{w} + S\mathbf{w}$ vektörü $\Lambda_+$ içindedir, $\mathbf{w} - S\mathbf{w}$ vektörü $\Lambda_-$ içindedir. İki doğrunun hiçbirinde olmayan bir $\mathbf{w}$ için ikisi de sıfırdan farklıdır. Bu yüzden $\Lambda_+$ ve $\Lambda_-$ iki doğrunun sıfırdan farklı alt gruplarıdır ve @lem:wpg-discrete-translations gereğince bunlar $\mathbb{Z}\mathbf{a}$ ve $\mathbb{Z}\mathbf{e}$'dir. $\Lambda$ içindeki her $\mathbf{w}$ bu iki vektörün toplamının yarısıdır, yani $i$ ve $j$ tam sayılar olmak üzere $\mathbf{w} = (i\mathbf{a} + j\mathbf{e})/2$ olur. $i$ tek sayı, $j$ çift sayı ise $\mathbf{w} - (j/2)\mathbf{e} = (i/2)\mathbf{a}$ vektörü $\Lambda_+$ içinde olur, bu yanlıştır. Aynı biçimde $i$ çift sayı, $j$ tek sayı olamaz. Demek ki $\Lambda$, $\mathbb{Z}\mathbf{a} + \mathbb{Z}\mathbf{e}$'dir ya da $(\mathbf{a} + \mathbf{e})/2$ de içindedir.
:::

Birinci durumda $\Lambda$'nın, $S$'nin ayna doğruları üzerinde bir tabanı vardır. İkinci durumda $\mathbf{u} = (\mathbf{a} + \mathbf{e})/2$, $S\mathbf{u} = (\mathbf{a} - \mathbf{e})/2$ tabanı vardır ve $S$'nin ayna doğruları üzerindeki vektörler indeksi $2$ olan bir alt grubu gerer. @thm:wpg-five-lattices içindeki dikdörtgen kafesle merkezli dikdörtgen kafes arasındaki fark budur.

$h > 0$ için $\Lambda_r = \mathbb{Z}(1, 0) + \mathbb{Z}(0, h)$, $\Lambda_c = \mathbb{Z}(1, 0) + \mathbb{Z}(1/2, h)$, $\Lambda_4 = \mathbb{Z}^2$ ve $\Lambda_6 = \mathbb{Z}(1, 0) + \mathbb{Z}(1/2, \sqrt{3}/2)$ olsun. $\Lambda_o$ herhangi bir düzlem kafesi olsun. $S_0$ yansıma matrisi $x$ eksenini sabit tutar, $S_{\pi/2}$ ise $y$ eksenini sabit tutar.

::: theorem thm:wpg-seventeen (On yedi duvar kâğıdı grubu) {lean="none: the proof is long and is left to a later pass"}
$T$, ikinci sütundaki kafesin vektörleriyle yapılan ötelemelerin grubu olsun. Tablonun her satırı, $T$ ve son sütundaki elemanlarla üretilen duvar kâğıdı grubunu verir.

| Grup | Kafes | $G_0$ | $T$ ile üreteçler |
| --- | --- | --- | --- |
| p1 | $\Lambda_o$ | $C_1$ | yok |
| p2 | $\Lambda_o$ | $C_2$ | $-I$ |
| pm | $\Lambda_r$ | $D_1$ | $S_{\pi/2}$ |
| pg | $\Lambda_r$ | $D_1$ | $(S_{\pi/2}, (0, h/2))$ |
| cm | $\Lambda_c$ | $D_1$ | $S_{\pi/2}$ |
| pmm | $\Lambda_r$ | $D_2$ | $-I$, $S_{\pi/2}$ |
| pmg | $\Lambda_r$ | $D_2$ | $-I$, $(S_{\pi/2}, (1/2, 0))$ |
| pgg | $\Lambda_r$ | $D_2$ | $-I$, $(S_{\pi/2}, (1/2, h/2))$ |
| cmm | $\Lambda_c$ | $D_2$ | $-I$, $S_{\pi/2}$ |
| p4 | $\Lambda_4$ | $C_4$ | $R_{\pi/2}$ |
| p4m | $\Lambda_4$ | $D_4$ | $R_{\pi/2}$, $S_0$ |
| p4g | $\Lambda_4$ | $D_4$ | $R_{\pi/2}$, $(S_0, (1/2, 1/2))$ |
| p3 | $\Lambda_6$ | $C_3$ | $R_{2\pi/3}$ |
| p3m1 | $\Lambda_6$ | $D_3$ | $R_{2\pi/3}$, $S_{\pi/2}$ |
| p31m | $\Lambda_6$ | $D_3$ | $R_{2\pi/3}$, $S_0$ |
| p6 | $\Lambda_6$ | $C_6$ | $R_{\pi/3}$ |
| p6m | $\Lambda_6$ | $D_6$ | $R_{\pi/3}$, $S_0$ |

1. Her duvar kâğıdı grubu, bir benzerlikle tablodaki bir gruba eşleniktir.
2. Aynı satırdaki iki grup afin denktir, farklı satırlardaki iki grup afin denk değildir.

Demek ki afin denklik farkıyla tam olarak on yedi duvar kâğıdı grubu vardır.
:::

::: proof
Her üreteç kendi kafesini kendi üzerine dönüştürür ve @sec:wpg-compute içindeki New fonksiyonu, her satır için $G_0$'ın her $A$ matrisine sahip elemanların, $\boldsymbol{\lambda}$ kafeste olmak üzere $(A, \mathbf{b}_A + \boldsymbol{\lambda})$ dönüşümleri olduğunu kontrol eder. Böylece her satır, verilen kafese ve nokta grubuna sahip ayrık bir gruptur.

Şimdi $G$, $\Lambda$ kafesli bir duvar kâğıdı grubu olsun. $G_0$'daki her $A$ için $(A, \mathbf{b}_A) \in G$ olacak biçimde $\mathbf{b}_A$ seçin. $G$'nin $A$ matrisli elemanları, $\boldsymbol{\lambda} \in \Lambda$ olmak üzere $(A, \mathbf{b}_A + \boldsymbol{\lambda})$ dönüşümleridir, yani yalnızca $\mathbf{b}_A$'nın $\Lambda$ modülündeki değeri önemlidir. İki tür eşleme bu verileri değiştirir:
$$\tau_{\mathbf{c}} (A, \mathbf{b}) \tau_{\mathbf{c}}^{-1} = (A, \mathbf{b} + (I - A)\mathbf{c}), \qquad M (A, \mathbf{b}) M^{-1} = (MAM^{-1}, M\mathbf{b}).$$
İkincisi $\Lambda$'yı da $M\Lambda$ ile değiştirir. $A$, $A \ne I$ olan bir dönme matrisiyse $I - A$ tersinirdir ve $(A, \mathbf{b})$, $\mathbf{c} = (I - A)^{-1}\mathbf{b}$ noktası etrafında bir dönmedir. $\tau_{-\mathbf{c}}$ ile eşlemeden sonra $A$'nın kendisi $G$ içinde olur. Buna “orijini merkeze koymak” diyoruz. @thm:wpg-ten-point-groups gereğince beş durum vardır.

Durum $G_0 = C_n$. $n \ge 2$ ise orijini, $R = R_{2\pi/n}$ matrisli bir dönmenin merkezine koyun. O zaman $R \in G$ olur ve her $(R^k, \mathbf{b})$ elemanı $\tau_{\mathbf{b}} R^k$'ya eşittir, yani $G$, $T$ ve $R$ ile üretilir. $n = 3$, $4$ ve $6$ için kafes @thm:wpg-ten-point-groups gereğince altıgen ya da karedir ve $O$ etrafında bir dönme ile bir ölçekleme onu $\Lambda_6$ ya da $\Lambda_4$'e dönüştürür. Bu dönüşümler $R$ ile değişmelidir. Bu, p1, p2, p3, p4 ve p6'yı verir.

Durum $G_0 = D_1 = \{I, S\}$. $S = S_{\pi/2}$ olacak biçimde döndürün ve $\Lambda_- = \mathbb{Z}(1, 0)$ olacak biçimde ölçekleyin. @lem:wpg-reflection-lattice gereğince $\Lambda$, bir $h > 0$ için $\Lambda_r$ ya da $\Lambda_c$'dir. $\mathbf{b} = (b_1, b_2)$ olmak üzere $g = (S, \mathbf{b})$ olsun. $(I - S)\mathbf{c} = (2c_1, 0)$ olduğundan bir öteleme ile eşleme $b_1 = 0$ yapar. O zaman $g^2 = \tau_{(0, 2b_2)}$ olur, yani $(0, 2b_2) \in \Lambda_+$. $\Lambda_r$ için $\Lambda_+ = \mathbb{Z}(0, h)$ olduğundan $b_2$, $h$ modülünde $0$ ya da $h/2$'dir ve pm ile pg elde edilir. $\Lambda_c$ için $\Lambda_+ = \mathbb{Z}(0, 2h)$ olduğundan $b_2$, $2h$ modülünde $0$ ya da $h$'dir. $b_2 = h$ ise $(S, \mathbf{b} - (1/2, h)) = (S, (-1/2, 0))$ elemanı $G$ içindedir ve bir eşleme daha öteleme kısmını $0$ yapar. Her iki durumda da $S \in G$ olur ve grup cm'dir.

Durum $G_0 = D_2 = \{\pm I, \pm S\}$. Yine $S = S_{\pi/2}$ olsun, böylece $\Lambda$, $\Lambda_r$ ya da $\Lambda_c$'dir. Orijini bir yarım dönüşün merkezine koyun, böylece $-I \in G$ olur. $g = (S, \mathbf{b})$ olsun. O zaman $g^2 = \tau_{(0, 2b_2)}$ ve $((-I)g)^2 = (-S, -\mathbf{b})^2 = \tau_{(-2b_1, 0)}$, yani $(2b_1, 0) \in \Lambda_-$ ve $(0, 2b_2) \in \Lambda_+$. $\Lambda_r$ için $\mathbf{b}$, $\Lambda$ modülünde $0$, $(1/2, 0)$, $(0, h/2)$, $(1/2, h/2)$ vektörlerinden biridir. Birincisi pmm'yi, ikincisi pmg'yi, dördüncüsü pgg'yi verir. Üçüncüde $(S, (0, h/2))$ bir kayan yansımadır ve $(-S, (0, h/2))$, $y = h/4$ doğrusuna göre yansımadır. $\pi/2$ kadar bir dönme ve $1/h$ ile bir ölçekleme iki eksenin rollerinin yerini değiştirir ve grubu, $h$ yerine $1/h$ olan $\Lambda_r$ kafesi için pmg'ye dönüştürür. $\Lambda_c$ için $\mathbf{b}$, $i$ ve $j$ tam sayılar olmak üzere $(i/2, jh)$'dir. $(1/2, h) \in \Lambda_c$ olduğundan bu vektör $\Lambda_c$ modülünde $0$ ya da $(1/2, 0)$'dır. $\mathbf{c} = (1/4, h/2)$ ile $\tau_{\mathbf{c}}$ eşlemesi, $2\mathbf{c} \in \Lambda_c$ olduğundan $-I$'yı $G$ içinde tutar ve $\mathbf{b}$'ye $(1/2, 0)$ ekler. Böylece $\mathbf{b} = 0$ yapabiliriz ve grup cmm'dir.

Durum $G_0 = D_n$, $n \ge 3$. Orijini $R = R_{2\pi/n}$ matrisli bir dönmenin merkezine koyun ve bir dönme ile bir ölçeklemeyle $\Lambda$'yı $\Lambda_6$ ya da $\Lambda_4$'e dönüştürün. Şimdi $G_0 \subseteq H(\Lambda)$ olur. $n = 4$ ve $n = 6$ için bu iki grup eşittir ve $S_0 \in G_0$ olur. $n = 3$ için $G_0$, $D_6$'nın iki $D_3$ alt grubundan biridir ve $S_0$ ya da $S_{\pi/2}$ içerir. $S$ bu yansıma matrisi olsun ve $g = (S, \mathbf{b}) \in G$ olsun. $SRS^{-1} = R^{-1}$ olduğundan şu eşitlik sağlanır:
$$g R g^{-1} = (R^{-1}, (I - R^{-1})\mathbf{b}),$$
bu da $\mathbf{b}$ noktası etrafında bir dönmedir. $G$'nin $R^{-1}$ matrisli dönmeleri, $\boldsymbol{\lambda} \in \Lambda$ olmak üzere $(R^{-1}, \boldsymbol{\lambda})$ dönüşümleridir, yani $\mathbf{b} \in (I - R^{-1})^{-1}\Lambda$. Bu küme $\Lambda$'yı $\lvert\det(I - R^{-1})\rvert = 2 - 2\cos(2\pi/n)$ indeksiyle içerir ve bu sayı $n = 6$, $4$, $3$ için $1$, $2$, $3$'tür.

$n = 6$ için $\mathbf{b} \in \Lambda$, yani $S_0 \in G$ ve grup p6m'dir. $n = 4$ için $\mathbf{b}$, $\Lambda_4$ modülünde $0$ ya da $(1/2, 1/2)$'dir. Bu, p4m ve p4g'yi verir. $n = 3$ için $\mathbf{b}$, $\Lambda_6$ modülünde $0$, $C$ ya da $2C$'dir. Burada $C = (1/2, \sqrt{3}/6)$, köşeleri $0$, $(1, 0)$ ve $(1/2, \sqrt{3}/2)$ olan üçgenin merkezidir ve $3C \in \Lambda_6$. $S = S_{\pi/2}$ ise $SC = C - (1, 0)$, yani $S\mathbf{b} \equiv \mathbf{b}$ ve $g^2 = \tau_{\mathbf{b} + S\mathbf{b}}$ olur, burada $\mathbf{b} + S\mathbf{b} \equiv 2\mathbf{b}$. Bu yalnızca $\mathbf{b} \equiv 0$ ise $\Lambda_6$ içindedir. Böylece $S_{\pi/2} \in G$ ve grup p3m1'dir. $S = S_0$ ise $SC = (1, 0) - C$, yani $S\mathbf{b} \equiv -\mathbf{b}$. $I - R^{-1} = -R^{-1}(I - R)$ ve $R\Lambda = \Lambda$ olduğundan $(I - R^{-1})^{-1}\Lambda$ kümesi $(I - R)^{-1}\Lambda$'ya eşittir. Böylece $(I - R)\mathbf{b} \in \Lambda$ olur ve $\tau_{\mathbf{b}}$ ile eşleme $R$'yi $G$ içinde tutar. Bu eşleme $\mathbf{b}$'yi $\mathbf{b} + (I - S)\mathbf{b} \equiv 3\mathbf{b} \equiv 0$ ile değiştirir. Böylece $S_0 \in G$ ve grup p31m'dir. Bu, (1)'i ispatlar.

\(2) için $M(x, y) = (x, yh'/h)$ doğrusal dönüşümü, $h$ ile $\Lambda_r$ ve $\Lambda_c$'yi, $h'$ ile aynı kafeslere dönüştürür. Bu dönüşüm $-I$, $S_0$ ve $S_{\pi/2}$ ile değişmelidir, yani $h$ ile her satırı eşleme yoluyla $h'$ ile aynı satıra götürür. p1 ve p2 için bir kafesin tabanını öbürünün tabanına götüren doğrusal dönüşüm $-I$ ile değişmelidir. Diğer satırların yalnızca bir kafesi vardır.

Şimdi $\varphi(x) = Mx + \mathbf{c}$ için $G' = \varphi G \varphi^{-1}$ olsun. O zaman $\varphi\tau_{\mathbf{v}}\varphi^{-1} = \tau_{M\mathbf{v}}$ olur, yani $\varphi$ ötelemeleri ötelemelere götürür. Tek bir sabit noktası $P$ olan $n \ge 2$ mertebeli bir eleman, yani $P$ etrafında $n$ mertebeli bir dönme, sabit noktası $\varphi(P)$ olan böyle bir elemana gider. Yansıma, bir doğrunun her noktasını sabit tutan $2$ mertebeli bir elemandır ve aynası görüntü doğrusu olan bir yansımaya gider. Kayan yansıma, $g^2$ elemanı $1$'den farklı bir öteleme olan ve kendisi öteleme olmayan bir $g$ elemanıdır; ekseni, $g$'nin kendi üzerine dönüştürdüğü tek doğrudur. Yani kayan yansımalar ve eksenleri kayan yansımalara ve eksenlerine gider. $\varphi$ ayrıca paralel doğruları paralel tutar. Dolayısıyla şu soruların cevapları $G$ ve $G'$ için aynıdır. Bir dönmenin en büyük mertebesi $n$ kaçtır? Ayna var mı? Yansıma ya da kayan yansıma var mı? Ayna olmayan bir kayma ekseni var mı? İki doğrultuda aynalar var mı? $n$ mertebeli her dönme merkezi bir ayna üzerinde mi?

Bu cevapların satırları ayırdığını gösteririz. p1, p2, p3, p4 ve p6 gruplarında yansıma ve kayan yansıma yoktur, diğer satırlarda vardır. pm'de $S_{\pi/2}$ matrisli elemanlar, $m$ ve $k$ tam sayılar olmak üzere $(x, y) \mapsto (-x + m, y + kh)$ dönüşümleridir, yani her kayma ekseni bir $x = m/2$ aynasıdır. pg'de bunlar $(-x + m, y + (k + 1/2)h)$ dönüşümleridir, yani ayna yoktur. cm'de $(-x + 1/2, y + h)$ kayan yansımasının ekseni $x = 1/4$'tür ve bu bir ayna değildir. pgg'de ayna yoktur. pmg'de $S_0$ matrisli $(x + 1/2 + m, -y + kh)$ elemanları yansıma değildir, yani bütün aynalar düşeydir. pmm ve cmm'de aynalar, $x = m/2$ doğruları ile sırasıyla $y = kh/2$ ve $y = kh$ doğrularıdır. $(-I, \boldsymbol{\lambda})$ yarım dönüşünün merkezi $\boldsymbol{\lambda}/2$, pmm'de bunların üzerindedir, ama cmm'de $(1/4, h/2)$ merkezi bunların üzerinde değildir.

p3m1'de aynalar arasında $x = k/2$ doğruları vardır. $3$ mertebeli her dönme merkezi, $0$, $C$ ya da $2C$ noktasına $\Lambda_6$'dan bir vektör eklenerek elde edilir, yani bu doğrulardan birinin üzerindedir. p31m'de $(S_0, \boldsymbol{\lambda})$ elemanları $\lambda_1 = 0$ iken yansımadır ve $y = k\sqrt{3}/2$ aynaları verir. $R$ ve $R^2$ ile eşleme diğer aynaları verir. Yani aynalar, köşeleri $\Lambda_6$ içinde olan eşkenar üçgenlerin ızgarasının doğrularıdır ve bir üçgenin $C$ merkezi bunların hiçbirinin üzerinde değildir. p4m'de $y = k/2$ doğruları aynalardır ve çeyrek dönüşlerin bütün $\Lambda_4$ ve $(1/2, 1/2) + \Lambda_4$ merkezlerinden geçerler. p4g'de $\pm S_0$ matrisli elemanlar, kayma kısmı sıfırdan farklı olan kayan yansımalardır. $S_{\pi/4} = R_{\pi/2}S_0$ matrisli elemanlar $(x, y) \mapsto (y - 1/2 - k, x + 1/2 + m)$ dönüşümleridir ve yalnızca $m = k$ iken yansımadır: $y = x + 1/2 + k$ doğrularına göre yansımalar. Bu doğrular $0$'dan geçmez ve $S_{3\pi/4}$ için aynı hesap, $0$'dan geçmeyen $x + y = k + 1/2$ doğrularını verir. Son olarak p6m'nin aynaları vardır, p6'nın yoktur.
:::

@fig:wpg-seventeen-a ve @fig:wpg-seventeen-b içindeki resimler her grup için bir desen gösterir. Adlar, kristalografinin [uluslararası gösterim]{.idx}idir. p ya da c harfi hücrenin türünü, yani ilkel ya da merkezli olduğunu verir. Rakam, bir dönmenin en büyük mertebesidir. Sonraki harfler, hücreye göre verilen doğrultularda aynaların (m) ya da ayna olmayan kayma eksenlerinin (g) olup olmadığını söyler. 1 ise ikisinin de olmadığı anlamına gelir [@schattschneider1978].

::: figure fig:wpg-seventeen-a {fig=g2-wpg-seventeen-a width=0.9}
Dönmeleri en çok $2$ mertebeli olan dokuz duvar kâğıdı grubu. Her desen tek bir bayrağın yörüngesidir. Bir yansıma ya da kayan yansıma ile ters çevrilen kopyalar gridir ve kesikli paralelkenar kafesin bir hücresidir.
:::

::: figure fig:wpg-seventeen-b {fig=g2-wpg-seventeen-b width=1}
$3$, $4$ ya da $6$ mertebeli bir dönmesi olan sekiz duvar kâğıdı grubu, @fig:wpg-seventeen-a içindeki gibi çizilmiştir.
:::

::: example ex:wpg-find-p4g (Bir grubun satırını bulmak)
$G$, $\mathbb{Z}^2$ ötelemeleri, $R = R_{\pi/2}$ çeyrek dönüşü ve $h(x, y) = (y + 1/2, x + 1/2)$ ile üretilsin. Nokta grubu $D_4$'tür ve $R \in G$. $R^{-1}h$ elemanının matrisi $R^{-1}S_{\pi/4} = S_0$ ve öteleme kısmı $R^{-1}(1/2, 1/2) = (1/2, -1/2)$'dir. Bu, $\mathbb{Z}^2$ modülünde $(1/2, 1/2)$'dir, yani ispat p4g'yi verir. Gerçekten de $h$ bir kayan yansımadır ve $\tau_{(-1, 0)}h$, $y = x + 1/2$ doğrusuna göre yansımadır.
:::

::: pitfall pit:wpg-p3m1-p31m
p3m1 ve p31m adları kolayca karıştırılır. İkisinin de nokta grubu $D_3$'tür ve kafesleri altıgendir. p3m1'de aynalar kafesin en kısa vektörlerine diktir ve $3$ mertebeli her dönme merkezi bir ayna üzerindedir. p31m'de aynalar en kısa vektörler boyunca uzanır ve bazı merkezler hiçbir ayna üzerinde değildir.
:::

::: check chk:wpg-seventeen
1. On yedi grubun hangilerinde yansıma ve kayan yansıma yoktur?
2. Bir grubun nokta grubu $D_1$ ve kafesi $\Lambda_c$'dir. Bu hangi gruptur?
3. pmg'de aynalar kaç farklı doğrultudadır?
:::
