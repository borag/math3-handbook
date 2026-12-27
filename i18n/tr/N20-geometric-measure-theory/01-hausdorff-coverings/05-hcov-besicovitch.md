---
title: Besicovitch örtü teoremi
source: content/N20-geometric-measure-theory/01-hausdorff-coverings/05-hcov-besicovitch.md
source_hash: "0f91ccfd"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Vitali lemması büyütülmüş $5B$ yuvarlarına ihtiyaç duyar. Lebesgue ölçüsü için bunun bedeli $5^n$ çarpanıdır, ama başka bir $\mu$ ölçüsü için $\mu(5B) / \mu(B)$ oranı istediğiniz kadar büyük olabilir. Bu kısımda, hiçbir yuvarı büyütmeyen bir örtü teoremi ispatlanır. Bunun bedeli, yuvarların merkezlerinin kümede olmasının gerekmesidir.

## Teorem

::: theorem thm:hcov-besicovitch (Besicovitch örtü teoremi)
$N(n) = 9^n$ olsun. $A \subset \mathbb{R}^n$ herhangi bir küme, $\mathcal{F}$ de yarıçapları en çok $R < \infty$ olan kapalı yuvarların bir ailesi olsun. $A$'nın her noktasının $\mathcal{F}$'deki en az bir yuvarın merkezi olduğunu varsayalım.

1. $A$ sınırlıysa, $\mathcal{F}$'nin her biri ayrık yuvarlardan oluşan öyle $N(n)$ sayılabilir alt ailesi vardır ki bütün bu alt ailelerin yuvarları birlikte $A$'yı örter.
2. $A$ sınırsızsa, aynısı $2 N(n)$ alt aileyle geçerlidir.
:::

::: proof
*Plan.* Yuvarları birbiri ardına seçeriz. Her seferinde, henüz örtülmemiş merkezler arasında neredeyse en büyük yarıçaplı olanı alırız. O zaman seçilen hiçbir merkez daha önceki bir yuvarda bulunmaz. Bu yüzden yeni bir yuvarla yalnızca sınırlı sayıda önceki yuvar kesişebilir ve yuvarları renkler gibi ailelere ayırabiliriz.

