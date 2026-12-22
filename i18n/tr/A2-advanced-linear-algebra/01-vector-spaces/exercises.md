---
title: Alıştırmalar
source: content/A2-advanced-linear-algebra/01-vector-spaces/exercises.md
source_hash: "7ff128cb"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:fld-arithmetic {level=1}
1. $\mathbb{F}_5$ içinde $3 + 4$, $3 \cdot 4$, $3 - 4$ ve $2^{-1}$ değerlerini hesaplayın ve $3x + 4 = 1$ denklemini çözün.
2. $\mathbb{F}_7$ içinde $1, \dots, 6$ elemanlarının terslerini yazın.
3. $\mathbb{F}_7$ içinde $2^6$ ve $3^6$ değerlerini hesaplayın.
:::

::: exercise exr:fld-solve-f5 {level=1}
1. $x + y + z = 0$, $x + 2y + 3z = 1$, $x + 3y + 4z = 2$ sistemini $\mathbb{F}_5$ üzerinde çözün.
2. $x + y + z = 1$, $x + 2y = 0$ sisteminin $\mathbb{F}_3$ üzerindeki bütün çözümlerini bulun. Kaç çözüm vardır?
3. $2x + 3y = 1$, $4x + y = 3$ sistemini $\mathbb{Q}$ üzerinde, $\mathbb{F}_5$ üzerinde ve $\mathbb{F}_7$ üzerinde çözün.
:::

::: exercise exr:fld-plane-design {level=1}
$q$, sonlu bir $F$ cisminin eleman sayısı olsun ve $F^2$ düzlemini ele alın.

1. Her doğrunun $q$ noktası olduğunu gösterin.
2. Her noktadan $q + 1$ doğru geçtiğini gösterin.
3. Her nokta çifti tek bir doğru üzerindedir. Bu sayımı $q = 3$ için kontrol edin: nokta çiftlerinin sayısı, doğru sayısı ile her doğru üzerindeki çift sayısının çarpımına eşittir.
:::

::: exercise exr:fld-euclid-inverses {level=2}
1. 101 modülünde 17'nin tersini bulmak için @alg:fld-inverse-mod-p algoritmasını elle uygulayın. Her adımda kalanları ve $s$ katsayılarını yazın.
2. $\mathbb{F}_{31}$ içinde 7'nin tersini bulun.
3. @alg:fld-inverse-mod-p algoritmasının döngüsünün her adımda $r_i \equiv s_i a \pmod n$ bağıntısını koruduğunu gösterin.
:::

::: exercise exr:fld-dim-hom {level=2}
1. $\dim \operatorname{Hom}(\mathbb{R}^2, \mathcal{P}_3)$ ve $\dim \operatorname{End}(\mathbb{R}^{2 \times 2})$ değerlerini bulun.
2. $\mathbb{F}_2^2$ uzayından $\mathbb{F}_2^3$ uzayına kaç doğrusal dönüşüm vardır?
3. $\mathbb{F}_2^2$ üzerindeki 16 operatörden kaçı tersinirdir? Genel olarak $\mathbb{F}_q^2$ üzerindeki tersinir operatörlerin sayısını bulun.
:::

::: exercise exr:fld-q-sqrt2-field {level=2}
1. $\mathbb{Q}(\sqrt{2})$ içinde $3 + \sqrt{2}$ sayısının tersini bulun.
2. $1$, $\sqrt{2}$ listesinin $\mathbb{Q}$ üzerinde $\mathbb{Q}(\sqrt{2})$ için bir taban olduğunu gösterin.
3. $c = \sqrt[3]{2}$ olsun. $a$, $b$ rasyonel olmak üzere $a + bc$ sayıları kümesinin çarpma altında kapalı olmadığını gösterin: $c^2$ sayısının bu biçimde olmadığını ispatlayın. $c$ sayısının irrasyonel olduğunu kullanabilirsiniz.
:::

::: exercise exr:fld-rank-mod-p {level=2}
$A = \begin{bmatrix} 1 & 2 & 3 \\ 4 & 5 & 6 \\ 7 & 8 & 10 \end{bmatrix}$ olsun.

