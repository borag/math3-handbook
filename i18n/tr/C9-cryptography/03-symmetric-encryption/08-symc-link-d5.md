---
title: Bir kod olarak MixColumns
source: content/C9-cryptography/03-symmetric-encryption/08-symc-link-d5.md
source_hash: "75f7c85c"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Uzunluğu 8 olan bir kod {#sec:symc-link-code link=D5}

Bu kısım MixColumns'u D5'in kodlarına bağlar. Kitabın geri kalanı ona bağlı değildir. AES'in tasarımcıları matrislerini kodlama teorisinden aldı ve D5'in bir teoremi hiçbir matrisin daha iyisini yapmadığını söyler.

Bir $u$ sütununun dört baytını ve onun $Mu$ görüntüsünün dört baytını yan yana yazın. Şu küme
$$ C = \{ (u, Mu) : u \in \mathbb{F}_{256}^4 \} $$ {#eq:symc-code}
$\mathbb{F}_{256}^8$'in 4 boyutlu bir alt uzayıdır. Demek ki, üreteç matrisi $G = [\, I_4 \mid M^{\mathsf T} \,]$ olan bir [[linear-code|doğrusal koddur]] (@def:lcod-linear-code). Kodun alfabesinde, her bayt için bir tane olmak üzere, 256 sembol vardır. $(u, Mu)$ kelimesinin [[hamming-weight|ağırlığı]] $\operatorname{wt}(u) + \operatorname{wt}(Mu)$'dur. 0'dan farklı bir kelimenin en küçük ağırlığı, @thm:lcod-min-weight gereğince, kodun [[minimum-distance|en küçük uzaklığıdır]]. Ama bu aynı zamanda, @sec:symc-aes kısmında tanımladığımız biçimiyle, $M$'nin dallanma sayısıdır. Demek ki elimizde bir sözlük var.

| AES'te | Kodlama teorisinde |
| --- | --- |
| bir sütun ve görüntüsü | uzunluğu 8 olan bir kod kelimesi |
| ikisindeki sıfırdan farklı baytların sayısı | kod kelimesinin ağırlığı |
| $M$'nin dallanma sayısı | $C$'nin en küçük uzaklığı $d$ |
| $M$'nin bütün kare alt matrisleri tersinirdir | $G$'nin her 4 sütunu bağımsızdır |
| olabilecek en büyük dallanma sayısı | bir MDS kodu |

::: proposition prop:symc-branch-code (Dallanma sayısı en çok 5'tir)
$A$, sonlu bir cisim üzerinde boyutu $r$ olan tersinir bir matris olsun. Dallanma sayısı, uzunluğu $2r$ ve boyutu $r$ olan $\{(u, Au)\}$ kodunun en küçük uzaklığıdır. En çok $r + 1$'dir ve eşitlik ancak ve ancak kod bir MDS kodu ise geçerlidir. $r = 4$ için sınır 5'tir ve $M$ ona ulaşır.
:::

::: proof
Birinci iddia yukarıda $M$ için gösterildi ve $A$ için ispat aynıdır. [[singleton-bound|Singleton sınırı]] (@thm:cbd-singleton) $k + d \le n + 1$ verir. Burada $k = r$ ve $n = 2r$'dir, bu yüzden $d \le r + 1$ olur. Eşitlik, bir [[mds-code|MDS kodunun]] tanımıdır (@def:cbd-mds). @prop:symc-mixcolumns gereğince $M$'nin dallanma sayısı 5'tir.
:::

Tablonun dördüncü satırı @prop:cbd-mds-columns ölçütüdür. $I_4$ parçasından $4 - j$ sütun, $M^{\mathsf T}$ parçasından $j$ sütun seçin. Bunların determinantı, işaret farkıyla, $M$'nin boyutu $j$ olan bir minörüdür. Demek ki @exr:symc-mixcolumns alıştırmasındaki 69 minör, 8 sütun arasından 4 sütunun 70 seçiminden, $I_4$'ün kendisinin seçimi çıkarılınca kalanlardır.

::: example ex:symc-min-words (Ağırlığı 5 olan kelimeler)
Kaç $u$ sütunu 5 değerine ulaşır? 8 yerin 5'ini seçin. $C$'nin diğer üç yerde 0 olan kelimeleri, $4 - 3 = 1$ boyutlu bir uzay oluşturur, çünkü $G$'nin her 3 sütunu bağımsızdır. Demek ki 0'dan farklı böyle 255 kelime vardır. Ağırlıkları en çok 5'tir ve $d = 5$ olduğundan tam 5'tir. Toplam olarak, 0'dan farklı $2^{32} - 1$ kelime arasında ağırlığı 5 olan $\binom{8}{5} \cdot 255 = 14\,280$ kelime vardır.
:::

@sec:symc-differential kısmının küçük şifresiyle karşılaştırın. O yalnızca bitlerin yerini değiştirir ve böyle bir $A$ dönüşümü için $\operatorname{wt}(Au) = \operatorname{wt}(u)$'dur. Demek ki tek bir bit tek bir bite gider ve bit olarak sayılan dallanma sayısı 2'dir. En iyi izinin üç turda yalnızca dört etkin S-kutusunun olmasının nedeni budur.

Kod ikinci bir olgu da verir. $d = 5$ olan bir MDS kodu 4 silintiyi düzeltir (@prop:chan-erasures). AES'te bu, bir sütunun ve görüntüsünün sekiz baytından herhangi dördünün diğer dördünü belirlediği anlamına gelir. MixColumns'tan önceki iki baytı ve sonraki iki baytı bilen bir saldırgan bütün sütunu bilir.

Tasarımcılar neden daha büyük bir matris almadı? Aynı anda sekiz bayt, 9 dallanma sayısını verirdi. Ama o matrisin 64 elemanı vardır ve her çarpma zaman alır. $M$'nin $\texttt{01}$, $\texttt{02}$ ve $\texttt{03}$ elemanları ucuzdur, çünkü onlarla bir çarpım en çok bir kaydırma ve iki toplama gerektirir. Ayrıca dört turda 25 etkin S-kutusu yeterlidir.

::: check chk:symc-link-d5
1. Boyutu 4 olan birim matrisin dallanma sayısı nedir?
2. $C$'nin hangi kelimesi $u = (\texttt{01}, 0, 0, 0)$'a karşılık gelir ve ağırlığı nedir?
3. $\mathbb{F}_{256}$ üzerinde boyutu 4 olan bir matrisin bir elemanı 0'a eşit. Dallanma sayısı 5 olabilir mi?
:::
