---
title: Teorem
source: content/A15-finite-group-theory/10-onan-scott/08-onan-theorem.md
source_hash: "be0bf406"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Artık beş tipimiz var: afin, hemen hemen basit, köşegen, çarpım ve burulmuş çelenk. Her biri, ilkel bir grup için, grubun kaidesi ve etkisiyle tanımlandı. Bu kısımda her sonlu ilkel grubun tam olarak bir tipi olduğunu ispatlıyoruz.

## Çarpım olan bir sabitleyenden koordinatlar

Hâlâ bir adım eksiktir. $N_x$, $N$'nin parçalarının alt gruplarının bir çarpımıysa $X$ üzerinde koordinatlar bulmak istiyoruz. Kısım 10.1'in tahtası bunun nasıl olduğunu gösterir. Orada $N_x = A_4 \times A_4$'tür ve bir hücrenin birinci koordinatı, $A_4$'ün birinci $A_5$ çarpanındaki bir yan kümesidir. Bu koordinat üzerinde etki eden grup $A_5$'ten büyüktür. $G$'nin birinci çarpana yaptığı her şeyden oluşur.

::: lemma lem:onan-coordinates (Koordinatlar) {lean="none: not in Mathlib"}
$G \le \operatorname{Sym}(X)$, kaidesi değişmeli olmayan $N$ olan ilkel bir grup ve $x \in X$ olsun. $l \ge 2$ ile $N = M_1 \times \dots \times M_l$ olduğunu, $G$ ile eşlemenin $M_1, \dots, M_l$'yi geçişli olarak permüte ettiğini ve şunun geçerli olduğunu varsayalım:
$$
N_x = S_1 \times \dots \times S_l , \qquad S_i \le M_i , \qquad 1 \ne S_1 \ne M_1 .
$$ {#eq:onan-stabilizer-product}
$H$ ve $Q$, $N_G(M_1)$ ve $N_{G_x}(M_1)$'in eşleme altında $\operatorname{Aut}(M_1)$'deki görüntüleri ve $Y = H/Q$ olsun. O zaman $H$, $Y$ üzerinde sadık ve ilkel olarak etki eder. Kaidesi $\operatorname{Inn}(M_1) \cong M_1$'dir ve $Q$ noktasının bu kaidedeki sabitleyeni $S_1$'in görüntüsüdür. $G$ grubu, $Y^l$ üzerindeki çarpım etkisinde $\operatorname{Soc}(H)^l \le G' \le H \wr S_l$ ve $\operatorname{Soc}(G') = \operatorname{Soc}(H)^l$ olan bir $G'$ grubuna permütasyon izomorftur.
:::

İspatın iki kısmı vardır. Birincisi, @lem:onan-maximal-invariant lemmasını önce $G$, sonra yine $H$ için kullanarak $H$'yi inceler. İkincisi gömmeyi yazar. Bunun için $G_x$'in, $M_1$'i öbür $M_i$'lere götüren elemanlarını seçeriz.

::: proof
$N$ geçişli olduğundan $G = NG_x$'tir ve $N$ her $M_i$'yi normaller. Demek ki $G_x$, $M_1, \dots, M_l$'yi geçişli olarak permüte eder. $g_iM_1g_i^{-1} = M_i$ ve $g_1 = 1$ olan $g_i \in G_x$'ler seçin. $S_i = N_x \cap M_i$ olduğundan $g_iS_1g_i^{-1} = S_i$ de geçerlidir.

$\pi \colon N_G(M_1) \to H$, $M_1$ üzerindeki etki olsun. $M_1$'in merkezi $1$'dir, bu yüzden $\pi$, $M_1$ üzerinde birebirdir ve $M_1$'i $\pi(M_1) = \operatorname{Inn}(M_1)$ ile özdeşleştiririz. $M_2, \dots, M_l$ grupları $\ker \pi$'dedir, bu yüzden $\pi(N) = M_1$'dir. $N_G(M_1) = N \cdot N_{G_x}(M_1)$'den $H = M_1Q$ elde ederiz.

*Adım 1: yayma.* $R \le M_1$, $Q$-değişmez olsun ve $J = \prod_i g_iRg_i^{-1}$ olsun. $J$'nin $G_x$-değişmez olduğunu iddia ediyoruz. $g \in G_x$ ve $gM_ig^{-1} = M_j$ olsun. O zaman $g_j^{-1}gg_i$, $N_{G_x}(M_1)$'dedir, bu yüzden $R$'yi normaller. Dolayısıyla $g$, $g_iRg_i^{-1}$'i $g_jRg_j^{-1}$'e gönderir.

