---
title: Permütasyon grupları
source: content/D2-combinatorics/10-polya/01-pol-groups.md
source_hash: "3184d60c"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir nesnenin simetrisi, nesnenin parçalarını permüte eder. Bir küpün dönmesi 6 yüzünü, bir kolyenin çevrilmesi boncuklarının yerlerini, bir çizgenin köşelerinin yeniden adlandırılması da köşe çiftlerini permüte eder. Bir nesnenin simetrilerinin iki özelliği vardır: art arda yapılan iki simetri bir simetri verir ve her simetri geri alınabilir. Bu kısım bu iki özelliği bir tanıma dönüştürür ve bölümün ihtiyaç duyduğu, bu tür kümeler hakkındaki tek bir olguyu ispatlar.

## Permütasyon grupları

D1'de olduğu gibi, sonlu bir $X$ kümesinin [[permutation|permütasyonu]] bir $X \to X$ eşlemesidir. $g \circ h$ bileşkesini $g h$ ile gösteririz. Bu bileşke önce $h$'yi uygular. Birim permütasyonu $e$ ile gösteririz.

::: definition def:pol-permutation-group (Permütasyon grubu)
Sonlu bir $X$ kümesi üzerinde bir **permütasyon grubu** (permutation group), $X$'in permütasyonlarından oluşan ve her $g, h \in G$ için $g h \in G$ ve $g^{-1} \in G$ koşullarını sağlayan boş olmayan bir $G$ kümesidir.
:::

::: lean def:pol-permutation-group
:::

$g \in G$ ise $e = g g^{-1} \in G$ olur. Yani her permütasyon grubu birim permütasyonu içerir. Elemanlarının sayısı olan $\lvert G \rvert$ sayısı grubun mertebesidir. Dört örnek bölüm boyunca sürer.

1. $\{0, 1, \dots, n - 1\}$ yerleri üzerindeki [devirli grup]{.idx} $C_n$, $0 \le r < n$ için $\rho^r : i \mapsto i + r \pmod{n}$ biçimindeki $n$ çevirmeyi içerir. $\rho^r \rho^s = \rho^{r+s}$ ve $(\rho^r)^{-1} = \rho^{n-r}$ olduğundan bu, mertebesi $n$ olan bir permütasyon grubudur.
2. Aynı yerler üzerindeki [dihedral grup]{.idx} $D_n$, $n$ çevirmeyi ve $\tau_r : i \mapsto r - i \pmod{n}$ biçimindeki $n$ yansımayı içerir. Yerleri düzgün bir $n$-genin köşelerine koyun. O zaman çevirmeler bu çokgenin dönmeleri, $\tau_r$ dönüşümleri de ayna görüntüleridir. $\tau_r \tau_s = \rho^{r-s}$, $\tau_r \rho^s = \tau_{r-s}$ ve $\rho^s \tau_r = \tau_{r+s}$ olduğunu kontrol edebilirsiniz. Bu yüzden $D_n$, mertebesi $2n$ olan bir permütasyon grubudur.
3. [Simetrik grup]{.idx} $S_n$, $[n]$'nin bütün $n!$ permütasyonunu içerir.
4. Bir küpün dönmeleri, küpün 6 yüzü üzerinde, 8 köşesi üzerinde ve 12 ayrıtı üzerinde birer permütasyon grubu oluşturur. Bu grubun mertebesini aşağıda buluruz.

## Etkiler, yörüngeler ve sabitleyenler

Bir küpün yüzlerinin bir boyaması bir yüz değildir ama bir dönme onu da hareket ettirir. Bu yüzden bir kümeyi permüte eden ve ikinci bir kümenin elemanlarını hareket ettiren bir gruba ihtiyacımız var.

$G$, $X$ üzerinde bir permütasyon grubu olsun ve $Y$ sonlu bir küme olsun. Her $g \in G$ için $Y$'nin bir $y \mapsto g \cdot y$ permütasyonu verildiğini ve her $g, h \in G$ ile $y \in Y$ için $(g h) \cdot y = g \cdot (h \cdot y)$ olduğunu varsayalım. O zaman $G$, $Y$ üzerinde etki eder deriz. $e \cdot y = e \cdot (e \cdot y)$ olduğundan ve $y \mapsto e \cdot y$ bir eşleme olduğundan $e \cdot y = y$ olur. O zaman $g^{-1} \cdot (g \cdot y) = e \cdot y = y$ olur, yani $g^{-1}$ de $Y$ üzerinde $g$'yi geri alır.

