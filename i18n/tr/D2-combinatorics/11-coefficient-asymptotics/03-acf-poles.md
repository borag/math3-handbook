---
title: Rasyonel ve meromorf fonksiyonlar
source: content/D2-combinatorics/11-coefficient-asymptotics/03-acf-poles.md
source_hash: "0cde4bcf"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Büyüme hızı, @eq:acf-shape ifadesinin ilk parçasıdır. Rasyonel bir fonksiyon için D1'deki basit kesirlere ayırma formülün tamamını verir. Aynı düşünce, en yakın tekillikleri paydanın sıfır olduğu noktalar olan fonksiyonlar için de işe yarar.

::: definition def:acf-dominant-singularity (Baskın tekillik)
$A(z) = \sum a_n z^n$ serisinin yakınsaklık yarıçapı $R$ olsun ve $0 < R < \infty$ olsun. $A$ için bir **baskın tekillik** (dominant singularity), $\lvert \zeta \rvert = R$ olan ve $A$'nın $\zeta$ çevresindeki hiçbir diskte analitik bir fonksiyona genişletilemediği bir $\zeta$ noktasıdır.
:::

::: lean def:acf-dominant-singularity
:::

En sade biçimde yazılmış bir $P/Q$ rasyonel fonksiyonu için tekillikler $Q$'nun kökleridir. Bunlar $A$'nın [kutup]{.idx}larıdır ve baskın olanlar mutlak değeri en küçük olan köklerdir. Katsayıları negatif olmayan bir seri için $R$'nin kendisi, @thm:acf-pringsheim gereğince bir baskın tekilliktir.

## Rasyonel fonksiyonlar

