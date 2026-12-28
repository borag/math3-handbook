---
title: Alıştırmalar
source: content/D11-olympiad-combinatorics/05-pigeonhole-arguments/exercises.md
source_hash: "07043f31"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:php-name-boxes {level=1}
Her önerme için nesneleri ve kutuları adlandırın ve ispatı verin. (a) Herhangi $n + 1$ tam sayı arasında, farkı $n$'nin katı olan iki tane vardır. (b) Herhangi beş kafes noktası arasında, orta noktası bir kafes noktası olan iki tane vardır. (c) $1, 2, \dots, 100$ sayılarından seçilen herhangi 51 sayı arasında, 1'den büyük ortak böleni olmayan iki tane vardır.
:::

::: exercise exr:php-egz-sharp {level=1}
(a) $0, 0, 1, 1$ sayılarının hiçbir üçünün toplamının 3'e bölünmediğini kontrol edin. (b) Bunlara beşinci bir $x$ tam sayısı ekleyin. $x$'in 3 modülündeki her kalanı için, toplamı 3'e bölünen üç sayıyı bu beş sayı arasından bulun.
:::

::: exercise exr:php-triangle-area {level=1}
Kenarı 1 olan bir karenin içinde elli bir nokta var ve bunlardan hiçbir üçü aynı doğru üzerinde değil. Bunlardan üçünün, alanı en çok $\frac{1}{50}$ olan bir üçgenin köşeleri olduğunu gösterin. (Bir karenin içindeki üçgenin alanı karenin alanının en çok yarısı kadardır. Bunu da, üçgenin ortadaki köşesinden geçen yatay bir doğruyla ispatlayın.)
:::

::: exercise exr:php-nine-numbers {level=1}
(a) İki basamaklı dokuz sayı için @prop:php-equal-sums ispatındaki nesneleri ve kutuları sayın ve ispatın neden işe yaramadığını açıklayın. (b) @ex:pig-equal-sums içindeki gibi $1, 2, \dots, 100$ sayılarından seçilen $k$ sayı için, aynı sayımın işe yaradığı en küçük $k$ değerini bulun.
:::

::: exercise exr:php-schur-three {level=1}
Bir derneğin üyeleri üç ülkedendir ve üyeler $1, 2, \dots, 16$ ile numaralanmıştır. (a) @prop:php-society ispatını izleyerek, numarası, kendi ülkesinden iki üyenin numaralarının toplamı ya da kendi ülkesinden bir üyenin numarasının iki katı olan bir üye bulunduğunu gösterin. (b) D1 Bölüm 14'teki $\{1, 4, 10, 13\}$, $\{2, 3, 11, 12\}$ ve $\{5, 6, 7, 8, 9\}$ sınıflarıyla yapılan boyamayı kullanarak 13 üyenin yetmediğini gösterin.
:::

::: exercise exr:php-cycle-small {level=1}
(a) Bir çember üzerindeki $1, 1, -1, 1, -1$ tam sayıları için beş başlangıcın her birinden kısmi toplamları hesaplayın ve @lem:php-cycle içindeki başlangıcı bulun. (b) Toplamı 0 olan ve bir çember üzerinde duran tam sayılar için, tüm kısmi toplamları en az 0 olan bir başlangıç bulunduğunu ve $1, -1, 1, -1$ için böyle iki başlangıç olduğunu gösterin.
:::

::: exercise exr:php-cycle-count {level=2}
@lem:php-cycle kullanarak, $n + 1$ tane $+1$ ve $n$ tane $-1$ terimi olan ve tüm kısmi toplamları pozitif olan dizilerin sayısını bulun. Bunların $\frac{1}{2n+1} \binom{2n+1}{n}$ tane olduğunu gösterin ve $n = 2$ için hepsini listeleyin. (Önce böyle bir dizinin $2n + 1$ döndürmesinin hepsinin birbirinden farklı olduğunu gösterin.)
:::

::: exercise exr:php-distinct-sums {level=2}
$n$ pozitif tam sayının $2^n$ alt kümesi olsun ve bu alt kümelerin toplamları birbirinden farklı olsun. Boş küme de 0 toplamıyla sayılır. Sayıların en büyüğünün en az $(2^n - 1)/n$ olduğunu gösterin. Buradan @prop:php-equal-sums önermesini yeniden çıkarın ve sınırı Kısım 1'deki sekiz sayıyla kontrol edin.
:::

::: exercise exr:php-egz-six {level=2}
@thm:php-egz teoreminin $n = 6$ durumunu $n = 2$ ve $n = 3$ durumlarından ispatlayın: herhangi 11 tam sayı arasında, toplamı 6'ya bölünen altı tane vardır.
:::

::: exercise exr:php-chess {level=2}
Bir satranç oyuncusu bir turnuvaya 11 hafta hazırlanıyor. Her gün en az bir oyun oynuyor ve her hafta en çok 12 oyun oynuyor. Ardışık günlerden oluşan bir aralıkta tam 21 oyun oynadığını gösterin. ($a_i$, ilk $i$ günde oynanan oyun sayısı olsun ve $a_i$ ile $a_i + 21$ sayılarına bakın.)
:::

::: exercise exr:php-chain-space {level=2}
Uzaydaki noktaların $x$-koordinatları birbirinden farklı, $y$-koordinatları birbirinden farklı ve $z$-koordinatları birbirinden farklıdır. Böyle herhangi $n^4 + 1$ nokta arasında, $x$'e göre sıralandığında $y$-koordinatları artan ya da azalan ve $z$-koordinatları artan ya da azalan olan $n + 1$ nokta bulunduğunu gösterin.
:::

