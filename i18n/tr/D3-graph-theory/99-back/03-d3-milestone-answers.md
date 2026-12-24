---
title: Kitap sonu değerlendirmesinin cevapları
source: content/D3-graph-theory/99-back/03-d3-milestone-answers.md
source_hash: "71a0b0a4"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bunlar @sec:d3-milestone-check için cevaplardır. Her cevaptan sonra parantez içinde, yeniden okunacak kısımlar verilmiştir. Başka bir doğru ispat ya da kurgu da doğrudur.

## Bağlantılılık ve eşlemeler

1. $000, 100, 110, 111$ ve $000, 010, 011, 111$ ve $000, 001, 101, 111$ yolları yalnızca uç köşelerini paylaşır. Dördüncü bir yol $000$'dan dördüncü bir ayrıtla çıkmak zorunda kalırdı, ama $000$'ın derecesi 3'tür. $000$'ın üç komşusu olan $100$, $010$ ve $001$, onu $111$'den ayırır ve hiçbir iki köşe bunu yapamaz. Menger teoremi, bir ayırıcı kümenin en küçük büyüklüğünün bu tür yolların en büyük sayısına eşit olduğunu söyler; burada bu sayı 3'tür. (@sec:kcon-separators ve @sec:kcon-menger.)
2. Bloklar $abv$ üçgeni, $cdv$ üçgeni ve $ce$ ayrıtıdır. Kesim köşeleri $v$ ve $c$'dir. Blok ağacı bir yoldur: $abv$ bloğu, $v$ köşesi, $cdv$ bloğu, $c$ köşesi ve $ce$ bloğu. (@sec:kcon-blocks.)
3. $S = \{z\}$ alın. O zaman $G - S$ çizgesinin, tek sayıda köşesi olan üç bileşeni vardır (üç üçgen), yani $\operatorname{odd}(G - S) - |S| = 2$ olur ve Tutte-Berge formülü bir eşlemede en çok $(10 - 2)/2 = 4$ ayrıt olabileceğini verir. İlk üçgen $xyy'$ olsun. $\{zx, yy'\}$ ayrıtlarını ve öteki iki üçgenin her birinden bir ayrıtı içeren eşlemenin 4 ayrıtı vardır. Yani bir eşlemenin en büyük büyüklüğü 4'tür. (@sec:gmat-tutte ve @sec:gmat-tutte-berge.)
4. Bir $v$ köşesi ve her birinde bir ayrıtın altbölüntüsü alınmış üç $K_4$ kopyası alın. $v$'yi her kopyada ayrıtın üzerine eklenen köşeye bağlayın. Her köşenin derecesi 3'tür ve çizgenin 16 köşesi vardır. Her kopyanın 5 köşesi olduğundan $G - v$ çizgesinin, tek sayıda köşesi olan üç bileşeni vardır ve Tutte koşulu $S = \{v\}$ için sağlanmaz. $v$'deki üç ayrıt köprüdür, bu yüzden çizge Petersen teoreminin “köprü yok” varsayımını sağlamaz. (@sec:fctr-petersen.)

## Döngüler ve boyamalar

5. Küçük parçanın $m$ köşesini silin. Geriye $n > m$ yalıtılmış köşe kalır. Bir Hamilton çizgesinden bir $S$ kümesi silindikten sonra en çok $|S|$ bileşen kalır, bu yüzden $K_{m,n}$ Hamilton çizgesi değildir. $K_{3,3}$ çizgesinde komşu olmayan ikililer aynı parçadadır ve dereceleri toplamı $3 + 3 = 6 = n$ olur. Bu yüzden kapanış hepsini ekler ve kapanış $K_6$ olur. Bondy ve Chvátal teoremine göre, altıgen çevresindeki döngünün gösterdiği gibi $K_{3,3}$ Hamilton çizgesidir. (@sec:ham-closure ve @sec:ham-toughness.)
6. $M(G)$ çizgesinin $2n + 1$ köşesi ve $3m + n$ ayrıtı vardır, bu yüzden $M(C_5)$ çizgesinin 11 köşesi ve 20 ayrıtı vardır. Kromatik sayısı $\chi(C_5) + 1 = 4$'tür. Mycielski kurgusu üçgensiz bir çizgeyi üçgensiz tuttuğu için üçgeni yoktur. $v_2$'nin kopyası olan $u_2$, $v_2$'nin komşuları $v_1$ ve $v_3$'e bağlı olduğundan $v_1 v_2 v_3 u_2$ 4-döngüsü vardır. Yani en kısa döngünün uzunluğu 4'tür. (@sec:vcol-mycielski.)
7. $K_5$ çizgesinin 10 ayrıtı vardır ve içindeki bir eşleme en çok 2 ayrıt içerir. Bu yüzden dört renk en çok 8 ayrıtı kapsar ve $\chi'(K_5) = 5$ olur: çizge aşırı doludur, yani ikinci sınıftır. $K_{3,4}$ iki parçalı bir çizgedir ve $\Delta = 4$'tür, bu yüzden Kőnig teoremine göre $\chi'(K_{3,4}) = 4$'tür. (@sec:ecol-konig ve @sec:ecol-classes.)
8. $x$ ve $y$, parçalardan birinin iki köşesi olsun. $x$'e $\{1, 2\}$ listesini, $y$'ye $\{3, 4\}$ listesini, diğer dört köşeye de $\{1, 3\}$, $\{1, 4\}$, $\{2, 3\}$ ve $\{2, 4\}$ listelerini verin. $x$ ve $y$ için yapılan her renk seçimi, diğer köşelerden birinin listesini tamamen tüketir. Her düzlemsel çizgenin 4-seçilebilir olduğu doğru değildir: Voigt, 4-seçilebilir olmayan bir düzlemsel çizge kurdu. Thomassen her düzlemsel çizgenin 5-seçilebilir olduğunu ispatladı. (@sec:lcol-two-choosable, @sec:lcol-thomassen ve @sec:lcol-voigt.)

