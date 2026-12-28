---
title: "İnvolüsyondaki integraller"
source: content/C8-classical-mechanics/10-liouville-arnold/01-larn-opening.md
source_hash: "6b2a5e38"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir integral bir boyut eksiltir: hareket bir seviye kümesi üzerinde kalır. Bir serbestlik derecesi için bu yeter, çünkü $H$'nin seviye kümeleri eğrilerdir. $n$ serbestlik derecesi için faz uzayının boyutu $2n$'dir. Yörüngeleri bulmak için $2n - 1$ integral gerekiyormuş gibi görünebilir. Gerçekte, Poisson parantezleri sıfırsa bunların $n$ tanesi yeter.

## İki tanım

Bu bölümde $(N, \omega)$, $2n$ boyutlu bir simplektik manifold, örneğin $T^*Q$'dur ve bütün fonksiyonlar pürüzsüzdür.

::: definition def:larn-involution (İnvolüsyon) {lean="none: math3-lean has this definition for a phase space that is an open set of a vector space, not yet for every symplectic manifold"}
$N$ üzerindeki $F_1, \dots, F_n$ pürüzsüz fonksiyonları şu koşulu sağlıyorsa onlara $H$ Hamilton fonksiyonunun **involüsyondaki integraller**i (integrals in involution) denir:
$$ \{F_i, H\} = 0 \quad\text{ve}\quad \{F_i, F_j\} = 0 \qquad \text{şunların hepsi için: } i, j . $$ {#eq:larn-involution}
:::

Birinci koşul her $F_i$'nin bir [[first-integral|ilk integral]] olduğunu söyler (@prop:cano-first-integral). İkincisi her $F_i$'nin her $F_j$'nin akışı boyunca sabit olduğunu söyler. $F_1 = H$ alınabilir; o zaman birinci koşul ikincinin bir parçasıdır.

::: definition def:larn-integrable (İntegrallenebilir sistem) {lean="none: math3-lean has this definition for a phase space that is an open set of a vector space, not yet for every symplectic manifold"}
$H$'nin, $2n = \dim N$ olmak üzere, $dF_1, \dots, dF_n$'nin doğrusal bağımlı olduğu noktaların kümesi sıfır ölçülü olacak biçimde involüsyonda $n$ tane $F_1, \dots, F_n$ integrali varsa, $(N, \omega, H)$ sistemine **Liouville anlamında integrallenebilir sistem** (Liouville integrable system) denir.
:::

Sıfır ölçülü, her haritada sıfır ölçülü demektir ve bu, haritalara bağlı değildir (@prop:pou-measure-zero-invariant). $dF_1, \dots, dF_n$ bir noktada bağımsızsa o noktaya regüler deriz. Regüler noktalar bir açık küme oluşturur ve tanım gereğince bu küme yoğundur. @prop:larn-lagrangian önermesinde göreceğimiz gibi, regüler bir noktada $n$, involüsyondaki bağımsız fonksiyonların olabilecek en büyük sayısıdır. Demek ki tanım olabildiğince çoğunu ister.

::: pitfall pit:larn-integrable (Tanımın istemediği şeyler)
- İntegrallerin her yerde bağımsız olmasını istemez. Sarkacın bir denge noktasında $dH = 0$'dır ve sarkaç integrallenebilirdir.
- Bağımsız fonksiyonlar yetmez. $q^1$ ve $p_1$ koordinatları bağımsızdır, ama $\{q^1, p_1\} = 1$'dir.
- $dH \ne 0$ olan bir noktanın yakınında her zaman $p_1 = H$ olan kanonik koordinatlar vardır ve $p_1, \dots, p_n$ involüsyondadır [@arnold1989, §43]. Tanım, $N$'nin tamamı üzerinde fonksiyonlar ister. Bu, bütün sistemin bir özelliğidir.
:::

## Örnekler

::: example ex:larn-one-degree (Bir serbestlik derecesi)
$n = 1$ ve $F_1 = H$ olsun. Sistem ancak ve ancak $H$'nin kritik noktaları sıfır ölçülüyse integrallenebilirdir. $H = \frac12p^2 - \cos q$ için kritik noktalar $m \in \mathbb{Z}$ olmak üzere $(\pi m, 0)$'dır, dolayısıyla sarkaç integrallenebilirdir.
:::

::: example ex:larn-free (Serbest parçacık)
$T^*\mathbb{R}^n$ üzerinde $H = \lvert p \rvert^2/(2m)$ ve $F_i = p_i$ olsun. Bütün parantezler sıfırdır ve $dp_1, \dots, dp_n$ her yerde bağımsızdır. $p = \text{sabit}$ seviye kümeleri $\mathbb{R}^n$'nin kopyalarıdır. Kompakt değildirler ve durgunluk dışında hiçbir hareket geri dönmez.
:::

::: example ex:larn-oscillators (Osilatörler)
$\mathbb{R}^{2n}$ üzerinde şunlar alınsın:
$$ H = \sum_{i = 1}^nF_i , \qquad F_i = \tfrac12\bigl( p_i^2 + \nu_i^2(q^i)^2 \bigr) , \qquad \nu_i > 0 . $$ {#eq:larn-oscillators}
Her $F_i$ yalnızca kendi $(q^i, p_i)$ çiftine bağlıdır, dolayısıyla bütün parantezler sıfırdır. Diferansiyeller ancak ve ancak en az bir $(q^i, p_i)$ çiftinin $(0, 0)$ olduğu yerde bağımlıdır. Bu, $2n - 2$ boyutlu doğrusal alt uzayların sonlu bir birleşimidir ve sıfır ölçülüdür. Normal koordinatlarda (@thm:sosc-normal-modes), dejenere olmayan bir minimum etrafındaki küçük salınımların her sistemi, doğrusallaştırmadan sonra bu biçimdedir.
:::

::: example ex:larn-central (Merkezî alan)
Düzlemde, potansiyel enerjisi $U(r)$, $r > 0$, ve kütlesi $m$ olan bir noktanın integralleri $H$ ve $M = q^1p_2 - q^2p_1$'dir. Kutupsal koordinatlarda
$$ H = \frac1{2m}\Bigl( p_r^2 + \frac{p_\theta^2}{r^2} \Bigr) + U(r) , \qquad M = p_\theta . $$ {#eq:larn-central}
$\theta$, $H$'de bulunmadığından $\{M, H\} = 0$'dır. $dM = dp_\theta$ olduğundan diferansiyeller tam olarak $\partial H/\partial p_r = 0$ ve $\partial H/\partial r = 0$ olan yerde, yani $p_r = 0$ ve $M$ değeri için $U_{\mathrm{eff}}'(r) = 0$ olan yerde bağımlıdır. Bunlar çembersel yörüngelerin durumları ile $U' = 0$ olan durgun durumlardır. $p_r = 0$ kümesi sıfır ölçülüdür, dolayısıyla sistem integrallenebilirdir. Uzayda $H$, $\lvert\mathbf{M}\rvert^2$ ve $M_3$, @prop:cano-angular-brackets gereğince involüsyondadır.
:::

::: example ex:larn-top (Simetrik topaç)
@def:rigb-heavy-top tanımındaki simetrik ağır topacın konfigürasyon uzayı $SO(3)$'tür, dolayısıyla $n = 3$'tür. İntegralleri $H$, açısal momentumun cismin ekseni boyunca $M_3$ bileşeni ve düşey boyunca $M_z$ bileşenidir (@prop:rigb-top-integrals). İnvolüsyondadırlar ve sıfır ölçülü bir kümenin dışında bağımsızdırlar. Bunu @exr:larn-top alıştırmasında ispatlarsınız. Düzgün presesyonlar üzerinde ve ayrıca @prop:rigb-sleeping-top önermesindeki uyuyan topaçta bağımlıdırlar. Serbest katı cisim de integrallenebilirdir (@prop:rigb-integrals). Asal momentlerinin (@def:rigb-principal-moments) en az ikisi birbirinden farklıysa $H$, $\lvert\mathbf{M}\rvert^2$ ve $M_z$'yi alın. Hepsi eşitse $H$, $M_3$ ve $M_z$'yi alın.
:::

Peki çift sarkaç? $n = 2$ için $H$ dışında bir integral daha gerekir. Düşük enerjilerde hareketi iki osilatörünkine yakındır. Daha yüksek enerjilerde @fig:lagm-chaos içindeki hareketler üstel hızla ayrılır ve bu bölümün torları üzerindeki hiçbir hareketin böyle yapmadığını göreceğiz. Bu sayısal bir kanıttır, bir ispat değildir. Dullin, integrallenebilir bir limit durumunun yakınındaki parametreler için, çift sarkacın kaotik olduğunu Melnikov'un yöntemiyle ispatlar [@dullin1994]. Bu sonucu kullanmıyoruz.

::: check chk:larn-opening
1. $n = 2$ ve $H = \frac12(p_1^2 + p_2^2) + U(q^1)$ olsun. İnvolüsyonda iki integral bulun. Bunlar ne zaman sıfır ölçülü bir kümenin dışında bağımsızdır?
2. $q^1 + p_2$ ve $q^2 + p_1$, $\mathbb{R}^4$ üzerinde involüsyonda mıdır?
3. @ex:larn-oscillators örneğinde $F_1, \dots, F_n$ yerine $H, F_2, \dots, F_n$ kullanın. Bunlar nerede bağımlıdır?
:::
