---
title: “Hayır” için bir sertifika
source: content/C7-combinatorial-optimization/01-graph-problems/04-gopt-characterization.md
source_hash: "38c526f3"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## İki cevap, iki sertifika

Dört kişi dört işe başvuruyor ve her kişi işlerden bazılarını yapabiliyor. Hepsi, her biri farklı olmak üzere birer iş alabilir mi? Bu, [[bipartite-graph|iki parçalı bir çizge]]de bir [[perfect-matching|mükemmel eşleme]] sorusudur. @fig:gopt-certificates içinde böyle iki çizge vardır. Her birinde bir mükemmel eşleme bulmaya çalışın.

::: figure fig:gopt-certificates {fig=c7-gopt-certificates width=0.85}
1'den 4'e kadar kişilerden ve a'dan d'ye kadar işlerden oluşan iki parçalı iki çizge. Sol: kalın ayrıtlar bir mükemmel eşlemedir. Sağ: kare olarak çizilen 1, 2 ve 3 numaralı kişiler yalnızca, yine kare olarak çizilen a ve b işlerini bilir. Üç kişi iki işi paylaşamaz, dolayısıyla mükemmel eşleme yoktur.
:::

Cevap “evet” ise bir arkadaşınız sizi, bir eşlemenin dört ayrıtıyla ikna eder. Bunların çizgede olduğunu ve hiçbir ikisinin ortak ucu olmadığını kontrol edersiniz. Cevap “hayır” ise arkadaşınız size, dört işi dört kişiye vermenin 24 yolunu ve her birindeki bir hatayı gösterebilir. Otuz kişi için bu umutsuzdur. Sağdaki çizgenin daha iyi bir gerekçesi vardır. Üç kişinin toplam yalnızca iki olası işi vardır. Bu, “hayır” için bir sertifikadır ve onu birkaç adımda kontrol edersiniz.

Her “hayır”ın böyle kısa bir gerekçesi var mıdır? İki parçalı çizgeler için vardır. Hall teoremi (@thm:hall) şunu söyler: hiçbir eşleme $X$ tarafını örtmüyorsa, komşularının sayısı $\lvert S \rvert$'den az olan bir $S \subseteq X$ kümesi vardır. Demek ki bir algoritma size her zaman, algoritmaya güvenmeden kontrol edebileceğiniz bir şey verebilir.

::: definition def:gopt-good-characterization (İyi karakterizasyon) {lean="none: Mathlib has no complexity class NP"}
Cevapları “evet” ve “hayır” olan bir soru için, biri “evet” denetleyicisi ve biri “hayır” denetleyicisi olan ve aşağıdaki koşulları sağlayan iki polinom zamanlı algoritma varsa, sorunun bir **iyi karakterizasyon**u (good characterization) vardır:

1. cevabı “evet” olan her örnek için birinci denetleyicinin kabul ettiği, büyüklüğü polinom olan bir sertifika vardır ve başka hiçbir örnek için yoktur;
2. cevabı “hayır” olan her örnek için ikinci denetleyicinin kabul ettiği, büyüklüğü polinom olan bir sertifika vardır ve başka hiçbir örnek için yoktur.
:::

D12'nin sözleriyle, soru hem NP'de hem de coNP'dedir (@def:npc-class-np, @def:npc-class-conp). Tanım, kısa sertifikaların var olduğunu söyler. Nasıl bulunacaklarını söylemez.

P'deki her sorunun iyi bir karakterizasyonu vardır: denetleyici sertifikayı yok sayar ve örneği çözer. Karşıtı açık bir sorudur. İyi bir karakterizasyonu olan her sorunun polinom zamanlı bir algoritması olduğunun ispatı kimsede yoktur, tersinin ispatı da kimsede yoktur. Bu cildin birçok problemi için iyi bir karakterizasyon, polinom zamanlı bir algoritmadan önce ya da onunla birlikte geldi. Ama bu yalnızca bir ipucudur. Bir tam sayının 2 ile $t$ arasında bir böleni olup olmadığı sorusunun iyi bir karakterizasyonu vardır ve onun için polinom zamanlı bir algoritma bilinmiyor.

## Değerler

Bir optimal değer bu türden sorular verir. Maliyeti en çok $t$ olan bir olurlu küme var mıdır? Polinom zamanlı bir algoritma ailenin kuralını test edebiliyorsa, bir olurlu küme “evet” için sertifikadır. “Hayır” için, her olurlu kümenin maliyetinin $t$'den fazla olduğunu gösteren bir gerekçeye ihtiyacımız vardır. @sec:gopt-opening kısmında rota, ağ ve çiftler için böyle gerekçeler gördünüz.

