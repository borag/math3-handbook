---
title: Alıştırmalar
source: content/S18-exponentials-and-logarithms/10-half-lives/exercises.md
source_hash: "61637aa2"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:hlf-compute {level=1}
Her modelin ikiye katlanma süresini ya da yarı ömrünü bulun. Burada $t$ saat cinsindendir.

1. $Q(t) = 4 \cdot 1.2^t$
2. $Q(t) = 1.07^t$
3. $Q(t) = 2 \cdot 3^t$
4. $Q(t) = 900 \cdot 0.95^t$
5. $Q(t) = 100 \cdot 0.5^{t/3}$
6. $Q(t) = 20\,e^{-0.1t}$
:::

::: exercise exr:hlf-table {level=1}
640 g radyoaktif bir maddenin yarı ömrü 3 gündür. 0, 3, 6, 9, 12 ve 15 gün sonraki kütleyi gösteren bir tablo yapın. Kaç gün sonra 1 g'dan az madde kalır?
:::

::: exercise exr:hlf-forms {level=1}
$Q(t) = 5 \cdot 1.26^t$ modelini $a \cdot 2^{t/T}$ biçiminde, $R(t) = 80 \cdot 0.8^t$ modelini de $a \left(\frac12\right)^{t/H}$ biçiminde yazın.
:::

::: exercise exr:hlf-mental {level=1}
70 kuralını kullanarak yıllık $\%1$, $\%3.5$, $\%7$ ve $\%35$ için ikiye katlanma süresini tahmin edin. Değerleri formülle de hesaplayın ve kuralın nerede iyi sonuç verdiğini söyleyin.
:::

::: exercise exr:hlf-carbon-quick {level=1}
Hesap makinesi kullanmadan, karbon-14'ünün $\frac12$, $\frac18$ ve $\frac{1}{16}$ kadarını koruyan örneklerin yaşını bulun. 11 460 yıl sonra karbon-14'ün kaçta kaçı kalır?
:::

::: exercise exr:hlf-caffeine {level=1}
Bölümün açılışını kullanın. Kafeinin yarı ömrü 5 saattir.

1. İlk fincandan 1 mg ne zaman kalır?
2. Saat 13:00'te 100 mg'lık ikinci bir fincan içiyorsunuz. Saat 23:00'te vücudunuzda ne kadar kafein vardır?
:::

::: exercise exr:hlf-two-doses {level=2}
Bir hastanın kanında bir ilaçtan, dozdan 1 saat sonra 120 mg, 4 saat sonra 45 mg vardır. Azalmanın üstel olduğunu varsayın. Yarı ömrü ve 0 anındaki doz miktarını bulun.
:::

::: exercise exr:hlf-factor-k {level=2}
$T$, bir modelin ikiye katlanma süresi olsun. $k > 1$ çarpanı kadar büyümek için gereken sürenin $T \log_2 k$ olduğunu ispatlayın. Yıllık $\%6$ için üç katına çıkma süresini bulun.
:::

::: exercise exr:hlf-transistors {level=2}
1971'deki ilk mikroişlemcide yaklaşık 2300 transistör vardı. 2021'deki büyük bir çipte yaklaşık 57 milyar transistör vardı. Büyümenin üstel olduğunu varsayın. İkiye katlanma süresini bulun.
:::

::: exercise exr:hlf-any-interval {level=2}
Bir hasta her $\tau$ saatte bir $D$ dozunda ilaç alıyor. $\tau$ saatte miktar $q = \left(\frac12\right)^{\tau/H}$ kesrine düşer. Burada $H$ yarı ömürdür. $n$. dozdan hemen sonra miktarın $D\,(1 + q + \cdots + q^{n-1}) = D \, \frac{1 - q^n}{1 - q}$ olduğunu ve $\frac{D}{1 - q}$ değerinin altında kaldığını ispatlayın. $D = 100$ mg, $H = 6$ saat ve $\tau = 8$ saat için bu düzeyi bulun.
:::

::: exercise exr:hlf-continuous {level=2}
Bir nüfus $P(t) = P_0 \, e^{0.02t}$ biçiminde büyüyor. Burada $t$ yıl cinsindendir. İkiye katlanma süresinin tam değerini bulun ve $\%2$ için 70 kuralıyla karşılaştırın.
:::

::: exercise exr:hlf-cloth {level=2}
Bir kumaş parçası yeni ketenin karbon-14'ünün $\%92$'sini koruyor. Yaşını bulun. Ölçümde her iki yönde $\%1$ hata varsa gerçek yaş hangi iki değer arasındadır?
:::

::: exercise exr:hlf-fit {level=2}
Bir kültürde 0'dan 5'e kadar olan saatlerde sırasıyla 1200, 1900, 3100, 4800, 7900 ve 12 500 hücre vardır. $(t, \log N)$ noktalarını çizin. Bir eğilim doğrusu çizin, $N(t) = a \cdot b^t$ biçiminde bir model ve ikiye katlanma süresini bulun.
:::

::: exercise exr:hlf-half-from-slope {level=2}
Yarı logaritmik bir grafikte azalan bir niceliğin doğrusu, $t = 2$ için 800 değerinden ve $t = 14$ için 50 değerinden geçiyor. Formül kullanmadan, yarıya inişleri sayarak yarı ömrü bulun. Sonra modeli bulun.
:::

::: exercise exr:hlf-seventy-two {level=3}
$p \ge 4$ olduğunda, $\%p$ için ikiye katlanma süresi $T$ ile $\frac{72}{p}$ arasındaki farkın $\ln 2$'den küçük olduğunu ispatlayın. Hangi $p$ değerleri için $\frac{69.3}{p} + 0.35$ tahmini, @thm:hlf-seventy-bounds sınırlarının arasında kalır?
:::

::: exercise exr:hlf-uranium {level=3}
Bugün doğal uranyumda her 100 uranyum-238 atomuna karşı 0.72 uranyum-235 atomu vardır. Yarı ömürleri 704 milyon yıl ve 4470 milyon yıldır. Oran ne zaman her 100 atoma karşı 3 atomdu? (O zaman Gabon'daki Oklo kayalarında doğal nükleer reaktörler çalışıyordu.)
:::

::: exercise exr:hlf-not-converse {level=3}
Hücreler hepsi aynı anda, tam saatlerde, saatte bir bölünüyor. Yani $n$ bir tam sayı olmak üzere $n \le t < n + 1$ için sayı $Q(t) = 2^n$'dir. Her gerçek $t$ için $Q(t + 1) = 2\,Q(t)$ olduğunu ama $Q$'nun üstel bir model olmadığını gösterin. @thm:hlf-doubling teoreminin hangi kısmı tersine doğru değildir?
:::

## Konuşalım

1. Bir arkadaşınız şöyle diyor: “Yarı ömür 8 gün, yani 16 gün sonra örnek güvenli.” Nerede yanlış var ve bir örneğin güvenli olduğunu kabul etmeden önce ne sorardınız?
2. Karbon-14 ile yaş tayini, geçmişteki havada bulunan karbon-14 oranını bilmeyi gerektirir. Ağaç halkaları buna nasıl yardım eder? Nükleer silah denemelerinin havaya karbon-14 kattığı 1950 sonrasından alınan örneklerde yöntem ne olur?
3. Proje: @ex:hlf-dice örneğindeki zar deneyini madenî paralarla (tura gelenleri çıkarın) ya da bir yüzünde harf olan şekerlerle tekrarlayın. Sayımlarınızı yarı logaritmik kâğıda çizin, bir doğru uydurun ve yarı ömrü teoriyle karşılaştırın.
