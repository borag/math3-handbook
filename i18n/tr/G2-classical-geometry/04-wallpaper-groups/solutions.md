---
title: Çözümler
source: content/G2-classical-geometry/04-wallpaper-groups/solutions.md
source_hash: "67169021"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:wpg-discrete
1. Hayır. $O$ noktasının $(t, 0)$ görüntüleri $x$ eksenini doldurur, bu yüzden $O$ merkezli her diskte bunların sonsuz tanesi bulunur.
2. @prop:ipl-conjugation gereğince bu eleman $\tau_{-(2, 0)} = \tau_{(-2, 0)}$ olur.
3. İkisi için de evet. Yarım dönüş $[m, m + 1] \times [n, n + 1]$ karosunu $[-m - 1, -m] \times [-n - 1, -n]$ karosuna götürür ve $(-m - 1) + (-n - 1)$ sayısı $m + n$ ile aynı paritededir. $(2, 0)$ vektörünün bileşenleri toplamı çifttir.
:::

::: answer chk:wpg-frieze
1. Sıçrama p11m. D harfinin yatay bir aynası vardır ve başka simetrisi yoktur.
2. Dönen sekme p2. N harfinin yarım dönüşü vardır ve aynası yoktur.
3. Hayır. Karesi $\tau_{(2/3, 0)}$ olur ve $(2/3, 0) \notin \mathbb{Z}(1, 0)$.
:::

::: answer chk:wpg-lattices
1. Hayır, çünkü $\lVert (1, 2) \rVert < \lVert (3, 0) \rVert$. @alg:wpg-lattice-reduce, $\mathbf{u} \cdot \mathbf{v} = -2$ olacak biçimde $(1, 2)$, $(2, -2)$ tabanını verir. O zaman $0 < 4 < 5$ olur ve kafes eğiktir.
2. $\lvert 2 \cdot 3 - 1 \cdot 1 \rvert = 5$.
3. Hayır. @thm:wpg-five-lattices gereğince $H(\Lambda) = D_6$ olur ve bu grupta mertebesi $4$ olan bir dönme yoktur.
:::

::: answer chk:wpg-wallpaper
1. Hayır. @thm:wpg-ten-point-groups gereğince bu grup $C_{10}$ ya da $D_5$ olurdu ve $10$ ya da $5$ mertebeli bir dönme içerirdi.
2. Kare; @thm:wpg-ten-point-groups gereğince.
3. Evet. $O$ noktası birim eleman ve yarım dönüş tarafından sabit tutulur. Bu da $G_0$ içindeki iki matrisin her biri için bir elemandır.
:::

::: answer chk:wpg-seventeen
1. p1, p2, p3, p4 ve p6.
2. cm. @thm:wpg-seventeen teoreminin ispatı, $D_1$ ve $\Lambda_c$ için yalnızca cm verir.
3. Bir tane. Öbür yansıma matrisine sahip elemanlar kayan yansımalardır.
:::

::: answer chk:wpg-recognize
1. Hayır. $n = 3$ olan gruplar, kayan yansıması olmayan p3 ile aynaları olan p3m1 ve p31m'dir.
2. $\Lambda_6$ hücresinin alanı $\sqrt{3}/2$'dir ve $\lvert D_6 \rvert = 12$ olduğundan alan $\sqrt{3}/24$ olur.
3. $\frac{1}{2} + 1 + \frac{1}{4} + \frac{1}{4} = 2$.
:::

::: answer chk:wpg-compute
1. Adım 2, $k = 7$ ve $\mathbf{v} = (0, 1)$ verir; adım 3 ise $(1, 0)$, $(0, 1)$ döndürür.
2. $R_{\pi/2}(1, 0) = (0, 1)$ noktası $\Lambda_6$ içinde değildir, bu yüzden üreteç kafesi korumaz.
:::

## Alıştırmalar

::: solution exr:wpg-frieze-letters
1. Sekme p1: L harfinin simetrisi yoktur.
2. Yan yürüyüş p1m1: b ile d arasındaki düşey doğru bir aynadır ve ötelemeler iki harf kadar kaydırır.
3. Dönen sıçrama p2mm: H harfinin düşey bir aynası, yatay bir aynası ve bir yarım dönüşü vardır.
4. Adım p11g: orta doğruya göre yansıma p harfini aynı yerde b harfine götürür, bu yüzden bu yansıma ve ardından bir harf kadar kaydırma, kenar süsünü kendi üzerine götürür. Ayna ve yarım dönüş yoktur.
:::