::: theorem thm:acf-rational-asymptotics (Rasyonel fonksiyonlar) {lean="none: needs partial fractions over `ℂ`"}
$A(x) = P(x)/Q(x)$ olsun. $P$ ve $Q$'nun ortak kökü olmasın ve $Q(0) \ne 0$ olsun. $\rho$, $Q$'nun mutlak değeri en küçük olan ve katlılığı $m$ olan bir kökü olsun. $Q$'nun mutlak değeri $\lvert \rho \rvert$ olan diğer her kökünün katlılığının $m$'den küçük olduğunu varsayın. $Q(x) = (1 - x/\rho)^m Q_1(x)$ yazın. O zaman şu eşitlik geçerlidir:
$$ a_n = \frac{P(\rho)}{Q_1(\rho) \, (m - 1)!} \, n^{m-1} \rho^{-n} \bigl( 1 + O(1/n) \bigr) . $$ {#eq:acf-rational}
Basit bir kök için, yani $m = 1$ iken, sabit $P(\rho)/Q_1(\rho) = -P(\rho)/\bigl(\rho \, Q'(\rho)\bigr)$ olur.
:::

::: proof
Basit kesirlere ayırarak (@rem:gf-partial-fractions) şunu yazarız:
$$ A(x) = E(x) + \sum_{\zeta} \sum_{k=1}^{m_\zeta} \frac{c_{\zeta, k}}{(1 - x/\zeta)^k} , $$
burada $E$ bir polinomdur ve $\zeta$, $Q$'nun köklerini katlılıkları $m_\zeta$ ile birlikte dolaşır. @eq:gf-negative-powers gereğince $(1 - x/\zeta)^{-k}$ ifadesindeki $x^n$ katsayısı $\binom{n + k - 1}{k - 1} \zeta^{-n}$ olur. Bu, $n$'de derecesi $k - 1$ ve baş katsayısı $1/(k - 1)!$ olan bir polinomun $\zeta^{-n}$ ile çarpımıdır. Böylece $\zeta = \rho$ ve $k = m$ olan terim $c_{\rho, m} \, n^{m-1} \rho^{-n} / (m - 1)! \cdot (1 + O(1/n))$ olur. Her diğer terim $O(n^{m-2} \lvert \rho \rvert^{-n})$ ya da daha küçüktür: ya $n$'de derecesi daha küçüktür ya da $\lvert \zeta \rvert > \lvert \rho \rvert$ olan bir $\zeta$ kökü vardır ve bu durumda $\lvert \zeta \rvert^{-n} n^{k} = O(\lvert \rho \rvert^{-n} / n)$ olur. $c_{\rho, m}$ değerini bulmak için basit kesirleri $(1 - x/\rho)^m$ ile çarpın ve $x \to \rho$ limitini alın. $c_{\rho, m}$ dışındaki bütün terimler 0'a yakınsar. Sol tarafta ise $(1 - x/\rho)^m A(x) = P(x)/Q_1(x) \to P(\rho)/Q_1(\rho)$ olur. $m = 1$ için $Q = (1 - x/\rho) Q_1$ ifadesinin $\rho$ noktasındaki türevi $Q'(\rho) = -Q_1(\rho)/\rho$ olur.
:::

@fig:acf-poles içindeki resim üç paydanın köklerini gösterir. Birincisinde, $x/(1 - x - x^2)$ için kökler $1/\varphi \approx 0.618$ ve $-\varphi$ değerleridir. $\rho = 1/\varphi$ ile $P(\rho) = \rho$ ve $Q'(\rho) = -1 - 2\rho = -\sqrt5$ olur. Böylece sabit $1/\sqrt5$ olur ve $F_n = \varphi^n/\sqrt5 + O(\varphi^{-n})$ bulunur. Hata o kadar küçüktür ki $F_n$, her $n \ge 0$ için $\varphi^n / \sqrt5$ değerine en yakın tam sayıdır.

::: figure fig:acf-poles {fig=d2-acf-poles width=1.0}
Üç paydanın karmaşık düzlemdeki kökleri; birim çember kesikli çizilmiştir. Renkli daire, büyümeyi veren kökü işaretler. Sol: $1 - x - x^2$; $1/\varphi$ noktasında bir baskın kökü var. Orta: $(1 - x)(1 - x^2)(1 - x^3)$; bütün kökleri birim çember üzerindedir ve 1'deki üç katlı kök katlılığı sayesinde kazanır. Sağ: $1 - 4x^2 + x^4$; iki baskın kökü $\pm 0.518$ değerleridir ve $n$ tek sayı olduğunda katsayılar 0'dır.
:::

Orta panelde, $n$ sayısının her parçası 1, 2 ya da 3 olan bölüntülerinin üreteç fonksiyonu $1/\bigl((1 - x)(1 - x^2)(1 - x^3)\bigr)$ ifadesidir. Bütün kutupları birim çember üzerindedir: katlılığı 3 olan $1$, katlılığı 2 olan $-1$ ve 1'in iki küpkökü $e^{\pm 2\pi i/3}$. En büyük katlılık 1 kökündedir, bu yüzden o kazanır. Burada $Q_1(x) = (1 + x)(1 + x + x^2)$ ve $Q_1(1) = 6$ olur, @eq:acf-rational ise $n^2/12$ verir. Kesin sayı, $(n + 3)^2/12$ değerine en yakın tam sayıdır ve @eq:acf-rational içindeki $1 + O(1/n)$ çarpanı gereklidir.

Sağ panelde payda $x^2$ cinsinden bir polinomdur. Bu, @eq:tfm-domino-3n içindeki $3 \times n$ şeridinin domino döşemelerinin paydasıdır. İki baskın kökü $\pm\rho$ aynı katlılıktadır ve teorem uygulanmaz. $c \rho^{-n}$ ve $c' (-\rho)^{-n}$ terimleri tek $n$ için birbirini götürür, çift $n$ için toplanır. Genel olarak birkaç baskın tekillik periyodik çarpanlar verir ve doğru araç, $A(x) = B(x^2)$ yazmak ya da hepsinin katkılarını toplamaktır.

## Meromorf fonksiyonlar

Bir fonksiyon bir disk üzerinde, $f$ analitik ve $f(\zeta) \ne 0$ olmak üzere $f(z)/(z - \zeta)^m$ biçiminde olduğu ayrık noktalar dışında analitikse, bu disk üzerinde [meromorf]{.idx} bir fonksiyondur. Böyle bir nokta $m$ mertebeli bir kutuptur. Analitik fonksiyonların oranları meromorftur ve kutupları paydanın sıfırlarındadır. Sıradaki teorem tek bir basit kutbu ele alır. İspat, yarıçapla ilgili Bağlantı kısmında verilen iki olguyu kullanır.

::: theorem thm:acf-meromorphic (Tek bir basit kutup) {lean="none: needs Cauchy estimates for the remainder; long"}
$A(z)$, $\lvert z \rvert < R'$ diskinde, $0 < \lvert \rho \rvert < R'$ olan tek bir $\rho$ noktası dışında analitik olsun ve $z \to \rho$ iken $(1 - z/\rho) A(z)$ ifadesi bir $c \ne 0$ sayısına yakınsasın. O zaman $\lvert \rho \rvert < r < R'$ olan her $r$ için şu eşitlik geçerlidir:
$$ a_n = c \, \rho^{-n} + O(r^{-n}) . $$ {#eq:acf-meromorphic}
:::

::: proof
$B(z) = A(z) - c/(1 - z/\rho)$ fonksiyonu, belki $\rho$ dışında, $\lvert z \rvert < R'$ diskinde analitiktir. $\rho$ yakınında $B(z) = \bigl((1 - z/\rho) A(z) - c\bigr) / (1 - z/\rho)$ olur ve pay analitiktir ve $\rho$'da 0'dır. 2. olgu gereğince pay, $\rho$ yakınında sabit terimi olmayan, $z - \rho$ cinsinden bir kuvvet serisidir. Dolayısıyla bölüm de $z - \rho$ cinsinden bir kuvvet serisidir ve $B$, $\rho$ noktasında analitik bir fonksiyona genişletilebilir. Yarıçapla ilgili Bağlantı kısmındaki 2. olgu gereğince $B$'nin serisinin yarıçapı en az $R'$ olur. Bu nedenle katsayılarının büyüme hızı, @thm:acf-growth-radius gereğince en çok $1/R'$ olur ve her $r < R'$ için $O(r^{-n})$ olurlar. $c/(1 - z/\rho)$ ifadesinin katsayıları $c \rho^{-n}$ olur.
:::

Hata terimi, ana terimden üstel olarak daha küçüktür. Sıradaki kutup $R'$ değerini ve onunla birlikte hatanın büyüklüğünü belirler. Teorem, yol üzerindeki birkaç kutba da genelleşir: $m$ mertebeli her kutup @eq:acf-rational gibi bir terim ekler ve hata bir sonraki tekillikten gelir.

::: proposition prop:acf-surjections (Sıralı küme bölüntüleri) {lean="none: rests on thm:acf-meromorphic"}
$r < \lvert \log 2 + 2\pi i \rvert \approx 6.3213$ olan her $r$ için, $[n]$ kümesinin sıralı küme bölüntülerinin sayısı olan $a_n$ değerleri şu eşitliği sağlar:
$$ \frac{a_n}{n!} = \frac{1}{2 (\log 2)^{n+1}} + O(r^{-n}) $$
Yani $a_n \sim n! / \bigl( 2 (\log 2)^{n+1} \bigr)$ olur.
:::

::: proof
@eq:lbl-fubini gereğince $\sum a_n z^n / n! = 1/(2 - e^z)$ olur. $e^z$ fonksiyonu her yerde analitiktir, bu yüzden $A$, $e^z = 2$ olan noktalar dışında analitiktir. Bu noktalar, $k$ tam sayıları için $z_k = \log 2 + 2 \pi i k$ değerleridir. En yakını $z_0 = \log 2 \approx 0.6931$ noktasıdır, sonrakiler $z_{\pm 1}$ noktalarıdır ve uzaklıkları $R' = \sqrt{(\log 2)^2 + 4\pi^2} \approx 6.3213$ olur. $\log 2$ yakınında $2 - e^z = 2 - 2 e^{z - \log 2} = -2(z - \log 2) + O\bigl((z - \log 2)^2\bigr)$ olur, dolayısıyla şu geçerlidir:
$$ (1 - z/\log 2) A(z) = \frac{-(z - \log 2)/\log 2}{2 - e^z} \to \frac{1}{2 \log 2} . $$
$c = 1/(2 \log 2)$ ile @thm:acf-meromorphic formülü verir.
:::

@fig:acf-surjections içindeki resim formülün ne kadar iyi olduğunu gösterir. Göreli hatası her adımda yaklaşık $\log 2 / 6.32 \approx 0.11$ ile çarpılarak küçülür, tıpkı sıradaki kutupların öngördüğü gibi. $n = 10$ için formülün göreli hatası $5 \cdot 10^{-11}$ kadardır ve formül yuvarlandığında $n \le 16$ olan her $n$ için kesin $a_n$ değerini verir.

::: figure fig:acf-surjections {fig=d2-acf-surjections width=0.9}
$n!/\bigl(2 (\log 2)^{n+1}\bigr)$ ifadesinin, $[n]$ kümesinin sıralı küme bölüntülerinin sayısına yaklaşım olarak göreli hatası; logaritmik ölçekte, $n$ 1'den 20'ye kadar. Noktalar, eğimi yaklaşık $\log_{10} 0.1097 \approx -0.96$ olan ve renkli çizilen bir doğru üzerinde yer alır. $\log 2 \pm 2 \pi i$ kutup çifti bunu öngörür. Hatanın işareti, bu iki karmaşık kutbun katkıları döndükçe, yaklaşık $4.3$ periyotlu $+, +, -, -$ örüntüsünü izler.
:::

::: proposition prop:acf-derangements (Düzensiz sıralamalar) {lean="none: this library has only the limit, not the error term and the nearest integer"}
$[n]$ kümesinin [[derangement|düzensiz sıralamalarının]] sayısı olan $D_n$ değerleri, $r > 1$ olan her $r$ için $D_n / n! = e^{-1} + O(r^{-n})$ eşitliğini sağlar ve $n \ge 1$ için $D_n$, $n!/e$ değerine en yakın tam sayıdır.
:::

::: proof
@cor:lbl-derangements-egf gereğince $\sum D_n z^n/n! = e^{-z}/(1 - z)$ olur. Bu fonksiyon $z = 1$ dışında analitiktir ve orada $(1 - z) A(z) \to e^{-1}$ olur. @thm:acf-meromorphic her $R' > 1$ ile uygulanır. İkinci iddia için $D_n/n! = \sum_{k=0}^{n} (-1)^k / k!$ olduğundan $\lvert D_n - n!/e \rvert = n! \, \bigl\lvert \sum_{k > n} (-1)^k / k! \bigr\rvert < n!/(n + 1)! = 1/(n + 1)$ olur, çünkü işaretler almaşıktır ve terimler azalır. $n \ge 1$ için bu en çok $\tfrac12$'dir.
:::

Bu örnekler bölümün ikinci ilkesini gösterir. Baskın tekilliğin yeri @eq:acf-shape içindeki $K$ değerini verir, doğası ise $n^\beta$ çarpanını verir: basit bir kutup $n^0$, $m$ mertebeli bir kutup $n^{m-1}$ verir. @sec:acf-singularity, bir karekökün $n^{-3/2}$ verdiğini gösterir. $e^z$ gibi hiç tekilliğin olmadığı durumlarda, sonraki iki kısım onun yerine bir eyer noktası koyar.

::: check chk:acf-poles
1. $1/\bigl((1 - x)^2 (1 - 2x)\bigr)$ ve $1/(1 - 2x)^2$ ifadelerinin katsayılarının asimptotik biçimini bulun.
2. $[n]$ kümesinin $[2]$ kümesi üzerine örten fonksiyonlarının sayısı $2^n - 2$'dir. @thm:acf-rational-asymptotics içindeki hangi parça $2^n$ değerini, hangisi $-2$ değerini verir?
3. $1/(1 - x^3)$ ve $1/\bigl((1 - x^3)(1 - 2x)\bigr)$ ifadelerinin baskın tekilliklerini bulun.
:::
