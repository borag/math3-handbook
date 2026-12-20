---
title: Koşullu beklenen değer
source: content/P3-probability-theory/09-conditional-expectations/index.md
source_hash: "455bab26"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$\omega$ noktasını $[0, 1)$ aralığından düzgün olarak seçin ve $X(\omega) = \omega + \frac12 \sin(4\pi\omega)$ olsun. $\omega$'yı görmezsiniz. Yalnızca onun $[j 2^{-k}, (j + 1) 2^{-k})$ biçimindeki $2^k$ aralıktan hangisinde olduğunu öğrenirsiniz. $X$ için en iyi tahmininiz nedir? $X$'in o aralıktaki ortalamasını tahmin edin. Bu tahmin yeni bir rastgele değişkendir ve $X$'in bu bilgi verildiğindeki koşullu beklenen değeridir. Tablo, tahminin karesel ortalama hatasını verir; hata Go fonksiyonu `DyadicError` ile hesaplanmıştır.

| $k$ | $0$ | $1$ | $2$ | $3$ | $4$ | $6$ | $8$ | $10$ |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| hata | $0.3588$ | $0.2574$ | $0.1700$ | $0.1581$ | $0.0814$ | $0.0205$ | $0.0051$ | $0.0013$ |

$k = 0$ için hiçbir şey öğrenmezsiniz, tahmin $\frac12$ ortalamasıdır ve hata $X$'in standart sapmasıdır. $k = 4$'ten itibaren bilginin her yeni düzeyi hatayı yarıya indirir. @fig:cexp-opening içindeki resim, $k = 1$, $3$ ve $5$ için tahminleri gösteriyor.

::: figure fig:cexp-opening {fig=p3-cexp-opening width=1.0 panels=2}
$X(\omega) = \omega + \frac12 \sin(4\pi\omega)$ fonksiyonunun dyadik aralıklardaki ortalamaları. (a) $X$ (ince eğri) ve onun $2$, $8$ ve $32$ aralıktaki ortalamaları (basamaklar). Her basamak, $X$'in aralıkların σ-cebirine göre koşullu beklenen değeridir. (b) $2^k$ aralıktaki ortalamaların karesel ortalama hatasının $k$'ye göre logaritmik ölçekte grafiği. $k = 4$'ten itibaren $1.3146 \cdot 2^{-k}$ doğrusuna yakındır.
:::

P1, bir $X$ rastgele değişkeni için $\mathbb{E}[Y \mid X]$ ifadesini tanımladı. N6 ise Radon ve Nikodym teoremiyle bir $\mathcal{G}$ σ-cebiri için $\mathbb{E}[f \mid \mathcal{G}]$ ifadesini tanımladı. Bu bölüm tanımı, varlığı ve kule kuralını N6'dan alır, olasılığın gerek duyduğu yeni şeyleri ekler. Varlığı bir ortogonal izdüşümle yeniden ispatlarız ve koşullu beklenen değerlerle hesap yapma kurallarını bir araya getiririz. Sonra olayları, olay ailelerini ve bütün dağılımları koşullarız: koşullu olasılıklar, koşullu bağımsızlık ve düzenli koşullu dağılımlar. Bölüm, bütün koşullu dağılımların Gauss olduğu Gauss vektörleriyle ve her yeni ölçümde bir koşullu dağılımı güncelleyen Kalman filtresiyle biter. Bölüm 10'daki martingaller ve Bölüm 12'deki Markov süreçleri bu araçların hepsini kullanır.

Go örnekleri, Go'nun `rand.New(rand.NewPCG(s, 2026))` üreteci için bir $s$ tohumu verir. Şekil programları numpy üretecini kullanır, bu yüzden örneklemleri Go örneklerinin örneklemlerinden farklıdır.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- $\mathcal{G}$ bir bölüntüden geldiğinde $\mathbb{E}[X \mid \mathcal{G}]$ ifadesini hesaplamak ve tanımlayıcı özelliği kontrol etmek;
- koşullu beklenen değerlerin varlığını $L^2$ içinde bir ortogonal izdüşümle ispatlamak;
- doğrusallığı, pozitifliği, kule kuralını, bilineni dışarı çıkarmayı, bağımsızlığı, koşullu Jensen eşitsizliğini ve koşullu yakınsaklık teoremlerini kullanmak;
- bir koşullu olasılığın neden yalnızca hemen hemen kesin olarak sayılabilir toplamsal olduğunu açıklamak;
- iki olay ailesinin koşullu bağımsız olup olmadığına karar vermek ve yanlılığı rastgele olan bir parayla hesap yapmak;
- gerçek değerli bir değişkenin düzenli koşullu dağılımını kurmak ve beklenen değerleri ayrıştırmayla hesaplamak;
- bir Gauss vektörünü koşullamak ve Kalman filtresini çalıştırmak.

## Ön koşullar

P1'den, bir rastgele değişkene göre koşullu beklenen değeri (Bölüm 8) ve Markov zincirlerini (Bölüm 12) bilmeniz gerekir. N6'dan yakınsaklık teoremlerini (Bölüm 6), $L^p$ uzaylarını ve Hilbert uzaylarını (Bölüm 8) ve bir σ-cebire göre koşullu beklenen değeri (Bölüm 9) bilmeniz gerekir. Bu ciltten, bir rastgele değişkenin σ-cebirini ve Doob-Dynkin lemmasını (Bölüm 1), σ-cebirlerin bağımsızlığını (Bölüm 3) ve Gauss vektörlerini (Bölüm 7) bilmeniz gerekir.
