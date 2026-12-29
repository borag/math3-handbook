---
title: Laplace dönüşümü ve operatör hesabı
source: content/N23-special-functions-asymptotics-approximation/10-laplace-transform/index.md
source_hash: "f8e1e438"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir boncuk bir eğri boyunca sürtünmesiz kayıyor. Daha yüksekten başlarsa yolu daha uzundur ve daha hızlı olur. İniş süresinin her yükseklikten aynı olduğu bir eğri var mıdır? Niels Henrik Abel genel soruyu sordu: her yükseklik için süre bilinmektedir ve eğriyi arıyoruz. Bu, integral altında duran bir fonksiyon için bir denklemdir. Laplace dönüşümü onu bir bölmeye çevirir ve tek bir satır cevabı verir. @fig:lopc-abel eğriyi gösteriyor.

::: figure fig:lopc-abel {fig=n23-lopc-abel width=0.8}
İniş süresi eşit olan eğri: $0 \le \varphi \le \pi$ ve $a = 1$ için $x = a(\varphi + \sin\varphi)$, $y = a(1 - \cos\varphi)$. Dört boncuk $2$, $1.4$, $0.5$ ve $0.1$ yüksekliklerinde durgun hâlden başlar (büyük noktalar). Küçük noktalar her boncuğu iniş süresinin $\frac14$'ü, $\frac12$'si ve $\frac34$'ü geçtikten sonra gösterir. Dördü de en alçak noktaya aynı anda ulaşır.
:::

$[0, \infty)$ üzerindeki bir $f$ fonksiyonunun [[laplace-transform]] $F(s) = \int_0^\infty e^{-st} f(t) \, dt$'dir. Diferansiyel denklemler üzerine olan ilk cilt onu bir makine gibi kullanır: bir tablo doğrusal bir denklemi cebire çevirir ve aynı tablo cebiri yeniden bir fonksiyona çevirir. Orada iki soru açık kalır. $F$, $f$'yi belirler mi? Ve tabloda bulunmayan bir $F$'den $f$'yi nasıl elde ederiz?

Bu bölüm $F$'nin, yalnızca $1, 2, 3, \dots$ noktalarındaki değerleriyle bile, $f$'yi belirlediğini ispatlar. Sonra $F$'den $f$'ye dört yolla geri gider. Birincisi, düzlemde düşey bir doğru üzerindeki bir integraldir. İkincisi, $F$'nin gerçek noktalardaki türevlerini kullanır ve türevlerinin işaretleri dönüşümlü olan fonksiyonlar üzerine bir teoreme götürür. Üçüncüsü, $F(s)$'nin bir tek noktanın yakınındaki davranışından, büyük $t$ için $f(t)$'nin davranışını verir. Sonuncusu doğruyu sola büker ve $F$'nin 24 değeriyle on doğru basamak verir. Bunların arasında, $\frac12$ mertebeli integralleriyle Abel denklemi ve buna izin olduğuna dair bir ispat bulunmadan önce $\frac{d}{dt}$'ye bölen Heaviside'ın hesabı durur.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir Laplace dönüşümünün yakınsadığı yarı düzlemi, mutlak yakınsamadığında da bulmak;
- bir dönüşümün fonksiyonunu belirlediğini ispatlamak ve bunu integral hesaplamak için kullanmak;
- bir evrişimin dönüşümünü almak ve izin verilen yerlerde $F$'den $f$'nin limitlerini ya da tersini bulmak;
- bir dönüşümü bir doğru üzerindeki bir integralle, rezidülerle ve bir kesimin çevresindeki bir integralle ters çevirmek;
- $f$'ye $F$'nin gerçek noktalardaki türevlerinden yaklaşmak ve hatanın ne kadar büyük olduğunu söylemek;
- tümüyle monoton bir fonksiyonu tanımak ve ölçüsünü bulmak;
- $\alpha$ mertebeli integrallerle hesap yapmak ve Abel denklemini çözmek;
- ucu sıcak olan bir yarı doğruda ısı denklemini çözmek;
- büyük zamanlar için $f$'nin davranışını $F$'nin 0'daki tekilliğinden okumak;
- bir ters dönüşümü on basamağa kadar hesaplamak ve yöntemin ne zaman başarısız olduğunu söylemek.

## Ön koşullar

N1'den $e^{-x^2}$'nin integrali (@thm:gaussian-integral) gerekir. N3'ten [[bounded-variation]] kavramı, sınırlı değişimli fonksiyonların çarpımları (@exr:bv-algebra) ve Jordan ayrışımı (@thm:bv-jordan), ikinci ortalama değer teoremi (@prop:bv-second-mean-value) ve momentlerin sürekli bir fonksiyonu belirlediği teoremi (@prop:sw-moments) gerekir. N4'ten dönüşümler tablosu ile türev kuralı (@def:lsys-laplace) ve $J_0$'ın serisi (@def:frob-bessel) gerekir.

N5'ten Weierstrass ve Liouville teoremleri (@thm:cif-weierstrass, @thm:cif-liouville), [[identity-theorem]] (@thm:cif-identity), rezidü teoremi (@thm:res-residue-theorem) ile Jordan lemması (@thm:res-jordan-lemma), binom serisi (@prop:cps-binomial) ve [[beta-function]] için formül (@prop:gz-beta-gamma) gerekir. N6'dan integral altındaki limitler üzerine teoremler (@thm:mct-monotone, @thm:mct-dominated, @thm:mct-parameter-derivative) ve Tonelli ile Fubini teoremleri (@thm:fub-tonelli, @thm:fub-fubini) gerekir. Evrişimler (@prop:fub-convolution-l1), Lebesgue-Stieltjes ölçüleri (@thm:omeas-stieltjes) ve Lebesgue integrali için temel teorem (@thm:ldiff-ftc) de gerekir. N8'den Riemann-Lebesgue lemması (@thm:ftr-riemann-lebesgue), Fourier ters çevirmesi (@thm:ftr-inversion) ve $\frac{\sin u}{u}$'nun integrali (@prop:ftr-dirichlet-integral) gerekir.

Bu cildin Bölüm 1'inden $\operatorname{erfc}$'nin tanımı (@def:gmfn-erf), Bölüm 2'sinden bütün doğru üzerindeki yamuk kuralı (@thm:eums-trapezoid-line) gerekir. Bölüm 5'ten ilmek integralleri üzerine teorem (@thm:asxp-loop), Bölüm 8'den monoton fonksiyonların yakınsak alt dizileri üzerine lemma (@lem:opol-selection) gerekir. Hiçbir ispat Bölüm 3, 4, 6, 7 ya da 9'u kullanmaz.

$x > 0$ için $\ln x$ doğal logaritmadır. Karmaşık $z \ne 0$ için $\operatorname{Log} z = \ln |z| + i \operatorname{Arg} z$, $-\pi < \operatorname{Arg} z \le \pi$ ile esas logaritmadır ve $z^a = e^{a \operatorname{Log} z}$'dir. Özel olarak $\sqrt z = z^{1/2}$'nin gerçek kısmı negatif değildir. *Yarıklı düzlem* $\mathbb{C} \setminus (-\infty, 0]$'dır. İntegraller Lebesgue integralidir ve $[0, \infty)$ üzerindeki bir fonksiyon, bir formülün gerektirdiği yerde $t < 0$ için 0 kabul edilir.
