---
title: Hazır mısınız?
source: content/T8-diophantine-approximation/00-front/02-t8-are-you-ready.md
source_hash: "22ccd966"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu test, bu kitabın T1 Temel Sayı Teorisi, T2 Cebirsel Sayı Teorisi, N5 Karmaşık Analiz, A5 Galois Teorisi ve N6 Ölçü ciltlerinden kullandığı becerileri yoklar. Testte 15 soru vardır. Soruları bilgisayar kullanmadan, kalemle çözün. Çoğu kişiye yaklaşık 60 dakika gerekir. Cevaplar kitabın arkasında, @sec:t8-answers kısmındadır ve her cevap, beceriyi öğreten kısmın adını verir.

12 veya daha fazla soruyu doğru yaparsanız Bölüm 1 ile başlayın. Bir soruyu yapamazsanız, bu kitabın o soruyu gerektiren bölümüne gelmeden önce, cevabında adı verilen kısmı okuyun. Soru 5, 7 ve 8 Bölüm 1 için, Soru 1 ve 2 ise Bölüm 2 için gereklidir. Soru 4, 12 ve 15 Bölüm 3 için gereklidir. Soru 6 ve 11 Bölüm 5 için, Soru 3 ve 10 ise Bölüm 6 için gereklidir. Soru 9 Bölüm 10 için, Soru 13 ve 14 ise Bölüm 11 için gereklidir.

## Kesirler ve asal sayılar

1. $\sqrt{7}$'nin sürekli kesrini ve ilk beş yakınsayanını bulun. $\lvert q\sqrt{7} - p \rvert \ge \lvert 3\sqrt{7} - 8 \rvert$ eşitsizliğinin bütün $p$ ve $q$ tam sayıları için, $1 \le q < 14$ olduğunda, sağlandığını gösterin.
2. $x$ ve $y$, $x^2 - 7y^2 = 2$ veya $x^2 - 7y^2 = -2$ denklemini sağlayan pozitif tam sayılar olsun. $x/y$ kesrinin $\sqrt{7}$'nin bir yakınsayanı olduğunu gösterin. İki denklemden hangisinin çözümü vardır?
3. $x^2 - 7y^2 = 1$ denkleminin pozitif tam sayılardaki en küçük çözümünü, sonra da bir sonraki çözümünü bulun. Diğer bütün çözümler en küçük çözümden nasıl elde edilir? Bunların her biri için neden $\left| \sqrt{7} - \frac{x}{y} \right| < \frac{1}{2\sqrt{7}\,y^2}$ olur?
4. $d_n$, $1, 2, \ldots, n$ sayılarının en küçük ortak katı olsun. Bir $p$ asalının hangi kuvveti $d_n$ sayısını tam olarak böler? $d_{10}$ sayısını bulun. $\binom{2n}{n}$ sayısının $d_{2n}$ sayısını böldüğünü gösterin.

## Sayı cisimleri ve kafesler

