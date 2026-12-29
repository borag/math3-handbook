---
title: "Çözümler"
source: content/F13-proof-theory/11-predicativity/solutions.md
source_hash: "5ec7c578"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:pdic-opening

1. $\omega^{\varepsilon_0 \cdot 2 + 1} = \omega^{\varepsilon_0} \cdot \omega^{\varepsilon_0} \cdot \omega = \varepsilon_0^2 \cdot \omega$.
2. Bütün elemanlar $\varepsilon_0$'a eşittir, çünkü $\omega^{\varepsilon_0} = \varepsilon_0$'dır. Sabit noktanın üstünde, örneğin $\varepsilon_0 + 1$ ile başlamak gerekir.
3. Bir $\varepsilon_\alpha$ ordinali $\omega$'nın bir kuvvetidir. Ama $\varepsilon_0 \cdot 2 = \omega^{\varepsilon_0} \cdot 2$'nin Cantor normal biçiminde iki terim vardır. $\omega^{\varepsilon_0 \cdot 2} = \varepsilon_0^2 > \varepsilon_0 \cdot 2$ de hesaplanabilir.
:::

::: answer chk:pdic-veblen

1. $\varphi_0(\varphi_2(3)) = \varphi_2(3) < \varphi_1(\varphi_2(3) + 1)$. İlk ikisi eşittir, çünkü $\varphi_0$, $\varphi_2$'nin değerlerini yerinden oynatmaz. Üçüncüsü $\varphi_1(\varphi_2(3)) = \varphi_2(3)$'ten büyüktür.
2. $\varphi_1(\varphi_2(\beta)) = \varphi_2(\beta)$'dır. Demek ki bunlar, $\varphi_3(0)$'ın altındaki $\varphi_2(\beta)$ değerleridir. Bunlar $\beta < \varphi_3(0)$ olan $\varphi_2(\beta)$'lardır, çünkü $\varphi_2(\varphi_3(0)) = \varphi_3(0)$'dır.
3. $\varepsilon_{\omega} = \varphi_1(\omega)$, $\Gamma_0$'ın altındadır, $\varepsilon_{\omega} + 5$ de öyledir. @prop:pdic-gamma-closed gereğince $\varphi$'nin bu iki ordinaldeki değeri de $\Gamma_0$'ın altındadır.
:::

::: answer chk:pdic-codes

1. Birincisi $\varphi_1(1 + 1 + 1)$'dir, çünkü $\varphi_0$ onu yerinden oynatmaz. $\varepsilon_0^2 = \omega^{\varepsilon_0 \cdot 2}$'nin kodu $\varphi_0(\varphi_1(0) + \varphi_1(0))$'dır. Üçüncüsü zaten bir koddur: $\varphi_2(\varphi_1(1 + 1 + 1 + 1 + 1))$. Argüman tek bir terimdir, ama indisi olan 1, 2'den küçüktür.
2. Birincisi kural 1'i bozar, çünkü argüman, indisi daha büyük olan tek bir terimdir. İkincisi kural 2'yi bozar: Bu, $1 + \omega$'dır ve terimleri artar.
3. İndisler $1 < 2$'dir. Demek ki $\varphi_0(\varphi_2(0) + 1)$ ile $\varphi_2(1)$'i karşılaştırın. İndisler $0 < 2$'dir. Demek ki $\varphi_2(0) + 1$ ile $\varphi_2(1)$'i karşılaştırın. Birinci terimlerin indisi aynıdır ve $0 < 1$'dir. Cevap $<$ olur.
:::

::: answer chk:pdic-girard-hirst

1. 1, 3 ve 4 sayıları aşama 4'te doğrudur. Sıralama $0 < 2 < 4 < 3 < 1$'dir.
2. $a_3 = \omega^T \cdot 2 + \omega^{(1, 0)} \cdot 2 + \omega^{(3, 1)}$ ve $a_4 = \omega^T \cdot 2 + \omega^{(1, 0)} \cdot 2 + \omega^{(3, 0)} \cdot 6 + \omega^{(4, 1)}$.
3. “$n$ sayısı doğrudur” bütün sonraki aşamalardan söz eder. Bu bir $\Pi^0_1$ formülüdür ve $\mathsf{RCA}_0$'da doğru sayıların kümesi bulunmayabilir. Demek ki teoride bunların üzerinden yürünemez. Azalan dizi ilkeden, $\omega^{X'}$ yoluyla gelir.
:::

::: answer chk:pdic-ramified

