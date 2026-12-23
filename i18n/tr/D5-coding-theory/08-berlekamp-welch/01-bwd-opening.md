---
title: "On altı yanlış bayt"
source: content/D5-coding-theory/08-berlekamp-welch/01-bwd-opening.md
source_hash: "587e639f"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\operatorname{RS}_{256}[255, 223]$ kodunun en küçük uzaklığı 33'tür. Bir $c$ kod kelimesinin gönderildiğini, $y$'nin ulaştığını ve $d(y, c) \le 16$ olduğunu varsayın. @thm:chan-correct-detect gereğince başka hiçbir kod kelimesi $y$'ye bu kadar yakın değildir.

$256^{223}$ kod kelimesi vardır; hepsini $y$ ile karşılaştırmak için bu çok fazladır. 16 yanlış konumu tahmin edip öteki 239 harften interpolasyon yapabilir ve derecenin 223'ten küçük olup olmadığını test edebiliriz. $\binom{255}{16} \approx 9.45 \cdot 10^{24}$ tahmin vardır. Bunlardan saniyede $10^9$ tanesini test eden bir makineye yaklaşık 300 milyon yıl gerekir.

::: definition def:bwd-bounded-distance (Sınırlı uzaklıkla çözme)
$C$, en küçük uzaklığı $d$ olan bir kod ve $t \ge 0$, $2t + 1 \le d$ olsun. Yarıçapı $t$ olan **sınırlı uzaklıkla çözme** (bounded distance decoding), $y$'ye uzaklığı en çok $t$ olan bir kod kelimesi varsa $y$ kelimesini ona gönderir. Aksi durumda başarısızlık bildirir. Olabilecek en büyük yarıçapa, yani $\lfloor (d - 1)/2 \rfloor$'ye, $C$'nin **tek türlü çözme yarıçapı** (unique decoding radius) denir.
:::

::: lean def:bwd-bounded-distance
:::

$y$'ye uzaklığı en çok $t$ olan iki kod kelimesinin birbirine uzaklığı en çok $2t < d$ olurdu, dolayısıyla böyle en çok bir kod kelimesi vardır. Bir Reed-Solomon kodu için $d = n - k + 1$'dir. Bundan sonra $t = \lfloor (n - k)/2 \rfloor$ onun tek türlü çözme yarıçapı, $w = d(y, c)$ de hataların sayısıdır. $w$'yi bilmeyiz, ama teoremlerde $w \le t$ olduğunu varsayarız.

En yakın kod kelimesine çözme (@def:chan-nearest) farklıdır. O, herhangi bir uzaklıkta, en yakın bir kod kelimesi arar. Sınırlı uzaklıkla çözme ise, $y$ hiçbir kod kelimesinin çevresindeki $t$ yarıçaplı yuvarda değilse vazgeçer.

::: example ex:bwd-balls (Yuvarlar ne kadarını kaplar)
$\operatorname{RS}_{16}[15, 11]$ için $t = 2$'dir. Yarıçapı 2 olan bir yuvarda $1 + 15 \cdot 15 + \binom{15}{2} 15^2 = 23851$ kelime vardır ve kod kelimelerinin çevresindeki yuvarlar ayrıktır. Demek ki bunlar bütün kelimelerin $16^{11} \cdot 23851 / 16^{15} \approx 0.364$ kesrini kaplar. Bir çözücü öteki kelimeler için başarısızlık bildirir. $\operatorname{RS}_{256}[255, 223]$ için aynı oran yaklaşık $2.6 \cdot 10^{-14}$'tür. Demek ki rastgele bir kelime neredeyse kesinlikle başarısızlık verir ve alıcı kelimenin bozuk olduğunu öğrenir.
:::

::: check chk:bwd-opening
1. $\operatorname{RS}_{16}[15, 5]$ ve $\operatorname{RS}_{16}[15, 6]$ için $t$'yi bulun.
2. Çözücü $t = 0$ için ne yapar?
3. $t = 1$ ile sınırlı uzaklıkla çözme, Bölüm 3'teki $d = 3$ olan hangi ikili kod için hiçbir zaman başarısızlık bildirmez?
:::
