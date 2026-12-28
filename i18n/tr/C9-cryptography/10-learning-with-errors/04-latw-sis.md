---
title: Kısa tam sayı çözümleri
source: content/C9-cryptography/10-learning-with-errors/04-latw-sis.md
source_hash: "6e38e2e8"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Örnek kafes, $3x - y \equiv 0 \pmod{11}$ olan $(x, y)$ tam sayı noktalarının kümesidir. $11$ modülünde tek bir doğrusal denklemin çözüm kümesidir. Daha çok denklem ve daha çok bilinmeyen alın, katsayıları rastgele seçin ve kısa bir çözüm isteyin. Ajtai'nin 1996'da ilk kafes kriptografisini üzerine kurduğu problem budur ve bu bölümün iki ortalama durum probleminin ilkidir.

## Problem

Bir $n$ boyutunu, bir $q$ modülünü, sütunların $m$ sayısını ve bir $\beta$ sınırını sabit tutun. Elemanları $\mathbb{Z}_q = \mathbb{Z}/q\mathbb{Z}$'de olan $n \times m$ boyutlu bir $A$ matrisi için şunu koyun:
$$ \Lambda_q^{\perp}(A) = \{ z \in \mathbb{Z}^m : Az \equiv 0 \pmod q \} . $$ {#eq:latw-perp}

::: definition def:latw-sis (SIS problemi)
$\mathrm{SIS}_{n, q, \beta, m}$ ile gösterilen **kısa tam sayı çözümü problemi**nde (short integer solution problem) girdi, elemanları bağımsız ve düzgün dağılımlı bir $A \in \mathbb{Z}_q^{n \times m}$ matrisidir. Görev, $Az \equiv 0 \pmod q$ ve $0 < \lvert z \rvert \le \beta$ olan bir $z \in \mathbb{Z}^m$ bulmaktır.
:::

@eq:latw-perp kümesi, $\mathbb{Z}^m$'nin $q\mathbb{Z}^m$'yi içeren bir alt grubudur, bu yüzden $\mathbb{R}^m$'de tam ranklı bir kafestir ve SIS problemi onun sıfırdan farklı kısa bir vektörünü ister. @prop:fab-index-det gereğince determinantı $\mathbb{Z}^m$ içindeki indeksidir. $z \mapsto Az \bmod q$ dönüşümü $\mathbb{Z}^m$'yi $A$'nın sütun uzayı üzerine gönderir ve çekirdeği $\Lambda_q^{\perp}(A)$'dır. Demek ki $A$'nın sütunları $\mathbb{Z}_q^n$'yi geriyorsa $\det \Lambda_q^{\perp}(A) = q^n$ olur. Asal bir $q$ ve $m \ge n$ için bu, matrislerin küçük bir parçası dışında hepsinde geçerlidir.

Örnek kafes, $n = 1$, $m = 2$ ve $q = 11$ ile, $1 \times 2$ boyutlu $A = (3, -1)$ matrisi için $\Lambda_{11}^{\perp}(A)$'dır. Determinantı $11 = q^n$'dir ve en kısa vektörleri $\pm(1, 3)$, her $\beta \ge \sqrt{10}$ için $\mathrm{SIS}_{1, 11, \beta, 2}$'yi çözer.

İki gözlem sınırın aralığını belirler. $\beta \ge q$ ise $(q, 0, \ldots, 0)$ vektörü her $A$ için bir çözümdür, bu yüzden problem yalnızca $\beta < q$ için ilginçtir. $\beta$ fazla küçükse hiçbir çözüm olmayabilir. Bir güvercin yuvası argümanı, $\beta$'nın ne kadar büyük olması gerektiğini gösterir.

::: proposition prop:latw-sis-exists (Çözümler vardır)
$m > n \log_2 q$ ise her $A \in \mathbb{Z}_q^{n \times m}$ için $z \ne 0$ olan bir $z \in \{-1, 0, 1\}^m$ çözümü vardır, bu yüzden $\beta \ge \sqrt m$ olduğunda $\mathrm{SIS}_{n, q, \beta, m}$'nin her zaman bir çözümü vardır.
:::

::: proof
$2^m$ tane $x \in \{0, 1\}^m$ vektörü ve $Ax \bmod q$'nun yalnızca $q^n < 2^m$ değeri vardır. Demek ki farklı iki $x \ne x'$ vektörü için $Ax \equiv Ax'$ olur. O zaman $z = x - x'$ sıfırdan farklıdır, bileşenleri $\{-1, 0, 1\}$ içindedir ve $Az \equiv 0$ ile $\lvert z \rvert \le \sqrt m$ koşullarını sağlar.
:::

@cor:latw-shortest ile verilen Minkowski sınırı ikinci bir cevap verir: $\lambda_1(\Lambda_q^{\perp}(A)) \le \sqrt m \, q^{n/m}$. Bu, $m$ sayısı $n$'ye yakın olduğunda işe yarar. İki argüman da kısa vektörün nasıl bulunacağını söylemez. Güvercin yuvası ispatı $2^m$ vektörü karşılaştırır ve $m$ yüzler düzeyindedir.

::: example ex:latw-sis (Küçük bir örnek)
$n = 1$, $q = 11$, $m = 4$ ve $A = (1, 2, 4, 7)$ alın. Burada $m = 4 > \log_2 11 = 3.46$'dır, bu yüzden bileşenleri $\{-1, 0, 1\}$ içinde olan bir çözüm vardır. Gerçekten de $4 + 7 = 11$'dir, bu yüzden $\lvert z \rvert = \sqrt 2$ olan $z = (0, 0, 1, 1)$ işe yarar. $\{1, 2, 4, 7\}$'nin $16$ alt kümesinin toplamları en çok $11$ kalan verir ve $\{4, 7\}$ ile $\emptyset$ alt kümeleri $0$'da çakışır. $\{1, 2, 4\}$ ve $\{7\}$ ikilisi de $7$'de çakışır ve uzunluğu $2$ olan $(1, 1, 1, -1)$ çözümünü verir.
:::

## SIS'ten bir özet fonksiyonu

SIS'in bir çözümü, bir doğrusal dönüşümün bir çakışmasıdır. Bu, SIS'i, Ajtai'nin teoremiyle birlikte önerdiği bir özet fonksiyonunun güvenlik varsayımı yapar [@ajtai1996].

::: proposition prop:latw-ajtai-hash (Ajtai'nin özet fonksiyonu)
$m > n \log_2 q$ olsun ve $A \in \mathbb{Z}_q^{n \times m}$ için $f_A \colon \{0, 1\}^m \to \mathbb{Z}_q^n$, $f_A(x) = Ax \bmod q$ olsun.

(a) $f_A$ sıkıştırır: $2^m$ girdisi ve yalnızca $q^n < 2^m$ çıktısı vardır, bu yüzden birebir değildir.

(b) $x \ne x'$ olan bir $f_A(x) = f_A(x')$ çakışması, $\mathrm{SIS}_{n, q, \sqrt m, m}$'nin $x - x'$ çözümünü verir.

(c) Tersine, $Az \equiv 0$'ın bir $z \in \{-1, 0, 1\}^m$ çözümü $f_A$'nın bir çakışmasını verir.
:::

İspat @exr:latw-ajtai-hash alıştırmasıdır. Demek ki rastgele bir $A$ için $f_A$'nın çakışmalarını bulmak, SIS'i bileşenleri $\{-1, 0, 1\}$ içinde olan vektörler üzerinde çözmek kadar zordur. Bu cildin Kısım 4.3'ü özet fonksiyonu aileleri için çakışma direncini tanımlar. O terimlerle (b), $\mathrm{SIS}_{n, q, \sqrt m, m}$ zorsa $\{f_A\}$ ailesinin çakışmaya dirençli olduğunu söyler. $n = 64$, $q = 257$ ve $m = 1024$ ile $A$ anahtarının $257$ modülünde $65\,536$ elemanı, yani yarım milyondan fazla biti vardır ve $f_A$, $1024$ biti $257$ modülündeki $64$ sayıya, yani yaklaşık $512$ bite gönderir. Fonksiyon yavaştır ve anahtarı büyüktür, ama güvenliği bir kafes problemine dayanan bir özet fonksiyonudur.

## Ajtai teoremi

SIS ne kadar zordur? Rastgele bir örnek, @pit:latw-hard-instances içindeki $\mathbb{Z}^n$'nin rastgele tabanı gibi, ilke olarak kolay olabilirdi. Ajtai bunun olmadığını ispatladı: SIS'i ortalamada, rastgele $A$ için çözmek, bir kafes problemini her kafeste çözmekten daha kolay değildir. Sonraki çalışmalar çarpanları iyileştirdi; teoremi, Peikert'in derlemesinin aktardığı gibi, Micciancio ve Regev'in biçimiyle ifade ediyoruz [@ajtai1996; @micciancioregev2007; @peikert2016].

::: theorem thm:latw-ajtai (Ajtai teoremi)
$m = m(n)$, $n$ cinsinden bir polinomla sınırlı olsun, $\beta = \beta(n) > 0$ olsun ve uygun bir $p$ polinomu için $q \ge \beta \cdot p(n)$ olsun. Verimli bir algoritmanın $\mathrm{SIS}_{n, q, \beta, m}$'yi, rastgele $A$ matrisi ve kendi rastgele seçimleri üzerinden, ihmal edilebilir olmayan bir olasılıkla çözdüğünü varsayalım. O zaman $\mathrm{GapSVP}_\gamma$ ve $\mathrm{SIVP}_\gamma$'yı, rankı $n$ olan her kafeste, yüksek olasılıkla ve $p'$ bir polinom olmak üzere $\gamma = \beta \cdot p'(n)$ yaklaşıklık çarpanıyla çözen verimli bir algoritma vardır.
:::

İspat uzundur ve yalnızca planını veriyoruz; @exr:latw-ajtai adımlarını doldurmanızı ister. $L$, rankı $n$ olan herhangi bir kafes olsun ve $L$'nin uzunluğu $r$ olan $n$ bağımsız vektörünün şimdiden elimizde olduğunu varsayalım. $L$'nin $m$ rastgele noktasını, dağılımı geniş bir ayrık Gauss dağılımı, yani @sec:latw-gaussian kısmının tanımladığı dağılım olacak biçimde seçin. Her noktayı $L$'nin bir hücresinin içindeki ince bir ızgara modülünde indirgeyin ve ızgaradaki yerini $\mathbb{Z}_q^n$'de bir vektör olarak okuyun. Bu $m$ vektör $A$'nın sütunlarıdır ve @sec:latw-gaussian kısmının düzleştirme lemması gereğince düzgün dağılıma yakındırlar. $A$ için SIS'in bir $z$ çözümü, sütunların, ızgaranın $0$'a yakın bir noktasına düşen kısa bir tam sayı bileşimidir. Kafes noktalarının aynı bileşimi, $L$'nin, $\beta$ ve $\sqrt m$ çarpanları farkıyla, $r$'nin yaklaşık $q$'da biri uzunluğunda bir vektörüdür. Bunu $n$ bağımsız ve daha kısa vektör toplamak için yineleyin ve adımın tamamını uzunluk $\gamma \lambda_n(L)$'ye ulaşana kadar yineleyin. Regev teoreminin @sec:latw-worst-case kısmındaki ispatının biçimi aynıdır, ama bir güçlüğü daha vardır.

::: remark rem:latw-sis-attack (Teorem ne söyler, ne söylemez)
Teorem, @def:secd-reduction anlamında bir indirgemedir. Rastgele SIS için verimli bir algoritmanın, en kötü durumdaki kafes problemleri için verimli bir algoritma verdiğini söyler. Polinom $\gamma$ ile bunlar için hiç kimse verimli bir algoritma bilmiyor ve @sec:latw-minkowski kısmı buna ilişkin kanıtları anlattı. Teorem, verilen bir güvenlik düzeyi için $n$, $q$ ve $m$'nin nasıl seçileceğini söylemez. Bunun için tasarımcılar, LLL'yi ve onun daha güçlü akrabalarını doğrudan $\Lambda_q^{\perp}(A)$ üzerinde çalıştıran, bilinen en iyi saldırıların maliyetini tahmin eder.
:::

Alt küme toplamı problemi öteki yüzü gösterir. Pozitif $a_1, \ldots, a_m$ tam sayıları ve bir $s$ hedefi verildiğinde, $\sum_i a_i x_i = s$ olan bir $x \in \{0, 1\}^m$ bulun. Bu problem, $n = 1$ olan ve modülü olmayan SIS'e benzer. $a_i$'ler $2^m$'ye göre büyük olduğunda çözüm, bir kafesin olağandışı kısa bir vektörüdür ve LLL onu, @sec:latw-lll kısmındaki kısa nonce'lara saldırıda olduğu gibi, bulur. 1980'lerin sırt çantası şifreleri böyle çöktü; @exr:latw-subset-sum kafesi kurar. Ajtai teoremi farkı açıklar. SIS'in büyük bir $n$ boyutu vardır ve rastgele örnekleri, rankı $n$ olan en zor kafesler kadar zordur. Alt küme toplamında ise $n = 1$'dir ve varsa zor örneklerinin böyle bir güvencesi yoktur.

::: check chk:latw-sis
1. $(2, 3, 5) z \equiv 0 \pmod 7$ olan, sıfırdan farklı bir $z \in \{-1, 0, 1\}^3$ bulun.
2. SIS'in ilginç olması için $\beta$ neden $q$'dan küçük olmalıdır?
3. $A$, $n \times n$ birim matris olduğunda $\Lambda_q^{\perp}(A)$'nın determinantı nedir ve kafes hangisidir?
:::
