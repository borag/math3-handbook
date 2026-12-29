---
title: Alıştırmalar
source: content/N24-integral-equations/11-index-theorems/exercises.md
source_hash: "9fe06258"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:gkrn-cubic {level=1}
$a(z) = z^3 - 8z$ olsun. $T(a)$'nın $H^2$ üzerinde bir Fredholm operatörü olduğunu gösterin ve indeksini $a$'nın sıfırlarından bulun.
:::

::: exercise exr:gkrn-null-vector {level=1}
$a(z) = \frac1z - \frac12$ olsun.

1. $T(a) f = 0$'ı $f_0, f_1, \dots$ katsayıları için bir denklem olarak yazın ve $H^2$'deki bütün sıfır uzayı vektörlerini bulun.
2. $T(a)$ örten midir?
:::

::: exercise exr:gkrn-shift-spectrum {level=1}
1. Sağa kaydırma $T(z)$'nin spektrumunu bulun. Hangi noktaları $T(z)$'nin özdeğeridir ve hangi sayılar eşlenik operatörün özdeğeridir?
2. Hangi $\lambda$ için $T(z) - \lambda$ bir Fredholm operatörüdür ve indeksi nedir?
:::

::: exercise exr:gkrn-real-symbol {level=1}
$a \in C(\mathbb{T})$ gerçek değerli olsun. $T(a)$'nın ancak ve ancak tersinirse bir Fredholm operatörü olduğunu ve bunun ancak ve ancak $a$'nın sıfırı yoksa gerçekleştiğini gösterin.
:::

::: exercise exr:gkrn-two-inverses {level=2}
$A$, $B_1$ ve $B_2$, bir Banach uzayı üzerinde, $I - B_1 A$ ve $I - A B_2$ kompakt olan sınırlı operatörler olsun.

1. $B_1 - B_2$'nin kompakt olduğunu gösterin.
2. $I - A B_1$ ve $I - B_2 A$'nın da kompakt olduğunu gösterin.
3. $B_1 A = I$ ve $A B_2 = I$ olsun. 1\. maddenin ispatından ne elde edersiniz?
:::

::: exercise exr:gkrn-polynomial {level=2}
$p \ne 0$, $\mathbb{T}$ üzerinde sıfırı olmayan bir polinom olsun. $w_1, \dots, w_m$, her biri katlılığı kadar yazılmış olarak, açık birim diskteki sıfırları olsun.

1. Gohberg ve Krein teoremini kullanmadan $T(p)$'nin indeksinin $-m$ olduğunu gösterin. $p$'yi çarpanlara ayırın ve bir çarpımın indeksini kullanın.
2. Hangi $g \in H^2$'ler $T(p)$'nin görüntüsündedir?
:::

::: exercise exr:gkrn-winding {level=2}
$a(z) = z + 2z^{-1}$ olsun.

1. $a(e^{it}) = e^{it} + 2e^{-it}$ eğrisinin 0 çevresindeki dolanım sayısını çizim yapmadan bulun.
2. $T(a)$'nın indeksini ve bütün sıfır uzayı vektörlerini bulun.
3. $a(z) = 2z + z^{-1}$ için cevap nasıl değişir?
:::

::: exercise exr:gkrn-compact-change {level=2}
$a \in C(\mathbb{T})$ olsun.

1. $T(1) + K$'nin indeksi 0 olup tersinir olmayacağı biçimde kompakt bir $K$ operatörü bulun.
2. $T(a)$ tersinir olsun. $T(a) + K$'nin tersinir olmadığı, rankı 1 olan bir $K$ operatörü bulun.
3. Demek ki Coburn lemması $T(a) + K$ için yanlıştır. İspatının hangi adımı geçersiz olur?
:::

::: exercise exr:gkrn-essential {level=2}
$a \in C(\mathbb{T})$ olsun ve $K$, $H^2$ üzerinde kompakt bir operatör olsun.

1. $T(a) + K$'nin esas spektrumunu bulun.
2. $T(a)$'nın spektrumunun hangi noktalarını, kompakt bir operatör ekleyerek spektrumdan çıkarabiliriz? $\operatorname{wind}(a - \lambda) = 1$ olan bir noktanın durumuyla karşılaştırın.
:::

::: exercise exr:gkrn-direct-sum {level=2}
$A_1 \in B(H_1)$ ve $A_2 \in B(H_2)$ olsun ve $H_1 \oplus H_2$ üzerinde $A(x_1, x_2) = (A_1 x_1, A_2 x_2)$ olsun. $A$'nın, ancak ve ancak $A_1$ ve $A_2$ birer Fredholm operatörüyse bir Fredholm operatörü olduğunu ve operatörlerin indekslerinin toplandığını gösterin.
:::

