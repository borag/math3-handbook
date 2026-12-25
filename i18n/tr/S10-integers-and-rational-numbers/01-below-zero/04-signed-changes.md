---
title: İşaretli değişimler
source: content/S10-integers-and-rational-numbers/01-below-zero/04-signed-changes.md
source_hash: "8e3e4d64"
translator: agent:tr-kimi-k3.1-pro-2026-12
reviewed_by: ""
---

@fig:bz-opening ile gösterilen Mai'nin termometresine dönelim. Sabah 7'den öğlene kadar sıcaklık $-4$ °C'den $2$ °C'ye çıktı. Akşam ise $3$ °C'den $-5$ °C'ye indi. Her iki değişim de 0'dan geçer. Her bir değişimin büyüklüğü nedir ve birincisinin yukarı, ikincisinin aşağı gittiğini nasıl gösteririz?

## Bir değişimi iki parçada saymak

Bir değişimin büyüklüğü ve yönü vardır. Büyüklüğü ölçek üzerindeki adımlarla sayarız, yönü ise bir işaretle gösteririz. Yukarı yönlü değişim pozitif, aşağı yönlü değişim negatiftir. 6 derecelik bir yükseliş $+6$, 8 derecelik bir düşüş $-8$ olur. Burada artı işareti yararlıdır: okura sayının yukarı yönlü bir değişim olduğunu söyler.

Değişim 0'dan geçiyorsa onu iki parçada sayın. @fig:bz-changes, Mai'nin günündeki iki değişimi gösteriyor. $-4$'ten 0'a yukarı doğru 4 adım, 0'dan 2'ye yukarı doğru da 2 adım daha vardır. Böylece değişim yukarı doğru $4 + 2 = 6$ adımdır, yani $+6$. 3'ten 0'a aşağı doğru 3 adım, 0'dan $-5$'e aşağı doğru 5 adım daha vardır. Böylece değişim aşağı doğru $3 + 5 = 8$ adımdır, yani $-8$.

::: figure fig:bz-changes {fig=s10-bz-changes width=0.8}
$-6$ ile $6$ arasındaki bir ölçekte iki değişim. (a) $-4$'ten $2$'ye yukarı: 0'a kadar 4 adım ve 2 adım daha, $+6$'lık bir değişim. (b) $3$'ten $-5$'e aşağı: 0'a kadar 3 adım ve 5 adım daha, $-8$'lik bir değişim. Kesikli ok aşağı gider.
:::

::: remark rem:bz-signed-change (Değişim, ölçüm değeri değildir)
Ölçüm değeri, $2$ °C örneğindeki gibi, ölçekte nerede olduğunuzu söyler. Değişim ise $+6$ derece örneğindeki gibi, ne kadar hareket ettiğinizi ve hangi yönde gittiğinizi söyler. Aynı işaretin iki kullanımı vardır. “$-5$ °C” yazımında işaret, ölçüm değerinin sıfırın altında olduğunu belirtir. “$-8$'lik bir değişim” yazımında ise hareketin aşağı yönlü olduğunu belirtir. $-8$'lik bir değişim, $20$ °C'den $12$ °C'ye olduğu gibi, sıfırın üstündeki sıcaklıklarda başlayıp bitebilir.
:::

::: example ex:bz-changes (Günlük hayatta değişimler)
1. Bir asansör $-2$. kattan $3$. kata gider. 0. kata kadar 2 kat yukarı, oradan da 3 kat daha yukarı çıkar. Değişim $+5$ kattır.
2. $-12$ m'deki bir dalgıç, $0$ m'deki tekneye çıkar. Değişim $+12$ m'dir.
3. Leo'nun hesabında 20 lira var ve 35 lira harcıyor. Bakiye 0'a kadar 20 lira, sonra 15 lira daha aşağı iner. Yeni bakiye $-15$ lira, değişim ise $-35$ liradır.
4. Bir futbol takımı 1 gol atar ve kalesinde 4 gol görür. Bu maçtaki gol farkı $-3$'tür.
:::

::: example ex:bz-change-non (Örnek olmayan bir durum)
Leo şöyle diyor: “$-4$'ten $2$'ye değişim $-2$'dir, çünkü 4'ten 2'ye gidiyorum.” Bu yine rakamları karşılaştırmaktır. Termometredeki sıvı yükseldi, bu yüzden değişim pozitif olmalıdır. İki parçada saymak $+6$ verir.
:::

