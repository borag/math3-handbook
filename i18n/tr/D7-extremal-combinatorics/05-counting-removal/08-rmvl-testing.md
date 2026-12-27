---
title: Az soruyla testler
source: content/D7-extremal-combinatorics/05-counting-removal/08-rmvl-testing.md
source_hash: "65530d4e"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir ağın bir milyar köşesi var ve bir üçgen içerip içermediğini bilmek istiyoruz. Emin olmak için ağın büyük bir kısmına bakmamız gerekir. Ama daha zayıf bir cevabın yettiğini varsayalım: ağ üçgen içermiyor mu, yoksa üçgen içermeyen olmaktan *uzak* mı? O zaman sabit sayıda rastgele köşe yeter ve bu sayı ağın büyüklüğüne bağlı değildir.

::: definition def:rmvl-far (Bir özellikten uzak)
Çizgelerin bir *özelliği*, bir çizgeyle birlikte ona izomorf olan bütün çizgeleri de içeren bir $\mathcal{P}$ çizgeler kümesidir. $\varepsilon > 0$ olsun. $n$ köşeli bir $G$ çizgesi verilsin. $\mathcal{P}$ içinde, aynı köşeler üzerinde olan ve $G$'ye düzenleme uzaklığı en çok $\varepsilon n^2$ olan hiçbir çizge yoksa $G$, $\mathcal{P}$'den *$\varepsilon$-uzak*tır.
:::

$G$'nin az sayıda köşesine bakan ve $\mathcal{P}$ içindeki çizgeleri $\mathcal{P}$'den $\varepsilon$-uzak olan çizgelerden ayıran rastgele bir algoritma aramaya **özellik testi** (property testing) denir. Arada kalan çizgeler için her cevaba izin verilir. Test $q$ rastgele köşeye ve bunların bütün ikililerine bakar; burada $q$, $\varepsilon$'a bağlıdır ama $n$'ye bağlı değildir. Test en az $\frac{2}{3}$ olasılıkla doğru cevabı vermelidir. $\mathcal{P}$ içindeki her çizgeyi 1 olasılıkla kabul ediyorsa *tek yönlü hatası* vardır. Etmiyorsa *iki yönlü hatası* vardır.

::: algorithm alg:rmvl-tester (Üçgen içermeyen çizgeler için test)
Girdi: $n \ge 1$ köşeli bir $G$ çizgesi ve bir $q \ge 3$ tam sayısı.

1. $G$'nin $v_1, \dots, v_q$ köşelerini bağımsız ve düzgün dağılımla seçin
2. bütün $i < j < k$ için: $v_i v_j$, $v_j v_k$ ve $v_i v_k$ ayrıt ise “ret” döndürün
3. “kabul” döndürün
:::

::: theorem thm:rmvl-tester (Test işe yarar)
Her $\varepsilon > 0$ için öyle bir $q$ sayısı vardır ki @alg:rmvl-tester bütün $G$ çizgeleri için şu iki özelliği taşır.

1. $G$ üçgen içermiyorsa test kabul eder.
2. $G$ üçgen içermeyen olmaktan $\varepsilon$-uzaksa test en az $\frac{2}{3}$ olasılıkla reddeder.
:::

::: proof
İlk madde açıktır, çünkü test yalnızca bir üçgen gördüğünde reddeder.

$\delta$, @thm:rmvl-triangle-removal teoreminin $\varepsilon$ için verdiği sayı olsun; $s = \lceil \frac{1}{5 \delta} \rceil$ ve $q = 3s$ olsun. $G$ çizgesi $n$ köşeli ve üçgen içermeyen olmaktan $\varepsilon$-uzak olsun. O zaman en çok $\varepsilon n^2$ ayrıtın hiçbir silinişi $G$'yi üçgen içermeyen yapmaz, dolayısıyla $G$'nin $\delta n^3$'ten fazla üçgeni vardır. Üç bağımsız rastgele köşe $\frac{6 \delta n^3}{n^3} = 6 \delta$'dan büyük bir olasılıkla bir üçgen oluşturur, çünkü her üçgenin 6 sıralanışı vardır. $q$ köşeyi üçerli $s$ gruba bölün. Gruplar bağımsızdır. Bu yüzden hiçbir grubun üçgen olmaması olasılığı en çok $(1 - 6 \delta)^s \le e^{-6 \delta s} \le e^{-6/5} < \frac{1}{3}$ olur.
:::