Bir maksimumu bir minimuma eşitleyen bir teorem, bütün örnekler için aynı anda sertifika verir. Örneğin iki parçalı bir çizgede bir eşlemenin en büyük büyüklüğü $\nu(G)$, bir köşe örtüsünün en küçük büyüklüğü $\beta(G)$'ye eşittir (@thm:konig). Biri $t + 1$ ayrıtlı bir eşleme olmadığını iddia ediyorsa, $t$ köşeli bir köşe örtüsü bunu ispatlar. Denetleyici her ayrıtı bir kez test eder.

Tur için böyle bir teorem bilinmiyor. 38 km'lik bir tur, “uzunluğu en çok 38 km olan bir tur vardır” için bir sertifikadır. “Uzunluğu en çok 37 km olan bir tur yoktur” için, her haritada işe yarayan bir kısa sertifika türünü kimse bilmez. Böyle bir tür olsaydı NP ile coNP eşit olurdu. Nedeni, problemin [[np-complete|NP-tam]] olmasıdır. Turun “hayır”ı için bir sertifika, indirgeme yoluyla, NP'deki her problemin “hayır”ı için bir sertifika verirdi. Uzmanların çoğu bunu beklemiyor.

## Eşitsizlik sistemleri

Doğrusal eşitsizliklerin iyi bir karakterizasyonu vardır ve Bölüm 2 onun üzerine kurulur. Şu sisteme bakın:
$$
3x + y \le 4, \qquad -x - 2y \le -5, \qquad -x + y \le 1 .
$$
Bir çözümü var mı? Birinci eşitsizliği 3 ile, ikinciyi 4 ile, üçüncüyü 5 ile çarpın ve toplayın. Sol taraf $(9 - 4 - 5) x + (3 - 8 + 5) y = 0$, sağ taraf ise $12 - 20 + 5 = -3$ olur. Demek ki bir çözüm $0 \le -3$ verirdi. Çözüm yoktur ve $(3, 4, 5)$ çarpan üçlüsü sertifikadır.

Farkas lemması gereğince, çözümü olmayan her sistem için böyle çarpanlar vardır (@cor:cvxs-farkas-inequalities). Geriye bir soru kalır. Kısa sayılardan oluşan çarpanlar var mıdır? Ve sistemin bir çözümü varsa, kısa sayılardan oluşan bir çözümü var mıdır? Sıradaki lemma iki soruyu da cevaplar.

::: lemma lem:gopt-short-solution (Negatif olmayan kısa bir çözüm) {lean="none: Mathlib has no bound for the size of the solutions of a linear system"}
$M$ rasyonel bir $p \times q$ matrisi ve $d \in \mathbb{Q}^p$ olsun. $Mw = d$, $w \ge 0$ sisteminin gerçek bir çözümü varsa, en çok $p$ koordinatı sıfırdan farklı olan rasyonel bir çözümü de vardır ve bu koordinatların her biri $[M \mid d]$'nin iki alt determinantının oranıdır. Özel olarak çözümün büyüklüğü en çok, $M$ ile $d$'nin büyüklüğünün bir polinomudur.
:::

::: proof
$d = 0$ ise $w = 0$ alın. $d \ne 0$ olsun. Sistem, $d$'nin $M$'nin sütunlarının negatif olmayan katsayılı bir bileşimi olduğunu söyler. Koniler için Carathéodory teoremi (@lem:cvxs-caratheodory-cone) gereğince $d$, doğrusal bağımsız sütunların böyle bir bileşimidir. Bunların sayısı $k$ olsun. O zaman $k \le p$'dir ve bu sütunların $k$ satırı tersinir bir $M'$ matrisi oluşturur. $k$ katsayı, $M'$ matrisli ve $d$'nin aynı satırlarından oluşan kare sistemi çözer. Cramer kuralı (@cor:cramer) gereğince bunlar $[M \mid d]$'nin alt determinantlarının oranlarıdır, dolayısıyla rasyoneldir. Öbür bütün koordinatlar 0'dır.

Büyüklük için $M$ ile $d$'yi bütün paydalarının çarpımıyla çarpın. Çözümler aynı kalır, elemanlar artık bit sayısı polinom olan tam sayılardır ve @eq:gopt-det-size alt determinantları sınırlar.
:::

