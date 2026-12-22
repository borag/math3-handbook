---
title: Sayıların boyanması
source: content/D11-olympiad-combinatorics/05-pigeonhole-arguments/05-php-schur.md
source_hash: "376aedd6"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Sayıların bir boyaması, sayıların kutulara yerleştirilmesidir. Her renk için bir kutu vardır. D1 Bölüm 14'teki Schur teoremi, $1, 2, \dots, N$ sayılarının $r$ renkle boyanmasında, $N \ge R_r(3) - 1$ olduğunda $x$, $y$ ve $x + y$ sayılarının aynı renkte olduğunu söyler (@thm:schur). Burada $R_r(3)$, $K_n$ çizgesinin ayrıtlarının $r$ renkle yapılan her boyamasında üç ayrıtı aynı renkte olan bir üçgen bulunmasını sağlayan en küçük $n$ sayısıdır. İspat, tam çizgenin $\{i, j\}$ ayrıtını $\lvert i - j \rvert$ sayısının rengiyle boyamıştı. Bu kısım, o ispatı 1978'den bir problem üzerinde çalıştırır ve her adımı güvercin yuvası ilkesi yürütür.

## Farklar hilesi

@fig:php-schur, hileyi küçük bir durumda gösteriyor. 1'den 5'e kadar olan sayılar iki renkle boyanır ve $0, \dots, 5$ köşeleri üzerindeki $K_6$ çizgesinin ayrıtları farklarının renklerini alır. 1'den 5'e kadar olan sayıların boyamasında $2 + 3 = 5$ toplamı tek renktedir ve çizge bunu bir üçgen olarak gösterir.

::: figure fig:php-schur {fig=d11-php-schur}
Solda: 1'den 5'e kadar olan sayılar iki renkte. 1 ve 4 turuncu, 2, 3 ve 5 mavidir. Sağda: 0'dan 5'e kadar köşeler üzerindeki tam çizge. $\{i, j\}$ ayrıtı $\lvert i - j \rvert$ sayısının rengindedir, turuncu ayrıtlar kesik çizgiyle çizilmiştir. Kalın $0, 2, 5$ üçgeninin farkları mavi olan 2, 3 ve 5'tir ve $2 + 3 = 5$.
:::

Üç ayrıtı aynı renkte olan $i < j < k$ üçgeni, aynı renkteki $x = j - i$, $y = k - j$ ve $z = k - i$ sayılarını verir ve her zaman $x + y = z$ olur. $x = y$ ise üçgen $2x = z$ verir. Çizge farklar dışındaki her şeyi unutur ve üç sayının farkları her zaman bir toplam oluşturur.

## 1978 derneği

::: proposition prop:php-society (IMO 1978, Problem 6)
Uluslararası bir derneğin üyeleri altı farklı ülkeden gelmektedir. Üye listesinde $1, 2, \dots, 1978$ diye numaralanmış 1978 isim vardır. O zaman öyle bir üye vardır ki numarası, kendi ülkesinden iki üyenin numaralarının toplamıdır ya da kendi ülkesinden bir üyenin numarasının iki katıdır [@imo1978].
:::

1'den 1978'e kadar her sayıyı, üyesinin ülkesine göre boyayın. Aynı renkte $x$, $y$ ve $x + y$ sayılarını istiyoruz ve $x = y$ olabilir. $0, 1, \dots, 1978$ diye 1979 köşe üzerinde bir tam çizge kurun ve $\{i, j\}$ ayrıtını $\lvert i - j \rvert$ numaralı üyenin ülkesine göre boyayın. Farklar hilesine göre, üç ayrıtı aynı renkte olan bir üçgen problemi çözer. Bu yüzden, ayrıtları 6 renkte olan 1979 köşe arasında böyle bir üçgen bulmak yeter.

::: proof
Her biri bir öncekinin içinde olan ve ayrıtları gitgide daha çok rengi dışarıda bırakan bir köşe kümesi dizisi bulalım.

Bir $v_1$ köşesi seçin. Onun 1978 ayrıtı 6 renktedir. Bu yüzden en az $\lceil 1978/6 \rceil = 330$ tanesi tek renktedir, bu renge 1 diyelim. Bu ayrıtların öbür uçlarından oluşan 330 köşelik kümeye $S_1$ diyelim. $S_1$ içindeki bir ayrıt 1 renginde ise $v_1$ ile birlikte 1 renginde bir üçgen oluşturur ve işimiz biter. O hâlde $S_1$ içindeki ayrıtların 1 rengini içermediğini varsayalım.

