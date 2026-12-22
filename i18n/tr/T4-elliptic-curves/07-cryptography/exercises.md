---
title: Alıştırmalar
source: content/T4-elliptic-curves/07-cryptography/exercises.md
source_hash: "647446cd"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:eccr-f5-five {level=1}
$\mathbb{F}_5$ üzerinde $y^2 = x^3 + x + 1$ eğrisinde $P = (0, 1)$ olsun. @prop:glaw-formulas içindeki formüllerle, ikiye katla ve topla yöntemini kullanarak $2P$, $4P$ ve $5P$ noktalarını hesaplayın.
:::

::: exercise exr:eccr-binary-100 {level=1}
100 sayısını ikili düzende yazın. @alg:eccr-double-add algoritmasının $100P$ için geçtiği $P$ katlarını sıralayın ve ikiye katlama ile toplama sayılarını sayın. Sonucu @prop:eccr-double-add-cost ile karşılaştırın.
:::

::: exercise exr:eccr-toy-exchange {level=1}
$\mathbb{F}_5$ üzerinde $y^2 = x^3 + x + 1$ eğrisinde, $G = (0, 1)$ ile Alice $a = 2$, Bob $b = 4$ seçiyor. $A$, $B$ ve ortak noktayı bulun. Grubun mertebesi 9'dur (@prop:glaw-f5-cyclic).
:::

::: exercise exr:eccr-jacobian {level=1}
$\mathbb{F}_{101}$ üzerinde $y^2 = x^3 + x + 1$ eğrisinde, $2G$ olan $(91 : 1 : 1)$ Jacobi noktasını @eq:eccr-jacobian-double ile ikiye katlayın. Sonucu afin koordinatlara çevirin ve bunun $4G = (21, 30)$ olduğunu kontrol edin.
:::

::: exercise exr:eccr-lean-gcd {level=1 lean=true}
Lean'de `Nat.gcd 455839 1198 = 599` eşitliğini `norm_num` ile ispatlayın. Bu EBOB 455839'u neden parçalar ve 599'un göründüğü @fig:eccr-ecm adımıyla nasıl ilişkilidir?
:::

::: exercise exr:eccr-bsgs-101 {level=2}
@ex:eccr-f101 içindeki eğride, $Q = (55, 65)$ için $Q = kG$ denklemini $m = 11$ ile bebek adımları ve dev adımlarla çözün. $0 \leq j \leq 10$ için $jG$ bebek adımlarını ve $11G = (93, 84)$ noktasını kullanabilirsiniz.
:::

::: exercise exr:eccr-ecm-1715 {level=2}
$n = 1715$ sayısını $y^2 = x^3 + 4x + 1$ eğrisi ve $P = (0, 1)$ ile ECM kullanarak çarpanlarına ayırın. $2P$'yi, sonra $3! P = 3(2P)$ ve $4! P = 4(3! P)$ noktalarını mod $n$ ikiye katla ve topla yöntemiyle hesaplayın ve tersinir eleman olmayan ilk paydada durun. Sonra 5 çarpanının neden ortaya çıktığını, $P$'nin mod 5 ve mod 7 mertebelerinden yararlanarak açıklayın.
:::

::: exercise exr:eccr-ladder-cost {level=2}
$n$ sayısının ikili gösteriminde tam 256 basamak olsun. @alg:eccr-ladder algoritmasının grup işlemlerini sayın; @alg:eccr-double-add için de en iyi, ortalama ve en kötü durumları sayın. Merdivenin fazladan işlemleri, zamanı ölçen bir saldırgana karşı neden güvenlik sağlar?
:::

::: exercise exr:eccr-nonce-numbers {level=2}
@ex:eccr-ecdsa-small içinde aynı $k = 20$ nonce'u $h_2 = 31$ değerini de imzalıyor. $(r, s_2)$ imzasını hesaplayın. Sonra bir saldırganın yapacağı gibi, @prop:eccr-nonce-reuse ile iki imzadan $k$ ve $d$ değerlerini bulun.
:::

