---
title: "Yedi karma"
source: content/P4-stochastic-processes/04-mixing-first-look/01-mixt-opening.md
source_hash: "6240a808"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

52 kartlık bir desteyi kaç kez karmanız gerekir? Yanıtlamak için bir karma modeline ve $52!$ sıra üzerindeki bir dağılım ile düzgün dağılım arasındaki uzaklığın bir ölçüsüne ihtiyacımız var.

Model, Kısım 4.5'in tanımladığı iki desteli karmadır. Desteyi ortasına yakın bir yerden kesin ve iki paketi birbirinin içine düşürün. Ölçü, P1'deki [[total-variation-distance|toplam varyasyon uzaklığı]]dır (@def:total-variation). Bu, iki dağılımın aynı olaya verdiği olasılıklar arasındaki en büyük farktır. Sırası bilinen bir destenin $k$ karmasından sonra düzgün dağılıma uzaklık şu tabloda ve @fig:mixt-opening içindeki resimde verilir:

| $k$ | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 |
| ----- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| uzaklık | 1.000 | 1.000 | 1.000 | 1.000 | 0.924 | 0.614 | 0.334 | 0.167 | 0.085 | 0.043 |

Durum uzayının $52! \approx 8 \cdot 10^{67}$ elemanı vardır, dolayısıyla hiçbir program dağılımı tutamaz. Bayer ve Diaconis'in Kısım 4.5'teki bir formülü, bütün sıralar üzerindeki toplamı 52 terimli bir toplama indirger ve bir program onu kesin kesirlerle hesaplar.

::: figure fig:mixt-opening {fig=p4-mixt-opening width=1.0}
Tablonun grafiği. $\frac14$'teki kesikli çizgi, bölümün bir zincirin karıştığını söylemek için kullandığı düzeydir.
:::

Eğri bölümün planını gösterir. Dört karma boyunca hiçbir şey olmuyor gibi görünür. Düşüş 5 ile 8 karma arasında gelir. Ondan sonra uzaklık her yeni karmayla yarıya iner. “Yedi karma yeter” bu düşüş hakkında bir ifadedir ve kabul ettiğimiz düzeye bağlıdır. $\frac12$ düzeyiyle yanıt 7, $\frac14$ ile 8, $0.05$ ile 10'dur.

7 karmadan sonraki $0.334$ uzaklığı bir oyuncu için ne demektir? “İlk kart bir astır” gibi her $B$ olayı için, $B$'nin iki dağılım altındaki olasılıkları en çok $0.334$ kadar farklıdır ve bir olay bu farka ulaşır. Uzaklık sert bir yargıçtır, çünkü en kötü olaya bakar.

## Sorular

Bir karma, sıraların kümesi üzerinde bir Markov zinciridir ve durağan dağılımı düzgündür. Aynı soru sonlu, indirgenemez ve aperiyodik her zincir için sorulur: en kötü başlangıçtan, kaç adım sonra $X_t$'nin dağılımı $\pi$'ye yakındır?

P1'deki teorem, zincire bağlı $C$ ve $\alpha < 1$ sabitleriyle $d_{TV}(\mu P^t, \pi) \le C \alpha^t$ verir (@thm:markov-convergence). Ama sabitleri $P$'nin bir kuvvetinin en küçük elemanından gelir ve bir iskambil destesi için işe yaramazlar. İçinde sayılar olan sınırlara ihtiyacımız var ve bunların problemin büyüklüğüyle, yani kartların $n$ sayısıyla ya da bir döngünün uzunluğuyla nasıl büyüdüğünü bilmek istiyoruz.

Böyle sorularda durumların sayısı büyüktür, ama zincirin çok yapısı vardır. Bölüm bu yapıyı dört biçimde kullanır.

1. Zincirin iki kopyasını aynı olasılık uzayında çalıştırın ve buluşana kadar bekleyin (Kısım 4.3).
2. Durumun tam olarak durağan olduğu rastgele bir an bulun (Kısım 4.4 ve 4.5).
3. Geçiş matrisinin özdeğerlerini bulun (Kısım 4.6).
4. Zincirin ancak nadiren terk ettiği bir durum kümesi arayın (Kısım 4.7).

İlk ikisi uzaklığı üstten sınırlar. Sonuncusu bir zincirin yavaş olduğunu ispatlar, özdeğerler ise ikisini de yapar.

::: check chk:mixt-opening
1. Kaç karma tablodaki uzaklığı $0.1$'in altına indirir?
2. Karılmış bir deste, deste düzgün dağılımlı ise $0.5$ olasılıkla kazandığınız bir oyunda kullanılıyor. 8 karmadan sonra kazanma şansınız hangi sınırlar arasındadır?
3. Tek bir iki desteli karmadan sonra en çok $2^{52}$ sıra olanaklıdır. Bu neden tek bir karmadan sonraki uzaklığın hemen hemen 1 olduğunu ispatlar?
:::
