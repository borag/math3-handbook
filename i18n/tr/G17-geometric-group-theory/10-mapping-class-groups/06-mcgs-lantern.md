---
title: Fener bağıntısı
source: content/G17-geometric-group-theory/10-mapping-class-groups/06-mcgs-lantern.md
source_hash: "06b68e1f"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$L$ üç delikli bir disk olsun. Sınırı, dış çember $d_0$ ile deliklerin çemberleri $d_1, d_2, d_3$'ten oluşur. $d_j$'ye paralel bir eğri etrafındaki burgu için $T_{d_j}$ yazarız. Delikler bir üçgenin köşelerinde, saat yönünde $1, 2, 3$ sırasıyla durur. $x$, $1$ ve $2$ deliklerinin etrafında yuvarlak bir eğri olsun; $y$, $2$ ile $3$'ün etrafında, $z$ de $3$ ile $1$'in etrafında dolansın (@fig:mcgs-lantern).

::: figure fig:mcgs-lantern {fig=g17-mcgs-lantern width=1.0}
(a) Üç delikli disk ve her biri iki deliğin etrafında dolanan $x, y, z$ eğrileri. (b) $*$ noktasından deliklere giden $e_1, e_2, e_3$ yayları. (c) $e_1$'in $T_xT_yT_z$ altındaki görüntüsü. Bütün deliklerin etrafında bir kez ve $1$ deliğinin etrafında bir kez dolanır.
:::

