---
title: Kısa vektörler
source: content/C9-cryptography/10-learning-with-errors/02-latw-minkowski.md
source_hash: "649169ec"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir kafesin sıfırdan farklı bir vektörü ne kadar kısa olabilir? Örnek kafeste elle arayabiliriz. Uzunluğu en çok $\sqrt{13}$ olan bir $(x, y)$ noktası için $\lvert x \rvert \le 3$'tür. Böyle her $x$ için $y \equiv 3x \pmod{11}$ koşulu $y$'nin birkaç değerini bırakır ve bunların arasındaki kısa noktalar, uzunluğunun karesi $10$ olan $\pm(1, 3)$ ile uzunluğunun karesi $13$ olan $\pm(3, -2)$'dir. Sıfırdan farklı diğer bütün noktalar daha uzundur. $500$ boyutta böyle bir arama bitmez. Bu kısım, bölümün geri kalanının konu aldığı sayıları ve problemleri adlandırır.

## Ardışık minimumlar

::: definition def:latw-minima (Ardışık minimumlar)
$L$, $\mathbb{R}^n$'de rankı $k$ olan bir kafes, $\lvert x \rvert$ de Öklid uzunluğu olsun. $i = 1, \ldots, k$ için $i$ indisli ardışık minimum $\lambda_i(L)$, $0$ merkezli ve $r$ yarıçaplı kapalı yuvarın $L$'nin $i$ tane doğrusal bağımsız vektörünü içerdiği en küçük $r \ge 0$'dır. Özel olarak $\lambda_1(L)$, $L$'nin sıfırdan farklı en kısa vektörünün uzunluğudur.
:::

En küçük $r$ vardır, çünkü bir yuvar $L$'nin yalnızca sonlu sayıda noktasını içerir. $L$ tam ranklı ve tabanı $B$ olsun. Uzunluğu en çok $r$ olan bir $v = aB$ noktasının katsayıları $a = vB^{-1}$'dir ve $\lvert a \rvert \le r \lVert B^{-1} \rVert$ olur; burada $\lVert B^{-1} \rVert$, $B^{-1}$'in bir vektörü uzattığı en büyük çarpandır. Bunu yalnızca sonlu sayıda $a$ tam sayı vektörü sağlar. Demek ki $L$'nin farklı iki noktasının arasındaki uzaklık en az $\lambda_1(L) > 0$'dır; @sec:latw-opening kısmında $\mathbb{Z} + \sqrt 2\, \mathbb{Z}$'nin kafes olmamasının nedeni buydu.

Tanım gereğince $\lambda_1 \le \lambda_2 \le \cdots \le \lambda_k$'dir. Yukarıdaki arama, örnek kafes için $\lambda_1(L) = \sqrt{10} = 3.1623$ ve $\lambda_2(L) = \sqrt{13} = 3.6056$ verir. Burada minimumlara ulaşan iki vektör aynı zamanda bir taban oluşturur. $5$ ve daha yüksek boyutlarda böyle olmayabilir: $\mathbb{Z}^5 + \mathbb{Z} \cdot \frac12 (1, 1, 1, 1, 1)$ kafesinde $\lambda_1 = \cdots = \lambda_5 = 1$'dir ve bunlara standart vektörler ulaşır, ama bu vektörler yalnızca $\mathbb{Z}^5$'i, yani indeksi $2$ olan bir alt kafesi gerer.

## Blichfeldt ve Minkowski

Sayı teorisinden iki teorem $\lambda_1$'i determinantla sınırlar. T2 Bölüm 5 ikisini de ispatlar ve Kısım 10.10 daha fazlasını söyler. Burada onları sözle ifade edip kullanıyoruz.

*Blichfeldt lemması.* $L$, $\mathbb{R}^n$'de tam ranklı bir kafes, $S$ de $\mathbb{R}^n$'de hacmi $\det L$'den büyük bir küme olsun. O zaman $S$, $x - y$ farkı $L$'de olan farklı iki $x \ne y$ noktası içerir.

Bunun nedeni @sec:latw-opening kısmındaki döşemedir. $\mathcal{P}$ bir hücre olmak üzere $S$'yi $S \cap (v + \mathcal{P})$, $v \in L$ parçalarına kesin ve her parçayı $-v$ kadar kaydırıp $\mathcal{P}$'nin içine taşıyın. Taşınan parçaların toplam hacmi $S$'nin hacmidir, yani $\mathcal{P}$'nin hacminden büyüktür, bu yüzden parçalardan ikisi örtüşür. Örtüşmedeki bir nokta, $S$'nin, farkı bir kafes vektörü olan iki noktasından gelir. @fig:latw-blichfeldt kesmeyi gösterir.

::: figure fig:latw-blichfeldt {fig=c9-latw-blichfeldt width=0.86}
$\mathbb{Z}^2$ için Blichfeldt lemması. Alanı $1.54$ olan, yani bir hücrenin $1$ olan alanından büyük bir disk, ızgarayla parçalara kesilir (solda). Tek bir hücreye taşınan parçalar örtüşür (sağda, daha koyu). Örtüşmenin bir noktası, diskin farkı bir tam sayı vektörü olan iki noktasını verir.
:::

