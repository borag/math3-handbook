---
title: "Hangi parça geri kalanı denetler?"
source: content/A15-finite-group-theory/07-fitting-subgroups/01-gfit-opening.md
source_hash: "0b5c565e"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$V_4 = \{1, (1\ 2)(3\ 4), (1\ 3)(2\ 4), (1\ 4)(2\ 3)\}$ grubunun her elemanıyla değişmeli olan bir $g \in S_4$ elemanı alın. $V_4$ grubu 1 noktasını dört noktanın her birine gönderir, dolayısıyla $v(1) = g(1)$ olan bir $v \in V_4$ vardır. O zaman $h = v^{-1}g$, 1'i sabit bırakır ve yine $V_4$'ün elemanlarıyla değişmelidir. $w \in V_4$ için $h(w(1)) = w(h(1)) = w(1)$ elde ederiz, dolayısıyla $h$ bütün noktaları sabit bırakır. Demek ki $g = v$, $V_4$'tedir.

Bu küçük olgu bize $S_4$ hakkında çok şey söyler. Her $g$, $V_4$ normal alt grubu üzerinde $x \mapsto gxg^{-1}$ eşlemesiyle etki eder. Bu, bir $S_4 \to \operatorname{Aut}(V_4)$ homomorfizması verir ve bunun çekirdeği $V_4$'ün merkezleyenidir; bu da $V_4$'ün kendisidir. Demek ki $S_4/V_4$, $V_4$'ün otomorfizmalarından oluşan bir gruptur. $\operatorname{Aut}(V_4)$'ün yalnızca 6 elemanı olduğundan, böyle bir $V_4$ normal alt grubu olan bir grubun en çok 24 elemanı vardır.

## Kendi merkezleyenini içeren bir normal alt grup

$N$, sonlu bir $G$ grubunun bir normal alt grubu olsun. Eşleme şu homomorfizmayı verir:
$$
G \to \operatorname{Aut}(N), \quad g \mapsto (x \mapsto gxg^{-1}), \qquad \text{çekirdeği: } C_G(N) .
$$ {#eq:gfit-action}
$C_G(N) \le N$ ise çekirdek $Z(N)$'dir. Demek ki $G/Z(N)$, $\operatorname{Aut}(N)$'ye gömülür ve
$$
|G| \text{ şunu böler: } |Z(N)| \cdot |\operatorname{Aut}(N)| .
$$ {#eq:gfit-bound}
O zaman $N$, $G$'yi denetler deriz. Verilen bir $N$ için yalnızca sonlu sayıda $G$ grubu olanaklıdır ve her $G/Z(N)$ bölüm grubu $\operatorname{Aut}(N)$'nin bir alt grubuna izomorftur.

$N = G$ seçiminin her zaman bu özelliği vardır. $N$ alt grubu ancak $G$'den daha basit yapılıysa işe yarar. $S_4$'te bu alt grup değişmelidir. $G$'yi denetleyen, basit biçimli bir $N$ normal alt grubunu her zaman bulabilir miyiz?

## Nilpotent bir alt grubun yetmediği iki grup

$S_5$'te normal alt gruplar $1$, $A_5$ ve $S_5$'tir (@cor:alt-normal-sn). Yalnızca $1$ nilpotenttir ve merkezleyeni $S_5$'in tamamıdır. Demek ki hiçbir nilpotent normal alt grup $S_5$'i denetlemez. Ama $A_5$ denetler. Merkezleyeni, $A_5$'i içermeyen bir normal alt gruptur, dolayısıyla $1$'dir. @eq:gfit-action gereğince $S_5$ grubu $\operatorname{Aut}(A_5)$'e gömülür. Burada, @fig:gfit-opening resminin sağ yanındaki gibi, $V_4$'ün yerini bir basit grup alır.

Şimdi iki türe de gerek duyan bir grup kuralım. $\mathrm{GL}_2(5)$'te $2I$ skaler matrisinin mertebesi 4'tür ve $(2I)^2 = 4I = -I$'dır. Şunu alalım:
$$
G = \mathrm{SL}_2(5) \cdot \langle 2I \rangle .
$$ {#eq:gfit-sl25-four}
$\mathrm{SL}_2(5)$ grubunun mertebesi 120'dir ve $Z = \langle 2I \rangle$ ile $\{\pm I\}$'da kesişir. Demek ki $|G| = 120 \cdot 4/2 = 240$'tır. $\mathrm{SL}_2(5)$ hakkında, Kısım 7.4'ün geri döneceği iki olgu kullanıyoruz: $\{\pm I\}$'ya göre bölüm grubu $A_5$'e izomorftur ve grup kendi komütatör alt grubuna eşittir.

::: example ex:gfit-sl25-four (Ne merkez ne de bir basit grup)
$N$, @eq:gfit-sl25-four içindeki $G$ grubunun nilpotent bir normal alt grubu olsun. $N$'nin $G/Z \cong A_5$ içindeki görüntüsü nilpotent ve normaldir, dolayısıyla $1$'dir ve $N \le Z$ olur. En büyük nilpotent normal alt grup $Z$'dir. Skaler matrisler her şeyle değişmeli olduğundan merkezleyeni $G$'dir. Demek ki $Z$, $G$'yi denetlemez.

Değişmeli olmayan bir basit grup da işe yaramaz, çünkü $G$'nin değişmeli olmayan basit bir $N$ normal alt grubu yoktur. Böyle bir $N$, $Z$ ile $1$'de kesişirdi ve $G/Z$'deki görüntüsü $A_5$ olurdu. O zaman $G = N \times Z$ ve $G' = N' = N$ olurdu ve mertebesi 60 olurdu. Ama $\mathrm{SL}_2(5)$ kendi komütatör alt grubudur, dolayısıyla $G'$'nün içindedir ve 120 elemanı vardır.

Son olarak, $\mathrm{SL}_2(5)$ normaldir, ama merkezleyeni $\mathrm{SL}_2(5)$'te olmayan $2I$ elemanını içerir. Bu grupta $Z$ ile $\mathrm{SL}_2(5)$'in çarpımına gerek vardır ve bu çarpım $G$'dir.
:::

## Normal olmayan parçalar

Çözülebilir $S_4$ grubu için en büyük nilpotent normal alt grup yeter. Kısım 7.2 bunu bütün sonlu çözülebilir gruplar için ispatlar. Öteki iki grup için $A_5$ ve $\mathrm{SL}_2(5)$ gibi normal parçalar eklemeliyiz. Doğru parçalar her zaman $G$'de normal değildir. $A_5 \wr \mathbb{Z}/2$'de iki $A_5$ çarpanı birbiriyle yer değiştirir ve her biri yalnızca $A_5 \times A_5$'te normaldir. Bu yüzden Kısım 7.3 önce, her biri bir sonrakinde normal olan birkaç adımla ulaştığımız alt grupları inceler.

::: check chk:gfit-opening
1. $V_4$'ün $\{1, (1\ 2)(3\ 4)\}$ alt grubunun $S_4$'teki merkezleyenini içermediğini gösterin. Bu merkezleyen ne kadar büyüktür?
2. Sonlu bir $G$ grubunun, mertebesi 7 olan ve $C_G(N) = N$ eşitliğini sağlayan bir $N$ normal alt grubu vardır. @eq:gfit-bound, $G$'nin hangi mertebelerine izin verir?
3. $S_3 \times \mathbb{Z}/2$'de, mertebesi 6 olan hangi normal alt grup kendi merkezleyenini içerir ve değişmelidir?
:::
