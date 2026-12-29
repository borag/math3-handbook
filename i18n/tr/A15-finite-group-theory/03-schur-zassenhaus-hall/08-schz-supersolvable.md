---
title: Ana seriler ve süperçözülebilir gruplar
source: content/A15-finite-group-theory/03-schur-zassenhaus-hall/08-schz-supersolvable.md
source_hash: "6e7a5b89"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu bölümün ispatları minimal normal alt gruplar üzerinden yukarı çıktı. Bunu $G$'ye ulaşana kadar yaparsak, her üyesi bütün grupta normal olan bir seri elde ederiz. Adımlarının büyüklükleri çözülebilir grupları sınıflandırır. Bütün adımlar olabildiğince küçükse maksimal alt gruplar olabildiğince büyüktür.

## Ana seriler

::: definition def:schz-chief (Ana seri) {lean="none: not in Mathlib"}
Sonlu bir $G$ grubunun **ana seri**si (chief series), $G$'nin normal alt gruplarından oluşan öyle bir $1 = G_0 < G_1 < \dots < G_n = G$ serisidir ki $G$'nin, $G_{i-1}$ ile $G_i$ arasında ikisinden de farklı hiçbir normal alt grubu yoktur. $G_i/G_{i-1}$ bölüm gruplarına serinin *ana çarpanları* denir.
:::

Demek ki $G_i/G_{i-1}$, $G/G_{i-1}$'in bir minimal normal alt grubudur. @thm:prim-minimal-normal gereğince bir ana çarpan, birbirine izomorf basit grupların bir çarpımıdır. Çözülebilir bir grupta elemanter değişmeli bir $p$-grubudur. $G$ sonlu olduğundan $G$'nin normal alt gruplarının her serisi bir ana seriye inceltilebilir. Bir bileşim serisinde $G_{i-1}$ yalnızca $G_i$'de normaldir, dolayısıyla çarpanları daha küçük olabilir. $S_4$ için $1 < V_4 < A_4 < S_4$, çarpanları $V_4$, $\mathbb{Z}/3$ ve $\mathbb{Z}/2$ olan bir ana seridir. Bir bileşim serisinin çarpanları ise $\mathbb{Z}/2$, $\mathbb{Z}/2$, $\mathbb{Z}/3$ ve $\mathbb{Z}/2$'dir. Jordan-Hölder teoremi ana seriler için de geçerlidir, dolayısıyla $G$'nin iki ana serisinin çarpanları, sıra ve izomorfizma farkıyla aynıdır [@huppert1967, Bölüm I]. Buna ihtiyacımız yoktur.

## Süperçözülebilir gruplar

::: definition def:schz-supersolvable (Süperçözülebilir grup) {lean="none: not in Mathlib"}
Sonlu bir $G$ grubunun, $G$'nin normal alt gruplarından oluşan ve her $G_i/G_{i-1}$ bölüm grubu devirli olan bir $1 = G_0 \le G_1 \le \dots \le G_n = G$ serisi varsa $G$'ye **süperçözülebilir grup** (supersolvable group) denir.
:::

Çözülebilir gruplardan farkı yaratan, her $G_i$'nin yalnızca $G_{i+1}$'de değil $G$'de normal olması koşuludur. Süperçözülebilir grupların bölüm grupları, serinin görüntüleriyle, süperçözülebilirdir.

::: proposition prop:schz-chief-prime (Küçük ana çarpanlar) {lean="none: not in Mathlib"}
Sonlu bir $G$ grubu, ancak ve ancak $G$'nin her ana serisindeki her ana çarpanın mertebesi asalsa süperçözülebilirdir.
:::

