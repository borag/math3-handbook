---
title: Frobenius yöntemi
source: content/N4-ordinary-differential-equations/06-series-solutions/05-frob-method.md
source_hash: "6f0580eb"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Önceki kısımda üsler ve katsayılar için indirgeme bağıntısı bulundu. Bu kısımda serilerin yakınsadığını, yani çözüm verdiğini ispatlayacağız. Ayrıca indirgeme bağıntısının bozulduğu durumlarda ikinci çözümün biçimini bulacağız.

## Yakınsaklık

@eq:frob-ansatz biçiminde olan, katsayıları @eq:frob-frobenius-recurrence bağıntısından gelen ve $r$ üssü indis denkleminin bir kökü olan çözüme **Frobenius serisi** (Frobenius series) denir. Bu tür çözümlerin hesaplanmasına Frobenius yöntemi denir. $t > 0$ için $t^r$ çarpanı $e^{r \ln t}$ olur, bu yüzden çözümler tekil noktanın sağında tanımlıdır. Solda aynı yöntem $t^r$ yerine $|t|^r$ ile işler, çünkü $s = -t$ dönüşümü @eq:frob-regular denklemini aynı biçimde bir denkleme çevirir.

::: theorem thm:frob-frobenius (Frobenius teoremi)
$0$, @eq:frob-regular denkleminin bir düzgün tekil noktası olsun ve $p$ ile $q$ serileri $|t| < R$ için yakınsasın. $r_1 \ge r_2$, indis denkleminin gerçek kökleri olsun.

1. $a_0 = 1$ ve $r = r_1$ için @eq:frob-frobenius-recurrence katsayılarıyla, $h_1(t) = \sum_k a_k t^k$ serisi $|t| < R$ için yakınsar ve $y_1 = t^{r_1} h_1(t)$, @eq:frob-regular denklemini $(0, R)$ üzerinde çözer.
2. $r_1 - r_2$ bir tam sayı değilse aynı sonuç $r_2$ için de geçerlidir ve $y_1 = t^{r_1} h_1(t)$ ile $y_2 = t^{r_2} h_2(t)$ çözümleri $(0, R)$ üzerinde bir temel sistem oluşturur.
:::

::: proof
$F(r) = (r - r_1)(r - r_2)$ olduğundan, $d = r_1 - r_2 \ge 0$ için $F(r_1 + k) = k (k + d)$ ve $F(r_2 + k) = k (k - d)$ olur. Birincisi $k \ge 1$ için en az $k^2$'dir. $d$ bir tam sayı değilse ikincisinin $k \ge 1$ için sıfırı yoktur ve $(k - d)/k \to 1$ olduğundan, her $k \ge 1$ için $|k - d| \ge \delta k$ olacak şekilde bir $\delta \in (0, 1]$ vardır. Böylece $r = r_1$ için ve ikinci durumda $r = r_2$ için @eq:frob-frobenius-recurrence bütün $a_k$ değerlerini belirler ve $|F(r + k)| \ge \delta k^2$ olur; $r_1$ için $\delta = 1$'dir.

$0 < \rho < R$ olacak şekilde bir $\rho$ seçin. @thm:frob-analytic ispatındaki gibi, her $m$ için $|p_m| \le M \rho^{-m}$ ve $|q_m| \le M \rho^{-m}$ olacak şekilde bir $M$ vardır. $j < k$ için
$$ \big| (r + j) p_{k-j} + q_{k-j} \big| \le M (|r| + j + 1) \rho^{-(k-j)} \le M (|r| + 1) \, k \, \rho^{-(k-j)} . $$
$K = M(|r| + 1)/\delta$ alınırsa indirgeme bağıntısı şunu verir:
$$ |a_k| \le \frac{K}{k} \sum_{j=0}^{k-1} \rho^{-(k-j)} |a_j| , \qquad k \ge 1 . $$
$c_0 = 1$ olsun ve $c_k$ değerlerini bu bağıntıyı eşitlikle alarak tanımlayın. Tümevarımla $|a_k| \le c_k$ olur. $C(t) = (1 - t/\rho)^{-K}$ fonksiyonu şu eşitliği sağlar:
$$ t \, C'(t) = K \frac{t/\rho}{1 - t/\rho} \, C(t) = K \Big( \sum_{m \ge 1} \rho^{-m} t^m \Big) C(t) , $$
ve $t^k$ katsayılarını karşılaştırmak, Taylor katsayılarının aynı $c_0$ ile $c_k$ değerleriyle aynı bağıntıyı sağladığını gösterir. Yani $\sum_k c_k t^k$, $(1 - t/\rho)^{-K}$ fonksiyonunun binom serisidir ve $|t| < \rho$ için yakınsar. Dolayısıyla $\sum_k a_k t^k$ de $|t| < \rho$ için yakınsar. $\rho < R$ keyfi olduğundan seri $|t| < R$ için yakınsar.

