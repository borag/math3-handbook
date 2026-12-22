---
title: Denjoy teoremi
source: content/N10-dynamical-systems/06-circle-homeomorphisms/05-rotn-denjoy.md
source_hash: "d6d8d62a"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Denjoy'nın örneği bir $C^1$ difeomorfizmadır ve gezgin aralıklar yörünge boyunca, türevin izleyebileceği bir hızla küçülür. Türev çok az değişirse aralıklar yeterince hızlı küçülemez. Bu kısım Denjoy teoremini ispatlar: çemberin, dönme sayısı irrasyonel olan bir $C^2$ difeomorfizması dönmeye eşleniktir.

## En yakın dönüşler

İspat, bir yörüngenin başlangıcına en yakın döndüğü zamanlarda dönüşümü karşılaştırır. Bir $t$ gerçek sayısı için $\| t \|$ onun en yakın tam sayıya uzaklığı olsun. Böylece $\| n\rho \|$, çember üzerinde $0$ noktasından $R_\rho^n(0)$ noktasına olan uzaklıktır.

$\rho$ irrasyonel olsun. $1 \le j < q$ için $\| q\rho \| < \| j\rho \|$ ise $q \ge 1$ sayısına $\rho$'nun *en yakın dönüş zamanı* denir. $1$ sayısı bunlardan biridir ve sonsuz sayıda vardır, çünkü $\| j\rho \|$ hiçbir zaman $0$ olmaz ama @thm:orb-irrational-rotation gereğince istediğimiz kadar küçük değerler alır. @sec:rotn-link-t1 kısmında hepsi $\rho$'nun sürekli kesrinden bulunur. Altın oran için bunlar $1, 2, 3, 5, 8, \ldots$ Fibonacci sayılarıdır.

::: lemma lem:rotn-disjoint-arcs (En yakın dönüşe kadar yaylar)
$f$, dönme sayısı irrasyonel bir $\rho$ sayısı olan bir çember homeomorfizması, $q$ de $\rho$'nun bir en yakın dönüş zamanı olsun ve $x \in \mathbb{S}$ olsun. $J_0$, uç noktaları $-q\rho$ ve $0$ olan iki açık yayın kısa olanı olsun, uzunluğu $\| q\rho \|$'dur. $J$, uç noktaları $f^{-q}(x)$ ve $x$ olan ve $J_0$ ile aynı yönde giden açık yay olsun. Yani $J_0$, $-q\rho$ noktasından $0$ noktasına pozitif yönde gidiyorsa $J$ de $f^{-q}(x)$ noktasından $x$ noktasına pozitif yönde gider. Aksi hâlde $x$ noktasından $f^{-q}(x)$ noktasına gider. O zaman $J, f(J), \ldots, f^{q-1}(J)$ yayları ikişer ikişer ayrıktır.
:::

::: proof
Önce $f = R_\rho$ ve $x = 0$ olsun. O zaman $J = J_0$, uç noktaları $0$ ve $-q\rho$ olan, uzunluğu $\| q\rho \|$ olan bir yaydır ve $R_\rho^i(J)$ aynı yayın $i\rho$ kadar kaydırılmış hâlidir. Uzunlukları aynı $\| q\rho \|$ olan iki yay örtüşüyorsa karşılıklı uç noktaları arasındaki uzaklık $\| q\rho \|$'dan küçüktür. $0 \le i < k < q$ için $R_\rho^i(J)$ ve $R_\rho^k(J)$ yaylarının uç noktaları $1$ modülünde $(k - i)\rho$ kadar farklıdır ve $0 < k - i < q$ olduğundan $\| (k - i)\rho \| > \| q\rho \|$'dur. Yani yaylar ayrıktır.

Genel bir $f$ için $f^i(J)$ yaylarının uç noktaları $x$'in yörüngesinde, $i - q$ ve $i$ yerlerindedir. @prop:rotn-order gereğince $f^n(x)$ noktaları, $-q \le n < q$, çember üzerinde $n\rho$ noktalarıyla aynı dairesel sırada bulunur. Uç noktaları bir yörüngede olan iki yayın örtüşüp örtüşmediği yalnızca dört uç noktanın dairesel sırasına ve yayların yönlerine bağlıdır. Dolayısıyla $R_\rho^i(J_0)$ yayları ayrık olduğu için $f^i(J)$ yayları da ayrıktır.
:::

## Teorem

Türevin ne kadar değiştiğini, N3'teki @def:bv-variation tanımındaki gibi, $\log f'$ fonksiyonunun çember boyunca toplam değişimiyle ölçeriz:
$$ V = \sup \sum_{i = 1}^{k} | \log f'(t_i) - \log f'(t_{i-1}) | , $$
burada supremum, $t_0 < t_1 < \cdots < t_k = t_0 + 1$ olan bütün noktalar üzerinden alınır. $f$ bir $C^2$ dönüşümüyse $\log f'$ bir $C^1$ fonksiyonudur ve @prop:bv-lipschitz gereğince $V = \int_0^1 |f''/f'| \, dt$ sonludur.

::: theorem thm:rotn-denjoy (Denjoy teoremi)
$f$, dönme sayısı irrasyonel bir $\rho$ sayısı olan bir $C^1$ çember difeomorfizması olsun ve $\log f'$ fonksiyonunun değişimi sınırlı olsun: $V < \infty$. Özellikle $f$ herhangi bir $C^2$ çember difeomorfizması olabilir. O zaman $f$'nin gezgin aralığı yoktur ve $f$, $R_\rho$ dönmesine eşleniktir.
:::

