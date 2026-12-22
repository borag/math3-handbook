---
title: Üstel dağılım
source: content/P1-probability/06-continuous-distributions/02-cl-exponential.md
source_hash: "3ed4ecb5"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

@sec:dl-rare-events kısmındaki yardım hattına dönün. Orada çağrılar rastgele anlarda, dakikada ortalama 3 kez geliyordu. Küçük zaman dilimleri modelinde ilk çağrıyı beklemenin kuyruğu $\mathbb{P}(T_n > t) = (1 - 3/n)^{\lfloor nt \rfloor}$ idi ve bu, $e^{-3t}$'ye yakınsar (@prop:dl-slots-limit). Bu limit, yoğunluğu olan bir dağılımın, yani üstel dağılımın kuyruğudur. Üstel dağılım, önceden haber vermeden gelen olayları beklemeyi anlatır.

## Tanım

::: definition def:exponential-law (Üstel dağılım)
$\lambda > 0$ olsun. Bir $X$ rastgele değişkeninin yoğunluğu aşağıdaki fonksiyonsa $X$'in **hız**ı $\lambda$ olan **üstel dağılım**ı (exponential distribution) vardır denir:
$$ f(x) = \begin{cases} \lambda e^{-\lambda x} , & x \ge 0 , \\ 0 , & x < 0 . \end{cases} $$
Bunu $X \sim \operatorname{Exp}(\lambda)$ diye yazarız.
:::

::: lean def:exponential-law
:::

