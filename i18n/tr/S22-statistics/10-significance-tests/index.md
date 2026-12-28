---
title: "Şans mı? Anlamlılık testleri"
source: content/S22-statistics/10-significance-tests/index.md
source_hash: "6a16804e"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir tadımcı, fincana önce sütün mü yoksa çayın mı konduğunu tadından anlayabildiğini söylüyor. Her türden 4 tane olmak üzere 8 fincan çay hazırlıyoruz ve fincanları tadımcıya rastgele bir sırayla veriyoruz. Görev, önce süt konan 4 fincanı bulmaktır ve tadımcı 4'ünü de buluyor. Yalnızca rastgele seçen bir kişinin bunu ne sıklıkla başardığını görmek için @fig:tst-opening içindeki resme bakın.

::: figure fig:tst-opening {fig=s22-tst-opening width=1}
Rastgele seçen bir kişinin, seçtiği 4 fincan arasında bulduğu önce süt konan fincanların sayısı. Eş olasılıklı 70 seçimden 1'i hiçbirini bulmaz, 16'sı birini, 36'sı ikisini, 16'sı üçünü ve 1'i dördünü de bulur.
:::

Rastgele seçen bir kişi 4 fincanın hepsini 70 seçimden yalnızca 1'inde bulur. Demek ki ya tadımcı şanslıydı ve bunun olasılığı yaklaşık %1.4'tür, ya da tadımcı farkı ayırt edebiliyor. Bu sonuç yalnızca şansla açıklanabilir mi? Bir anlamlılık testi bu soruyu bir sayıyla, yani p-değeriyle cevaplar. Bu bölümde p-değerlerini hesaplayacak, ne anlama geldiklerini ve ne anlama gelmediklerini öğrenecek ve testleri Bölüm 9'daki güven aralıklarıyla ilişkilendireceğiz.

::: note {for=teachers}
Kısım 1, tüm olasılıkların saymaktan geldiği çay testiyle bir testi kurar. Kısım 2 p-değerini tanımlar ve doğru okunuşunu tek bir cümleyle verir; Kısım 3'e geçmeden önce her öğrenciden bu cümleyi kendi sözleriyle söylemesini isteyin. Kısım 3, bir oran için $z$ testini bir simülasyonla verir; Kısım 4 ise ortalama için testi verir. Kısım 4 ayrıca, %5 düzeyindeki iki yönlü bir testin bir değeri, ancak ve ancak %95'lik aralık o değeri dışarıda bırakıyorsa reddettiğini ispatlar. Kısım 5 iki hata türünü ve testin gücünü ele alır. Kısım 6 “anlamlı” ile “önemli” kavramlarını birbirinden ayırır. En sık yapılan hata, 0.03 olan bir p-değerini, sıfır hipotezinin doğru olma olasılığının %3 olduğu biçiminde okumaktır.
:::

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

1. bir evren hakkındaki bir soru için sıfır hipotezini ve alternatif hipotezi belirtmek;
2. bir oran ve bir ortalama için p-değerini saymayla, simülasyonla ve normal eğriyle hesaplamak;
3. p-değerinin ne olduğunu tek bir cümleyle söylemek ve ne olmadığını açıklamak;
4. %5 düzeyindeki iki yönlü bir testin bir değeri, ancak ve ancak %95'lik güven aralığı o değeri içermiyorsa reddettiğini ispatlamak;
5. iki hata türünü adlandırmak ve bir testin gücünü hesaplamak;
6. istatistiksel olarak anlamlı bir sonucu önemli bir sonuçtan ayırmak ve çok sayıda testin tehlikesini açıklamak.

## Başlamadan önce

Bölüm 8'den [[sample-proportion|örneklem oranı]], [[standard-error-school|standart hata]] ve [[central-limit-theorem-school|merkezî limit teoremi]] gerekir. Bölüm 9'dan [[confidence-interval-school|güven aralığı]], @prop:cfi-turn ve @thm:cfi-cover gerekir. Bölüm 4'ten [[standard-normal-curve|standart normal eğri]] ve @prop:nor-rules önermesindeki alan kuralları gerekir. S21'den [[binomial-coefficient-school|seçim sayısı]] $\binom{n}{k}$ ve [[binomial-distribution-school|binom dağılımı]] gerekir.
