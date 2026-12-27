---
title: Eşitlik ve projektif düzlemler
source: content/D7-extremal-combinatorics/03-bipartite-turan/03-zara-reiman.md
source_hash: "3a04705e"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

2'ye 2 bloklar için ikililerin sayımı kayıpsız yapılabilir. Sonuç, sonsuz sıklıkta erişilen bir sınırdır ve bu sınıra erişen matrisler birer geometridir.

$q \ge 0$ bir doğal sayı olsun. Mertebesi $q$ olan bir [projektif düzlem]{.idx}, $q^2 + q + 1$ noktadan ve $q^2 + q + 1$ doğrudan oluşur. Her doğru $q + 1$ noktalı bir kümedir ve birbirinden farklı her iki nokta tek bir doğru üzerindedir. [[incidence-matrix|Geliş matrisinin]] her nokta için bir satırı, her doğru için bir sütunu vardır; noktanın doğru üzerinde olduğu yerde bir bulunur. Fano düzleminin mertebesi 2'dir. 0 ve 1 mertebeleri, çoğu kitabın dışarıda bıraktığı aşikâr biçimlerdir: bir doğru üzerinde bir nokta ve üç kenarıyla birlikte bir üçgen. Bir $p$ asalı için @sec:tur-bipartite kısmındaki $\mathbb{F}_p$ üzerindeki düzlemin mertebesi $p$'dir.