Zor olan kısım test değildir. Zor olan, çok sayıda silme gerektiren bir çizgenin çok sayıda üçgeni olduğu gerçeğidir.

::: example ex:rmvl-test (Bir tam üç parçalı çizge)
$G$, sınıfları $A$, $B$, $C$ ve bunların büyüklükleri $a \le b \le c$ olan tam üç parçalı çizge olsun. $A$ ile $B$ arasındaki $ab$ ayrıtı silersek üçgen içermeyen bir çizge olur. Daha az silme yetmez. Her sınıfın köşelerini 0'dan başlayarak numaralayın ve $i < a$ ile $j < b$ için numaraları $i$, $j$ ve $(i + j) \bmod c$ olan üçgenleri alın. Bu $ab$ üçgenin ortak ayrıtı yoktur.

$a = 0.1 n$ ve $b = c = 0.45 n$ olsun. O zaman $ab = 0.045 n^2$ olur, dolayısıyla $G$ her $\varepsilon < 0.045$ için üçgen içermeyen olmaktan $\varepsilon$-uzaktır. Üç rastgele köşe $6 \cdot 0.1 \cdot 0.45^2 = 0.1215$ olasılıkla bir üçgen oluşturur. Üçerli 9 grupla, ispattaki sınır $1 - 0.8785^9 \ge 0.68$ verir, dolayısıyla burada $q = 27$ yeter. Test, örneklemin bütün üçlülerine bakar ve örneklem üç sınıfın hepsiyle kesişiyorsa bir üçgen görür. Bunun olasılığı şudur:
$$ 1 - 0.9^q - 2 \cdot 0.55^q + 0.1^q + 2 \cdot 0.45^q . $$
$q = 11$ için bu olasılık şimdiden $\frac{2}{3}$'ün üstündedir. @fig:rmvl-tester ikisini karşılaştırır.
:::

::: figure fig:rmvl-tester {fig=d7-rmvl-tester width=0.72}
Testin @ex:rmvl-test içindeki çizgeyi reddetme olasılığı, örneklenen köşelerin $q$ sayısına göre. Dolu noktalar: test, örneklemin bütün üçlülerine bakar. Boş noktalar: test, ispattaki gibi yalnızca üçerli $\frac{q}{3}$ gruba bakar. Kesikli çizgi $\frac{2}{3}$ düzeyindedir.
:::

## İki yönlü testler

Bazı özellikler test edilebilir ama tek yönlü hatayla test edilemez. Ayrıt sayısı bunun ilk örneğidir. Bir örneklem onu küçük bir hatayla gösterir.

::: proposition prop:rmvl-sample (Bir örneklemin yoğunluğu)
$G$, $n \ge 1$ köşeli ve $m$ ayrıtlı bir çizge olsun. $q \ge 2$ olmak üzere $v_1, \dots, v_q$ köşelerini bağımsız ve düzgün dağılımla seçin. $X$, $\binom{q}{2}$ tane $i < j$ ikilisi içinde $v_i v_j$'nin ayrıt olduğu ikililerin oranı olsun. O zaman her $\eta > 0$ için şu geçerlidir:
$$ \mathbb{P}\left( \left\lvert X - \frac{2m}{n^2} \right\rvert \ge \eta \right) \le 2 e^{-q \eta^2 / 2} . $$
:::

::: proof
$i < j$ için $(v_i, v_j)$ ikilisi $n^2$ ikiliden biridir ve bunların $2m$ tanesi ayrıttır. Dolayısıyla $\mathbb{E} X = \frac{2m}{n^2}$ olur. Bir $v_i$'yi değiştirirsek yalnızca $i$'yi içeren $q - 1$ ikili değişebilir, dolayısıyla $X$ en çok $\frac{q-1}{\binom{q}{2}} = \frac{2}{q}$ kadar değişir. Bu sınırların karelerinin toplamı $q \cdot \frac{4}{q^2} = \frac{4}{q}$ olur. Sınırlı farklar eşitsizliği (@thm:expo-bounded-differences) $\mathbb{P}(X - \mathbb{E}X \ge \eta) \le e^{-2 \eta^2 q / 4}$ sınırını ve öbür taraf için de aynı sınırı verir.
:::

$\eta = \frac{1}{10}$ ve $q = 359$ için sağ taraf $\frac{1}{3}$'ten küçüktür. Demek ki herhangi bir büyüklükteki her çizge için, yoğunluğu $\frac{2}{3}$ olasılıkla en çok $0.1$ hatayla bilmeye 359 köşe yeter. @exr:rmvl-edge-test bundan bir test kurar.

