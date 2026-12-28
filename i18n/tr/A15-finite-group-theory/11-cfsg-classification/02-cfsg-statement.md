---
title: Teoremin ifadesi
source: content/A15-finite-group-theory/11-cfsg-classification/02-cfsg-statement.md
source_hash: "fe27b20e"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Teorem dört maddeli bir tek cümleye sığar. Her madde birkaç açıklama sözcüğü gerektirir.

## Dört aile

::: theorem thm:cfsg-classification (Sonlu basit grupların sınıflandırılması) {lean="none: the statement needs the families of Lie type, which Mathlib does not have"}
Her sonlu [[simple-group|basit grup]] bu listenin bir grubuna izomorftur.

1. Asal mertebeli devirli bir $\mathbb{Z}/p$ grubu.
2. $n \ge 5$ olan bir $A_n$ [[alternating-group|alterne grubu]].
3. Basit bir [[group-of-lie-type|Lie tipi grup]]: @thm:liet-table tablosundaki bir basit grup ya da mertebesi 17 971 200 olan Tits grubu.
4. @thm:cfsg-sporadic-table tablosundaki 26 gruptan biri.

Tersine, listedeki bütün gruplar basittir.
:::

*Bu teorem bu kitapta ispatlanmaz.* İlk ispat, birçok yazarın birçok makalesine dağılmıştır. Kısım 11.5 yolu betimler. Teoreme **sonlu basit grupların sınıflandırılması** (classification of the finite simple groups) denir. 4. maddedeki 26 gruptan her birine **sporadik grup** (sporadic group) denir. Sözcük Burnside'a dayanır. 1911'de Mathieu'nün grupları hakkında şunu yazdı: “Görünüşe göre sporadik olan bu basit gruplar, herhâlde şimdiye kadar gördüklerinden daha yakın bir incelemenin karşılığını verirdi” [@burnside1911, Not N; @hiss2003].

@fig:cfsg-families dört maddeyi büyüklükleriyle gösterir.

::: figure fig:cfsg-families {fig=a15-cfsg-families width=0.95}
İfadenin bir haritası. 16 Lie tipi üç kutudadır: klasik tipler, Chevalley'nin istisnai tipleri ve burulmuş istisnai tipler. Tits grubunun kendi küçük kutusu vardır, çünkü o bir ailenin üyesi değil, bir komütatör alt grubudur. Sporadik gruplar iki kutuda sayılır: Monster'da 20 grup ve 6 parya, bkz. Kısım 11.6.
:::

İkinci yön, yani listedeki grupların basit olduğu, birinci yönden önce aile aile biliniyordu. A3'te $A_n$ için, Bölüm 8 ve 9'da $A_m$, ${}^2A_m$ ve $C_m$ tipleri için ve sonraki kısımda beş sporadik grup için ispatlarımız vardır. Zor olan birinci yöndür: hiçbir şey eksik değildir.

## İki adı olan gruplar

Teorem grupları izomorfizma farkıyla sayar. Birkaç küçük grubun listede iki yeri vardır. @thm:liet-table içindeki $m$ ve $q$ aralıkları için bütün çakışmalar şu tablodadır [@wilson2009].

| mertebe | adlar | nerede |
| --- | --- | --- |
| 60 | $A_5 \cong \mathrm{PSL}_2(4) \cong \mathrm{PSL}_2(5)$ | @thm:pslq-isomorphisms |
| 168 | $\mathrm{PSL}_2(7) \cong \mathrm{PSL}_3(2)$ | @thm:pslq-168 |
| 360 | $A_6 \cong \mathrm{PSL}_2(9) \cong \mathrm{PSp}_4(2)'$ | @thm:pslq-isomorphisms, Kısım 9.1 |
| 504 | $\mathrm{PSL}_2(8) \cong {}^2G_2(3)'$ | Kısım 9.8'de ifade edildi |
| 6048 | $\mathrm{PSU}_3(3) \cong G_2(2)'$ | Kısım 9.8'de ifade edildi |
| 20 160 | $A_8 \cong \mathrm{PSL}_4(2)$ | @thm:liet-a8 |
| 25 920 | $\mathrm{PSp}_4(3) \cong \mathrm{PSU}_4(2)$ | Kısım 9.8'de ifade edildi |

Listedeki hiçbir grup başka bir nedenle listenin iki farklı maddesinde birden değildir. Özel olarak hiçbir sporadik grup alterne ya da Lie tipi değildir. Bu, @ex:cfsg-7920 örneğindeki gibi mertebelerden çıkar.

## ATLAS'ın adları

Bu gruplar hakkında bilinenlerin çoğu büyük bir tablolar kitabında, sonlu grupların ATLAS'ındadır [@conway1985]. Kitabın kısa adları vardır ve basit gruplar üzerine makaleler bunları açıklamadan kullanır. Onları burada açıklıyor ve yalnızca bu bölümde kullanıyoruz.