Yoğunluğun $[0, b]$ üzerindeki integrali $1 - e^{-\lambda b}$'dir ve bu, 1'e yakınsar. Dolayısıyla dağılım fonksiyonu ve kuyruk şöyledir:
$$ F(x) = 1 - e^{-\lambda x} , \qquad \mathbb{P}(X > x) = e^{-\lambda x} \qquad \text{şu değerler için: } x \ge 0 , $$ {#eq:cl-exponential-tail}
ve $x < 0$ için $F(x) = 0$ olur. Bölüm 3 bu dağılımla, düzgün bir değişkenin görüntüsü olan $-\frac1\lambda \ln U$ olarak tanışmıştı (@ex:rv-exponential-from-uniform). @fig:cl-exponential içindeki resim üç yoğunluğu gösteriyor. Büyük hız, kısa beklemeler demektir: yoğunluk $\lambda$ yüksekliğinden başlar ve hızla düşer.

::: figure fig:cl-exponential {fig=p1-exponential-density width=1}
(a) $\lambda = \frac12$, 1 ve 2 için $\lambda e^{-\lambda t}$ üstel yoğunlukları. Her biri $\lambda$ yüksekliğinden başlar. (b) $G_n \sim \operatorname{Geom}(1/n)$ olan ölçeklenmiş geometrik değişkenlerin $\mathbb{P}(G_n / n > t)$ kuyrukları. $n = 3$ ve $n = 12$ için basamaklı çizgilerle, limitleri $e^{-t}$ ile birlikte gösterilmiştir.
:::

İdeal durumda üstel değişken örnekleri şunlardır:

- çağrılar sabit bir hızla rastgele anlarda geldiğinde, bir yardım hattında bir sonraki çağrıya kalan süre;
- radyoaktif bir atomun ömrü;
- bir Geiger sayacının iki tıklaması arasındaki süre;
- aşınmadan değil, rastlantı sonucu bozulan bir elektronik parçanın ömrü.

## Gama fonksiyonuyla momentler

Üstel dağılımın momentleri, @def:gamma-function içindeki $\Gamma(x) = \int_0^\infty t^{x-1} e^{-t} \, dt$ gama fonksiyonunun değerleridir. $n \ge 0$ tam sayıları için $\Gamma(n + 1) = n!$ olduğunu hatırlayın (@prop:gamma-factorial).

::: proposition prop:cl-exponential-moments (Üstel dağılımın momentleri)
$X \sim \operatorname{Exp}(\lambda)$ olsun ve $s > -1$ bir gerçek sayı olsun. O zaman şu eşitlik geçerlidir:
$$ \mathbb{E}[X^s] = \frac{\Gamma(s + 1)}{\lambda^s} . $$
Özel olarak, $k \ge 0$ tam sayıları için $\mathbb{E}[X^k] = k! / \lambda^k$, $\mathbb{E}[X] = \dfrac1\lambda$ ve $\operatorname{Var}(X) = \dfrac{1}{\lambda^2}$ olur.
:::

::: proof
$X^s$ değişkeni negatif değildir, bu yüzden @thm:lotus gereğince beklenen değeri $\int_0^\infty x^s \lambda e^{-\lambda x} \, dx$ olur. $0 < c < b$ olmak üzere $[c, b]$ üzerinde $t = \lambda x$ yerine koyun (@cor:ftc-linear-substitution) ve $c \to 0^+$, $b \to \infty$ alın:
$$ \int_0^\infty x^s \lambda e^{-\lambda x} \, dx = \int_0^\infty \Big( \frac{t}{\lambda} \Big)^s e^{-t} \, dt = \frac{1}{\lambda^s} \int_0^\infty t^{(s+1) - 1} e^{-t} \, dt = \frac{\Gamma(s + 1)}{\lambda^s} . $$
$s + 1 > 0$ olduğundan son integral yakınsar. $s = 1$ ve $s = 2$ için $\mathbb{E}[X] = 1/\lambda$ ve $\mathbb{E}[X^2] = 2/\lambda^2$ bulunur. Böylece @prop:variance-formula gereğince $\operatorname{Var}(X) = 2/\lambda^2 - 1/\lambda^2 = 1/\lambda^2$ olur.
:::

::: lean prop:cl-exponential-moments
:::

Demek ki hız, ortalama beklemenin çarpmaya göre tersidir ve standart sapma ortalamaya eşittir. $m$ ortancası $e^{-\lambda m} = \frac12$ denklemini çözer, yani $m = \ln 2 / \lambda$ olur ve bu, ortalamanın yaklaşık $\%69$'udur. Radyoaktif bir atom için ortanca, yarı ömürdür.

## Geometrik dağılımların limiti

Bölüm 5'teki dilim modeli, iki bekleme süresi arasındaki bağı kesinleştirir. Geometrik bekleme, uzunluğu $1/n$ olan dilimleri sayar ve limitte üstel bir beklemeye dönüşür.

::: proposition prop:exponential-geometric-limit (Geometrik dağılımların limiti olarak üstel dağılım)
$\lambda > 0$ olsun ve $n > \lambda$ olan her $n$ tam sayısı için $G_n \sim \operatorname{Geom}(\lambda / n)$ olsun. O zaman her gerçek $t$ için şu geçerlidir:
$$ \mathbb{P}\Big( \frac{G_n}{n} \le t \Big) \to F(t) \qquad (n \to \infty) , $$
Burada $F$, $\operatorname{Exp}(\lambda)$ dağılımının dağılım fonksiyonudur. Ayrıca her $n$ için $\mathbb{E}[G_n / n] = 1/\lambda$ olur.
:::

::: proof
$t < 0$ için $G_n \ge 1$ olduğundan iki taraf da 0'dır. $t \ge 0$ olsun. $G_n$ tam sayı değerleri aldığından $G_n > nt$ olayı ancak ve ancak $G_n > \lfloor nt \rfloor$ olduğunda gerçekleşir. @eq:dl-geometric-tail gereğince şu bulunur:
$$ \mathbb{P}\Big( \frac{G_n}{n} > t \Big) = \Big( 1 - \frac{\lambda}{n} \Big)^{\lfloor nt \rfloor} = \exp\Big( \frac{\lfloor nt \rfloor}{n} \cdot n \ln\Big( 1 - \frac\lambda n \Big) \Big) . $$
$n \to \infty$ iken @prop:elem-exp-limit gereğince $(1 - \lambda/n)^n \to e^{-\lambda}$ olur. Logaritmanın sürekliliğinden $n \ln(1 - \lambda/n) \to -\lambda$ çıkar. Ayrıca $nt - 1 < \lfloor nt \rfloor \le nt$ olduğundan $\lfloor nt \rfloor / n \to t$ olur. Üs $-\lambda t$'ye yakınsar ve üstel fonksiyonun sürekliliğinden kuyruk $e^{-\lambda t}$'ye yakınsar. Böylece $\mathbb{P}(G_n / n \le t) \to 1 - e^{-\lambda t} = F(t)$ olur. Beklenen değer, @prop:dl-geometric-mean-variance gereğince $\frac1n \cdot \frac{n}{\lambda} = \frac1\lambda$ olur.
:::

::: lean prop:exponential-geometric-limit
:::

@fig:cl-exponential içindeki (b) paneli, $\lambda = 1$ için yakınsamayı gösteriyor. Varyanslar da yakınsar: $\operatorname{Var}(G_n / n) = (1 - \lambda/n) / \lambda^2 \to 1/\lambda^2$. Bölüm 11 bu tür bir limite dağılımda yakınsama der.

## Bellek yokluğu

Geometrik dağılımın belleği yoktur (@thm:geometric-memoryless). Bu özellik limitte de korunur.

::: theorem thm:exponential-memoryless (Üstel dağılımın belleği yoktur)
$X \sim \operatorname{Exp}(\lambda)$ olsun. O zaman her $s, t \ge 0$ için şu eşitlik geçerlidir:
$$ \mathbb{P}(X > s + t \mid X > s) = \mathbb{P}(X > t) . $$
Üstelik $s \ge 0$ için, $X > s$ verildiğinde $X - s$'nin koşullu dağılımı yine $\operatorname{Exp}(\lambda)$'dır.
:::

::: proof
$\{X > s + t\}$ olayı $\{X > s\}$ olayının içindedir ve $\mathbb{P}(X > s) = e^{-\lambda s} > 0$'dır. @eq:cl-exponential-tail gereğince
$$ \mathbb{P}(X > s + t \mid X > s) = \frac{\mathbb{P}(X > s + t)}{\mathbb{P}(X > s)} = \frac{e^{-\lambda (s + t)}}{e^{-\lambda s}} = e^{-\lambda t} = \mathbb{P}(X > t) . $$
Yani $X > s$ verildiğinde $X - s$ değişkeninin kuyruğu $t \ge 0$ için $e^{-\lambda t}$'dir ve değişken negatif değildir. Koşullu dağılım fonksiyonu $t \ge 0$ için $1 - e^{-\lambda t}$, $t < 0$ için 0'dır. Bu, $\operatorname{Exp}(\lambda)$ dağılımının dağılım fonksiyonudur.
:::

::: lean thm:exponential-memoryless
:::

@fig:cl-memoryless ispatı bir resim olarak gösteriyor. Yoğunluğu $s$'de kesin, sağdaki parçayı tutun, 0'a taşıyın ve $e^{-\lambda s}$'ye bölün. Sonuç, ilk yoğunluktur. Atomlar yaşlanmaz.

::: figure fig:cl-memoryless {fig=p1-memoryless-exponential width=1}
$\operatorname{Exp}(1)$ için bellek yokluğu. (a) $e^{-t}$ yoğunluğu; $T > s = 1$ olan kısım taralı. (b) Taralı kısım $s$ kadar sola taşınmış ve $\mathbb{P}(T > s) = e^{-s}$'ye bölünmüştür. Kesikli çizgiyle gösterilen ilk yoğunluğu tam olarak kaplar.
:::

Bellek yokluğu, hıza ikinci bir anlam verir. Küçük bir $h > 0$ için şu geçerlidir:
$$ \mathbb{P}(X \le s + h \mid X > s) = 1 - e^{-\lambda h} = \lambda h + O(h^2) . $$
Yani uzunluğu $h$ olan her kısa aralıkta, hâlâ çalışan bir parça yaşı ne olursa olsun yaklaşık $\lambda h$ olasılıkla bozulur. $[0, \infty)$ üzerinde yoğunluğu olan dağılımlar arasında yalnızca üstel dağılımların belleği yoktur (@exr:cl-memoryless-characterization).

Örnek olmayan bir durum: sabit bir tarifeyle her 10 dakikada bir gelen otobüsü bekleme süresi, @sec:cl-uniform kısmında gördüğümüz gibi $\operatorname{Unif}(0, 10)$ dağılımına sahiptir. 9 dakika bekledikten sonra otobüs kesinlikle bir dakika içinde gelir. Geçmiş bekleme, gelecek bekleme hakkında çok şey söyler.

## Birkaç olaydan ilki

Bir makinenin iki parçası var. Birinci parça $\operatorname{Exp}(\lambda)$ süre sonra, ikinci parça ondan bağımsız olarak $\operatorname{Exp}(\mu)$ süre sonra bozuluyor. Makine ilk bozulmada duruyor. Ne zaman durur?

::: proposition prop:cl-exponential-minimum (Bağımsız üstel değişkenlerin minimumu)
$X_1, \ldots, X_n$ bağımsız olsun ve $X_i \sim \operatorname{Exp}(\lambda_i)$ olsun. O zaman şu geçerlidir:
$$ \min(X_1, \ldots, X_n) \sim \operatorname{Exp}(\lambda_1 + \cdots + \lambda_n) . $$
:::

::: proof
$M = \min(X_1, \ldots, X_n)$ ve $t \ge 0$ olsun. Minimum, ancak ve ancak her $X_i$ değeri $t$'yi aştığında $t$'yi aşar. $\{X_i \le t\}$ olayları karşılıklı bağımsızdır, dolayısıyla tümleyenleri $\{X_i > t\}$ de karşılıklı bağımsızdır (@prop:cp-independent-complements). Bu yüzden
$$ \mathbb{P}(M > t) = \prod_{i=1}^n \mathbb{P}(X_i > t) = \prod_{i=1}^n e^{-\lambda_i t} = e^{-(\lambda_1 + \cdots + \lambda_n) t} . $$
$t < 0$ için $\mathbb{P}(M \le t) = 0$ olur. Bu, $\operatorname{Exp}(\lambda_1 + \cdots + \lambda_n)$ dağılımının dağılım fonksiyonudur, dolayısıyla @thm:cdf-determines-distribution gereğince $M$ bu dağılıma sahiptir.
:::

::: lean prop:cl-exponential-minimum
:::

Hızlar toplanır. Yetişkinlerden gelen çağrıların dakikada 2, çocuklardan gelen çağrıların ise bundan bağımsız olarak dakikada 1 hızla geldiğini varsayın. O zaman iki türden birinin ilk çağrısı 3 hızıyla gelir.

::: example ex:cl-exponential-lamps (Çözümlü bir örnek: iki lamba)
Bir odada iki lamba var. Ömürleri bağımsızdır, ortalamaları 1000 ve 500 saattir ve yaşlanmazlar. İlk lambanın bozulmasına kadar geçen ortalama süreyi ve 400 saat sonra iki lambanın da hâlâ çalışıyor olma olasılığını bulun.

Ömürler $X \sim \operatorname{Exp}(\frac{1}{1000})$ ve $Y \sim \operatorname{Exp}(\frac{1}{500})$'dür; hızlar saat başına bozulma sayısıdır. @prop:cl-exponential-minimum gereğince ilk bozulma, $\frac{1}{1000} + \frac{2}{1000} = \frac{3}{1000}$ hızıyla üsteldir. Ortalaması $\frac{1000}{3} \approx 333$ saattir. İki lamba da 400 saat sonra ancak ve ancak ilk bozulma 400 saatten sonra gelirse çalışır; bunun olasılığı $e^{-400 \cdot 3/1000} = e^{-1.2} \approx 0.30$'dur.
:::

::: pitfall pit:cl-rate-or-mean (Hız mı, ortalama mı)
Kitaplar üstel dağılımı iki biçimde yazar. Bu kitap ve Mathlib (`ProbabilityTheory.expMeasure r`), $\lambda$ hızını kullanır; yoğunluk $\lambda e^{-\lambda x}$, ortalama $1/\lambda$'dır. Başka kitaplar ve bazı yazılımlar $\theta = 1/\lambda$ ortalamasını kullanır; yoğunluk $\frac1\theta e^{-x/\theta}$'dır. Bu yüzden “parametre 2”, ortalamanın $\frac12$ ya da 2 olduğu anlamına gelebilir. Hesaplamadan önce hangisinin kastedildiğini kontrol edin.
:::

::: check chk:cl-exponential
1. $X \sim \operatorname{Exp}(2)$ olsun. $\mathbb{P}(X > 1)$, $\mathbb{P}(1 < X \le 2)$ ve $X$'in ortancasını bulun.
2. Bir parçanın ömrü ortalaması 4 yıl olan üstel bir dağılıma sahip. Parça 3 yıldır çalışıyor. 2 yıl daha çalışma olasılığını bulun.
3. Üç bağımsız sunucu, ortalamaları 10, 20 ve 20 gün olan üstel sürelerden sonra bozuluyor. İlk bozulmaya kadar geçen sürenin dağılımını ve ortalamasını bulun.
:::
