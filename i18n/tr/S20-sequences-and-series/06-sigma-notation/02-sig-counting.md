---
title: "Terimleri sayın, indisi kaydırın"
source: content/S20-sequences-and-series/06-sigma-notation/02-sig-counting.md
source_hash: "c482513b"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Toplamadan önce sayın. Terim sayısı yanlış olan bir toplam yanlış sonuç verir ve hata çoğu zaman tam bir terim kadardır. Bu kısımda bir toplamın terimlerini sayıyoruz, sonra toplamı değiştirmeden indisi değiştiriyoruz.

## Terim sayısı

::: proposition prop:sig-count (Terim sayısı)
$m \le n$ olan doğal sayılar için $\sum_{k=m}^{n} a_k$ toplamında $n - m + 1$ terim vardır.
:::

::: proof
İndis $m, m + 1, \dots, n$ değerlerini alır. Her değerden $m - 1$ çıkarın. Bu, aynı sayıda değer içeren $1, 2, \dots, n - m + 1$ listesini verir. Demek ki $k$'nin $n - m + 1$ değeri vardır ve her değer için bir terim vardır.
:::

Bu, $k$ değerlerinden oluşan ve adımı 1 olan aritmetik dizi için @prop:ari-count ile verilen sayımdır. @fig:sig-count bunu direkler ve aralıklarla gösteriyor. $k = 4$ değerinden $k = 10$ değerine kadar indis $10 - 4 = 6$ adım atar ama $10 - 4 + 1 = 7$ değer alır.

::: figure fig:sig-count {fig=s20-sig-count width=0.7}
$\sum_{k=4}^{10} a_k$ toplamındaki indis değerleri, sayı doğrusu üzerinde noktalar olarak. Noktalar arasında 6 aralık ve 7 nokta vardır, bu yüzden toplamda 7 terim vardır.
:::

::: example ex:sig-constant-sum (Bir sabitin toplamı)
$\sum_{k=5}^{24} 3$ toplamı kaçtır? Her $k$ için terim 3'tür. $24 - 5 + 1 = 20$ terim vardır, bu yüzden toplam $20 \cdot 3 = 60$'tır. $19 \cdot 3 = 57$ cevabı, sık yapılan hatadır.
:::

## Boş toplam

$\sum_{k=1}^{0} a_k$ ne demektir? İndisin 1'den 0'a kadar gitmesi gerekir, yani hiçbir değer almaz ve toplamda terim yoktur. Formüle göre $0 - 1 + 1 = 0$ terim vardır. Terimi olmayan bir toplamın, yani boş toplamın 0 olduğunu kabul ederiz.

Bu kabul işe yarar. Bir terim fazla olan toplam, eski toplam artı yeni terimdir:
$$ \sum_{k=1}^{n+1} a_k = \sum_{k=1}^{n} a_k + a_{n+1}. $$
Boş toplamı 0 kabul edince bu kural $n = 0$ için de geçerlidir: $\sum_{k=1}^{1} a_k = 0 + a_1$. Aynı biçimde boş çarpım 1'dir, böylece $2^0 = 1$ olur. Bölüm 3'te ilk $n$ terimin toplamı $S_n = S_{n-1} + a_n$ bağıntısını sağlar ve boş toplam $S_0 = 0$ verir.

## İndisi kaydırın

Bir toplamın terimleri birden fazla biçimde numaralandırılabilir. @fig:sig-shift içinde aynı beş terim $3, 5, 7, 9, 11$, üst satırda 1'den 5'e, alt satırda 0'dan 4'e kadar numaralandırılmıştır.

::: figure fig:sig-shift {fig=s20-sig-shift width=0.7}
$3, 5, 7, 9, 11$ terimleri ve iki numaralandırma. Üst satırda indis $k = 1$ ile 5 arasındadır ve terim $2k + 1$'dir. Alt satırda indis $j = k - 1 = 0$ ile 4 arasındadır ve terim $2j + 3$'tür.
:::

$k$ indisi 1'den 5'e giderken terim $2k + 1$'dir. Yeni indis $j = k - 1$ ile $k = j + 1$ olur, bu yüzden terim $2(j + 1) + 1 = 2j + 3$ olur ve $j$, $1 - 1 = 0$ ile $5 - 1 = 4$ arasında değişir. Buna göre şu eşitlik geçerlidir:
$$ \sum_{k=1}^{5} (2k + 1) = \sum_{j=0}^{4} (2j + 3). $$