İlk örnek, $g \cdot x = g(x)$ ile $Y = X$ durumudur. İkinci örnek, $X$'in boyamalarının $Y$ kümesidir. Bir boyama, sonlu bir $K$ renk kümesine giden bir $f : X \to K$ fonksiyonudur ve etkiyi şöyle tanımlarız:
$$ g \cdot f = f \circ g^{-1} . $$ {#eq:pol-colouring-action}
$g \cdot f$ boyamasının $g(x)$ noktasındaki rengi, $f$ boyamasının $x$ noktasındaki rengidir. Yani $g$ renkleri noktalarla birlikte taşır. $(g h) \cdot f = f \circ h^{-1} \circ g^{-1} = g \cdot (h \cdot f)$ kuralı geçerlidir ve @eq:pol-colouring-action içindeki ters, bu kuralın geçerli olması için oradadır.

$G$, $Y$ üzerinde etki etsin. $y \in Y$ elemanının [yörünge]{.idx}si $G \cdot y = \{ g \cdot y : g \in G \}$ kümesi, [sabitleyen]{.idx}i ise $G_y = \{ g \in G : g \cdot y = y \}$ kümesidir. Bir $g \in G$ için $y' = g \cdot y$ olduğunda $y \sim y'$ yazın. Bu bağıntı yansıyandır, çünkü $e \cdot y = y$. Simetriktir, çünkü $y = g^{-1} \cdot y'$. Geçişkendir, çünkü $g' \cdot (g \cdot y) = (g' g) \cdot y$. Yani bir denklik bağıntısıdır ve yörüngeler onun sınıflarıdır. Yörüngeler $Y$'yi ayrık parçalara böler ve simetri farkıyla saymak, yörüngeleri saymak demektir.

Küpün boyamalarında iki boyama ancak ve ancak bir dönme birini ötekine götürüyorsa aynı yörüngededir. @fig:pol-opening içindeki 10 küp, her yörüngeden bir boyamadır. $k$ harf üzerindeki $n$ uzunluklu kelimeler için, yerlerin bir $\rho$ çevirmesi @eq:pol-colouring-action ile etki eder ve her harfi bir yer ileri taşır. Yörüngeler, D1'deki ve Bölüm 7'deki kolyelerdir.

## Yörünge-sabitleyen teoremi

@fig:pol-necklace-orbits içindeki resim, uzunluğu 4 olan 16 ikili kelimeyi $C_4$ çevirmeleri altında gösterir. Yörüngelerde 1, 4, 4, 2, 4 ve 1 kelime vardır. $0000$ kelimesinin sabitleyeni bütün $C_4$ grubudur. $0101$ kelimesinin sabitleyeni $\{ e, \rho^2 \}$, $0011$ kelimesinin sabitleyeni $\{ e \}$ kümesidir. Her yörüngede, yörüngenin büyüklüğü ile bir sabitleyenin büyüklüğünün çarpımı 4'tür.

::: figure fig:pol-necklace-orbits {fig=d2-pol-necklace-orbits width=1.0}
Uzunluğu 4 olan 16 ikili kelime, çevirmelerin 6 yörüngesinde. Her sütun bir yörüngedir. Üstte kelime sayısı, altta o yörüngenin bir kelimesini sabit bırakan çevirmeler yazılıdır. Renkli sütunlar, sabitleyeni 1 elemanlı olan yörüngelerdir. Her sütunda iki sayının çarpımı $\lvert C_4 \rvert = 4$'tür.
:::

::: theorem thm:pol-orbit-stabilizer (Yörünge-sabitleyen teoremi)
Bir $G$ permütasyon grubu sonlu bir $Y$ kümesi üzerinde etki etsin ve $y \in Y$ olsun. O zaman $G_y$ sabitleyeni bir permütasyon grubudur ve
$$ \lvert G \cdot y \rvert \cdot \lvert G_y \rvert = \lvert G \rvert . $$
:::

::: proof
$g \cdot y = y$ ve $h \cdot y = y$ ise $(g h) \cdot y = g \cdot y = y$ ve $g^{-1} \cdot y = g^{-1} \cdot (g \cdot y) = y$ olur. Yani $G_y$ çarpım ve ters altında kapalıdır ve $e$'yi içerir.

$G$'nin elemanlarını, yörüngenin $g \cdot y$ noktasına göre sınıflara ayırın. Yörüngede $z = g_0 \cdot y$ noktasını sabitleyin. $g \cdot y = z$ ise $(g_0^{-1} g) \cdot y = g_0^{-1} \cdot z = y$ olur. Yani $g_0^{-1} g \in G_y$ ve bir $h \in G_y$ için $g = g_0 h$ olur. Tersine, her $h \in G_y$ için $(g_0 h) \cdot y = g_0 \cdot y = z$ olur. $h \mapsto g_0 h$ dönüşümü birebir olduğundan, $G$'nin tam $\lvert G_y \rvert$ elemanı $y$'yi $z$'ye götürür. Yörüngenin $\lvert G \cdot y \rvert$ noktasının her biri bu kadar eleman alır ve $G$'nin her elemanı $y$'yi bu noktalardan birine götürür.
:::

::: lean thm:pol-orbit-stabilizer
:::

Teorem, bir küpün dönmeler grubunun mertebesini bulur. Bir dönme üst yüzü 6 yüzün her birine götürebilir, bu yüzden üst yüzün yörüngesinin 6 elemanı vardır. Üst yüzü yerinde tutan bir dönme alt yüzü de yerinde tutar, yani küpü düşey eksen etrafında $0$, $90$, $180$ ya da $270$ derece çevirir. Üst yüzün sabitleyeninin 4 elemanı vardır ve grubun $6 \cdot 4 = 24$ elemanı vardır.

Teorem, D1'de bölmenin neden başarısız olduğunu da açıklar. $G$, $Y$ üzerinde etki ediyorsa ve her sabitleyen $\{e\}$ ise, her yörüngenin $\lvert G \rvert$ elemanı vardır ve $\lvert Y \rvert / \lvert G \rvert$ yörünge bulunur. Yuvarlak bir masada $n$ kişinin oturması yalnızca $e$ ile sabit kalır, bu yüzden orada bölme işe yarar. $0101$ gibi bir kelimenin sabitleyeni daha büyük, yörüngesi daha küçüktür ve bölme başarısız olur.

::: check chk:pol-groups
1. $\{0, \dots, 5\}$ yerlerinin $\rho^0$ ve $\rho^3$ çevirmelerinden oluşan kümenin bir permütasyon grubu olduğunu gösterin ve $001001$ kelimesinin bütün $C_6$ altındaki yörüngesini ve sabitleyenini bulun.
2. $0110$ kelimesinin $D_4$ altındaki yörüngesini ve sabitleyenini bulun ve @thm:pol-orbit-stabilizer içindeki eşitliği kontrol edin.
3. Düzgün bir dörtyüzlünün dönmelerinin sayısını bulmak için @thm:pol-orbit-stabilizer teoremini kullanın.
:::
