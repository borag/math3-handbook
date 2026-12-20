---
title: Lagrange dualitesi
source: content/C4-optimization/04-lagrange-duality/index.md
source_hash: "caa3078f"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bölüm 3 şu problemle bitmişti:
$$ \text{minimize edin: } x^2 + 1 \quad \text{kısıtlar:} \quad (x - 2)(x - 4) \le 0 , $$ {#eq:ldual-running}
ve bu problemin olurlu kümesi $[2, 4]$ aralığıdır. Minimum, $x^* = 2$ noktasında $p^* = 5$'tir. İşte $5$ sayısını olurlu küme üzerinde hiç arama yapmadan bulmanın ikinci bir yolu. Kısıt için bir $\lambda \ge 0$ fiyatı sabitleyin ve $x^2 + 1 + \lambda (x - 2)(x - 4)$ ifadesini bütün gerçel $x$ üzerinde minimize edin. Her olurlu $x$ için eklenen terim en çok $0$'dır, bu yüzden bulunan minimum $p^*$ için bir alt sınırdır. $\lambda = 1$ için fonksiyon $2x^2 - 6x + 9$ olur ve minimumu $x = \frac32$ noktasında $\frac92$'dir. Demek ki $\frac32$ noktası olurlu olmadığı hâlde $p^* \ge 4.5$ olur.

Her fiyat bir sınır verir ve en iyi sınır en iyi fiyattan gelir. $x$ üzerindeki minimum şudur:
$$ q(\lambda) = \frac{1 + 9\lambda - \lambda^2}{1 + \lambda} , $$
ve bunun $\lambda \ge 0$ üzerindeki en büyük değeri $q(2) = 5$'tir. En iyi alt sınır $p^*$'a eşittir ve en iyi fiyat, Bölüm 3'teki $\lambda^* = 2$ çarpanıdır. @fig:ldual-opening içindeki resim, sınırı $(g(x), f(x))$ ikililerinin kümesinin altında kalan bir doğru olarak gösterir.

::: figure fig:ldual-opening {fig=c4-ldual-opening width=0.75}
$-0.5 \le x \le 4$ için $(u, t) = ((x - 2)(x - 4), \ x^2 + 1)$ ikililerinin eğrisi. Olurlu noktalarda $u \le 0$ olur ve bunların en alçağı $(0, 5)$'tir. Eğimi $-1$ olan $t + u = 4.5$ doğrusu eğriye $x = \frac32$ noktasında değer ve $u = 0$ eksenini $q(1) = 4.5$ yüksekliğinde keser. Eğimi $-2$ olan kesikli doğru eğriye $(0, 5)$ noktasında değer.
:::

Bu, Lagrange dualitesidir. Her minimizasyon probleminin bir eşi vardır: $q$ alt sınırını fiyatlar üzerinde maksimize eden dual problem. Dual problem içbükey bir fonksiyonu maksimize eder, bu yüzden ilk problem dışbükey olmasa bile Bölüm 3 anlamında dışbükey bir problemdir. Değeri hiçbir zaman $p^*$'dan büyük olmaz ve bir Slater noktası olan dışbükey problemlerde iki değer birbirine eşittir. Dual değişkenler Bölüm 3'teki çarpanlardır ve kısıtlar kaydığında optimal değerin nasıl değiştiğini ölçerler.

@sec:ldual-function kısmı dual fonksiyonu tanımlar ve dört problem için hesaplar. @sec:ldual-weak kısmı zayıf dualiteyi ifade eder ve dual noktaları sertifika olarak okur. @sec:ldual-saddle kısmı iki problemi tek bir fonksiyonla yazar ve dualiteyi eyer noktaları ve oyunlarla ilişkilendirir. @sec:ldual-strong kısmı, bu kitabın dönüm noktasının ikinci yarısı olan güçlü dualiteyi Slater koşulu altında ispatlar. @sec:ldual-sensitivity kısmı çarpanları fiyat olarak okur. @sec:ldual-fenchel kısmı, iki dışbükey fonksiyonun toplamı için W. Fenchel'in dualitesini verir. @sec:ldual-applications kısmı destek vektör makinesini ve en büyük entropi problemini dualleri üzerinden çözer. @sec:ldual-link-p2 kısmı en büyük entropiyi P2'nin en çok olabilirliğine bağlar.

Programlar `examples/C4/dual/` içindedir. Her resim, `figs/C4/` içindeki ve resmin sayılarını kontrol eden bir programla çizilir.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- kısıtlı bir problemin dual fonksiyonunu ve dual problemini yazmak, doğrusal ve kuadratik programlar için hesaplamak;
- zor bir problem için dual olurlu tek bir noktadan bir alt sınır elde etmek ve boşluğu bir sertifika olarak kullanmak;
- bir problemi Lagrange fonksiyonunun minimaksı olarak yazmak ve bir nokta çiftini eyer noktası için test etmek;
- Slater koşulunu sağlayan dışbükey problemler için güçlü dualiteyi ispatlamak ve boşluğun pozitif olduğu örnekler vermek;
- çarpanları optimal değerin değişim hızları olarak ve fiyatlar olarak okumak;
- $f(x) + g(Ax)$ toplamının Fenchel dualini eşleniklerle yazmak;
- destek vektör makinesini ve en büyük entropi problemini dualleri üzerinden çözmek.

## Ön koşullar

Bölüm 3'ü bilmeniz gerekir: @eq:kkt-problem problemi, $\mathcal{L}$ Lagrange fonksiyonu, KKT koşulları ve Slater koşulu ile birlikte @thm:kkt-convex-slater teoreminin ispatı. Ayrıca Bölüm 2'deki dışbükey eşleniği ve Fenchel-Young eşitsizliğini, Bölüm 1'deki dışbükey kümelerin ayrılmasını ve A1, Bölüm 12'deki Rayleigh teoremini bilmeniz gerekir.