*Minkowski dışbükey cisim teoremi.* $L$, $\mathbb{R}^n$'de tam ranklı bir kafes, $C$ de başlangıç noktasına göre simetrik ($x \in C$ ise $-x \in C$) dışbükey bir küme olsun. $C$'nin hacmi $2^n \det L$'den büyükse $C$, $L$'nin sıfırdan farklı bir noktasını içerir.

Bu, Blichfeldt lemmasının, hacmi $\det L$'den büyük olan $\frac12 C$'ye uygulanmasından çıkar. $\frac12 C$'nin iki $\frac12 x \ne \frac12 y$ noktasının farkı $L$'nin bir noktasıdır ve $\frac12 x - \frac12 y = \frac12 x + \frac12 (-y)$, simetri ve dışbükeylik gereğince $C$'dedir. Kapalı ve sınırlı bir $C$ kümesi için hacmin $2^n \det L$'ye eşit olması yeter.

::: corollary cor:latw-shortest (Kısa bir vektör vardır)
$\mathbb{R}^n$'deki tam ranklı her $L$ kafesinin, uzunluğu en çok $\sqrt n \, (\det L)^{1/n}$ olan sıfırdan farklı bir vektörü vardır. Başka bir deyişle $\lambda_1(L) \le \sqrt n \, (\det L)^{1/n}$'dir.
:::

