---
title: Çok sayıda eşitsizlik üzerinde optimizasyon
source: content/C7-combinatorial-optimization/02-polyhedra-duality/08-pldy-separation.md
source_hash: "4bd21147"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$n = 20$ olsun ve koordinatların boş olmayan bütün $S$ kümeleri için $x(S) \le 20 + 19 + \dots + (21 - |S|)$ eşitsizliklerine bakın. Bunlardan $2^{20} - 1$ tane, yani bir milyondan fazla vardır. Verilen bir $y$ noktasında biri ihlal ediliyor mu? Hepsini test etmemiz gerekmez. $y$'nin koordinatlarını sıralayın. $k$ elemanlı bütün kümeler arasında toplamı en büyük olan, en büyük $k$ koordinattan oluşandır. Demek ki 20 test yeterlidir.

Bu kısım, böyle kısa bir cevabın optimizasyon için yeterli olduğunu gösterir.

## Ayırma problemi

::: definition def:pldy-separation-problem (Ayırma problemi)
$K \subseteq \mathbb{R}^n$ dışbükey bir küme olsun. $K$ için **ayırma problemi** (separation problem) şudur: verilen bir $y \in \mathbb{R}^n$ noktası için $y \in K$ olduğunu söyleyin ya da her $x \in K$ için $cx < cy$ olan bir $c$ satırı bulun. $K$ için bir *ayırma yordamı*, bu problemi çözen bir algoritmadır.
:::

Kapalı bir dışbükey küme için, @thm:cvxs-separation gereğince her $y \notin K$'ye karşılık böyle bir satır vardır. Bir eşitsizlik ailesiyle verilen bir çokyüzlü için, ihlal edilen bir $ax \le \beta < ay$ üyesi bir cevaptır. Yordam sık sık kombinatoryal bir algoritmadır. Örneğin bir $x \ge 0$ noktası ile “$s$'yi içeren ve $t$'yi içermeyen her $U$ kümesi için $x(\delta(U)) \ge 1$” kısıtlarını alın. $x$ kapasiteleriyle $s$ ile $t$ arasında en küçük bir kesimin bir kez hesaplanması bunları ayırır.

## Bir adım

$K$'nin bir noktasını yalnızca bir yordam kullanarak bulan yönteme **elipsoit yöntemi** (ellipsoid method) denir. Yöntem, $K$'yi içeren bir elipsoit tutar ve yordama onun $z$ merkezini sorar. $z \notin K$ ise $K$, elipsoidin $\{x : cx \le cz\}$ yarısında bulunur. Yeni ve daha küçük bir elipsoit bu yarıyı içerir.

$M$ simetrik bir [[positive-definite|pozitif tanımlı]] matris olsun. Merkezi $z$ ve matrisi $M$ olan *elipsoit* şudur:
$$ E(z, M) = \{x \in \mathbb{R}^n : (x - z)^{\mathsf{T}} M^{-1} (x - z) \le 1\} . $$
Tersinir bir $L$ matrisiyle $M = LL^{\mathsf{T}}$'dir ve o zaman $E(z, M) = \{z + Lu : |u| \le 1\}$ olur. Demek ki bir elipsoit, birim yuvarın bir afin dönüşüm altındaki görüntüsüdür. Yarıçapı $R$ olan yuvar için $M = R^2 I$'dır. @fig:pldy-ellipsoid bir adımı gösterir.

::: figure fig:pldy-ellipsoid {fig=c7-pldy-ellipsoid width=0.95}
Düzlemde bir adım. Sol: birim disk, $u_1 \ge 0$ olan yarısı (açık renk) ve merkezi $(1/3, 0)$, yarı eksenleri $2/3$ ile $2/\sqrt{3}$ olan, adımın elipsi (kalın). Elips $(1, 0)$ ve $(0, \pm 1)$'den geçer. Sağ: aynı resim, bir afin dönüşümden sonra. İki resimde de kesikli doğru eski merkezden geçer. Üçgen, aradığımız $K$ kümesidir.
:::

