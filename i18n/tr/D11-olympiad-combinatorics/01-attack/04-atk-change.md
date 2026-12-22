---
title: Problemi değiştirin
source: content/D11-olympiad-combinatorics/01-attack/04-atk-change.md
source_hash: "cf47b5a3"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir problem direniyorsa onu değiştirin. Başından değil, sonundan çözün. İstediğinizi değil, istemediğinizi sayın. Bilinen bir olgunun uygulanabildiği başka bir dilde söyleyin. Özel bir durum elde etmek için bir koşul ekleyin ya da ne işe yaradığını görmek için bir koşulu çıkarın. Değiştirilmiş problem asıl problem değildir, ama çözümü çoğu zaman asıl problemin çözümüne giden yolun büyük kısmıdır. Bu kısım dört böyle değişikliği gösterir.

## Geriye doğru çalışın

::: example ex:atk-bachet (100'e kadar oyun)
İki oyuncu 0 toplamından başlar ve sırayla oynar. Her hamle toplama 1'den 10'a kadar (1 ve 10 dahil) bir tam sayı ekler. Toplamı tam olarak 100'e getiren oyuncu kazanır. Hangi oyuncu kazanmayı garanti edebilir ve nasıl?
:::

Bu oyunun bir biçimi, C.-G. Bachet'nin 1612'de basılan Fransızca sayı bulmacaları kitabında yer alır [@bachet1612]. Oyunu ileriye doğru oynamak kafa karıştırır: 0'dan on hamle vardır, her birinden sonra on hamle daha vardır ve ağacın dalları kimsenin kontrol edemeyeceği kadar çoktur. O hâlde sondan başlayın.

- 100 derseniz kazanırsınız. Demek ki 100 demek istersiniz.
- Rakibiniz 90 ile 99 arasında bir toplam bırakırsa 100 diyebilirsiniz. 89 derseniz rakibiniz böyle bir toplam bırakmak zorundadır: 89'dan yapılan her hamle 90 ile 99 arasında bir toplam verir. Demek ki 89 demek istersiniz.
- Aynı gerekçeyle, 78'den yapılan her hamle 79 ile 88 arasında bir toplama götürür ve oradan 89 diyebilirsiniz. Demek ki 78 demek istersiniz.

Her seferinde 11 geriye giderek söylenecek toplamları buluruz: $100, 89, 78, 67, 56, 45, 34, 23, 12, 1$. Bunlar 11'e bölündüğünde kalanı 1 olan sayılardır. @fig:atk-backwards bunları işaretliyor.

::: figure fig:atk-backwards {fig=d11-atk-backwards}
100'den geriye doğru çalışılarak bulunan, 100'e kadar oyunda söylenecek toplamlar. Her biri öncekinden 11 fazladır. Rakip 1 ile 10 arasında ne eklerse eklesin, oyuncu 11'e tamamlayacak sayıyı ekleyip işaretli bir sonraki toplamı söyleyebilir.
:::

Demek ki ilk oyuncu kazanır: 1 deyin. Rakip 1 ile 10 arasında bir $a$ eklediğinde siz $11 - a$ ekleyin. Bu sayı da 1 ile 10 arasındadır. Toplam böylece $1, 12, 23, \dots, 89$ değerlerinden geçer ve 100'e ilk oyuncunun sırasında ulaşır. Rakip işaretli bir toplamı hiçbir zaman söyleyemez, çünkü işaretli toplamlar birbirinden 11 uzaktadır ve bir hamle en çok 10 ekler.

Geriye doğru çalışma yöntemi stratejiyi bulur. İspat ise son paragraftaki gibi ileriye doğru yürür. Bölüm 12 bunu, hamle sırası kendisinde olan oyuncunun kazandığı ya da kaybettiği konumlarla oyunlar için bir teoriye dönüştürür.

Geriye doğru çalışma yalnızca oyunlar için değildir: Kısım 1, cevap listesinin sonuna bakarak $8$ ve $0$ çiftini buldu. Bir sürecin başında çok seçenek, sonunda az seçenek varsa sondan başlayın.

## Tümleyeni sayın

::: example ex:atk-strings (Yan yana iki 1 içeren dizgiler)
Her biri 0 ya da 1 olan $n$ basamaklı dizgilerden kaç tanesinde bir yerde yan yana iki 1 bulunur?
:::

Bir dizgi 11 bloğunu bir kez, iki kez, 111'deki gibi üst üste binerek ve daha birçok biçimde içerebilir. Bu dizgileri doğrudan saymak için onları 11 bloğunun ilk yerine göre ayırmamız gerekir ve sayım dağınıklaşır. Bloğu içermeyen dizgiler daha basittir ve istediğimizin [[complement|tümleyeni]] tam olarak bu dizgilerdir. Toplam $2^n$ dizgi vardır, bu yüzden cevap $2^n - a_n$'dir. Burada $a_n$, yan yana iki 1 içermeyen $n$ uzunluğundaki dizgilerin sayısıdır.

$a_n$'i saymak için son basamağa bakın. $n \ge 3$ uzunluğunda iyi bir dizgi 0 ile ya da 01 ile biter. 0 ile bitiyorsa 0'ı silmek $n - 1$ uzunluğunda herhangi bir iyi dizgi verir. 01 ile bitiyorsa 01'i silmek $n - 2$ uzunluğunda herhangi bir iyi dizgi verir. Böylece
$$ a_n = a_{n-1} + a_{n-2} , \qquad a_1 = 2 , \quad a_2 = 3 , $$
olur, çünkü 0 ve 1 iyidir, 00, 01 ve 10 da iyidir. Bunlar kaydırılmış [[fibonacci-number|Fibonacci sayılarıdır]]: $F_1 = F_2 = 1$ olmak üzere $a_n = F_{n+2}$. Sorunun cevabı $2^n - F_{n+2}$'dir. $n = 10$ için $1024 - 144 = 880$ olur.

Tümleyen, kötü nesnelerin basit bir betimlemesi olduğunda işe yarar. “En az bir” ifadesinin “hiç” ifadesine dönüşmesi buna örnektir.

## Problemi çevirin

::: proposition prop:atk-consecutive-product (Ardışık tam sayıların çarpımları)
$k$ ardışık tam sayının çarpımı $k!$'e bölünür.
:::

Bir bölünebilirlik önermesi olarak bu, bir çarpımdaki ve $k!$'deki 2, 3, 5, ... çarpanlarını saymamızı ve sayıları karşılaştırmamızı ister. Bu yapılabilir ama zahmetlidir. Önermeyi saymaya çevirin, bilinen bir olguya dönüşür.

::: proof
Tam sayılar $m + 1, m + 2, \dots, m + k$ olsun. Bunlardan biri 0 ise çarpım 0'dır ve 0, $k!$'e bölünür. Hepsi pozitifse $m \ge 0$'dır ve
$$ (m + 1)(m + 2) \cdots (m + k) = k! \cdot \frac{(m + k)!}{m! \, k!} = k! \binom{m + k}{k} . $$
$\binom{m+k}{k}$ [[binomial-coefficient|binom katsayısı]], $m + k$ elemanlı bir kümenin $k$ elemanlı alt kümelerini sayar, bu yüzden bir tam sayıdır ve çarpım $k!$'e bölünür. Tam sayıların hepsi negatifse çarpım, mutlak değerlerinin çarpımının $(-1)^k$ katıdır. Bu mutlak değerler de $k$ ardışık pozitif tam sayıdır.
:::

::: lean prop:atk-consecutive-product
:::

Çeviri, çarpanlar hakkındaki bir soruyu, bir sayımın tam sayı olduğu olgusuna dönüştürdü. Bu örüntü Bölüm 6 ve 7'de yinelenir: bir sayı tam sayıdır, ya da çifttir, ya da $p$'ye bölünür, çünkü 1'li, 2'li ya da $p$'li gruplar hâlinde gelen nesneleri sayar.

## Koşul ekleyin ya da çıkarın

İki değişiklik daha var ve zıt yönlere giderler.

**Koşul ekleyin.** Önce özel bir durumu çözün: küçük $n$, simetrik veri ya da uygun bir yerdeki bir nesne. El sıkışma bulmacası önce davet edilen tek bir çift için çözüldü. Özel bir durumun çözümü çoğu zaman küçük değişikliklerle genel durumda da işler. İşlemiyorsa genel durumun nerede daha zor olduğunu gösterir.

**Koşul çıkarın.** Bir koşulu çıkarın ve neyin değiştiğine bakın. Problem doğru kalıyorsa ispat o koşulu kullanmamalıdır. Yanlış oluyorsa karşı örnek, koşulun ispata nerede girdiğini gösterir. Çember için altıgenin 31 yerine 30 bölgesi vardır, bu yüzden ispat kesişim noktalarında “hiçbir üç kiriş aynı noktadan geçmez” koşulunu kullanmalıdır. Kısım 5 bunun nerede olduğunu gösterir.

::: example ex:atk-drop-condition (2'nin kuvveti olmayan ağırlıklar)
Terazi probleminde $1, 2, 4$ ağırlıklarını $1, 2, 3$ ile değiştirin. 3 ağırlığı $1 + 2$'den ağır değildir, bu yüzden @lem:atk-heaviest bozulur: “1 sol, 2 sol, 3 sağ” yerleştirmesi, $3 \le 3$ olduğu için geçerlidir, ama en ağır ağırlık sağdadır. Kısım 3'ün ispatı lemmaya dayanır, bu yüzden sayı değişebilir ve değişir: alıştırmalar 15 değil 17 yerleştirme bulur.
:::

Kısım 3'ün ispatı, her ağırlığın daha hafif olanların hepsinin toplamından ağır olduğunu kullandı ve yeni ağırlıklar tam olarak bunu bozar. Bir koşulu çıkarmak, ona nerede ihtiyaç duyulduğunu gösterdi.

::: check chk:atk-change
1. 100'e kadar oyunda bunun yerine rakip başlıyor. Rakip hata yaparsa yine de kazanabilirsiniz. Hangi toplamlarda araya girmelisiniz?
2. 0 ve 1'lerden oluşan 5 uzunluğundaki dizgilerden kaç tanesinde yan yana iki 1 vardır? Yan yana iki 1 içermeyen 13 dizgiyi listeleyin.
3. @prop:atk-consecutive-product ile 4 ardışık tam sayının çarpımının 24'e bölündüğünü gösterin ve $5 \cdot 6 \cdot 7 \cdot 8$ için kontrol edin.
:::
