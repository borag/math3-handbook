---
title: On beş nokta ve on beş doğru
source: content/A15-finite-group-theory/09-classical-groups/01-liet-opening.md
source_hash: "d7793a98"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$V = \mathbb{F}_2^4$ olsun ve $x, y \in V$ için şunu alalım:
$$
B(x, y) = x_1y_2 + x_2y_1 + x_3y_4 + x_4y_3 .
$$ {#eq:liet-b}
$B$ çift doğrusaldır ve her $x$ için $B(x, x) = 2x_1x_2 + 2x_3x_4 = 0$'dır. Demek ki bir [[alternating-form|alterne formdur]]. $x \ne 0$ için $B(x, y) = 0$ koşulu $y$ için aşikâr olmayan bir doğrusal denklemdir. 8 çözümü vardır ve $0$ ile $x$ bunların arasındadır.

Resmi çizelim. *Noktalar* sıfırdan farklı 15 vektördür. *Doğrular*, $x \ne y$ ve $B(x, y) = 0$ olmak üzere $\{x, y, x + y\}$ kümeleridir. O zaman $B(x, x + y) = B(y, x + y) = 0$ da olur, bu yüzden üç noktanın hangi ikisiyle başladığımız önemli değildir. Bir $x$ noktası için $B(x, y) = 0$ olan $8 - 2 = 6$ başka $y$ noktası vardır ve bunlar üç $\{y, x + y\}$ çifti oluşturur. Demek ki her nokta 3 doğru üzerindedir. $15 \cdot 3/3 = 15$ doğru vardır. Onları @fig:liet-opening içinde sayın.

::: example ex:liet-no-triangle (Üçgen yoktur)
Resmin, herhangi ikisi bir doğruyla birleşen üç noktası aynı doğru üzerindedir. Nedenini görelim. $x \ne y$ ve $B(x, y) = 0$ olsun. $B(x, z) = 0$ ve $B(y, z) = 0$ denklemleri bağımsızdır, bu yüzden $4$ tane $z$ çözümü vardır. Bunlar $0, x, y, x + y$'dir. Demek ki $x$ ve $y$ ile birleşen bir $z$ noktası zaten onların doğrusu üzerindedir.

Şimdi bir $L = \{x, y, x + y\}$ doğrusu ve onun üzerinde olmayan bir $z$ noktası alın. O zaman $B(z, x)$, $B(z, y)$ ve $B(z, x + y) = B(z, x) + B(z, y)$ sayılarının hepsi birden 0 değildir. Demek ki bu üç sayının tam olarak ikisi 1'dir. Dolayısıyla $z$, $L$'nin tam olarak bir noktasıyla birleşir.
:::

Şimdi $G$, bütün $x, y$'ler için $B(gx, gy) = B(x, y)$ olan $g \in \mathrm{GL}_4(2)$ matrislerinin grubu olsun. Bu matrisler doğruları doğrulara gönderir. Tersine, $g$, noktaların, doğruları doğrulara gönderen bir permütasyonu olsun. $g$ 15 doğruyu permüte eder, çünkü farklı doğruların görüntüleri farklıdır. $x \ne y$ için ancak ve ancak $x$ ile $y$ ortak bir doğru üzerindeyse $B(x, y) = 0$'dır, bu yüzden $B(gx, gy) = B(x, y)$ olur. Böyle bir $g$'nin doğrusal olduğunu bu kısmın sonunda göstereceğiz.

::: example ex:liet-order-720 (Grubun mertebesi)
$e_1 = 1000$, $f_1 = 0100$, $e_2 = 0010$, $f_2 = 0001$ olsun; burada bir vektörü bir kelime olarak yazıyoruz. O zaman $B(e_1, f_1) = B(e_2, f_2) = 1$'dir ve bu vektörlerin öbür bütün çiftlerinde değer 0'dır. Bir $g \in G$ elemanını dört görüntü belirler ve görüntülerde $B$'nin değerleri aynıdır. Tersine, $e_1', f_1', e_2', f_2'$, $B$'nin $e_1, f_1, e_2, f_2$ üzerindekiyle aynı değerleri aldığı vektörler olsun. Bunlar bağımsızdır: $ae_1' + bf_1' + ce_2' + df_2' = 0$ ise $B$'nin $f_1'$ ile değeri $a = 0$ verir ve aynı biçimde $b = c = d = 0$ olur. Demek ki tam olarak bir matris $e_i$'yi $e_i'$'ye ve $f_i$'yi $f_i'$'ye gönderir ve bu matris $G$'dedir. Seçimleri sayalım.

- $e_1'$ vektörü 15 noktanın herhangi biridir.
- $f_1'$ için $B(e_1', f_1') = 1$ gerekir ve bunun $16 - 8 = 8$ çözümü vardır.
- $e_2'$ için $B(e_1', y) = B(f_1', y) = 0$'ın sıfırdan farklı bir çözümü gerekir. $4 - 1 = 3$ tane vardır.
- $f_2'$ vektörü aynı 4 vektörlük kümededir ve $B(e_2', f_2') = 1$'dir. 2 seçenek vardır.

Demek ki $|G| = 15 \cdot 8 \cdot 3 \cdot 2 = 720$'dir.
:::

Bu sayma bütün bölümün modelidir. $(e_1, f_1)$ gibi *hiperbolik ikilileri* birbiri ardına seçeriz ve her seçim geriye aynı türden daha küçük bir uzay bırakır. Genel olarak, olanaklı formları bilmemiz gerekir ve daha küçük uzay seçime bağlı olmamalıdır. Kısım 9.2 ve 9.3 ikisini de verir.

720 sayısının ikinci bir nedeni vardır. Altı harfin 15 çiftini nokta olarak alın ve iki çifti, ayrıklarsa birleştirin. O zaman doğrular, harflerin üç çifte 15 bölünüşüdür ve her çift bunların üçündedir. Bu resmin simetrileri arasında harflerin $6! = 720$ permütasyonu vardır. Kısım 9.7 iki resim arasındaki dönüşümü verir.

::: example ex:liet-linear (Simetriler doğrusaldır)
$g$, 15 noktanın, doğruları doğrulara gönderen bir permütasyonu olsun; ayrıca $g(0) = 0$ alalım. Bütün $x, y$'ler için $B(gx, gy) = B(x, y)$'dir. $d = g(x + y) - g(x) - g(y)$ olsun. O zaman bütün $z$'ler için $B(d, g(z)) = B(x + y, z) - B(x, z) - B(y, z) = 0$ olur. Burada $g(z)$ bütün $V$'yi tarar ve bütün vektörlerle değeri 0 olan yalnızca 0'dır. Demek ki $g(x + y) = g(x) + g(y)$'dir ve $g$ doğrusaldır.
:::

Demek ki @fig:liet-opening içindeki resmin bütün simetrilerinin grubu $G$'dir, yani $\mathbb{F}_2$ üzerindeki $4 \times 4$ matrislerden $B$'yi koruyanların grubudur. Çizimin kendisi bunların yalnızca 10 tanesini, bir düzgün beşgenin dönmelerini ve yansımalarını gösterir.

::: check chk:liet-opening
1. Hangi noktalar $1100$ ile bir doğru üzerindedir? Üç doğruyu yazın.
2. $z = 0101$ olsun. @fig:liet-opening içindeki işaretli doğrunun hangi noktası $z$ ile birleşir?
3. $\mathrm{GL}_4(2)$ grubunun $20\,160$ elemanı vardır. $\mathbb{F}_2^4$ üzerinde, $B$'den bir taban değişikliğiyle elde ettiğimiz kaç alterne form vardır?
:::