*Adım 2: $S_1$, $M_1$'in $M_1$'den farklı $Q$-değişmez alt grupları arasında maksimaldir.* $G_x$, $N_x$'i normallediğinden $S_1$, $Q$-değişmezdir. $Q$-değişmez bir $R$ ile $S_1 \le R \le M_1$ olsun. Adım 1'in $J$ grubu $N_x$'i içerir. @lem:onan-maximal-invariant gereğince $J = N_x$ ya da $J = N$'dir, dolayısıyla $R = S_1$ ya da $R = M_1$'dir.

*Adım 3: $H$'nin $R \le S_1$ olan bir $R$ normal alt grubu $1$'dir.* Adım 1'in $J$ grubu $G_x$-değişmezdir. $R$, $M_1$'de normal olduğundan $J$, $N$'de normaldir. Demek ki $J$, $G = NG_x$'te normaldir. $N_x$'in içindedir, bu yüzden $x$'i, dolayısıyla her noktayı sabit bırakır. Demek ki $J = 1$'dir.

*Adım 4: $Q \cap M_1 = S_1$.* $Q \cap M_1$ grubu $Q$-değişmezdir ve $S_1$'i içerir. $S_1$ değilse Adım 2 gereğince $M_1$'dir. O zaman $M_1 \le Q$, $S_1$'i normaller ve $S_1$, $M_1Q = H$'de normaldir. Adım 3 gereğince bu, varsayıma aykırı olarak $S_1 = 1$ verir.

*Adım 5: $H$, $Y$ üzerinde ilkel ve sadıktır.* $H = M_1Q$ olduğundan $M_1$ normal alt grubu $Y$ üzerinde geçişlidir. $Q$ noktasının $M_1$ içindeki sabitleyeni Adım 4 gereğince $S_1$'dir. Adım 2 ve @lem:onan-maximal-invariant gereğince $H$ ilkeldir. $R$ etkinin çekirdeği olsun. O zaman $R \cap M_1$, $H$'de normaldir ve $S_1$'in içindedir, bu yüzden Adım 3 gereğince $1$'dir. Dolayısıyla $R$, $M_1$ ile değişmelidir (@lem:sdp-commute). $M_1$'in, bütün $c_t$'lerle değişmeli olan bir $\alpha$ otomorfizması @eq:gfit-inner-conjugate gereğince $c_{\alpha(t)} = c_t$'yi sağlar, bu yüzden $\alpha = 1$'dir. Demek ki $C_H(M_1) = 1$ ve $R = 1$'dir.

*Adım 6: $\operatorname{Soc}(H) = M_1$.* $H$'nin, $M_1$'in içinde olmayan bir minimal normal alt grubu $M_1$ ile değişmeli olurdu ve $C_H(M_1) = 1$'dir. Demek ki $\operatorname{Soc}(H) \le M_1$'dir. $M_1$'in bir normal alt grubu olarak, $M_1$'in bazı basit çarpanlarının bir çarpımıdır. Öbür çarpanların çarpımı da $H$'de normaldir. $1$ olmasaydı $H$'nin, kaidenin dışında bir minimal normal alt grubunu içerirdi. Demek ki $\operatorname{Soc}(H) = M_1$'dir.