| ATLAS | bizdeki ad |
| --- | --- |
| $L_n(q)$ | $\mathrm{PSL}_n(q)$ |
| $U_n(q)$ | $\mathrm{PSU}_n(q)$, yani matrislerin elemanları $\mathbb{F}_{q^2}$'dedir |
| $S_{2m}(q)$ | $\mathrm{PSp}_{2m}(q)$ |
| $O_n(q)$, $O_n^{+}(q)$, $O_n^{-}(q)$ | $\mathrm{P}\Omega_n(q)$ ya da $\mathrm{P}\Omega_n^{\pm}(q)$ basit grubu, ortogonal grup değil |
| $n$ | mertebesi $n$ olan devirli bir grup |
| $p^k$ | mertebesi $p^k$ olan elemanter değişmeli bir grup |
| $p^{1+2k}_{+}$, $p^{1+2k}_{-}$ | mertebesi $p^{1+2k}$ olan iki ekstra özel grup |

Adlar soldan sağa birleştirilir. $G$'nin, bölüm grubu $B$'ye izomorf olan ve kendisi $A$'ya izomorf olan bir normal alt grubu olsun. ATLAS böyle bir grup için $A.B$ yazar. $G$'nin bir yarı direkt çarpım olduğu biliniyorsa ad $A{:}B$'dir. $G$'nin bu türden bir yarı direkt çarpım olmadığı biliniyorsa ad $A{\cdot}B$'dir. Ad, $B$'nin $A$ üzerinde nasıl etki ettiğini söylemez, dolayısıyla iki grup bir adı paylaşabilir.

::: example ex:cfsg-atlas (Adları okumak)
$2^3{:}L_3(2)$ adı, $(\mathbb{Z}/2)^3$ ile $\mathrm{PSL}_3(2) = \mathrm{GL}_3(2)$'nin bir yarı direkt çarpımı demektir. Alışılmış etkiyle bu, mertebesi $8 \cdot 168 = 1344$ olan $\mathrm{AGL}_3(2)$ afin grubudur. $3^2{:}Q_8$ adı, $(\mathbb{Z}/3)^2$ ile bir kuaterniyon grubunun bir yarı direkt çarpımı demektir. Sonraki kısımda bu adı taşıyan ve 72 elemanı olan bir grup, bir kurulumun başlangıcıdır.

$S_4 = 2^2{:}S_3$ ve $S_6 = A_6{:}2$ adları grubun alışılmış adını gizler. $\operatorname{Aut}(A_6)$'da $A_6.2$ biçiminde iki grup daha vardır: $\mathrm{PGL}_2(9) = A_6{:}2$ ve $M_{10} = A_6{\cdot}2$. $M_{10}$'da mertebesi 2 olan bütün elemanlar $A_6$'dadır, bkz. @ex:gfit-a6. Demek ki $M_{10}$, $A_6$ ile bir yarı direkt çarpım değildir. Bu iki grubun birincisi ile $S_6$'nın adı aynıdır ve bunlar izomorf değildir. Önemli olduğu yerde ATLAS, onları ayırt etmek için 2'ye küçük bir indis koyar.
:::

## Sözcükler ne demektir

*Bir liste.* Bir ispat başlamadan önce listenin sabit olması gerekir. 1960'larda liste sabit değildi. 1965'te Janko kimsenin beklemediği bir basit grup buldu [@solomon2001]. Yeni bir grup teoride bir hata değildi. Bir ispatın karşılaştığı ve bir çelişkiye götürmeyen bir durumdu.

*Bilinen bir grup.* İspat bir tümevarımdır. Teoremin yanlış olduğunu varsayın ve $G$, mertebesi en küçük olan bir karşı örnek olsun. Demek ki $G$ basittir ve listede değildir. $H$, $G$'nin bir has alt grubu, $K$ da $H$'nin bir normal alt grubu olsun. $H/K$ basitse listededir, çünkü mertebesi daha küçüktür. Bir grup için, $H$ onun bir alt grubu ve $K$, $H$'de normal olmak üzere bütün basit $H/K$ gruplarını alın. Bunların hepsi listedeyse makaleler bu gruba *bilinen* bir grup ya da *$\mathcal{K}$-grubu* der. Demek ki $G$'nin bütün has alt grupları bilinendir. Bu sözcük bir tanımdır, insanların bilgisi hakkında bir ifade değildir. İspat, listedeki grupların her özelliğini kullanabilir. Bu yüzden 26 özel grup ve 16 tip hakkında birçok olguya ihtiyaç duyar.

*Sonlu grupların bir listesi değil.* A3'teki Jordan-Hölder teoremi gereğince her sonlu grup basit gruplardan kurulur. Sınıflandırma malzemeyi verir. Malzemenin kaç yolla bir araya getirilebileceğini söylemez. Her çarpanı $\mathbb{Z}/2$ olan, mertebesi $2^n$ olan gruplar bile yararlı bir liste yapılamayacak kadar çoktur.

::: check chk:cfsg-statement
1. $A_4$, $\mathrm{PSL}_2(3)$, $\mathrm{PSp}_4(2)$, $\mathrm{PSL}_4(2)$ ve $\mathrm{Sz}(2)$ gruplarından hangileri basittir?
2. Adı $2^4{:}A_8$ olan bir grubun mertebesi nedir? Bu adı taşıyan bir grup verin.
3. $G$, @thm:cfsg-classification için mertebesi en küçük olan bir karşı örnek olsun. $G$'nin $S_{100}$'e izomorf bir alt grubu olabilir mi?
:::
