---
title: İşaret koymadan saymak
source: content/D14-computational-complexity/03-space-complexity/05-spcx-counting.md
source_hash: "14d4357a"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Nondeterministik bir makine bir yolun var olduğunu doğrulayabilir, çünkü yolu tahmin edebilir. Peki hiçbir yolun olmadığını nasıl doğrulayabilir? $s$'den ulaşılan bütün köşeleri görmeye çalışabilir. Ama işaretler için belleği yoktur. O hâlde hepsini gördüğünü nereden bilir?

N. Immerman ve R. Szelepcsényi cevabı 1987'de, birbirinden bağımsız olarak buldu [@immerman1988; @szelepcsenyi1988]. $s$'den ulaşılan köşelerin *sayısını* bilmek yeterlidir. Makine bu sayıda farklı köşeyi doğrulamışsa başka köşe yoktur.

::: theorem thm:spcx-immerman-szelepcsenyi (Immerman ve Szelepcsényi) {lean="none: Mathlib has no space classes"}
$S$ alanda kurulabilir olsun ve $S(n) \geq \log n$ sağlansın. $A \in \mathrm{NSPACE}(S)$ ise $\{0, 1\}^* \setminus A$ tümleyeni de $\mathrm{NSPACE}(S)$ içindedir. Özel olarak, $\mathrm{NL}$ içindeki her kümenin tümleyeni $\mathrm{NL}$ içindedir. Buna [[immerman-szelepcsenyi-theorem|**Immerman-Szelepcsényi teoremi**]] (Immerman-Szelepcsényi theorem) denir.
:::

$\mathrm{NSPACE}(S)$ içindeki kümelerin tümleyenlerinin sınıfını $\mathrm{coNSPACE}(S)$ ile, $\mathrm{coNSPACE}(\log n)$ sınıfını da $\mathrm{coNL}$ ile gösteririz. Buna göre teorem $\mathrm{NSPACE}(S) = \mathrm{coNSPACE}(S)$ ve $\mathrm{NL} = \mathrm{coNL}$ olduğunu söyler.

## Katmanların sayıları

$G$, $V$ köşeli bir çizge ve $s$ onun köşelerinden biri olsun. $R_i$, $s$'den en çok $i$ ayrıtlı bir yolla ulaşılan köşelerin kümesi olsun ve $r_i = |R_i|$ olsun. O zaman $r_0 = 1$ olur ve $R_{V-1}$, $s$'den ulaşılan bütün köşeleri içerir. Yöntem $r_0$'dan $r_1$'i, sonra $r_1$'den $r_2$'yi bulur ve böyle devam eder. Buna [[inductive-counting|**tümevarımla sayma**]] (inductive counting) denir.

Nondeterministik bir makinenin bir sayıyı hesaplaması ne demektir? Bazı yollar yanlış tahminler yapabilir. Şunu isteriz: her yol ya doğru sayıyla biter ya da yanlış bir tahmini fark eder ve *vazgeçer*. En az bir yol vazgeçmez.

Makinenin $r_i$'yi bildiğini varsayalım. O zaman $R_i$'nin bütün elemanlarını şu şekilde tek tek dolaşabilir.