::: proposition prop:mcgs-lantern (Fener bağıntısı) {lean="none: not in Mathlib"}
$\operatorname{Mod}(L)$ içinde ve $L$'yi içeren her $S$ yüzeyi için $\operatorname{Mod}(S)$ içinde şu geçerlidir:
$$ T_xT_yT_z = T_{d_0}T_{d_1}T_{d_2}T_{d_3} . $$ {#eq:mcgs-lantern}
:::

Bu bağıntıya **fener bağıntısı** (lantern relation) denir. Sıra önemlidir: önce $T_z$ gelir.

::: proof
$d_0$ üzerindeki bir $*$ noktasından $d_j$'ye giden $e_j$ yaylarını şekildeki gibi seçelim. Bu yaylar $L$'yi keserek bir diske dönüştürür. @lem:mcgs-arcs gereğince, $e_j$'lerin görüntülerini uçları sabit tutan homotopi farkıyla karşılaştırmak yeter.

$u_j$, $*$ noktasından $e_j$ boyunca giden, $d_j$'nin etrafında saat yönünün tersine bir kez dolanan ve geri dönen ilmek olsun. $X = u_1u_2$, $Y = u_2u_3$ ve $U = u_1u_2u_3$ olsun; $U$ bütün deliklerin etrafında bir kez dolanır. $x$ eğrisi, taban noktası olmadan $X$ ilmeğidir, $y$ de $Y$'dir. $z$ eğrisi $2$ deliğinin altından geçer. $z$'ye $e_1$ boyunca gidip sonra bir kez dolanırsanız $Z_1 = Uu_2^{-1}$, $e_3$ boyunca giderseniz $Z_3 = u_2^{-1}U$ elde edersiniz. Eğrilerden birine giren bir yay sola döner, bu yüzden önce saat yönünde dolanır. Bu, aşağıdaki tabloyu verir. Adı geçmeyen yaylar sabit kalır.

| Dönüşüm | Yayların görüntüleri | İlmeklerin görüntüleri |
| --- | --- | --- |
| $T_x$ | $e_j \mapsto X^{-1}e_j$, $j = 1, 2$ için | $u_j \mapsto X^{-1}u_jX$ |
| $T_y$ | $e_j \mapsto Y^{-1}e_j$, $j = 2, 3$ için | $u_j \mapsto Y^{-1}u_jY$ |
| $T_z$ | $e_j \mapsto Z_j^{-1}e_j$, $j = 1, 3$ için | $u_j \mapsto Z_j^{-1}u_jZ_j$ |

Şimdi hesaplayalım. $T_y$, $Y$'yi ve $u_1$'i sabit bırakır, bu yüzden $Z_1 = u_1Yu_2^{-1}$ ilmeğini $u_1u_2^{-1}Y = u_1u_3$ ilmeğine gönderir. Buradan şu çıkar:
$$ T_xT_yT_z(e_1) = T_x(u_3^{-1}u_1^{-1}e_1) = u_3^{-1} \cdot X^{-1}u_1^{-1}X \cdot X^{-1}e_1 = U^{-1}u_1^{-1}e_1 . $$
Aynı yolla $T_xT_yT_z(e_2) = T_x(u_3^{-1}u_2^{-1}e_2) = U^{-1}u_2^{-1}e_2$ olur. Üçüncü yay için $T_y$, $Z_3 = u_2^{-1}u_1Y$ ilmeğini $Y^{-1}u_2^{-1}Yu_1Y$ ilmeğine gönderir, dolayısıyla $T_yT_z(e_3) = Y^{-1}u_1^{-1}Y^{-1}u_2 \cdot e_3 = Y^{-1}u_1^{-1}u_3^{-1}e_3$ olur ve $T_x$ bunu $u_3^{-1}X^{-1}u_2^{-1}X \cdot X^{-1}u_1^{-1}X \cdot u_3^{-1}e_3 = U^{-1}u_3^{-1}e_3$ yayına gönderir. Bağıntının öbür tarafında $T_{d_j}(e_j) = u_j^{-1}e_j$ ve $T_{d_0}(e_j) = U^{-1}e_j$ olur, çünkü her yay $d_0$'da ve $d_j$'de sola döner. Demek ki sağ taraf da $e_j$'yi $U^{-1}u_j^{-1}e_j$ yayına gönderir.

$L$'nin dönüşümleri özdeşlikle $S$'ye genişler, bu yüzden bağıntı $\operatorname{Mod}(S)$ içinde de geçerlidir.
:::

Bu bağıntıyı Dehn biliyordu, Johnson da onu yeniden keşfetti [@johnson1979]. Bağıntının bir tarafında üç, öbür tarafında dört burgu vardır ve bunun güçlü bir sonucu olur.

::: theorem thm:mcgs-perfect (Değişmelileştirme) {lean="none: not in Mathlib"}
1. $g \geq 3$ için $\operatorname{Mod}(S_g)$'den bir değişmeli gruba giden her homomorfizma aşikârdır.
2. $\operatorname{Mod}(S_1) = \mathrm{SL}(2, \mathbb{Z})$ grubunun değişmelileştirmesi $\mathbb{Z}/12$'dir.
:::

::: proof
1. $C$, cinsi $g - 3$ olan ve dört sınır çemberi bulunan bağlantılı bir yüzey olsun. $L$ ile $C$'yi çemberleri boyunca yapıştıralım. Sonuç kapalıdır ve cinsi $(g - 3) + 3 = g$'dir, dolayısıyla $S_g$'dir. @eq:mcgs-lantern eşitliğindeki yedi eğriden hiçbiri onu ayırmaz. $d_j$ için bu doğrudur, çünkü üç çember $C$ ile $L$'yi hâlâ birbirine bağlar. $x$, $y$ ve $z$ eğrilerinin her biri $L$'yi iki parçaya keser ve her iki parça da $C$'ye değer. @prop:mcgs-change ve @eq:mcgs-conjugation gereğince, ayırmayan eğriler etrafındaki bütün burgular eşleniktir. Bu yüzden toplamayla yazılan bir değişmeli grupta aynı $t$ görüntüsüne sahiptirler. Fener bağıntısı $3t = 4t$ verir, dolayısıyla $t = 0$ olur. @thm:mcgs-dehn-lickorish gereğince bu burgular $\operatorname{Mod}(S_g)$'yi üretir.
2. $h$, bir değişmeli gruba giden bir homomorfizma olsun. Örgü bağıntısı gereğince $h(T_a) = h(T_b) = t$ olur ve $t$ görüntüyü üretir. $(T_aT_b)^6 = 1$ eşitliğinden $12t = 0$ elde ederiz. Demek ki değişmelileştirme devirlidir ve mertebesi $12$'yi böler. @thm:bsth-sl2 gereğince $\mathbb{Z}/12$'ye giden, $S \mapsto 3$ ve $U \mapsto 2$ olan bir homomorfizma vardır, çünkü $4 \cdot 3 = 6 \cdot 2 = 0$ ve $2 \cdot 3 = 3 \cdot 2$'dir. Bu homomorfizma örtendir, çünkü $3 - 2 = 1$'dir.
:::

$g = 2$ için değişmelileştirme $\mathbb{Z}/10$'dur. Bu, grubun bir sunumundan çıkar, ama bu sunum elimizde yok [@korkmaz2002]. Madde 1'i ilk ispatlayan Powell'dır [@powell1978], fenerle yapılan kısa ispat ise Harer'e aittir [@farbmargalit2012].

::: check chk:mcgs-lantern
1. Madde 1'in ispatı $g = 2$ için neden işlemez?
2. $g \geq 3$ olsun. $\operatorname{Mod}(S_g)$'nin indeksi $2$ olan hiçbir alt grubu olmadığını gösterin.
:::
