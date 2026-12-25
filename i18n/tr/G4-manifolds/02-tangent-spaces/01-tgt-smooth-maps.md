---
title: Pürüzsüz dönüşümler
source: content/G4-manifolds/02-tangent-spaces/01-tgt-smooth-maps.md
source_hash: "c85edc78"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bölüm 1, üzerinde analiz yapabilelim diye bir manifolda haritalarını verdi. İlk kullanım, bir manifold üzerindeki bir fonksiyonun ne zaman pürüzsüz olduğunu ve iki manifold arasındaki bir dönüşümün ne zaman pürüzsüz olduğunu söylemektir. Her iki durumda kural aynıdır: dönüşüme haritalar aracılığıyla bakın ve sonucun N2 anlamında pürüzsüz olup olmadığını sorun.

## Haritalarda pürüzsüz dönüşümler

$M$ pürüzsüz bir $m$-manifold, $N$ pürüzsüz bir $n$-manifold olsun. Bir $F \colon M \to N$ dönüşümü, formülü olmayan bir noktalar kümesidir. $M$'nin bir $(U, \varphi)$ haritası ve $N$'nin bir $(V, \psi)$ haritası, onu $\mathbb{R}^m$ ve $\mathbb{R}^n$'nin açık kümeleri arasında bir dönüşüme çevirir ve bu dönüşümün türevini alabiliriz.