1. En büyük indis 3'tür, dolayısıyla düzey 3'tür. $\exists Y^1 \, \neg Y^1(1)$ parçasının rankı $\omega$'dır ve $\vee$ ile $\omega + 1$ elde ederiz. Formülün tamamının rankı $\max(\omega \cdot 3, \omega + 2) = \omega \cdot 3$'tür.
2. Düzeyi sonlu olan bütün kümeler. Rank $\max(\omega \cdot \omega, 1) = \omega^2$'dir.
3. $B$, düzeyi 0 olan kümeler üzerinde bir niceleyiciyle tanımlanmıştı ve $B$'nin düzeyi 1'dir. Demek ki kendisinden söz etmez. $\exists Y^2$ niceleyicisi sonra gelir ve daha önce var olan şeyler üzerinde değişir.
:::

::: answer chk:pdic-elimination

1. $\omega \cdot 2 = \omega + \omega^1$'dir. Demek ki $\gamma = 1$ ile iki adım $\varphi_1(\varphi_1(\varepsilon_0)) = \varepsilon_{\varepsilon_{\varepsilon_0}}$ yüksekliğini verir.
2. Son satırlarda, kesmeden sonraki yükseklik için. Orada $\varphi_{\delta}(\varphi_{\gamma}(\alpha)) = \varphi_{\gamma}(\alpha)$ kullanılır. $\delta$ indisi kesmenin rankına bağlıdır ve $\gamma$'nın altındaki herhangi bir ordinal olabilir.
3. Düzeyi $\delta$ olan bir $A$ kümesiyle yazılan bir $F(A)$ örneğinin rankı $\omega \cdot \delta$ ya da daha büyük olabilir ve bu, $\forall X^{\delta} F$'nin rankı kadar ya da ondan büyük olabilir. O zaman yeni kesmeye izin yoktur.
:::

::: answer chk:pdic-gamma

1. $\rho = \omega = 0 + \omega^1$'dir. Kesmesiz yükseklik $\varphi_1(\varepsilon_0) = \varepsilon_{\varepsilon_0}$'dır ve tip en çok $2^{\varepsilon_{\varepsilon_0}} = \varepsilon_{\varepsilon_0}$'dır.
2. $\{ x : X(x) \}$ kümesinin düzeyi 0'dır. Demek ki @eq:pdic-inversion, aynı $\alpha$ ve $\rho$ ile $\vdash^{\alpha}_{\rho} \mathrm{TI}_\sqsubset(X)$ verir ve tanımın özellik 2'si uygulanır.
3. Hayır. Feferman ve Schütte'nin teoremi onların kendi sistemleri hakkındadır, ulaşılabilir ordinaller ise başka biçimde tanımlanmıştır. Bu, bizim modelimizin onların sistemlerinden daha zayıf olduğunu gösterirdi.
:::

::: answer chk:pdic-kruskal

1. Evet, iki yolla. Kök köke gitmelidir, çünkü başka hiçbir düğümün altında iki düğüm yoktur. O zaman öbür iki düğüm, sıralarıyla, iki daldan birine gider.
2. Beş yapraklı bir kökün ordinali $F_4(0, 0) = \varphi_0(0) = 1$'dir. İkinci ağacın ordinali $1 + 1 = 2$'dir.
3. $w_0, w_1, \dots$ sözcüklerinin harfleri farklı $T_i$ ağaçlarından gelir. Higman lemması, bütün bu harfleri içeren tek bir iyi ön sıralama gerektirir.
:::

::: answer chk:pdic-computing

1. $\varepsilon_0$, $\varepsilon_1$, $\varphi_2(0)$, $\varphi_{\omega}(0)$ ve $\varphi_{\varepsilon_0}(0)$: indisi 0'ın üstünde olan tek bir terimden oluşan kodlar.
2. $E(x, y)$ değeri, $y$'nin $d$ çocukları için $E(x, d)$'yi ve iki düğümün çocukları için $E(c, d)$'yi kullanır. $E(x, y)$ doldurulurken bütün bu değerlerin elde olması gerekir.
3. İki ağaç da, bir yaprağı ve iki düğümlü bir dalı olan kök olsun. $S$'de yaprak önce, $T$'de dal önce gelirse yaprak dalı alır ve $S$'nin dalı için hiçbir şey kalmaz.
:::

## Alıştırmalar

::: solution exr:pdic-sort
$\omega^{\varepsilon_0 + 1} < \varepsilon_0^2 < \varepsilon_1 < \varphi_2(0)$. Kodlar $\varphi_0(\varphi_1(0) + 1)$, $\varphi_0(\varphi_1(0) + \varphi_1(0))$, $\varphi_1(1)$ ve $\varphi_2(0)$'dır. İlk ikisi, üsleri $\varepsilon_0 + 1 < \varepsilon_0 \cdot 2$ olan $\omega$ kuvvetleridir. İkincisinin üssü $\varepsilon_1$'in altındadır, dolayısıyla kuvvet de öyledir. Ayrıca $\varphi_1(1) < \varphi_1(\varphi_2(0)) = \varphi_2(0)$'dır.
:::