::: proposition prop:gopt-lp-certificate (Bir eşitsizlik sistemi için sertifikalar) {lean="none: Mathlib has no bound for the size of the solutions of a linear system"}
$A$ rasyonel bir $m \times n$ matrisi, $b \in \mathbb{Q}^m$ ve $L$ de $A$ ile $b$'nin büyüklüğü olsun. Bütün $A$ ve $b$'ler için aynı olan öyle bir $q$ polinomu vardır ki şu iki durumdan tam olarak biri ortaya çıkar.

1. $Ax \le b$ koşulunu sağlayan, büyüklüğü en çok $q(L)$ olan bir $x \in \mathbb{Q}^n$ vektörü vardır.
2. $u \ge 0$, $A^{\mathsf T} u = 0$ ve $b^{\mathsf T} u = -1$ koşullarını sağlayan, büyüklüğü en çok $q(L)$ olan bir $u \in \mathbb{Q}^m$ vektörü vardır ve $u$'nun en çok $n + 1$ koordinatı 0'dan farklıdır.

Demek ki “$Ax \le b$'nin bir çözümü var mıdır?” sorusunun rasyonel veriler için iyi bir karakterizasyonu vardır.
:::

::: proof
İki durum birlikte ortaya çıkamaz, çünkü $u \ge 0$ ve $Ax \le b$ birlikte $0 = u^{\mathsf T} A x \le u^{\mathsf T} b = -1$ verirdi.

*Durum 1.* $Ax \le b$'nin gerçek bir $x$ çözümü olsun. $y, z \ge 0$ ile $x = y - z$ yazın ve $s = b - Ax \ge 0$ olsun. O zaman $w = (y, z, s)$ şu sistemi çözer:
$$
[\,A \mid -A \mid I\,]\, w = b, \qquad w \ge 0 .
$$
@lem:gopt-short-solution gereğince bu sistemin kısa bir $(y', z', s')$ çözümü vardır. $x' = y' - z'$ olsun. O zaman $A x' = b - s' \le b$ olur ve $x'$ kısadır.

*Durum 2.* $Ax \le b$'nin çözümü olmasın. @cor:cvxs-farkas-inequalities gereğince $A^{\mathsf T} u = 0$ ve $b^{\mathsf T} u < 0$ koşullarını sağlayan bir $u \ge 0$ vektörü vardır. $b^{\mathsf T} u = -1$ olması için $u$'yu $-b^{\mathsf T} u$'ya bölün. Şimdi $u$, matrisi $\begin{bmatrix} A^{\mathsf T} \\ b^{\mathsf T} \end{bmatrix}$ ve sağ tarafı $(0, \dots, 0, -1)$ olan $n + 1$ denklemlik bir sistemin negatif olmayan bir çözümüdür. @lem:gopt-short-solution lemmasını yeniden uygulayın.

Her durumun denetleyicisi, elemanları kısa olan matrisleri çarpar ve karşılaştırma yapar; bu polinom zaman alır.
:::

İspat, çözüm kümesinin biçimine hiçbir koşul koymaz. Örneğin tek başına $x_1 + x_2 \le 1$ eşitsizliği, köşesi olmayan bir yarı düzlemi betimler. $x = y - z$ hilesi orada da kısa bir çözüm bulur.

Örnekte $u = (3, 4, 5)$ için $b^{\mathsf T} u = -3$'tür, dolayısıyla önermenin vektörü $(1, \frac43, \frac53)$'tür. Üç çarpanın hepsi gereklidir ve $n + 1 = 3$'tür.

Bilinmeyenler tam sayı olunca durum değişir. $x \in \mathbb{Z}^n$ koşullu bir $Ax \le b$ sisteminin rasyonel bir çözümü olup hiçbir tam sayılı çözümü olmayabilir ve o zaman 2. durumdaki gibi bir $u$ vektörü yoktur. Tam sayılı sistemler için “hayır”ın kısa bir sertifikası bilinmiyor. @exr:gopt-integer-np alıştırmasında kolay yarıyı gösterirsiniz: bilinmeyenler üzerinde bir sınır varken “evet”in kısa bir sertifikası vardır.

::: check chk:gopt-characterization
1. @fig:gopt-certificates içindeki sağ çizgede üç köşeli hangi köşe örtüsü, hiçbir eşlemenin dört ayrıtı olmadığını gösterir?
2. $x + y \le 1$, $-x \le -1$, $-y \le -1$ sistemi için bir “hayır” sertifikası bulun.
3. Bir program “mükemmel eşleme yok” diyor ve gerekçe vermiyor. Çizge iki parçalıysa ne istersiniz?
:::
