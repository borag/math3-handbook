---
title: Asal derece ve gerçek olmayan iki kök
source: content/A5-galois-theory/09-quintic/04-quin-prime-degree.md
source_hash: "59ca47e6"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$x^5 - 4x + 2$ için yapılan ispat üç olguyu kullandı: derece bir asaldır, polinom indirgenemezdir ve tam iki kök gerçek değildir. Polinomla ilgili başka hiçbir şey ispata girmedi. Bu kısım genel teoremi verir ve her asal derecede böyle bir polinom kurar.

## Teorem

::: theorem thm:quin-prime-two-nonreal (Gerçek olmayan tam iki kökü olan asal dereceli polinom)
$p$ bir asal olsun ve $f \in \mathbb{Q}[x]$, $p$ dereceli indirgenemez bir polinom olsun. $f$'nin $\mathbb{C}$ içinde gerçek olmayan tam iki kökü olsun. O zaman $f$'nin $\mathbb{Q}$ üzerindeki Galois grubu $S_p$'dir. $p \ge 5$ ise $f$ köklerle çözülebilir değildir.
:::

::: proof
$G$, $p$ kök üzerinde etki eden Galois grubu olsun. $f$ indirgenemez olduğundan $p$, $\lvert G\rvert$ sayısını böler (@prop:ftgt-transitive). Bu yüzden $G$'nin mertebesi $p$ olan bir elemanı vardır (@thm:act-cauchy). $S_p$ içinde mertebesi $p$ olan bir eleman bir $p$-devridir, çünkü devir uzunluklarının en küçük ortak katı $p$'dir ve hiçbir devir $p$'den uzun olamaz. Karmaşık eşlenik alma, $G$ içinde bir transpozisyona kısıtlanır (@prop:quin-conjugation). @prop:quin-cycle-transposition gereğince $G = S_p$ bulunur. $p \ge 5$ için $S_p$ çözülebilir değildir (@thm:solv-sn) ve Galois ölçütü (@thm:kumm-criterion) ispatı tamamlar.
:::

::: lean thm:quin-prime-two-nonreal
:::

Köklerle ilgili koşul “bazı kökler gerçek değil” biçiminde zayıflatılamaz. Gerçek olmayan dört kök varsa eşlenik alma iki transpozisyonun çarpımıdır ve bir 5-devirle birlikte ürettiği grup, $x^5 - 5x + 12$ örneğinde olduğu gibi $D_5$ olabilir (@sec:quin-solvable). Derecenin asal olması da gerekir. 4. derecede bir 4-devir ve bir transpozisyon, mertebesi 8 olan bir grup üretebilir.

## Her asal derecede bir polinom

Her $p \ge 5$ asalı için tam $p - 2$ gerçek kökü olan, $p$ dereceli indirgenemez bir polinom vardır. Kurulum, gerçek kökleri kesin olarak bilinen bir polinomla başlar ve onu biraz aşağı kaydırır.

::: proposition prop:quin-build-prime (Grubu $S_p$ olan polinomlar) {lean="none: the proof is long and is left to a later pass"}
$p \ge 5$ bir asal ve $m = (p - 3)/2$ olsun.
$$
g(x) = (x^2 + 2)\, x\, (x^2 - 2^2)(x^2 - 4^2) \cdots (x^2 - (2m)^2),
$$
alın. Bu, tam sayı katsayılı ve derecesi $2 + 1 + 2m = p$ olan bir polinomdur. Yeterince büyük ve tek sayı olan her $N$ tam sayısı için $f = N g - 2$ polinomu $\mathbb{Q}$ üzerinde indirgenemezdir ve gerçek olmayan tam iki kökü vardır. Dolayısıyla Galois grubu $S_p$'dir.
:::

::: proof
$g$'nin gerçek kökleri $0, \pm 2, \dots, \pm 2m$ çift tam sayılarıdır, yani $p - 2$ tanedir ve $g$ bunların her birinde işaret değiştirir. Aralarındaki tek sayılarda $g$ sıfırdan farklı bir tam sayıdır, bu yüzden orada $\lvert g(k)\rvert \ge 1$ olur. $N \ge 3$ için $N g(k) - 2$ değeri, $\lvert k\rvert \le 2m + 1$ olan ve tek sayı olan her $k$ için $g(k)$ ile aynı işaretlidir. Bu aralıktaki ardışık $k < k + 2$ tek sayıları arasında $g$'nin tek bir basit kökü vardır, dolayısıyla $g(k)$ ile $g(k + 2)$ zıt işaretlidir. $-(2m + 1)$'den $2m + 1$'e kadar olan tek sayılar böyle $2m + 1 = p - 2$ aralık belirler ve $f$ bunların her birinde işaret değiştirir. Yani $f$'nin her aralıkta bir tane olmak üzere en az $p - 2$ gerçek kökü vardır.

