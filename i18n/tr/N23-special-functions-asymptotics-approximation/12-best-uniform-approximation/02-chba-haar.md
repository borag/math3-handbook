---
title: Haar uzayları ve teklik
source: content/N23-special-functions-asymptotics-approximation/12-best-uniform-approximation/02-chba-haar.md
source_hash: "86967adf"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Varlık ve çok sayıda en iyi yaklaşım

$V$, $C(K)$'nin sonlu boyutlu bir doğrusal alt uzayı ve $f \in C(K)$ olsun. $\lVert f - p \rVert = \operatorname{dist}(f, V)$ olan bir $p \in V$'ye $f$'ye $V$ içinde bir [[best-uniform-approximation|en iyi yaklaşım]] denir.

::: proposition prop:chba-existence (Varlık) {lean="none: Mathlib has the distance to a set as Metric.infDist and compact closed balls in finite dimension; the statement comes with the Lean file of the volume"}
Her $f \in C(K)$'nin $V$ içinde bir en iyi yaklaşımı vardır.
:::

::: proof
$B = \{ v \in V : \lVert v \rVert \le 2 \lVert f \rVert \}$ yuvarı $V$ içinde kapalı ve sınırlıdır, dolayısıyla kompakttır (@cor:nsp-finite-dim). Sürekli $v \mapsto \lVert f - v \rVert$ fonksiyonunun $B$ üzerinde bir en küçük değeri vardır (@thm:mcont-extreme-value). $v \in V$, $B$ içinde değilse $\lVert f - v \rVert \ge \lVert v \rVert - \lVert f \rVert > \lVert f \rVert = \lVert f - 0 \rVert$'dir, dolayısıyla $v$, $0 \in B$'den daha kötüdür.
:::

