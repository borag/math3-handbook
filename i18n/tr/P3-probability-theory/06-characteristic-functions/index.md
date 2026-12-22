---
title: Karakteristik fonksiyonlar ve Lévy süreklilik teoremi
source: content/P3-probability-theory/06-characteristic-functions/index.md
source_hash: "49b3ebcc"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Yoğunluğu $1/(\pi(1 + x^2))$ olan standart Cauchy dağılımından $10\,000$ değer çekin. @ex:slaw-cauchy-means, bu değerlerin birikimli ortalamalarının bir değere yerleşmediğini gösterdi. Tohum $1$ ile bu bölümün Go programı, $100$, $1000$ ve $10\,000$ değerden sonra $-0.4853$, $1.5999$ ve $1.0232$ ortalamalarını verir. Moment üreten fonksiyon da işe yaramaz: her $t \ne 0$ için $\mathbb{E}[e^{tX}] = \infty$ olur. Şimdi $e^{tx}$ gerçek üstelini, modülü $1$ olan $e^{itx} = \cos tx + i \sin tx$ karmaşık üsteliyle değiştirin. Bu üstelin örneklem üzerindeki ortalaması her $t$ için bir karmaşık sayıdır ve $e^{-\lvert t \rvert}$ değerine yakındır. $t = 1$ için program $0.3568 - 0.0027i$ verir, karşılaştırma değeri $e^{-1} = 0.3679$'dur. @fig:chf-opening bütün eğriyi çizer.

::: figure fig:chf-opening {fig=p3-chf-opening width=1.0 panels=2}
$10\,000$ standart Cauchy değeri üzerinde $e^{itx}$ ortalaması, $[-5, 5]$ aralığındaki $81$ nokta $t$ için. (a) Gerçek kısım (noktalar), $e^{-\lvert t \rvert}$ ile birlikte. (b) Sanal kısım (noktalar); kesin değeri $0$'dır, iki yanında $1/\sqrt{10\,000} = 0.01$ genişliğinde bir bant vardır (gölgeli). Değerler numpy üretecinden, tohum $1$ ile alınmıştır.
:::

$\varphi_X(t) = \mathbb{E}[e^{itX}]$ fonksiyonu $X$'in karakteristik fonksiyonudur. Her dağılım ve her gerçek $t$ için vardır, dağılımı belirler ve bağımsız değişkenlerin toplamlarını çarpımlara çevirir. Bu üç olgu onu olasılığın limit yasaları için ana araç yapar. Bu bölüm bunları ispatlar. Ters çevirme formülü, dağılımı $\varphi_X$'ten geri kazanır. $\varphi_X$'in $0$'daki türevleri momentleri verir; $e^{ix}$ için bir Taylor sınırı hatayı denetler. Lévy süreklilik teoremi, limit $0$'da sürekli olmak koşuluyla, dağılımların zayıf yakınsaması ile karakteristik fonksiyonlarının yakınsamasının denk olduğunu söyler. Bu araçlarla P1'in ispatsız kullandığı teoremleri ispatlarız: moment üreten fonksiyonlar için teklik ve süreklilik teoremlerini ve varyansı sonlu her dağılım için merkezî limit teoremini. Son kısım teoriyi Cramér ve Wold yöntemiyle rastgele vektörlere genişletir ve hangi fonksiyonların karakteristik fonksiyon olduğunu gösterir.

Go örnekleri, tohumlu örneklemlerin ampirik karakteristik fonksiyonlarını hesaplar ve karakteristik fonksiyonları ters çevirerek yoğunlukları bulur. Go'nun `rand.New(rand.NewPCG(s, 2026))` üreteci için bir $s$ tohumu adlandırırlar. Şekil programları numpy üretecini kullanır, bu yüzden örneklemleri Go örneklerininkilerden farklıdır.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- karmaşık rastgele değişkenlerle ve beklenen değerleriyle hesap yapmak ve $\lvert \mathbb{E}[Z] \rvert \le \mathbb{E}\lvert Z \rvert$ eşitsizliğini kullanmak;
- yaygın dağılımların ve bağımsız değişkenlerin toplamlarının karakteristik fonksiyonlarını bulmak;
- bir dağılımı, yoğunluğu ya da atomu karakteristik fonksiyonundan ters çevirme formülüyle geri kazanmak;
- momentleri bir karakteristik fonksiyonun türevlerinden elde etmek ve Taylor açılımının hatasını sınırlamak;
- Lévy süreklilik teoremini ispatlamak ve bir dağılım ailesinin sıkı olduğunu göstermek için kuyruk sınırını kullanmak;
- moment üreten fonksiyonlar için teklik ve süreklilik teoremlerini ve merkezî limit teoremini ispatlamak;
- rastgele vektörler için Cramér-Wold yöntemini kullanmak ve bir fonksiyonun karakteristik fonksiyon olduğunu göstermek için Pólya ölçütünü uygulamak.

## Ön koşullar

P1'den moment üreten fonksiyonları (Bölüm 9) ve merkezî limit teoreminin moment üreten fonksiyonlarla ispatını (Bölüm 11) bilmeniz gerekir. N1'den Taylor teoremini (Bölüm 9) bilmeniz gerekir. N6'dan yakınsaklık teoremlerini ve parametreye bağlı integralleri (Bölüm 6) ve Fubini teoremini (Bölüm 7) bilmeniz gerekir. Bölüm 2, 3 ve 5'ten beklenen değerleri, bağımsızlığı, sıkılığı ve Prokhorov teoremini bilmeniz gerekir.