Yakınsaklık yarıçapının içinde @eq:frob-frobenius-recurrence bağıntısına götüren hesap geçerlidir: $t^r h(t)$ terim terim türetilebilir ve $p$ ile $q$ ile olan çarpımlar Cauchy çarpımlarıdır. Bu yüzden $t^2 y'' + t p y' + q y$ ifadesinde her $t^{r+k}$ kuvvetinin katsayısı @eq:frob-frobenius-recurrence bağıntısının sol tarafıdır ve bu $0$'dır. İkinci durumda $y_1 / y_2 = t^{d} h_1(t) / h_2(t)$ olur ve burada $h_1(0) = h_2(0) = 1$'dir. $0$ yakınında bu oran $d > 0$ olmak üzere $t^d$ gibi davranır, yani sabit değildir ve iki çözüm doğrusal bağımsızdır.
:::

Yakınsaklık, $p$ ile $q$'nun yakınsadığı bütün dairede geçerlidir. Özellikle $p$ ve $q$ polinomsa Frobenius serileri her $t$ için yakınsar. $\alpha \pm i \beta$ karmaşık kökleri için aynı ispat karmaşık katsayılarla geçerlidir ve $t^{\alpha + i\beta} h(t)$ fonksiyonunun gerçek ve sanal kısımları bir temel sistem oluşturur.

## Logaritmik durum

$r_1 - r_2 = N$ bir tam sayıysa teoremin 1. maddesi yine $y_1$'i verir. İkinci çözümü ve biçimini mertebe düşürme verir.

::: proposition prop:frob-log-case (Kökler bir tam sayı kadar farklı olduğunda ikinci çözüm)
@thm:frob-frobenius teoreminde $r_1 - r_2 = N$ olsun ve $N \ge 0$ bir tam sayı olsun. $y_1$'den bağımsız, aşağıdaki biçimde ikinci bir $y_2$ çözümü vardır.

1. $N = 0$ ise $y_2(t) = y_1(t) \ln t + t^{r_1} \sum_{k \ge 1} b_k t^k$.
2. $N \ge 1$ ise $y_2(t) = c \, y_1(t) \ln t + t^{r_2} \sum_{k \ge 0} b_k t^k$; burada $b_0 = 1$'dir ve $c$, $0$ olabilen bir sabittir.

Seriler $|t| < R$ için yakınsar.
:::

::: proof
Biçimi küçük $t > 0$ için gösteriyoruz. $y_1 = t^{r_1} h_1(t)$ yazın, burada $h_1(0) = 1$'dir ve $h_1$'in $[0, \rho)$ üzerinde sıfırı olmayacak şekilde bir $\rho > 0$ seçin. @eq:frob-regular denklemi $t^2$'ye bölününce $y'' + \frac{p(t)}{t} y' + \frac{q(t)}{t^2} y = 0$ olur. @prop:lvar-reduction önermesindeki $w$ fonksiyonu, bir sabit çarpan farkıyla şudur:
$$ w(t) = \exp\Big( -\int \frac{p(s)}{s} \, ds \Big) = t^{-p_0} \, g(t) , \qquad g(t) = \exp\Big( -\int_0^t \frac{p(s) - p_0}{s} \, ds \Big) , $$
burada $(p(s) - p_0)/s$ bir kuvvet serisidir, dolayısıyla $g$ analitiktir ve $g(0) = 1$'dir. İndis denkleminin köklerinin toplamı $r_1 + r_2 = 1 - p_0$ olduğundan $-p_0 - 2 r_1 = r_2 - r_1 - 1 = -N - 1$ olur ve şu eşitlik elde edilir:
$$ \frac{w}{y_1^2} = t^{-N-1} \, \frac{g(t)}{h_1(t)^2} = t^{-N-1} \sum_{k \ge 0} h_k t^k , \qquad h_0 = 1 , $$
buradaki kuvvet serisi $|t| < \rho$ için yakınsar. Terim terim integral alın. $k = N$ terimi $h_N \ln t$ verir, diğerleri $h_k t^{k-N}/(k - N)$ verir. @prop:lvar-reduction gereğince şu fonksiyon, $y_1$'den bağımsız ikinci bir çözümdür:
$$ y_2 = y_1 \int \frac{w}{y_1^2} = h_N \, y_1 \ln t + t^{r_1} h_1(t) \sum_{k \ne N} \frac{h_k}{k - N} \, t^{k - N} $$
$t^{r_1 - N} = t^{r_2}$ olduğundan son terim, $t^{r_2}$ ile bir kuvvet serisinin çarpımıdır. $N = 0$ için $\ln t$'nin çarpanı $h_0 = 1$'dir ve seri $k = 1$'den başlar; bu birinci biçimdir. $N \ge 1$ için seri $h_0/(0 - N) = -1/N$ ile başlar ve $-N y_2$, $c = -N h_N$ ile ikinci biçime sahiptir.