::: exercise exr:php-subsetsum-run {level=2 compute=true}
examples/D11/subsetsum testini, @ex:pig-equal-sums içindeki gibi $1, 2, \dots, 100$ sayılarından on farklı sayı çekecek biçimde değiştirin. İspat, programın baktığı alt kümelerin sayısı için hangi sınırı veriyor? 5000 rastgele küme çalıştırın ve gördüğünüz en büyük sayıyı sınırla karşılaştırın.
:::

::: exercise exr:php-ellipse {level=2}
@thm:php-minkowski teoremi hangi $c > 0$ değerleri için $x^2 + 5y^2 < c$ elipsinin orijinden başka bir kafes noktası içerdiğini gösterir? Hangi $c$ değerleri için bu doğrudur? İki cevabı karşılaştırın.
:::

::: exercise exr:php-imo2001-p4 {level=3}
$n$ tek sayı ve $n > 1$ olsun ve $k_1, k_2, \dots, k_n$ verilen tam sayılar olsun. $1, 2, \dots, n$ sayılarının $n!$ permütasyonunun her biri $a = (a_1, a_2, \dots, a_n)$ için $S(a) = k_1 a_1 + k_2 a_2 + \dots + k_n a_n$ olsun. $n!$ sayısının $S(b) - S(c)$ farkını böldüğü iki $b \ne c$ permütasyonu bulunduğunu ispatlayın. Bu, IMO 2001'in 4. problemidir [@imo2001].
:::

::: exercise exr:php-egz-product {level=3}
@thm:php-egz teoremi $m$ için ve $n$ için doğruysa, $mn$ için de doğru olduğunu gösterin.
:::

::: exercise exr:php-blichfeldt-k {level=3}
$k \ge 1$ bir tam sayı olsun ve $R$, alanı $k$'dan büyük olan sınırlı bir bölge olsun. $R$ içinde, herhangi ikisinin farkı bir kafes noktası olan $k + 1$ farklı nokta bulunduğunu gösterin.
:::

::: exercise exr:php-tangent {level=3}
Herhangi yedi gerçek sayı arasında, şu koşulu sağlayan $x$ ve $y$ gibi iki sayı bulunduğunu gösterin:
$$ 0 \le \frac{x - y}{1 + xy} \le \frac{1}{\sqrt3} . $$
(Her sayıyı $-\frac\pi2 < t < \frac\pi2$ olmak üzere $\tan t$ olarak yazın.)
:::

::: exercise exr:php-board-n {level=3}
$1, 2, \dots, n^2$ sayıları $n \ge 2$ olmak üzere $n \times n$ bir tahtaya yazılmıştır. Ortak kenarı olan ve içlerindeki sayıların farkı en az $n$ olan iki kare bulunduğunu ve $n$ yerine $n + 1$ konamayacağını gösterin. (Sayıları tahtaya artan sırayla birer birer yazın ve bir satırın ya da bir sütunun ilk kez dolduğu anda durun.)
:::

::: exercise exr:php-dirichlet-minkowski {level=3}
$\alpha$ bir gerçek sayı ve $N \ge 1$ bir tam sayı olsun. @thm:php-minkowski teoremini, $\lvert x \rvert < N + \frac12$ ve $\lvert \alpha x - y \rvert < \frac1N$ koşullarını sağlayan tüm $(x, y)$ noktalarından oluşan bölgeye uygulayın ve $1 \le q \le N$ ve $\lvert q\alpha - p \rvert < \frac1N$ olacak biçimde $p$ ve $q$ tam sayılarını bulun.
:::

::: exercise exr:php-schur-factorial {level=3}
$m_1 = 3$ ve $r \ge 2$ için $m_r = r(m_{r-1} - 1) + 2$ olsun. Bu, Kısım 5'teki $R_r(3)$ için verilen sınırdır. $m_r = \lfloor e \cdot r! \rfloor + 1$ olduğunu gösterin. ($u_r = m_r - 1$ alın ve $u_r = r! \sum_{k=0}^{r} \frac{1}{k!}$ olduğunu gösterin.)
:::

::: exercise exr:php-egz-prime {level=4 source=egz1961}
@thm:php-egz teoremini $n = p$ asal sayısı için ispatlayın. @exr:php-egz-product ile birlikte bu, teoremi her $n$ için ispatlar.
:::

## Konuşalım

- Güvercin yuvası ispatının en zor adımı kutuların seçimidir. Bu bölümden üç ispat alın ve kutuları problemin önermesinden nasıl bulabileceğinizi bir arkadaşınızla konuşun. Hangi ispatlarda kutular gizliydi?
- @prop:php-equal-sums ve @exr:php-distinct-sums aynı olguyu iki yönden ispatlar. Hangi ispatın size daha çok şey söylediğini ve hangisinin bir program verdiğini tartışın.
- @prop:php-society ispatını bir arkadaşınıza öğretin. İlk aşamaları küçük bir durumda, üç renk ve 17 köşeyle çizin ve arkadaşınızın her aşamada bir sonraki $S_i$ kümesini bulmasını isteyin.
- Küçük bir proje: $1, \dots, N$ sayılarını bir arama yoluyla üç renkle boyayan ve hiçbir $x$, $y$, $x + y$ üçlüsü tek renkli olmayacak biçimde çalışan bir program yazın ve başarılı olduğu en büyük $N$ değerini bulun. Sonucu $S(3) = 13$ ile ve ispattaki 16 sınırıyla karşılaştırın.
