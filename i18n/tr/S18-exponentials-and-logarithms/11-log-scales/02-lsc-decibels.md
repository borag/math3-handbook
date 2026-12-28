---
title: Desibel
source: content/S18-exponentials-and-logarithms/11-log-scales/02-lsc-decibels.md
source_hash: "3b8a471b"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir sesin şiddeti, bir metrekareden geçen güçtür ve metrekare başına vat ($\mathrm{W/m^2}$) cinsinden ölçülür. Kulak, yaklaşık $10^{-12}$ ile yaklaşık $10\ \mathrm{W/m^2}$ arasındaki şiddetleri duyar. $10\ \mathrm{W/m^2}$ düzeyinde ses acıtmaya başlar. Bu, 13 büyüklük mertebesini kapsayan bir aralıktır. Kulak iki şiddetin farkına bakmaz. Oranlarına bakar: $10^{-6}$ değerinden $10^{-5}$ değerine geçiş, $10^{-5}$ değerinden $10^{-4}$ değerine geçiş kadar büyük duyulur. Bu yüzden mühendisler sesi logaritmik bir ölçekle ölçer.

## Desibel

::: definition def:lsc-decibel (Desibel)
$P_1 > 0$ ve $P_2 > 0$ iki güç ya da iki şiddet olsun. $P_1$ gücü, $P_2$ gücünün $L$ **desibel** üstündedir; burada $L$ şu sayıdır:
$$ L = 10 \log \frac{P_1}{P_2} $$
Bunu $L\ \mathrm{dB}$ diye yazarız. $I$ şiddetindeki bir sesin ses düzeyi, onun $I_0 = 10^{-12}\ \mathrm{W/m^2}$ referans değerinin üstündeki düzeyidir:
$$ L = 10 \log \frac{I}{I_0}\ \mathrm{dB}. $$
:::

$I_0$ referans değeri, genç bir kulağın duyabildiği 1000 hertzlik en kısık sese yakındır. Bu sesin düzeyi $10 \log 1 = 0$ dB olur. Bir metre uzaktaki konuşmanın şiddeti yaklaşık $10^{-6}\ \mathrm{W/m^2}$ olduğundan düzeyi $10 \log \frac{10^{-6}}{10^{-12}} = 10 \log 10^6 = 60$ dB olur. 0 dB'in altında bir düzey de olabilir: bu, şiddetin $I_0$ değerinden küçük olduğu anlamına gelir.

İlk birim, Alexander Graham Bell'in adını taşıyan bel idi: $\log \frac{P_1}{P_2}$. Günlük kullanım için çok büyüktü. Mühendisler onun onda birini aldılar ve buna desibel dediler. Logaritmanın on katını almak, her 10 çarpanı için 10 desibel saymakla aynıdır. Desibelden oranlara dönmek için logaritmanın ters işlemini yapar, 10'un kuvvetini alırız (@prop:logd-cancel):
$$ \frac{P_1}{P_2} = 10^{L/10}. $$

## Desibel kuralları

@fig:lsc-db-ruler oranları ve desibel karşılıklarını tek bir ölçekte gösteriyor. Şiddet 10 katına çıkınca düzey 10 dB, 100 katına çıkınca 20 dB, 2 katına çıkınca yaklaşık 3 dB artar.

::: figure fig:lsc-db-ruler {fig=s18-lsc-db-ruler width=1}
Güç oranları (üstte) ve desibel değerleri (altta). Her 10 çarpanı 10 dB, her 2 çarpanı yaklaşık 3 dB ekler. 1'den küçük bir oranın desibel değeri negatiftir.
:::

::: proposition prop:lsc-db-rules (Desibel kuralları)
1. $10^m$ oranı, her gerçek $m$ için $10m$ dB'dir.
2. $r$ oranı iki oranın çarpımı $r_1 r_2$ ise $r$ oranının desibeli, $r_1$ ve $r_2$ oranlarının desibellerinin toplamıdır.
3. 2 çarpanı $10 \log 2 \approx 3.01$ dB, $\frac12$ çarpanı yaklaşık $-3.01$ dB eder.
:::

::: proof
1. @prop:logd-cancel gereğince $10 \log 10^m = 10m$.
2. Çarpım kuralı (@thm:logl-product) gereğince $10 \log(r_1 r_2) = 10 \log r_1 + 10 \log r_2$.
3. $\log 2 \approx 0.30103$ ve @prop:logl-reciprocal gereğince $10 \log \frac12 = -10 \log 2$.
:::

Böylece $20 = 2 \cdot 10$ oranı $3 + 10 = 13$ dB, $4 = 2 \cdot 2$ oranı yaklaşık $3 + 3 = 6$ dB eder. Bu kurallarla birçok oran için hesap makinesi gerekmez.

::: example ex:lsc-street (Konuşmadan işlek bir caddeye)
Konuşma 60 dB, işlek bir cadde 80 dB. Caddenin şiddeti, konuşmanın şiddetinin kaç katıdır?

