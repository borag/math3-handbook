---
title: Sıklık ne zaman bir değere oturur?
source: content/S13-data-and-chance/08-experiments/02-frq-settle.md
source_hash: "400b246c"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Mai ile Leo her biri bir madenî parayı 200 kez atıyor. Her atıştan sonra, o ana kadar gelen turaların göreli sıklığını buluyorlar. İki göreli sıklık listesi birbirine benziyor mu? Atış sayısı arttığında bu listelere ne olur?

## Göreli sıklık grafiği

::: definition def:frq-graph (Göreli sıklık grafiği) {lean="none: the school name for the plot of the running share of an event against the number of trials"}
Bir deneyi tekrarlayın ve her denemeden sonra A olayının o ana kadarki bütün denemelerdeki göreli sıklığını bulun. (deneme sayısı, göreli sıklık) noktaları A olayının **göreli sıklık grafiği**ni oluşturur.
:::

@fig:frq-settle, Mai ve Leo için turaların göreli sıklık grafiklerini gösteriyor.

::: figure fig:frq-settle {fig=s13-frq-settle width=0.95}
Mai'nin 200 atışı (kesiksiz çizgi) ve Leo'nun 200 atışı (kesikli çizgi) için her atıştan sonra turaların göreli sıklığı. Kesikli doğru $\tfrac{1}{2}$ düzeyindedir.
:::

::: example ex:frq-table (200 atışlık iki dizi)
İki dizinin beş noktasında tura sayıları ve göreli sıklıklar şöyledir.

| Atış | Mai, tura | Mai, göreli sıklık | Leo, tura | Leo, göreli sıklık |
|---:|---:|---:|---:|---:|
| 10 | 7 | 0.7 | 3 | 0.3 |
| 20 | 12 | 0.6 | 8 | 0.4 |
| 50 | 24 | 0.48 | 21 | 0.42 |
| 100 | 54 | 0.54 | 41 | 0.41 |
| 200 | 102 | 0.51 | 98 | 0.49 |

10 atıştan sonra iki göreli sıklık birbirinden uzaktır: 0.7 ve 0.3. 200 atıştan sonra ikisi de tura gelme olasılığı olan $\tfrac{1}{2}$'e yakındır.
:::

Başlangıçta grafikler inip çıkar, sonra çok daha sakinleşir. Sonraki önerme resmin bu kısmını açıklar.

::: proposition prop:frq-jump (Her yeni deneme göreli sıklığı daha az oynatır)
A olayı ilk $n$ denemenin $f$ tanesinde gerçekleşmiş olsun. O hâlde $n + 1$. deneme, A'nın göreli sıklığını en çok $\tfrac{1}{n + 1}$ kadar değiştirir.
:::

::: proof
Denemeden önce göreli sıklık $\tfrac{f}{n}$'dir. A'nın $n + 1$. denemede gerçekleştiğini varsayalım. O zaman yeni göreli sıklık $\tfrac{f + 1}{n + 1}$ olur ve $n \times (n + 1)$ ortak paydasıyla değişim
$$\frac{f + 1}{n + 1} - \frac{f}{n} = \frac{n \times (f + 1) - (n + 1) \times f}{n \times (n + 1)} = \frac{n - f}{n \times (n + 1)}.$$
$0 \leq n - f \leq n$ olduğundan bu değişim 0 ile $\tfrac{n}{n \times (n + 1)} = \tfrac{1}{n + 1}$ arasındadır.

A'nın $n + 1$. denemede gerçekleşmediğini varsayalım. O zaman yeni göreli sıklık $\tfrac{f}{n + 1}$ olur ve değişim $\tfrac{f}{n + 1} - \tfrac{f}{n} = \tfrac{n \times f - (n + 1) \times f}{n \times (n + 1)} = -\tfrac{f}{n \times (n + 1)}$ olur. $0 \leq f \leq n$ olduğundan bu değişim $-\tfrac{1}{n + 1}$ ile 0 arasındadır. İki durumda da değişimin mutlak değeri en çok $\tfrac{1}{n + 1}$'dir.
:::

Demek ki 11. atış göreli sıklığı en çok $\tfrac{1}{11}$, yani yaklaşık 0.09 oynatır. 101. atış ise en çok $\tfrac{1}{101}$, yani yaklaşık 0.01 oynatır. Önerme grafiğin nereye varacağını söylemez. Madenî paralarla, zarlarla ve raptiyelerle yapılan deneyler ikinci bir şeyi gösterir: deneme sayısı arttıkça göreli sıklık olasılığa yaklaşma eğilimindedir. Buna büyük sayılar yasası denir. Jacob Bernoulli bunun bir biçimini ispatlamıştır ve sonraki bir cilt de ispatlar.

::: example ex:frq-swamp (Madenî paranın telafi etmesi gerekmez)
100 atıştan sonra Leo'nun 41 turası vardı, yani yarıdan 9 eksik. Sonraki 100 atışın tam 50 tura verdiğini varsayalım. 200 atıştan sonraki göreli sıklığı ve 500'ü tura gelen 1000 atış daha yapıldıktan sonraki göreli sıklığı bulun.

Adım 1. 200 atıştan sonra: $41 + 50 = 91$ tura, yani $\tfrac{91}{200} = 0.455$.

Adım 2. 1200 atıştan sonra: $91 + 500 = 591$ tura, yani $\tfrac{591}{1200} \approx 0.49$.

Adım 3. 0.41 ile karşılaştırın. Yeni atışlar eksik 9 turayı kapatmadı. Ama 9'luk eksik gitgide daha çok atışa dağılır, bu yüzden göreli sıklık $\tfrac{1}{2}$'e doğru ilerler.
:::

::: example ex:frq-not-exact (Örnek olmayan bir durum: bir değere oturmak, olasılığa ulaşmak değildir)
Mai'nin 200 atıştan sonraki göreli sıklığı 0.5 değil, 0.51'dir. 102 turası ve 98 yazısı vardı. Göreli sıklık olasılığa yaklaşır ama genellikle ona tam olarak ulaşmaz ve tura sayısı genellikle atışların yarısından farklıdır. Notlar kısmında, turaların yazılardan 134 fazla geldiği 10 000 atışlık bir diziyle karşılaşacaksınız.
:::

::: pitfall pit:frq-owed (Madenî para bize tura borçludur)
Leo art arda beş yazı attı. “Artık tura gelmesi daha olası,” diyor, “çünkü göreli sıklık $\tfrac{1}{2}$'e dönmek zorunda.” Bu yanlıştır. Madenî para önceki atışları hatırlamaz ve bir sonraki atışta tura gelme olasılığı eskisi gibi $\tfrac{1}{2}$'dir. Göreli sıklık @ex:frq-swamp içinde gördüğümüz gibi geri döner: yeni atışlar arttıkça eskilerin etkisi azalır. Bölüm 10 bu hataya yeniden döner.
:::

::: check chk:frq-settle
1. @ex:frq-table tablosunu kullanın. İki diziden hangisi 50 atıştan sonra $\tfrac{1}{2}$'e daha yakındı?
2. 24 denemeden sonra A olayı 9 kez gerçekleşti. 25. denemeden sonra iki olası göreli sıklık nedir? Bunlar $\tfrac{9}{24}$'dan ne kadar farklıdır?
3. 1000 denemeden sonra bir deneme daha göreli sıklığı 0.3'ten 0.35'e değiştirebilir mi? @prop:frq-jump önermesini kullanın.
4. Bir zarda son 12 atışta hiç 6 gelmedi. Bir sonraki atışta 6 gelmesi artık $\tfrac{1}{6}$'den daha olası mı?
:::