::: solution exr:pdic-normal-forms

1. $\omega^{\omega^{\varepsilon_2}} = \varepsilon_2$'dir ve kodu $\varphi_1(1 + 1)$'dir.
2. $\omega^{\varepsilon_0} = \varepsilon_0$'dır ve $\omega$, $\varepsilon_0$'ın önünde yok olur. Kod $\varphi_1(0) + \varphi_1(0)$'dır.
3. $c$, $\varphi_1(\varphi_3(1) + \varphi_1(0))$ olsun. Bu bir terimdir, çünkü argümanı iki terimin toplamıdır. $\varphi_0$'ın bir sabit noktasıdır, dolayısıyla $\omega$ ile çarpım $\omega^{c + 1}$'dir ve kodu $\varphi_0(c + 1)$'dir.
:::

::: solution exr:pdic-tree-pairs

1. Evet. Yaprak yaprağa gider. İki yapraklı çocuk, iki yapraklı toruna gider. $S$'nin bir ayrıtı iki ayrıtlı bir yola dönüşür.
2. Hayır. $S$'nin kökü $T$'nin köküne giderse $S$'nin iki dalı $T$'nin farklı çocuk alt ağaçlarına gitmelidir. Bir dalın iki düğümü vardır ve yaprağa sığmaz. $S$'nin kökü $T$'nin kökünün altına giderse $S$, üç yapraklı yıldızın içindedir. Onun merkezinin altında ayrıtı olan bir yol yoktur, dolayısıyla hiçbir dal sığmaz.
:::

::: solution exr:pdic-rank
$C$'yi yalnızca $x = 0$ sağlar. $x \ne 0$ ise $\{ x \}$ kümesi $x$'i içerir, 0'ı içermez. $C(x)$ formülünün rankı $\omega$'dır. Ok 1 ekler, $\forall x$ de 1 ekler, dolayısıyla cümlenin rankı $\omega + 2$'dir. $x = 5$ için $A = \{ y : y = 5 \}$ alın. Örnek $5 = 5 \rightarrow 0 = 5$'tir; yanlıştır ve rankı 1'dir. $\{ x : C(x) \}$ kümesinin düzeyi 1'dir, dolayısıyla $X^1$'in yerine konamaz. $X^2$'nin yerine konabilir.
:::

::: solution exr:pdic-epsilon-table
$\beta$ üzerinde tümevarımla. $\varphi_1$ fonksiyonu $\xi \mapsto \omega^\xi$'nin sabit noktalarını listeler. Birincisi $\varepsilon_0 = e_0$'dır (@prop:oar-epsilon-zero).

$\varphi_1(\beta) = e_\beta$ olsun. $e_\beta + 1$ üzerindeki kule kesin artar, çünkü $e_\beta + 1 < \omega^{e_\beta + 1}$'dir ve kuvvetler $<$'yi korur. Kuvvetler sürekli olduğundan limiti bir sabit noktadır ve $e_\beta$'dan büyüktür. $\xi > e_\beta$ herhangi bir sabit noktaysa $\xi \ge e_\beta + 1$'dir, dolayısıyla $\xi = \omega^\xi \ge \omega^{e_\beta + 1}$ olur ve bu böyle sürer. Demek ki $\xi$ en az limit kadardır. Limit, bir sonraki sabit nokta olan $\varphi_1(\beta + 1)$'dir.

Bir $\lambda$ limiti için $\varphi_1(\lambda) = \sup_{\beta < \lambda} \varphi_1(\beta) = e_\lambda$'dır, çünkü $\varphi_1$ normaldir (@thm:pdic-veblen-normal).
:::

::: solution exr:pdic-gamma-normal
*Kesin artan.* $\alpha < \gamma$ olsun. O zaman $0 < \varphi_{\gamma}(0)$'dır, dolayısıyla $\varphi_{\alpha}(0) < \varphi_{\alpha}(\varphi_{\gamma}(0)) = \varphi_{\gamma}(0)$ olur.

*Sürekli.* $\lambda$ bir limit ve $\delta = \sup_{\alpha < \lambda} \varphi_{\alpha}(0)$ olsun. $\gamma < \lambda$ için supremumu $\gamma < \alpha < \lambda$ üzerinden almak yeterlidir. $\varphi_{\gamma}$ sürekli olduğundan $\varphi_{\gamma}(\delta) = \sup_{\gamma < \alpha < \lambda} \varphi_{\gamma}(\varphi_{\alpha}(0)) = \delta$'dır. Demek ki $\delta$, $\gamma < \lambda$ olan bütün $\varphi_{\gamma}$'ların ortak bir sabit noktasıdır ve $\varphi_{\lambda}(0) \le \delta$ olur. Öbür yön birinci kısımdan çıkar.