::: definition def:tgt-smooth-map (Pürüzsüz dönüşüm)
$M$ ve $N$, boyutları $m$ ve $n$ olan pürüzsüz manifoldlar olsun. Her $p \in M$ noktasının $p$'de bir $(U, \varphi)$ pürüzsüz haritası ve $F(p)$'de $F(U) \subseteq V$ olacak şekilde bir $(V, \psi)$ pürüzsüz haritası varsa ve
$$ \hat{F} = \psi \circ F \circ \varphi^{-1} \colon \varphi(U) \to \psi(V) $$ {#eq:tgt-local-rep}
yerel temsilcisi $\mathbb{R}^m$ ve $\mathbb{R}^n$'nin açık kümeleri arasında bir dönüşüm olarak pürüzsüzse, $F \colon M \to N$ dönüşümüne **pürüzsüz dönüşüm** (smooth map) denir. $\mathbb{R}$'nin haritası $\mathrm{id}$ alınmak üzere, pürüzsüz bir $f \colon M \to \mathbb{R}$ dönüşümüne **manifold üzerinde pürüzsüz fonksiyon** (smooth function on a manifold) denir. $M$ üzerindeki pürüzsüz fonksiyonlar $C^\infty(M)$ kümesini oluşturur.
:::

::: lean def:tgt-smooth-map
:::

@fig:tgt-smooth-in-charts içindeki resim, @eq:tgt-local-rep içindeki dönüşümler karesini çizer. $F$ dönüşümü üstten geçer, haritalar aşağı iner ve $\hat{F}$ alttan geçer. Bir $f$ fonksiyonu için $\mathbb{R}$'nin haritası birim dönüşümdür ve yerel temsilci $\hat{f} = f \circ \varphi^{-1}$ olur.

::: figure fig:tgt-smooth-in-charts {fig=g4-tgt-smooth-in-charts width=1.0}
Haritalarda bir pürüzsüz dönüşüm. (a) $S^2$ üzerinde bir $p$ noktası çevresinde, bir eğri ızgarası taşıyan bir $U$ yaması. (b) Onun stereografik $\varphi_N$ haritasındaki $\varphi(U)$ görüntüsü. (c) $S^2$'nin $x$ ekseni çevresinde $\pi/3$ kadarlık $F$ dönmesi ve $\psi = \varphi_N$ için, ızgaranın $\hat{F} = \psi \circ F \circ \varphi^{-1}$ yerel temsilcisi altındaki görüntüsü. (d) Küre üzerindeki $F(U)$ görüntüsü. (b)'den (c)'ye giden dönüşüm pürüzsüz olduğu için $F$ pürüzsüzdür.
:::

Tanım, her noktada bir harita çifti ister. Cevap çifte bağlı mıdır? Bağlı değildir ve nedeni haritaların uyumluluğudur. $(U', \varphi')$ ve $(V', \psi')$, $p$ ve $F(p)$ noktalarında $F(U') \subseteq V'$ olan iki başka pürüzsüz harita olsun. $\varphi'(p)$ yakınında,
$$ \psi' \circ F \circ \varphi'^{-1} = (\psi' \circ \psi^{-1}) \circ (\psi \circ F \circ \varphi^{-1}) \circ (\varphi \circ \varphi'^{-1}) . $$
Dıştaki iki dönüşüm pürüzsüz haritaların geçiş dönüşümleridir ve pürüzsüzdürler. Öklid uzaylarının açık kümeleri arasındaki pürüzsüz dönüşümlerin bileşkesi, N2'nin [[chain-rule|zincir kuralı]] gereğince pürüzsüzdür. Yani yerel temsilci, $p$'deki bir harita çiftinde ancak ve ancak her çiftte pürüzsüzse pürüzsüzdür. Bölüm 1'in pürüzsüz uyumlu haritalarda ısrar etmesinin nedeni budur.

$F(U) \subseteq V$ koşulu biraz dikkat ister. $F$ sürekliyse $U$'yu açık bir küme olan $U \cap F^{-1}(V)$'ye küçültebiliriz ve koşul sağlanır. Pürüzsüz bir dönüşüm süreklidir: $p$ yakınında o, sürekli dönüşümlerin bileşkesi olan $\psi^{-1} \circ \hat{F} \circ \varphi$'dir. Uygulamada önce $F$'nin sürekli olduğunu kontrol ederiz, sonra yerel temsilcileri test ederiz.

::: proposition prop:tgt-composition (Pürüzsüz dönüşümlerin bileşkeleri)
$F \colon M \to N$ ve $G \colon N \to P$ pürüzsüz dönüşümler olsun. O zaman $G \circ F$ pürüzsüzdür. $M$'nin birim dönüşümü pürüzsüzdür ve her pürüzsüz $\varphi \colon U \to \varphi(U)$ haritası, tersi pürüzsüz olan pürüzsüz bir dönüşümdür.
:::

::: proof
$p \in M$ olsun. $G(F(p))$'de bir $(W, \chi)$ haritası, $F(p)$'de $G(V) \subseteq W$ olan bir $(V, \psi)$ haritası ve $p$'de $F(U) \subseteq V$ olan bir $(U, \varphi)$ haritası alın. Bunlar yukarıdaki gibi süreklilikle vardır. O zaman
$$ \chi \circ (G \circ F) \circ \varphi^{-1} = (\chi \circ G \circ \psi^{-1}) \circ (\psi \circ F \circ \varphi^{-1}) $$
ifadesi, Öklid uzaylarının açık kümeleri arasındaki pürüzsüz dönüşümlerin bileşkesidir, dolayısıyla pürüzsüzdür. Birim dönüşüm için, $\varphi$ ve $\varphi$ haritalarındaki yerel temsilci $\varphi(U)$'nun birim dönüşümüdür. Bir $\varphi$ haritası için $U$'ya $\varphi$ haritasını, $\varphi(U)$'ya $\mathrm{id}$ haritasını verin. O zaman $\varphi$ ve $\varphi^{-1}$'in her iki yerel temsilcisi de $\varphi(U)$'nun birim dönüşümüdür.
:::

::: lean prop:tgt-composition
:::

Son ifade, yeni dilde pürüzsüz bir haritanın tersi pürüzsüz olan pürüzsüz bir dönüşüm olduğunu söyler. Şimdi tanımı Bölüm 1'in uzayları üzerinde test edelim.

## Dört örnek

::: example ex:tgt-height (Kürenin yükseklik fonksiyonu)
$S^2$ üzerindeki $h(x, y, z) = z$ yükseklik fonksiyonu pürüzsüzdür. $\varphi_N^{-1}(\mathbf{u}) = \big( 2\mathbf{u}, s - 1 \big)/(s + 1)$ ve $s = \lVert \mathbf{u} \rVert^2$ olan stereografik $\varphi_N$ haritasında (@ex:smf-stereographic) yerel temsilci şudur:
$$ \hat{h}(\mathbf{u}) = h \circ \varphi_N^{-1}(\mathbf{u}) = \frac{s - 1}{s + 1} . $$ {#eq:tgt-height-north}
Bu, iki polinomun, paydası en az $1$ olan bir oranıdır, dolayısıyla $\mathbb{R}^2$ üzerinde pürüzsüzdür. $\varphi_N$ haritası kuzey kutbu $N$'yi içermez. $\varphi_S^{-1}(\mathbf{u}) = (2\mathbf{u}, 1 - s)/(1 + s)$ olan $\varphi_S$'de $\hat{h}(\mathbf{u}) = (1 - s)/(1 + s)$ buluruz. Bu, $\mathbf{0} = \varphi_S(N)$ yakınında pürüzsüzdür.
:::

@eq:tgt-height-north içindeki $\hat{h}$'nin seviye kümeleri $s = \text{sabit}$ çemberleridir: düzlemde görülen enlem çemberleri. Aynı argüman her $f(x, y, z)$ polinomu için, daha genel olarak $\mathbb{R}^3$'ün $S^2$'yi içeren bir açık kümesi üzerindeki her pürüzsüz $f$ fonksiyonu için de çalışır. $f \circ \varphi^{-1}$ yerel temsilcisi, $f$'nin $\mathbb{R}^3$'e giden pürüzsüz $\varphi^{-1}$ dönüşümüyle bileşkesidir. Yani $\mathbb{R}^3$'ün pürüzsüz bir fonksiyonunun $S^2$'ye kısıtlaması pürüzsüzdür. Aynısı $S^n$ için, matrisler uzayındaki $SO(3)$ için ve haritalarının tersleri, çevresindeki uzaya giden pürüzsüz dönüşümler olan her manifold için geçerlidir.

::: example ex:tgt-inclusion (Kürenin içerme dönüşümü)
$\iota \colon S^2 \to \mathbb{R}^3$ içerme dönüşümü pürüzsüzdür. $\mathbb{R}^3$'ün $\mathrm{id}$ haritasıyla, $\varphi_N$ haritasındaki yerel temsilcisi $\varphi_N^{-1}$'in kendisidir ve bu pürüzsüzdür. Görüntüsü açık değildir, bu yüzden $\iota$, açık herhangi bir kümenin üzerine bir difeomorfizma değildir. Bölüm 3 böyle bir dönüşüme gömme der.
:::

::: example ex:tgt-quotient (Projektif düzlemin bölüm dönüşümü)
$\pi \colon S^2 \to \mathbb{R}P^2$, $\pi(\mathbf{x}) = [\mathbf{x}]$, @def:smf-real-projective-space içindeki bölüm dönüşümü olsun. Bu dönüşüm pürüzsüzdür. $U_3 = \{ z \ne 0 \}$ üzerinde $\varphi_3[x : y : z] = (x/z, y/z)$ afin haritasını (@eq:smf-affine-chart) ve $S^2$'nin $\varphi_N$ haritasını alın. $z \ne 0$ olan $\{ s \ne 1 \}$ açık kümesi üzerinde şu eşitlik vardır:
$$ \hat{\pi}(\mathbf{u}) = \varphi_3 \circ \pi \circ \varphi_N^{-1}(\mathbf{u}) = \frac{2\mathbf{u}}{s - 1} . $$ {#eq:tgt-quotient-local}
Bu, $s \ne 1$ olan yerde pürüzsüzdür. Genel olarak $\varphi_i \circ \pi$, $\{ x^i \ne 0 \}$ üzerindeki pürüzsüz $\mathbf{x} \mapsto (x^j/x^i)_{j \ne i}$ dönüşümünün $S^2$'ye kısıtlamasıdır, dolayısıyla $\pi$'nin her yerel temsilcisi pürüzsüzdür.
:::

::: example ex:tgt-column (Kuzey kutbuna etki eden dönme grubu)
$F \colon SO(3) \to S^2$, $F(A) = A\mathbf{e}_3$ olsun; bu, kuzey kutbunun görüntüsüdür. $A$'nın üçüncü sütunu bir birim vektördür, bu yüzden $F$'nin değerleri $S^2$ içindedir. $F$, matrisler üzerindeki bir doğrusal dönüşümün kısıtlamasıdır. $SO(3)$'ün bir $c$ Cayley haritasında (@prop:smf-cayley), $F \circ c^{-1}(\mathbf{w}) = (I - \hat{\mathbf{w}})(I + \hat{\mathbf{w}})^{-1}\mathbf{e}_3$ ifadesi $\mathbb{R}^3$'e giden pürüzsüz bir dönüşümdür, çünkü bir matrisin tersi elemanlarının pürüzsüz bir fonksiyonudur. Ardından bir stereografik harita uygulamak pürüzsüz bir yerel temsilci verir. Yani $F$ pürüzsüzdür. Onun $I$ noktasındaki diferansiyeli @sec:tgt-differential kısmında hesaplanır.
:::

## Difeomorfizmalar

::: definition def:tgt-diffeomorphism (Difeomorfizma)
Birebir örten olan ve tersi $F^{-1} \colon N \to M$ pürüzsüz olan pürüzsüz bir $F \colon M \to N$ dönüşümüne **manifoldların difeomorfizması** (diffeomorphism of manifolds) denir. Aralarında bir difeomorfizma bulunan iki manifolda **difeomorf** (diffeomorphic) denir.
:::

::: lean def:tgt-diffeomorphism
:::

Birim haritalarıyla $\mathbb{R}^n$'nin açık kümeleri için bu, N2'nin [[diffeomorphism|difeomorfizması]]dır. Difeomorf manifoldlar analiz açısından aynıdır. Bir difeomorfizma bir homeomorfizmadır ve @prop:tgt-composition iki difeomorfizmanın bileşkesinin ve bir difeomorfizmanın tersinin difeomorfizma olduğunu gösterir. Her pürüzsüz $\varphi \colon U \to \varphi(U)$ haritası, @prop:tgt-composition gereğince bir difeomorfizmadır.

İşte birkaç ilk örnek. $S^2$'nin dönmeleri $S^2$'nin difeomorfizmalarıdır, çünkü bir $A$ dönmesi ve tersi $A^{\mathsf T}$, $\mathbb{R}^3$'ün doğrusal dönüşümleridir. Antipodal dönüşüm $\mathbf{x} \mapsto -\mathbf{x}$ aynı nedenle $S^2$'nin bir difeomorfizmasıdır. Stereografik haritalarda $\varphi_S \circ (-\mathrm{id}) \circ \varphi_N^{-1}(\mathbf{u}) = -\mathbf{u}$ biçimini alır. $\mathbb{R}^4$'teki $S^1 \times S^1$ simidi ile $\mathbb{R}^3$'teki dönel simit, birinin iki açısını ötekinin iki açısına gönderen dönüşümle difeomorftur.

Bölüm 1 doğru hakkında bir soru bıraktı. $\varphi(t) = t$ ve $\psi(t) = t^3$ haritaları, $\mathbb{R}$ kümesi üzerinde iki farklı maksimal atlas verir (@prop:smf-cube-root). $\mathbb{R}_\psi$, $\psi$ atlasıyla doğru; $\mathbb{R}$ ise olağan atlasla doğru olsun.

::: proposition prop:tgt-cube-root (İki doğru difeomorftur) {lean="none: this library has not stated it yet"}
$F \colon \mathbb{R}_\psi \to \mathbb{R}$, $F(t) = t^3$ dönüşümü bir difeomorfizmadır. Yani bir küme üzerindeki iki farklı pürüzsüz yapı, difeomorf manifoldlar verebilir.
:::

::: proof
$F$ dönüşümü, tersi $F^{-1}(t) = t^{1/3}$ olan birebir örten bir dönüşümdür. $\psi$ ve $\mathrm{id}$ haritalarında yerel temsilcisi $\mathrm{id} \circ F \circ \psi^{-1}(s) = (s^{1/3})^3 = s$ olur. $F^{-1}$'in $\mathrm{id}$ ve $\psi$ haritalarındaki yerel temsilcisi $\psi \circ F^{-1}(t) = (t^{1/3})^3 = t$ olur. İkisi de $\mathbb{R}$'nin birim dönüşümüdür ve bu pürüzsüzdür.
:::

$F$'nin $\mathbb{R}$ kümesinin birim dönüşümü olmadığına dikkat edin. $\mathbb{R}_\psi \to \mathbb{R}$ birim dönüşümünün yerel temsilcisi $s \mapsto s^{1/3}$'tür ve bu, $0$'da pürüzsüz değildir. Yani birim dönüşüm bir homeomorfizmadır ama bir difeomorfizma değildir; $t \mapsto t^3$ dönüşümü ise bir difeomorfizmadır. İki atlas farklıdır ama manifoldların özellikleri aynıdır.

Bir uzay üzerindeki her pürüzsüz yapı çifti bu yolla difeomorf müdür? Düşük boyutlarda cevap çoğu zaman evettir. Milnor 1956'da genel olarak cevabın hayır olduğunu gösterdi [@milnor1956]. $S^7$'ye homeomorf ama ona difeomorf olmayan pürüzsüz $7$-manifoldlar kurdu; bunlar ilk egzotik kürelerdir. Kervaire 1960'ta hiçbir pürüzsüz yapısı olmayan $10$ boyutlu bir topolojik manifold buldu [@kervaire1960]. Yani bir topolojik manifoldun hiç pürüzsüz yapısı olmayabilir, bir tane olabilir ya da birbirine difeomorf olmayan birkaç tane olabilir. Bu sonuçlar bu kitabın çok ötesinde araçlar ister ve biz onları yalnızca belirtiriz.

::: check chk:tgt-smooth-maps
1. $h(x, y, z) = z$ yükseklik fonksiyonunu stereografik $\varphi_S$ haritasında yazın ve gradyanının sıfır olduğu noktaları bulun.
2. $\mathbb{R}_\psi \to \mathbb{R}_\psi$, $t \mapsto 2t$ dönüşümü pürüzsüz müdür? İki tarafta da $\psi(t) = t^3$ haritasını kullanın.
3. $S^2 \to \mathbb{R}P^2$ dönüşümü neden süreklidir? @def:smf-real-projective-space içindeki topolojiyi kullanın.
:::