## Ekstremal ve yönlü çizgeler

9. Turán teoremine göre 10 köşeli ve $K_4$ içermeyen en büyük çizge, parçalarının büyüklükleri 4, 3 ve 3 olan Turán çizgesi $T(10, 3)$'tür. Bu çizgenin $45 - 6 - 3 - 3 = 33$ ayrıtı vardır. Mantel teoremine göre 7 köşeli ve üçgensiz bir çizgenin en çok $\lfloor 49/4 \rfloor = 12$ ayrıtı vardır ve $K_{3,4}$ bu sayıya ulaşır. (@sec:tur-mantel ve @sec:tur-turan.)
10. Evet. Toplam $10 = \binom{5}{2}$'dir ve ilk $k$ terimin toplamları $0, 1, 4, 7, 10$'dur; bunlar $\binom{k}{2} = 0, 1, 3, 6, 10$ değerlerinden küçük değildir. Yani Landau koşulu sağlanır. Bu koşulu sağlayan bir turnuvada $v_1$ bütün oyunları kaybeder, $v_2$ yalnızca $v_1$'i yener ve $v_3$, $v_4$, $v_5$ köşeleri $v_1$ ve $v_2$'yi yener, kendi aralarında da yönlü bir 3-döngü oluşturur. (@sec:dig-kings-scores.)

## Doğrusal cebir

11. $K_4$ çizgesinin Laplace matrisi $L = 4I - J$'den bir satırı ve aynı sütunu silin. Kofaktör $\det \begin{bmatrix} 3 & -1 & -1 \\ -1 & 3 & -1 \\ -1 & -1 & 3 \end{bmatrix} = 16$'dır. $L$'nin özdeğerleri 0 ve üç kez 4'tür, bu yüzden sayı $(4 \cdot 4 \cdot 4)/4 = 16$ olur. İkisi de Cayley formülü $4^{4 - 2}$ ile uyuşur. (@sec:gmx-matrix-tree.)
12. $k = 3$ özdeğerinin katlılığı 1'dir. Diğer ikisi $x^2 - (a - c)x - (k - c) = x^2 + x - 2$ polinomunun kökleridir ve bunlar $r = 1$ ile $s = -2$'dir. Katlılıkları $f$ ve $g$, $f + g = 9$ ve $A$'nın izi 0 olduğu için $3 + f - 2g = 0$ koşullarını sağlar. Yani $f = 5$ ve $g = 4$'tür. (@sec:srg-eigenvalues.)

## Düzlemsellik

13. $K_{3,3}$ çizgesinin düzlemde çizildiğini varsayın. Üçgeni yoktur, bu yüzden her yüzün sınırında en az 4 ayrıt vardır ve $4f \le 2m = 18$ olur. Euler formülü $f = 2 - 6 + 9 = 5$ verir, ama $4 \cdot 5 > 18$'dir. Petersen çizgesinde her yüzün sınırında en az 5 ayrıt vardır, bu yüzden $5f \le 2m = 30$ ve $f \le 6$ olur. Euler formülü $f = 2 - 10 + 15 = 7$ verir, bu bir çelişkidir. (@sec:kur-plane-graphs.)
14. $\{0, 4\}$ köşegenini silin. $\{1, 3, 6\}$ ve $\{2, 5, 7\}$ parçalarını alın. $12$, $15$, $32$, $37$, $62$, $65$ ve $67$ ayrıtları bu parçaları doğrudan birleştirir, $1, 0, 7$ ve $3, 4, 5$ yolları da son iki ikiliyi birleştirir. $K_5$'in bir altbölüntüsü için derecesi 4 olan beş köşe gerekir, ama $V_8$ kübiktir. Yani $V_8$ düzlemsel değildir ve Kuratowski alt çizgeleri $K_{3,3}$'ün altbölüntüleridir. (@sec:kur-minors ve @sec:kur-kuratowski.)
15. Dördüncü köşe, üç komşusunun ortalamasıdır: $(1, 1)$. Heawood sayısı $H(2) = \lfloor (7 + \sqrt{97})/2 \rfloor = 8$'dir. Ringel ve Youngs teoremine göre $K_8$ çizgesinin cinsi $\lceil 4 \cdot 5 / 12 \rceil = 2$'dir ve 8 renge ihtiyaç duyar. (@sec:kur-tutte-embedding ve @sec:kur-heawood.)
