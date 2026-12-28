---
title: Programdan sayılara
source: content/C7-combinatorial-optimization/11-semidefinite/05-sdpr-solve.md
source_hash: "9d23b78d"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Neredeyse doğru bir cevap

Beş köşeli döngünün optimal vektörlerinin $\cos 144^\circ = -\frac{1 + \sqrt5}{4}$ koordinatı vardır. $\frac58 (5 + \sqrt5)$ değeri de bir kesir değildir, dolayısıyla kesirlerle hesap yapan hiçbir makine kesin bir çözüm yazamaz. Bir çözücünün matrisinde köşegen yalnızca 1'e yakındır ve en küçük özdeğer 0'ın biraz altında olabilir.

Bu ne kadar sürer? Bilinen sonucu ispatsız ifade ediyoruz. Ağırlıklar, toplamı $W$ olan $w \ge 0$ rasyonel sayıları olsun ve $\varepsilon > 0$ rasyonel olsun. O zaman elemanları rasyonel olan ve
$$ \lvert \tilde x_{ii} - 1 \rvert \le \varepsilon \text{ her indis için: } i , \qquad \tilde X + \varepsilon I \succeq 0 , \qquad \sum_{ij} w_{ij} \frac{1 - \tilde x_{ij}}{2} \ge \operatorname{sdp}(G, w) - \varepsilon W $$ {#eq:sdpr-inexact}
koşullarını sağlayan simetrik bir $\tilde X$ matrisi, girdinin uzunluğuna ve $\log\frac1\varepsilon$'a göre polinom olan bir zamanda hesaplanabilir. Bunu elipsoit yöntemi yapar [@grotschellovaszschrijver1981]; uygulamada seçilen iç nokta yöntemleri de yapar [@nesterov1994; @vandenberghe1996]. Bu yöntemlerin koni programları için fikri, dışbükey optimizasyon cildinin 9.7 numaralı kısmındadır.

Böyle bir matrisi onarırız. Önce köşegene $\varepsilon$ ekleyin; bu, matrisi pozitif yarı tanımlı yapar. Sonra vektörleri 1 uzunluğuna ölçekleyin.

::: proposition prop:sdpr-accuracy (Küçük bir hata az şeye mal olur) {lean="none: the statement is about the output of a numerical method"}
$w \ge 0$ ve $W > 0$ olsun, $0 < \varepsilon < \frac14$ olsun ve $\tilde X$, @eq:sdpr-inexact koşullarını sağlayan simetrik bir matris olsun. $e_i = \tilde x_{ii} + \varepsilon$ koyun, $D$, elemanları $e_i$ olan köşegen matris olsun ve $X' = D^{-1/2} ( \tilde X + \varepsilon I ) D^{-1/2}$ olsun. O zaman $X'$, @eq:sdpr-cut-program için olurludur ve değeri en az $(1 - 4\varepsilon) \operatorname{sdp}(G, w)$'dir. Vektörleri rastgele bir düzlemle yuvarlanırsa kesimin beklenen ağırlığı en az $(1 - 4 \varepsilon) \, \alpha_{\mathrm{GW}} \operatorname{opt}$'tur. $\varepsilon = 10^{-4}$ için bu $0.878 \operatorname{opt}$'tan büyüktür.
:::

::: proof
$1 \le e_i \le 1 + 2\varepsilon$'dur, dolayısıyla bölmeye izin vardır. $X'$ matrisinin köşegen elemanları $\frac{\tilde x_{ii} + \varepsilon}{e_i} = 1$'dir. Matris pozitif yarı tanımlıdır, çünkü $z^{\mathsf T} X' z$, $\tilde X + \varepsilon I$'nin kuadratik formunun $D^{-1/2} z$ vektöründeki değeridir.

*Değer.* $i \neq j$ olsun. $\tilde X + \varepsilon I$ matrisi, uzunlukları $\sqrt{e_i}$ olan vektörlerin iç çarpımlarının bir tablosudur. Demek ki $\lvert \tilde x_{ij} \rvert \le \sqrt{e_i e_j}$'dir. $x'_{ij} = \tilde x_{ij} / \sqrt{e_i e_j}$ olduğundan $\lvert x'_{ij} - \tilde x_{ij} \rvert \le \sqrt{e_i e_j} - 1 \le 2 \varepsilon$ elde ederiz. Demek ki $\tilde X$'ten $X'$'ye geçtiğimizde $\sum_{ij} w_{ij} \frac12 (1 - x_{ij})$ toplamı en çok $\sum_{ij} w_{ij} \cdot \frac12 \cdot 2\varepsilon = \varepsilon W$ kadar değişir ve $X'$'nün değeri en az $\operatorname{sdp}(G, w) - 2\varepsilon W$'dir. Bir para, beklenen ağırlığı $\frac12 W$ olan bir kesim verir, dolayısıyla $W \le 2 \operatorname{opt} \le 2 \operatorname{sdp}(G, w)$'dir. Bu, birinci iddiayı ispatlar. İkinci iddia, $X'$'nün vektörleri için @thm:sdpr-goemans-williamson teoremidir. $\varepsilon = 10^{-4}$ için çarpan $0.9996 \cdot 0.87856 > 0.8782$'den büyüktür.
:::

$D^{-1/2}$ içindeki karekökler de rasyonel değildir. Bir makine onları yuvarlar ve bu hata istediğimiz kadar küçük yapılabilir. Rastgele düzlem yalnızca vektörlerin yönlerine ihtiyaç duyar, dolayısıyla program ölçeklemeyi atlayabilir.

Dualin onarımı daha da basittir. $\operatorname{Diag}(y) - \frac14 L$'nin en küçük özdeğeri 0'ın biraz altındaysa bütün $y_i$'lere küçük bir sayı ekleyin. Toplam bu sayının $n$ katı kadar büyür ve o zaman doğru bir üst sınırdır. Kısım 11.9 bunu kesin kesirlerle yapar.

## Az boyutlu çözümler

@eq:sdpr-cut-program programının vektörlerinin en çok $n$ koordinatı olabilir. Beş köşeli döngü için en iyi vektörlere yalnızca iki koordinat yetti.

Bir örnek alın. Bir çizgenin üç köşesi ve ağırlığı 1 olan yalnızca 12 ayrıtı vardır. Program $v_1 = -v_2$ ister ve $v_3$ serbesttir. $v_1 = (1, 0)$, $v_2 = (-1, 0)$ ve $v_3 = (0, 1)$ alın. Şimdi $v_3$'ü yavaşça $v_1$'e doğru döndürün. Değer 1 kalır, çünkü hiçbir ayrıt $v_3$'ü görmez. $v_3$, $v_1$'e vardığında bütün vektörler bir doğru üzerindedir. $3 \times 3$ matrislerin resminde, optimal çözümlerden oluşan bir doğru parçası boyunca onun ucuna yürürüz, bkz. @fig:sdpr-rank.

::: figure fig:sdpr-rank {fig=c7-sdpr-rank width=0.95}
(a) Yeniden $3 \times 3$ matrisler. Tek ayrıtı 12 olan bir çizge için, $x_{12} = -1$ olan kalın doğru parçasının bütün noktaları optimaldir. Ortadaki $X$ noktasının rankı 2'dir ve ok boyunca yürüyüş, rankı 1 olan bir köşede biter. (b) $r(r+1)/2 \le n$ olan en büyük $r$ rankı (düz basamaklar), kesikli $\sqrt{2n}$ eğrisinin altında kalır. $n$ köşeli bir çizgedeki en büyük kesim için bu kadar boyut yeter.
:::

::: theorem thm:sdpr-low-rank (Düşük ranklı bir optimal çözüm) {lean="none: Mathlib has no semidefinite programs"}
$C, A_1, \dots, A_m$ simetrik $n \times n$ matrisler ve $b \in \mathbb{R}^m$ olsun.
$$ \max \, \langle C, X \rangle \quad \text{kısıtlar:} \quad \langle A_k, X \rangle = b_k \ \text{ şunlar için: } k = 1, \dots, m , \quad X \succeq 0 $$ {#eq:sdpr-general}
programının bir optimal çözümü bulunduğunu varsayın. O zaman programın, $r$ rankı $\frac{r(r+1)}{2} \le m$ koşulunu sağlayan bir optimal çözümü vardır.
:::

::: proof
$r$ rankı en küçük olan bir $X$ optimal çözümü alın. $\frac{r(r+1)}{2} > m$ olduğunu varsayın. @prop:sdpr-gram gereğince, satırları vektörler olan $n \times r$ boyutlu bir $V$ matrisi ile $X = V V^{\mathsf T}$ yazabiliriz.

*Bir yön.* $k = 1, \dots, m$ için $\langle V^{\mathsf T} A_k V , Z \rangle = 0$ olan $r \times r$ boyutlu simetrik bir $Z \neq 0$ matrisi ararız. Bunlar, $Z$'nin $\frac{r(r+1)}{2}$ serbest elemanı için $m$ doğrusal denklemdir. Denklemlerden daha çok bilinmeyen vardır, dolayısıyla böyle bir $Z$ vardır. Gerekirse $Z$'nin yerine $-Z$ koyun; öyle ki $Z$'nin negatif bir özdeğeri olsun.

*Bir yürüyüş.* $X(t) = V (I + tZ) V^{\mathsf T}$ olsun. Bütün gerçek $t$'ler için $\langle A_k, X(t) \rangle = \langle A_k, X \rangle + t \langle V^{\mathsf T} A_k V, Z \rangle = b_k$'dir. Küçük $\lvert t \rvert$ için $I + tZ$ matrisi pozitif tanımlıdır, dolayısıyla $X(t) \succeq 0$ hem küçük pozitif $t$ hem de küçük negatif $t$ için olurludur. $\langle C, X(t) \rangle = \langle C, X \rangle + t \, \langle V^{\mathsf T} C V, Z \rangle$ değeri $t$'ye göre doğrusaldır ve iki işaretli bütün küçük $t$'ler arasında $t = 0$'da en büyüktür. Demek ki $t$'nin çarpanı 0'dır ve değer hiç değişmez.

*Son.* $\mu < 0$, $Z$'nin en küçük özdeğeri olsun. $t = -\frac1\mu > 0$'da $I + tZ$ matrisinin en küçük özdeğeri $1 + t\mu = 0$'dır. Matris hâlâ pozitif yarı tanımlıdır, ama rankı $r$'den küçüktür. Demek ki $X(t)$, rankı $r$'nin altında olan bir optimal çözümdür. Bu, $X$'in seçimiyle çelişir.
:::

Teoremdeki gibi bir optimal çözüme **düşük ranklı çözüm** (low-rank solution) denir. En büyük kesim için her köşeye bir $x_{ii} = 1$ denklemi düşer, dolayısıyla $m = n$'dir. O zaman $r^2 < r(r + 1) \le 2n$'dir ve $\sqrt{2n}$'den az boyuttaki vektörler yeter. $n = 100$ için bu $r \le 13$'tür. $n = 5$ için $r \le 2$'dir ve bu, düzlemdeki vektörlerle uyuşur.

1 rankı bir kesim olurdu ve teorem bunu vaat etmez. Üçgen için hiçbir optimal çözümün rankı 1 değildir, çünkü $\frac94$ her kesimden büyüktür.

::: check chk:sdpr-solve
1. Bir çözücü köşegende 1'e yakın sayılar döndürüyor ve matrisinin en küçük özdeğeri $-10^{-3}$. Değeri 50.02. 50.02, en büyük kesim için bir üst sınır mıdır?
2. Teorem, 3 ve 10 köşeli çizgelerde en büyük kesim için kaç boyuta izin verir?
3. @thm:sdpr-low-rank teoreminin ispatında, $X$'in yalnızca olurlu değil optimal olmasına nerede ihtiyaç duyarız?
:::