::: proposition prop:sig-shift (İndisin kaydırılması)
Her $p$ tam sayısı için şu eşitlik geçerlidir:
$$ \sum_{k=m}^{n} a_k = \sum_{j=m-p}^{n-p} a_{j+p}. $$
:::

::: proof
İki tarafta da $n - m + 1$ terim vardır. Sağ tarafta $j$ indisi $m - p$ ile $n - p$ arasında değişir, yani $j + p$ değeri $m$ ile $n$ arasında değişir. Böylece sağ taraftaki terimler $a_m, a_{m+1}, \dots, a_n$ olur. Bunlar sol taraftaki terimlerle aynıdır ve aynı sıradadır.
:::

Kaydırmak için üç şeyi birlikte yapın: terimde $k$ yerine $j + p$ koyun, alt sınırdan $p$ çıkarın ve üst sınırdan $p$ çıkarın. İsterseniz sonra $j$ harfini yeniden $k$ diye adlandırın, çünkü indis yalnızca bir yer tutucudur.

::: example ex:sig-start-one (1'den başlayın)
$\sum_{k=4}^{12} (k - 3)^2$ toplamını indis 1'den başlayacak biçimde yazın. $k = j + 3$ koyun. Terim $j^2$ olur ve $j$, 1 ile 9 arasında değişir. Böylece toplam $\sum_{j=1}^{9} j^2 = 285$ olur.
:::

::: pitfall pit:sig-half-shift (Üç parçayı da kaydırın)
Kenji $\sum_{k=1}^{10} k^2 = \sum_{k=0}^{9} k^2$ yazıyor. Sınırları kaydırmış ama terimi kaydırmamış. Soldaki toplamın terimleri $1, 4, \dots, 100$, sağdakinin terimleri $0, 1, \dots, 81$'dir. Doğru kaydırma $\sum_{k=0}^{9} (k + 1)^2$ olur. Bir kaydırmayı, iki tarafta da ilk terim ve son terimle kontrol edin.
:::

## Sırayı tersine çevirin

Bir toplamın terimlerini başka bir sırayla toplarsak toplam değişmez. Toplam sembolüyle yazılan bir toplamda tersine çevirme, $k$ yerine $n + 1 - k$ koyar. $k$, 1'den $n$'ye doğru artarken yeni konum $n + 1 - k$, $n$'den 1'e doğru azalır.

::: proposition prop:sig-reverse (Tersine çevirme)
Her $n \ge 1$ doğal sayısı için şu eşitlik geçerlidir:
$$ \sum_{k=1}^{n} a_k = \sum_{k=1}^{n} a_{n+1-k}. $$
:::

::: proof
Sağ taraf $a_n + a_{n-1} + \dots + a_1$'dir. Bunlar sol taraftaki terimlerdir ve sıraları farklıdır. Toplama sıraya bağlı değildir.
:::

Bu, @thm:gau-sum teoreminde iki satırla yapılan kısa yolun $\sum$ işaretiyle yazılmış hâlidir. Toplamın iki biçimini toplayın ve @sec:sig-rules kısmındaki iki toplamın toplamı kuralını kullanın:
$$ 2\sum_{k=1}^{n} a_k = \sum_{k=1}^{n} \left(a_k + a_{n+1-k}\right). $$
@fig:sig-reverse, $\sum_{k=1}^{6} k$ için çiftleri gösteriyor. Her $k + (7 - k)$ çifti 7 eder, bu yüzden sağ taraf $6 \cdot 7 = 42$ olur ve toplam 21'dir.

::: figure fig:sig-reverse {fig=s20-sig-reverse width=0.7}
$1, 2, \dots, 6$ terimleri ve aynı terimler başka bir sırayla. $k$ konumundaki terim $7 - k$ terimiyle karşılaşır ve 6 sütunun her biri 7 eder.
:::

::: check chk:sig-counting
1. $\sum_{k=0}^{30} a_k$ toplamında kaç terim vardır? $\sum_{k=15}^{40} a_k$ toplamında kaç terim vardır?
2. $\sum_{k=11}^{30} 5$ toplamını hesaplayın.
3. $\sum_{k=1}^{8} 2^{k-1}$ toplamını indis 0'dan başlayacak biçimde yazın.
4. $\sum_{k=5}^{20} \frac{1}{k - 4}$ toplamını indis 1'den başlayacak biçimde yazın.
:::