::: example ex:bz-count-change (0'dan geçen bir değişimi saymak)
Akşam 5'te bir gölün sıcaklığı $3$ °C'dir. Gece boyunca yüzeyi $-2$ °C'ye kadar soğur. Değişimi bulun.

Adım 1. Yönü bulun. $3$'ten $-2$'ye sıcaklık düşer, bu yüzden değişim negatiftir.

Adım 2. Başlangıçtan 0'a kadar sayın. 3'ten 0'a aşağı doğru 3 derecedir.

Adım 3. 0'dan sona kadar sayın. 0'dan $-2$'ye aşağı doğru 2 derecedir.

Adım 4. İki sayımı toplayın ve işareti yazın. Değişim aşağı doğru $3 + 2 = 5$ derecedir, yani $-5$ derecedir.
:::

Başlangıç ve bitiş 0'ın aynı tarafındaysa iki parçaya gerek yoktur. $-9$'dan $-4$'e yukarı doğru 5 adım vardır; değişim $+5$'tir. $-1$'den $-6$'ya aşağı doğru 5 adım vardır; değişim $-5$'tir.

## Başka bir sıfır düzeyine göre aynı değişim

Sıfır düzeyi bir seçimdir. @fig:bz-reference, bir gölün yanındaki bir tepeyi gösteriyor. Denizden ölçüldüğünde tepenin zirvesi $90$ m, gölün yüzeyi $40$ m ve gölün dibi $15$ m'dedir. Gölü inceleyen bir yüzücü, ölçümleri gölün yüzeyinden yapmayı yeğleyebilir. O zaman tepenin zirvesi $50$ m, yüzey $0$ m ve dip $-25$ m olur.

::: figure fig:bz-reference {fig=s10-bz-reference width=1}
İki sıfır düzeyiyle bir tepe ve bir göl. Soldaki ölçek denizden ölçer: 90, 40 ve 15 m. Sağdaki ölçek gölün yüzeyinden ölçer: 50, 0 ve $-25$ m.
:::

İki ölçekteki sayılar farklıdır ama yerler aynıdır. Tepenin zirvesinden gölün yüzeyine iniş, iki ölçekte de 50 m'dir: 90'dan 40'a ve 50'den 0'a. Yüzeyden dibe dalış da iki ölçekte 25 m'dir: 40'tan 15'e ve 0'dan $-25$'e.

::: proposition prop:bz-change-reference (Değişim, sıfır düzeyine bağlı değildir)
Bir ölçeğin sıfır düzeyini kaydırırsanız ölçüm değerleri değişir ama iki yer arasındaki değişim aynı kalır.
:::

::: proof
Sıfır düzeyini kaydırmak yerleri kaydırmaz ve bir adımın uzunluğunu değiştirmez. İki yer arasındaki değişim, yönü belirten işaretle birlikte, bir yerden diğerine olan adım sayısıdır. Ne adım sayısı ne de yön, sıfırın nerede olduğuna bağlıdır. Bu yüzden değişim aynı kalır.
:::

Bir hava durumu tahmininin, ölçeğin sıfırının nerede olduğunu söylemeden “dünden 8 derece daha soğuk” diyebilmesinin nedeni budur. Değişim bir hareketi anlatır ve hareket, sıfırın nerede olduğuyla ilgilenmez.

::: pitfall pit:bz-count-marks (Adımları sayın, çizgileri değil)
$-4$ ile $2$ arasında ölçek üzerinde 7 çizgi vardır: $-4, -3, -2, -1, 0, 1, 2$. Ama aralarında yalnızca 6 adım vardır. Değişim adımları sayar. Hızlı bir kontrol: 0 ile 1 arasında 2 çizgi ve 1 adım vardır, değişim 1'dir.
:::

::: check chk:bz-signed-changes
1. Her değişimi işaretiyle birlikte bulun: $-5$ °C'den $3$ °C'ye; $4$ °C'den $-6$ °C'ye; $-10$ °C'den $-2$ °C'ye.
2. Bir asansör $4$. kattan $-1$. kata gidiyor. Kat cinsinden değişim nedir?
3. Bir uçak denizin 900 m üzerinde uçuyor, bir denizaltı ise $-200$ m'de. Uçak denizaltının kaç metre üzerindedir?
4. Denizden ölçüldüğünde bir mağara $-30$ m'de, bir uçurumun tepesi $45$ m'dedir. Uçurumun tepesinden ölçüldüğünde mağara nerededir?
:::
