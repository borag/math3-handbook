---
title: Zor koşullar için fiyatlar
source: content/C7-combinatorial-optimization/07-total-unimodularity/08-tuni-lagrangian.md
source_hash: "a063637b"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Kısım 7.7'nin beş öğesinin zamana da ihtiyacı olduğunu varsayın: $2, 3, 2, 3, 6$ saat; eldeki süre ise 7 saattir. Şimdi iki koşul vardır ve bir sırt çantası için olan tablo artık işe yaramaz. Ya saatleri *satarsak*? 7 saatin kullanmadığımız her biri için $\lambda$ alırız ve 7'yi aşan her saat $\lambda$'ya mal olur. O zaman yine bir koşullu, ama değerleri başka olan bir sırt çantası problemimiz olur. $\lambda = 1$ için en iyi seçim 1 ve 5 numaralı öğelerdir: değerleri 77'dir, 8 saat kullanırlar ve $77 + 1 \cdot (7 - 8) = 76$'dır. Zaman sınırına uyan bir küme bu oyundan en az kendi değerini alır. Demek ki 76, iki koşullu problem için bir üst sınırdır.

## Gevşetme

::: definition def:tuni-lagrangian (Lagrange gevşetmesi) {lean="none: Mathlib has no integer programs"}
$X \subseteq \mathbb{Z}^n$ boş olmasın ve $\operatorname{opt} = \max \{cx : Ax \le b, \ x \in X\}$ problemini düşünün. Bir $\lambda \ge 0$ satırı için şu probleme, $\lambda$ fiyatlarıyla **Lagrange gevşetmesi** (Lagrangian relaxation) denir:
$$ L(\lambda) = \max \{cx + \lambda (b - Ax) : x \in X\} . $$ {#eq:tuni-lagrange}
$X$ sonsuzsa $\max$ yerine $\sup$ okuyun; değer $\infty$ olabilir. Bu sınırların en iyisi $\inf_{\lambda \ge 0} L(\lambda)$'dır.
:::

$Ax \le b$ koşulları *zor* olanlar, $X$'tekiler *kolay* olanlardır. Bölme bizim seçimimizdir. $x \in X$, $Ax \le b$'yi sağlıyorsa $\lambda (b - Ax) \ge 0$'dır, dolayısıyla her $\lambda \ge 0$ için $\operatorname{opt} \le L(\lambda)$'dır. Bu, @thm:ldual-weak teoremindeki gibi zayıf dualitedir. $Ax = b$ denklemleri için terim 0'dır ve fiyatların işareti serbesttir.

::: example ex:tuni-lagrange (Bir fiyat)
Örnekte $X$'in 19 noktası vardır; toplam ağırlığı en çok 15 olan her öğeler kümesi için bir tane. Bunların her biri bir $\lambda \mapsto cx + \lambda (b - Ax)$ doğrusu verir. $L$ fonksiyonu bu doğruların en büyüğü, yani @fig:tuni-lagrange resmindeki üst kenardır:
$$ L(\lambda) = \begin{cases} 78 - 5\lambda & 0 \le \lambda \le \frac14 \quad \text{(2, 4, 5 numaralı öğeler)}, \\ 77 - \lambda & \frac14 \le \lambda \le 3 \quad \text{(1, 5 numaralı öğeler)}, \\ 65 + 3\lambda & 3 \le \lambda \le \frac{29}{2} \quad \text{(1, 3 numaralı öğeler)} . \end{cases} $$
Daha yüksek fiyatlar için en büyük doğruyu önce $\{1\}$ kümesi, sonra boş küme verir ve $L$ yükselmeyi sürdürür. En iyi fiyat, 74 sınırını veren $\lambda = 3$'tür. Doğrusal gevşetmenin değeri $78.8$'dir. İki koşulu da sağlayan en iyi küme, değeri 65 olan $\{1, 3\}$'tür. Demek ki sınır doğrusal olandan daha iyidir, ama hâlâ bir aralık vardır.
:::

::: figure fig:tuni-lagrange {fig=c7-tuni-lagrange width=0.95}
Örneğin doğruları, 0'dan 5'e kadar olan fiyatlar için. 19 doğrunun sekizi 55'in üstüne çıkmaz ve gösterilmemiştir. Üst kenar, $\frac14$ ve 3'te köşeleri olan $L(\lambda)$'dır. Nokta, en iyi sınır olan 74'tür. Kesikli çizgi doğrusal gevşetmenin değeri, noktalı çizgi tam sayılı bir çözümün en iyi değeridir.
:::

## En iyi sınır nedir?

$\lambda = 3$'te $\{1, 5\}$ ve $\{1, 3\}$ kümelerinin doğruları kesişir. Birinci küme 8 saat, yani bir saat fazla, ikincisi 4 saat, yani üç saat eksik kullanır. $\frac34 \{1, 5\} + \frac14 \{1, 3\}$ karışımı tam olarak 7 saat kullanır ve değeri $\frac34 \cdot 77 + \frac14 \cdot 65 = 74$'tür. Bu rastlantı değildir.

::: theorem thm:tuni-geoffrion (Geoffrion) {lean="none: needs the duality theorem for the integer hull"}
$Q = \{x : Cx \le d\}$ rasyonel bir çokyüzlü olsun, $X = Q \cap \mathbb{Z}^n$ olsun ve $Ax \le b$ olan bir $x \in Q_I$ noktası bulunsun. O zaman şu geçerlidir:
$$ \inf_{\lambda \ge 0} L(\lambda) = \sup \{cx : Ax \le b, \ x \in Q_I\} . $$ {#eq:tuni-geoffrion}
Bu sayı sonluysa ona ulaşan bir $\lambda$ ve bir $x$ vardır. Sayı en çok $\operatorname{lp} = \sup \{cx : Ax \le b, \ Cx \le d\}$'dir ve $Q$ tam sayılıysa $\operatorname{lp}$'ye eşittir. $Ax = b$ denklemleri için aynısı serbest $\lambda$ fiyatlarıyla geçerlidir.
:::

::: proof
Tam sayı zarfı bir $Q_I = \{x : C'x \le d'\}$ çokyüzlüsüdür; $Q$ sınırlıysa @prop:tuni-integer-hull gereğince, genel olarak da Kısım 7.2'de ifade ettiğimiz teorem gereğince. Doğrusal bir fonksiyonun $X$ üzerindeki ve onun örtüsü üzerindeki supremumu aynıdır. Demek ki bütün $\lambda \ge 0$ için şu geçerlidir:
$$ L(\lambda) = \lambda b + \sup \{(c - \lambda A)x : C'x \le d'\} . $$
$v$, @eq:tuni-geoffrion eşitliğinin sağ tarafı olsun. $Ax \le b$ olan her $x \in Q_I$ için $L(\lambda) \ge cx + \lambda(b - Ax) \ge cx$'tir. Demek ki $L(\lambda) \ge v$'dir. $v = \infty$ ise iş bitmiştir.

$v$ sonlu olsun. @prop:pldy-duality gereğince $\max \{cx : Ax \le b, \ C'x \le d'\}$ programı $v$'ye ulaşır ve dualinin, $\lambda A + \mu C' = c$ ve $\lambda b + \mu d' = v$ olan bir $\lambda, \mu \ge 0$ optimal çözümü vardır. Bu $\lambda$ ve her $x \in Q_I$ için $(c - \lambda A)x = \mu C'x \le \mu d'$'dür. Demek ki $L(\lambda) \le \lambda b + \mu d' = v$'dir ve infimuma ulaşılır.

$Q_I \subseteq Q$ olduğundan sayı en çok $\operatorname{lp}$'dir. $Q$ tam sayılıysa $Q_I = Q$'dur. Sınırlı bir $Q$ için bu @sec:pldy-integral kısmındadır, genel durum için bakınız [@schrijver1986, Bölüm 16]. Denklemler için $\lambda$ dual bilinmeyenleri serbesttir ve ispat aynıdır.
:::

Demek ki Lagrange sınırı hiçbir zaman doğrusal gevşetmeden kötü değildir (Geoffrion [@geoffrion1974]). Yalnızca kolay çokyüzlü tam sayılı *değilse* daha iyi olma şansı vardır. Örnekte kolay küme bir sırt çantasıdır ve 19 noktasının örtüsü doğrusal gevşetmesinden küçüktür. Kolay kısım, tam sayılı bir sistemle verilen bir akış, iki parçalı bir çizgede bir eşleme ya da bir kapsayan ağaçsa en iyi sınır $\operatorname{lp}$'dir. O zaman bile bu, $\operatorname{lp}$'yi *hesaplamanın* iyi bir yolu olabilir, çünkü simpleks yönteminin yerini kombinatoryal bir algoritma alır.

Ya $Q_I$'nın hiçbir noktası $Ax \le b$'yi sağlamazsa? $X$ sonluysa Farkas lemması, $t \to \infty$ için $L(t\lambda)$'nın $-\infty$'a gittiği fiyatlar verir. Bu fiyatlar hiç çözüm olmadığını ispatlar.

## İyi fiyatlar bulmak

$L$ fonksiyonu doğrusal fonksiyonların bir maksimumudur, dolayısıyla dışbükeydir. $\hat x$, $L(\lambda)$'ya ulaşsın. Her $\mu \ge 0$ için şu geçerlidir:
$$ L(\mu) \ge c\hat x + \mu (b - A\hat x) = L(\lambda) + (\mu - \lambda)(b - A\hat x) . $$
Demek ki $b - A\hat x$, $L$'nin $\lambda$'daki bir alt gradyanıdır. Ne yapılacağını söyler: bir koşul ihlal edilmişse fiyatını yükseltin, yer varsa düşürün. *Alt gradyan yöntemi*, giderek küçülen $\tau$ adım uzunluklarıyla $\lambda \leftarrow \max(0, \lambda - \tau (b - A\hat x))$ adımlarını atar. Denklemler için $\max$'ı dışarıda bırakırız. Yöntem yalnızca kolay problem için bir algoritma gerektirir.

::: pitfall pit:tuni-lagrange (En iyi fiyat en iyi çözümü vermez)
En iyi fiyatta kolay problemin bir optimal kümesi, $\{1, 5\}$'in yaptığı gibi zor koşulu ihlal edebilir. Koşulu sağlasa da optimal olmayabilir. Ayrıca $\lambda (b - A\hat x) = 0$ da geçerliyse optimal olduğundan emin olabiliriz. O zaman $L(\lambda) = c\hat x$'tir ve sınıra ulaşılmıştır.
:::

::: check chk:tuni-lagrangian
1. Örnekte $L(2)$'yi formülle hesaplayın. Ona hangi küme ulaşır?
2. Denklemler için $L$ neden negatif fiyatlar için de tanımlıdır?
3. Kolay koşullar yalnızca $0 \le x_j \le 1$'dir ve $x$ tam sayılıdır. Sınır, doğrusal gevşetmeden daha iyi olabilir mi?
4. $L$'nin $\lambda = 1$'deki eğimini bulun. Hangi koşulu betimler?
:::