@thm:tfr-fixed-point gereğince her ordinalin üstünde sabit noktalar vardır. $\Gamma_0$'dan sonra $\Gamma_0 + 1$'i, $\varphi_{\Gamma_0 + 1}(0)$'ı ve böylece, her zaman son $\alpha$ ordinali için $\varphi_{\alpha}(0)$'ı alın. Limit bir sabit noktadır. Her $\xi > \Gamma_0$ sabit noktası en az $\Gamma_0 + 1$'dir, dolayısıyla $\xi = \varphi_{\xi}(0) \ge \varphi_{\Gamma_0 + 1}(0)$ olur ve bu böyle sürer. Demek ki limit bir sonrakidir.
:::

::: solution exr:pdic-two-powers
$\mathsf{ACA}_0$, @thm:pdic-girard-hirst gereğince şunu ispatlar: $X$ bir iyi sıralamaysa $\omega^X$ de öyledir. Aynısını $\omega^X$ sıralamasına uygulayın. Demek ki $\omega^{\omega^X}$ bir iyi sıralamadır.

Şimdi $\omega^{\omega^X}$ için ifadeyi varsayalım ve $X$ bir iyi sıralama olsun. $t_0 > t_1 > \dots$'nin $\omega^X$'te azalan bir dizi olduğunu varsayalım. O zaman tek terimli $\omega^{t_0} > \omega^{t_1} > \dots$ toplamları $\omega^{\omega^X}$'te azalan bir dizidir ve $\mathsf{RCA}_0$ bu dizinin var olduğunu ispatlar. Bu, varsayıma aykırıdır. Demek ki her $X$ iyi sıralaması için $\omega^X$ bir iyi sıralamadır. @thm:pdic-girard-hirst gereğince $\mathsf{ACA}_0$ elimizdedir.
:::

::: solution exr:pdic-product
$(q_0, r_0), (q_1, r_1), \dots$ sonsuz bir dizi olsun. @lem:pdic-rising-part gereğince $q_{i_0} \le q_{i_1} \le \dots$ olan $i_0 < i_1 < \dots$ vardır. $r_{i_0}, r_{i_1}, \dots$ dizisinde $r_{i_k} \le r_{i_l}$ olan $k < l$ vardır. Demek ki $(q_{i_k}, r_{i_k}) \le (q_{i_l}, r_{i_l})$ olur.

$\le$ ile $\mathbb{N}$ bir iyi sıralamadır, dolayısıyla bir iyi ön sıralamadır. $n$ üzerinde tümevarımla $\mathbb{N}^{n + 1} = \mathbb{N}^n \times \mathbb{N}$'deki vektörler de öyledir. Bu, Dickson lemmasının 2. maddesidir.
:::

::: solution exr:pdic-special-case
Üç yapraklı bir kökün ordinali 1'dir, dolayısıyla böyle iki çocuğu olan bir kökün ordinali 2'dir. $x$, çocukları bu ağaç ve üç yaprak olan kök olsun. Ordinalleri $2, 0, 0, 0$ olan dört çocuğu vardır, dolayısıyla ordinali $\varphi_2(0)$'dır. Buraya kadar özel durum ortaya çıkmaz, bu yüzden $g$ ve $h$ bu ağaçlarda aynıdır. $y$, üç yapraklı, ordinali 1 olan kök olsun.

$S$'nin çocukları $x, y$ olsun, $T$'nin çocukları $x, y$ ve bir yaprak olsun. O zaman $S$, $T$'ye gömülebilirdir ve
$$ g(S) = \varphi_2(0) + 1 , \qquad g(T) = \varphi_1(\varphi_2(0)) = \varphi_2(0) . $$
Demek ki $g(S) > g(T)$ olur. Özel durumla $h(T) = \varphi_2(0) + 1$'dir. Ağaçların 18 ve 19 düğümü vardır.
:::

::: solution exr:pdic-closed-words
Harfler sonlu sayıdadır, dolayısıyla $=$ ile bir iyi ön sıralamadırlar. Higman lemması gereğince sözcükler de öyledir. $W$'nin başka hiçbir sözcüğü $m \in W$'de bulunamıyorsa $m$'ye *minimal* diyelim. Farklı iki minimal sözcük birbirinin içinde bulunamaz. Sonsuz sayıda olsalardı kötü bir dizi oluştururlardı. Demek ki sonlu sayıdadırlar: $m_1, \dots, m_k$ ($W$ boşsa $k = 0$).

$m_i$'lerden en az biri $w$'de bulunabiliyorsa $w \in W$ olur, çünkü $W$ harf eklemeye göre kapalıdır. $w \in W$ olsun. $W$'nin, $w$'de bulunabilen sözcükleri arasından uzunluğu en küçük olan birini alın. Bu sözcük minimaldir, çünkü onun içinde bulunan bir sözcük $w$'de de bulunur ve ondan farklıysa daha kısadır.