İspat, Minkowski teoremini bir küpe uygular ve @exr:latw-shortest alıştırmasıdır. Düzlemde bir disk, bir kareden daha iyi sonuç verir. $r$ yarıçaplı bir diskin alanı $\pi r^2$'dir. $\pi r^2 > 4 \det L$ ise disk sıfırdan farklı bir kafes noktası içerir. Demek ki her $r > 2 \sqrt{\det L / \pi}$ için $\lambda_1(L) \le r$ olur ve şu elde edilir:
$$ \lambda_1(L) \le 2 \sqrt{\frac{\det L}{\pi}} \quad\text{şu kafeslerin her biri için: } L \text{, uzay: } \mathbb{R}^2 . $$ {#eq:latw-disc}

::: example ex:latw-disc (Örnek kafes için disk sınırı)
$\det L = 11$ ile disk sınırı $2\sqrt{11/\pi} = \sqrt{44/\pi} = 3.742410$'dur. Gerçek değer $\lambda_1(L) = \sqrt{10} = 3.162278$'dir. @cor:latw-shortest ile bir kareden elde edilen sınır $\sqrt 2 \cdot \sqrt{11} = 4.690416$ verir. @fig:latw-minkowski, alanı $44$ olan diski ve içindeki $\pm(1, 3)$ noktalarını gösterir.
:::

::: figure fig:latw-minkowski {fig=c9-latw-minkowski width=0.7}
Örnek kafes ve başlangıç noktası merkezli, $3.7424$ yarıçaplı, alanı $44 = 4 \det L$ olan disk. Minkowski teoremi diskin içine sıfırdan farklı bir kafes noktası koyar. $3.1623$ uzaklığındaki $\pm(1, 3)$ noktaları (vurgu rengi) ve $3.6056$ uzaklığındaki $\pm(3, -2)$ noktaları içeridedir.
:::

Minkowski teoremi kısa bir vektörün var olduğunu ispatlar. Onun nasıl bulunacağını söylemez. Blichfeldt lemmasıyla yapılan ispat, sonsuz sayıda parça üzerinde bir güvercin yuvası argümanıdır ve bir algoritma vermez. Kafes kriptografisi, varlık ile arama arasındaki bu boşlukta yaşar.

Sınır, çoğu kafes için sabit bir çarpan farkıyla keskindir, ama hepsi için değildir. Tabanı $(\varepsilon, 0)$, $(0, 1/\varepsilon)$ olan kafesin determinantı $1$'dir ve $\lambda_1 = \varepsilon$ değeri $2/\sqrt\pi$ sınırının çok altındadır. Bir kafes Minkowski sınırından çok daha iyi olabilir, ama hiçbir zaman daha kötü olamaz.

## Kafes problemleri

Her problemin girdisi, $\mathbb{R}^n$'de tam ranklı bir $L$ kafesinin, elemanları rasyonel olan bir $B$ tabanıdır. $\gamma \ge 1$ yaklaşıklık çarpanı $n$'ye bağlı olabilir. $\gamma = 1$ için onu addan düşürürüz.

::: definition def:latw-problems (Kafes problemleri)
- $\mathrm{SVP}_\gamma$, yani **en kısa vektör problemi** (shortest vector problem): $\lvert v \rvert \le \gamma \lambda_1(L)$ olan, sıfırdan farklı bir $v \in L$ bulun.
- $\mathrm{CVP}_\gamma$, yani **en yakın vektör problemi** (closest vector problem): ayrıca bir $t \in \mathbb{R}^n$ hedefi verildiğinde, $\lvert t - v \rvert \le \gamma \operatorname{dist}(t, L)$ olan bir $v \in L$ bulun; burada $\operatorname{dist}(t, L)$, $t$'nin $L$'nin bir noktasına olan en küçük uzaklığıdır.
- $\mathrm{GapSVP}_\gamma$ karar problemi: ayrıca, $\lambda_1(L) \le d$ ya da $\lambda_1(L) > \gamma d$ olduğu vaadiyle birlikte bir $d > 0$ sayısı verildiğinde, hangisinin geçerli olduğuna karar verin.
- $\mathrm{SIVP}_\gamma$, yani en kısa bağımsız vektörler problemi: $L$'nin, her birinin uzunluğu en çok $\gamma \lambda_n(L)$ olan $n$ doğrusal bağımsız vektörünü bulun.
- Bir $d < \lambda_1(L)/2$ uzaklığı için $\mathrm{BDD}_d$, yani **sınırlı uzaklıkta kod çözme problemi** (bounded distance decoding problem): $\operatorname{dist}(t, L) \le d$ vaadiyle bir $t$ hedefi verildiğinde, $t$'ye en yakın $v \in L$ noktasını bulun.
:::

BDD'de en yakın nokta tektir. $v \ne v'$ noktalarının ikisi de $t$'ye en çok $d$ uzaklıkta olsaydı $\lvert v - v' \rvert \le 2d < \lambda_1(L)$ olurdu; bu, $L$'nin sıfırdan farklı bir vektörü için olanaksızdır. CVP'de vaat yoktur. Hedefi her yerde, iki noktanın tam ortasında bile olabilir.

Problemler birbiriyle ilişkilidir. $\mathrm{SVP}_\gamma$ için bir algoritma $\mathrm{GapSVP}_\gamma$'ya karar verir: $v$'yi bulun ve ancak ve ancak $\lvert v \rvert \le \gamma d$ ise $\lambda_1 \le d$ cevabını verin. $\lambda_1(L) \le d$ ise $\lvert v \rvert \le \gamma \lambda_1(L) \le \gamma d$ olur. $\lambda_1(L) > \gamma d$ ise $\lvert v \rvert \ge \lambda_1(L) > \gamma d$ olur. Demek ki karar problemi en çok arama problemi kadar zordur. Öteki yönde, $\gamma > 1$ için böyle kolay bir adım bilinmiyor.

Zorlukları hakkında ne biliniyor? Kesin CVP NP-zordur; SVP de rastgeleleştirilmiş indirgemeler altında, küçük sabit $\gamma$ çarpanları için de, NP-zordur [@miccianciogoldwasser2002, Bölüm 3 ve 4]. Kesin SVP için ya da $n$'nin bir kuvveti gibi büyüyen $\gamma$ çarpanları için bilinen en iyi algoritmalar, bir $c > 0$ sabiti için $2^{cn}$ süre gerektirir, bir kuantum bilgisayarda da böyledir [@peikert2016]. Sonraki kısmın LLL algoritması polinom zamanda $\gamma = 2^{(n-1)/2}$'ye ulaşır. Kriptografi aradaki, $n$ cinsinden polinom olan çarpanları kullanır; bunlar için hiç kimse üstel süreden daha iyi bir şey bilmiyor. $\sqrt n$'ye yakın çarpanlar için problemler büyük olasılıkla NP-zor değildir [@miccianciogoldwasser2002]. Demek ki bu bölümün güvenliği $\mathrm{P} \ne \mathrm{NP}$'ye değil, üstel sınırı aşmak için onlarca yıldır yapılan girişimlerin başarısızlığına dayanır.

::: pitfall pit:latw-hard-instances (Her kafeste zor olmak, rastgele bir kafeste zor olmak değildir)
NP-zorluk ve yukarıdaki sınırlar en kötü durumdan söz eder: hiçbir algoritma her örneği çözmez. Bir şifre ise ortalamada zor olan, anahtar üretiminin rastgele çektiği örneklere ihtiyaç duyar. Bazı rastgele kafesler kolaydır. $\mathbb{Z}^n$'nin rastgele bir tabanı karmaşık görünür, ama kafes $\mathbb{Z}^n$'dir ve en kısa vektörleri standart vektörlerdir. Kısım 10.4 ve 10.8, iki özel kafes ailesi için bu boşluğu kapatır.
:::

::: check chk:latw-minkowski
1. Tabanı $(2, 0)$, $(1, 3)$ olan kafesin $\lambda_1$ ve $\lambda_2$ değerlerini bulun.
2. @eq:latw-disc disk sınırına ulaşılabilir mi? $(1, 0)$ ve $(\frac12, \frac{\sqrt 3}{2})$'nin gerdiği kafesi deneyin.
3. $\mathrm{BDD}_d$ neden $d < \lambda_1(L)/2$ olmasını ister?
:::