::: proof
Bir ana serinin çarpanlarının mertebeleri asalsa $G$, tanım gereği süperçözülebilirdir. Tersine $G$, tanımdaki gibi bir $G_0, \dots, G_n$ serisiyle süperçözülebilir olsun. $G$'nin bölüm grupları süperçözülebilirdir, dolayısıyla $G$'nin bir $N$ minimal normal alt grubunun mertebesinin asal olduğunu göstermek yeter. $i$, $N \cap G_i \ne 1$ olan en küçük indeks olsun. $N \cap G_i$ grubu $G$'de normaldir, dolayısıyla $N$'dir ve $N \le G_i$ olur. $N \cap G_{i-1} = 1$ olduğundan $N$ grubu $G_i/G_{i-1}$'in bir alt grubuna izomorftur. Demek ki $N$ devirlidir. $|N|$'yi bölen bir $p$ asalı için $N$'nin mertebesi $p$ olan alt grubu $N$'de karakteristiktir. Demek ki $G$'de normaldir ve $N$'dir.
:::

Her nilpotent grup süperçözülebilirdir. Böyle bir grubun merkezî bir serisi vardır ve merkezî bir serinin iki komşu üyesi arasındaki her alt grup $G$'de normaldir. Demek ki seri, adımlarının mertebesi asal olacak biçimde inceltilebilir. @fig:schz-supersolvable, grup sınıflarını her boşluk için bir örnekle gösterir.

::: figure fig:schz-supersolvable {fig=a15-schz-supersolvable width=0.9}
Sonlu grupların altı sınıfı, her biri bir sonrakinin içinde. Her halkadaki grup bu sınıftadır ve daha küçük sınıflarda değildir.
:::

$A_4$ grubu süperçözülebilir değildir, çünkü $V_4$, mertebesi 4 olan bir minimal normal alt gruptur. Bu grubun indeksi 4 olan bir maksimal alt grubu da vardır: bir noktanın sabitleyeni. Sonraki teorem bu iki olgunun birbirine bağlı olduğunu söyler.

## Huppert teoremi

İki küçük gözlem gerekiyor. $N$, $G$'nin bir minimal normal alt grubu ve $W \trianglelefteq G$, $N \cap W = 1$ olsun. O zaman $NW/W \cong N$, $G/W$'nin bir minimal normal alt grubudur. Çünkü $X$, $G$'de normal ve $W \le X \le NW$ ise @lem:schz-dedekind gereğince $X = W(N \cap X)$ olur; $N \cap X$ de $1$ ya da $N$'dir. İkinci gözlem, doğrusal dönüşümler üzerine bir lemmadır.