$m_1, \dots, m_k$ listesini içeren bir program $W$'ye karar verir: Her $m_i$ için $w$'de bulunup bulunamadığını kontrol eder. Listeyi nasıl bulacağımızı bilmesek bile böyle bir program her $W$ için vardır.
:::

::: solution exr:pdic-not-well
Sonlu bir kümenin bir öz alt kümesinin daha az elemanı vardır. Demek ki sonsuz azalan bir dizi yoktur. Ama $\{0\}, \{1\}, \{2\}, \dots$ kötü bir dizidir.

$Q$ bir iyi ön sıralama olsun. Herhangi iki elemanı karşılaştırılamayan sonsuz bir eleman kümesi kötü bir dizi verir. $q_0 > q_1 > \dots$ olsun; burada $q > q'$, $q' \le q$ olduğu ve $q \le q'$ olmadığı anlamına gelir. $i < j$ ve $q_i \le q_j$ ise, $q_i > q_{i + 1}$'e aykırı olarak, $q_i \le q_j \le q_{i + 1}$ olur. Demek ki bu dizi de kötüdür ve böyle bir dizi yoktur.

Şimdi $Q$'da ikisi de olmasın ve $q_0, q_1, \dots$ sonsuz bir dizi olsun. $i < j$ ikilisine, $q_i \le q_j$ ise renk 1'i, $q_i > q_j$ ise renk 2'yi, karşılaştırılamıyorlarsa renk 3'ü verin. Ramsey teoremi gereğince, üzerindeki bütün ikililerin rengi aynı olan sonsuz bir yer kümesi vardır. Renk 2 sonsuz azalan bir dizi, renk 3 ise yukarıdaki gibi sonsuz bir küme verirdi. Demek ki renk 1'dir ve dizi kötü değildir.
:::

::: solution exr:pdic-epsilon-reachable