::: example ex:chba-many ($x$'in katları)
$K = [0, 1]$, $V = \{ \lambda x : \lambda \in \mathbb{R} \}$ ve $f = 1$ olsun. $x = 0$'da $V$'nin her fonksiyonu 0'dır, dolayısıyla her $\lambda$ için $\lVert 1 - \lambda x \rVert \ge 1$'dir. $0 \le \lambda \le 2$ için $[0, 1]$ üzerinde $|1 - \lambda x| \le 1$'dir. Demek ki uzaklık 1'dir ve $0 \le \lambda \le 2$ olan bütün $\lambda x$ fonksiyonları en iyi yaklaşımdır. @fig:chba-haar içindeki resmin sol yanı bunlardan dördünü gösteriyor.
:::

Uzayın boyutu 1'dir ve fonksiyonlarının bir sıfırı vardır. Göreceğimiz gibi neden budur. Sıfırdan farklı bir sabitin hiç sıfırı yoktur ve tam olarak bir en iyi sabit vardır: $f$'nin en büyük ve en küçük değerlerinin ortalamasıdır.

::: definition def:chba-haar-space (Haar uzayı) {lean="none: Mathlib has no Haar spaces of functions; the definition comes with the Lean file of the volume"}
$V \subseteq C(K)$, boyutu $n \ge 1$ olan bir doğrusal uzay olsun ve $K$'nin en az $n$ noktası olsun. $v \ne 0$ olan her $v \in V$'nin $K$ içinde en çok $n - 1$ sıfırı varsa $V$'ye bir **Haar uzayı** (Haar space) denir.
:::

::: example ex:chba-haar-spaces (Üç Haar uzayı)
1. Bir $[a, b]$ aralığı üzerinde ya da en az $n$ noktası olan bir $K \subseteq \mathbb{R}$ kompakt kümesi üzerinde $\mathcal{P}_{n-1}$ uzayı. Derecesi en çok $n - 1$ olan, sıfırdan farklı bir polinomun en çok $n - 1$ sıfırı vardır.
2. Çember üzerinde, yani $2\pi$ modülünde $\theta$ için, derecesi en çok $m$ olan gerçek [[trigonometric-polynomial|trigonometrik polinomlar]]. Boyut $2m + 1$'dir ve @exr:chba-trigonometric alıştırması en çok $2m$ sıfır bulunduğunu gösterir.
3. $\lambda_1, \dots, \lambda_n$ sabit ve birbirinden farklı gerçek sayılar olmak üzere, $[a, b]$ üzerindeki $\sum_{i=1}^n a_i e^{\lambda_i x}$ toplamları (@exr:chba-exponentials).
:::

Haar uzayı, interpolasyonun her zaman mümkün olduğu bir uzaydır.

::: lemma lem:chba-interpolation (İnterpolasyon) {lean="none: Mathlib has Lagrange interpolation for polynomials as Lagrange.interpolate, but not for Haar spaces"}
$V$, $K$ üzerinde boyutu $n$ olan bir Haar uzayı olsun. $x_1, \dots, x_k$, $K$'nin $k \le n$ tane farklı noktası ve $y_1, \dots, y_k$ gerçek sayılar olsun. O zaman her $i$ için $v(x_i) = y_i$ olan bir $v \in V$ vardır. $k = n$ için böyle tam olarak bir $v$ vardır.
:::

::: proof
$k = n$ olacak biçimde noktalar ekleyin. $V \to \mathbb{R}^n$, $v \mapsto (v(x_1), \dots, v(x_n))$ doğrusal dönüşümü birebirdir, çünkü çekirdeğindeki bir fonksiyonun $n$ sıfırı vardır. İki uzayın boyutu aynıdır, dolayısıyla dönüşüm birebir ve örtendir.
:::

## Haar teoremi

Bir araca daha ihtiyacımız var. Bir $v$ fonksiyonu, hatanın ekstrem olduğu her yerde hatayla aynı işaretliyse, $v$'nin küçük bir katı hatayı küçültür.

::: lemma lem:chba-descent (Aşağı doğru bir adım) {lean="none: Mathlib has the extreme value theorem as IsCompact.exists_isMaxOn; the lemma comes with the Lean file of the volume"}
$e \in C(K)$, $\lVert e \rVert = d > 0$ ve $E = \{ x \in K : |e(x)| = d \}$ olsun. $v \in C(K)$ ise ve her $x \in E$ için $e(x) v(x) > 0$ ise, yeterince küçük her $t > 0$ için $\lVert e - tv \rVert < d$'dir.
:::

::: proof
$E$ kompakttır ve boş değildir, dolayısıyla $E$ üzerinde $e v \ge 2\eta$ olan bir $\eta > 0$ vardır. $K' = \{ x \in K : e(x) v(x) \le \eta \}$ kümesi kompakttır ve $E$ ile kesişmez. $K'$ boş değilse, $d'$, $|e|$'nin $K'$ üzerindeki maksimumu olsun. O zaman $d' < d$'dir ve $0 < t < (d - d')/(\lVert v \rVert + 1)$ için $K'$ üzerinde $|e - tv| \le d' + t \lVert v \rVert < d$'dir. $x \notin K'$ ve $0 < t < \eta/\lVert v \rVert^2$ için
$$ (e - tv)^2 = e^2 - 2t \, ev + t^2 v^2 \le d^2 - 2t\eta + t^2 \lVert v \rVert^2 < d^2 . $$
Demek ki $K$'nin her noktasında $|e - tv| < d$'dir ve maksimum $d$'den küçüktür.
:::

::: theorem thm:chba-haar (Haar) {lean="none: Mathlib has no theorem on the uniqueness of best uniform approximations; the proof comes with the Lean file of the volume"}
$V \subseteq C(K)$, boyutu $n \ge 1$ olan bir doğrusal uzay olsun ve $K$'nin en az $n$ noktası olsun. $V$ ancak ve ancak her $f \in C(K)$'nin $V$ içinde tam olarak bir en iyi yaklaşımı varsa bir Haar uzayıdır.
:::

*İspatın planı.* Bir Haar uzayında iki en iyi yaklaşım $p$ ve $q$ bulunsaydı, bunların ortalaması da en iyi olurdu ve onun hatasının ekstrem olduğu yerlerde $p = q$ olurdu. İnterpolasyon gereğince böyle en az $n + 1$ nokta vardır; bu, $p - q$ için fazla sayıda sıfırdır. Öteki yönde, $n$ sıfırı olan bir $v$ fonksiyonu, $V$'nin fonksiyonlarının bu sıfırlardaki değerleri arasında doğrusal bir bağıntı verir. Bu bağıntının $V$'den 1 uzaklığında tuttuğu ve $v$'nin küçük katlarına yer bırakan bir $f$ kurarız.