::: lemma lem:schz-scalars (Mertebesi $p - 1$'i bölen, birbiriyle değişmeli dönüşümler) {lean="none: not in Mathlib"}
$N$, $G$'nin bir minimal normal alt grubu ve elemanter değişmeli bir $p$-grubu olsun. $G/C_G(N)$ değişmeli ise ve bütün $x$ elemanları için $x^{p-1} = 1$ ise $|N| = p$ olur.
:::

::: proof
$B = G/C_G(N)$ grubu, $\mathbb{F}_p$ üzerindeki $N$ vektör uzayı üzerinde birbiriyle değişmeli olan doğrusal dönüşümlerle etki eder. $x \in B$ olsun. $X^{p-1} - 1$ polinomu, $c \in \mathbb{F}_p$, $c \ne 0$ olan $X - c$'lerin çarpımıdır. Demek ki $N$ üzerinde $\prod_c (x - c) = 0$ olur ve $x - c$'lerden en az biri birebir değildir. Böylece $x$'in bir $c \in \mathbb{F}_p$ özdeğeri vardır. Dönüşümler birbiriyle değişmeli olduğundan $B$'nin bütün elemanları bunun özuzayını kendisine gönderir. Demek ki bu özuzay $G$'nin 1'den farklı bir normal alt grubudur ve $N$'dir. Böylece her $x \in B$ bir skaler olarak etki eder. O zaman $N$'deki her doğru $G$'de normaldir ve $N$ bir doğrudur.
:::

::: theorem thm:schz-huppert (Huppert) {lean="none: not in Mathlib"}
Sonlu bir grup, ancak ve ancak maksimal alt gruplarının her birinin indeksi asalsa süperçözülebilirdir.
:::

::: proof
*Süperçözülebilir gruplar.* $G$ süperçözülebilir ve $M$ bir maksimal alt grup olsun. $|G|$ üzerinde tümevarım kullanıyoruz. $N$, $G$'nin bir minimal normal alt grubu olsun. @prop:schz-chief-prime gereğince mertebesi bir asaldır. $N \le M$ ise $M/N$, süperçözülebilir $G/N$ grubunun bir maksimal alt grubudur ve tümevarımla indeksi asaldır. Değilse $G = NM$ ve $|G : M| = |N : N \cap M| = |N|$ olur.

*Karşıt.* $G$'nin her maksimal alt grubunun indeksi asal olsun. $|G|$ üzerinde tümevarım kullanıyoruz ve $G \ne 1$ olsun. Varsayım $G$'nin bütün bölüm grupları için de geçerlidir, dolayısıyla her $N \ne 1$ normal alt grubu için $G/N$ süperçözülebilirdir. $N$'nin mertebesi asalsa $G$ de süperçözülebilirdir. Demek ki plan, mertebesi asal olan bir minimal normal alt grup bulmaktır. En büyük asala bakıyoruz.

*Adım 1.* $p$, $|G|$'yi bölen en büyük asal ve $P$ bir Sylow $p$-alt grubu olsun. $P$'nin $G$'de normal olduğunu öne sürüyoruz. Değilse $N_G(P)$ bir $M$ maksimal alt grubunun içindedir ve $|G : M| = q$ bir asaldır. $N_M(P) = N_G(P)$ olur. @thm:syl-third gereğince $|G : N_G(P)|$ ve $|M : N_G(P)|$ sayılarının ikisi de $p$ modülünde 1'dir. Birincisi ikincinin $q$ katıdır, dolayısıyla $q$, $p$ modülünde 1'dir. O zaman $q > p$ olur; bu, $p$'nin seçimine aykırıdır.

*Adım 2.* $N \le P$, $G$'nin bir minimal normal alt grubu olsun. @lem:pgrp-basic gereğince $N \cap Z(P) \ne 1$'dir. $N \cap Z(P)$ grubu $G$'de normaldir, dolayısıyla $N \le Z(P)$ olur. $|N| = p$ olduğunu gösteriyoruz. $\Phi = \Phi(P)$ olsun. Bu grup $P$'de karakteristiktir, dolayısıyla $G$'de normaldir.

*Durum A: $N \le \Phi$.* $G/\Phi$ grubu tümevarımla süperçözülebilirdir. Demek ki $G$'nin, $|P_i/P_{i-1}| = p$ olan $\Phi = P_0 < P_1 < \dots < P_r = P$ normal alt grupları vardır. $G$ grubu her $P_i/P_{i-1}$ üzerinde eşlemeyle etki eder. $K$, bunların hepsi üzerinde birim dönüşüm olarak etki eden elemanların alt grubu olsun. Mertebesi $p$ olan bir grubun otomorfizma grubu, mertebesi $p - 1$ olan bir devirli gruptur. Demek ki $G/K$ değişmelidir ve bütün $x$ elemanları için $x^{p-1} = 1$ olur. $K$'nin $N$'yi merkezlediğini öne sürüyoruz. O zaman @lem:schz-scalars $|N| = p$ verir.

$K$'nin her elemanı, kendisinin iki kuvvetinin çarpımıdır; birinin mertebesi $p$'nin bir kuvveti, öbürününki $p$ ile aralarında asaldır. Birincisi $P$'dedir, dolayısıyla $N \le Z(P)$'yi merkezler. $x$ ikincisi olsun. $P/\Phi$ vektör uzayı üzerinde, $(x - 1)^r = 0$ olan bir doğrusal dönüşüm olarak etki eder. Böylece $p^s \ge r$ ise $P/\Phi$ üzerinde $x^{p^s} - 1 = (x - 1)^{p^s} = 0$ olur. $x$'in mertebesi $p$ ile aralarında asaldır, dolayısıyla $x$, $P/\Phi$ üzerinde birim dönüşüm olarak etki eder. @thm:pgrp-coprime-automorphism gereğince $x$, $P$'yi, dolayısıyla $N$'yi merkezler.

*Durum B: $N \not\le \Phi$.* O zaman $N \cap \Phi = 1$ olur. $P/\Phi$ üzerindeki eşleme etkisinde $P$ her elemanı sabit bırakır, çünkü $P/\Phi$ değişmelidir. Demek ki $P/\Phi$, $G/P$'nin $\mathbb{F}_p$ üzerinde bir temsilidir. $G/P$'nin mertebesi $p$ ile aralarında asaldır. Maschke teoremi, @thm:msk-maschke, gereğince $N\Phi/\Phi$ alt uzayının değişmez bir $W/\Phi$ tümleyeni vardır. Demek ki $W$, $G$'de normaldir ve $NW = P$ ile $N\Phi \cap W = \Phi$ olur. Böylece $N \cap W \le N \cap \Phi = 1$ olur.

$W \ne 1$ ise $G/W$ tümevarımla süperçözülebilirdir ve $N \cong NW/W$ onun minimal normal alt gruplarından biridir. Demek ki $|N| = p$ olur.

$W = 1$, yani $P = N$ olsun. $G = N$ ise $G$ değişmeli ve basittir, dolayısıyla mertebesi $p$'dir. Değilse $R/N$, süperçözülebilir $G/N$ grubunun bir minimal normal alt grubu olsun. Mertebesi bir $r$ asalıdır ve $N$, $G$'nin bir Sylow alt grubu olduğundan $r \ne p$'dir. $R_0$, $R$'nin bir Sylow $r$-alt grubu olsun; yani $R = NR_0$'dır. $R_0$, $G$'de normalse $G/R_0$, $NR_0/R_0 \cong N$ minimal normal alt grubu bulunan bir süperçözülebilir gruptur ve $|N| = p$ olur. Değilse $N_G(R_0)$ bir $M$ maksimal alt grubunun içindedir. Frattini argümanı $G = R\,N_G(R_0) = N\,N_G(R_0) = NM$ verir. $N \cap M$ grubunu hem $M$ hem de değişmeli $N$ grubu normaller. Demek ki $G$'de normaldir ve $N$ değildir. Böylece $N \cap M = 1$ olur ve $|N| = |G : M|$ bir asaldır.
:::

::: example ex:schz-huppert ($S_4$'ün maksimal alt grupları)
$S_4$'ün maksimal alt grupları, indeksi 2 olan $A_4$, indeksi 3 olan üç $D_4$ grubu ve indeksi 4 olan dört $S_3$ grubudur. Sonuncular $S_4$'ün süperçözülebilir olmadığını gösterir. $S_3 \times D_5$'te $1 < \mathbb{Z}/3 < \mathbb{Z}/15$ alt grupları normaldir ve $\mathbb{Z}/2 \times \mathbb{Z}/2$ bölüm grubu değişmelidir. Demek ki $S_3 \times D_5$ süperçözülebilirdir ve maksimal alt gruplarının indeksleri 2, 3 ve 5'tir.
:::

::: check chk:schz-supersolvable
1. $\mathrm{SL}_2(3)$'ün bir ana serisini bulun. Bu grup süperçözülebilir midir?
2. $p < q$ asalları için mertebesi $pq$ olan her grubun süperçözülebilir olduğunu gösterin.
3. $G$ süperçözülebilir olsun ve $p$, $|G|$'yi bölen en büyük asal olsun. $G$'nin mertebesi $p$ olan bir normal alt grubu olduğunu gösterin.
:::
