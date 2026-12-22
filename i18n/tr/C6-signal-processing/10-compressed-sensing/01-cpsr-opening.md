---
title: "Daha kısa bir tarama"
source: content/C6-signal-processing/10-compressed-sensing/01-cpsr-opening.md
source_hash: "ca0b8831"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

@fig:cpsr-scan içindeki resmin $16\,384$ değeri vardır ve tarayıcı $2049$ sayı ölçtü. Denklemlerin bir sayımı resmin geri kalanının serbest olduğunu söyler. Ama resmin az sayıda kenarı vardır, dolayısıyla farklarının neredeyse hepsi $0$'dır. Yöntem yalnızca bunu bilir, kenarların nerede olduğunu bilmez. Burada bu, verilerin sekizde yedisinin yerini tutmaya yeter.

## Doğrusal problem

Soruyu vektörler için inceliyoruz. Bilinmeyen bir $x \in \mathbb{K}^N$ vektörü $k$-seyrektir ve $m$, $N$'den küçük olmak üzere, $m$ doğrusal ölçüm yapabiliriz. Bunlar $y = Ax$'in elemanlarıdır; burada $A$'nın, yani **ölçüm matrisi**nin (measurement matrix), $m$ satırı vardır. $A$'yı seçebiliriz, ama $x$ hakkında herhangi bir şey bilmeden önce. $x$'i $y$'den, bütün seyrek $x$ vektörleri için tek bir matrisle, geri kazanma işine **sıkıştırılmış algılama** (compressed sensing) denir.

$Ax = y$ sisteminin sonsuz çoklukta çözümü vardır, çünkü $A$'nın sıfır uzayının boyutu en az $N - m$'dir. Öklid normu en küçük olan çözümü hesaplamak kolaydır. Bağımsız satırlar için bu $w = A^* (AA^*)^{-1} y$'dir. Ama @fig:cpsr-vector ile göreceğimiz gibi, sinyali bütün elemanlara yayar. Taban takibi bunun yerine 1-normu en küçük olan çözümü alır (@def:sprs-basis-pursuit, şimdi herhangi bir $A$ matrisi için).

::: example ex:cpsr-one-entry (Sıfırdan farklı tek bir eleman)
$A$'nın satırları $(1, 1, \dots, 1)$ ve $(1, 2, \dots, N)$ olsun. $x$'in sıfırdan farklı tek elemanı $j$ yerindeki $c$ ise $y = (c, jc)$ olur. Demek ki, her $N$ için, iki ölçüm $x$'i belirler: birincisi değerdir, $\frac{y_2}{y_1}$ oranı da yerdir.

Taban takibi bu vektörü her zaman bulmaz. $x = 2e_2$ için veriler $(2, 4)$'tür ve $e_1 + e_3$'ün verileri de 1-normu da aynıdır. Demek ki iki soru birbirinden farklıdır. Veriler seyrek vektörü belirler mi? Ve yöntem onu bulur mu?
:::

::: example ex:cpsr-vector (Süregelen vektör)
Sinyalimizin uzunluğu $N = 256$'dır ve sıfırdan farklı $8$ elemanı vardır. Bunların yerleri ve işaretleri rastgeledir, büyüklükleri $1$ ile $2$ arasında rastgele sayılardır. $A$ matrisinin $m = 64$ satırı vardır ve elemanları, beklenen değeri $0$ ve varyansı $\frac{1}{64}$ olan bağımsız normal değişkenlerdir. @fig:cpsr-vector vektörü, $y = Ax$ verilerini ve sistemin iki çözümünü gösterir.

Öklid normu en küçük olan çözümün bağıl hatası $\frac{\lVert w - x \rVert}{\lVert x \rVert} = 0.906$'dır. $x$'in sıfırdan farklı hiçbir elemanı $1.22$'den küçük olmadığı hâlde bu çözümün en büyük elemanının büyüklüğü $0.46$'dır. 1-normu en küçük olan çözüm $x$ ile, $10^{-12}$'lik bir hata dışında, $256$ elemanın hepsinde uyuşur.
:::

::: figure fig:cpsr-vector {fig=c6-cpsr-vector width=0.95}
Süregelen vektör, $64$ ölçümü, Öklid normu en küçük olan çözüm ve 1-normu en küçük olan çözüm.
:::

$64$ veri, $x$'in uzunluğunun dörtte biridir. Biri bize $8$ yeri söyleseydi $8$ değeri bulmak için $8$ denklem yeterdi. Demek ki yerleri bilmemenin bedeli $56$ denklem daha olur.

Matrisi kimse özenle seçmedi. Bölümün ana noktası budur: rastgele bir matris iyi bir ölçüm matrisidir ve onu sinyale uyarlamak gerekmez. Üç adıma ihtiyacımız var. Önce hangi matrislerin taban takibinin işlemesini sağladığını soruyoruz (Kısım 10.2-10.4). Sonra gürültüye ve yalnızca neredeyse seyrek olan vektörlere izin veriyoruz (@sec:cpsr-stable). Sonra rastgele matrislerin bu özelliği $m$ yeterince büyük olduğunda taşıdığını ve $m$ fazla küçük olduğunda hiçbir matrisin taşımadığını ispatlıyoruz (Kısım 10.6 ve 10.7).

::: check chk:cpsr-opening
1. Bir $64 \times 256$ matrisin rankı $64$'tür. Sıfır uzayının boyutu nedir?
2. $A$'nın satırları birim matrisin $e_1, \dots, e_{64}$ satırları olsun; yani ilk $64$ elemanı ölçelim. Hangi seyrek vektörlerin verileri $0$'dır?
3. Öklid normu en küçük olan çözüm neden $A$'nın sıfır uzayına ortogonaldir?
:::
