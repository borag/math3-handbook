---
title: İki adımlı hikâyeler
source: content/S2-adding-and-subtracting/08-bar-model/04-two-step-stories.md
source_hash: "e6b9a93d"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir dükkânda 400 elma var. Dükkân sabah 125 elma, öğleden sonra 168 elma satıyor. Kaç elma kaldı? Bu hikâye için iki adım gerekir. 400 elma için bir şerit çizin ve onu üç parçaya bölün: sabah satılan elmalar, öğleden sonra satılan elmalar ve kalan elmalar. @fig:bar-two-steps içindeki şekle bakın.

::: figure fig:bar-two-steps {fig=s2-bar-two-steps width=1}
Dükkânın 400 elması. Üç parça şunlardır: sabah satılan elmalar, öğleden sonra satılan elmalar ve kalan elmalar.
:::

Eksik parçayı bulmanın iki yolu vardır.

- Parçaları teker teker çıkarın. Sabahki satıştan sonra $400 - 125 = 275$ elma kalır. Öğleden sonraki satıştan sonra $275 - 168 = 107$ elma kalır.
- Önce bilinen iki parçayı birleştirin. Dükkân $125 + 168 = 293$ elma satar. Sonra $400 - 293 = 107$ elma kalır.

İki yol da 107 elma verir. Şerit nedenini gösterir: satılan iki parça yan yanadır, bu yüzden onları teker teker de, ikisini birden de çıkarabilirsiniz.

::: proposition prop:bar-two-away (İki parçayı çıkarın)
İki sayıyı çıkarmak için bunları teker teker çıkarabilir ya da toplayıp toplamı çıkarabilirsiniz. Cevap aynıdır. Örneğin $400 - 125 - 168 = 400 - 293$.
:::

::: proof (Neden işe yarar)
Bütünü üç parçalı bir şerit olarak çizin: çıkardığınız ilk sayı, çıkardığınız ikinci sayı ve kalan parça. Önce ilk parçayı, sonra ikinci parçayı çıkarırsanız üçüncü parça kalır. İki parçayı birlikte çıkarırsanız yine aynı üçüncü parça kalır.
:::

::: example ex:bar-more-together (Daha fazla, sonra birlikte)
Canan'ın 36 deniz kabuğu var. Eren'in deniz kabuğu Canan'ınkinden 18 fazla. İkisinin birlikte kaç deniz kabuğu var? @fig:bar-more-together içindeki gibi Canan için bir şerit, onun altına da Eren için bir şerit çizin. Eren'in şeridi Canan'ın şeridinden 18 daha uzundur. Adım 1: Eren'in $36 + 18 = 54$ deniz kabuğu var. Adım 2: ikisinin birlikte $36 + 54 = 90$ deniz kabuğu var.
:::

::: figure fig:bar-more-together {fig=s2-bar-more-together width=0.75}
Canan'ın 36 deniz kabuğu var. Eren'in deniz kabuğu Canan'ınkinden 18 fazla. Sağdaki küme parantezi iki çocuğun bütün deniz kabuklarını gösterir.
:::

::: pitfall pit:bar-first-step-only (Hikâyenin sorduğu soruyu cevaplayın)
Kim deniz kabuğu hikâyesini çözüyor. Eren'in 54 deniz kabuğu olduğunu buluyor ve cevap olarak 54 yazıyor. Oysa hikâye iki çocuğun birlikte kaç deniz kabuğu olduğunu soruyor. Her adımdan sonra soruyu yeniden okuyun. Bulduğunuz sayı hikâyenin sorduğu sayı mı? Burada değil: cevap 90'dır.
:::

::: example ex:bar-train (İnenler ve binenler)
Bir trende 254 kişi var. Bir istasyonda 86 kişi iniyor, 139 kişi biniyor. Şimdi trende kaç kişi var? Adım 1: $254 - 86 = 168$ kişi trende kalır. Adım 2: $168 + 139 = 307$ kişi trendedir. Kontrol etmek için tahmin edin: $250 - 90 + 140 = 300$, bu da 307'ye yakın.
:::

::: check chk:bar-two-steps
1. Eren'in 500 puanı var. Önce 150 puan, sonra 220 puan kaybediyor. Şimdi kaç puanı var? Cevabı iki yolla bulun.
2. Bir çiftlikte 128 tavuk var. Ördek sayısı tavuk sayısından 45 fazla. Çiftlikte tavuk ve ördek birlikte kaç tane var?
3. Bir rafta 63 kitap var. Canan 18 kitap alıyor, sonra 27 kitap geri koyuyor. Şimdi rafta kaç kitap var?
:::