::: algorithm alg:spcx-walk ($R_i$'nin bütün elemanları, sayılarından yola çıkarak)
Girdi: bir çizge, $s$ köşesi, $i$ ve $r_i$ sayıları. Her yol ya tam olarak $R_i$'nin elemanlarını işler ya da vazgeçer.

1. $c = 0$ olsun
2. çizgenin her $u$ köşesi için, numara sırasıyla:
3. $\quad$ $u \in R_i$ olup olmadığını tahmin edin, tahmin hayır ise sonraki köşeye geçin
4. $\quad$ $s$'den başlayan en çok $i$ ayrıtlı bir yolu köşe köşe tahmin edin, yol $u$'da bitmiyorsa vazgeçin
5. $\quad$ $c$'ye $1$ ekleyin ve $u$'yu işleyin
6. $c \neq r_i$ ise: vazgeçin
:::

Makine bir $u$ köşesini ancak ona giden bir yol gördükten sonra sayar. Bu yüzden sonunda $c$, $R_i$'nin birbirinden farklı bazı elemanlarının sayısıdır. $c = r_i$ ise bunlar bütün elemanlardır.

::: algorithm alg:spcx-next (Sonraki katmanın sayısı)
Girdi: bir çizge, $s$ köşesi, $i$ ve $r_i$ sayıları. Çıktı: $r_{i+1}$.

1. $r = 0$ olsun
2. çizgenin her $v$ köşesi için:
3. $\quad$ @alg:spcx-walk ile $R_i$'nin bütün $u$ elemanlarını dolaşın ve en az bir $u$ için $u = v$ olup olmadığına ya da $u$'dan $v$'ye bir ayrıt olup olmadığına bakın
4. $\quad$ evet ise: $r$'ye $1$ ekleyin
5. $r$'yi döndürün
:::

Bir $v$ köşesi ancak ve ancak $R_i$ içindeyse ya da $R_i$'nin bir elemanından ona bir ayrıt gidiyorsa $R_{i+1}$ içindedir. Bu yüzden 3. satırdaki test, vazgeçmeyen her yolda doğrudur.

::: proof
$N$, $A$'ya $c_0 \, S(n)$ alanda karar versin. @thm:spcx-savitch ispatındaki gibi, $N$'nin $x$ üzerindeki konfigürasyonlarını aynı $m = O(S(n))$ uzunluğunda kelimeler olarak yazarız. $G_x$ çizgesinin $V = 2^m$ köşesi vardır ve $s$ başlangıç konfigürasyonudur. Yeni bir $N'$ makinesi $x$'i, ancak ve ancak $s$'den hiçbir kabul eden konfigürasyona ulaşılmıyorsa kabul etmelidir.

*$N'$ makinesi.* Makine $m$ hücre işaretler ve $i = 0$ ve $r_0 = 1$ ile başlar. @alg:spcx-next algoritmasını $i = 0, 1, \dots, V - 2$ için kullanır ve her seferinde yalnızca yeni sayıyı saklar. Böylece sonunda elinde $r_{V-1}$ olur. Sonra @alg:spcx-walk ile $R_{V-1}$'in bütün elemanlarını bir kez daha dolaşır. Bunlardan biri kabul eden bir konfigürasyonsa reddeder. Dolaşmanın son satırı vazgeçmezse kabul eder. Vazgeçmek, reddetmek demektir.

*Değişmez.* Her $i$ turundan önce, $N'$'nin vazgeçmemiş her yolunda bellekteki sayı $r_i$'dir. Bu, $i = 0$ için doğrudur. $i$ için doğruysa, turdaki her dolaşma ya tam olarak $R_i$'nin elemanlarını işler ya da vazgeçer. Bu yüzden tur ya $r_{i+1}$'i hesaplar ya da vazgeçer. Ayrıca bir yol hiç vazgeçmez: tam olarak $R_i$'nin elemanları için “evet” tahmininde bulunan ve bunların her biri için doğru bir yol tahmin eden yol.

*Cevap.* Son dolaşmada vazgeçmeyen bir yolda $N'$, tam olarak $s$'den ulaşılan köşeleri görmüştür. Bunların hiçbiri kabul eden bir köşe değilse bu yol kabul eder. $x \in A$ ise ulaşılabilen köşelerden en az biri kabul eden bir köşedir. Bu yüzden $N'$'nin her yolu ya bu köşeyi işler ve reddeder ya da vazgeçer. Demek ki $N'$, $x$'i ancak ve ancak $x \notin A$ ise kabul eder.

*Alan.* Bellekte her an $i$, $r_i$, $r$ ve $c$ sayıları, $v$ ve $u$ köşeleri, tahmin edilen yolun o anda bulunduğu köşe ve bu yolun ayrıtlarının sayısı durur. Bunlar en çok $m + 1$ basamaklı sekiz kelimedir. Yolun sonraki köşesi, şimdiki konfigürasyonun en çok iki ardılından biridir. Bu yüzden alan $O(m) = O(S(n))$ olur. Bütün döngüler sonludur, bu yüzden her yol durur.
:::

Bu teorem ve Savitch teoremi, $S$ alanda kurulabilir olmadığında da geçerlidir [@immerman1988]. Bu durumda makine $s = 1, 2, 3, \dots$ değerlerini dener ve her $s$ için aynı saymayla, $N$'nin $s$'den fazla hücreli bir konfigürasyona ulaştığını ya da ulaşmadığını gösterir.

@fig:spcx-layers küçük bir çizgedeki $R_i$ kümelerini gösteriyor.

::: figure fig:spcx-layers {fig=d14-spcx-layers width=0.8}
Altı köşeli bir çizge. Kesikli birer çizgi, $1$ köşesine uzaklığı $0$, en çok $1$, en çok $2$ ve en çok $3$ olan köşeleri çevreler. Sayılar $r_0 = 1$, $r_1 = 3$, $r_2 = 4$ ve $r_3 = 5$'tir. $6$ köşesine hiçbir yol gitmez.
:::

::: example ex:spcx-layers (Altı köşe)
@fig:spcx-layers içindeki çizgede sayılar $1, 3, 4, 5, 5, 5$'tir. $r_1 = 3$'ten $r_2$'yi bulan tura bakın. $v = 4$ için makine $R_1$'in $1$, $2$, $3$ elemanlarını dolaşır. Bu üçü için, önce $1$, sonra $1 \to 2$, sonra $1 \to 3$ yollarıyla, “evet” tahmininde bulunur. $2$'den $4$'e bir ayrıt vardır, bu yüzden $4$ sayılır. $v = 5$ için aynı üç elemanı yeniden dolaşır. Hiçbirinden $5$'e bir ayrıt yoktur ve $c = 3 = r_1$ olur, bu yüzden makine $5 \notin R_2$ olduğundan emindir. Sonuç $r_2 = 4$'tür.

$2$ köşesi için “hayır” ve $3$ köşesi için “hayır” tahmininde bulunan bir yol, $v = 4$ için $c = 1$ bulurdu. $r_1$ ile karşılaştırma olmasaydı $4 \notin R_2$ derdi, bu ise yanlıştır. Karşılaştırma sayesinde vazgeçer.

Sonunda $r_5 = 5$ olur ve makine $1$'den $5$'e kadar olan köşeleri doğrular. Demek ki $1$'den $6$'ya hiçbir yol yoktur.
:::

`examples/D14/space` içindeki `Next` fonksiyonu, tahminleri argüman olarak alan @alg:spcx-next algoritmasıdır. Bir test ona birçok yanlış tahmin verir ve fonksiyon her seferinde ya doğru sayıyı döndürür ya da vazgeçer.

## Neler aktarılamaz

Zaman için bu akıl yürütme çöker. Polinom zamanlı bir makine $2^m$ konfigürasyonun hepsini dolaşamaz. Bu yüzden $\mathrm{NP}$ ve $\mathrm{coNP}$ hakkında hiçbir şey öğrenmeyiz.

::: check chk:spcx-counting
1. @alg:spcx-walk içinde bir yol, $R_i$'de olmayan bir köşe için “evet” tahmininde bulunuyor. Ne olur?
2. Makine her yeni $v$ köşesi için neden yeniden $u = 1$'den başlar? $R_i$'nin listesini saklayabilir miydi?
3. @fig:spcx-layers içindeki çizgede, $s = 4$ başlangıcı için $r_0, r_1, \dots$ sayılarını hesaplayın.
:::
