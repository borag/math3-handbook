---
title: Alıştırmalar
source: content/A1-linear-algebra/02-systems/exercises.md
source_hash: "083779d2"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:two-by-two {level=1}
Her sistemi yok etme ve geriye doğru yerine koyma ile çözün ve cevabınızı iki denklemde de kontrol edin.

(a) $x + 3y = 5$, $2x - y = 3$.

(b) $2x + 4y = 6$, $3x + 5y = 7$.

(c) (a) şıkkındaki sistem için, @fig:row-picture-2d ve @fig:column-picture-2d içindeki gibi satır resmini ve sütun resmini çizin.
:::

::: exercise exr:three-by-three {level=1}
Yok etme ve geriye doğru yerine koyma ile çözün:

$$ \begin{aligned} x + 2y + z &= 3 \\ 2x + 5y + 3z &= 8 \\ -x + y + 4z &= 9 \end{aligned} $$

Kullandığınız her satır işlemini yazın.
:::

::: exercise exr:which-echelon {level=1}
Her matris için, basamak biçiminde mi, indirgenmiş basamak biçiminde mi, yoksa hiçbirinde mi olduğunu söyleyin. Basamak biçiminde olanlar için pivot sütunlarını verin.

$$ \text{(a)} \begin{bmatrix} 1 & 0 & 2 \\ 0 & 1 & 3 \end{bmatrix} \quad \text{(b)} \begin{bmatrix} 1 & 4 & 2 \\ 0 & 2 & 1 \\ 0 & 0 & 0 \end{bmatrix} \quad \text{(c)} \begin{bmatrix} 0 & 1 & 2 \\ 1 & 0 & 3 \end{bmatrix} \quad \text{(d)} \begin{bmatrix} 1 & 0 & 0 \\ 0 & 0 & 0 \\ 0 & 0 & 1 \end{bmatrix} \quad \text{(e)} \begin{bmatrix} 1 & 2 & 0 & 1 \\ 0 & 0 & 1 & 4 \\ 0 & 0 & 0 & 0 \end{bmatrix} \quad \text{(f)} \begin{bmatrix} 0 & 0 \\ 0 & 0 \end{bmatrix} $$
:::

::: exercise exr:reduce-and-solve {level=1}
$x_1 + 2x_2 - x_3 = 1$, $2x_1 + 4x_2 + x_3 = 5$ sisteminin genişletilmiş matrisini indirgenmiş basamak biçimine getirin. Pivot değişkenleri ve serbest değişkenleri adlandırın ve bütün çözümleri yazın.
:::

::: exercise exr:read-solution-sets {level=1}
Her matris, bir sistemin genişletilmiş matrisinin indirgenmiş basamak biçimidir. Sistemin çözümünün olmadığını, tek bir çözümünün olduğunu ya da sonsuz çoklukta çözümünün olduğunu söyleyin ve çözüm varsa genel çözümü yazın.

$$ \begin{gathered} \text{(a)} \left[\begin{array}{rrr|r} 1 & 0 & 0 & 3 \\ 0 & 1 & 0 & -1 \\ 0 & 0 & 1 & 2 \end{array}\right] \quad \text{(b)} \left[\begin{array}{rrr|r} 1 & 0 & 2 & 1 \\ 0 & 1 & -1 & 4 \\ 0 & 0 & 0 & 1 \end{array}\right] \\[6pt] \text{(c)} \left[\begin{array}{rrrr|r} 1 & -3 & 0 & 0 & 2 \\ 0 & 0 & 1 & 0 & 5 \\ 0 & 0 & 0 & 1 & -1 \end{array}\right] \quad \text{(d)} \left[\begin{array}{rrr|r} 1 & 0 & -1 & 0 \\ 0 & 1 & 2 & 0 \\ 0 & 0 & 0 & 0 \end{array}\right] \end{gathered} $$
:::

::: exercise exr:special-solutions {level=1}
Şu matrisin indirgenmiş basamak biçimini, rankını ve temel çözümlerini bulun:

$$ A = \begin{bmatrix} 1 & 2 & 0 & -1 \\ 2 & 4 & 1 & 1 \end{bmatrix}. $$

Her $\mathbf{s}$ temel çözümünü, $A\mathbf{s}$ ifadesini $A$'nın sütunlarının bir bileşimi olarak hesaplayarak kontrol edin.
:::

::: exercise exr:parameter-two {level=2}
$x + hy = 2$, $4x + 8y = k$ sisteminin hangi $h$ ve $k$ sayıları için çözümü yoktur, tek bir çözümü vardır ya da sonsuz çoklukta çözümü vardır? Her durumu satır resminde anlatın.
:::