::: solution exr:wpg-lattice-type
1. $(0, 2)$, $(3, 0)$ olarak indirgenir, $\mathbf{u} \cdot \mathbf{v} = 0$ olur ve uzunluklar farklıdır: dikdörtgen.
2. $\lVert \mathbf{u} \rVert = \lVert \mathbf{v} \rVert = 2$ ve $2\mathbf{u} \cdot \mathbf{v} = 4 = \lVert \mathbf{u} \rVert^2$: altıgen.
3. Uzunluklar eşit ve $\mathbf{u} \cdot \mathbf{v} = 0$: kare.
4. @alg:wpg-lattice-reduce, indirgenmiş $(-1, 1)$, $(1, 2)$ tabanını verir. O zaman $\lVert \mathbf{u} \rVert^2 = 2 < 5$ ve $2\lvert\mathbf{u} \cdot \mathbf{v}\rvert = 2$: merkezli dikdörtgen.
:::

::: solution exr:wpg-hex-orders
$n = 2$, $3$ ve $6$ için. @thm:wpg-five-lattices gereğince $H(\Lambda_6) = D_6$ olur ve dönmelerinin mertebeleri $1$, $2$, $3$ ve $6$'dır. $4$ mertebesi tabloyla, $5$ mertebesi ise @thm:wpg-crystallographic gereğince dışarıda kalır.
:::

::: solution exr:wpg-reduce-hand
Burada $\mathbf{u} \cdot \mathbf{v} / \lVert \mathbf{u} \rVert^2 = 63/37$ olur, yani $k = 2$ ve $\mathbf{v} - 2\mathbf{u} = (-2, 1)$ daha kısadır. Yerlerini değiştirin: $\mathbf{u} = (-2, 1)$, $\mathbf{v} = (6, 1)$. Şimdi oran $-11/5$, $k = -2$ ve $\mathbf{v} + 2\mathbf{u} = (2, 3)$ olur ve $13 \ge 5$. İndirgenmiş taban $(-2, 1)$, $(2, 3)$'tür. $\lVert \mathbf{u} \rVert < \lVert \mathbf{v} \rVert$ ve $2\lvert\mathbf{u} \cdot \mathbf{v}\rvert = 2$ sayısı ne $0$ ne de $5$ olduğundan kafes eğiktir. Alanı $\lvert 6 \cdot 3 - 1 \cdot 10 \rvert = 8$'dir.
:::

::: solution exr:wpg-p4g-point-group
$G_0 = D_4 = \{I, R_{\pi/2}, R_\pi, R_{3\pi/2}, S_0, S_{\pi/4}, S_{\pi/2}, S_{3\pi/4}\}$. @thm:wpg-seventeen teoreminin ispatına göre $S_0$ ve $S_{\pi/2}$ matrisli elemanlar sıfırdan farklı kaymalı kayan yansımalardır. $S_{\pi/4}$ ve $S_{3\pi/4}$ matrisli elemanlar arasında $y = x + 1/2 + k$ ve $x + y = k + 1/2$ doğrularına göre yansımalar vardır. Cevap $S_{\pi/4}$ ve $S_{3\pi/4}$'tür.
:::

::: solution exr:wpg-frieze-generators
$\tau = \tau_{(1, 0)}$ ve $g = (S_0, (1/2, 0))$ olsun; @thm:wpg-seven-friezes teoremindeki tabloyu kullanıyoruz. Sekme $\langle \tau \rangle$, adım $\langle g \rangle$ ($g^2 = \tau$ olduğundan), yan yürüyüş $\langle \tau, S_{\pi/2} \rangle$, dönen sekme $\langle \tau, -I \rangle$, sıçrama $\langle \tau, S_0 \rangle$, dönen yan yürüyüş $\langle g, S_{\pi/2} \rangle$ ve dönen sıçrama $\langle \tau, S_0, S_{\pi/2} \rangle$ olur. Tek üreteçli bir grup devirlidir. Sıçramada $2$ mertebeli $S_0$ elemanı vardır, sonsuz devirli bir grupta ise böyle bir eleman yoktur. Öbür dördünde bir yansıma ya da yarım dönüş eşleme yoluyla $\tau$'yu $\tau^{-1}$'e götürür, bu yüzden bu gruplar değişmeli değildir. Demek ki tek üreteç yalnızca sekme ve adım için yeter.
:::

::: solution exr:wpg-symmorphic-four
Diğer on üç satırda her üreteç $O$ noktasını sabit tutar, bu yüzden $O$ noktası, $G_0$ içindeki her matris için o matrise sahip bir eleman tarafından sabit tutulur. pg için @ex:wpg-symmorphic örneğine bakın. pmg ve pgg gruplarında $S_0$ matrisli elemanlar bir $c$ için $(x, y) \mapsto (x + 1/2 + m, -y + c)$ biçimindedir ve kayması sıfırdan farklıdır, bu yüzden hiçbirinin sabit noktası yoktur. p4g'de, @thm:wpg-seventeen teoreminin ispatı gereğince, $S_0$ için de aynısı geçerlidir. Afin bir birebir örten dönüşümle eşleme sabit noktaları sabit noktalara götürür, bu yüzden cevap koordinatlara bağlı değildir.
:::