Şimdi $f$'nin en çok $p - 2$ gerçek kökü olduğunu gösterelim. $f$'nin $\mathbb{C}$ içindeki köklerini $\alpha_1, \dots, \alpha_p$ ile gösterin. $g$'nin kökleri $\beta_j = 0, \pm 2, \dots, \pm 2m$ ve $\pm i\sqrt 2$'dir. $f = N g - 2$ polinomunun baş katsayısı ile $p - 1$ ve $p - 2$. derecedeki katsayıları $Ng$ ile aynı olduğundan ilk iki kuvvet toplamı eşittir:
$$
\sum_k \alpha_k = \sum_j \beta_j = 0, \qquad \sum_k \alpha_k^2 = \sum_j \beta_j^2 = 2\sum_{n=1}^{m} (2n)^2 - 4.
$$
Burada $p - 2 \ge 1$ koşulu kullanılır: $-2$ sabit terimi 0. derecededir, yani $p - 2$. derecenin altındadır. $N \to \infty$ iken $f/N \to g$ katsayı katsayı yakınsadığından $f$'nin kökleri $g$'nin köklerine yaklaşır. Bu yüzden büyük $N$ için yukarıda bulunan $p - 2$ gerçek kök, çift tam sayılardan en çok küçük bir $\eta$ uzaklığındadır. O zaman bu köklerin kareleri toplamı en az $2\sum (2n)^2 - \varepsilon$ olur; burada $\eta$ küçük olduğunda $\varepsilon$ da küçüktür. $p$ kökün hepsi gerçek olsaydı, geri kalan iki kökün kareleri toplamı en çok $-4 + \varepsilon < 0$ olurdu. Bu gerçek sayılar için imkânsızdır. Demek ki tam iki kök gerçek değildir.

Son olarak, $N$ tek sayı olduğunda $f = N g - 2$ polinomu 2 asalına göre bir Eisenstein polinomudur. $g$'nin baş katsayı dışındaki her katsayısı çifttir, çünkü $x^2 - (2n)^2$ ve $x^2 + 2$ çarpanlarının alt katsayıları çifttir. Baş katsayı $N$ tek sayıdır ve $N g(0) - 2 = -2$ sabit terimi 4'e bölünmez. Dolayısıyla $f$ indirgenemezdir (@thm:irrt-eisenstein) ve grubu @thm:quin-prime-two-nonreal verir.
:::

Küçük asallar için $N = 1$ zaten yeter ve bu, @alg:quin-sturm içindeki Sturm sayımıyla kontrol edilir. $p = 5$ için $g = (x^2 + 2)\,x\,(x^2 - 4)$ olur ve şu polinom bulunur:
$$
f = x^5 - 2x^3 - 8x - 2,
$$
gerçek kökleri $-1.9556$, $-0.2464$ ve $2.0394$ civarındadır. $p = 7$ için şu polinom bulunur:
$$
f = x^7 - 18x^5 + 24x^3 + 128x - 2,
$$
beş gerçek kökü $-4.0$, $-2.0$, $0.016$, $2.0$ ve $4.0$ civarındadır ve gerçek olmayan çifti $-0.0046 \pm 1.4142\,i$'dir (@fig:quin-prime-degree). $p = 11$ için $x^{11} - 118x^9 + 4128x^7 - 43744x^5 + 42496x^3 + 294912x - 2$ polinomunun dokuz gerçek kökü vardır. Üçü de 2 asalına göre Eisenstein polinomudur, bu yüzden her birinin grubu tam simetrik gruptur.

::: figure fig:quin-prime-degree {fig=a5-quin-prime-degree width=0.95}
Yedinci dereceden $x^7 - 18x^5 + 24x^3 + 128x - 2$ polinomu. Solda: binde birine küçültülmüş grafik, ekseni $-4, -2, 0, 2, 4$ yakınında keser; içi boş noktalar $g$'nin kökleri olan çift tam sayıları gösterir. Sağda: düzlemdeki yedi kök. Beşi gerçek eksen üzerindedir ve $\pm i\sqrt 2$ yakınındaki çift $x^2 + 2$ çarpanından gelir. Eşlenik alma bu çiftin iki kökünün yerini değiştirir, yani bir transpozisyondur.
:::

Böylece Abel-Ruffini teoreminin her $p \ge 5$ asal derecesinde açık tanıkları vardır. Grubu $S_n$ olan $n$ dereceli bir polinom, $n$ asal olsun olmasın her $n$ için vardır. Bunun ispatı Hilbert indirgenemezlik teoremini kullanır (@prop:cgal-hilbert-irreducibility).

::: check chk:quin-prime-degree
1. Yukarıdaki kurulumda $p = 5$ için $g$ ve $f = g - 2$ polinomlarını yazın. $f$, 2 asalına göre bir Eisenstein polinomu mudur?
2. @thm:quin-prime-two-nonreal için verilen ispat, gerçek olmayan iki kökü olan indirgenemez bir dördüncü derece polinom için neden işlemez?
3. $\mathbb{Q}$ üzerinde indirgenemez bir beşinci dereceden polinomun beş gerçek kökü var. Bu akıl yürütme grubunu belirler mi?
:::