::: exercise exr:parameter-three {level=2}
Şu sistemin hangi $a$ sayıları için çözümü yoktur, tek bir çözümü vardır ya da sonsuz çoklukta çözümü vardır?

$$ \begin{aligned} x + y + az &= 1 \\ x + ay + z &= 1 \\ ax + y + z &= 1 \end{aligned} $$

Tek bir çözüm olduğunda çözümü verin.
:::

::: exercise exr:balance {level=2}
Homojen bir sistem kurup çözerek her kimyasal denklemi en küçük pozitif tam sayılarla denkleştirin.

(a) $x_1\,\mathrm{Fe} + x_2\,\mathrm{O_2} \to x_3\,\mathrm{Fe_2O_3}$ (demir paslanır).

(b) $x_1\,\mathrm{C_2H_6} + x_2\,\mathrm{O_2} \to x_3\,\mathrm{CO_2} + x_4\,\mathrm{H_2O}$ (etan yanar).
:::

::: exercise exr:interpolation {level=2 compute=true}
$y = a + bx + cx^2$ parabolü $(1, 2)$, $(2, 3)$ ve $(3, 6)$ noktalarından geçiyor.

(a) Üç koşulu $a$, $b$, $c$ bilinmeyenlerinde bir doğrusal denklem sistemi olarak yazın ve çözün.

(b) $x_1$, $x_2$, $x_3$ birbirinden farklı üç sayı olsun. $(x_1, 0)$, $(x_2, 0)$ ve $(x_3, 0)$ noktalarından geçen bir parabol için homojen sistemin yalnızca aşikâr çözümünün olduğunu gösterin. İlk koordinatları farklı herhangi üç noktadan tek bir $y = a + bx + cx^2$ eğrisinin geçtiği sonucunu çıkarın.

(c) (a) şıkkını örneklerdeki `RREFRat` ile ya da kesirleri satır indirgeyen herhangi bir programla kontrol edin.
:::

::: exercise exr:consistency-condition {level=2}
$A = \begin{bmatrix} 1 & 2 \\ 2 & 5 \\ 3 & 7 \end{bmatrix}$ olsun. $A\mathbf{x} = \mathbf{b}$ sisteminin çözümünün olması için $\mathbf{b} = (b_1, b_2, b_3)$ üzerindeki koşulu bulun. $\mathbf{b} = (1, 1, 2)$ için çözüm var mı? $\mathbf{b} = (1, 1, 1)$ için? Bu koşul sütun resminde ne söylüyor?
:::

::: exercise exr:roundabout {level=2}
Tek yönlü üç sokak, $A$, $B$, $C$ kavşaklarıyla bir üçgen oluşturuyor. 1. sokak $A$'dan $B$'ye, 2. sokak $B$'den $C$'ye, 3. sokak $C$'den $A$'ya gidiyor. Her saatte üçgene $A$'dan 300 araba giriyor, $B$'den 100 araba ve $C$'den 200 araba çıkıyor. Her kavşak için bir denklem yazın, $x_1$, $x_2$, $x_3$ akışları için genel çözümü bulun ve her sokaktaki en küçük olası akışı bulun.
:::

::: exercise exr:reversible {level=3}
(a) Bir satır işlemi $A$ matrisini $B$'ye dönüştürüyorsa, aynı türden bir satır işleminin $B$'yi $A$'ya dönüştürdüğünü gösterin. Her adımdan önce ve sonra satırların elemanlarını yazın.

(b) $\sim$ bağıntısının aynı boyuttaki matrisler üzerinde bir denklik bağıntısı olduğunu gösterin.

(c) $R_i \to R_i + cR_j$ tanımı $i \ne j$ ister. “$R_i \to R_i + cR_i$” işleminin bir sistemin çözüm kümesini değiştirebileceğini bir örnekle gösterin.
:::

::: exercise exr:more-unknowns-induction {level=3 lean=true}
@cor:more-unknowns sonucunu indirgenmiş basamak biçimini kullanmadan, $m$ denklem sayısı üzerinden tümevarımla ispatlayın. Hiçbir denklem $x_1$'i içermiyorsa hemen sıfırdan farklı bir çözüm bulun. Aksi hâlde bir denklemi kullanarak $x_1$'i diğerlerinden yok edin.
:::

::: exercise exr:all-rref-2x3 {level=3}
İndirgenmiş basamak biçimindeki bütün $2 \times 3$ matrisleri bulun. Bunları pivot sütunlarına göre sıralayın ve herhangi bir sayı olabilen elemanlar için harf kullanın.
:::