::: solution exr:wpg-brick-wall
$(2, 0)$ ve $(1, 1)$ ötelemeleri duvarı kendi üzerine götürür, bu yüzden $\Lambda = \mathbb{Z}(2, 0) + \mathbb{Z}(1, 1)$. Aynalar $x = m$ düşey doğruları ile sıraların ortalarından geçen $y = k + 1/2$ yatay doğrularıdır. Sıralar arasındaki harç çizgileri ayna değildir, çünkü alttaki ve üstteki derzler kaymıştır. Yani $n = 2$ olur ve iki doğrultuda aynalar vardır. $(3/2, 1)$ çevresindeki yarım dönüşün merkezi hiçbir aynanın üzerinde değildir. Şemaya göre grup cmm'dir. `Identify` fonksiyonu da aynı cevabı verir.
:::

::: hint exr:wpg-no-translations
$p$ dönüşümü $G$ üzerinde birebirdir, bu yüzden $G_0$ grubunun sonlu olduğunu göstermek yeter. Sonlu değilse $G$ içinde sonsuz sayıda dönme vardır. Hepsinin merkezi aynıysa, merkez dışındaki bir noktanın görüntüleri bir çember üzerinde yer alır ve sonsuz sayıdadır. Aksi hâlde, merkezleri farklı iki dönmenin komütatörü birim elemandan farklı bir öteleme olur.
:::

::: hint exr:wpg-crystallographic-cyclotomic
Polinom $x^2 - 2\cos(2\pi/n)\, x + 1$'dir ve bir kökü $e^{2\pi i/n}$'dir. $e^{2\pi i/n}$ sayısının $\mathbb{Q}$ üzerindeki derecesi $\varphi(n)$'dir ve $\varphi(n) \le 2$ yalnızca $n = 1, 2, 3, 4, 6$ için olur.
:::

::: hint exr:wpg-forced-lattice
$\Lambda$ içinde $\mathbf{u} \ne 0$ alın. O zaman @prop:wpg-point-group-acts gereğince $R\mathbf{u} \in \Lambda$ olur ve bu vektör $\mathbb{R}\mathbf{u}$ doğrusunun üzerinde değildir.
:::

::: hint exr:wpg-pm-pg
pg elemanları ötelemeler ile sıfırdan farklı kaymalı kayan yansımalardır, bu yüzden pg içinde $2$ mertebeli eleman yoktur. pm yansımalarının mertebesi $2$'dir.
:::

::: hint exr:wpg-domain-p4g
@thm:wpg-seventeen teoremindeki koordinatlarda $x + y = 1/2$, $x - y = 1/2$ aynaları ve bunların görüntüleri, merkezi $O$ olan bir kareyi sınırlar. Bunun dörtte birini, köşeleri $O$, $(1/2, 0)$ ve $(0, 1/2)$ olan üçgeni alın. Alanı $1/8$'dir.
:::

::: hint exr:wpg-compute-name
Cevaplar, kare bir kafesin $(-1, 0)$, $(0, 1)$ indirgenmiş tabanıyla p4g ve altıgen bir kafesin $(1, 0)$, $(-1/2, \sqrt{3}/2)$ indirgenmiş tabanıyla p31m'dir. Sonuncusunda $(S_0, (0, 1/2))$, eşleme yoluyla $R_{\pi/2}$ dönmesini $(0, 1/2)$ çevresindeki bir dönmeye götürür ve $R_{\pi/2}$ ile bu dönmenin çarpımı $(-1/2, -1/2)$ ötelemesidir. Bu öteleme $\mathbb{Z}^2$ içinde değildir.
:::

::: hint exr:wpg-fedorov
Makale Rusçadır. [@schattschneider1978], tarihçeyi ve adların çeşitli gösterimlerdeki bir tablosunu verir.
:::

::: hint exr:wpg-polya-motif
Sabitleyeni aşikâr olmayan noktalar her hücrede sonlu sayıda ayna ve dönme merkezi üzerinde yer alır, bu yüzden çoğu noktanın sabitleyeni aşikârdır. Desenin bir simetrisi, $P$ noktasındaki motifi bir $g(\text{motif})$ motifine götürür ve motifin simetrisi yoktur.
:::

::: hint exr:wpg-full-symbols
pmg için tam simge p2mg'dir. Rakamdan sonraki her konum, hücrenin bir doğrultusunu temsil eder.
:::

::: hint exr:wpg-cost-list
Bir yıldızın bedeli $1$, her rakamın bedeli en az $1/4$'tür, bu yüzden bir sözcükte yıldızlar ve çarpılar birlikte en çok iki tanedir ya da bir tane $\mathrm{o}$ bulunur. Sonra bedeli $2$'ye tamamlayabilecek rakamları sıralayın: yıldızsız sözcük için $(n - 1)/n$ bedellerinin toplamı $2$ olmalıdır.
:::