::: exercise exr:gkrn-trace-shift {level=2}
$A = T(z)$ ve $B = T(z^{-1})$ olsun ve $E_{jk}$, matrisinin 0'dan farklı tek elemanı $j$ numaralı satır ve $k$ numaralı sütundaki 1 olan operatör olsun.

1. @eq:gkrn-trace-formula içindeki iki izi ve farklarını hesaplayın.
2. Aynı sayıları $B$ yerine $B + E_{01}$ için hesaplayın.
3. $F$'nin rankı sonlu olsun. $B$'nin yerini $B + F$ alırsa iki iz nasıl değişir?
:::

::: exercise exr:gkrn-rational {level=2}
$\sigma$, $\mathbb{R}$ üzerinde sıfırı ve kutbu olmayan rasyonel bir fonksiyon olsun ve $\sigma(\infty)$ sonlu ve 0'dan farklı olsun.

1. $W_\sigma$'nın $L^2(0, \infty)$ üzerindeki indeksinin, katlılıklarıyla, $\sigma$'nın üst yarı düzlemdeki kutuplarının sayısı eksi oradaki sıfırlarının sayısı olduğunu gösterin.
2. $\sigma(\omega) = \frac{(\omega - 2i)(\omega - 3i)}{(\omega + i)^2}$ için ve $\sigma(\omega) = \frac{\omega^2 + 4}{\omega^2 + 1}$ için operatörün indeksini bulun.
:::

::: exercise exr:gkrn-scalar-plus-compact {level=3}
1. $a \in L^\infty(\mathbb{T})$ olsun ve $\lambda \in \mathbb{C}$ ve kompakt bir $K$ operatörüyle $T(a) = \lambda I + K$ olsun. Hemen hemen her yerde $a = \lambda$ ve $K = 0$ olduğunu gösterin.
2. $a \in C(\mathbb{T})$ sabit olmasın. Her kompakt $K$ operatörü için $T(a) + K$'nin spektrumunun sayılamaz bir küme olduğunu gösterin. Kompakt bir operatörün spektrumuyla karşılaştırın.
:::

::: exercise exr:gkrn-only-b {level=3}
$\Gamma = \mathbb{T}$, $a = 0$ ve $b(t) = t$ olsun; böylece $L^2(\mathbb{T})$ üzerinde $(A\varphi)(t) = t \, (S\varphi)(t)$ olur.

1. $A$'nın indeksini Noether teoreminden bulun. $A$'nın tersini bulun.
2. $A' \varphi = S(t\varphi)$ olsun. $A - A'$'yi $t^k$, $k \in \mathbb{Z}$, kuvvetleri üzerinde hesaplayın. $A - A'$'nin rankı nedir?
:::

::: exercise exr:gkrn-touching {level=3}
$\Gamma = \mathbb{T}$, $a, b \in C(\mathbb{T})$ olsun ve bir $\tau \in \mathbb{T}$ noktasında $a(\tau)^2 = b(\tau)^2$ olsun. Bu alıştırma, kaydırılmış test fonksiyonları olmadan, $A = aI + bS$'nin $L^2(\mathbb{T})$ üzerinde bir Fredholm operatörü olmadığını gösterir.

1. $g_n(z) = \big( \frac{1 + \overline{\tau} z}{2} \big)^n$ ve $f_n = g_n / \lVert g_n \rVert_2$ olsun. Her $\delta > 0$ için $\int_{|z - \tau| \ge \delta} |f_n|^2 \, dm \to 0$ olduğunu ve $f_n$'nin 0'a zayıf yakınsadığını gösterin.
2. $a(\tau) + b(\tau) = 0$ olsun. $\lVert A f_n \rVert_2 \to 0$ olduğunu ve $A$'nın bir Fredholm operatörü olmadığını gösterin.
3. $a(\tau) - b(\tau) = 0$ durumunu $h_n = z^{-1} \, \overline{f_n}$ ile ele alın.
:::

::: exercise exr:gkrn-triangular {level=3}
$a$, boyutu $N$ olan, üst üçgen matris değerli bir sembol olsun ve $a_{11}, \dots, a_{NN}$ köşegen elemanlarının $\mathbb{T}$ üzerinde sıfırı olmasın. @thm:gkrn-matrix teoremini kullanmadan, $T(a)$'nın $H^2_N$ üzerinde bir Fredholm operatörü olduğunu ve şunu gösterin:
$$ \operatorname{ind} T(a) = -\sum_{j=1}^N \operatorname{wind} a_{jj} . $$
:::