1. $\det A$ değerini ve $A$ matrisinin $\mathbb{Q}$ üzerindeki rankını bulun.
2. Hangi $p$ asal sayıları için $A$ matrisinin $\mathbb{F}_p$ üzerindeki rankı daha küçüktür? Bu rankı bulun.
3. Bir tam sayı matrisinin $\mathbb{F}_p$ üzerindeki rankının, $\mathbb{Q}$ üzerindeki rankından neden hiçbir zaman büyük olmadığını açıklayın.
:::

::: exercise exr:fld-gaussian-binomial {level=3}
@eq:fld-gaussian-binomial sayısını $\binom{n}{k}_q$ ile gösterin.

1. Formülden $\binom{n}{k}_q = \binom{n}{n - k}_q$ olduğunu gösterin.
2. $H$, $\mathbb{F}_q^n$ uzayının $x_n = 0$ ile verilen alt uzayı olsun. $k$ boyutlu $W$ alt uzaylarını $W \subseteq H$ olup olmamasına göre sayın ve $\binom{n}{k}_q = \binom{n - 1}{k}_q + q^{n - k}\binom{n - 1}{k - 1}_q$ olduğunu ispatlayın.
3. $\mathbb{F}_2^3$ uzayının, bütün boyutlardaki alt uzaylarının toplam sayısını bulun.
:::

::: exercise exr:fld-r-over-q {level=3}
1. $1$, $\sqrt{2}$, $\sqrt{3}$ sayılarının $\mathbb{Q}$ üzerinde bağımsız olduğunu gösterin.
2. $\ln 2$ ve $\ln 3$ sayılarının $\mathbb{Q}$ üzerinde bağımsız olduğunu gösterin.
3. $p$ asal olmak üzere $\ln p$ sayılarının $\mathbb{Q}$ üzerinde bir bağımsız aile oluşturduğunu gösterin ve $\mathbb{R}$ uzayının $\mathbb{Q}$ üzerinde sonsuz boyutlu olduğu sonucunu bir kez daha çıkarın.
:::

::: exercise exr:fld-four-elements {level=3}
$\mathbb{F}_4 = \{0, 1, a, a + 1\}$ olsun. Elemanlar $1$, $a$ tabanıyla $\mathbb{F}_2$ üzerinde vektörler gibi toplanır; olağan kurallarla ve $a^2 = a + 1$ ile çarpılır.

1. Çarpım tablosunu yazın ve sıfırdan farklı her elemanın tersini bulun.
2. $\mathbb{Z}/4\mathbb{Z}$'nin de 4 elemanı olduğu hâlde neden bir cisim olmadığını açıklayın.
3. Kule yasasını kullanarak 8 elemanlı bir cismin 4 elemanlı bir cisim içermediğini ve 16 elemanlı bir cismin 8 elemanlı bir cisim içermediğini gösterin.
:::

::: exercise exr:fld-complements {level=3}
1. $U$, $V$ uzayının bir alt uzayı olsun. @thm:fld-basis-exists teoremini kullanarak $U$ alt uzayının, $V = U \oplus W$ olacak biçimde bir $W$ tümleyeni olduğunu ispatlayın.
2. $\mathbb{R}^2$ içinde orijinden geçen bir doğrunun sonsuz sayıda tümleyeni olduğunu gösterin.
3. $\mathbb{F}_2^2$ içinde orijinden geçen bir doğrunun kaç tümleyeni vardır? $\mathbb{F}_q^2$ içinde kaç tümleyeni vardır?
:::

::: exercise exr:fld-hamel-cauchy {level=4 source=hamel1905}
Her $x$, $y$ için $f(x + y) = f(x) + f(y)$ ise $f \colon \mathbb{R} \to \mathbb{R}$ fonksiyonuna toplamsal denir.