::: exercise exr:eccr-pohlig-numbers {level=2}
@ex:eccr-f101 içindeki eğride, $Q = (64, 66)$ için $Q = kG$ denklemini @prop:eccr-pohlig-hellman ile çözün. $35Q$, $21Q$ ve $15Q$ noktalarından $k$'yi mod 3, mod 5 ve mod 7 bulun ve sonuçları birleştirin.
:::

::: exercise exr:eccr-running-times {level=2}
NIST, 1024, 2048, 3072, 7680 ve 15360 bitlik RSA modüllerini sırasıyla 160, 224, 256, 384 ve 512 bitlik eğrilerle eşleştirir [@barker2020]. Modüller için $o(1)$ olmadan $L_n[1/3, (64/9)^{1/3}]$ değerinin $\log_2$'sini, eğriler için $\log_2 \sqrt{n}$ değerini hesaplayın. İki sütun ne kadar uyuşuyor?
:::

::: exercise exr:eccr-ecm-compute {level=2 compute=true}
$p = 100000000003$ ve $q = 999999999989$ 12 basamaklı iki asal sayı olsun ve $n = pq$ alın. Rastgele eğrilerin yerini tutan, $a = 1, 2, 3, \dots$ için $P = (0, 1)$ noktalı $y^2 = x^3 + ax + 1$ eğrilerinde $B = 10^4$ sınırıyla ECM çalıştırın. $n$ parçalanmadan önce kaç eğri deniyorsunuz ve hangi $k$ değerinde parçalanıyor? Başarılı olan eğri için $\#E(\mathbb{F}_p)$ değerini sayın ve sonucu açıklayın.
:::

::: exercise exr:eccr-ladder-proof {level=3}
@prop:eccr-ladder-correct önermesini ispatlayın.
:::

::: exercise exr:eccr-pohlig-proof {level=3}
@prop:eccr-pohlig-hellman önermesini ispatlayın.
:::

::: exercise exr:eccr-ecm-proof {level=3}
@thm:eccr-ecm-works teoremini ispatlayın.
:::

::: exercise exr:eccr-ecdsa-proof {level=3}
@prop:eccr-ecdsa-correct önermesini ispatlayın.
:::

::: exercise exr:eccr-supersingular {level=4 source=koblitz1987}
Koblitz, $y^2 + y = x^3$ gibi $\mathbb{F}_{2^m}$ üzerindeki eğrileri önermiştir ve Miller aynı öneriyi asal cisimler üzerinde yapmıştır [@koblitz1987; @miller1986]. $m$ tek sayı ve $q = 2^m$ olsun. (a) $x \mapsto x^3$ dönüşümünün $\mathbb{F}_q$ üzerinde birebir örten olduğunu gösterin. (b) $\operatorname{Tr}(c) = c + c^2 + c^4 + \dots + c^{2^{m-1}}$ olmak üzere, $y^2 + y = c$ denkleminin $\operatorname{Tr}(c) = 0$ ise iki $y$ çözümü olduğunu, aksi hâlde hiç çözümü olmadığını gösterin. (c) $\#E(\mathbb{F}_q) = q + 1$ olduğunu çıkarın; böylece $E$ süpertekildir (@def:ecff-supersingular). (d) @sec:eccr-attacks kısmındaki MOV saldırısının bu eğriyi neden zayıf kıldığını açıklayın.
:::

::: exercise exr:eccr-ecm-fixed-order {level=4 source=lenstra1987}
Lenstra, ECM'nin Pollard $p - 1$ yöntemine göre üstünlüğünün grup mertebesinin eğriye göre değişmesinden geldiğini vurgular [@lenstra1987]. (a) $p \equiv 3 \pmod 4$, $n$'nin bir asal çarpanı olsun ve ECM'yi tek bir $y^2 = x^3 - x$ eğrisiyle çalıştırın. $p + 1$, $B!$'i böldüğünde $B$ sınırının $p$ için yeterli olduğunu göstermek üzere @prop:ecff-x3-minus-x önermesini kullanın. (b) Bu tek eğriyle ECM'nin mertebesi $p + 1$ olan bir yöntemden neden daha iyi olmadığını, rastgele eğrilerin ise @thm:ecff-hasse aralığına yayılmış mertebeler verdiğini açıklayın.
:::
