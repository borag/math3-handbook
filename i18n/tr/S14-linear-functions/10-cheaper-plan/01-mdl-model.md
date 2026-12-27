---
title: Doğrusal modeller
source: content/S14-linear-functions/10-cheaper-plan/01-mdl-model.md
source_hash: "5dc9f3f5"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir su deposunda 600 litre su var. Deponun altındaki bir musluk her dakika 25 litre su akıtıyor. $t$ dakika sonra depoda ne kadar su vardır? Su 600 litreden başlar ve her dakika 25 litre azalır, bu yüzden $t$ dakika sonra $V = 600 - 25t$ olur. Bu, $t$'nin bir [[linear-function|doğrusal fonksiyonudur]]. Eğimi $-25$, başlangıç değeri 600'dür.

Kural için formül yetmez. Depo, $600 - 25t = 0$ olduğunda, yani $t = 24$'te boşalır. Bundan sonra formül negatif hacimler verir ama depo boş kalır. Bu yüzden kural yalnızca 0 ile 24 dakika arasındaki süreler için geçerlidir. @fig:mdl-tank kuralı bir doğru parçası olarak gösteriyor.

::: figure fig:mdl-tank {fig=s14-mdl-tank width=0.6}
$t$ 0 ile 24 dakika arasındayken depodaki su: $V = 600 - 25t$. Model, doğrunun $(0, 600)$ noktasından $(24, 0)$ noktasına giden kesiksiz parçasıdır. Doğrunun kesikli çizgili, negatif hacimli kısmı hikâyeye ait değildir.
:::

## Doğruyla model

S11'de bir [[model|model]], sözel bir problemi denkleme çeviriyordu. Burada bir hikâye fonksiyona dönüşür.

::: definition def:mdl-linear (Doğrusal model) {lean="none: the school name for a linear function x to m times x plus b together with the meaning of x and y in a story and the inputs that make sense"}
Bir hikâyenin **doğrusal model**i, hikâyedeki iki nicelik için $y = mx + b$ biçimindeki bir doğrusal fonksiyon ve onunla birlikte üç bilgidir. Birincisi, $x$ ve $y$'nin birimleriyle birlikte anlamıdır. İkincisi, $m$ değişim oranının ve $b$ başlangıç değerinin anlamıdır. Üçüncüsü, fonksiyonun hikâyeyi anlattığı $x$ girdilerinin kümesidir.
:::

Doğrusal model, bir niceliğin sabit bir [[rate|değişim oranıyla]] değiştiği hikâyelere uyar. $m$ değişim oranı, Bölüm 2'deki gibi, $x$'in her birimi için $y$'nin değişimidir. $b$ başlangıç değeri, $y$'nin $x = 0$ için aldığı değerdir; yani Bölüm 3'teki [[y-intercept|y-kesenidir]].

::: example ex:mdl-tank (Depo)
Deponun modeli $V = -25t + 600$'dür. Burada $t$ dakika cinsinden süre, $V$ litre cinsinden su hacmidir. $-25$ değişim oranı, deponun her dakika 25 litre kaybettiğini söyler. 600 başlangıç değeri, başlangıçtaki hacimdir. Model $0 \leq t \leq 24$ için geçerlidir.
:::

::: example ex:mdl-parking (Örnek olmayan bir durum: saatlik otopark)
Bir otopark her saat ya da saatin bir kısmı için 3 lira alıyor. 20 dakika park etmek 3 lira, 1 saat 20 dakika park etmek 6 lira tutuyor. Ücret her tam saatte sıçrar ve aralarda aynı kalır, bu yüzden grafiği bir doğru değil, bir merdivendir. Bu hikâyeye uyan bir doğrusal model yoktur. Değişim oranı saatte 3 lira olan bir doğrusal model, 1 saat 20 dakika için 4 lira verir ama otopark 6 lira alır.
:::

## Modellerin toplamı ve farkı

Birçok tutar parçalardan oluşur. Bir aile spor salonuna ve havuza para öder, toplam da iki tutarın toplamıdır. Sıradaki önerme, toplamın yine bir doğrusal model olduğunu söyler.

