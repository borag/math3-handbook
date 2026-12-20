---
title: Tekil değer ayrışımı
source: content/A1-linear-algebra/13-svd/index.md
source_hash: "e3c262f9"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bölüm 12, simetrik bir matrisin düzlemi birbirine dik iki yön boyunca uzattığını gösterdi. Çoğu matris simetrik değildir ve birçoğu kare bile değildir. $A = \begin{bmatrix} 3 & 0 \\ 4 & 5 \end{bmatrix}$ matrisini alın. Özvektörleri $(0, 1)$ ve $(1, -2)$ birbirine dik değildir, bu yüzden spektral teorem uygulanamaz. Ama $A$ yine de birim çemberi bir elipse dönüştürür ve bir elipsin birbirine dik iki ekseni vardır. @fig:svd-opening içindeki resim, $A$'nın oraya üç adımda nasıl vardığını gösteriyor: düzlemi döndürür, düzlemi iki eksen boyunca uzatır ve düzlemi yeniden döndürür.

::: figure fig:svd-opening {fig=a1-svd-opening width=0.95}
$A = \begin{bmatrix} 3 & 0 \\ 4 & 5 \end{bmatrix}$ matrisi üç adım olarak; adımlar birim çembere ve birbirine dik iki vektöre, $\mathbf{v}_1 = (1, 1)/\sqrt2$ (kırmızı) ve $\mathbf{v}_2 = (-1, 1)/\sqrt2$ (siyah) vektörlerine uygulanmıştır. (a) Çember. (b) $V^{\mathsf T}$ dönmesi $\mathbf{v}_1$ ve $\mathbf{v}_2$'yi eksenlere taşır. (c) $\Sigma$ uzatması birinci ekseni $3\sqrt5$ ile, ikinci ekseni $\sqrt5$ ile çarpar. (d) $U$ dönmesi elipsin eksenlerini yerlerine taşır. (a) ve (b) panelleri, (c) ve (d) panellerinden daha büyük ölçekte çizilmiştir.
:::

Bu üç adım, $A = U\Sigma V^{\mathsf T}$ tekil değer ayrışımının çarpanlarıdır. Dıştaki $U$ ve $V$ çarpanları ortogonal matrislerdir. Ortadaki $\Sigma$ çarpanı köşegendir ve köşegen elemanları $\sigma_1 \ge \sigma_2 \ge \dots \ge 0$ olan tekil değerlerdir. Her boyutta ve her rankta, her gerçek matrisin böyle bir ayrışımı vardır. Bu bölümün ana teoremi budur ve simetrik $A^{\mathsf T}A$ matrisine uygulanan spektral teoremden çıkar.

Tekil değerler bir matris hakkındaki birçok soruyu yanıtlar. Sayıları rankı verir ve tekil vektörler, Bölüm 5'teki dört temel alt uzayın ortonormal tabanlarıdır. En büyük tekil değer en büyük uzatmadır, yani matrisin normudur. En büyüğün en küçüğe oranı, bir hesabın kaç basamak kaybedebileceğini söyler. $A^{+}$ sözde tersi, $A$'yı mümkün olduğu kadar tersine çevirir ve her sistemin en kısa en küçük kareler çözümünü verir. Ayrışımın ilk $k$ terimi, rankı $k$ olan en yakın matrisi verir ve bölüm, bu sonucun bir matris olarak saklanan gri bir resme uygulanmasıyla biter.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- her matrisin birim çemberi (ya da küreyi) neden bir elipse (ya da elipsoide) dönüştürdüğünü açıklamak ve eksenlerini bulmak;
- küçük matrislerin tekil değer ayrışımını elle, tam ve indirgenmiş biçimde hesaplamak;
- ayrışımdan rankı, dört temel alt uzayın tabanlarını ve rankı bir olan parçaları okumak;
- spektral normu, Frobenius normunu ve koşul sayısını tekil değerlerden hesaplamak ve bunlarla bir çözümün hatasını sınırlamak;
- sözde tersi bulmak ve onu uzunluğu en küçük olan en küçük kareler çözümü için kullanmak;
- Eckart-Young teoremini ifade etmek ve ispatlamak, onu bir resmi sıkıştırmak için kullanmak;
- ayrışımı Go ile tek taraflı Jacobi yöntemiyle hesaplamak ve bu yöntemin $A^{\mathsf T}A$ matrisinden neden kaçındığını söylemek.

## Ön koşullar

Bölüm 3 ve 5'ten [[transpose|devrik]], [[rank-of-matrix|rank]] ve dört temel alt uzayı bilmeniz gerekir: [[column-space|sütun uzayı]], [[null-space|sıfır uzayı]], [[row-space|satır uzayı]] ve [[left-null-space|sol sıfır uzayı]]. Bölüm 8'den [[eigenvalue|özdeğerler]] ve [[eigenvector|özvektörler]], Bölüm 10'dan [[orthonormal-basis|ortonormal tabanlar]], [[orthogonal-matrix|ortogonal matrisler]] ve en iyi yaklaşım özelliğiyle birlikte [[orthogonal-projection|ortogonal izdüşüm]] gerekir. Ana araç olan [[spectral-decomposition|spektral teorem]] Bölüm 12'den gelir; onunla birlikte [[rayleigh-quotient|Rayleigh bölümü]] ve $A^{\mathsf T}A$ matrisinin [[positive-semidefinite|pozitif yarı tanımlı]] olması da gerekir. @sec:pseudoinverse kısmı, Bölüm 11'in ele aldığı en küçük kareler çözümlerini kullanır; kısım gerekenleri hatırlatır.