::: proof
İspat, $f^q$ dönüşümünün çarpıtmasına ilişkin bir sınıra dayanır. $x$ ve $y$ noktaları, $0 \le i < q$ için $f^i(x)$ ile $f^i(y)$ arasındaki yaylar ikişer ikişer ayrık olacak biçimde seçilsin. Zincir kuralı gereği,
$$ | \log (f^q)'(x) - \log (f^q)'(y) | \le \sum_{i=0}^{q-1} | \log f'(f^i(x)) - \log f'(f^i(y)) | \le V , $$ {#eq:rotn-distortion}
çünkü $q$ terim, $\log f'$ fonksiyonunun ayrık yaylar üzerindeki farklarıdır ve toplamları en çok toplam değişim kadardır.

$q$ bir en yakın dönüş zamanı olsun, $x \in \mathbb{S}$ alalım ve $y = f^{-q}(x)$ koyalım. @lem:rotn-disjoint-arcs gereğince $f^i(y)$ ile $f^i(x)$ arasındaki $f^i(J)$ yayları $0 \le i < q$ için ayrıktır. Yani @eq:rotn-distortion geçerlidir ve $(f^{-q})'(x) = 1/(f^q)'(y)$ olduğundan,
$$ (f^q)'(x) \, (f^{-q})'(x) = \frac{(f^q)'(x)}{(f^q)'(y)} \ge e^{-V} . $$ {#eq:rotn-denjoy-product}

Şimdi $I$ bir gezgin aralık olsun ve bir yayın uzunluğunu $|I|$ ile yazalım. $f^n(I)$ yayları, $n \in \mathbb{Z}$, ayrıktır, bu yüzden $\sum_n |f^n(I)| \le 1$ ve $|n| \to \infty$ iken $|f^n(I)| \to 0$. Her $q$ için $I, f(I), \ldots, f^{q-1}(I)$ yayları ayrıktır, bu yüzden @eq:rotn-distortion, $I$'nın herhangi iki noktası için geçerlidir. Aynısı $f^{-q}$ ve $f^{-1}(I), \ldots, f^{-q}(I)$ yayları için de geçerlidir. Ortalama değer teoremi gereği $I$ içinde $|f^q(I)| = (f^q)'(\xi) |I|$ ve $|f^{-q}(I)| = (f^{-q})'(\eta) |I|$ olacak biçimde $\xi$ ve $\eta$ vardır. $x \in I$ seçelim. O zaman çarpıtma sınırını iki kez ve @eq:rotn-denjoy-product eşitsizliğini kullanarak,
$$ |f^q(I)| \, |f^{-q}(I)| \ge e^{-2V} (f^q)'(x) (f^{-q})'(x) |I|^2 \ge e^{-3V} |I|^2 $$
buluruz. Bu, her en yakın dönüş zamanı $q$ için geçerlidir. Bunlardan sonsuz sayıda vardır ve sol taraf bunlar boyunca $0$'a yakınsar. Bu bir çelişkidir, dolayısıyla $f$'nin gezgin aralığı yoktur.

@def:rotn-wandering-interval tanımından sonraki tartışma gereği, @thm:rotn-poincare teoremindeki $\Omega$ kümesi bütün çemberdir, her yörünge yoğundur ve $f$, o teoremin 2. maddesi gereğince $R_\rho$'ya eşleniktir.
:::

Denjoy teoremindeki $h$ eşlenikliği bir homeomorfizmadır ama pürüzsüz olmayabilir. Arnold, $f$ bir dönmeye yakın analitik bir dönüşümse ve $\rho$ bir Diofant koşulunu sağlıyorsa $h$'nin analitik olduğunu gösterdi. Bu koşul, $\rho$'yu paydası küçük kesirlerden uzak tutar. Herman global bir sürüm ispatladı: hemen her $\rho$ için pürüzsüz bir $f$, $R_\rho$'ya pürüzsüz biçimde eşleniktir [@arnold1961; @herman1979]. Öbür irrasyonel $\rho$ değerleri için eşleniklik pürüzsüz olmayabilir ve hatta mutlak sürekli bile olmayabilir.

Denjoy teoreminin sonucu, tek bir noktada difeomorfizma olmayan $f_{\omega, 1}$ gibi Arnold dönüşümlerine de genişler. Yoccoz, kritik noktanın yakınındaki çarpıtmayı daha ince inceleyerek bunların da gezgin aralığı olmadığını ispatladı [@demelo1993]. Böylece $0 \le K \le 1$ için, Arnold ailesinin, dönme sayısı irrasyonel olan her üyesi bir dönmeye eşleniktir ve her yörünge yoğundur.

::: check chk:rotn-denjoy
1. $K = \frac12$ olan $F_{\omega, K}$ Arnold dönüşümü için $\log F'$ fonksiyonunun $V$ değişimini hesaplayın.
2. Denjoy teoremi, @prop:rotn-denjoy-example içindeki Denjoy örneğine neden uygulanmaz?
3. $f_{\omega, 1}$ Arnold dönüşümü bir $C^2$ difeomorfizması mıdır?
:::