::: proof
*Bir Haar uzayı teklik verir.* $p$ ve $q$, $f$'ye en iyi yaklaşımlar ve $d = \operatorname{dist}(f, V)$ olsun. $d = 0$ ise $p = f = q$'dur. $d > 0$, $m = \frac12 (p + q)$ ve $e = f - m$ olsun. O zaman $|e| \le \frac12 |f - p| + \frac12 |f - q| \le d$'dir, dolayısıyla $m$ bir en iyi yaklaşımdır. $E = \{ |e| = d \}$ olsun. $x \in E$ için iki eşitsizlik de eşitliktir. Demek ki $f(x) - p(x)$ ile $f(x) - q(x)$'in ikisinin de mutlak değeri $d$'dir ve işaretleri aynıdır, dolayısıyla $p(x) = q(x)$'tir.

$E$ kümesinin en az $n + 1$ noktası vardır. Yalnızca $k \le n$ noktası olduğunu varsayalım. @lem:chba-interpolation gereğince $E$ üzerinde $v = e$ olan bir $v \in V$ vardır. O zaman $E$ üzerinde $ev = d^2 > 0$'dır ve @lem:chba-descent gereğince $f$'ye $m$'den daha yakın olan bir $m + tv \in V$ fonksiyonu vardır. Bu bir çelişkidir.

Demek ki $p - q$'nun en az $n + 1$ sıfırı vardır ve $p = q$'dur.

