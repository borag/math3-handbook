---
title: Daha yeni sonuçlar
source: content/N20-geometric-measure-theory/12-simons-cone-bernstein/08-scon-recent.md
source_hash: "6f8501da"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu kısım sonuçları ispatsız ifade eder. Her biri için 24 Aralık 2026 tarihindeki yayın durumunu belirtiyoruz. Ön baskıdaki bir sonuç, hakem denetiminden geçmemiş bir iddiadır ve bu kitaptaki hiçbir şey ona dayanmaz.

## Tam olan kararlı hiperyüzeyler

Bernstein teoremi grafiklerden söz eder ve grafikler kararlıdır (@exr:scon-graphs-stable). “Grafik” yerine “kararlı” koyabilir miyiz? $M$, $\mathbb{R}^n$ içinde birim normal alanı olan, tam, bağlantılı bir minimal hiperyüzey olsun; gömülü olması gerekmez. *Tam*, $M$'nin her jeodeziğinin bütün zamanlar için sürdürülebilmesi demektir. $M$'nin @eq:scon-stability kararlılık eşitsizliğini sağladığını varsayalım. $M$ bir hiperdüzlem olmak zorunda mıdır?

- $n = 3$ için cevap evettir. Bunu do Carmo ve Peng ile, onlardan bağımsız olarak, Fischer-Colbrie ve Schoen ispatladı [@docarmopeng1979; @fischercolbrieschoen1980].
- $n = 4$ için cevap, Chodosh ve Li gereğince evettir [@chodoshli2024]. Onlar ikinci bir ispat verdi [@chodoshli2023]; Catino, Mastrolia ve Roncoroni de metriğin konform bir değişimini kullanan bir ispat verdi [@catinomastroliaroncoroni2024].
- $n = 5$ için cevap, Chodosh, Li, Minter ve Stryker'ın 2026'da yayımlanan çalışması gereğince evettir [@chodoshlimintstryker2026].
- $n = 6$ için Mazet'nin Mayıs 2024 tarihli bir ön baskısı cevabın evet olduğunu iddia eder [@mazet2024]. Bunun için bir dergi kaynağı bulamadık.
- $n = 7$ için Hong, Li ve Wang'ın Eylül 2026 tarihli, dördüncü sürümü 24 Aralık 2026 tarihini taşıyan bir ön baskısı cevabın evet olduğunu iddia eder [@hongliwang2026].
- $n \ge 8$ için cevap hayırdır. @rem:scon-nonaffine içindeki çözüm $n = 9$ için bir karşı örnek verir, @fig:scon-foliation içindeki pürüzsüz yüzeyler de $n = 8$ için bir karşı örnek verir. Bunlar çevreyi en küçükleyen kümelerin sınırlarıdır [@bombieri1969; @hardtsimon1985], bu yüzden kararlıdırlar. Doğrularla çarpımlar, daha büyük her $n$ için bir karşı örnek verir.

Zorluk alandadır. $M$'nin $R$ yarıçaplı bir yuvar içindeki parçasının alanı bütün $R$ için en çok $C R^{n-1}$ ise, Schoen, Simon ve Yau'nun eğrilik kestirimleri $n \le 6$ için cevabı verir [@schoensimonyau1975]. @exr:scon-ssy basit bir durumu ele alır. Bir en küçükleyen için alanın böyle bir sınırı, yuvarla karşılaştırma yoluyla vardır. Tam bir kararlı hiperyüzey ise böyle bir sınırla birlikte gelmez.

## Tekil noktalar ve küçük değişiklikler

$n = 8$ için en küçükleyenlerin tekil noktaları vardır, ama bunlar seyrektir. Hardt ve Simon, $\mathbb{R}^8$ içindeki en küçükleyenler için, sınır verisindeki küçük bir değişikliğin tekil noktaları ortadan kaldırdığını gösterdi [@hardtsimon1985]. Smale, $8$ boyutlu manifoldlardaki homoloji sınıfları için karşılık gelen sonucu, metrikte küçük bir değişiklikle ispatladı [@smale1993]. Chodosh, Mantoulidis ve Schulze, 2026'da yayımlanan çalışmalarında her iki sonucu $9$ ve $10$ boyutlarına genişletti [@chodoshmantoulidisschulze2026]. Bu yazarların Wang ile birlikte yazdığı Haziran 2025 tarihli bir ön baskı $11$ boyutunu iddia eder [@chodoshmantoulidisschulzewang2025]. Küçük değişikliklerin her boyutta tekil noktaları ortadan kaldırıp kaldıramayacağı, bildiğimiz kadarıyla, Aralık 2026 itibarıyla çözülmemiştir.

## Tekil kümenin şekli

@thm:scon-regularity, $\operatorname{sing} E$ kümesinin boyutunu $n - 8$ ile üstten sınırlar. Simon 1993'te, belirli sınıflardaki minimal altmanifoldların tekil kümelerinin doğrultulabilir olduğunu ispatladı [@simon1993]. Naber ve Valtorta, en küçükleyen bir hiperyüzey için tekil kümenin $(n-8)$-doğrultulabilir olduğunu, $\mathcal{H}^{n-8}$ ölçüsü için bir sınırla birlikte gösterdi [@nabervaltorta2020]. Buradaki doğrultulabilir küme kavramı Bölüm 4'teki kavramdır.

Yalıtılmış bir tekil noktadaki teğet koninin yine de tekil noktalardan oluşan bir doğrusu olabilir. Székelyhidi, yalıtılmış bir tekil noktası olan ve bu noktadaki teğet konisi, $C$ tekil bir koni olmak üzere, $C \times \mathbb{R}$ çarpımı olan minimal hiperyüzeyler kurdu [@szekelyhidi2026]. Demek ki teğet koni, tekil kümenin şeklini göstermez.

::: check chk:scon-recent
1. $S^3 \times S^3$ üzerindeki koni, tam hiperyüzeyler için neden bir karşı örnek sayılmaz?
2. $\mathbb{R}^{10}$ içinde hiperdüzlem olmayan tam bir kararlı minimal hiperyüzey verin; $\mathbb{R}^8$ içinde böyle bir hiperyüzeyin bilindiğini varsayın.
3. Bu kısımdaki sonuçlardan hangileri ön baskıdır?
:::