::: exercise exr:one-for-all {level=3}
$A$, $n \times n$ boyutlu bir matris olsun. $A\mathbf{x} = \mathbf{b}$ sisteminin bir $\mathbf{b}$ sağ tarafı için tek bir çözümü varsa, $A\mathbf{x} = \mathbf{c}$ sisteminin her $\mathbf{c}$ sağ tarafı için tek bir çözümü olduğunu ispatlayın. Aynısı bir $3 \times 2$ matris için doğru mudur?
:::

::: exercise exr:lights-out {level=4 compute=true source=anderson1998}
Lights Out oyunu $5 \times 5$ ışıktan oluşan bir tahtada oynanır. Bir ışığa basmak, @fig:lights-out içindeki gibi, onu ve üstündeki, altındaki, solundaki, sağındaki komşularını açar ya da kapatır. Amaç bütün ışıkları kapatmaktır.

(a) Basma sırasının önemli olmadığını ve bir ışığa iki kez basmanın hiçbir şey yapmadığını gösterin. Demek ki bir çözüm, basılacak ışıkların bir kümesidir: 25 elemanının her biri 0 ya da 1 olan bir $\mathbf{x}$ vektörü.

(b) Oyunu, $1 + 1 = 0$ olan iki elemanlı cisimde 25 denklemli bir $A\mathbf{x} = \mathbf{b}$ doğrusal denklem sistemi olarak yazın. Burada $\mathbf{b}$ başlangıç tahtasıdır.

(c) $A$'yı mod 2'de çalışan bir programla satır indirgeyin ve rankını bulun. Hangi tahtalar kapatılabilir? @fig:lights-out içindeki (a) tahtası bunlardan biri mi ve en kısa çözüm kaç basma ister?

(d) Bütün $2^{25}$ tahtanın kaçta kaçı kapatılabilir?

Anderson ve Feil [@anderson1998] oyunu bu yolla çözer.
:::

::: figure fig:lights-out {fig=a1-lights-out width=0.5}
$5 \times 5$ tahtada Lights Out. (a) içindeki işaretli kareye basmak onu ve dört komşusunu değiştirir ve (b) tahtasını verir.
:::

::: exercise exr:gauss-jordan-count {level=4 compute=true source=trefethenbau1997}
@prop:elimination-count, yok etmeyi ve ardından geriye doğru yerine koymayı sayar. @alg:gauss-jordan algoritmasının, pivotları sıfırdan farklı ve yer değiştirmesiz bir $n \times (n + 1)$ genişletilmiş matris üzerindeki işlemlerini, 0 ya da 1 olacağını bildiği elemanlar üzerinde aritmetik yapmadığı durumda sayın. Sayının $n^3$ artı $n$'de daha düşük dereceli terimler olduğunu, geriye doğru yerine koymalı yok etmede ise $\frac{2}{3}n^3$ artı daha düşük terimler olduğunu gösterin ve fazladan yarının nereden geldiğini açıklayın. Sonra ikisini de bir programla rastgele sistemler üzerinde zamanlayın ve sayımlarınızla karşılaştırın. Trefethen ve Bau [@trefethenbau1997, Ders 20] sayımı tartışır.
:::

## Konuşalım

1. Bilinmeyeni denklemden fazla olan bir sistemin neden hiçbir zaman tek bir çözümünün olmadığını bir arkadaşınıza açıklayın. Sonra birlikte, tek bir çözümü olan ve sonsuz çoklukta çözümü olan, denklemi bilinmeyenden fazla birer sistem bulun.
2. İki bilinmeyenli iki denklem için satır resmi ile sütun resminden hangisini daha yararlı buluyorsunuz? Beş bilinmeyenli beş denklem için? Her resmin diğerinin gösteremediği neyi gösterebildiğini bir arkadaşınızla tartışın.
3. Bir bilgisayar programı 1000 bilinmeyenli bir sistemin çözümünü veriyor. Bunu nasıl kontrol edeceğinizi tartışın. $A\mathbf{x}$ değerinin $\mathbf{b}$'ye yakın olması size ne söyler, ne söylemez? @fig:roundoff içindeki resmi kullanın.
4. @sec:elimination kısmının ana fikrini okul cebirini bilen birine öğretin: bir denklemi, başka bir denklemin katıyla toplamıyla değiştirmek neden aynı çözümleri korur? @fig:row-op-pencil içindeki iki doğruyu kullanın ve birden fazla formül kullanmayın.
5. Proje: kesirlerden oluşan bir matrisi satır indirgeyen kısa bir program yazın; herhangi bir dilde ya da bir hesap tablosunda olabilir. Programı bölümün açılışındaki tahıl problemi ve kendi yazdığınız iki sistem üzerinde deneyin, sonra mod 2'de çalıştırarak bir arkadaşınızın kurduğu bir Lights Out tahtasını çözmek için kullanın. Arkadaşınıza basılacak ışıkları ve programın onları nasıl bulduğunu gösterin.