::: exercise exr:gkrn-finite-section {level=4}
$a \in C(\mathbb{T})$'nin $\mathbb{T}$ üzerinde sıfırı olmasın ve $\operatorname{wind} a = 0$ olsun. $P_n$, $H^2$'nin $1, z, \dots, z^{n-1}$'in gerdiği uzay üzerine izdüşümü ve $Q_n = I - P_n$ olsun. $T_n(a)$ matrisi, $P_n$'nin görüntüsü üzerindeki $P_n T(a) P_n$ operatörüdür. Bu alıştırma, bütün $n \ge n_0$'lar için $T_n(a)$ tersinir ve $\lVert T_n(a)^{-1} \rVert \le M$ olacak biçimde $n_0$ ve $M$ sayılarının var olduğunu gösterir.

1. $c = \frac1a$ ve $R = T(c)$ olsun. $R$'nin tersinir olduğunu ve $B = R^{-1}$ ile kompakt bir $K$ operatörü için $T(a) = B + K$ olduğunu gösterin.
2. $Q_n R Q_n = T(z)^n \, R \, T(z^{-1})^n$ olduğunu gösterin. Bu operatörün $Q_n$'nin görüntüsü üzerinde tersinir olduğu ve tersinin normunun en çok $\lVert B \rVert$ olduğu sonucunu çıkarın.
3. $y$, $P_n$'nin görüntüsünde olsun. $x = R(y + w)$, $P_n$'nin görüntüsünde olacak biçimde $Q_n$'nin görüntüsünde bir $w$ bulun. Bundan, $P_n B P_n$'nin $P_n$'nin görüntüsü üzerinde *her* $n$ için tersinir olduğu ve $D_n$ tersinin $\lVert D_n \rVert \le \lVert R \rVert + \lVert R \rVert^2 \lVert B \rVert$'yi sağladığı sonucunu çıkarın.
4. Her $f \in H^2$ için $D_n P_n f \to R f$ olduğunu ve $\lVert (D_n P_n - R) K \rVert \to 0$ olduğunu gösterin.
5. $T_n(a)$ hakkındaki iddiayı ispatlayın.
6. Her $g \in H^2$ için $T_n(a)^{-1} P_n g \to T(a)^{-1} g$ olduğunu gösterin.
:::

::: exercise exr:gkrn-counts {level=2 compute=true}
Eğrisinin, dolanım sayısı pozitif olan bir bölgesi ve negatif olan bir bölgesi bulunan bir $a$ Laurent polinomu seçin. $a(z) = z^2 + \frac{3}{2z}$ bir örnektir.

1. Eğriyi çizin ya da `examples/N24/index` paketinin `Picture` fonksiyonuyla yazdırın. Gördüğünüz her bölgede bir $\lambda$ seçin. Her $\lambda$ için, @ex:gkrn-opening örneğindeki gibi, $a - \lambda$'nın dolanım sayısını ve $T(a) - \lambda$'nın ve eşlenik operatörün bağımsız sıfır uzayı vektörlerinin sayılarını hesaplayın.
2. Sayıları, $a - \lambda$'nın birim diskteki sıfırlarıyla ve paydadaki $z$ kuvvetiyle kontrol edin.
3. İki kat sütun alırsanız cevabınız değişir mi? Bir değişikliği $a - \lambda$'nın sıfırlarıyla açıklayın.
4. Eğri üzerinde bir $\lambda$ alın. `Nullity`'nin döndürdüğü sayı, sütunların $n$ sayısına ve $\varepsilon$ toleransına nasıl bağlıdır?
:::

::: exercise exr:gkrn-lean-shift {level=2 lean=true}
$\ell^2(\mathbb{N})$ uzayında $V$ sağa kaydırma ve $W$ sola kaydırma olsun. Lean'de $W V = I$ olduğunu ve $I - V W$'nin rankının 1 olduğunu ispatlayın. $V$'nin, indeksi $-1$ olan bir Fredholm operatörü olduğu sonucunu çıkarın. `ContinuousLinearMap.isFredholm_iff_exists_isQuasiInverse`'i kullanın.
:::

## Konuşalım

1. $a$'yı biraz değiştirirsek ya da kompakt bir operatör eklersek $T(a)$'nın indeksi değişmez. Sıfır uzayının boyutu değişebilir. Bir uygulamadan gelen bir denklem hakkında iki sayıdan hangisini bilmek isterdiniz ve hangisini yuvarlanmış sayılarla hesaplayabilirsiniz?
2. Bu bölümdeki üç ispat bir indeks bulur: basit bir operatöre giden bir yolla, bir izle ve sıfır uzayı vektörlerini bir programla sayarak. Her birinin sembol hakkında ne bilmesi gerekir ve her biri indeksten başka ne verir?
3. Bir iş arkadaşınız $n = 100, 200, 400$ için $T_n(a)$ matrislerinin özdeğerlerini hesaplıyor. Özdeğerler bir doğru parçası üzerinde ve doğru parçası artık değişmiyor. Arkadaşınız şöyle diyor: “Demek ki operatörün spektrumu bu doğru parçasıdır.” Ne cevap verirsiniz ve hangi ikinci hesabı önerirsiniz?