$S_1$'den bir $v_2$ köşesi seçin. Onun $S_1$ içindeki 329 ayrıtı 5 renktedir. Bu yüzden en az $\lceil 329/5 \rceil = 66$ tanesi tek renktedir, bu renge 2 diyelim. Bunların 66 öbür ucundan oluşan kümeye $S_2$ diyelim. $S_2$ içindeki 2 renkli bir ayrıt $v_2$ ile bir üçgen oluşturur. O hâlde $S_2$ içindeki ayrıtların 1 ve 2 renklerini içermediğini varsayalım.

Aynı biçimde sürdürün. $S_2$'den bir köşenin 4 renkte 65 ayrıtı vardır ve bunların $\lceil 65/4 \rceil = 17$ tanesi 3 rengini paylaşır. Bunlar 17 köşeli $S_3$ kümesini verir. $S_3$'ten bir köşenin 3 renkte 16 ayrıtı vardır ve bunların $\lceil 16/3 \rceil = 6$ tanesi 4 rengini paylaşır. Bunlar 6 köşeli $S_4$ kümesini verir. $S_4$'ten bir köşenin 2 renkte 5 ayrıtı vardır ve bunların $\lceil 5/2 \rceil = 3$ tanesi 5 rengini paylaşır. Bunlar 3 köşeli $S_5$ kümesini verir. $S_5$ içindeki ayrıtlar 1'den 5'e kadar renkleri içermez, bu yüzden üçü de 6 renklidir ve $S_5$ tek renkli bir üçgendir. Her aşamada ya tek renkli bir üçgen ortaya çıkar ya da devam ederiz ve son aşama bir üçgen verir.
:::

İspat, şu Ramsey sınırının ispatıdır:
$$ R_r(3) \le r \bigl(R_{r-1}(3) - 1\bigr) + 2 $$
Bu sınır D1'dendir (@eq:ram-triangle-colors) ve ispat onu altı renk için açıkça yazar. $R_1(3) = 3$ değerinden başlayan sınır, $r = 2, \dots, 6$ için 6, 17, 66, 327 ve 1958 değerlerini verir. Demek ki 1958 köşe yeter, yani $1, \dots, 1957$ numaralı üyeler yeter. 1978 derneğinde 21 üye fazladan vardı.

Geriye doğru okunduğunda zincir, her aşamanın kaç köşeye ihtiyaç duyduğunu gösterir. Son aşama 3 köşeye ihtiyaç duyar. Ondan önceki aşama, 2 renkte $2 \cdot 2 + 1 = 5$ ayrıtı olan bir köşeye, yani 6 köşeye ihtiyaç duyar. Ondan önceki aşama 3 renkte $3 \cdot 5 + 1 = 16$ ayrıta, yani 17 köşeye ihtiyaç duyar ve böyle sürer. Her aşama renk sayısıyla çarpar, bu yüzden sayı $r!$ gibi büyür. @exr:php-schur-factorial bunu kesinleştirir.

## Renkler nereye kadar gider

D1, $S(r)$ sayısını, $1, \dots, N$ sayılarının $r$ renkle, aynı renkte hiçbir $x$, $y$, $x + y$ bulunmayacak biçimde boyanabildiği en büyük $N$ olarak tanımladı. Yani $S(r) \le R_r(3) - 2$. İki renk için $S(2) = 4$ olur: @fig:php-schur içindeki boyama 5'te bozulur, 1'den 4'e kadar olan sayıların $\{1, 4\}$, $\{2, 3\}$ boyaması ise işe yarar. Bilinen değerler $S(3) = 13$, $S(4) = 44$ ve $S(5) = 160$'tır [@heule2018]. $S(6)$ değeri bilinmiyor, bu yüzden 1978 probleminin keskin biçimi bilinmiyor.

İspatın iki fikri sık geri döner. Birincisi, sayıların bir boyaması farklar yoluyla ayrıtların bir boyamasını verir. İkincisi, tek renkli büyük bir küme, o rengi bırakıp Ramsey teoreminin ispatlarındaki gibi daha az renkle devam etmemizi sağlar. Bu türden problemlerde önce sayın: $R_6(3) \le 1958$ sınırı, ispatı yazmadan önce ispatın işe yarayacağını bize söyledi.

::: check chk:php-schur
1. $1, \dots, 8$ sayılarını iki renkle boyayın: sayının 3'e bölümünden kalanın 1 olup olmamasına göre. Aynı renkte $x$, $y$ ve $x + y$ bulun.
2. @prop:php-society ispatında, $v_2$ köşesinin $S_1$ içindeki 329 ayrıtı neden en çok 5 renktedir?
3. Üç ülke ve $1, \dots, N$ numaralı üyeler için ispatın zinciri hangi $N$ değerine ihtiyaç duyar?
:::