1. Toplamsal bir $f$ için her rasyonel $q$ sayısında $f(qx) = qf(x)$ olduğunu, yani $f$ fonksiyonunun $\mathbb{Q}$-doğrusal olduğunu gösterin.
2. Sürekli olan toplamsal bir $f$ fonksiyonunun, $c = f(1)$ olmak üzere $f(x) = cx$ olduğunu gösterin.
3. $(h_i)_{i \in I}$, $h_1 = 1$ olan bir Hamel tabanı olsun ve $f$, $f(h_1) = 1$ ve $i \neq 1$ için $f(h_i) = 0$ olan $\mathbb{Q}$-doğrusal dönüşüm olsun. $f$ fonksiyonunun toplamsal olduğunu ve sürekli olmadığını gösterin.
4. Bir noktada sürekli olan toplamsal bir fonksiyonun her yerde sürekli olduğunu gösterin. Buradan madde 3'teki $f$ fonksiyonunun hiçbir noktada sürekli olmadığı sonucunu çıkarın.
:::

::: exercise exr:fld-dehn {level=4 source=aigner2018}
Hilbert'in üçüncü problemi, düzgün bir dörtyüzlünün sonlu sayıda çokyüzlü parçaya kesilip bu parçaların aynı hacimli bir küp oluşturacak biçimde birleştirilip birleştirilemeyeceğini sorar. Max Dehn 1900'de cevabın hayır olduğunu ispatladı. İki olguyu verilmiş kabul edin. Birincisi, düzgün dörtyüzlünün $\theta = \arccos(1/3)$ iki yüzlü açısı, $\pi$'nin rasyonel bir katı değildir. İkincisi, $f \colon \mathbb{R} \to \mathbb{Q}$, $f(\pi) = 0$ olan bir $\mathbb{Q}$-doğrusal dönüşüm olsun ve $D_f(P) = \sum_e \ell(e) f(\theta_e)$ olsun; toplam, $P$ çokyüzlüsünün $\ell(e)$ uzunluklu ve $\theta_e$ iki yüzlü açılı $e$ ayrıtları üzerinden alınır. O zaman aynı parçalara kesilen iki çokyüzlü için $D_f$ aynıdır [@aigner2018, Bölüm 10].

1. $\pi$ ve $\theta$ sayılarının $\mathbb{Q}$ üzerinde bağımsız olduğunu gösterin ve @thm:fld-basis-exists ile @thm:fld-free-on-basis teoremlerini kullanarak $f(\pi) = 0$ ve $f(\theta) = 1$ olan bir $\mathbb{Q}$-doğrusal $f$ bulun.
2. Bir küpün $D_f$ değerini bulun.
3. Ayrıtı 1 olan düzgün dörtyüzlünün $D_f$ değerini bulun ve sonucu çıkarın.
:::

::: exercise exr:fld-count-subspaces-f2 {level=2 compute=true}
$n = 1, \dots, 6$ için $\mathbb{F}_2^n$ uzayının her boyuttaki alt uzay sayısını tablo hâlinde yazmak için `examples/A2/field` içindeki `CountSubspaces` ve `GaussianBinomial` fonksiyonlarını kullanın. İkisinin aynı sonucu verdiğini kontrol edin ve her $n$ için $\mathbb{F}_2^n$ uzayının toplam alt uzay sayısını bulun. $k = n/2$ için kaba kuvvet yönteminin süresi $n$ ile nasıl büyür?
:::

::: exercise exr:fld-lean-zmod5 {level=1 lean=true}
Mathlib ile Lean'de `ZMod 5`, $\mathbb{F}_5$ cismidir ve `decide` taktiği, sonlu sayıdaki elemanı hakkındaki bir önermeyi hesaplayarak kontrol eder. `decide` ile şunları ispatlayın: `ZMod 5` içinde $3 \cdot 2 = 1$ ve $3 + 4 = 2$; `ZMod 5` içindeki sıfırdan farklı her elemanın tersi vardır; `ZMod 4` içinde tersi olmayan sıfırdan farklı bir eleman vardır; `ZMod 5` içindeki her $a$ için $a^5 = a$.
:::

::: lean exr:fld-lean-zmod5
:::
