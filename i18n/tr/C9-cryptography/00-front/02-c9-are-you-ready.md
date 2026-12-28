---
title: Hazır mısınız?
source: content/C9-cryptography/00-front/02-c9-are-you-ready.md
source_hash: "f9545156"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu test, bu kitabın T1 Temel Sayı Teorisi, T4 Eliptik Eğriler, P1 Olasılık, A5 Galois Teorisi, A4 Halkalar, A3 Gruplar ve A1 Doğrusal Cebir kitaplarından kullandığı becerileri denetler. 15 soru içerir ve her biri yalnızca birkaç satır ister. Soruları bilgisayar kullanmadan, kurşun kalemle çözün. Çoğu kişinin yaklaşık 45 dakikaya ihtiyacı olur. Cevaplar kitabın sonunda, @sec:c9-answers kısmındadır ve her cevap, o beceriyi öğreten kısmın adını verir.

12 ya da daha fazla soruya doğru cevap verirseniz Bölüm 1'den başlayın. Bir soruyu yapamazsanız, bu kitabın o soruyu gerektiren bölümüne gelmeden önce cevabında adı geçen kısmı okuyun. Soru 8-11, Bölüm 1'den başlayarak, soru 12, Bölüm 3'ten başlayarak gerekir. Soru 13, Bölüm 4 için; soru 1-4, Bölüm 2, 5 ve 6 için gerekir. Soru 5-7, Bölüm 7 için; soru 14 ve 15, Bölüm 10 için gerekir.

## $n$ modülünde sayılar

1. $3^{100} \bmod 7$'yi bulun.
2. $0 \le x < 35$, $x \equiv 2 \pmod 5$ ve $x \equiv 3 \pmod 7$ olan $x$'i bulun.
3. 2'nin 11 modülündeki çarpımsal mertebesini bulun. 2, 11 modülünde bir ilkel kök müdür?
4. 3'ün 13 modülünde bir kare olup olmadığına Euler ölçütüyle karar verin. Kareyse kareköklerini bulun.

## Eliptik eğriler

5. $E$, $\mathbb{F}_5$ üzerindeki $y^2 = x^3 + x + 1$ eğrisi olsun. $(0, 1) + (2, 1)$ ve $2(0, 1)$'i bulun.
6. $\mathbb{F}_7$ üzerindeki $y^2 = x^3 - x$'in noktalarını sayın. $O$ noktasını unutmayın.
7. $\mathbb{F}_{101}$ üzerinde bir eliptik eğri verilmiştir. Nokta sayısı hangi iki tam sayının arasındadır?

## Olasılık

8. Bir $m$ mesajı 0.7 olasılıkla 0, 0.3 olasılıkla 1'dir. Bir $k$ anahtar biti $m$'den bağımsızdır ve 0.4 olasılıkla 1'dir. $c = m \oplus k = 1$ görüyorsunuz. $m = 1$ olması olasılığını bulun.
9. Hilesiz bir madenî parayı 100 kez atın ve $X$ turaların sayısı olsun. Chebyshev eşitsizliği $\mathbb{P}(|X - 50| \ge 10)$ için hangi sınırı verir?
10. $\{1, 2, 3\}$ üzerindeki iki dağılımın olasılıkları $(\frac12, \frac14, \frac14)$ ve $(\frac13, \frac13, \frac13)$'tür. Toplam varyasyon uzaklıklarını bulun.
11. Bir algoritma her çalıştırmada $\frac14$ olasılıkla başarılı olur ve çalıştırmalar bağımsızdır. İlk başarıya kadar ortalama kaç çalıştırma gerekir? İlk 8 çalıştırmanın hepsinin başarısız olması olasılığı nedir?

## Cebir

12. $\alpha^2 = \alpha + 1$ olmak üzere $\mathbb{F}_4 = \{0, 1, \alpha, \alpha + 1\}$ olsun. $\alpha(\alpha + 1)$ ve $(\alpha + 1)^2$'yi hesaplayın.
13. $x^2 - 1$'in $\mathbb{Z}/8\mathbb{Z}$'de kaç kökü vardır? Derecesi 2 olan bir polinomun bir cisimde kaç kökü olabilir?
14. $(4, 1)$ ve $(1, 3)$'ün gerdiği alt grubun $\mathbb{Z}^2$'deki indeksini bulun.
15. $(1, 3)$'ten, $(4, 1)$ üzerindeki izdüşümünü çıkarın. Sonucun uzunluğunu bulun ve onu $(4, 1)$'in uzunluğuyla çarpın.
