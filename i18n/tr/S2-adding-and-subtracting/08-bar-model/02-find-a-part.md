---
title: Eksik parçayı bulun
source: content/S2-adding-and-subtracting/08-bar-model/02-find-a-part.md
source_hash: "dda800aa"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir sınıfın bir oyun için 500 çıkartmaya ihtiyacı var. Sınıfın 326 çıkartması var. Sınıfa kaç çıkartma daha gerekir? İhtiyaç duyulan 500 çıkartma için bir şerit çizin. Bir parça, sınıfın elindeki 326 çıkartmadır. Öbür parça, hâlâ gereken çıkartmalardır. Bu parça eksiktir, bu yüzden ona soru işareti koyarız. Bunu @fig:bar-find-part içindeki (a) şeridinde görebilirsiniz.

::: figure fig:bar-find-part {fig=s2-bar-find-part width=1}
Eksik parçası olan iki şerit. (a) Sınıfın 500 çıkartmaya ihtiyacı var ve 326 çıkartması var. (b) Eren'in şimdi 81 bilyesi var. Bunların 27'sini bugün kazandı.
:::

Şimdi bütün bellidir ve bir parça eksiktir. Bilinen parçayı bütünden çıkarın: $500 - 326 = 174$. Sınıfa 174 çıkartma daha gerekir. Bir toplamla kontrol edin: $326 + 174 = 500$.

::: proposition prop:bar-part (Eksik parçayı bulun)
Bir şerit modeli bütünü ve bir parçayı gösteriyorsa ve öbür parça eksikse, bilinen parçayı bütünden çıkarın.
:::

::: proof (Neden işe yarar)
İki parça bütünü oluşturur. Bütünden bir parçayı çıkarırsanız öbür parça kalır. Bu, işlem ailesindeki işlemlerden biridir (@sec:think-addition): $a + b = c$ ise $c - a = b$ olur.
:::

::: example ex:bar-marbles (Başlangıç eksik)
Eren'in birkaç bilyesi vardı. Bugün 27 bilye kazandı ve şimdi 81 bilyesi var. Başlangıçta kaç bilyesi vardı? 81 bilye bütündür: başlangıçtaki bilyeler ve kazandığı bilyeler. Bir parça 27'dir. Öbür parça, yani başlangıç, @fig:bar-find-part içindeki (b) şeridinde olduğu gibi eksiktir. O hâlde çıkarın: $81 - 27 = 54$. Eren'in 54 bilyesi vardı. Kontrol edin: $54 + 27 = 81$.
:::

::: pitfall pit:bar-won-means-add (“Kazandı” sözcüğü toplamak demek değildir)
Bilyelerin hikâyesinde Eren bilye “kazandı” ve Kim topluyor: $81 + 27 = 108$. Ama 81, kazandıktan sonraki sayıdır. Bütün zaten 81'dir. Önce kendinize sorun: hangi sayı bütündür? Bütün biliniyorsa, bir parçayı bulmak için çıkarırsınız.
:::

::: example ex:bar-bus (Bazıları iniyor)
Bir otobüste 45 kişi var. Bir durakta bazı kişiler iniyor. Şimdi otobüste 28 kişi var. Kaç kişi indi? Bütün 45'tir: otobüste kalanlar ve inenler. Bir parça 28'dir. Çıkarın: $45 - 28 = 17$. Demek ki 17 kişi indi.
:::

::: check chk:bar-part
1. Bir kutuda 300 kurşun kalem var. 185'i mavi, kalanı kırmızı. Bir şerit modeli çizin. Kaç tanesi kırmızı?
2. Canan, pazartesi günü birkaç sayfa, salı günü 46 sayfa okudu. İki günde 120 sayfa okudu. Pazartesi günü kaç sayfa okudu?
3. Bu hikâyelerin hangisinde bir parça eksiktir? (a) 64 erkek ve 59 kız. Kaç çocuk var? (b) 123 çocuk; 64'ü erkek. Kaç tanesi kız?
:::