## İspatsız verilen sonuçlar

Dört teorem aynı yönde daha ileri gider. Bunları ispatsız ifade ediyoruz ve bu kitaptaki hiçbir ispat bunları kullanmaz.

1. *Üretilmiş alt çizgeler için çıkarma.* $h$ köşeli her $H$ çizgesi ve her $\varepsilon > 0$ için şu özelliği taşıyan bir $\delta > 0$ vardır. $n$ köşeli ve $H$'nin en çok $\delta n^h$ üretilmiş kopyasını içeren bir çizge, en çok $\varepsilon n^2$ ikilide, hiçbir üretilmiş $H$ kopyası kalmayacak şekilde değiştirilebilir. Bunu Alon, Fischer, Krivelevich ve Szegedy 2000'de ispatladı [@alonfischer2000]. Burada ayrıt eklemek de gerekir ve düzenli olmayan bir parça ikilisi özen göstermeden boşaltılamaz.
2. *Kalıtsal özellikler.* Bir özellik, bir çizgeyle birlikte onun bütün üretilmiş alt çizgelerini içeriyorsa kalıtsaldır. İki parçalı çizgeler, mükemmel çizgeler ve üretilmiş bir $H$ içermeyen çizgeler buna örnektir. N. Alon ve A. Shapira her kalıtsal özelliğin tek yönlü hatayla test edilebildiğini ispatladı [@alonshapira2008]. Test, $q$ köşeli rastgele bir küme alır ve üretilmiş alt çizge bu özelliği taşıyorsa kabul eder.
3. *Daha iyi bir sınır.* Bir $H$ çizgesi için çizge çıkarma lemmasında $\frac{1}{\delta}$, $\varepsilon \le \frac{1}{2}$ iken yüksekliği en çok $C \log \frac{1}{\varepsilon}$ olan bir ikiler kulesi olarak alınabilir; burada $C$, $H$'ye bağlıdır. Bu, J. Fox'un teoremidir [@fox2011]. Düzenlilik lemmasıyla yapılan ispat yalnızca $\frac{1}{\varepsilon}$'un bir kuvveti olan bir yükseklik verir.
4. *Hiperçizgeler.* $\mathcal{H}$, $h$ köşeli ve en az bir ayrıtlı bir $k$-düzgün hiperçizge olsun ve $\varepsilon > 0$ olsun. Şu özelliği taşıyan bir $\delta > 0$ vardır. $n$ köşeli ve $\mathcal{H}$'nin en çok $\delta n^h$ kopyasını içeren bir $k$-düzgün hiperçizge, en çok $\varepsilon n^k$ ayrıt silindikten sonra $\mathcal{H}$ içermeyen bir hiperçizge olur. Bunu W. T. Gowers [@gowers2007] ile B. Nagle, V. Rödl ve M. Schacht [@naglerodlschacht2006] hiperçizgeler için düzenlilik lemmalarıyla ispatladı. Bu sonuç Szemerédi teoremini, @thm:rmvl-triangle-removal teoreminin Roth teoremini verdiği yolla verir.

::: pitfall pit:rmvl-far-close (Uzak olmamak, içermemekle aynı şey değildir)
Bir üçgeni olan bir çizge üçgen içermeyen bir çizge değildir, ama $n$ büyükse test onu neredeyse her zaman kabul eder. Bu, testin bir hatası değildir. Çizge üçgen içermeyen olmaktan $\varepsilon$-uzak değildir, dolayısıyla testin orada bir yükümlülüğü yoktur.
:::

::: check chk:rmvl-testing
1. $n$ köşeli bir çizgenin, ikişer ikişer ortak ayrıtı olmayan $n$ üçgeni var ve başka üçgeni yok. Bu çizge hangi $\varepsilon$ değerleri için üçgen içermeyen olmaktan $\varepsilon$-uzaktır? Büyük $n$ için test ne der?
2. “Çizgenin en az bir ayrıtı vardır” özelliği kalıtsal mıdır? “Çizgenin hiç ayrıtı yoktur” özelliği kalıtsal mıdır?
3. $\frac{2}{3}$ olasılıkla $\frac{1}{100}$ hata için @prop:rmvl-sample önermesinde $q$ ne kadar büyük olmalıdır?
:::
