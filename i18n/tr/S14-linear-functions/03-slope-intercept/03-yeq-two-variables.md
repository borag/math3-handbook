---
title: 2x + 3y = 6 gibi denklemler
source: content/S14-linear-functions/03-slope-intercept/03-yeq-two-variables.md
source_hash: "e8c3a3a8"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir dükkân kalemlerin tanesini 2 liraya, defterlerin tanesini 3 liraya satıyor. Mai tam 12 lira harcıyor. Kaç kalem ve kaç defter alabilir? Kalem sayısına $x$, defter sayısına $y$ deyin. O zaman
$$2x + 3y = 12.$$
Bu denklemin iki bilinmeyeni var. Birden fazla cevabı var: hiç defter almadan 6 kalem, 3 kalem ve 2 defter ya da hiç kalem almadan 4 defter. Düzlemde bu cevaplar $(6, 0)$, $(3, 2)$ ve $(0, 4)$ noktalarıdır. Hepsi bir doğru üzerinde durur. Bu kısımda bunun nedenini göreceğiz.

## İki bilinmeyenli birinci dereceden denklemler

::: definition def:yeq-two-var (İki bilinmeyenli birinci dereceden denklem) {lean="none: the school name for an equation p x + q y = r in the unknowns x and y, with the numbers p and q not both 0"}
$p$, $q$ ve $r$ birer sayı olsun ve $p$ ile $q$ aynı anda 0 olmasın. $x$ ve $y$ bilinmeyenlerindeki $px + qy = r$ denklemine **iki bilinmeyenli birinci dereceden denklem** denir. Bu denklemin bir [[solution|çözümü]], denklemi doğru yapan $(x, y)$ sayı ikilisidir.
:::

Burada $p$, $q$ ve $r$ harflerini kullanıyoruz. Böylece $m$ eğimiyle ve $b$ $y$-keseniyle karışmazlar. Başka kitaplar $ax + by = c$ yazar.

Bazı örnekler: $p = 2$, $q = 3$, $r = 12$ olan $2x + 3y = 12$; $p = 1$, $q = -1$, $r = 0$ olan $x - y = 0$; $0x + 1y = 5$ demek olan $y = 5$ ve $1x + 0y = -2$ demek olan $x = -2$. $y = mx + b$ denklemi de bu türdendir, çünkü $-mx + y = b$ ile aynıdır.

$xy = 6$ ve $x^{2} + y = 3$ denklemleri birinci dereceden değildir. Birincisinde $x$, $y$ ile çarpılıyor. İkincisinde $x$'in karesi alınıyor. Bunların grafikleri doğru değil, eğridir.

Bir çözüm bir ikilidir ve bir ikili düzlemin bir noktasıdır. Bu yüzden iki bilinmeyenli bir denklemin çözümleri bir resim oluşturur: denklemi doğru yapan bütün $(x, y)$ noktalarının kümesi. Bunu, bir kuraldaki gibi, denklemin grafiği olarak adlandırırız.

## Grafik bir doğrudur

::: theorem thm:yeq-two-var-line (px + qy = r denkleminin grafiği)
$px + qy = r$ iki bilinmeyenli birinci dereceden bir denklem olsun.

1. $q \neq 0$ ise çözümleri, eğimi $-\tfrac{p}{q}$ ve $y$-keseni $\tfrac{r}{q}$ olan $y = -\tfrac{p}{q}x + \tfrac{r}{q}$ doğrusunun noktalarıdır.
2. $q = 0$ ise çözümleri, $x = \tfrac{r}{p}$ düşey doğrusunun noktalarıdır.
:::

::: proof
1. $q \neq 0$ olsun. Denklemi, bir formülde [[change-the-subject|değişkeni yalnız bıraktığımız]] zamanki gibi, S11'deki hamlelerle değiştiririz. İki yandan $px$ çıkarın: $qy = -px + r$. Her terimi 0 olmayan $q$'ya bölün: $y = -\tfrac{p}{q}x + \tfrac{r}{q}$. Her adımdan geri dönülebilir: $q$ ile çarpar ve $px$ eklersek ilk denklemi buluruz. Bu yüzden bir $(x, y)$ ikilisi, ancak ve ancak son denklemi doğru yapıyorsa ilk denklemi doğru yapar. İki denklemin çözümleri aynıdır. Bölüm 2'ye göre son denklemin çözümleri, eğimi $-\tfrac{p}{q}$ olan bir doğrunun noktalarıdır.
2. $q = 0$ olsun. O zaman $p \neq 0$ ve denklem $px = r$ olur. Çözümleri, $x = \tfrac{r}{p}$ olan ve $y$'si herhangi bir sayı olan ikililerdir. Bunlar, $(\tfrac{r}{p}, 0)$ noktasından geçen düşey doğrunun noktalarıdır.
:::

Demek ki iki bilinmeyenli her birinci dereceden denklemin grafiği bir doğrudur. Karşıtı da doğrudur. $x = k$ düşey doğrusu, $1x + 0y = k$ denkleminin grafiğidir. Düşey olmayan bir doğru, @thm:yeq-unique gereği bir $y = mx + b$ denkleminin grafiğidir ve bu denklem $-mx + 1y = b$ ile aynıdır. Yani düzlemin doğruları ile iki bilinmeyenli birinci dereceden denklemler birbirine karşılık gelir.