*Haar koşulu olmadan teklik geçerli değildir.* $v \ne 0$ olan bir $v \in V$'nin $n$ farklı $x_1, \dots, x_n$ sıfırı bulunduğunu varsayalım ve $\lVert v \rVert = 1$ olsun. $V$ üzerindeki $n$ tane $u \mapsto u(x_i)$ doğrusal dönüşümünün hepsi $v \ne 0$'da sıfırdır, dolayısıyla $V$'nin boyutu $n$ olan dual uzayını germezler. Demek ki doğrusal bağımlıdırlar: hepsi birden 0 olmayan ve şunu sağlayan $c_1, \dots, c_n$ gerçek sayıları vardır:
$$ \sum_{i=1}^n c_i \, u(x_i) = 0 \qquad \text{şunların hepsi için: } u \in V . $$ {#eq:chba-dependence}
$\lVert g \rVert \le 1$ ve her $i$ için $g(x_i) = \operatorname{sgn} c_i$ olan bir $g \in C(K)$ seçin. Örneğin $\delta$, $x_i$ noktalarından ikisi arasındaki en küçük uzaklık, $n = 1$ için ise $\delta = 1$ olsun. $K$'nin $\rho$ metriğiyle $g(x) = \sum_i \operatorname{sgn}(c_i) \max\big( 0, 1 - 2\rho(x, x_i)/\delta \big)$ alın. Her $x$'te en çok bir terim 0 değildir. Şimdi şöyle olsun:
$$ f = g \, (1 - |v|) , \qquad \text{dolayısıyla} \quad f(x_i) = \operatorname{sgn} c_i . $$

$f$'nin $V$'ye uzaklığı en az 1'dir. Bir $u \in V$ için $\lVert f - u \rVert < 1$ olsaydı $|\operatorname{sgn} c_i - u(x_i)| < 1$ olurdu, dolayısıyla $c_i \ne 0$ olan her $i$ için $c_i u(x_i) > 0$ olurdu. Bu, @eq:chba-dependence ile çelişir. Öte yandan $-1 \le \lambda \le 1$ için
$$ |f - \lambda v| \le |g| \, (1 - |v|) + |\lambda| \, |v| \le 1 - |v| + |v| = 1 . $$
Demek ki $|\lambda| \le 1$ olan bütün $\lambda v$ fonksiyonları $f$'ye en iyi yaklaşımlardır.
:::

::: figure fig:chba-haar {fig=n23-chba-haar width=1}
Birden fazla en iyi yaklaşımı olan iki uzay. (a) 1 fonksiyonu (düz) ve $\lambda = 0.5, 1, 1.5, 2$ için $\lambda x$ katları (kesikli). Her birinin $x = 0$'daki hatası 1'dir ve hiçbirinin daha büyük bir hatası yoktur. (b) $f = \sin \pi x \, (1 - |\cos \pi x|)$ fonksiyonu (düz) ve 1 ile $\cos \pi x$'in gerdiği uzaydan $\pm \cos \pi x$ en iyi yaklaşımları (kesikli). İşaretli $\pm\frac12$ noktalarındaki hatalar, bu gerilen uzayın ikisi arasında kalan her fonksiyonu için $\pm 1$'dir.
:::

::: example ex:chba-cosine (Boyutu 2 olan bir uzay)
$K = [-1, 1]$ olsun ve $V$, $1$ ile $\cos \pi x$'in gerdiği uzay olsun. $v = \cos \pi x$ fonksiyonunun $\pm \frac12$ biçiminde iki sıfırı vardır, dolayısıyla $V$ bir Haar uzayı değildir. Her $u \in V$ çift fonksiyondur, dolayısıyla @eq:chba-dependence $u(\frac12) - u(-\frac12) = 0$'dır. $g = \sin \pi x$ ile ispat $f = \sin \pi x \, (1 - |\cos \pi x|)$ verir. $|\lambda| \le 1$ olan bütün $\lambda \cos \pi x$ fonksiyonları $f$'ye en iyi yaklaşımlardır ve uzaklık 1'dir. @fig:chba-haar içindeki resmin sağ yanı bunlardan ikisini gösteriyor.
:::

::: pitfall pit:chba-one-function (Bir fonksiyon yetmez)
Haar teoremi bütün $f \in C(K)$ fonksiyonları hakkındadır. Haar uzayı olmayan bir uzayda da birçok $f$'nin tam olarak bir en iyi yaklaşımı olabilir. @ex:chba-many içinde $f(x) = x^2$ alın. O zaman $|x^2 - \lambda x|$, $\frac\lambda2$'de $\frac{\lambda^2}{4}$, 1'de $1 - \lambda$ değerini alır ve bunların büyüğünü olabildiğince küçük yapan tam olarak bir $\lambda$ vardır: $2(\sqrt2 - 1)$.
:::

## Haar uzayları nerede yaşar?

Üç örnek de bir aralık ya da bir çember üzerindedir. Bu bir rastlantı değildir. $n \ge 2$ ise ve $C(K)$'de boyutu $n$ olan bir Haar uzayı varsa, $K$ bir çemberin bir alt kümesine homeomorftur. $n$ çift sayı ise bu alt küme çemberin tamamı değildir. Bunu $\mathbb{R}^m$'nin kompakt alt kümeleri için Mairhuber [@mairhuber1956], bütün kompakt Hausdorff uzayları için Curtis [@curtis1959, Kısım 6] ispatladı. Teoremi ifade ediyoruz ama kullanmıyoruz. Demek ki bir kare ya da bir disk üzerinde boyutu 2 ya da daha büyük olan hiçbir Haar uzayı yoktur ve iki değişkenli polinomlarla birden fazla en iyi yaklaşımı olan bir $f$ vardır. @exr:chba-disc alıştırması bunu disk ve boyut 2 için ispatlar.

Bu nedenle bundan sonra, dönüşümlü işaretlerden söz ettiğimizde $K$ bir $[a, b]$ aralığı ya da bir çemberdir.

::: check chk:chba-haar
1. $x$ ile $x^2$'nin gerdiği uzay $[0, 1]$ üzerinde bir Haar uzayı mıdır? Ya $[1, 2]$ üzerinde?
2. $K$'nin tam olarak $n$ noktası olsun. $C(K)$'nin boyutu $n$ olan hangi alt uzayları Haar uzayıdır ve $f$'nin bunlara uzaklığı nedir?
3. Tekliğin ispatı, $V$'nin bir doğrusal uzay olmasını nerede kullanır?
:::