::: proposition prop:mdl-sum (Doğrusal modellerin toplamı ve farkı)
Her $x$ sayısı için
$$(m_1 x + b_1) + (m_2 x + b_2) = (m_1 + m_2)x + (b_1 + b_2)$$
ve
$$(m_1 x + b_1) - (m_2 x + b_2) = (m_1 - m_2)x + (b_1 - b_2).$$
Yani aynı girdideki iki doğrusal modelin toplamı ve farkı birer doğrusal modeldir. Değişim oranları toplanır ya da çıkarılır, başlangıç değerleri de öyle.
:::

::: proof
S11'deki gibi parantezleri kaldırın, $x$'li terimleri ve sayıları toplayın: $m_1 x + m_2 x = (m_1 + m_2)x$ olur ve $b_1 + b_2$ kalır. Fark için eksi işareti $m_2 x$ ve $b_2$'nin işaretlerini değiştirir, böylece $m_1 x - m_2 x = (m_1 - m_2)x$ ve $b_1 - b_2$ elde ederiz.
:::

Örneğin bir spor salonuna kayıt için 40 lira, sonra her ay 15 lira ödeniyor. Bir havuza kayıt için 20 lira, sonra her ay 10 lira ödeniyor. $x$ ay sonra aile $(15x + 40) + (10x + 20) = 25x + 60$ lira ödemiş olur. Birlikte, 60 liralık bir başlangıçtan sonra her ay 25 lira öderler.

## İki bilgiden bir model

Çoğu zaman bir hikâye değişim oranını vermez. İki bilgi verir: doğrunun iki noktası. O zaman modeli Bölüm 4'teki yöntemle buluruz.

::: example ex:mdl-print (Afişler)
Bir dükkân afiş basıyor. 20 afişlik bir sipariş 110 lira, 50 afişlik bir sipariş 230 lira tutuyor. Dükkân her sipariş için tek bir sabit ücret ve her afiş için tek bir fiyat alıyor. Sipariş tutarı için bir doğrusal model yazın.

Adım 1. Nicelikleri adlandırın. $x$ afiş sayısı, $y$ siparişin tutarı olsun. Bilgiler $(20, 110)$ ve $(50, 230)$ noktalarıdır.

Adım 2. Değişim oranını bulun. Eğim $\frac{230 - 110}{50 - 20} = \frac{120}{30} = 4$ olur. Yani her afiş 4 lira tutar.

Adım 3. Başlangıç değerini bulun. $110 = 4 \times 20 + b$ eşitliğinden $b = 30$ elde ederiz. Bir sipariş için sabit ücret 30 liradır.

Adım 4. Modeli ve girdilerini yazın. Model $y = 4x + 30$'dur ve $x \geq 1$ doğal sayıları için geçerlidir. Kontrol edin: $4 \times 50 + 30 = 230$.
:::

::: pitfall pit:mdl-swap (Değişim oranıyla başlangıç değeri yer değiştirmiş)
Bir taksi açılışta 4 lira, her kilometre için 3 lira alıyor. Nam $y = 4x + 3$ yazıyor. Onun modeline göre 10 km'lik bir yolculuk 43 lira tutar ama taksi $4 + 3 \times 10 = 34$ lira alır. $x$ ile birlikte yazılan sayı değişim oranıdır, yani her kilometre için alınan ücrettir. Doğru model $y = 3x + 4$'tür. Bir modeli, elle hesaplayabileceğiniz bir girdiyle deneyin.
:::

::: check chk:mdl-model
1. Bir bisiklet kiralama yeri başlangıçta 8 lira, her saat için 3 lira alıyor. Ücret için bir doğrusal model yazın ve eğimin ve başlangıç değerinin ne anlama geldiğini söyleyin. 5 saat ne kadar tutar?
2. Bir havuzda 1200 litre su var ve bir pompa her dakika 150 litre ekliyor. Havuz 3000 litrede dolar. Havuzdaki su için bir model yazın ve modelin geçerli olduğu süreleri verin.
3. Bir dergi 3 ay için 50 lira, 8 ay için 100 lira tutuyor; sabit bir ücret ve her ay için bir fiyat var. Tutar için bir doğrusal model bulun.
4. Bir taksi her kilometre ya da kilometrenin bir kısmı için 5 lira alıyor. Ücret için bir doğrusal model var mıdır? Açıklayın.
:::