Dükkâna dönelim. $2x + 3y = 12$ denklemi $3y = -2x + 12$ ve $y = -\tfrac{2}{3}x + 4$ verir. Grafiği, eğimi $-\tfrac{2}{3}$ ve $y$-keseni 4 olan doğrudur. Bir kalem fazla almak, $\tfrac{2}{3}$ defter eksik almak demektir. Hikâyede yalnızca doğal sayılar anlamlıdır, bu yüzden Mai'nin doğru üzerinde $(0, 4)$, $(3, 2)$ ve $(6, 0)$ olmak üzere üç seçeneği vardır.

## Eksenleri kestiği iki noktayla çizmek

$px + qy = r$ denkleminde doğrunun eksenleri kestiği noktaları bulmak kolaydır. $y$-kesenini bulmak için $x = 0$ koyun, $x$-kesenini bulmak için $y = 0$ koyun.

::: example ex:yeq-intercept-method (2x + 3y = 6 doğrusunu çizmek)
@fig:yeq-two-intercepts içindeki gibi $2x + 3y = 6$ doğrusunu çizin.

Adım 1. $x = 0$ koyun: $3y = 6$, yani $y = 2$. Doğru $(0, 2)$ noktasından geçer.

Adım 2. $y = 0$ koyun: $2x = 6$, yani $x = 3$. Doğru $(3, 0)$ noktasından geçer.

Adım 3. $(0, 2)$ ve $(3, 0)$ noktalarından geçen doğruyu çizin.

Adım 4. Üçüncü bir çözümle kontrol edin. $x = 6$ için: $12 + 3y = 6$, yani $3y = -6$ ve $y = -2$. $(6, -2)$ noktası çizimdeki doğru üzerindedir.
:::

::: figure fig:yeq-two-intercepts {fig=s14-yeq-two-intercepts width=0.55}
$2x + 3y = 6$ doğrusu, eksenleri kestiği $(0, 2)$ ve $(3, 0)$ noktaları üzerinden çizilmiş. Üçüncü bir çözüm olan $(6, -2)$ de bu doğru üzerindedir. Eğim $-\tfrac{2}{3}$'dir.
:::

Bu yöntem, $x$-keseni ve $y$-keseni tam sayı olduğunda hızlıdır. $x - y = 0$ gibi orijinden geçen bir doğruda işe yaramaz, çünkü bu doğru iki ekseni de aynı $(0, 0)$ noktasında keser. O zaman $(1, 1)$ gibi ikinci bir noktaya ihtiyacımız olur.

## Yatay ve düşey doğrular

İki özel durumun denklemleri kısadır.

- $(a, k)$ noktasından geçen yatay doğru $y = k$'dir. Üzerindeki her noktanın ikinci koordinatı, birinci koordinatı ne olursa olsun $k$'dir. Eğimi 0'dır.
- $(k, a)$ noktasından geçen düşey doğru $x = k$'dir. Üzerindeki her noktanın birinci koordinatı $k$'dir. Eğimi tanımsızdır ve bir fonksiyonun grafiği değildir, ama $x = k$ denkleminin grafiğidir.

Örneğin yatay eksen $y = 0$ doğrusu, düşey eksen $x = 0$ doğrusudur.

::: example ex:yeq-rewrite (y = mx + b biçiminde yazmak)
$4x - 2y = 10$ denklemini $y = mx + b$ biçiminde yazın ve eğimi ile $y$-kesenini söyleyin.

Adım 1. İki yandan $4x$ çıkarın: $-2y = -4x + 10$.

Adım 2. Her terimi $-2$'ye bölün: $y = 2x - 5$.

Adım 3. Eğim 2, $y$-keseni $-5$'tir.

Adım 4. Bir noktayla kontrol edin. $x = 0$ için $y = -5$ ve $4 \times 0 - 2 \times (-5) = 10$. Tutuyor.
:::

::: pitfall pit:yeq-divide-all (Her terimi bölün)
Leo, $3y = -2x + 6$ denkleminde $y$'yi yalnız bırakıyor ve $y = -2x + 2$ yazıyor. 6'yı 3'e böldü ama $-2x$'i bölmedi. Bir denklemin bir yanını 3'e böldüğümüzde o yanın tamamını, yani her terimi bölmemiz gerekir: $y = -\tfrac{2}{3}x + 2$. Bir kontrol hatayı bulur: Leo'nun doğrusu $(1, 0)$ noktasından geçer, ama $2 \times 1 + 3 \times 0 = 2$'dir, 6 değil.
:::

::: check chk:yeq-two-var
1. Şunlardan hangileri iki bilinmeyenli birinci dereceden denklemdir: $3x - y = 7$, $xy = 4$, $y = 9$, $x^{2} - y = 1$?
2. $x + 2y = 8$ denklemini $y = mx + b$ biçiminde yazın. Eğimi, $y$-kesenini ve $x$-kesenini söyleyin.
3. $3x - 4y = 12$ doğrusunu, eksenleri kestiği iki noktayı kullanarak çizin.
4. $(-3, 5)$ noktasından geçen yatay doğrunun ve düşey doğrunun denklemlerini yazın.
:::