*Adım 7: gömme.* $g \in G$ için $\sigma \in S_l$, $gM_ig^{-1} = M_{\sigma(i)}$ olan permütasyon olsun. Şu eleman
$$
u_i(g) = g_i^{-1} \, g \, g_{\sigma^{-1}(i)}
$$ {#eq:onan-embedding-entry}
$M_1$'i $M_{\sigma^{-1}(i)}$'ye, sonra $M_i$'ye, sonra yeniden $M_1$'e gönderir. Demek ki $N_G(M_1)$'dedir. Şöyle tanımlayın:
$$
\Phi(g) = \big(\pi(u_1(g)), \dots, \pi(u_l(g))\big) \, \sigma \ \in \ H \wr S_l .
$$ {#eq:onan-embedding-map}
$h \in G$'nin permütasyonu $\rho$ olsun. $\Phi(g)\Phi(h)$'nin $i$ yerindeki terimi $\pi(u_i(g)) \, \pi(u_{\sigma^{-1}(i)}(h))$'dir. İki argümanın çarpımı şudur:
$$
g_i^{-1} \, g \, g_{\sigma^{-1}(i)} \cdot g_{\sigma^{-1}(i)}^{-1} \, h \, g_{\rho^{-1}\sigma^{-1}(i)} = g_i^{-1} \, gh \, g_{(\sigma\rho)^{-1}(i)} = u_i(gh) .
$$
Demek ki $\Phi$ bir homomorfizmadır. $\Phi(g) = 1$ ise $\sigma = 1$'dir ve her $g_i^{-1}gg_i$, $M_1$'i merkezler. Demek ki $g$ bütün $M_i$'leri merkezler ve @prop:onan-embedding gereğince $g \in C_G(N) = 1$'dir. Dolayısıyla $\Phi$ birebirdir. $m_i \in M_i$ olan $n = m_1 \cdots m_l$ için $i$ yerindeki terim $g_i^{-1}m_ig_i \in M_1$'dir. Demek ki $\Phi(N) = M_1^l = \operatorname{Soc}(H)^l$'dir.

*Adım 8: etki.* $G' = \Phi(G)$ ve $y = (Q, \dots, Q) \in Y^l$ olsun. $g \in G_x$ için bütün $u_i(g)$'ler $N_{G_x}(M_1)$'dedir, bu yüzden $\Phi(g)$, $y$'yi sabit bırakır. $\Phi(N) = M_1^l$ grubu $Y^l$ üzerinde geçişlidir ve $|Y| \ge 2$'dir. Demek ki $y$'nin $G'$ içindeki sabitleyeni $G'$ değildir ve $\Phi(G_x)$'i içerir. $G_x$, $G$'de maksimal olduğundan sabitleyen $\Phi(G_x)$'tir. @prop:prim-cosets gereğince $G$'nin $X$ üzerindeki etkisi ve $G'$'nün $Y^l$ üzerindeki etkisi, ikisi de $G_x$'in yan kümeleri üzerindeki etkidir. Demek ki denktirler ve $G'$'nün kaidesi $\Phi(N)$'dir.
:::

Adım 4, $S_1 \ne 1$'i kullanır. Düzenli bir $N$ için kuruluş yine bir $H$ grubu verir, ama $Q \cap M_1$ bütün $M_1$ olabilir. Bu, @ex:onan-twisted-a6 örneğinde olur; orada $H = Q$'dur ve $Y$ tek bir noktadır.

## İfade ve ispat

::: theorem thm:onan-scott (O'Nan-Scott) {lean="none: not in Mathlib"}
$X$ sonlu bir küme, $G \le \operatorname{Sym}(X)$ ilkel bir grup, $N = \operatorname{Soc}(G)$ ve $x \in X$ olsun. O zaman $G$'nin tipi, tablodaki beş tipten tam olarak biridir.

| Tip | $N$ kaidesi | $N_x$ sabitleyeni | $\lvert X \rvert$ derecesi |
| --- | --- | --- | --- |
| 1. Afin | $(\mathbb{Z}/p)^d$ | $1$ | $p^d$ |
| 2. Hemen hemen basit | $T$ | $T_x \ne T$ | $\lvert T : T_x \rvert$ |
| 3. Köşegen | $T^k$, $k \ge 2$ | tam köşegen alt grup, $\cong T$ | $\lvert T \rvert^{k-1}$ |
| 4. Çarpım | $T^k$, $k = lm$, $l \ge 2$ | $S^l$; burada $1 \ne S < T^m$ | $\lvert T^m : S \rvert^l$ |
| 5. Burulmuş çelenk | $T^k$, $k \ge 2$ | $1$ | $\lvert T \rvert^k$ |

Burada $T$, değişmeli olmayan bir basit gruptur. Tip 4'te $S$ grubu, ilkel bir $H$ grubunun $T^m$ kaidesinde bir noktanın sabitleyenidir. Bu $H$ grubu $m = 1$ ise hemen hemen basit tipli, $m \ge 2$ ise köşegen tiplidir.

Schreier sanısını varsayın. O zaman ayrıca tip 2'de $T_x \ne 1$, tip 5'te $k \ge 6$'dır.
:::

Bu, **O'Nan-Scott teoremi**dir (O'Nan-Scott theorem). İspat, $N_x$'in Kısım 10.2'deki üç biçimini izler. $N_x = 1$ ise tip burulmuş çelenktir. $N_x \ne 1$ ise ve $N_x$ çarpanlar üzerine örten değilse bir çarpımdır ve @lem:onan-coordinates lemmasını kullanırız. Örtense Scott lemması bloklar verir. Bir blok köşegen tipe, birkaç blok yeniden lemmaya götürür. @fig:onan-types soruların sırasını gösterir.

::: proof
$N$ değişmeliyse $G$ tanım gereği afin tiplidir ve $N$ düzenlidir. Bundan sonra $N = T_1 \times \dots \times T_k$ ve $T_i \cong T$ değişmeli olmayan basit gruplar olsun. $k = 1$ ise $G$ tanım gereği hemen hemen basit tiplidir. $k \ge 2$ olsun. $R_i$, $N_x$'in $T_i$'ye izdüşümünün görüntüsü olsun.

*Durum A: $N_x = 1$.* O zaman $G$ tanım gereği burulmuş çelenk tiplidir.

*Durum B: $N_x \ne 1$ ve en az bir $i$ için $R_i \ne T_i$.* $G$'nin iki minimal normal alt grubu olsaydı @prop:onan-two-minimal gereğince bütün $R_i$'ler $T_i$'ye eşit olurdu. Demek ki $N$ bir minimal normal alt gruptur ve $G$ çarpanları geçişli olarak permüte eder. Kısım 10.2 gereğince bütün $i$'ler için $1 \ne R_i \ne T_i$ olmak üzere $N_x = R_1 \times \dots \times R_k$'dir. @lem:onan-coordinates lemmasını $l = k$, $M_i = T_i$ ve $S_i = R_i$ ile uygularız. $H$ grubunun kaidesi $T_1$'dir, bu yüzden hemen hemen basit tiplidir. Kaidedeki $R_1$ sabitleyeni $1$ değildir, bu yüzden kaide düzenli değildir. Dolayısıyla $G$, $m = 1$ ile çarpım tiplidir.

*Durum C: bütün $i$'ler için $R_i = T_i$.* O zaman $N_x$ bir alt direkt çarpımdır. @lem:onan-scott gereğince çarpanların, $D_j$ tam köşegen alt gruplarıyla $N_x = D_1 \times \dots \times D_r$ olacak biçimde $\Delta_1, \dots, \Delta_r$ bloklarına tek bir bölüntüsü vardır. Bölüntü tektir, bu yüzden $G_x$ blokları permüte eder. Bu etki geçişlidir: $N$ bir minimal normal alt grupsa $G_x$ çarpanlar üzerinde bile geçişlidir, değilse bunu @prop:onan-two-minimal söyler. Demek ki bütün blokların eleman sayısı aynı $m$'dir ve $k = rm$'dir. $N_x \ne N$ olduğundan $m \ge 2$'dir.

*Durum C1: $r = 1$.* O zaman $N_x$, $\alpha_i \colon T \to T_i$ izomorfizmalarıyla $(\alpha_1(t), \dots, \alpha_k(t))$ elemanlarından oluşur. $\alpha_i$'leri $N$'yi $T^k$ ile özdeşleştirmek için kullanırız ve $N_x$, $D$ standart köşegeni olur. $N$ geçişli olduğundan $X$'i $T^k/D$ ile özdeşleştirebiliriz. $G$ grubu $N$'yi normaller, bu yüzden @prop:onan-normalizer gereğince $G \le W(T, k)$'dir. Dolayısıyla $G$ köşegen tiplidir.

*Durum C2: $r \ge 2$.* $M_j$, $i \in \Delta_j$ olan $T_i$'lerin çarpımı olsun. @lem:onan-coordinates lemmasını $l = r$ ve $S_j = D_j$ ile uygularız. Burada $D_1 \ne 1$'dir ve $m \ge 2$ olduğundan $D_1 \ne M_1$'dir. Lemma, kaidesi $M_1 \cong T^m$ olan ilkel bir $H$ grubu verir ve kaidedeki sabitleyen $D_1$ tam köşegen alt grubudur. Durum C1 gereğince $H$ grubu köşegen tiplidir. Demek ki $G$ çarpım tiplidir.

*En çok bir tip.* Kaidesi değişmeli olan tek tip tip 1'dir; $N$'nin değişmeli olmadığı ve $k = 1$ olan tek tip tip 2'dir. Öbürleri için $N_x$'e bakarız. Tip 5'te $1$'dir. Tip 3'te $T$'ye izomorftur. Tip 4'te bir noktanın $\operatorname{Soc}(H)^l$ içindeki sabitleyenidir ve bu, $\operatorname{Soc}(H)$ içindeki $S$ sabitleyeni için $S^l$'dir. Burada $S \ne 1$'dir, çünkü $\operatorname{Soc}(H)$ düzenli değildir. Demek ki $N_x$, aşikâr olmayan $l \ge 2$ grubun bir direkt çarpımıdır ve basit değildir.

Dereceler $|N : N_x|$'tir. Teoremin son cümlesi @prop:onan-inner önermesidir.
:::

::: figure fig:onan-types {fig=a15-onan-types width=0.95}
İspatın soruları bir karar ağacı olarak. Her soru $N \cong T^k$ kaidesi ve $N_x$ sabitleyeni üzerinedir. Sol dal her zaman evet cevabıdır. Beş yaprak beş tiptir.
:::

Sonlu basit grupların sınıflandırılması nerede işe karışır? Yalnızca Schreier sanısı yoluyla, ifadenin son cümlesinde. Beş tipin listesi onu gerektirmez.

$M$ ve $C$ olmak üzere iki minimal normal alt grubu olan bir grupta $N_x$'in bloklarının eleman sayısı 2'dir (@prop:onan-two-minimal). $M$ basitse bir blok vardır ve $G$, $k = 2$ ve $1$ üst grubuyla köşegen tiplidir. Değilse birkaç blok vardır ve $G$ çarpım tiplidir. O durumda $H$, kaidesi $T^2$ olan köşegen tipli bir gruptur.

## Hangi tipler hangi derecelerde ortaya çıkar

Her tip hangi derecelerde ortaya çıkar? 1000 derecesine kadar bunu teorem ve kısa bir hesap cevaplar, bkz. @fig:onan-degrees.

- *Afin*: her $n = p^d$ asal kuvveti için $\mathrm{AGL}_d(p)$ grubu vardır. 1000'e kadar 193 asal kuvveti vardır.
- *Hemen hemen basit*: her $n \ge 5$ için $S_n$ vardır. $n \le 4$ için böyle bir grup yoktur, çünkü $S_4$ çözülebilirdir.
- *Köşegen*: derece $|T|^{k-1}$'dir ve $|T|^2 \ge 3600$'dür. Demek ki $k = 2$'dir ve derece, değişmeli olmayan bir basit grubun mertebesidir. 1000'e kadar bu mertebeler 60, 168, 360, 504 ve 660'tır. Kısım 4.7 bu klasik sonucu ifade eder; onu bu kitapta ispatlamıyoruz [@burnside1895].
- *Çarpım*: derece $l \ge 2$ olmak üzere $|Y|^l$'dir. $H$ köşegen tipliyse $|Y| \ge 60$ ve $|Y|^2 \ge 3600$'dür. Demek ki $H$ hemen hemen basittir ve $|Y| \ge 5$'tir. Tersine, her $m \ge 5$ için $S_m \wr S_l$'nin derecesi $m^l$'dir. Bu 32 sayı verir: $m \ge 5$ ve $l \ge 2$ olan $m^l$ kuvvetleri.
- *Burulmuş çelenk*: derece $|T|^k \ge 60^2$'dir. 1000'e kadar hiç yoktur ve bu, hiçbir sanı gerektirmez.

::: figure fig:onan-degrees {fig=a15-onan-degrees width=0.95}
1000'e kadar, her tipin ilkel bir grubunun bulunduğu dereceler. Her işaret bir derecedir. Hemen hemen basit tip için işaretler, 5'ten başlayarak bütün çizgiyi doldurur. Burulmuş çelenk tipinin çizgisi boştur.
:::

$n$ ne bir asal, ne $l \ge 2$ olan bir $m^l$ kuvveti, ne de bir basit grubun mertebesiyse yalnızca hemen hemen basit tip olanaklıdır. Demek ki ilkel grupların bir listesinin zor kısmı, hemen hemen basit grupların maksimal alt gruplarının listesidir.

::: check chk:onan-theorem
1. Derecesi 60 olan ilkel bir grup için hangi tipler olanaklıdır? Derecesi 49 olan için hangileri?
2. Derecesi $3600$ olan ilkel bir grubun kaidesi $A_5^4$'tür. Tipini ve $k$, $l$ ve $m$ sayılarını bulun.
3. Çözülebilir ilkel bir grubun tipi hangileri olabilir?
:::