*Adım 1: seçim.* Her $x \in A$ için $\mathcal{F}$'nin bir $\overline{B}(x, r(x))$ yuvarını seçin. Bir merkezin birkaç yuvarı varsa bunlardan herhangi biri iş görür. $A_1 = A$ sınırlı olsun ve boş olmasın. $A_j \ne \varnothing$ olduğu sürece $M_j = \sup_{A_j} r$ olsun, $r_j = r(x_j) > \frac45 M_j$ olacak şekilde bir $x_j \in A_j$ seçin ve $A_{j+1} = A_j \setminus \overline{B}(x_j, r_j)$ olsun. $\overline{B}_j$ ile $\overline{B}(x_j, r_j)$ yuvarını gösterelim. $i < j$ için $x_j$ merkezi $\overline{B}_i$'de değildir ve $r_j \le M_j \le M_i$ olur, dolayısıyla şunlar geçerlidir:
$$ |x_i - x_j| > r_i , \qquad r_j < \tfrac54 r_i \qquad \text{şu durumda: } i < j . $$ {#eq:hcov-choice}

*Adım 2: seçilen yuvarlar $A$'yı örter.* Seçim durursa bu geçerlidir. Durmazsa $\overline{B}(x_i, \frac49 r_i)$ yuvarlarına bakın. $i < j$ için $\frac49 (r_i + r_j) < \frac49 \cdot \frac94 r_i = r_i < |x_i - x_j|$ olur, dolayısıyla bu yuvarlar ayrıktır. Sınırlı bir kümenin içindedirler, dolayısıyla $\sum_i r_i^n < \infty$ ve $r_i \to 0$ olur. O zaman $M_j < \frac54 r_j \to 0$ da olur. Hiçbir yuvarın örtmediği bir $x \in A$ noktası her $A_j$'de bulunurdu ve o zaman bütün $j$'ler için $0 < r(x) \le M_j$ olurdu. Bu olanaksızdır.

*Adım 3: yeni bir yuvarla az sayıda önceki yuvar kesişir* (@fig:hcov-besicovitch). $k$'yi sabit tutalım ve $I$, $\overline{B}_i \cap \overline{B}_k \ne \varnothing$ olan $i < k$ indislerinin kümesi olsun. İddiamız, $I$'nın en çok $9^n - 1$ elemanı olduğudur. Resmi $x_k = 0$ ve $r_k = 1$ olacak şekilde kaydırın ve ölçekleyin. @eq:hcov-choice gereğince her $i \in I$ için $r_i > \frac45$ ve $r_i < |x_i| \le r_i + 1$ olur. Uzak merkezler, yarıçapı $2$ olan küreye geri çekilir: $|x_i| \le 2$ ise $y_i = x_i$, değilse $y_i = 2 x_i / |x_i|$ olsun. O zaman $|y_i| > \frac45$ olur. $I$'nın iki farklı $i$ ve $j$ elemanı için $|y_i - y_j| > \frac12$ olduğunu gösterelim.

- $|x_i|, |x_j| \le 2$ olsun. O zaman $|y_i - y_j| = |x_i - x_j|$ sayısı iki yarıçaptan birinden büyüktür, dolayısıyla $\frac45$'ten büyüktür.
- $|x_i| \le 2 < |x_j|$ olsun. Burada $|x_j| - 2 \le r_j - 1$ olduğundan $|y_i - y_j| \ge |x_i - x_j| - (|x_j| - 2) \ge |x_i - x_j| - r_j + 1$ olur. $j < i$ ise $|x_i - x_j| > r_j$ olur ve sınır $1$'den büyüktür. $i < j$ ise $|x_i - x_j| > r_i$ ve $r_j < \frac54 r_i$ olur. Sınır $1 - \frac14 r_i > \frac12$ sayısından büyüktür, çünkü $r_i < |x_i| \le 2$ olur.
- $2 < |x_i| \le |x_j|$ olsun. $\rho = |x_i|$ alalım. $z = \rho x_j / |x_j|$ noktası için $|y_i - y_j| = \frac2\rho |x_i - z|$ ve $|x_i - z| \ge |x_i - x_j| - |x_j| + \rho$ olur. $j < i$ ise $|x_i - x_j| > r_j \ge |x_j| - 1$ olur. Dolayısıyla $|x_i - z| > \rho - 1$ ve $|y_i - y_j| > 2 - \frac2\rho > 1$ olur. $i < j$ ise $|x_i - x_j| > r_i$ ve $|x_j| \le r_j + 1 < \frac54 r_i + 1$ olur. Dolayısıyla $|x_i - z| > \rho - 1 - \frac14 r_i > \frac34 \rho - 1$ ve $|y_i - y_j| > \frac32 - \frac2\rho > \frac12$ olur.

Demek ki $i \in I$ için $y_i$ noktaları ile $0$ noktasının birbirlerine uzaklıkları $\frac12$'den büyüktür. Bu noktaların çevresindeki $\frac14$ yarıçaplı yuvarlar ayrıktır ve $0$ çevresindeki $\frac94$ yarıçaplı yuvarın içindedir. Hacimleri karşılaştırın: bunların sayısı en çok $(\frac94)^n / (\frac14)^n = 9^n$ olur.

*Adım 4: aileler.* Seçilen yuvarları sıralarıyla ele alın. $\overline{B}_k$'yi, $9^n$ aile arasında $\overline{B}_k$ ile kesişen hiçbir yuvarı olmayan ilk aileye koyun. Adım 3 gereğince böyle bir aile vardır. Bu, madde 1'i ispatlar.

*Adım 5: sınırsız kümeler.* $l = 0, 1, 2, \dots$ için madde 1'i $A$'nın $2Rl \le |x| < 2R(l + 1)$ olan noktalarına uygulayın. Merkezleri $l$ ve $l' \ge l + 2$ kabuklarında olan yuvarlar ayrıktır, çünkü merkezlerinin uzaklığı $2R$'den büyüktür. Bu yüzden bütün çift $l$'lerin ilk aileleri birlikte ayrık yuvarlardan oluşan bir aile meydana getirir ve bu böyle devam eder. Bu, çift $l$'ler için $9^n$, tek $l$'ler için $9^n$ aile verir.
:::

$9^n$ sayısı gereğinden çok büyüktür. $1$ boyutta, sonlu bir merkezler kümesi için iki aile yeter (@exr:hcov-besicovitch-line). Ama her sınır, $1$'den büyük bir sayının kuvveti gibi büyümek zorundadır (@exr:hcov-many-balls). İspat yalnızca normun kurallarını kullanır, bu yüzden küpler için de geçerlidir (@exr:hcov-cubes).

::: figure fig:hcov-besicovitch {fig=n20-hcov-besicovitch width=0.95}
İspatın 3. adımı. Boyalı disk, yarıçapı $1$ olacak şekilde ölçeklenmiş yeni $\overline{B}_k$ yuvarıdır. (a) Onunla kesişen önceki yuvarlar. Hiçbir merkez daha önceki bir yuvarda bulunmaz. (b) $y_i$ noktaları: uzaklığı $2$'den büyük olan merkezler, yarıçapı $2$ olan çembere geri çekilir. İşaretli açı iki uzak merkeze aittir.
:::

::: example ex:hcov-eight-intervals (Sekiz aralık)
Doğru üzerinde, her birinin çevresinde bir kapalı aralık bulunan sekiz nokta alın.

| Merkez | $1$ | $2$ | $3$ | $4$ | $6$ | $7$ | $9$ | $10$ |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Yarıçap | $1.0$ | $1.2$ | $0.6$ | $2.0$ | $1.9$ | $0.5$ | $1.6$ | $1.0$ |

En büyük yarıçap $2$'dir, dolayısıyla ilk aralık $[2, 6]$ olur. Bu aralık $2$, $3$, $4$ ve $6$ merkezlerini örter. Kalanlar arasında en büyük yarıçap $9$ merkezinindir ve $[7.4, 10.6]$ aralığı $9$ ile $10$'u örter. Sonra $[0, 2]$ ile $1$ merkezi, en son da $[6.5, 7.5]$ ile $7$ gelir. Üçüncü aralık birinciyle, dördüncü aralık ikinciyle kesişir. Dolayısıyla aileler $\{ [2, 6], [7.4, 10.6] \}$ ve $\{ [0, 2], [6.5, 7.5] \}$ olur. Bir aile yetmez. $4$ merkezini yalnızca $[2, 6]$ içerir ve $1$'i içeren her iki aralık da onunla kesişir.
:::

@fig:hcov-colors aileleri düzlemde gösterir. İspatın sınırı orada $81$'dir, resim ise dört aileye ihtiyaç duyar.

::: figure fig:hcov-colors {fig=n20-hcov-colors width=0.95}
Bir karedeki, her birinin bir diski olan $60$ rastgele merkez için ispattaki seçim. Seçilen diskler ailelerinin tonuyla çizilmiştir ve aynı ailenin diskleri ayrıktır. Noktalar $60$ merkezdir.
:::

::: pitfall pit:hcov-centers (Merkezler önemlidir)
$A$'nın her noktasının $\mathcal{F}$'nin bir yuvarında bulunması yetmez. Bir $u \in \mathbb{R}^2$ birim vektörü için $\overline{B}_u$, merkezi $u$ ve yarıçapı $1$ olan kapalı disk olsun, $A$ da $0$ çevresindeki $2$ yarıçaplı çember olsun. $\overline{B}_u$ diski $2u$ noktasını içerir ve $A$'nın başka hiçbir noktasını içermez. Bu yüzden bütün disklere ihtiyacımız vardır, ama bunların herhangi ikisinin ortak bir $0$ noktası vardır. Sayılabilir sayıda aile hiçbir durumda yetmez.
:::

## Genel bir ölçü için bir kümeyi doldurma

Artık @lem:hcov-fill ifadesini her Radon ölçüsü için ispatlayabiliriz. Hangi yuvarları kullanmak istediğimizi önceden bile belirleyebiliriz.

::: theorem thm:hcov-fill-radon (Bir Radon ölçüsü için doldurma)
$\mu$, bir $\Omega \subset \mathbb{R}^n$ açık kümesi üzerinde bir Radon ölçüsü olsun ve $A \subset U \subset \Omega$ olsun; burada $U$ açık, $A$ ise keyfîdir. $\mathcal{F}$, merkezleri $A$'da olan kapalı yuvarların bir ailesi olsun ve $A$'nın her noktasının, $\mathcal{F}$'nin yarıçapları istenildiği kadar küçük olan yuvarlarının merkezi olduğunu varsayalım. O zaman $\overline{B}_j \subset U$ ve $\mu ( A \setminus \bigcup_j \overline{B}_j ) = 0$ olacak şekilde sayılabilir sayıda ayrık $\overline{B}_j \in \mathcal{F}$ yuvarı vardır.
:::

::: proof
*Adım 1.* $0 < \mu(A) < \infty$ ve $N = 2 \cdot 9^n$ olsun. $\mathcal{F}$'nin $U$ içinde kalan ve yarıçapları en çok $1$ olan yuvarları varsayımı yine sağlar. @thm:hcov-besicovitch gereğince bunların bazıları, birlikte $A$'yı örten ve ayrık yuvarlardan oluşan $N$ aile meydana getirir. Dolayısıyla bir $\mathcal{G}$ ailesi, $A$'nın dış ölçüsü en az $\frac1N \mu(A)$ olan bir parçasını örter. Ayrık $B$ Borel kümeleri için $\mu(A \cap B)$ sayılarının toplamı, birleşimin ölçüsünü verir. Dolayısıyla $\mathcal{G}$'nin sonlu sayıda yuvarı, ölçüsü en az $\frac{1}{2N} \mu(A)$ olan bir parçayı örter. $F$ bu yuvarların birleşimi olsun. $F$ kapalıdır ve $\mu(A \setminus F) \le ( 1 - \frac1{2N} ) \mu(A)$ olur.

*Adım 2.* Adım 1'i, $A$'nın yerine $A \setminus F$ ve $U$'nun yerine $U \setminus F$ açık kümesini alarak tekrarlayın. Yeni yuvarlar eskilerden ayrıktır. $k$ turdan sonra $A$'nın kalanının ölçüsü en çok $(1 - \frac{1}{2N})^k \mu(A)$ olur ve bu $0$'a yakınsar. Kalan, bir turdan sonra sıfır ölçülü bir kümeyse dururuz.

*Adım 3.* $\mu(A) = \infty$ olsun. $f(x) = \max \big( |x|, 1/\operatorname{dist}(x, \mathbb{R}^n \setminus \Omega) \big)$ fonksiyonu, $\Omega = \mathbb{R}^n$ için $f(x) = |x|$ olmak üzere, $\Omega$ üzerinde süreklidir ve $\{ f \le t \}$ kümeleri kompakttır. Dolayısıyla bunların ölçüsü sonludur ve ayrık $\{ f = t \}$ kümelerinden yalnızca sayılabilir sayıda olanın ölçüsü pozitif olabilir. $t_i \to \infty$ ve $i \ge 1$ için $\mu(\{ f = t_i \}) = 0$ olacak şekilde $0 = t_0 < t_1 < t_2 < \dots$ seçin. İlk iki adımı $\{ f < t_1 \}$ açık kümesinde ve $i \ge 2$ olan her $\{ t_{i-1} < f < t_i \}$ açık kümesinde $A$ ve $U$'ya uygulayın.
:::

::: check chk:hcov-besicovitch
1. İki kapalı yuvarın yarıçapları aynıdır ve hiçbirinin merkezi öbür yuvarda bulunmaz. Her ikisi de $0$'ı içerir. Merkezlerinin $0$'dan $60$ dereceden büyük bir açı altında görüldüğünü gösterin.
2. Sekiz aralıklı örnekte, ispat en büyük yarıçapın $\frac45$'ünden büyük herhangi bir yarıçapı alabilsin. İlk olarak hangi merkezler gelebilir?
3. @thm:hcov-fill-radon ispatı, yuvarların kapalı olduğunu nerede kullanır?
:::
