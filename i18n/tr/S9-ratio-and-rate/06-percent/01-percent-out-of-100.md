---
title: 100 üzerinden
source: content/S9-ratio-and-rate/06-percent/01-percent-out-of-100.md
source_hash: "b13c2e98"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Yüzde sözcüğü, “her yüz için” anlamına gelen Latince *per centum* sözcüklerinden gelir. Yüzde, bir bütünün her 100 parçası için kaç parça olduğunu söyler.

## 100'e oran

::: definition def:pct-percent (Yüzde) {lean="none: a name for a ratio with the second term 100; the propositions of this chapter state the facts about the numbers"}
**Yüzde**, bütün 100 alınarak yazılan bir parçanın bütüne oranıdır. Parça ile bütün $p : 100$ oranındaysa parça, bütünün **yüzde** $p$'si olur ve $\%p$ diye yazılır.
:::

Yani bir bütünün %37'si, bütünün her 100 parçası için 37 parça demektir. Bütünün 100 eşit hücre olduğu bir yüzlük karede %37, 37 hücredir. @fig:pct-grid üç yüzdeyi bu biçimde gösteriyor.

::: figure fig:pct-grid {fig=s9-pct-grid width=1}
Yüzlük karede üç yüzde. (a) %37, 100 hücrenin 37'sidir. (b) %5, 5 hücredir. (c) %100, 100 hücrenin hepsidir: bütün.
:::

Bütün her zaman %100'dür. Hücrelerin %37'si boyalıysa $\%(100 - 37) = \%63$'ü boyalı değildir. %0, bütünden hiçbir parça yok demektir.

Bütünün içinde 100 şey olması gerekmez. Yüzde, bütünün 100 parçası varmış gibi düşünerek parçayı bütünle karşılaştırır. 25 öğrencilik bir sınıfta 1 öğrenci sınıfın %4'üdür, çünkü $1 : 25$ oranı $4 : 100$ ile aynıdır.

::: example ex:pct-class (25 kişilik bir sınıf)
25 öğrencilik bir sınıfta 9 öğrenci gözlük takıyor. Sınıfın yüzde kaçı gözlük takıyor?

Gözlüklü öğrencilerin tüm öğrencilere oranı $9 : 25$'tir. İkinci terimi 100 yapmak için iki terimi de 4 ile çarpın: $9 : 25$, $36 : 100$ ile aynı orandır. Yani sınıfın %36'sı gözlük takıyor.
:::

::: example ex:pct-seeds (Filizlenen tohumlar)
Leo 200 tohum ekiyor ve bunların 150'si filizleniyor. Tohumların yüzde kaçı filizleniyor?

Oran $150 : 200$'dür. İkinci terimi 100 yapmak için iki terimi de 2'ye bölün: $75 : 100$. Yani tohumların %75'i filizleniyor ve $\%(100 - 75) = \%25$'i filizlenmiyor.
:::

## Yüzdelerle karşılaştırma

Bölümün girişinde toplamları farklı olan iki puan karşılaştırılmıştı. Yüzdeler toplamları aynı yapar, böylece parçaları karşılaştırabilirsiniz. Yüzdenin asıl kullanımı budur: farklı büyüklükteki bütünlerin parçalarını karşılaştırır.

::: example ex:pct-shops (İki dükkân)
A dükkânında 40 çalışanın 12'si işe yürüyerek gidiyor. B dükkânında 60 çalışanın 15'i işe yürüyerek gidiyor. Tüm çalışanların bir parçası olarak bakıldığında hangi dükkânda daha çok çalışan yürüyor?

A dükkânı: $12 : 40$, $30 : 100$ ile aynı orandır, çünkü $12 \times 2.5 = 30$ ve $40 \times 2.5 = 100$. Yani %30 yürüyor. B dükkânı: $15 : 60$, $25 : 100$ ile aynı orandır, çünkü $15 \div 0.6 = 25$ ve $60 \div 0.6 = 100$. Yani %25 yürüyor. B dükkânında daha çok çalışan yürüyor ama A dükkânında çalışanların daha büyük bir kısmı yürüyor.
:::

@ex:pct-shops örneğindeki son cümle, bir sayı ile bir yüzde arasındaki farkı gösterir. B dükkânında yürüyenler daha çoktur: 15'e karşı 12. Ama yürüyenlerin yüzdesi A dükkânında daha büyüktür: %30'a karşı %25. Soru, hangi karşılaştırmaya ihtiyacınız olduğunu söyler.

::: pitfall pit:pct-add-wholes (Farklı bütünlerin yüzdelerini toplamayın)
A dükkânında çalışanların %30'u, B dükkânında %25'i yürüyor. Mai şöyle diyor: “İki dükkânda birlikte çalışanların $\%(30 + 25) = \%55$'i yürüyor.” Bu yanlıştır. Birlikte $40 + 60 = 100$ çalışandan $12 + 15 = 27$ kişi yürüyor, bu da %27'dir. Yüzde, tek bir bütünün parçasıdır. İki grubu birleştirmek için parçaları birleştirin, bütünleri birleştirin, sonra yeni yüzdeyi bulun.
:::

::: check chk:pct-out-of-100
1. Yüzlük bir karenin 64 hücresi boyalı. Yüzde kaçı boyalı, yüzde kaçı boyalı değil?
2. 20 oyunculu bir takımda 7 oyuncu solak. Takımın yüzde kaçı solak?
3. Bir kutuda 50 kalem var ve bunların 18'i kırmızı. Bir torbada 25 kalem var ve bunların 10'u kırmızı. Hangisinde kırmızı kalemlerin yüzdesi daha büyük?
:::