1. $\mathrm{TI}(a, X^1)$'in rankı sonludur, dolayısıyla $J(a)$'nın rankı $\omega$'dır.
2. $A$, düzeyi 0 olan herhangi bir formül ve $A'$ onun Gentzen sıçraması olsun. $A$ ve $A'$, $\mathsf{PA}(X)$'in formülleridir. @lem:gent-jump gereğince teori $\mathrm{TI}(a, A') \rightarrow \mathrm{TI}(\omega^a, A)$'yı ispatlar. @thm:gent-embedding ve terslenme ile, $A$'ya bağlı $m$ ve $\rho$ sayılarıyla, $\vdash^{\omega + m}_{\rho} \neg \mathrm{TI}(a, A'), \mathrm{TI}(\omega^a, A)$ elde ederiz. $A'$ kümesiyle $\exists X^1$ kuralı, bir adım daha ile $\neg J(a), \mathrm{TI}(\omega^a, A)$ verir. Bütün bu yükseklikler $\omega \cdot 2$'nin altındadır. Bütün $A$'lar üzerinden $\forall X^1$ kuralı, $\omega \cdot 2$ yüksekliğiyle $\neg J(a), J(\omega^a)$ verir. Bütün kesme rankları sonludur, dolayısıyla $\omega$'nın altındadır.
3. $\mathsf{PA}(X)$, her $A$ için $\mathrm{TI}(1, A)$'yı ispatlar, çünkü 1'in altındaki tek kod 0'dır. Demek ki madde 2'deki gibi $\vdash^{\omega \cdot 2}_{\omega} J(\omega_0)$ olur. $J(\omega_n)$ ile $\neg J(\omega_n), J(\omega_{n + 1})$ arasında, $J(\omega_n)$ üzerinde, rankı $\omega$ olan bir kesme yüksekliğe 1 ekler.
4. $z$, $\varepsilon_0$'ın altında bir kod olsun. $z \prec \omega_n$ olan bir $n$ seçin. $\{ x : X(x) \}$ kümesiyle @eq:pdic-inversion gereğince madde 3'ten $\mathrm{TI}(\omega_n, X)$ elde ederiz. $\mathsf{PA}(X)$, $\mathrm{TI}(\omega_n, X) \rightarrow ( \mathrm{Prog}(X) \rightarrow X(z) )$'yi ispatlar. Demek ki sonlu ranklı bir kesme, $\omega \cdot 3$'ün altında bir yükseklikle $\neg \mathrm{Prog}(X), X(z)$ verir. Bütün $z$'ler üzerinden ω-kuralı ve sonlu sayıda kural daha, $\omega \cdot 3 + c$ yüksekliğiyle $\mathrm{TI}(\varepsilon_0, X)$ verir. @lem:gent-two-forms içindeki madde 1 ile sonlu ranklı son bir kesme $\mathrm{TI}_{\prec}(X)$ verir. Kesme formüllerinin bütün rankları en çok $\omega$'dır.
:::

::: solution exr:pdic-closed-ordinals
$\varphi_{\kappa}(0) = \kappa$ ve $\alpha, \beta < \kappa$ olsun. O zaman $\varphi_{\alpha}(\beta) < \varphi_{\alpha}(\kappa) = \varphi_{\alpha}(\varphi_{\kappa}(0)) = \varphi_{\kappa}(0) = \kappa$ olur.

Şimdi $\kappa > 0$ kapalı olsun.

*$\kappa$ bir limittir.* $\kappa = \beta + 1$ olduğunu varsayalım. O zaman $\varphi_{\beta}(0) \le \beta$'dır ve $\beta \le \varphi_{\beta}(0)$ her zaman geçerlidir. Demek ki $\varphi_{\beta}(0) = \beta$ ve $\beta > 0$'dır. Ama o zaman $\varphi_{\beta}(\beta) > \varphi_{\beta}(0) = \beta$, dolayısıyla, kapalılığa aykırı olarak, $\varphi_{\beta}(\beta) \ge \kappa$ olur.

*$\kappa$ ortak bir sabit noktadır.* $\alpha < \kappa$ olsun. $\varphi_{\alpha}$ sürekli olduğundan $\varphi_{\alpha}(\kappa) = \sup_{\beta < \kappa} \varphi_{\alpha}(\beta) \le \kappa$'dır ve $\kappa \le \varphi_{\alpha}(\kappa)$ her zaman geçerlidir.

Demek ki $\kappa$, $\varphi_{\kappa}$'nın bir değeridir ve $\varphi_{\kappa}(0) \le \kappa$ olur. Öbür yön, yani $\kappa \le \varphi_{\kappa}(0)$, her ordinal için geçerlidir.
:::

::: solution exr:pdic-epsilon-descent
$s_0$'da $\varepsilon_x$ işareti yoksa bütün $s_i$'ler Bölüm 3'ün kodlarıdır ve bunların azalan bir dizisi yoktur.

1. En büyük indisi $x$ olan $s$ ifadesi üzerinde tümevarımla. $\varepsilon_x$ işareti $\varepsilon_x + 1$'in altındadır, daha küçük bir işaret de öyledir. $s$, $\omega^t$ kuvvetlerinin bir toplamıysa hipotez gereğince bütün $t$'ler kulelerden birinin altındadır. Demek ki kuvvetler ve toplamları bir sonraki kulenin altındadır.
2. $Y_0$, $\varepsilon_x + 1$'in altındaki bütün ifadelerin sıralaması, $Y_{k + 1}$ de $k + 1$ kuvvetli kulenin altındakilerin sıralaması olsun. $\varepsilon_y$'yi $\omega^{\varepsilon_y}$ olarak okursak $Y_{k + 1}$'in her elemanı, $t$'si $Y_k$'de olan $\omega^t$ kuvvetlerinin bir toplamıdır. Demek ki $Y_{k + 1}$, $\omega^{Y_k}$'dir. Dizimiz bir $Y_n$'nin içindedir. Önceki alıştırmanın $n$ kullanımından sonra $Y_0$'da azalan bir dizimiz olur. Birinci elemanı en çok $\varepsilon_x$'tir. Onu çıkarın. Öbürleri $\varepsilon_x$'in altındadır, dolayısıyla onlardaki bütün indisler $x$'ten küçüktür.
3. $x_0 = x$ olsun ve kuruluşu yeni diziyle yineleyin. En büyük bir $x_1 < x_0$ indisi, sonra $x_2 < x_1$ elde ederiz ve bu böyle sürer. $X$'te azalan dizi budur. Hiç durmaz, çünkü başta gördüğümüz gibi, her dizide en az bir işaret geçmelidir. Önceki alıştırmanın her kullanımı bir Turing sıçraması gerektirir. Bir turdaki kullanımların sayısı sonludur, ama diziye bağlıdır. Demek ki $(s_i)$'nin Turing sıçramalarının hiçbir sabit sayısı bu kuruluş için yeterli değildir. Bütün sonlu Turing sıçramaları tek bir kümedeyse kuruluşun tamamını bir program yapabilir. Bu, @thm:pdic-well-ordering-principles içindeki madde 1'in kümesidir.
:::

::: solution exr:pdic-low-trees
$Q_n$, yüksekliği en çok $n$ olan ağaçların kümesi olsun. $Q_0$'da tek bir ağaç vardır, dolayısıyla bir iyi ön sıralamadır. $Q_n$'nin öyle olduğunu varsayalım. $Q_{n + 1}$'deki bir ağacın çocuk alt ağaçları $Q_n$'dedir. Onları herhangi bir sırayla $Q_n$ üzerinde bir sözcük olarak yazın. $Q_{n + 1}$'deki ağaçların sonsuz bir dizisinde, @lem:pdic-higman gereğince, $T_i$'nin sözcüğünün $T_j$'nin sözcüğüne gömüldüğü $i < j$ vardır. @lem:pdic-embedding-children içindeki durum 2 gereğince $T_i$, $T_j$'ye gömülebilirdir. Demek ki $Q_{n + 1}$ bir iyi ön sıralamadır. İki adım, en çok 2 yüksekliğini verir. Bu durumda harfler $0, 1, 2, \dots$ yapraklı yıldızlardır ve doğal sayılar gibi sıralanırlar.

Sonlu ağaçların sonsuz bir dizisinde yüksekliklerin sınırı olmayabilir. O zaman hiçbir $Q_n$ dizinin tamamını içermez.
:::

::: solution exr:pdic-epsilon-numbers

1. @lem:gent-identity gereğince $\neg A(x), A(x)$'in, $\omega \cdot 2$'nin altında bir yükseklikte kesmesiz bir türetimi vardır. Oradaki ispat kümelerle de işler, çünkü bütün $D$'ler için $\neg F(D), F(D)$, önce $\exists X^{\beta} \, \neg F, F(D)$'yi, sonra $\exists X^{\beta} \, \neg F, \forall X^{\beta} F$'yi verir. İddianın bütün $y \prec x$ için geçerli olduğunu varsayalım. $\eta$, $y$'nin ordinaliyse $\neg \mathrm{Prog}(A), \; y \prec x \rightarrow A(y)$'nin yüksekliği en çok $\omega \cdot 2 + 5 \cdot (\eta + 1) + 1$'dir. Öbür bütün $y$'ler için $\neg \, y \prec x$ literali doğrudur. ω-kuralı, yüksekliği en çok $\omega \cdot 2 + 5 \cdot \xi + 2$ olmak üzere, $\neg \mathrm{Prog}(A), \forall y \prec x \, A(y)$ verir. $\neg A(x), A(x)$ ve $\wedge$ kuralıyla, sonra $\exists x$ kuralıyla $\neg \mathrm{Prog}(A), A(x)$ elde ederiz. Bu 2 ekler; formüle “$x$ bir koddur” yazılıysa 1 daha ekler. Toplam en çok $\omega \cdot 2 + 5 \cdot \xi + 5$'tir.
2. @exr:pdic-epsilon-reachable çözümündeki gibi $\neg J(a), J(\omega^a)$ için, $\neg J(a), J(a + 1)$ için ve $J(1)$ için $\vdash^{\omega \cdot 2}_{\omega}$ elde ederiz. $x$ bir kod ve $z$, $\varepsilon_x$'in altında bir kod olsun. İpucu gereğince $z$, bir $b$ kodu üzerinde $\omega$'nın $n$ kuvvetinden oluşan bir kulenin altındadır; burada $b = 1$'dir ya da $y \prec x$ olmak üzere $b = \varepsilon_y + 1$'dir. Rankı $\omega$ olan sonlu sayıda kesme, ikinci durumda yan formül olarak $\neg J(\varepsilon_y)$ ile, bu kulenin $J$'sini verir. Ondan, terslenmeyle ve sonlu ranklı bir kesmeyle, düzeyi 0 olan her $D$ kümesi için $\neg \mathrm{Prog}(D), D(z)$ elde ederiz. İki kural, $\neg J(\varepsilon_y)$'den $\neg \forall y \prec x \; J(\varepsilon_y)$'yi yapar. Bütün bu yükseklikler $\omega \cdot 3$'ün altındadır. Şimdi $z$ üzerinden ω-kuralını, $D$ üzerinden $\forall X^1$ kuralını ve $x$ üzerinden ω-kuralını, sonlu sayıda önermeler mantığı kuralıyla birlikte kullanın. Sonuç, yüksekliği $\omega \cdot 3 + c$ olan $\mathrm{Prog}(A)$'dır.
3. $\mathrm{Prog}(A)$ formülünün rankı $\omega \cdot 2$'nin altındadır. Kesmenin yüksekliği $\max(\omega \cdot 3 + c, \; \omega \cdot 2 + 5 \cdot (\alpha + 1)) + 1$'dir. $k$ bir sayı olmak üzere $\alpha = \omega \cdot \beta + k$ yazın. $\alpha \ge \omega^2$'den $\beta \ge \omega$ elde ederiz. Demek ki $5 \cdot \alpha = \omega \cdot \beta + 5k$ ve $\omega \cdot 2 + \omega \cdot \beta = \omega \cdot (2 + \beta) = \omega \cdot \beta$'dır. Dolayısıyla $\omega \cdot 2 + 5 \cdot (\alpha + 1) = \omega \cdot \beta + 5k + 5 < \alpha + \omega$ olur. Ayrıca $\omega \cdot 3 + c < \omega^2 \le \alpha$'dır. Küçük bir $\alpha$ için, örneğin $\alpha = \omega$ için, $\omega \cdot 3$ ordinali $\alpha + \omega$'nın altında değildir.
4. $\mathsf{PA}(X)$, $\mathrm{TI}(a, D) \rightarrow \mathrm{TI}(a + \omega, D)$'yi ispatlar, çünkü $a$'dan başlayan kodlar $a, a + 1, a + 2, \dots$'dir ve olağan tümevarım onların üzerinden geçer. Demek ki $\neg J(\varepsilon_{\alpha}), J(\varepsilon_{\alpha} + \omega)$ ve bir kesmeyle $J(\varepsilon_{\alpha} + \omega)$ elde ederiz. @lem:gent-two-forms içindeki madde 2'deki gibi, bu, $\varepsilon_{\alpha} + \omega$'nın altındaki kodların $\sqsubset$ sıralaması için $\mathrm{TI}_{\sqsubset}(X)$ verir. Yükseklik ve kesme rankları hâlâ $\alpha + \omega$'nın altındadır, dolayısıyla ulaşılabilirdirler. @def:pdic-reachable içindeki özellik 2 gereğince $\varepsilon_{\alpha} + \omega$ tipi ulaşılabilirdir. Şimdi $\alpha_0 = \omega^2$ ve $\alpha_{n + 1} = \varepsilon_{\alpha_n}$ olsun. $\alpha_0 + \omega$ ordinali $\varepsilon_0$'ın altındadır, dolayısıyla ulaşılabilirdir ve o zaman bütün $\alpha_n + \omega$'lar da öyledir. $\alpha_n$'lerin limiti $\varphi_1$'in bir sabit noktasıdır ve bütün $\alpha_n$'ler $\varphi_2(0)$'ın altındadır. Demek ki limit $\varphi_2(0)$'dır ve daha küçük her ordinal ulaşılabilirdir.
:::

::: solution exr:pdic-longest-bad
İkinci bir ağaç varsa $T_1$ tek düğümlü ağaç olamaz, çünkü bu ağaç öbürlerinin hepsine gömülebilir.

*$k = 1$.* $T_1$'in en çok iki düğümü vardır. İki düğümlü yolsa, ayrıtı olan her ağaca gömülebilir. Demek ki $T_2$, tek düğümlü ağaçtır ve en büyük uzunluk 2'dir.

*$k = 2$.* $T_1$'in en çok üç düğümü vardır. İki düğümlü yolla, önceki gibi, 2 uzunluğunu elde ederiz. $T_1$ üç düğümlü yolsa sonraki bütün ağaçların yüksekliği 0 ya da 1'dir. Bunlar yıldızdır ve yaprak sayısı azalmalıdır. $T_2$'nin en çok dört düğümü, dolayısıyla en çok üç yaprağı vardır. Dizi, üç düğümlü yol ve ardından $3, 2, 1, 0$ yapraklı yıldızlardır; uzunluğu 5'tir. $T_1$ iki yapraklı yıldızsa sonraki hiçbir ağaçta iki çocuklu bir düğüm yoktur. Bunlar $4, 3, 2, 1$ düğümlü yollardır ve uzunluk yine 5'tir. Demek ki en büyük uzunluk 5'tir. Program da 2 ve 5 verir.

Her $k$ için her $T_i$'nin sonlu sayıda seçeneği vardır. Kötü dizilerin en uzunu olmasaydı her uzunlukta kötü dizi olurdu ve König lemması, Kruskal teoremine aykırı olarak, sonsuz bir tane verirdi. Demek ki arama biter. Ama $k = 3$ için fonksiyon sonu bulamaz. Küçük bir sınırla, sınırda durur. Daha büyük bir sınırla, 11 düğümlü ağaçlara ihtiyaç duyduğu için durur ve `All` yalnızca en çok 10 düğümlü ağaçları listeler.
:::

::: solution exr:pdic-lean-falling
Tanım $f(m) \le f(n)$ olan $m < n$ verir, azalan bir dizide ise $f(n) < f(m)$'dir.

```lean
import Mathlib

example {α : Type*} [Preorder α]
    (h : WellQuasiOrdered (fun x y : α => x ≤ y))
    (f : ℕ → α) : ¬ StrictAnti f := by
  intro hf
  obtain ⟨m, n, hmn, hle⟩ := h f
  exact absurd hle (not_le_of_gt (hf hmn))
```
:::