Bu, biçimi $(0, \rho)$ üzerinde ispatlar. $R$'ye ulaşmak için biçimi denkleme koyun: bu, daha önceki $F(r_2 + k)$ çarpanlarıyla $b_k$ için bir indirgeme bağıntısı verir ve @thm:frob-frobenius ispatındaki majorant uygulanır. Ayrıntıları atlıyoruz.
:::

Uygulamada integral kullanılmaz. @prop:frob-log-case önermesindeki biçim denkleme konur ve $c$ ile $b_k$ için çözülür. $N \ge 1$ için $r_2$'den başlayan indirgeme bağıntısı $k = N - 1$'e kadar @eq:frob-frobenius-recurrence gibi işler. $k = N$ adımında $F(r_2 + N)$ çarpanı $0$'dır. Denklemin bu adımdaki geri kalanı da $0$ ise $b_N$ serbesttir, $c = 0$ olur ve logaritma yoktur. Aksi hâlde $c \ne 0$ bu adımla belirlenir.

::: example ex:frob-log-needed ($N = 1$ için bir logaritma)
$t^2 y'' - t y = 0$ denkleminde $p = 0$ ve $q = -t$ olduğundan $F(r) = r(r - 1)$ ve kökler $r_1 = 1$, $r_2 = 0$'dır. $r_1$ için @eq:frob-frobenius-recurrence bağıntısı $(k + 1) k \, a_k = a_{k-1}$ olur, bu yüzden
$$ y_1(t) = \sum_{k \ge 0} \frac{t^{k+1}}{k! \, (k + 1)!} = t + \frac{t^2}{2} + \frac{t^3}{12} + \cdots . $$
$r_2 = 0$ için indirgeme bağıntısı $k(k - 1) b_k = b_{k-1}$ olur ve $k = 1$'de $0 = b_0 = 1$ der. Yani logaritmasız çözüm yoktur. $y_2 = c \, y_1 \ln t + \sum_k b_k t^k$ ile çarpım kuralı şunu verir:
$$ t^2 (y_1 \ln t)'' - t (y_1 \ln t) = \ln t \, (t^2 y_1'' - t y_1) + 2t y_1' - y_1 = 2t y_1' - y_1 = t + \cdots , $$
ve $y_2$ için denklemde $t$'nin katsayısı $c - b_0 = 0$ olur. Demek ki $c = 1$'dir.
:::

## Frobenius'un üs üzerinden türevi

Çift katlı bir kök için logaritmaya giden ikinci bir yol vardır ve bu, [@frobenius1873] makalesinin yoludur. $r$'yi bir değişken olarak ele alın. @eq:frob-frobenius-recurrence bağıntısını $k \ge 1$ için $a_0 = 1$ ile çözün; $a_k(r)$ fonksiyonları $r_1$ yakınında tanımlı rasyonel fonksiyonlardır. $Y(t, r) = t^r \sum_k a_k(r) t^k$ için ilk terim dışında bütün katsayılar birbirini götürür, böylece şu eşitlik elde edilir:
$$ t^2 Y_{tt} + t p Y_t + q Y = F(r) \, t^r . $$
Çift katlı bir kökte $F(r) = (r - r_1)^2$'dir. $r$'ye göre türev alın: sağ taraf $2(r - r_1) t^r + (r - r_1)^2 t^r \ln t$ olur ve bu $r = r_1$'de sıfırdır. $t$'ye ve $r$'ye göre türevlerin sırası değiştirilebildiğinden şu fonksiyon bir çözümdür:
$$ \frac{\partial Y}{\partial r}(t, r_1) = y_1(t) \ln t + t^{r_1} \sum_{k \ge 1} a_k'(r_1) \, t^k $$
Bu, @prop:frob-log-case önermesindeki $b_k = a_k'(r_1)$ değerlerini doğrudan verir. @exr:frob-frobenius-paper makaleyi daha ileriye kadar izler.

::: check chk:frob-method
1. $2 t^2 y'' + t y' - (1 + t) y = 0$ denkleminin $0$ noktasındaki iki Frobenius serisinin ilk üç terimini bulun.
2. $t^2 y'' + t y' - (1 + t^2) y = 0$ denklemi için @prop:frob-log-case önermesinin hangi maddesi geçerlidir ve $N$ kaçtır?
3. $r_1 - r_2$ pozitif bir tam sayı olduğunda @thm:frob-frobenius ispatı $r_2$ için neden bozulur?
:::