5. $p - q\sqrt[3]{2}$ sayısının $\mathbb{Q}(\sqrt[3]{2})$ cisminden $\mathbb{Q}$ cismine normunu bulun. Bunu kullanarak $\left| \sqrt[3]{2} - \frac{p}{q} \right| \ge \frac{1}{6q^3}$ eşitsizliğinin bütün $p$ ve $q \ge 1$ tam sayıları için sağlandığını gösterin.
6. $\mathbb{Q}(\sqrt{5})$ içinde, iki eşleniğinin mutlak değerleri en çok 2 olan bütün cebirsel tam sayıları bulun. Bunlardan hangilerinin her iki mutlak değeri de en çok 1'dir? Kronecker teoremi, bütün eşleniklerinin mutlak değerleri en çok 1 olan sıfırdan farklı bir cebirsel tam sayı hakkında ne söyler?
7. $\Lambda$, $x \equiv 3y \pmod 7$ koşulunu sağlayan bütün $(x, y) \in \mathbb{Z}^2$ noktalarının kümesi olsun. $\Lambda$ kafesinin eş hacmi nedir? Minkowski teoremini kullanarak $\Lambda$ kafesinin $\lvert x \rvert \le 2$ ve $\lvert y \rvert \le 2$ koşullarını sağlayan, 0'dan farklı bir noktası olduğunu gösterin. Böyle bir nokta bulun.
8. $x_1$ ve $x_2$ gerçek sayılar, $N \ge 1$ de bir tam sayı olsun. Dirichlet teoremi, her iki sayı için ortak bir $q$ paydası hakkında ne söyler? $q\sqrt{2}$ ve $q\sqrt{3}$ sayılarının her ikisinin de en yakın tam sayıya uzaklığının $\frac15$'den küçük olduğu en küçük $q \ge 1$ sayısını bulun.
9. $\mathbb{Z}[\sqrt{2}]$ halkasının birimler grubunun rankı nedir? $S$, $\mathbb{Z}[\sqrt{2}]$ halkasının 2 ve 7 üzerindeki asallarından oluşuyorsa S-birimler grubunun rankı nedir? $x + y = 1$ denkleminin, $a \in \mathbb{Z}$ olmak üzere $\pm 2^a$ biçimindeki rasyonel sayılarda bütün çözümlerini bulun.
10. $x = -\frac{12}{5}$ için $\lvert x \rvert_v$ değerini, $\mathbb{Q}$ cisminin bu değerin 1 olmadığı bütün $v$ yerlerinde yazın. Çarpım nedir? $2 + i$ sayısının normalleştirilmiş mutlak değeri, $\mathbb{Q}(i)$ cisminin kaç yerinde 1'den farklıdır?

## Fonksiyonlar ve cebirsel sayılar

11. $f$, $\lvert z \rvert \le R$ diskinin bir komşuluğunda holomorf olsun, bu diskte $\lvert f(z) \rvert \le M$ olsun ve $f$'nin 0 noktasında mertebesi en az $n$ olan bir sıfırı bulunsun. Diskte $\lvert f(z) \rvert \le M\left(\frac{\lvert z \rvert}{R}\right)^n$ olduğunu gösterin. Bu, $\lvert z \rvert = 1$, $R = 10$ ve $n = 20$ için ne verir?
12. Bölüm 3, $e$'nin aşkın olduğunu ispatlar. Bunu kullanarak $\sqrt{e}$ ve $e + \sqrt{2}$ sayılarının da aşkın olduğunu gösterin. İki aşkın sayının toplamı her zaman aşkın mıdır? Liouville teoremi, derecesi $n \ge 2$ olan gerçek bir cebirsel sayı hakkında ne söyler?

## Ölçü ve boyut

13. Bir $q \ge 1$ tam sayısı için $E_q$, en az bir $p$ tam sayısı için $\left| \xi - \frac{p}{q} \right| < \frac{1}{q^{2.1}}$ eşitsizliğini sağlayan bütün $\xi \in [0, 1)$ sayılarının kümesi olsun. $E_q$ kümesinin ölçüsünün en çok $\frac{2}{q^{1.1}}$ olduğunu gösterin. Hemen hemen her $\xi$, $E_q$ kümelerinin kaçında bulunur?
14. Gerçek sayıların ölçülebilir bir $A$ kümesi her aralığın en çok yarısını dolduruyor: $A \cap I$ kümesinin ölçüsü, $I$ aralığının uzunluğunun en çok yarısıdır. $A$ kümesinin ölçüsü nedir? Kullandığınız teoremin adını yazın.
15. Ortadaki üçte birler çıkarılarak elde edilen Cantor kümesinin Lebesgue ölçüsü ve Hausdorff boyutu nedir? $\mathbb{Q}$ kümesinin Hausdorff boyutu nedir? Bir $E$ kümesi, $\mu(E) = 1$ olan ve yarıçapı $r \le 1$ olan her $B$ yuvarı için $\mu(B) \le 5r^{1/2}$ eşitsizliğini sağlayan bir $\mu$ ölçüsü taşıyor. Buradan $E$ kümesinin boyutu için ne çıkar?
