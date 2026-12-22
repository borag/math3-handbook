---
title: Kayan noktada FFT
source: content/C1-numerical-analysis/05-trigonometric-fft/07-tgi-rounding.md
source_hash: "687d7fd4"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

FFT, doğrudan toplamdan çok daha az işlem yapar. Hızının bedelini doğrulukla mı öder? FFT'nin her çıktısı $\log_2 N$ kelebekten geçer. Doğrudan toplamın her çıktısı ise $N$ çarpımın toplamıdır. Bölüm 1, özyinelemeli toplamın hatasının terim sayısıyla artabileceğini gösterdi (@thm:flp-recursive-sum). Bu yüzden ikisinden daha doğru olanın FFT olmasını bekleriz ve öyledir.

## Sınır

Radix-2 FFT'nin her aşaması $N/2$ kelebek uygular. Matris olarak yazıldığında $\lvert w \rvert = 1$ olan bir kelebek, $\mathbb{C}^{2}$ üzerinde bir üniter dönüşümün $\sqrt{2}$ katıdır. Bu yüzden her aşama bir üniter matrisin $\sqrt{2}$ katıdır ve 2-normunda bağıl hataları büyütmez. @def:flp-standard-model içindeki standart modelde, hesaplanmış bir kelebeğin bağıl hatası $u$'nun birkaç katıdır. Buna hesaplanmış döndürme çarpanının $\mu$ hatası eklenir. $\log_2 N$ aşama boyunca bu bağıl hatalar toplanır. Higham [@higham2002] bunu kesinleştirir. Hesaplanmış döndürme çarpanlarının hataları en çok $\mu$ ise, $x$'in hesaplanmış dönüşümü $\hat{y}$ şunu sağlar:
$$ \frac{\lVert \hat{y} - y \rVert_2}{\lVert y \rVert_2} \le \frac{\eta \log_2 N}{1 - \eta \log_2 N}, \qquad \eta = \mu + \gamma_4 (\sqrt{2} + \mu), \qquad \gamma_4 = \frac{4u}{1 - 4u} . $$ {#eq:tgi-fft-error}
Döndürme çarpanları doğru hesaplandığında $\mu$, $u$'nun küçük bir katıdır ve sınır yaklaşık $10 u \log_2 N$ olur. $N = 2^{20}$ için bu $200 u \approx 2 \cdot 10^{-14}$ eder. Go paketinin testi, gidiş dönüş sonucunu $10 u \log_2 N$ ile karşılaştırır.

Doğrudan toplamda @thm:flp-recursive-sum, her çıktının hatasını yaklaşık $N u \sum_j \lvert x_j \rvert \le N^{3/2} u \lVert x \rVert_2$ ile sınırlar. $N$ çıktı üzerinden karelerin toplamını alıp @prop:cip-dft-unitary gereğince geçerli olan $\lVert y \rVert_2 = \sqrt{N} \lVert x \rVert_2$ normuna bölersek mertebesi $N^{3/2} u$ olan bir bağıl sınır elde ederiz. Yani doğrudan toplamın en kötü durum sınırı $N$'nin bir kuvveti gibi, FFT'ninki ise $\log N$ gibi artar.

## Bir ölçüm

Bu türden sınırlar karamsardır, çünkü yuvarlama hatalarının işaretleri rastgeledir ve kısmen birbirini götürür. @fig:tgi-rounding, rastgele karmaşık vektörler için bir dönüşümün ve ardından tersinin hatasını ölçer.

::: figure fig:tgi-rounding {fig=c1-tgi-rounding width=0.95}
Uzunluğu $N$ olan rastgele bir karmaşık $x$ vektörü için, bir dönüşümün ve ardından tersinin $\lVert x' - x \rVert_2/\lVert x \rVert_2$ bağıl hatası, $u$ biriminde, 10'un kuvvetleri ölçeğinde. FFT'nin (vurgulu, $N = 4, \dots, 2^{16}$) hataları $0.8u$ ile $4.4u$ arasındadır ve $\log N$ gibi artar. Doğrudan toplam (siyah, $N$ en çok $2^{12}$) $N = 4096$'da $13.9u$'ya ulaşır ve $\sqrt{N}$ gibi artar.
:::

FFT'nin ölçülen hatası @eq:tgi-fft-error sınırının çok altındadır ve yaklaşık $\log_2 N$ kadar yavaş artar: $N = 64$'te $2.1u$, $N = 65\,536$'da $4.4u$ olur. Doğrudan toplam $\sqrt{N}$ gibi artar. Bu, rastgele yuvarlama hatalı $N$ terimli bir toplamın tipik artışıdır. $N = 4096$'da doğrudan toplamın hatası şimdiden FFT'nin hatasının 4 katıdır. Hız ve doğruluk birlikte gider.

Sınır norm bazındadır. Bir karşı örnek, küçük elemanlar hakkında hiçbir şey söylemediğini gösterir. @fig:tgi-coefficients içinde $e^{\sin x}$ fonksiyonunun $k \ge 16$ için katsayıları kesin aritmetikte $10^{-18}$'in altındadır, ama hesaplanmış olanlar $10^{-16}$ civarında dağılır. Bunların bağıl hatası $\%100$ ya da daha fazladır. Oysa bütün vektörün hatası, en büyük elemanlarına göre ölçüldüğünde $u$'nun birkaç katıdır. Aynı biçimde @sec:tgi-spectral içindeki hesaplanmış spektral türev $10^{-14}$'ün altına inemez ve hata sonra $N$ ile yavaşça artar. @fig:tgi-spectral bunu gösterir.

## Döndürme çarpanları

Go fonksiyonu her $e^{-2\pi i k/m}$ çarpanını bir kosinüs ve bir sinüsten hesaplar. Bu, @eq:tgi-fft-error içinde mertebesi $u$ olan bir $\mu$ verir. Cazip bir kısayol, $w^{k + 1} = w \cdot w^{k}$ indirgeme bağıntısını kullanır.

::: pitfall pit:tgi-twiddle-recurrence
Döndürme çarpanlarını tekrarlı çarpmayla hesaplamayın. İndirgeme bağıntısıyla hesaplanan $w^{k}$'nin hatası $k u$ gibi artar. $k < N/2$ üzerinde ölçüldüğünde $N = 2^{10}$ için $1.8 \cdot 10^{-14}$, $N = 2^{16}$ için $6.8 \cdot 10^{-13}$ ve $N = 2^{20}$ için $2.3 \cdot 10^{-11}$ değerine ulaşır, bu da yaklaşık $2 \cdot 10^{5} u$ eder. O zaman @eq:tgi-fft-error içinde $\mu$ baskın olur ve FFT doğruluğunu kaybeder. Her çarpanı doğrudan hesaplayın ya da birkaç adımda bir doğrudan hesaplanmış bir değerden yeniden başlayan bir indirgeme bağıntısı kullanın.
:::

::: check chk:tgi-rounding
1. $10 u \log_2 N$ sınırını çift duyarlıkta $N = 2^{30}$ için hesaplayın.
2. $N/2$ kelebekten oluşan bir aşama, 2-normunda bağıl hataları neden büyütmez?
3. Bir dönüşümün elemanları $F_0 = 10^{3}$ ve $F_5 = 10^{-12}$. Hesaplanmış $F_5$'te yaklaşık kaç doğru basamak bekleyebilirsiniz?
:::