::: theorem thm:zara-reiman (Reiman)
Her $n \ge 1$ için
$$ z(n, n; 2, 2) \le \frac{n}{2} \left( 1 + \sqrt{4n - 3} \right) . $$ {#eq:zara-reiman}
$n$ satırlı, $n$ sütunlu ve dikdörtgen içermeyen bir matriste birlerin sayısı ancak ve ancak matris bir projektif düzlemin geliş matrisi ise bu sayıya eşittir.
:::

::: proof
*Sınır.* Matris dikdörtgen içermesin ve sütunlarındaki birlerin sayıları $c_1, \dots, c_n$, bunların toplamı $e$ olsun. Her satır ikilisi en çok bir sütunda bulunur, bu yüzden $\sum_j \binom{c_j}{2} \le \binom{n}{2}$, yani
$$ \sum_{j=1}^{n} c_j^2 - e \le n(n - 1) . $$
Cauchy-Schwarz eşitsizliği gereğince $\sum_j c_j^2 \ge e^2/n$. Böylece $e^2 - ne - n^2 (n - 1) \le 0$. Dolayısıyla $e$ en çok $x^2 - nx - n^2(n - 1)$ polinomunun büyük kökü kadardır; bu kök şudur:
$$ \frac{1}{2} \left( n + \sqrt{n^2 + 4 n^2 (n - 1)} \right) = \frac{n}{2} \left( 1 + \sqrt{4n - 3} \right) . $$

*Eşitlik bir düzlem verir.* $e$'nin bu köke eşit olduğunu varsayalım. O zaman yukarıdaki eşitsizliklerin her ikisi de eşitliktir. Cauchy-Schwarz eşitsizliğindeki eşitlik bütün $c_j$ sayılarının eşit olduğunu söyler, bu yüzden $c_j = e/n = \frac{1}{2}(1 + \sqrt{4n - 3})$. Bu doğal sayıya $q + 1$ diyelim. Bu sayı en az 1'dir, bu yüzden $q \ge 0$. $(2q + 1)^2 = 4n - 3$ eşitliğinden $n = q^2 + q + 1$ elde ederiz. Birinci eşitsizlikteki eşitlik, her satır ikilisinin tek bir sütunda bulunduğunu söyler. Böylece satırlar ve sütunlar, mertebesi $q$ olan bir projektif düzlemin noktaları ve doğrularıdır.

*Bir düzlem eşitlik verir.* Matris, mertebesi $q$ olan bir düzlemin geliş matrisi olsun; burada $n = q^2 + q + 1$. Bir dikdörtgen olsaydı iki nokta iki doğru üzerinde olurdu. Birlerin sayısı $n(q + 1)$'dir. $\sqrt{4n - 3} = 2q + 1$ olduğundan bu, @eq:zara-reiman eşitsizliğinin sağ tarafıdır.
:::

Düzlemin tanımı noktalardan ve nokta ikililerinden söz eder. Dual önermeler bundan çıkar: her nokta $q + 1$ doğru üzerindedir ve farklı iki doğru tek bir noktada kesişir (@exr:zara-order-three).

::: example ex:zara-reiman-values (Küçük n için sınır)
$n = 1, \dots, 7$ için @eq:zara-reiman eşitsizliğinin sağ tarafı, aşağı yuvarlandığında, $1, 3, 6, 9, 12, 16, 21$ olur. Bunlar @ex:zara-small örneğindeki gerçek değerlerdir. İlk fark $n = 8$ için ortaya çıkar: sınır $4(1 + \sqrt{29}) \approx 25.54$, yani 25'tir ve @sec:zara-computing kısmındaki arama $z(8, 8; 2, 2) = 24$ bulur. @fig:zara-reiman, $n = 21$'e kadar olan değerleri gösterir. Sınıra ancak ve ancak $n = 1, 3, 7, 13, 21$ ise erişilir; bunlar 0, 1, 2, 3, 4 mertebelerine karşılık gelir.
:::

::: figure fig:zara-reiman {fig=d7-zara-reiman width=1}
$z(n, n; 2, 2)$ sayısının $1 \le n \le 21$ için değerleri noktalarla, $\frac{n}{2}(1 + \sqrt{4n - 3})$ sınırı bir eğriyle gösterilmiştir. Halkalar, değerin eğri üzerinde olduğu $n = 1, 3, 7, 13, 21$ sayılarını işaretler. Değerler 1, 3, 6, 9, 12, 16, 21, 24, 29, 34, 39, 45, 52, 56, 61, 67, 74, 81, 88, 96, 105'tir [@oeisa072567].
:::

Hangi $q$ için bir düzlem vardır? $q$ bir asalın kuvvetiyse $q$ elemanlı cisim üzerindeki projektif düzlemin noktaları ve doğruları böyle bir düzlem verir. Buna yalnızca bir $q = p$ asalı için ihtiyacımız var. Mertebesi başka bir $q \ge 2$ olan hiçbir düzlem bilinmemektedir ve böyle bir düzlemin var olup olmadığı çözülmemiş bir sorudur. Bruck ve Ryser'in bir teoremi gereğince mertebesi 6 olan bir düzlem yoktur [@bruck1949]. Bu yüzden $n = 43$ için $43 \cdot 7 = 301$ olan sınıra erişilmez.

## 4-döngü içermeyen çizgeler

@prop:zara-graphs gereğince teorem $\operatorname{ex}(n, C_4) \le \frac{n}{4} (1 + \sqrt{4n - 3})$ sonucunu verir. $n = q^2 + q + 1$ için sağ taraf $\frac{1}{2} (q + 1)(q^2 + q + 1)$ olur. Bir $q$ asalı için kutupluluk çizgesinin $\frac{1}{2} q (q + 1)^2$ ayrıtı vardır (@thm:tur-polarity). Fark yalnızca $\frac{1}{2}(q + 1)$'dir; bu, kaldırmak zorunda kaldığımız bir ilmeği olan her köşe için yarım demektir. Z. Füredi kutupluluk çizgesinin en iyi olduğunu ispatladı: her $q > 13$ asal kuvveti için
$$ \operatorname{ex}(q^2 + q + 1, C_4) = \frac{1}{2} q (q + 1)^2 $$
[@furedi1996a]. Bunu ispatsız ifade ediyoruz. Diğer $n$ sayıları için kesin değer yalnızca az sayıda durumda bilinmektedir.

::: check chk:zara-reiman
1. @thm:zara-reiman içindeki sınırı $n = 31$ için hesaplayın. Bu sınıra erişilir mi?
2. Bir projektif düzlem için hangi iki eşitsizlik eşitliktir ve bunlar ne söyler?
3. $q = 2$ için $\frac{1}{2} q (q+1)^2$ değerini $\operatorname{ex}(7, C_4)$ ile karşılaştırın.
:::