::: lemma lem:pldy-ellipsoid-step (Elipsoit yönteminin bir adımı) {lean="none: not in Mathlib"}
$E = E(z, M)$, $n \ge 2$ olmak üzere $\mathbb{R}^n$'de bir elipsoit ve $c \ne 0$ bir satır olsun. Şunları alın:
$$ z' = z - \frac{1}{n + 1} \cdot \frac{Mc^{\mathsf{T}}}{\sqrt{cMc^{\mathsf{T}}}}, \qquad M' = \frac{n^2}{n^2 - 1} \left( M - \frac{2}{n + 1} \cdot \frac{Mc^{\mathsf{T}} cM}{cMc^{\mathsf{T}}} \right) . $$
O zaman $E' = E(z', M')$, $\{x \in E : cx \le cz\}$'yi içeren bir elipsoittir ve şu geçerlidir:
$$ \frac{\operatorname{vol} E'}{\operatorname{vol} E} = \frac{n}{n + 1} \left( \frac{n^2}{n^2 - 1} \right)^{(n-1)/2} \le e^{-1/(2(n+1))} . $$
$n = 1$ için $\{x \in E : cx \le cz\}$ yarısı, uzunluğu yarıya inmiş bir aralıktır ve $1/2 \le e^{-1/4}$'tür.
:::

::: proof
*Birim yuvara geçiş.* $M = LL^{\mathsf{T}}$ olsun. Ortogonal bir $U$ matrisi için $M = (LU)(LU)^{\mathsf{T}}$ de geçerlidir. Demek ki $L$'yi, $cL$ satırı $-e_1$ yönünü gösterecek biçimde döndürebiliriz: $\sigma = |cL| = \sqrt{cMc^{\mathsf{T}}} > 0$ olmak üzere $cL = -\sigma e_1^{\mathsf{T}}$. $x = z + Lu$ için $c(x - z) = cLu = -\sigma u_1$'dir. Demek ki $E$'nin yarısı, $\{u : |u| \le 1, \ u_1 \ge 0\}$'ın görüntüsüdür.

*Yarım yuvar için elipsoit.* $\alpha = n/(n+1)$ ve $s = n/\sqrt{n^2 - 1}$ olsun. Merkezi $e_1/(n+1)$, $e_1$ yönündeki yarı ekseni $\alpha$ ve öbür yönlerdeki yarı eksenleri $s$ olan elipsoidi alın. $|u| \le 1$ ve $t = u_1 \ge 0$ olsun; o zaman $0 \le t \le 1$ ve $u_2^2 + \dots + u_n^2 \le 1 - t^2$'dir. $u$ noktası yeni elipsoittedir, çünkü
$$ \begin{aligned} \frac{(n+1)^2}{n^2} \left( t - \frac{1}{n+1} \right)^2 + \frac{n^2 - 1}{n^2} (1 - t^2) &= \frac{((n+1)t - 1)^2 + (n^2 - 1)(1 - t^2)}{n^2} \\ &= 1 - \frac{2(n+1)\, t(1 - t)}{n^2} \le 1 . \end{aligned} $$

*Geri dönüş.* $u \mapsto z + Lu$ altındaki görüntünün merkezi $z + Le_1/(n+1)$'dir. $L^{\mathsf{T}} c^{\mathsf{T}} = -\sigma e_1$'den $Mc^{\mathsf{T}} = LL^{\mathsf{T}} c^{\mathsf{T}} = -\sigma L e_1$ elde ederiz. Demek ki $Le_1 = -Mc^{\mathsf{T}}/\sigma$'dır ve merkez $z'$'dür. Görüntünün matrisi $L D L^{\mathsf{T}}$'dir; burada $D$, elemanları $\alpha^2, s^2, \dots, s^2$ olan köşegen matristir. $\alpha^2/s^2 = (n-1)/(n+1) = 1 - 2/(n+1)$ olduğundan şu geçerlidir:
$$ LDL^{\mathsf{T}} = s^2 \left( LL^{\mathsf{T}} - \frac{2}{n+1} Le_1 (Le_1)^{\mathsf{T}} \right) = M' . $$

*Hacim.* Dönüşüm bütün hacimleri $|\det L|$ ile çarpar (@thm:det-volume). Demek ki oran, yuvar için olan orandır: $\alpha s^{n-1}$. $1 + t \le e^t$'yi iki kez kullanın: $\alpha = 1 - \frac{1}{n+1} \le e^{-1/(n+1)}$ ve $s^2 = 1 + \frac{1}{n^2 - 1} \le e^{1/(n^2-1)}$. Demek ki
$$ \alpha\, (s^2)^{(n-1)/2} \le e^{-1/(n+1)} \, e^{1/(2(n+1))} = e^{-1/(2(n+1))} . $$
$n = 1$ için iddia $1/2 \le e^{-1/4} = 0.7788\dots$'dir ve bu doğrudur.
:::

Çarpan yüksek boyutlarda 1'e yakındır:

| $n$ | 1 | 2 | 3 | 10 | 100 |
| --- | --- | --- | --- | --- | --- |
| çarpan | 0.5000 | 0.7698 | 0.8438 | 0.9511 | 0.9950 |
| sınır | 0.7788 | 0.8465 | 0.8825 | 0.9556 | 0.9951 |

$K$'ye, $c$'ye ya da $E$'nin biçimine bağlı değildir.

## Yöntem

::: algorithm alg:pldy-ellipsoid-method (Elipsoit yöntemi) {lean="none: a program with real arithmetic"}
Girdi: bir $R$ yarıçapı, bir $N$ üst sınırı ve $y \in K$ olduğunu söyleyen ya da her $x \in K$ için $cx \le cy$ olan bir $c \ne 0$ satırı veren bir yordam.
1. $z = 0$ ve $M = R^2 I$ alın.
2. Yordama $z$'yi sorun. $z \in K$ ise $z$'yi döndürün.
3. $N$ adım yapıldıysa “hiçbir nokta bulunamadı” cevabıyla durun.
4. $z$ ve $M$'nin yerine @lem:pldy-ellipsoid-step içindeki $z'$ ve $M'$'yü koyun ve 2. adıma gidin. $n = 1$ için aralığın yarısını alın.
:::

::: theorem thm:pldy-ellipsoid (Elipsoit yönteminin adım sayısı) {lean="none: not in Mathlib"}
$K \subseteq \mathbb{R}^n$, merkezi 0 ve yarıçapı $R$ olan yuvarın içinde dışbükey bir küme olsun ve $K$, yarıçapı $r > 0$ olan bir yuvar içersin. O zaman @alg:pldy-ellipsoid-method, gerçek sayılarla kesin aritmetik kullanıldığında ve $N$ üst sınırı olmadan, en çok $2n(n+1) \ln(R/r)$ adım sonra $K$'nin bir noktasını döndürür.
:::

::: proof
Başlangıçta $K \subseteq E(0, R^2 I)$'dır. $K \subseteq E$ ise ve $z$ merkezi $K$'de değilse, yordam $K$ üzerinde $cx \le cz$ olan bir $c \ne 0$ satırı verir. Demek ki $K$, $E$'nin yarısında, lemma gereğince de $E'$'de bulunur. $N$ adımdan sonra hacim, birinci yuvarın hacminin en çok $e^{-N/(2(n+1))}$ katıdır. En az, yarıçapı $r$ olan bir yuvarın hacmidir. Yuvarların hacimleri yarıçapın $n$. kuvvetiyle orantılıdır, dolayısıyla
$$ r^n \le e^{-N/(2(n+1))} R^n, \qquad \text{buradan} \quad N \le 2n(n+1) \ln \frac{R}{r} . $$
Demek ki yöntem en çok bu sayıda adım yapar. Yalnızca $K$'nin bir noktasıyla durur.
:::

$K$'nin boş olmadığını bilmiyorsak üst sınır olarak $N = \lfloor 2n(n+1) \ln(R/r) \rfloor$ alın. O zaman “hiçbir nokta bulunamadı” cevabı, $K$'nin yarıçapı $r$ olan hiçbir yuvar içermediğini ispatlar. Adım sayısı boyuta ve $\ln(R/r)$'ye bağlıdır, *eşitsizliklerin sayısına bağlı değildir*. Her adım, yordamın bir çağrısını ve $O(n^2)$ işlem gerektirir.

::: example ex:pldy-ellipsoid-run (Düzlemde dört adım)
Yarıçapı $R = 5$ olan diskten başlayarak $x_1 \ge 2$, $x_2 \ge 1$, $2x_1 + x_2 \le 6$ üçgeninin bir noktasını arayın. Yordam, ihlal edilen ilk satırı döndürür.

| adım | merkez | alan | ihlal edilen satır |
| --- | --- | --- | --- |
| 0 | $(0, 0)$ | 78.54 | $x_1 \ge 2$ |
| 1 | $(1.667, 0)$ | 60.46 | $x_1 \ge 2$ |
| 2 | $(2.778, 0)$ | 46.54 | $x_2 \ge 1$ |
| 3 | $(2.778, 2.222)$ | 35.83 | $2x_1 + x_2 \le 6$ |
| 4 | $(2.131, 1.252)$ | 27.58 | yok |

Alanlar her seferinde 0.7698 çarpanıyla küçülür. Üçgenin içindeki en büyük diskin yarıçapı 0.191'dir ve teorem $\lfloor 12 \ln(5/0.191) \rfloor = 39$ adıma izin verir. Yönteme dört adım yeter.
:::

## Bir noktadan optimuma

$K$'nin en iyi noktasını bulmak için, $z$ merkezi $K$'deyken de devam edin. Onu not edin ve amaç fonksiyonuyla kesin. Daha iyi $x$ noktaları $cx \ge cz$'yi sağlar, dolayısıyla sıradaki adım için $-c$ satırını kullanın. Hacim küçülmeyi sürdürür. Yeterince adımdan sonra $K$'nin, değeri not edilen en iyi değerden çok daha büyük olan hiçbir parçası kalmaz. Demek ki optimumu küçük bir hatayla elde ederiz.

Rasyonel veriler için optimumu kesin olarak ve polinom zamanda isteriz. Bunun için üç ekleme gerekir. Karekökler yuvarlanır ve her elipsoit, $K$'yi hâlâ içersin diye biraz büyütülür. Dört kasabanın mükemmel eşlemeleri gibi, iç noktası olmayan çokyüzlüler ayrıca ele alınmalıdır. İyi bir yaklaşımdan da kesin optimum, paydası küçük bir kesre yuvarlanarak bulunmalıdır. Grötschel, Lovász ve Schrijver'in kitabı [@grotschellovaszschrijver1988, Bölüm 3 ve 6] bu işi yapar; biz sonucu ifade ediyoruz. Rasyonel verilerin büyüklüğü, Kısım 1.2'deki gibi bit sayısıdır.

::: theorem thm:pldy-gls (Ayırma ve optimizasyon, yalnızca ifade) {lean="none: stated with its source"}
Rasyonel çokyüzlülerden oluşan bir sınıf alın. Sınıftaki her $P \subseteq \mathbb{R}^n$ için, $P$'nin her biri en çok $\varphi$ büyüklüğünde olan rasyonel eşitsizliklerle bir betimlemesi olacak biçimde bir $\varphi$ sayısı verilmiş olsun. O zaman şunlar denktir.

1. $P$ ve rasyonel $y$ noktaları için ayırma problemi; $n$'ye, $\varphi$'ye ve $y$'nin büyüklüğüne göre polinom olan bir zamanda çözülebilir.
2. Rasyonel $c$ satırları için; $n$'ye, $\varphi$'ye ve $c$'nin büyüklüğüne göre polinom olan bir zamanda $\max \{cx : x \in P\}$'nin bir optimal çözümü bulunabilir ya da $P$'nin boş olduğu ya da maksimumun sonsuz olduğu söylenebilir.
:::

İki maddede de cevaplar kesindir. Eşitsizliklerin sayısı hiçbir rol oynamaz. Köşelerinin koordinatları 0 ve 1 olan, kombinatoryal bir problemin politopu için, $n$'ye göre polinom olan böyle bir $\varphi$ vardır. Demek ki böyle problemlerden oluşan bir sınıf için *en iyi kümeyi bulan hızlı bir algoritma ancak ve ancak politoplar için hızlı bir ayırma yordamı varsa vardır*.

Teoremi, bir problemin polinom zamanda çözülebildiğini öğrenmek için kullanırız. Bu cildin bir ispatı ona dayanıyorsa, Kısım 9.5'teki gibi, metin bunu söyler. Verdiği algoritmalar uygulamada yavaştır ve bu cildin çoğu problemi için daha iyilerini buluruz. @exr:pldy-polar özel bir durumda bir yönü ispatlar.

::: check chk:pldy-separation
1. $[0, 1]^n$ küpü için bir ayırma yordamı, $|x| \le 1$ yuvarı için de bir tane verin. İkincisi hangi satırı döndürür?
2. Birim diskte $c = (0, 1)$ olsun. $z'$ ve $M'$'yü formüllerden hesaplayın.
3. Elipsoidin $z$ merkezi, bir ailenin her eşitsizliğini sağlıyor. Yöntem ne yapar? $cx$'i maksimize etmek istersek ne olur?
:::