Fark 20 dB olduğundan oran $10^{20/10} = 100$ olur. Caddenin sesi, aynı büyüklükteki bir yüzeye konuşmanın 100 katı güç taşır.
:::

## İki kaynak birlikte

İki ses kaynağı kulağa güçlerini gönderir ve güçler toplanır. Desibel cinsinden düzeyler toplanmaz.

::: example ex:lsc-two-equal (İki eşit kaynak)
Bir makine, bir işçinin bulunduğu yerde 60 dB veriyor. Aynı türden ikinci bir makine açılıyor. Düzey şimdi kaçtır?

Bir makine $I = 10^{-12} \cdot 10^{6} = 10^{-6}\ \mathrm{W/m^2}$ verir. İki makine $2 \cdot 10^{-6}\ \mathrm{W/m^2}$ verir. Düzey şudur:
$$ 10 \log \frac{2 \cdot 10^{-6}}{10^{-12}} = 10 \log 2 + 10 \log 10^6 \approx 3 + 60 = 63\ \mathrm{dB}. $$
:::

Aynı biçimde $n$ eşit kaynak, tek kaynaktan $10 \log n$ dB fazla verir. On eşit makine $60 + 10 = 70$ dB verir.

::: pitfall pit:lsc-db-sum
Bir öğrenci şöyle diyor: “60 dB veren iki makine 120 dB verir.” Oysa 120 dB, 60 dB'in $10^{6}$ çarpanı kadar üstündedir. Bu, iki makine değil, bir milyon makine demektir. Desibeller, oranlar çarpıldığında toplanır. İki güç toplanırken düzeyleri şiddete çevirin, şiddetleri toplayın ve yeniden desibele çevirin.
:::

::: example ex:lsc-unequal (Sesi yüksek ve sesi kısık iki kaynak)
70 dB'lik bir kaynak ile 60 dB'lik bir kaynak birlikte ses veriyor. Düzeyi bulun.

Şiddetler $10^{-5}$ ve $10^{-6}\ \mathrm{W/m^2}$'dir. Toplam $1.1 \cdot 10^{-5}$ eder ve düzeyi $10 \log(1.1 \cdot 10^{7}) = 70 + 10 \log 1.1 \approx 70.4$ dB olur.
:::

Toplam düzeyi neredeyse yalnızca sesi daha yüksek olan kaynak belirler. @fig:lsc-two-sources, 60 dB'lik bir kaynak ile $L$ düzeyindeki ikinci bir kaynağın toplam düzeyini gösteriyor. Toplam düzey, sesi daha yüksek olan kaynağın düzeyini en çok $10 \log 2 \approx 3.01$ dB aşar. İki düzey arasındaki fark 10 dB ya da daha fazlaysa toplam, sesi yüksek olan kaynağın düzeyine çok yakındır.

::: figure fig:lsc-two-sources {fig=s18-lsc-two-sources width=0.85}
60 dB'lik bir kaynak ile $L$ dB'lik bir kaynağın toplam düzeyi $T = 10 \log(10^6 + 10^{L/10})$. Kesikli çizgi iki düzeyden büyük olanıdır. İki düzey eşit olduğunda fark en büyüktür ve yaklaşık 3 dB'dir.
:::

## Uzaklık ve güvenlik

Küçük bir kaynaktan uzakta, gücü bir küre üzerine yayılır. Kürenin alanı, yarıçapı olan $r$'nin karesiyle orantılı büyür, bu yüzden şiddet $\frac{1}{r^2}$ ile orantılıdır. Uzaklığı 2 katına çıkarırsak şiddet dörtte birine iner ve düzey $10 \log 4 \approx 6$ dB düşer. 10 kat uzağa gidersek düzey $10 \log 100 = 20$ dB düşer.

Günde 8 saat, yıllarca duyulan 85 dB'lik bir ses kulağa zarar verebilir. Amerika Birleşik Devletleri'ndeki Ulusal İş Sağlığı ve Güvenliği Enstitüsü bu sınırı çalışanlar için önerir [@niosh1998]. Her 3 dB artış şiddeti yaklaşık iki katına çıkarır; bu kurala göre güvenli süre yarıya iner. @fig:lsc-safe-time süreleri gösteriyor. Yüksek sesli kulaklıkların ya da bir kulübün düzeyi olan 100 dB'de güvenli süre günde yaklaşık 15 dakikadır.

::: figure fig:lsc-safe-time {fig=s18-lsc-safe-time width=0.75}
Güvenli dinlemenin günlük süreleri: 85 dB'de 8 saat ve her 3 dB artışta yarısı. Desibelde eşit adımlar, sürede eşit çarpanlar verir.
:::

::: check chk:lsc-decibels
1. 1000, 50 ve 0.001 oranlarını desibele çevirin.
2. Bir sesin düzeyi 45 dB. Şiddeti nedir?
3. Üç eşit vantilatör birlikte 55 dB veriyor. Bir vantilatör kaç dB verir?
4. Bir hoparlör 1 m uzaklıkta 90 dB veriyor. 4 m uzaklıkta düzey kaçtır?
:::
