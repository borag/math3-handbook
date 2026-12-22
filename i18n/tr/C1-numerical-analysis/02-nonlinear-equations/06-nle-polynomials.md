---
title: Polinomların kökleri
source: content/C1-numerical-analysis/02-nonlinear-equations/06-nle-polynomials.md
source_hash: "31ce0a8f"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$n$ dereceli bir $p(x) = a_0 + a_1 x + \dots + a_n x^n$ polinomunun $\mathbb{C}$ içinde, katlılıklarıyla sayıldığında $n$ kökü vardır. Newton yöntemi her seferinde bir kök bulur. Her noktada $p$ ve $p'$ değerlerine ihtiyaç duyar ve bulunan kökler çıkarılmalıdır ki bir sonraki çalıştırma yeni bir kök bulsun. Bu kısım ikisini de Bölüm 1'deki Horner algoritmasıyla yapar.

## Horner algoritmasıyla Newton yöntemi

@def:flp-horner içindeki $q_n = a_n$, $q_i = x q_{i + 1} + a_i$ indirgeme bağıntısının $x$'e göre türevini alın. $d_i = q_i'$ koyarsak şunu elde ederiz:
$$ d_n = 0 , \qquad d_i = x \, d_{i + 1} + q_{i + 1} \quad (i = n - 1, \dots, 0) , $$ {#eq:nle-horner-deriv}
ve $d_0 = p'(x)$ olur. Tek bir döngü iki değeri de $4n$ işlemde verir:

```go file=examples/C1/roots/newton.go region=horner-deriv
n := len(a) - 1
p = a[n]
for i := n - 1; i >= 0; i-- {
    dp = float64(dp*x) + p // float64(): no fused multiply-add
    p = float64(p*x) + a[i]
}
return p, dp
```

$p(x) = x^4 - x^3 - 3x^2 + 5x - 2 = (x - 1)^3 (x + 2)$ için $x = 2$ noktasında $p(2) = 4$ ve $p'(2) = 13$ döner. Döngü bir $c$ noktasında çalıştığında $q_1, \dots, q_n$ sayıları, @ex:flp-horner-hand içindeki gibi, $p$'nin $x - c$'ye bölünmesinden çıkan bölüm polinomunun katsayılarıdır.

## Deflasyon

$r$ hesaplanmış bir kök olsun. Deflasyon, $p$'yi $x - r$'ye böler ve $b_0 + b_1 x + \dots + b_{n - 1} x^{n - 1}$ bölüm polinomuyla devam eder. Bunu iki indirgeme bağıntısı hesaplar:
$$ \text{ileri: } b_{n - 1} = a_n , \; b_{i - 1} = a_i + r b_i ; \qquad \text{geri: } b_0 = -\frac{a_0}{r} , \; b_i = \frac{b_{i - 1} - a_i}{r} . $$ {#eq:nle-deflate}
$r$ bir kökse ikisi de kesindir, değilse birbirinden farklıdırlar. İleri deflasyon $a_0 + r b_0$ kalanını atar, geri deflasyon ise baş katsayıyı atar. Yukarıdaki $p$ ve $r = 1$ için ikisi de $x^3 - 3x + 2$ verir.

Sıra önemlidir. Kökleri $2^{-1}, \dots, 2^{-14}$ olan polinomu alın, her kökü deflasyonla küçülmüş polinom üzerinde Newton yöntemiyle bulun ve ileri deflasyon uygulayın. Go örneği, bulunan ilk sekiz kökün bağıl hatalarını yazdırır: ilk satırda önce küçük kökler, ikinci satırda önce büyük kökler bulunur:

```text
[3e-16 3e-16 9e-16 1e-15 2e-15 3e-15 4e-15 3e-15]
[0e+00 1e-16 1e-12 4e-09 4e-06 2e-03 2e-01 2e+00]
```

Önce büyük kökler bulunduğunda, @fig:nle-deflation içindeki resimde görüldüğü gibi, her kök bir öncekinden yaklaşık üç basamak daha fazla kaybeder. Bir Go testi de büyük köklerle başlayan geri deflasyonun kararlı olduğunu kontrol eder. G. Peters ve J. Wilkinson'ın kuralı şudur: ya artan büyüklük sırasıyla ileri deflasyon ya da azalan büyüklük sırasıyla geri deflasyon yapın [@peterswilkinson1971]. Pozitif gerçek köklü bir polinomda, $x_0 = 0$ noktasından başlayan Newton yöntemi en küçük köke yakınsar. Bu yüzden ileri deflasyon için kararlı sırayı verir.

::: figure fig:nle-deflation {fig=c1-nle-deflation width=0.85}
14\. dereceden bir polinomun $2^{-k}$ köklerinin, ileri deflasyonla birer birer bulunmasındaki bağıl hataları. Önce küçük kökler (düz çizgi): her hata $10^{-14}$'ün altındadır. Önce büyük kökler (kesik çizgi): $k = 3$ için $1.4 \cdot 10^{-12}$, $k = 6$ için $2.5 \cdot 10^{-3}$, $k = 7$'den itibaren $0.1$'in üzerinde.
:::

Deflasyonla küçülmüş bir polinomun her kökü, orijinal $p$ üzerinde birkaç Newton adımıyla iyileştirilmelidir. Bu, deflasyonun eklediği hatanın çoğunu giderir.

## Bir kökün koşullanması

@eq:flp-root-shift gereğince, bir $\Delta a_k$ değişimi basit bir $r$ kökünü yaklaşık $-\Delta a_k \, r^k / p'(r)$ kadar kaydırır. $p'(r)$ değeri küçük olan bir kök kötü koşulludur ve çift katlı kök uç durumdur: $(x - 1)^2 - \varepsilon$ polinomunun kökleri $1 \pm \sqrt{\varepsilon}$'dur, bu yüzden $a_0$'daki $10^{-16}$'lık bir değişim onları $10^{-8}$ kaydırır. Hiçbir yöntem koşullanmanın izin verdiğinden daha iyisini yapamaz. @fig:nle-multiple-root içindeki hataların $u^{1/3}$ civarında durmasının nedeni budur.

## Özdeğer olarak kökler

$p(x) = x^n + a_{n - 1} x^{n - 1} + \dots + a_0$ polinomunun kökleri, köşegenin altında birler, son sütununda $-a_0, \dots, -a_{n - 1}$ elemanları ve başka her yerde sıfırlar bulunan [[companion-matrix|eşlik matrisinin]] özdeğerleridir. Bölüm 9, bir matrisin bütün özdeğerlerini QR algoritmasıyla bir arada hesaplar. Pek çok kütüphane bir polinomun bütün köklerini bu yolla bulur. Bu yol $O(n^3)$ işlem tutar, deflasyonlu Newton yöntemi ise $O(n^2)$. Ama başlangıç noktası gerektirmez ve karmaşık kökleri de bulur.

Bir karşı örnek: gerçek bir başlangıç noktasıyla Newton yöntemi karmaşık bir kök bulamaz. $x^2 + 1$ için her gerçek başlangıç gerçek noktalar verir. Bu noktalar dolaşır ve hiç yakınsamaz.

::: pitfall pit:nle-polish
Deflasyonla küçülmüş polinomların köklerini olduğu gibi bırakmayın. Her birini orijinal polinom üzerinde Newton yöntemiyle iyileştirin, yoksa ilk köklerin hataları sonrakilere geçer.
:::

::: check chk:nle-polynomials
1. $p(x) = x^3 - 2x - 5$ için @eq:nle-horner-deriv ile $p(1)$ ve $p'(1)$ değerlerini hesaplayın.
2. $x^3 - 6x^2 + 11x - 6$ polinomunu $1$ köküyle ileri ve geri deflasyonla küçültün.
3. $x^2 - 3x + 2$ polinomunun eşlik matrisini yazın ve özdeğerlerinin 1 ve 2 olduğunu kontrol edin.
:::
